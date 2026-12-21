---
name: spotify-web-api
description: "Best practices and workflows for the Spotify Web API. Use when building apps that interact with Spotify to: (1) Handle rate limits and 429 errors, (2) Implement efficient polling strategies, (3) Optimize data fetching, or (4) Manage authentication. Includes specific patterns for 'Smart Polling' and 'Retry-After' handling."
---

# Spotify Web API Skill

This skill encodes best practices for building robust, rate-limit-aware applications using the Spotify Web API.

## 1. Rate Limiting Strategy (Critical)

Spotify uses a dynamic, rolling 30-second window for rate limiting. There is no fixed "requests per hour" limit.

### Handling 429 Response
You **must** handle HTTP 429 (Too Many Requests) errors gracefully.

**Server-Side (Python/Spotipy):**
1.  **Do not block:** Configure the client to fail fast rather than retrying indefinitely and blocking your server threads.
2.  **Extract Header:** Capture the `Retry-After` header from the response. This integer tells you exactly how many seconds to wait.
3.  **Pass to Client:** Return this value to your frontend so the UI can inform the user.

```python
# app.py example
sp = spotipy.Spotify(auth_manager=auth, requests_timeout=10, status_retries=0, retries=0)

try:
    sp.current_user_playing_track()
except spotipy.exceptions.SpotifyException as e:
    if e.http_status == 429:
        retry_after = int(e.headers.get('Retry-After', 5)) # Default to 5s if missing
        return jsonify({"error": "Rate limit", "retry_after": retry_after}), 429
```

**Client-Side (JavaScript):**
1.  **Backoff:** If you receive a 429, respect the `retry_after` value.
2.  **User Feedback:** Display a countdown (e.g., "Retrying in X seconds...") so the user knows the app isn't broken.

## 2. Polling Best Practices

### Safe Intervals
*   **Active Tab:** Poll no faster than every **5-10 seconds**.
*   **Background:** Significantly reduce polling frequency when the user is not actively viewing the page.

### 'Smart Polling' Pattern (Page Visibility API)
Use the Page Visibility API to dynamically adjust polling rates. This saves your "request budget" for when the user is actually looking at the dashboard.

```javascript
// script.js example
let pollInterval = 10000; // 10s default

document.addEventListener('visibilitychange', () => {
    if (document.hidden) {
        console.log("Tab hidden, slowing down to 60s");
        pollInterval = 60000;
    } else {
        console.log("Tab visible, restoring to 10s");
        pollInterval = 10000;
    }
});

function poll() {
    // ... fetch logic ...
    setTimeout(poll, pollInterval);
}
```

## 3. Data Fetching Optimization

### Maximize Page Size
Always request the maximum number of items allowed per call (usually `limit=50` or `limit=100`) to minimize the total number of HTTP requests.

**Before (Inefficient):**
```python
# Default limit is often 20
results = sp.playlist_items(playlist_id) 
```

**After (Optimized):**
```python
# Fetch 100 items at once
results = sp.playlist_items(playlist_id, limit=100) 
```

## 4. Authentication

Use `spotipy.oauth2.SpotifyOAuth` for robust OAuth 2.0 flow handling.

*   **Scopes:** Be specific. Only request scopes you actually need.
*   **Token Caching:** Spotipy handles caching automatically (`.cache` file), but ensure you handle token validation and refreshing logic if building a long-running server.

```python
def get_auth_manager():
    return SpotifyOAuth(
        client_id=os.getenv("SPOTIPY_CLIENT_ID"),
        client_secret=os.getenv("SPOTIPY_CLIENT_SECRET"),
        redirect_uri=os.getenv("SPOTIPY_REDIRECT_URI"),
        scope="user-read-playback-state user-library-read",
        open_browser=False # Important for server environments
    )
```

### Sign-in lasts six months from the APPROVAL; an Agree that fails is often the APP

