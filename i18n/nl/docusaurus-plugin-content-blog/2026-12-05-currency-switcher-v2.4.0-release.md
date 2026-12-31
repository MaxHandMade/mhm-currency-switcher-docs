---
slug: currency-switcher-v2.4.0-release
title: "Currency Switcher 2.4.0 — een conversie-API voor andere plugins"
authors: [maxhandmade]
tags: [release, currency-switcher]
date: 2026-12-05T12:00
---

2.4.0 laat andere plugins bedragen omrekenen met de eigen koersen van je winkel en laat ze een product uitsluiten van de vaste prijs. Bij het betalen van een bestaande bestelling blijft nu de valuta behouden waarin de bestelling is geplaatst. Je hoeft niets in te stellen.

{/* truncate */}

## Een conversie-API voor andere plugins

Een plugin die eigen bedragen toont of in rekening brengt, zoals een boekings- of verhuurplugin, kan die nu omrekenen met vier functies: `mhmcs_convert()`, `mhmcs_can_convert()`, `mhmcs_get_rate()` en `mhmcs_get_decimals()`. `mhmcs_convert()` gebruikt dezelfde koers, opslag en afrondingsregel die je winkel toepast op een winkelwagenregel, zodat het bedrag dat een andere plugin toont overeenkomt met wat de winkelwagen in rekening brengt. Een valuta waarin niet verkocht kan worden, wordt geweigerd met een reden in plaats van met een verkeerd getal. De details staan op de nieuwe pagina [Voor ontwikkelaars](/docs/developers).

## Een andere plugin kan een product uitsluiten van de vaste prijs

Een [vaste prijs per product](/docs/fixed-prices) vervangt de omgerekende prijs. Dat klopt voor een gewoon product, maar niet voor een product waarvan een andere plugin het bedrag per winkelwagenregel instelt, zoals een boeking waarvan de prijs per boeking verschilt. Met het nieuwe filter `mhmcs_use_fixed_price` kan die plugin aangeven: "reken de prijs van dit product in plaats daarvan om tegen de wisselkoers". Er verandert niets, tenzij een plugin het filter gebruikt.

## Bij het betalen van een bestaande bestelling blijft de valuta behouden

Wanneer een bestelling die al bestaat via de blok-checkout wordt betaald, bijvoorbeeld via een betaallink die op een ander apparaat is geopend of een bestelling die een andere plugin in een vaste valuta heeft aangemaakt, legde de plugin voorheen de valuta van de betalende bezoeker erop vast. De vastgelegde valuta en koers van de bestelling konden dan niet overeenkomen met de totalen. De bestelling behoudt nu de valuta waarin ze is geplaatst. De gewone checkout is ongewijzigd.

## Ook in deze release

Het tabblad Over toont nu alle vier de talen waarin deze documentatie is geschreven: Engels, Turks, Duits en Spaans.

[2.4.0 op GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.4.0)
