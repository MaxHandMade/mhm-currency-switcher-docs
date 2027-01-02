---
slug: currency-switcher-v2.5.0-release
title: "Currency Switcher 2.5.0 — nauwkeurigere kleine koersen en vijf nieuwe talen"
authors: [maxhandmade]
tags: [release, currency-switcher]
date: 2027-01-02T12:00
---

2.5.0 maakt kleine wisselkoersen nauwkeuriger, laat zien wat een vaste opslag echt doet en voegt vijf talen toe. Ook de minimale versies gaan omhoog, dus lees eerst het volgende onderdeel.

{/* truncate */}

## Voordat je bijwerkt

2.5.0 heeft **WordPress 7.0, WooCommerce 11.1 en PHP 8.2** of hoger nodig.

- **Bij een oudere versie van WordPress of PHP** installeert WordPress de update niet. Je huidige versie blijft werken.
- **Bij een oudere versie van WooCommerce** werk je eerst WooCommerce bij en daarna deze plugin.

## Kleine koersen zijn nauwkeuriger

Als je winkel een zwakke basisvaluta heeft, zijn de koersen kleine getallen en geeft de koersbron daarvoor maar ongeveer drie cijfers. Met de Turkse lira als basis kwam één lira terug als 0.0193 Amerikaanse dollar in plaats van 0.01933. De plugin vraagt nu ook de dollartabel op en berekent daaruit de ontbrekende cijfers. Je hoeft niets in te stellen; de volgende synchronisatie doet het. Zie [Valuta's beheren](/docs/managing-currencies).

## Zie wat een vaste opslag doet

Een vaste opslag wordt bij de wisselkoers opgeteld, niet bij de prijs. Bij een kleine koers maakt dat veel uit: een opslag van 1 bij een koers van 0.0193 maakt prijzen ongeveer 53 keer zo hoog. **Valuta's beheren** toont nu de som onder de opslag en waarschuwt je als prijzen sterk stijgen. De berekening zelf is niet veranderd.

## Vijf extra talen

De plugin is er nu ook in het Frans, Italiaans, Braziliaans-Portugees, Nederlands en Pools. Dit zijn machinevertalingen die nog niet door een moedertaalspreker zijn nagekeken. Correcties kun je voorstellen op [translate.wordpress.org](https://translate.wordpress.org/projects/wp-plugins/mhm-currency-switcher/).

## Oplossingen

- Na een wijziging van de basisvaluta kon een product met variaties zijn oude prijsbereik blijven tonen. De winkelwagen rekende altijd de juiste prijs.
- In het menu van Storefront kon de valutalijst buiten het scherm openen.
- In het menu van Astra was de valutalijst meerdere keren te hoog.
- Op een telefoon viel het laatste instellingentabblad buiten het scherm.

[2.5.0 op GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.5.0)
