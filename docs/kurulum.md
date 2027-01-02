---
sidebar_position: 2
title: Installation
slug: /installation
---

# Installation and requirements

## Requirements

| Requirement | Minimum version |
|---|---|
| WordPress | 7.0 |
| PHP | 8.2 |
| WooCommerce | 11.1 |

On an older WordPress or PHP, WordPress does not install the update and your current version keeps working. On an older WooCommerce, update WooCommerce before you update this plugin.

This is the only page on this site that states these floors — see them here, not elsewhere.

## Install the plugin

1. Upload the `mhm-currency-switcher` folder to `/wp-content/plugins/`, or install it directly from the WordPress plugin screen.
2. Activate it from the **Plugins** menu.
3. Make sure WooCommerce is installed and active — the plugin does nothing without it, and shows an admin notice saying so.
4. Go to **WooCommerce > MHM Currency**.

You need the `manage_woocommerce` capability to see the settings screen (the Shop manager and Administrator roles have it by default).

## What you get right after activation

- **The currency list starts empty.** No currencies are pre-added; you add the ones you want.
- Geolocation detection starts **off** (since 2.2.0). Working out a visitor's country from their IP address is data processing, so it's left for you to switch on deliberately. Stores that upgrade keep whatever they had already chosen.
- The switcher's appearance starts with these defaults: flag **on**, symbol **on**, code **on**, currency name **off**, size **Medium**.
- Cache compatibility mode starts **on** — see [Advanced settings](/docs/advanced-settings) for what that does.

Your store's base currency always comes from WooCommerce's own settings (**WooCommerce > Settings > General > Currency options**). You cannot add the base currency to the plugin's currency list — it is already the conversion's starting point.

## The five settings tabs

| Tab | What it holds |
|---|---|
| **Manage Currencies** | The currency list: rate, fee, rounding, ordering |
| **Display Options** | The switcher's appearance and the product price widget |
| **Advanced** | Geolocation, the automatic rate-update schedule, and cache compatibility |
| **How to use** | Copyable snippets for every place the switcher can be placed on your site |
| **About** | The plugin version, with links to the documentation, support and source code |

Unsaved changes show a bar at the top of the screen. **Save Changes** appears both in that bar and at the bottom of the page, and saves all tabs in one request.

## Languages

The plugin ships in English, Turkish, German, Spanish, French, Italian, Brazilian Portuguese, Dutch and Polish, and on a site in one of these languages the whole plugin appears in that language on every supported WordPress version (7.0 and later). When WordPress.org has a language pack for your language, the pack takes precedence, and the plugin's own translation fills any text the pack does not have yet. Translations into other languages are made on [translate.wordpress.org](https://translate.wordpress.org/projects/wp-plugins/mhm-currency-switcher/), where anyone with a WordPress.org account can contribute.

The full FAQ is on the [FAQ](/docs/faq) page; the full list of known limits is
on the [Known limits](/docs/known-limits) page.
