# Changelog JeeAlexa

## [1.0.1] - 2026-12-05
### Added & Improved
- **Custom Scenario template for `Speak (TTS)`**: displays `Message`, optional `Volume (0-100)` (with quick suggestions `10`–`100` and night volume cap support), and `Mode` (`Normal`, `Whisper`, `Announcement`) instead of the generic `Title` field.
- **Inline Volume (0–100) on voice & audio commands**: supported on `whisper`, `announcement`, `text_command`, `ask`, `sound`, `music`, and `routine` (including WHA speaker groups), as well as in the TTS/SSML Studio, Command Tester, and Commands tab; automatically applied on plugin update.
- **Security hardening**: `X-Daemon-Token` authentication on the local daemon API, environment-variable token passing, strict `0600`/`0700` storage permissions + `.htaccess` protection, removal of plaintext passwords from session files, hardened proxy redirects/headers/XSS escaping, HTTPS connection advisory, and pinned `uv` installer.
- **UI & Translations**: fixed device card centering and footer overflow with notification badges, completed `fr_FR`/`en_US`/`es_ES` translations, and added `sp_SP` for Jeedom Market Spanish detection.
- **Jeedom 4.4+ & Debian 13 compliance**: Debian 13 support (`os.max: 13.99`), Core `4.4+` requirement, internal callback via `network::getNetworkAccess`, standard dependency progress tracking, media generic types, Core 4.4 alerts/confirmations (`jeedomUtils`/`jeeDialog`), and real-time `htmlstate`.

## [1.0.0] - 2026-11-28
### Added & Improved
- First `1.0.0` release.
- Clickable Do Not Disturb (`DND`) toggle pill in Dashboard and Mobile widgets with instant state feedback.
- Wired up `refresh` command on the widget refresh icon.

## [0.9.1] - 2026-11-27
### Added & Improved
- Updated minimum dependency to `aioamazondevices >= 18.0.2` (improved DND state emission and cleaner push logs).
- **Real-time push for alarms, timers, and reminders**: new `next_alarm`, `next_timer`, and `next_reminder` commands updated via `on_notification_event`.
- **Fixed `media_state`**: now reads `player_state` (`PLAYING`, `PAUSED`, `IDLE`) instead of remaining *Unknown*.
- **OAuth proxy & session fixes**: exact `/ap/maplanding` path matching, OTP input preservation on CVF pages, stripped restrictive `Permissions-Policy` headers, clean `aiohttp` session closing, and fixed `Reset session` in daemon memory.
- **UI**: auto-enable *Connect with Amazon* when the daemon starts and silent background polling (`global: false`).

## [0.9.0] - 2026-11-15
### Added & Improved
- Initial v0.9.0 beta release for Jeedom v4 / v4.4+ with real-time HTTP/2 push events (`aioamazondevices >= 17.2.12`).
- Automatic discovery of Echo speakers, Alexa-enabled TVs, and Speaker Groups (`WHA`).
- **Full Dashboard Widget**: media controls (`Play`, `Pause`, `Stop`, `Next`, `Previous`), bidirectional volume slider, dropdown selector for **all** device commands, dropdown lists for built-in sounds, info skills, and synchronized routines, plus direct link (`?` and title) to device configuration.
- **Speaker Group (`WHA`) TTS**: `speak` dispatches speech in parallel to every cluster member; native `whisper` command and SSML tag support.
- **Music & Sounds**: supports `PROVIDER|query` (Spotify, TuneIn, Amazon Music, Apple Music, Deezer) and emulated voice commands (`text_command`).
- **Interactive Command Tester & Routines**: trilingual examples, Alexa routine synchronization, and guide for Jeedom scenarios and smart home actions.
