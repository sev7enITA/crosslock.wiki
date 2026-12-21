## Where the alert appears

1. Add the game using the store’s normal **Add to cart** control.
2. Open the [Steam cart](https://store.steampowered.com/cart/) or [GOG checkout](https://www.gog.com/checkout).
3. Look above the cart items for **CrossLock cart check**. In 1.3.0, the notice is embedded above the cart items in an isolated extension panel. You can keep the extension popup closed. Store scripts can see the panel is present.

| You have the game on | You add it to | The panel can show |
| --- | --- | --- |
| Steam | GOG cart | **Items already in your Steam library** |
| GOG | Steam cart | **Items already in your GOG library** |

For example, add *CrossCode* to your GOG cart if it is already in your synced Steam library. When you open the cart, look for **CrossCode · Verified product match** below the heading.

![CrossLock banner showing CrossCode already in the Steam library](https://raw.githubusercontent.com/wiki/sev7enITA/crosslock/images/gog-cart-alert.png)

Example captured from a Chromium test with a synthetic library.

## When ownership data changes

CrossLock recognizes supported cart pages by their addresses and rechecks when cart items change. It compares with the Steam snapshot you synced or the GOG list you imported. Opening the cart does not sync an account. Public catalog lookups can help identify bundle contents.

The panel shows the date of the library sync or import. A no-match result only describes that saved snapshot. Recent purchases or titles absent from your GOG list can be missing. If the check is inconclusive, use the panel link to open CrossLock and sync Steam or import an updated GOG list. The open cart updates after the library changes.

The 1.3.0 signed-in tests on Vivaldi for macOS verified both directions without reloading the cart. Importing the GOG sample surfaced *Prey* (2017) as a **Verified product match** in Steam. Syncing Steam surfaced *Alien: Isolation* as a **Catalog match, edition unverified** in GOG.

## What to do next

- **Verified product match** means CrossLock matched the two store IDs and found the corresponding product in your saved library.
- **Possible overlap** means you should compare the title, edition, and included content across both stores.
- **Partial check**, an unavailable library, or a stale sync can leave products unchecked. Review the saved library date and confirm ownership directly when you are unsure.

The panel refreshes when the cart changes. Use the store’s controls to remove an item or continue with payment. If you see no CrossLock panel, confirm that you are in the browser profile where the extension is enabled and that your build includes cart alerts. See [Setup and sync](Setup-and-Sync).
