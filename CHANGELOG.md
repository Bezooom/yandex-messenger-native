# Changelog

[Русская версия](CHANGELOG.ru.md)

All notable changes to this project will be documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/).

Current release: **2.177.0** (2026-12-05).

## 2.177.0 - 2026-12-05

### Added
* **Emoji/sticker dock is open from the start.** The right-hand dock opens with the window instead of waiting for a button; sending a sticker no longer closes it, so several stickers can be sent in a row (Telegram behaviour).

### Fixed
* **Chat-list highlight follows the chat.** Opening a chat moves it to the top of the list; the highlight used to stay on the old row index and therefore pointed at a different chat. Selection is now anchored by chat id and re-applied after every re-sort.
* **File drag-and-drop works.** GTK4 delivers external file drags as a `GdkFileList` of `GFile`, not as a single `GFile`, so the previous drop target never matched a Files/Nautilus drop. The target now accepts a file list and attaches every file.
* **The dock no longer disappears at launch.** `set_empty()` hid the panel on the startup path and nothing re-showed it.
* **No deadlock when opening a saved message.** `select_chat` released the chat/visible mutexes before `select_item`, which emits `notify::selected` synchronously and re-locks them.

### Changed
* **History pages return on the chat tail.** The collector wakes the waiting request through a notifier instead of a 200 ms poll tick; the quiet window remains for servers that omit the tail.
* **History loads are serialized per chat, not globally.** Same-chat pages stay ordered, different chats fetch in parallel.
* **Cached SQLite page is read off the GTK main thread**, so opening a chat no longer blocks the window on a database lock.

## 2.176.0 - 2026-11-25

### Added
* **Stickers send for real.** The panel now sends the sticker as an `Image` payload carrying the sticker's CDN `FileInfo.Id2` (`stickers/images/…`) – no upload, instant, and the official mobile/web clients render it as a sticker image, not as JSON text. Verified end-to-end against the live gateway: the probe matrix showed `Sticker{FileInfo}` in any composition is silently dropped by the server, while `Image{FileInfo{Id2}}` is stored and rendered everywhere.
* **Media-bearing WS pushes are parsed.** Photos and files pushed over the socket previously produced empty messages (the parser required `Text`); incoming photos from partners now appear live.
* **Goloom wire codec for the desktop shape** (JSON) with protobuf parity kept and a loopback test; signaling now matches the desktop protocol.

### Fixed
* **Sticker bubbles after refetch:** `FileInfo.Id2` starting with `stickers/` maps to the direct CDN URL (`{host}/{id}?size=large`) instead of `/file_shortterm/stickers/…`, which 404s. Refetched history showed broken sticker images before.
* **Sticker rendering from the attachment** (no pack metadata needed): own sent stickers, official stickers and refetched history render as compact sticker bubbles via the media URL.
* **Drag-and-drop fallback** for `uri-list` payloads without `x-special/gnome-icon-list`, with diagnostics.

### Internal
* `make check` green across the tree (`clippy --fix` + `cargo fmt`); main-thread UI handles moved from `Arc` to `Rc`, dropping the `arc_with_non_send_sync` allows.
* 74 unit tests (new: sticker CDN URL, media round trip); probe tests kept `#[ignore]`d.

## 2.175.3 - 2026-11-14

### Fixed
* **Sticker thumbnails** no longer get resized to 50 px after the async load: pack chips keep 32 px and grid cells keep 52 px, so the chip row does not clip.
* **Dock can really shrink**: emoji category tabs are a horizontal scroll strip and `.emoji-picker` minimum dropped from 360 to 280 px. The dock now honours its 300–460 px range instead of being forced back to 360.
* **Optimistic edits and outbox messages** now carry the account GUID like normal sends, closing the remaining path where own messages could render on the incoming side.

### Added
* `models::is_own_sender` helper with unit tests: GUID matches, legacy numeric account id matches, peer/system/empty ids do not. Own-message detection no longer lives as an untested inline expression.
* Emoji panel width test (≤ 320 px) next to the existing sticker panel test (≤ 360 px).

### Docs
* API, ARCHITECTURE, DEVELOPMENT, SECURITY, INSTALL, TELEMOST plan and both audits bumped to 2.175.3; INSTALL deb example fixed.

## 2.175.2 - 2026-11-14

