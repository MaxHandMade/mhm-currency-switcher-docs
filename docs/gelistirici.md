---
sidebar_position: 12.5
title: For developers
slug: /developers
---

# For developers

*Since 2.4.0.* The plugin offers four global functions for other plugins that need to convert an amount from the shop's base currency, and one filter for plugins that price products themselves. They exist only while WooCommerce is active.

The promise is this: `mhmcs_convert()` uses the same rate, fee and rounding rule as the storefront does for a cart line. It does not promise bit-identical floating-point results, and quantity, tax and WooCommerce's own total rounding stay in your own formula. The API converts an amount; it knows nothing about a product's [per-product fixed price](/docs/fixed-prices).

## The four functions

```php
mhmcs_convert( float $amount, string $to ): float
mhmcs_can_convert( string $to ): bool
mhmcs_get_rate( string $to ): float
mhmcs_get_decimals( string $currency ): int
```

Currency codes are trimmed and upper-cased. A code that is not three letters is treated as an unknown currency.

- `mhmcs_convert()` converts a base-currency amount to the target currency, with the effective rate (fee included) and the currency's rounding rule. The base currency returns the amount unchanged and zero returns `0.0`. The result is not rounded to the currency's decimals; use `mhmcs_get_decimals()` for that.
- `mhmcs_can_convert()` says whether the currency can be converted to. It is true for the base currency, and otherwise only for a currency that is configured, enabled and has a usable rate. It never throws.
- `mhmcs_get_rate()` returns the effective rate (fee included) that the plugin records on an order as `_mhmcs_exchange_rate`. The base currency is `1.0`.
- `mhmcs_get_decimals()` returns how many decimals the currency's prices are shown with: the currency's own setting (0 included), or WooCommerce's `woocommerce_price_num_decimals` option when the currency has none and for the base currency. A currency that is configured but disabled still answers, because decimals are a formatting fact, not permission to sell.

## Exceptions

`mhmcs_convert()`, `mhmcs_get_rate()` and `mhmcs_get_decimals()` throw `MhmCurrencySwitcher\Api\ConversionUnavailable` (a `RuntimeException`, not final, so you can mock it in tests) when the currency cannot be used. `get_reason()` returns the reason:

| Reason | Meaning |
|---|---|
| `unknown_currency` | The code is not configured, or is not a three-letter code. |
| `disabled` | The currency is configured but not enabled. |
| `no_usable_rate` | The rate is zero or below, or the fee brings the effective rate there. |
| `not_finite` | The converted amount is infinite or not a number. |
| `stale_base` | *Since 2.4.1.* The rate was entered, or last synced, against an earlier base currency. It is not used until it is synced again or confirmed, because it would give a wrong amount. |

The set of reasons is open. A later version may add reasons, so treat a reason you do not know as a plain "cannot convert". The message is English, meant for developers, and contains only a normalised three-letter code, never arbitrary caller input.

`mhmcs_convert()` also throws `InvalidArgumentException` when the amount is negative, `NAN` or `INF`. `mhmcs_get_decimals()` throws `unknown_currency` for a currency that has been removed from the list, so catch it if you ask about the decimals of an old order's currency.

## Detecting the API

The functions are defined at `plugins_loaded` priority 10. Check for them at priority 11 or later; earlier, `function_exists()` returns false and it looks as if the plugin were absent.

```php
add_action( 'plugins_loaded', function () {
    if ( ! function_exists( 'mhmcs_convert' ) ) {
        return; // Currency Switcher (2.4.0 or later) is not active.
    }

    try {
        $converted = mhmcs_convert( (float) $product->get_price(), 'EUR' );
        $decimals  = mhmcs_get_decimals( 'EUR' );
        $price     = round( $converted, $decimals );
    } catch ( \MhmCurrencySwitcher\Api\ConversionUnavailable $e ) {
        // Sell in the base currency only: $e->get_reason() says why.
    }
}, 11 );
```

In a real integration the call goes where you need the amount, not inside the `plugins_loaded` callback; the callback above only shows the detection and the priority.

## Amounts, rates and rounding

- `$amount` is a float. WooCommerce prices are strings, so cast them yourself with `(float) $product->get_price()`. From a file that declares `strict_types=1`, passing a string is a `TypeError`.
- Give the base amount as a float with at most 6 decimals. That is how the storefront hands a cart line its base price, and it is the path the plugin's guarantee describes.
- A negative amount is rejected. Convert its magnitude and put the sign back yourself, as the plugin does for fees.
- The rate is information. `mhmcs_convert()` is not always `amount × mhmcs_get_rate()`, because the currency's rounding rule applies on top. Use `mhmcs_convert()` for an amount.
- Within one request, an exchange-rate sync can change the rate between two calls. If you need several amounts to agree, make the calls one after another.

## Conversion API or the `mhmcs_should_convert` filter?

They answer different questions. `mhmcs_can_convert( 'EUR' )` asks "can this shop sell in EUR at all", which depends on the currency list and its rates only. The `mhmcs_should_convert` filter asks "should this request's prices be converted", which depends on the request (admin, REST, cache mode). The API ignores the visitor's cookie and the request context; it always answers for the shop.

## Limits

- Multisite: calling the API after `switch_to_blog()` is not supported. The plugin loads the currency list once per request, so it keeps describing the site the request started on.
- If the shop's base currency is changed in WooCommerce, the API follows the storefront's current rule for the new base. Since 2.4.1 a currency whose rate is still based on the earlier base is unavailable (`stale_base`) until its rate is synced or confirmed against the new one; see [When your store's base currency changes](/docs/managing-currencies#base-currency-change).
- The base is the `woocommerce_currency` option read with `get_option()`, so an `option_woocommerce_currency` filter applies. `get_woocommerce_currency()` is the currency being displayed, which on a cacheable page is the base even when the visitor chose another currency.

## The `mhmcs_use_fixed_price` filter

A [per-product fixed price](/docs/fixed-prices) replaces the converted price. A plugin that sets the price on each cart line itself, such as a booking product whose amount differs per booking, can opt a product out so its base price is converted at the exchange rate instead:

```php
add_filter( 'mhmcs_use_fixed_price', function ( $use, $product_id, $currency, $price ) {
    return my_plugin_owns_product( $product_id ) ? false : $use;
}, 10, 4 );
```

Arguments: `bool $use` (default `true`), `int $product_id` (product or variation), `string $currency` (the currency being priced) and `float $price` (the fixed price that would be used). Only a strict `false` opts out. The filter is asked only when a fixed price exists, and it applies wherever the plugin reads a fixed price: shop prices, variations, the `wc/v3` REST API and the product widget.

Keep the answer stable for a product: WooCommerce caches a variable product's price range per currency, and a changed answer shows there only once that cache is rebuilt. Do not call `$product->get_price()` from your callback, because it runs this filter again.
