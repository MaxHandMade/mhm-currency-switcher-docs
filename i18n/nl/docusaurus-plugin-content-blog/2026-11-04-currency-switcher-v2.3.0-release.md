---
slug: currency-switcher-v2.3.0-release
title: "Currency Switcher 2.3.0 — een valutawisselaar die met het toetsenbord werkt, en omgerekende prijzen die de echte prijs volgen"
authors: [maxhandmade]
tags: [release, currency-switcher]
date: 2026-11-04T02:30
---

2.3.0 maakt de valutawisselaar bruikbaar met het toetsenbord, verbergt de omgerekende prijzen wanneer de eigen prijs van een product verborgen is en laadt minder op pagina's die de valutawisselaar niet nodig hebben. Ook wordt de minimaal vereiste WooCommerce-versie verhoogd naar 9.1, dus controleer je WooCommerce-versie voordat je bijwerkt.

{/* truncate */}

## WooCommerce 9.1 of hoger

De plugin gaf eerder aan WooCommerce 7.4 te ondersteunen, maar dat werd nergens getest. Het minimum is nu de oudste WooCommerce-versie die de geautomatiseerde tests van de plugin daadwerkelijk installeren: **9.1**. Draait je winkel op WooCommerce 7.4–9.0, werk dan eerst WooCommerce bij. De volledige lijst met vereisten staat op de [installatiepagina](/docs/installation).

## De valutawisselaar werkt met het toetsenbord

Je kon de valutawisselaar met Tab bereiken en met Enter openen, maar met geen enkele toets kon je een valuta kiezen. Nu openen **Enter**, **Spatie**, **↓** of **↑** de lijst bij de huidige valuta. Met **↑ ↓ Home End** beweeg je door de lijst, met **Enter** of **Spatie** kies je een valuta en met **Escape** sluit je de lijst zonder iets te wijzigen. De toetsenbordfocus krijgt een omlijning, ook wanneer de valutawisselaar in een navigatiemenu staat, waar die eerder onzichtbaar was. Dit werkt hetzelfde in de shortcode, de Elementor-widget en het menu-item. Zie [Weergaveopties](/docs/display-options).

## Omgerekende prijzen worden verborgen als de prijs verborgen is

Als een thema of plugin de prijs van een product verborg (een catalogus- of onderhoudsmodus, 'log in om prijzen te zien'), verdween de prijs van WooCommerce, maar bleven de omgerekende prijzen eronder staan. De productprijs-widget volgt nu de eigen prijs van het product. Wanneer de prijs verborgen is of vervangen door een bericht, verdwijnen de omgerekende prijzen ook. Wanneer een plugin alleen iets aan de prijs toevoegt, zoals een opmerking 'inclusief btw', blijven ze staan.

## Minder te laden waar de valutawisselaar niet wordt gebruikt

Wanneer prijzen op je server worden omgerekend (cachecompatibiliteit uit, ingelogde klanten, de winkelwagen en de afrekenpagina), wordt het script van de valutawisselaar nu alleen geladen op pagina's die een valutawisselaar tonen. Waar de browser prijzen omrekent (cachecompatibiliteit aan, wat de standaard is, voor bezoekers die niet zijn ingelogd, buiten de winkelwagen en de afrekenpagina), verandert er niets.

[2.3.0 op GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.3.0)
