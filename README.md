# talk-time-firefox

A Firefox extension to track and display who is talking and how much in Google Meet.

This is an **unofficial Firefox port** of [talk-time](https://github.com/matt-kruse/talk-time) by [Matt Kruse](https://github.com/matt-kruse), originally built for Chrome. All core logic and design credit goes to the original author — this repo only adapts the extension APIs (`chrome.*` → `browser.*`, callback → promise-based storage) so it runs on Firefox.

The porting work (API conversion, manifest adjustments, packaging for AMO) was done with the help of [Claude](https://claude.com) (Anthropic).

Original project: https://github.com/matt-kruse/talk-time
Original website: https://EveryoneShouldHaveAVoice.com

## What it does

- Adds a live indicator in Google Meet showing how long each participant has spoken
- Shows percentage of total talk time per person
- Popup summary at the end of the call
- Everything runs locally in your browser — no data is sent anywhere, nothing is recorded or transmitted. Only a small local preference (whether you've dismissed the welcome popup) is stored via the browser's local storage.

## Install

**From Firefox Add-ons (AMO):** [link once published]

**Manually / temporary load:**
1. Download or clone this repo
2. Open `about:debugging` in Firefox
3. Click "This Firefox" → "Load Temporary Add-on"
4. Select `extension/manifest.json`
5. Join a Google Meet call — the tracker will appear automatically

Note: temporary add-ons are removed when Firefox restarts. For permanent use, install the signed version from AMO.

## Changes from the original Chrome extension

- Replaced all `chrome.*` API calls with `browser.*` (Firefox's promise-based WebExtensions API)
- Converted callback-style `storage.local.get` to promise-style (`.then()`)
- Removed the unused `downloads` permission
- Scoped `web_accessible_resources` to `meet.google.com` only
- Added `browser_specific_settings.gecko` block required for Firefox/AMO

## License

The modifications in this repo are released under the MIT License (see [LICENSE](LICENSE)). The original `talk-time` project by Matt Kruse does not specify a license; this port is shared in good faith, with full attribution, for the benefit of Firefox users. If you are Matt Kruse and would like this repo credited differently, removed, or handled another way, please open an issue.

## Credits

- Original author: [Matt Kruse](https://github.com/matt-kruse)
- Firefox port: ported and packaged with assistance from Claude (Anthropic)
