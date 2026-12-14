# Clerk.io for Hyvä (Magento 2)

Clerk for Hyvä by Davix makes the official Clerk.io extension (`clerk/magento2`) work on Hyvä themes. Clerk's storefront templates are written for Luma: they load jQuery and RequireJS, which Hyvä doesn't ship, so tracking, live search and the Powerstep popup quietly stop working. This module replaces those templates with Hyvä-friendly versions that use plain JavaScript and `fetch`.

It's free. Luma themes and the admin keep using Clerk's own templates, untouched.

- **Package:** `davix/module-clerk-hyva` · **Module:** `Davix_ClerkHyva` · **Version:** [1.0.0]
- **Tested with:** `clerk/magento2` 4.9.3
- **Repository:** [github.com/DavixHQ/magento2-clerk-hyva](https://github.com/DavixHQ/magento2-clerk-hyva)

## Key Features

- **Sales and basket tracking that works.** Form-key requests use `fetch` instead of jQuery. Basket tracking listens for Hyvä's `private-content-loaded` event, because Hyvä loads the cart with `fetch` and Clerk's original XHR intercept never fires.
- **Live search without jQuery.** The search script runs on plain DOM, with no `jquery/ui` or `domReady!`, and its attributes are escaped.
- **Powerstep after add to cart.** The popup opens from a `clerk-powerstep-show` window event. Hyvä's success message is read from the `mage-messages` cookie instead of Luma's markup.
- **A popup that closes.** The inline jQuery script and `onClick` are gone (scripts in injected HTML don't run). Closing is handled by event delegation.
- **Powerstep page buttons as links.** The `data-mage-init` redirect buttons on the "added to basket" page are plain links.
- **An upstream bug fixed.** The `currency_iso` typo in `currency_symbol_from_iso` is corrected, so currency symbols come through.
- **Nothing to configure.** It registers with `Hyva_CompatModuleFallback`, so Hyvä themes pick up the new templates automatically.

## What it changes

| Template | Change |
|---|---|
| `tracking.phtml` | `require(['jquery','mage/url'])` form-key AJAX → `fetch`; basket collection hooked to Hyvä's `private-content-loaded`; fixed upstream `currency_iso` typo in `currency_symbol_from_iso` |
| `livesearch.phtml` | `require(['jquery','jquery/ui','domReady!'])` → plain DOM; attributes escaped |
| `powerstep_script.phtml` | jQuery AJAX → `fetch`; Luma success-message check → Hyvä `mage-messages` cookie; jQuery `ajax:addToCart` → `clerk-powerstep-show` window event |
| `powerstep_popup.phtml` | Inline jQuery script and `onClick` removed; close handled by delegation |
| `added.phtml` | `data-mage-init` redirectUrl buttons → links |

Clerk templates not listed here are used as they are.

## Configuration

There's nothing to set. Configure Clerk as usual in **Stores > Configuration > Clerk > Configuration** with your API keys from my.clerk.io. This module only changes how Clerk's storefront scripts run on Hyvä.

## Installation

Install and configure `clerk/magento2` first.

### Option 1: Composer (recommended)

```bash
composer require davix/module-clerk-hyva
bin/magento module:enable Davix_ClerkHyva
bin/magento setup:upgrade
bin/magento cache:flush
```

### Option 2: Manual

1. Copy the module to `app/code/Davix/ClerkHyva`.
2. Run:
```bash
bin/magento module:enable Davix_ClerkHyva
bin/magento setup:upgrade
bin/magento cache:flush
```

In production mode, also run `bin/magento setup:di:compile` and `bin/magento setup:static-content:deploy`.

After installing, open a product page on your Hyvä storefront, add something to the basket and check that the Powerstep popup appears and the browser console shows no `require is not defined` errors.

## Custom add-to-cart

Hyvä's own add-to-cart opens the Powerstep popup for you. If your theme or another module adds to the cart with its own AJAX, open the popup yourself once the product is added:

```js
window.dispatchEvent(new CustomEvent('clerk-powerstep-show'));
```

## Compatibility & Requirements

- `clerk/magento2` (tested against 4.9.3)
- A Hyvä theme, with `hyva-themes/magento2-compat-module-fallback`
- Magento Open Source / Adobe Commerce: [2.4.x and later]
- PHP: [8.1 and later]

## Uninstall

```bash
bin/magento module:uninstall Davix_ClerkHyva
```

The module stores no data, so this only removes the templates. Clerk goes back to its own templates. `module:uninstall` only works for modules installed with Composer. For a copy in `app/code`, disable the module, delete the folder and flush the cache.

## Known Limitations

- Tested against Clerk 4.9.3. If a later Clerk release changes these templates, the Hyvä versions here won't include those changes until this module is updated. Check the changelog before upgrading Clerk.
- Only the five templates above are replaced. A Clerk template customised in your own theme overrides this module, so it needs the same changes.

## Troubleshooting

### 1. The console shows `require is not defined` or `jQuery is not defined`

Clerk's original templates are still being used.

**Fix:** check that `Davix_ClerkHyva` and `Hyva_CompatModuleFallback` are both enabled (`bin/magento module:status`), then flush the cache. Also check your theme doesn't override the same Clerk templates.

### 2. The Powerstep popup doesn't open

Your add-to-cart doesn't use Hyvä's own.

**Fix:** dispatch the `clerk-powerstep-show` event after the product is added (see [Custom add-to-cart](#custom-add-to-cart)), and check Powerstep is switched on in Clerk's settings.

### 3. Basket tracking doesn't reach Clerk

**Fix:** check the browser's network tab after adding to the basket. Hyvä loads the cart through customer section data, and tracking runs when `private-content-loaded` fires. If a module stops that event firing, basket tracking won't run either.

### 4. Changes don't show

**Fix:**
```bash
bin/magento setup:upgrade
bin/magento setup:di:compile      # production mode
bin/magento cache:flush
```

## FAQ

### Q: Does it change anything on Luma?

**A:** No. The templates are only used on Hyvä themes. Luma themes and the admin use Clerk's originals.

### Q: Do I need to change any Clerk settings?

**A:** No. Your API keys and every Clerk setting stay as they are.

### Q: Is it free?

**A:** Yes. Issues and pull requests are welcome.

### Q: Is this made by Clerk.io?

**A:** No. It's an independent compatibility module by [Davix](https://davix.uk). Clerk.io and Hyvä are trademarks of their owners.

## About Davix

Davix builds and fixes Magento 2 and WordPress extensions. See our other modules, including the free AgentIQ for AI agent readiness, at [davix.uk](https://davix.uk/shop/).

---
Released under the [MIT License](LICENSE). The templates are adapted from Clerk.io's MIT-licensed [clerk-magento2](https://github.com/clerkio/clerk-magento2) extension. © Davix.
