---
slug: currency-switcher-v2.4.0-release
title: "Currency Switcher 2.4.0 — a conversion API for other plugins"
authors: [maxhandmade]
tags: [release, currency-switcher]
date: 2026-12-05T12:00
---

2.4.0 lets other plugins convert amounts with your shop's own rates, and lets them opt a product out of its fixed price. Paying for an existing order now keeps the currency the order was placed in. There is nothing to configure.

{/* truncate */}

## A conversion API for other plugins

A plugin that shows or charges its own amounts, such as a booking or rental plugin, can now convert them with four functions: `mhmcs_convert()`, `mhmcs_can_convert()`, `mhmcs_get_rate()` and `mhmcs_get_decimals()`. `mhmcs_convert()` uses the same rate, fee and rounding rule as your storefront applies to a cart line, so the amount another plugin shows matches what the cart charges. A currency that cannot be sold in is refused with a reason instead of a wrong number. The details are on the new [For developers](/docs/developers) page.

## Another plugin can opt a product out of its fixed price

A [per-product fixed price](/docs/fixed-prices) replaces the converted price. That is right for an ordinary product, but not for a product whose amount another plugin sets on each cart line, such as a booking whose price differs per booking. The new `mhmcs_use_fixed_price` filter lets that plugin say "convert this product's price at the exchange rate instead". Nothing changes unless a plugin uses the filter.

## Paying for an existing order keeps its currency

When an order that already exists is paid through the block checkout, for example from a payment link opened on another device or an order another plugin created in a set currency, the plugin used to record the paying visitor's currency on it. The order's recorded currency and rate could then disagree with its totals. The order now keeps the currency it was placed in. The ordinary checkout is unchanged.

## Also in this release

The About tab now lists all four languages this documentation is written in: English, Turkish, German and Spanish.

[2.4.0 on GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.4.0)
