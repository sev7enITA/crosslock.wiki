## Set up the 1.3.0 candidate

For the reviewed candidate with private cart alerts, follow the [English setup guide](https://github.com/sev7enITA/crosslock/blob/codex/chrome-web-store-1.3.0/docs/setup-and-use.md). Enable checks, sync Steam when needed, and import a local list of GOG titles. Reload the libraries after 24 hours or a browser restart. In the current candidate, you can optionally remember SteamID64 on that device. The API key remains required for each sync. See the [privacy policy](Privacy-Policy).

Windows, macOS and Linux use the same Chromium package. Chrome for phones can send installation to a desktop. Vivaldi for Android supports extensions and CrossLock still needs device testing. [Browser compatibility](https://github.com/sev7enITA/crosslock/blob/codex/chrome-web-store-1.3.0/docs/setup-and-use.md#browser-compatibility).

## Set up earlier builds

### Install CrossLock

1. Download the [1.2.0 development source ZIP](https://github.com/sev7enITA/crosslock/archive/refs/heads/main.zip) and extract it to a folder you can keep. The packaged [1.1.0 release](https://github.com/sev7enITA/crosslock/releases/tag/v1.1.0) covers product and bundle pages.
2. Open `chrome://extensions` in Chrome or `vivaldi://extensions` in Vivaldi. Enable **Developer mode**, choose **Load unpacked**, and select the folder containing `manifest.json`.
3. Open **CrossLock** from the browser’s extensions menu. Pin it to the toolbar if you want quick access.

## Sync Steam

1. Sign in to your [Steam account](https://store.steampowered.com/account/) in the same browser profile. Copy the 17-digit Steam ID from **Account Details**.
2. Open the [official Steam Web API Key page](https://steamcommunity.com/dev/apikey). Copy your key or follow Steam’s registration prompts if you need to create one.
3. In the CrossLock popup, fill in **Steam Web API Key** and **SteamID64**. Click **Sync Steam** and check the game count and **Last synced** time.

Enter the key only in your own CrossLock popup. Keep it out of chats, screenshots, and reports. If it is exposed, manage or replace it through the official Steam page. [Steam Web API authentication](https://partner.steamgames.com/doc/webapi_overview/auth).

## Sync GOG

1. Sign in to [your GOG library](https://www.gog.com/account) in the same browser profile.
2. Open CrossLock and click **Sync GOG (uses your browser session)**. Check the game count and **Last synced** time.
3. Sync again after buying, refunding, or changing accounts.

Use the [full setup guide](https://github.com/sev7enITA/crosslock/blob/main/docs/setup-and-use.md) for privacy settings, data handling, purchase risks, and liability. Then [check your first cart](Cart-Alerts).