*Trigger:* `400 Refresh token expired`, or Spotify's own Agree step sends the app back with `error=server_error`
(the callback URL carries it). *Discrimination:* refreshing does not extend the login: the refresh token dies about
180 days after the user last APPROVED the app, so stamp that moment (`authorized_at`) at every sign-in, keep it
across refreshes, and show the re-sign-in date. A `server_error` that repeats on every try, with one scope or eleven,
while another Spotify app of the user's gets a code the same minute, is that app's fault on Spotify's side, not the code. *Action:* (1) retry `server_error` / `temporarily_unavailable` ONCE by itself, then
show a TRY AGAIN page with the error; log every callback error; (2) offer a one-scope diagnostic sign-in to rule out
scopes; (3) when the app is the cause, switch to another of the user's Spotify apps through a local setup page: the user pastes the
Client ID and secret themselves (never an AI assistant), a client-credentials request checks them before anything is saved, the
old credentials file is backed up; (4) prefer an app created BEFORE 02-11-26: newer Development Mode apps lose
endpoints (follow, save album, batch fetches).

## 5. Web API vs. Web Playback SDK

*   **Web API:** Use for **Dashboards** and **Controllers**. You want to see what is playing on *any* device or control playback remotely.
*   **Web Playback SDK:** Use for **Music Players**. You want the browser tab itself to emit sound and act as a Spotify Connect device. Do not use this just for metadata.

## 6. Playlist Ordering & End-to-End Verification

### Add-order IS playlist order
*   `POST /playlists/{id}/tracks` (spotipy `playlist_add_items`) with `position` omitted **appends URIs in the exact order given**. Sequential chunked adds (max 100 URIs per call) preserve global order across chunk boundaries.
*   Therefore, to control a playlist's final order: **sort the source data before export**. No post-hoc reorder calls are needed.
*   In-app sort toggles ("Recently added", etc.) are **view-level only** — the API sets the canonical custom order, which is what clients display by default.

### Verify all the way (don't stop at code reading)
*   When a change claims to affect what Spotify receives (order, content, chunking), prove it by **executing the real export code path against a stubbed client**: inject a fake `spotipy` module via `sys.modules` **before importing** the exporter, record every `playlist_add_items` call, then assert the exact URI order and chunk sizes (e.g. 121 tracks → chunks of 100 + 21).
*   This exercises the real code end-to-end — CSV parsing, match loop, chunked add loop — without creating real playlists or touching OAuth. **Never create a live playlist just to check a behavior.**
*   In your summary, distinguish what was **proven by execution** from what rests on **documented API behavior** — and verify the latter against docs or production evidence, not memory.

### Dual-stage order verification & live post-create audit
*   **Audit BOTH upstream source order AND Spotify's live playlist state:** Checking only that `playlist_add_items` sent the same URIs your exporter received misses upstream config fallbacks (e.g., preset schema mismatch causing a silent fallback to default source ordering before export even starts).
    1. **Pre-export guard:** Assert the loaded source-group sequence matches the requested preset/config BEFORE matching or adding tracks.
    2. **Post-create paginated audit (`audit_and_repair_playlist`):** After creating and populating a playlist, fetch **every page** of `playlist_items` (follow `next` pointers at 100 items/page) and compare the live track URI list index-for-index against `expected_uris`. If anything diverges, clear and re-apply (`playlist_replace_items(id, [])` + sequential 100-item `playlist_add_items` chunks) automatically and log the mismatch.

### Fast parallel `/me/playlists` scans for large libraries
*   Checking hundreds of playlists sequentially with `sp.current_user_playlists(offset=...)` stalls pre-flight dialogs by 5–6+ seconds.
*   Fetch `sp.me()` and page 0 (`limit=50, offset=0`) concurrently first to learn `total`, then fan out all remaining offsets (`50, 100, ...`) across a bounded `ThreadPoolExecutor` (`max_workers=6`).
*   **Per-worker Spotipy client:** Extract the cached OAuth access token once and instantiate a lightweight `spotipy.Spotify(auth=token)` inside each worker rather than sharing one `Spotipy` / `requests.Session` across threads. In practice this cuts an 800+ playlist scan from ~5.6s down to ~1.7s without risking session thread-safety bugs.

## 7. Perceived-Latency Killers for Multi-Page Dashboards

In a multi-page dashboard, these took page switches from seconds of "Loading..." to instantaneous. Three independent patterns, apply all of them:

