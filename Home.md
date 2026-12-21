CrossLock helps you avoid buying the same game on Steam and GOG. When you open a supported cart, **CrossLock cart check** compares its items with the library you already loaded from the other store. The panel updates as items change.

## Install on desktop

1. Download and extract the [1.3.0 candidate source ZIP from `main`](https://github.com/sev7enITA/crosslock/archive/refs/heads/main.zip).
2. Open `chrome://extensions` in Chrome or `vivaldi://extensions` in Vivaldi. Turn on **Developer mode**, choose **Load unpacked** and select the folder containing `manifest.json`.
3. Open CrossLock, read the disclosure and select **Enable store checks**. [Install and load both libraries](Setup-and-Sync)

The GitHub source candidate includes the cart feature. The [packaged 1.1.0 release](https://github.com/sev7enITA/crosslock/releases/tag/v1.1.0) covers product and bundle pages. Chrome Web Store release is pending.

## Supported platforms

| Platform | Status |
| --- | --- |
| Chrome and Chromium on Windows, macOS and Linux | A single desktop package. Automated browser tests run on all three platforms. |
| Vivaldi desktop | Chromium extensions are supported. CrossLock's signed-in carts were tested on macOS. |
| Vivaldi on Android | The browser can install extensions. CrossLock device testing is pending. |
| Chrome on Android and iPhone | Chrome can send a published extension to a desktop browser for installation. |
| Safari on iPhone and iPad | Requires a separate Safari extension. |

[Full compatibility information](https://github.com/sev7enITA/crosslock/blob/main/docs/setup-and-use.md#browser-compatibility)

## Use CrossLock

- [Set up Steam and import a GOG list](Setup-and-Sync)
- [Understand the cart panel and library freshness](Cart-Alerts)
- [Compare editions and bundle contents](Matching-and-Bundles)
- [Review quality checks and report a security issue](Quality-and-Security)
- [Read the privacy policy](Privacy-Policy)
