---
slug: currency-switcher-v2.5.0-release
title: "Currency Switcher 2.5.0 — more exact small rates and five new languages"
authors: [maxhandmade]
tags: [release, currency-switcher]
date: 2027-01-02T12:00
---

2.5.0 makes small exchange rates more exact, shows what a fixed fee really does, and adds five languages. It also raises the minimum versions, so read the next section first.

{/* truncate */}

## Before you update

2.5.0 needs **WordPress 7.0, WooCommerce 11.1 and PHP 8.2** or later.

- **On an older WordPress or PHP,** WordPress does not install the update. Your current version keeps working.
- **On an older WooCommerce,** update WooCommerce first, then this plugin.

## Small rates are more exact

If your store's base currency is weak, its rates are small numbers, and the rate source gives only about three digits for them. With Turkish lira as the base, one lira came back as 0.0193 US dollars instead of 0.01933. The plugin now also asks for the US dollar table and works out the missing digits from it. There is nothing to set; the next sync does it. See [Syncing rates](/docs/managing-currencies).

## See what a fixed fee does

A fixed fee is added to the exchange rate, not to the price. On a small rate that makes a big difference: a fee of 1 on a rate of 0.0193 makes prices about 53 times as high. **Manage Currencies** now shows the sum under the fee and warns you when prices rise steeply. The calculation itself has not changed.

## Five more languages

The plugin now also comes in French, Italian, Brazilian Portuguese, Dutch and Polish. These are machine translations that a native speaker has not reviewed yet. You can correct them on [translate.wordpress.org](https://translate.wordpress.org/projects/wp-plugins/mhm-currency-switcher/).

## Fixes

- After the base currency changed, a product with variations could keep showing its old price range. The cart always charged the right price.
- In Storefront's menu, the currency list could open outside the screen.
- In Astra's menu, the currency list was several times too tall.
- On a phone, the last settings tab was outside the screen.

[2.5.0 on GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.5.0)