### Fixed
* **Own messages rendered as incoming.** Optimistic sends carried the account id while history carries the GUID, so the bubble never matched the current user. Sends now use the GUID, and the bubble accepts both the GUID and the account id.
* **Sticker dock layout.** Pack chips moved to a horizontal strip above the grid, the 480 px CSS minimum on `.sticker-panel` is gone, cells are 64 px, and the grid wraps by dock width.
* **Dock width** follows the window (31%, 300–460 px) instead of a fixed 360 px.

## 2.175.1 - 2026-11-14

### Changed
* **Emoji and stickers live in a right-hand dock**, Telegram-style: one panel with «Эмодзи / Стикеры» tabs, search and category grid, instead of a popover glued to the composer button. `Ctrl+Shift+E` toggles it; picking several emojis keeps the panel open and the sticker panel closes after sending.

### Fixed
* **Image viewer opened photos at thumbnail size.** It now uses `gtk::Picture` with `ContentFit::Contain`, so the photo fills the window and shrinks to fit; zoom buttons finally scale the picture instead of only changing a counter.

## 2.175.0 - 2026-11-14

### Added

* **Bootstrap chat list**: parse `members_count`, `private`, pin and mute buckets from the real `bootstrap` payload. Group headers no longer say «0 участников». Personal chats are not typed as groups.
* **Unread badge**: incoming messages increment chat unread in app state (not only the list widget), so the window title and tray see the same count. `unread_update` writes that state too.
* **Bootstrap dump**: full payload with contacts is no longer written on every list load. Set `YM_DUMP_BOOTSTRAP=/path` to opt in.
* **Telemost home**: empty state is an action hub (new chat, new call, join by link); sidebar filters Все / Личные / Новые; window title follows the official «Яндекс Телемост — N новое сообщение» shape.
* **Member lists**: `chats[].members` become `Participant` entries with names and avatars, so the group panel is not empty while the header shows a real count.

### Fixed
* Own message echo no longer increments unread or raises a notification.
* Folder filters survive new messages, unread updates, flag changes and drag reorder; the empty pane follows the active filter.

## 2.174.0 - 2026-09-21

### Added
* **Live Telemost calls**: Goloom signaling (`wss://goloom.strm.yandex.net/join`, prost types from the APK schemas) + WebRTC via `webrtcbin` (two PCs: publish/subscribe, ICE trickle, server-provided STUN/TURN).
* **Call window**: states, timer, participant roster, mute/end, in-window peer video (RGBA frames → `MemoryTexture`), incoming-call ringing bar, copy-link, open-in-browser fallback.
* **Meetings Cloud API** using APK method names (`create_personal_meeting` / `start_meeting_call` / `end_personal_meeting` / `meeting_info[s]`); the chat call button creates a meeting and opens the window.
* System package `gstreamer1.0-nice` is required for ICE (otherwise webrtcbin creates no transports).
* **Screen sharing**: third m-line built dynamically on first enable (re-offer, no negotiation stall); portal capture on Wayland (`YM_SHARE_PORTAL`, `portal` feature, picker dialog) with ximagesrc fallback.
* **Local camera preview** (PiP) from the same pipeline.
* **Incoming calls**: invites from WS traffic (direct methods + links with call markers; a bare link never rings) raise the ringing window with accept via the shared join flow.
* **Voice transcriptions**: "Recognize speech" button with retry, tolerant response parsing.
* **Real voice messages**: Opus/OGG recording with waveform meter (appsink polling, EOS finalization), playbin player (play/pause, progress, single active), voice-type send with attachment instead of text placeholder.
* **In-chat video player**: inline (play/pause, scrub, time, EOS), frames via appsink→Picture.
* **Light Yandex theme by default** + dark night: tokens split into `theme-tokens-{night,light}.css`, live switch in settings; token-parity test catches CSS parser errors.

### Known limitations
* Meetings HTTP paths are best-effort, pending live-server verification (debug dumps included).

## 2.173.0 - 2026-08-15

### Added
- **Telegram Desktop night theme**: color tokens from `night.tdesktop-theme` (`dialogsBg`, `msgIn` / `msgOut`, blue send button).
- **nheko-style split**: dialog list ~32% width (max 420px), dense rows, 54px avatars.
- **Solid selection** (`dialogsBgActive`) instead of glow chrome.
- **Adaptive sidebar**: shrinks and clamps instead of overflowing.
- **Auto-scroll** to the latest message when opening a chat.