### Short-TTL server-side cache for "currently playing"
Every full page load re-polling Spotify makes navigation feel like the track must be "re-recognized" — even though it's the same track. Cache the assembled current-track payload server-side for ~5s (`{"payload": ..., "ts": time.time()}`); page switches then answer in ~1–2ms instead of ~350ms+ and cost **zero** Spotify calls.
*   Cache the "nothing playing" answer (`None`) too — distinguish "cached None" from "no cache" via the timestamp, not the payload.
*   **Invalidate on self-initiated state changes** (repeat toggle, like/unlike via playlist add) or the user's own action shows stale for up to a TTL.
*   Keep TTL below the client poll interval so steady-state freshness is unchanged.

### Never serialize startup behind slow warm-up
Don't `await` a slow bulk fetch (all user playlists) before the first `current-track` poll — run them in parallel and let each UI region show its own loading placeholder. Related: a `/health` endpoint gating an app's loading screen must return 200 as soon as the server responds, not after warm-up completes; report warm-up separately (e.g. an `X-Loading-State` header).

### Optimistic instant render from localStorage
On every successful poll, persist `{ts, track}` to localStorage. On page load, if the saved track is <60s old, render it immediately (header, artwork, playlist checks) and let the first poll confirm or correct. The track playing 200ms ago is almost certainly still playing — perceived latency drops to zero.
*   Any "UI is ready" flag consumed by a native wrapper (e.g. `window.__trackReady`) must be set **unconditionally after each settled poll**, not inside a did-anything-change guard — an optimistic pre-render makes the guard skip and would starve the flag.
*   The same localStorage trick applies to **every** region, not just the track header: persist the playlist/tile list per page and the current track's membership ids, render them instantly on load, and let the live fetch correct. Guard the correction path: an **empty interim response must never clobber an already-rendered cached list** (assign fetched data to the live variable only when non-empty).

## 8. Membership Caches: Persist Across Restarts, Never Pre-Seed Empty

There is no "which of my playlists contain track X" endpoint, so dashboards keep a server-side `{playlist_id → set(track URIs)}` cache warmed by fetching each playlist (~2s apart for rate limits — ~80 playlists ≈ 3 minutes). Rules learned the hard way:

*   **Persist the warm cache to disk and load it at startup.** Otherwise every launch spends the whole warm-up answering "this track is saved nowhere" — the user sees their saved track unrecognized. Save per-playlist during warm-up (a mid-warm-up quit still leaves the next launch mostly warm) and write-through on every add/remove the app itself performs. Atomic write via temp+`os.replace`, but `os.path.realpath()` FIRST when the file may be a symlink (shared runtime file across git worktrees) — a plain rename replaces the symlink with a local file and silently unshares it.
*   **Cache-dict membership must mean "real data".** Pre-seeding `cache[pid] = set()` at startup so lookups don't KeyError silently converts "not fetched yet" into "definitely not in this playlist" and disables any live-check fallback — the exact launch bug. Guard mutation sites with `if pid in cache` instead, and let absent keys route to a (bounded!) live check — cap it (~8 playlists/request); a first-ever run with nothing cached must not burst 80+ playlist fetches.
*   **Tell the client when answers are provisional.** Return an `X-Cache-State: warming|ready` header (`warming` while config/pages are still resolving, any warm-up thread is running, or live checks were skipped); the client re-checks every ~10s while warming so tiles self-correct as fresh data lands — external changes made while the app was closed converge without waiting for a track change.
*   **Answer from the persisted cache even before config resolves.** In the first seconds after launch the server may not have resolved which playlists each page shows; if the request arrives then, scan the persisted cache directly rather than returning `[]` — extra ids for no-longer-configured playlists are harmless to a client that matches ids against rendered tiles.

## 9. Playlist writes in 2026, borrowed tokens, and "the playlist playing now"

