## Install CrossLock 1.3.0 from GitHub

1. Download the [CrossLock 1.3.0 package](https://github.com/sev7enITA/crosslock/releases/download/v1.3.0/crosslock-1.3.0-chrome-web-store.zip) and extract it to a folder you can keep.
2. On desktop Chrome, open `chrome://extensions`. On Vivaldi, open `vivaldi://extensions`.
3. Enable **Developer mode** and select **Load unpacked**. Select the extracted folder containing `manifest.json`.
4. Open **CrossLock** from the toolbar or extensions menu. Read the disclosure and select **Enable store checks**.

To update a manual install, update the files in the loaded folder, then click **Reload** on the CrossLock entry in the extension manager. Refresh open storefront tabs and reload the libraries.

[Supported platforms and mobile limitations](https://github.com/sev7enITA/crosslock/blob/main/docs/setup-and-use.md#browser-compatibility)

## Sync Steam

1. Copy your key from the [official Steam Web API Key page](https://steamcommunity.com/dev/apikey) and the 17-digit account number from [Steam Account Details](https://store.steampowered.com/account/).
2. In CrossLock, enter them in **Steam Web API Key** and **SteamID64**. Click **Sync Steam for this session**.
3. Check the game count and **Last synced** time. You can optionally select **Remember SteamID64 on this device** before syncing. CrossLock never stores the API key.

Enter the key only in CrossLock. [Steam Web API authentication](https://partner.steamgames.com/doc/webapi_overview/auth)

## Import your GOG library

1. Open [your GOG account library](https://www.gog.com/account) and prepare an up-to-date list of the titles you want checked. Paste one title per line into CrossLock or select a local TXT or JSON file. JSON can include a GOG product ID and slug for more precise matching.
2. Click **Import GOG library** and check the number of loaded games.
3. Reimport the list when it changes. Use [the JSON example](https://github.com/sev7enITA/crosslock/blob/main/docs/setup-and-use.md#3-import-your-gog-library) if you want to include IDs or slugs.

CrossLock uses local library snapshots for up to 24 hours within the browser session. Opening a cart does not update those copies. Reload them after a browser restart and update the relevant library after purchases or refunds. [Cart checks and freshness](Cart-Alerts) · [Privacy policy](Privacy-Policy)