### Changed
- Default visual language is now Telegram/nheko night, not the older Obsidian-like glow theme.

### Known Limitations
- Voice messages and Telemost WebRTC remain stubs (hidden unless feature flags are set).
- Video player is not implemented.
- Chat-action RPC names are best-effort reverse-engineered; the local UI still updates.

---

## 2.172.0 - 2026-08-08

### Added
- **New brand icon** in Yandex style: yellow squircle, dark bubble, «Я»; hicolor 16–512 plus scalable SVG.
- **Reaction pop-in**: staggered scale/opacity animation on chips and picker buttons.
- **Pagination loader**: spinner + “Loading history…” when scrolling up.
- **Reduce animations** setting (`reduced_motion`) disables decorative CSS.
- Package `yandex-messenger-native_2.172.0-1_amd64.deb` + tar.gz.

---

## 2.171.0 - 2026-08-08

### Added
- **Skeleton loaders**: chat list (8 rows) and message feed (bubble placeholders) with shimmer.
- **Empty states**: welcome (no chat selected), empty conversation, no chats / no search results.
- **Stack transitions**: crossfade list ↔ skeleton ↔ empty; message fade-in / slide-up / pop-in.

---

## 2.170.0 - 2026-08-08

### Added
- **Delivery / read ticks**: ◔ pending → ✓ delivered → ✓✓ read; parsed from history/WS; live update without a full refresh when possible.
- **Design v3**: YM-like palette, gradient sent bubbles, meta footer, ticks, denser list, composer/header polish, file cards.

---

## 2.169.0 - 2026-08-08

### Added
- **Download / Open** on document/file attachments: download to `~/Downloads`, open via `xdg-open`.
- **SQLite cache** (`cache.db`): upsert chats and messages; cold start from SQLite; fallback on network errors.

---

## 2.168.0 - 2026-08-08

### Added
- **History pagination**: scroll up → `load_older_messages` (session RPC `from_message_id`).
- **Drafts**: per-chat text in `drafts.json`, saved on chat switch, cleared after send.
- **File drag-and-drop** into the chat window + **Ctrl+V** for clipboard images → attach pipeline.

---

## 2.167.0 - 2026-08-08

### Added
- **In-login session capture** (no Python): WebView login stores Passport cookies (`session.json`) + CSRF; loads `yandex.ru/chat` when needed.
- **Outbox**: unsent messages written to disk (`outbox.json`), retried on WS Connected and every 45s; UI shows a pending bubble (`sent=false`).

### Changed
- `HttpClient.session_cookies` — Mutex + `reload_session()` / `apply_session()`.
- Startup hint when a session is missing.

---

## 2.166.0 - 2026-08-08

### Added
- **Reply / Edit**: replies and edits are sent to the server (`send_text_message_ex`).
- **Desktop notifications** via `notify-rust` (per-chat mute + global settings flag).
- **System tray** (StatusNotifierItem / `ksni`): show, quit, unread badge, close-to-tray.
- **Chat actions**: mark read / mute / pin / archive / delete (session RPC, best-effort) + local UI.
- **Mark as read** when opening a chat.
- **Settings window**: notifications, tray, dark theme.
- **RU message previews** (`📷 Photo`, `No messages`, …).
- **Phase 2 Telemost shell**: `webkit6` WebView (`in_app_webview`), Mute / Video / End bar, participant sidebar, fallback “Open in browser”.

### Fixed
- Hardcoded yuid fallback removed — send fails explicitly without a session yuid.
- Telemost UI build (GTK4 children API).

### Known Limitations
- `session.json` is still required for full history/WS/files.
- Voice / video / Telemost WebRTC remain stubs.
- Chat-action RPC names may not match the server — the UI still updates locally.

---

## 2.165.0 - 2026-08-08

### Added
* **Feature Flags for Voice and Telemost**:
  - Added `YM_ENABLE_VOICE` environment variable to show/hide voice message UI elements (waveform, play/record buttons).
  - Added `YM_ENABLE_TELEMOST_UI` environment variable to show/hide Telemost (video calls) UI elements in the chat header.
  - When a flag is off, the corresponding stub UI elements are hidden so users see a cleaner interface.
* **Stubs marked with comments**:
  - All stub implementations are now annotated with `// STUB:` comments for easy identification during development.
* **Smoke tests for message preview and settings**:
  - Added smoke tests covering message preview rendering and settings persistence.