*   **Playlist contents are `/playlists/{id}/items`; `/tracks` is deprecated.** *Trigger:* any code that reads, adds to or removes from a playlist — `grep -rn "playlists/.*tracks" <repo>`. *Discrimination:* `/me/tracks` (the Liked Songs library) is a different, current endpoint — leave it. *Action:* GET `/items` (each entry carries `item` AND `track` — read `item`, fall back to `track`); POST `/items` with `{"uris":[…]}` → 201; DELETE `/items` with `{"items":[{"uri":…}]}` → 200 (the legacy DELETE body key was `tracks`); still 100 per call; the playlist object's count is `items.total` (then `tracks.total`). Try `/items` first and retry `/tracks` only on a 404. Verified live.
*   **A second tool borrows the owner's token — it NEVER refreshes it.** *Trigger:* a script or macro needs Spotify access on a machine where a long-running daemon already holds the OAuth login in its own token file. *Discrimination:* running your own refresh looks harmless but refresh tokens rotate — the daemon's copy dies and the whole dashboard signs out. *Action:* read `access_token`; when `expires_at` is under 60 s away (or on a 401), ask the daemon to refresh (through whatever local endpoint it exposes), then re-read the file; if the daemon is down, restart it (e.g. with `launchctl kickstart`) instead of refreshing yourself. Check a daemon's write endpoints before reusing them: one may have side effects, such as also Liking a track on add and un-Liking it on remove.
*   **"The playlist playing now" needs three guards.** (1) `GET /me/player` returns **204** once playback has been paused a while — fall back to the contexts in `GET /me/player/recently-played?limit=50`, most recent first, capped (6). (2) **Skip playlists the user does not own** (`owner.id` vs `GET /me`): nothing can be removed from them, and reading one in full is ruinous. (3) **An owned playlist whose id starts `37i9dQZF1` is Liked Songs wearing a playlist URI** (one had 13,809 tracks): reading it cost 139 requests and 18 s — ask `GET /me/tracks/contains?ids=` (50 per call) instead and remove with `DELETE /me/tracks`. *Self-check:* trace one cold run's request list; more than ~25 requests for a small selection means a guard is missing.
*   **Fast membership reads without going stale.** Page 1 returns `total`; fetch the remaining pages in parallel (6 workers took a 1,153-track playlist from ~7 s to ~2 s). Keep a local URI set per playlist keyed by `snapshot_id` (`~/Library/Caches/<tool>/<playlist>.json`): an unchanged snapshot skips the read entirely, a changed or missing one only costs a re-read — it can never serve wrong contents. After your own add, store `existing ∪ added` under the `snapshot_id` the POST returned. Do not pass `market` when comparing URIs copied from the desktop app — relinking changes them.
*   **Move order is the OWNER's call — and either order needs its safety net.** *Trigger:* a tool moves tracks between playlists. *Discrimination:* add-first can only ever leave a duplicate, but the visible feedback (the track vanishing from the list the user is looking at) arrives LAST, so a user may want removal to happen first. *Action:* remove-first is fine when: (1) what is about to be removed is appended to the move log BEFORE the DELETE (the undo list survives a crash); (2) a failed add PUTS THE TRACKS BACK (`POST …/items` to the source — they land at its end; `PUT /me/tracks` for Liked Songs, idempotent) and the message says so; (3) the destination's duplicate read runs in a background thread started before the source lookup, so the removal never waits for it. Never block the caller on a courtesy call afterwards (a cache-refresh ping to the daemon took 3 s: detach it).

## 10. A WRITE is not visible to the next READ — hold what you just set

