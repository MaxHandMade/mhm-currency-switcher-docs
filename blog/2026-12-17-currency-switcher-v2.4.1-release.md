---
slug: currency-switcher-v2.4.1-release
title: "Currency Switcher 2.4.1 — no wrong prices after a base currency change"
authors: [maxhandmade]
tags: [release, currency-switcher]
date: 2026-12-17T12:00
---

2.4.1 protects your prices when the store's base currency changes: a currency whose rate still belongs to the old base is hidden until that rate is updated. The plugin is also tested with WordPress 7.2.

{/* truncate */}

## A currency with an outdated rate is hidden, not shown with a wrong price

Every exchange rate is based on your store's base currency. If you changed the base currency in WooCommerce, the old rates stayed in use until they were updated, and converted prices were wrong in the meantime. Now every rate remembers its base. When the base changes, the plugin hides each currency whose rate belongs to the old one, and visitors see prices in the new base currency. Existing orders are not affected.

Automatic rates come back with a sync that runs on its own shortly after the change, or at once when you click **Sync rates now**. Manual rates come back when you enter the new rate, or confirm with one click that the number is already right. A notice in the admin and the **Manage Currencies** tab show what is waiting. The steps are under [When your store's base currency changes](/docs/managing-currencies#base-currency-change).

## Before you update

- **If you changed your base currency earlier and no sync has run since,** your automatic currencies are hidden right after the update. Their prices were already wrong. Click **Sync rates now** to bring them back.
- **If you changed it while running 2.4.0 and a sync has run since,** check your manual rates yourself. The plugin cannot tell that they were entered against the old base. See [Known limits](/docs/known-limits#manual-rates-before-241).

If you have never changed your base currency, nothing looks different.

## For developers

The [conversion API](/docs/developers) reports such a currency as unavailable with the new reason `stale_base`. If your plugin already treats an unknown reason as "cannot convert", there is nothing to change.

[2.4.1 on GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.4.1)