* **Code cleanup**:
  - Removed unused imports across the codebase.
  - Added `#[allow]` attributes to resolve lint warnings.

### Changed
* 0 build warnings, 13 tests passing.

### Known Limitations
* **Voice messages**: stub (hidden by default, enable with `YM_ENABLE_VOICE`)
* **Video calls (Telemost)**: stub (hidden by default, enable with `YM_ENABLE_TELEMOST_UI`)
* **Notifications**: stub (stdout/stderr only, no desktop notifications)
* **System tray**: stub (not implemented)
* **Chat list context menus**: stub (not implemented)
* **File upload/download**: not implemented
* **Call history**: not implemented
* **Message reactions**: not implemented

---

## 2.162.0 - 2026-06-29

### Added
* **Libadwaita Integration**:
  - Migrated the application structure to use `libadwaita` (`adw::Application` / `adw::ApplicationWindow`).
  - Replaced standard avatar placeholders with `adw::Avatar`, offering automatic color palettes and initials support.
  - Added `adw::HeaderBar` to the top of the interface.
* **Chat List Enhancements**:
  - Implemented in-memory avatar texture caching (`AVATAR_CACHE`), eliminating scrolling flicker and redundant downloads.
  - Added pinned chat indicators (pin icon 📌) to list rows.
  - Implemented automatic sorting: pinned chats always reside at the top of the list, followed by other chats sorted by the last message timestamp.
* **Editor & Message Input**:
  - Replaced the simple entry field with a multi-line `TextView` inside a `ScrolledWindow` with adaptive height limits (up to 120px).
  - Configured message submission on `Enter` and new line insertion on `Shift+Enter`.
  - Added a quick edit feature: pressing the `Up` arrow when the input is empty instantly edits the last sent message.
* **Chat & History Improvements**:
  - Implemented local message row caching (`message_rows`) to optimize rendering and avoid redundant UI rebuilds.
  - Integrated asynchronous JSON-based L2 caching (`load_cache_l2_async` / `save_cache_l2_async`) running on a background thread.
  - Chat history displays immediately from the cache while background network synchronization runs.
  - Added automatic scrolling to the latest message on chat switching or when new messages arrive.
  - Added date separators ("Today", "Yesterday", and formatted date strings).
  - Added sticker support rendering images at 128x128px.
  - Added "emoji-only" mode (large 40px emojis without chat bubbles when sending 1 to 3 emojis).
  - Integrated attachment popups (file share, poll creation, scheduling) and header menus (chat info, notification toggle).

### Changed
* Migrated the sidebar and chat panels to `gtk::Paned` with adjustable boundaries and a compact sidebar mode (collapsing text when width is < 180px).
* Reduced default sidebar width from 320px to 260px.
* Configured fallback built-in mock stickers in case of server-side sticker index failures.

### Fixed
* Fixed a critical type mismatch issue `E0308 mismatched types` in `src/ui/chat_list.rs` during callback setup.
* Solved GTK layout issues (infinite size calculation cycles expanding widgets to `1048576px`) by configuring `hexpand`/`vexpand` options.
* Corrected message dispatching and callback binding in `ChatView` via `bind_callbacks`.

---

## 2.160.0 - 2026-05-10

### Changed
* **Non-blocking OAuth Dialog**:
  - Re-routed the local callback server to run on a background thread, preventing GTK main loop freezes.
  - The authorization button updates to "Awaiting approval..." with a loading `Spinner` while waiting for login.
  - Increased the authorization timeout to 180 seconds.
  - Correctly handled Implicit Grant flow token parsing from URL fragments.
* **Streamlined Login UI**:
  - Moved the manual token entry field under a collapsed `Expander`.
* **Visual Styling**:
  - Added button gradients, radial lighting to the login panel background, and soft shadows on entry fields.

### Fixed
* Fixed panics and Tokio runtime initialization issues in `src/ui/auth_dialog.rs`.

---

## 2.158.0 - 2026-05-04

### Added
* **Search & Performance**:
  - Added lazy loading for media attachments.
  - Implemented a global message and contact search overlay (`GlobalSearch`), triggered with `Ctrl+K`.
  - Added in-memory message caching (L1) with background server synchronization.

---

## 2.156.0 - 2026-04-25

### Added
* Drafted initial architecture documentation (`ARCHITECTURE.md`) and security policy (`SECURITY.md`).
* Implemented automatic access token refresh 5 minutes before expiration.
