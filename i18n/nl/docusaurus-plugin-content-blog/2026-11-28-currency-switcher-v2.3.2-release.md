---
slug: currency-switcher-v2.3.2-release
title: "Currency Switcher 2.3.2 — nettere kolomkoppen, getest met WooCommerce 11.3"
authors: [maxhandmade]
tags: [release, currency-switcher]
date: 2026-11-28T12:00
---

2.3.2 is een kleine onderhoudsrelease. Lange kolomkoppen op het tabblad Valuta's beheren worden nu tussen lettergrepen afgebroken, en de plugin is getest met WooCommerce 11.3. Er valt niets in te stellen.

{/* truncate */}

## Kolomkoppen worden tussen lettergrepen afgebroken

Als een kolomkop op het tabblad **Valuta's beheren** te lang is voor zijn kolom, loopt hij door op een tweede regel. Tot nu toe werd hij afgebroken bij de letter die toevallig de rand bereikte, bijvoorbeeld het Duitse "Reihenfolge" (Volgorde), dat werd gesplitst als "Reihenf / olge". Nu wordt hij tussen lettergrepen afgebroken en wordt er een afbreekstreepje toegevoegd: "Reihen- / folge". Engelse en Turkse kolomkoppen passen, net als voorheen, op één regel.

## Getest met WooCommerce 11.3

De geautomatiseerde tests zijn uitgevoerd met WooCommerce 11.3.1 op WordPress 7.1.5, met en zonder HPOS, en zijn geslaagd. In de header "WC tested up to" van de plugin staat nu 11.3.

[2.3.2 op GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.3.2)