*   **Trigger:** code that does `PUT /me/player/<something>` (repeat, shuffle, play / pause, volume, seek) and then polls `GET /me/player` "to confirm", or a user report shaped like "I press it, it changes, then it flips back" / "sometimes the button doesn't work". In a log, the signature is the SAME command fired twice 5 – 10 s apart (the user pressed again).
*   **Discrimination:** it is not a failed request (the PUT answered 2xx) and not a paused-device problem — the player endpoint simply lags its own writes by up to several seconds, exactly as it lags the desktop client after a skip. An optimistic UI with a SHORT fixed lock (2.5 s) makes it worse: the lock expires, the stale poll wins, and the truth only returns with the next heartbeat. Where a push channel exists (the desktop app's `PlaybackStateChanged` notification covers play / pause on the same Mac) the stale read is corrected within milliseconds and the bug hides — check whether the field you changed is IN that payload before assuming it is covered (repeat is not).
*   **Action — two guards, no extra requests, never a tighter poll:** (1) the process that made the write HOLDS the written value for ~6 s: a poll inside the window that contradicts it keeps the held value (one small `(state, until)` slot, the same one used for hints from outside); (2) the UI lock is CONFIRMED, not timed — show the requested state for at least ~4 s, then until a poll agrees, at most ~14 s (one heartbeat + slack); a newer press replaces the lock, a failed request clears only its OWN lock, and an announced change that contradicts the lock (another client) clears it. Toggle from what the UI SHOWS, not from the last poll, or a second press sends the opposite command. Test with the transport stubbed so the fake API stays stale for 6 s — never against live playback.

## 11. 403 "Restriction violated" on next / previous means "there is none" — not a failure

*   **Trigger:** `POST /me/player/previous` or `/next` answers `403` with `Player command failed: Restriction violated`; the user report is a red error after pressing Previous on the first track of an album, a single, or a fresh context.
*   **Discrimination:** the same 403 family covers Premium-only and no-active-device errors — read the message: "Restriction violated" is Spotify saying the CONTEXT has no track in that direction. It is not an auth problem, and retrying cannot succeed.
*   **Action:** treat it as a normal outcome. PREVIOUS → `PUT /me/player/seek?position_ms=0` (what Spotify's own button does there), silently — the play head jumping to 0:00 is the feedback, and a "Restarted the track" toast is only noise. NEXT → a neutral "No next track" message, never the red error style. Every other failure keeps the error style. Test by stubbing the client's POST to reject with that exact text — never against the live player.


## 12. Followed podcasts: list, prune by recency, unfollow, re-follow

*   **Trigger:** a task about the podcasts a user follows ("list my shows", "unfollow anything quiet for 90 days", "put my podcasts in a sheet"), or any code that reads `/me/shows`.
*   **Discrimination:** the show's newest episode is NOT always the first item of `/shows/{id}/episodes`: serial and limited-run shows (true-crime seasons, "Boom/Bust") list oldest first, so reading only page one marks a live show as dead or a dead one as live. A show with 0 episodes returned is usually a market restriction, not a dead show: report it, never unfollow it automatically.
*   **Action:**
    1. List: `GET /me/shows?limit=50`, follow `next` (scope `user-library-read`). The Spotify URL is `https://open.spotify.com/show/<id>`.
    2. Newest episode: read `GET /shows/{id}/episodes?limit=10` AND the last page (`offset=total-10`), take the max `release_date` (check `release_date_precision`). Back off on 429 with `Retry-After`.
    3. Unfollow: `DELETE /me/shows?ids=<up to 50 ids>` (scope `user-library-modify`) → 200; re-follow: `PUT /me/shows?ids=<id>`. Both verified live.
    4. Verify with `GET /me/shows/contains?ids=…` and a fresh count; keep the removed IDs (a sheet backup tab is enough) so any unfollow can be undone.
    5. Ask about the user's OWN show before applying a recency rule to it: a show the user publishes rarely is easy to unfollow by mistake.
*   If another long-running tool already owns the login, borrow its token as in section 9; never refresh it yourself.

## 13. Paused Spotify blinds the Web API: read the desktop app's menu, change it through AppleScript

*Trigger:* a tool reads or changes REPEAT (or shuffle) and Spotify on the Mac is paused, or a write fails with
`missing device id`, `NO_ACTIVE_DEVICE` / 404, or a read says repeat "off" while Spotify's button is lit.
*Discrimination:* once Spotify has been paused a while it has no ACTIVE device as far as the servers know. Then
`GET /me/player` (`device` null) and `spogo status` (the spogo CLI, web AND connect engines: repeat `""`)
all report repeat off whatever the app shows, and every write route fails: plain `spogo repeat`, `--engine web
--device <id>`, `--engine connect --device <id>` all said "missing device id", `device set` answered 429. (While the device was
recently active, `--engine web --device <id>` can still work, so a passing test proves
little.) A playing Spotify is not this case.
*Action:*
1. Treat a read with no device as BLIND, not as "off": keep the last known state (persist it), never overwrite it.
   **Read the producer's REAL shape:** if a local service or wrapper sits between your app and Spotify, check what it
   actually sends. It may flatten `device` to the device NAME (a string) and send a null `playback` when there is no
   device; a check such as `device is [String: Any]` then reads every message as blind, while tests still pass on
   invented `["id": …]` fixtures. Before writing the check, capture a real response and copy it into the test.
2. Read the desktop app instead: Spotify's window content is hidden from accessibility (only its menus are exposed;
   `AXManualAccessibility` is unsupported, `AXEnhancedUserInterface` not implemented), but **Playback ▸ Repeat**
   carries `AXMenuItemMarkChar` = `✓` while repeat is on, even with the menu closed (follows a change within ~0.5 s;
   ~2 ms to find, 0.3 ms per read). The ✓ is the SAME for repeat-one and album repeat; Spotify's button cycles off →
   album (context) → repeat-one, and its tooltip names the NEXT state ("Enable repeat one" = album repeat is on now).
   Needs Accessibility for the reading app.
3. **AppleScript `repeating` is album / playlist repeat ONLY.** *Trigger:* you are about to turn repeat off
   with `tell application id "com.spotify.client" to set repeating to false`. *Discrimination:* with repeat-one on,
   `repeating` already reads false, so the set "succeeds" with its read-back and changes nothing: your app
   shows repeat as off while Spotify keeps repeat-one. It is unreliable for album repeat too: the read-back can stay
   "still on" after several tries. *Action:* never use it for repeat-one; turn repeat-one off with spogo (plain, then
   `--engine web --device <this Mac's id>`), and treat a read-back of `repeating` as no proof of anything; confirm
   with the menu ✓ or the next poll. Needs the one-time Automation prompt (`NSAppleEventsUsageDescription`).
4. **Which track the app is on, while paused.** *Trigger:* a tool needs the CURRENT track or
   album (not repeat) while paused. *Discrimination:* `GET /me/player/recently-played` is the tempting fallback when the
   API has no device, but it skips tracks never played long enough, so it can name the wrong track.
   *Action:* read `id of current track` from the Spotify app through AppleScript (the calling app
   needs the Automation grant), then `GET /tracks/<id>` for its album; recently-played is the
   fallback when the app isn't running.

## 14. Saved albums and followed artists have NO change signal: re-ask while the answer is on screen

*Trigger:* a UI shows "IN LIBRARY ✓ / SAVE TO LIBRARY" (`GET /me/albums/contains`) or "FOLLOWING / FOLLOW"
(`GET /me/following/contains`), and the user can change either one in the Spotify app. *Discrimination:* the desktop app's
`com.spotify.client.PlaybackStateChanged` notification covers playback only, and no Web API endpoint pushes library or
follow changes; a value read once when the album loads stays wrong until the album changes (save an album in Spotify
and your app keeps showing SAVE TO LIBRARY). Extra calls eat into the rate limit, so never use a
blanket timer. *Action:* re-ask ONLY while the panel showing it is open AND the window is on screen (paused while hidden,
minimized or closed: zero requests): the album every 20 s (one `contains` call), the follow every 60 s, both at once when
the window comes back on screen or gains focus (with a 3 s gap so the two events don't double). Skip a tick while a button
press is in flight, and re-render only when an answer CHANGED (a rebuild restarts the panel's animations). Reset the shown
value to "unknown" when the album changes, so a stale answer never shows on the next album.

**Spotify in front = ask FAST.** *Trigger:* the re-ask above leans on "the window gains focus" to catch a
change made in Spotify. *Discrimination:* an app that sits on screen BESIDE Spotify never loses visibility and
never regains focus, so every follow waits for the 60 s tick. A focus or on-screen event only helps when the user switches
windows on top of each other. *Action:* the native shell watches `NSWorkspace.didActivateApplicationNotification`
(passive, no permission prompt) for bundle id `com.spotify.client` and tells the page; while Spotify is in front, re-ask
both every 4 s for at most 2 minutes, and once more the moment Spotify loses the front. Zero extra calls any other time.
Seed the state at launch from `NSWorkspace.shared.frontmostApplication` and send it to every new window. Guard it with
a test that stubs the library and follow checks (Spotify's answer flips under it, no real
follow or save) and fails if the button does not catch up within 5 s, or the fast mode never ends.

## 15. Release type (album / single / EP), and Web API waits a person sits through

*Trigger:* code sorts or labels a release as album, single or EP (a badge, a folder, a file name), or a request the
user waits on (a hotkey, a button) goes through the Web API.
*Discrimination:* `album_type` has no EP value: Spotify files EPs AND some full projects under "single" (Jass Clutch's
16-track "It's Clutch" is a "single"), so "a single with ≥4 tracks is an EP" called it an EP. Separately, Web API
requests can be slow enough at times to hit a 15 s timeout: a caller that gives up at 4 s reports "service isn't
answering" while the service is up, and a fallback to
the last-polled track acts on the WRONG song.
*Action:* (1) keep one helper that decides the type:
a "single" with 1-3 tracks is a single, 4-6 an EP, 7+ an album (Spotify's own release rules); all other code uses that
helper instead of deciding again. (2) A user-facing wait on the Web
API runs in the background with a visible waiting state, waits at least 16 s, and tells a timeout ("Spotify is slow")
apart from a refused connection ("not running"). (3) When the desktop app's `PlaybackStateChanged` names another track,
never stand in the poller's older one: fail and say why.

## 16. Bulk playlist renames and prefix migrations (`PUT /playlists/{id}`)

*   **Filter strictly on ownership AND exact prefix:** When migrating a naming prefix across existing playlists (e.g. changing `"Old Prefix "` to `"New Prefix "`), match `owner.id == current_user_id` AND `name.startswith(old_prefix)` — never a loose substring check, which sweeps in followed playlists you don't own and playlists that merely contain the prefix elsewhere in their name.
*   **Pace metadata writes and verify the live state:** Send `playlist_change_details` (`PUT /playlists/{id}`) through your 429 `Retry-After` wrapper with a short pause (~0.2 s) between calls so dozens of updates don't burst into Spotify's rolling 30-second rate-limit window, then re-scan `/me/playlists` afterward to confirm zero old-prefix playlists remain.

## 17. Full-library playlist & track search with near-zero API calls

*   **Store a local SQLite index (`playlists`, `tracks`, `playlist_tracks`) synced via `snapshot_id` diffing:** Fetching every playlist on every search hits rate limits, and a cache that only tracks the track URIs of a few watched playlists can't answer a full-library search. Keep a normalized SQLite database (`library.db`) keyed by `(playlist_id, position)` in `playlist_tracks` so duplicate tracks inside a playlist keep exact order.
*   **Incremental daily sync:** Compare `/me/playlists`'s `snapshot_id` and `tracks_total` against stored `synced_snapshot_id` and `item_count`, and fetch `/playlists/{id}/items` (falling back to `/tracks` on 404) **only** for new, unsynced, or changed playlists — typically 0 to a handful of requests per day after the one-time polite backfill (spaced ~1.2 s apart, pausing on 429 `Retry-After` and while initial cache warm-up runs).
*   **Share fetches and update in place:** When indexing a playlist that another cache in your app also tracks, feed its `uri` + `added_at` list directly into that cache instead of fetching twice, and apply local add/remove actions straight to `library.db` so queries stay current with zero extra API traffic.

## 18. Silent background playback, Local Files & 0-API artwork fallback

*   **Silent playback vs AppleScript:** Spotify Desktop's AppleScript `play track` internally fronts Spotify's window even without `activate`. For `spotify:track:` URIs, play silently via `PUT /v1/me/player/play` (if another process owns the access token, read it without ever refreshing it yourself; on `404` pick the active/computer `device_id` via `/v1/me/player/devices`; 1 API call/play, 0 window flash). Reserve AppleScript + immediate `hide()` / `priorApp.activate()` for `spotify:local:` URIs, which the Web API cannot play.
*   **Music-only search filtering:** `/v1/search?type=track` excludes native episodes/shows/audiobooks, **but** publishers upload podcasts and audiobooks into Spotify's track catalog. Enforce `uri.hasPrefix("spotify:track:")`, drop online tracks with podcast/audiobook/episode/chapter metadata or duration > 25 min (0 extra API calls), and never drop the user's own saved library tracks or `local-files.bnk` tracks.
*   **0-API cover art fallback & Spotify Local Files:** For `spotify:track:` URIs whose cover you haven't cached, `https://open.spotify.com/oembed?url=https://open.spotify.com/track/<id>` returns `thumbnail_url` with **0 Web API calls and 0 auth** (cache permanently on disk). For real Spotify Local Files, parse `~/Library/Application Support/Spotify/Users/*/local-files.bnk` (SPCO `LocalFilesStorage`; record #1 may carry a 1–2 byte prefix before `0x09`) and drop old unplayable `spotify:local:` rows from `library.db`.
