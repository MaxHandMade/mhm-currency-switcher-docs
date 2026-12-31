---
slug: currency-switcher-v2.2.0-release
title: "Currency Switcher 2.2.0 — IP-adressen van bezoekers verlaten je server niet meer"
authors: [maxhandmade]
tags: [release, currency-switcher, privacy, geolocation]
date: 2026-09-07T13:25
---

2.2.0 is een privacyoplossing. In een winkel zonder lokale MaxMind-database kon geolocatie het IP-adres van elke nieuwe bezoeker naar een externe geolocatiedienst sturen. Dat kan niet meer. Geolocatie staat bij nieuwe installaties bovendien standaard uit. Vertrouw je erop, lees dan de laatste sectie: in sommige winkels is er nu één instelling nodig om het te laten blijven werken.

{/* truncate */}

## Wat er is veranderd

Om de valuta van een bezoeker te detecteren, vraagt de plugin WooCommerce in welk land de bezoeker zich bevindt. Als WooCommerce geen lokale MaxMind-database had, kon die vraag terugvallen op een externe geolocatiedienst, die het IP-adres van de bezoeker ontving. De eigen winkelcode van WooCommerce schakelt die terugval uit; deze plugin riep dezelfde functie aan met de standaardwaarden, waardoor de terugval voor deze functie aan bleef. 2.2.0 schakelt hem nu ook uit. Detectie gebruikt nu alleen de landheader van CloudFlare of een MaxMind-database op je eigen server — **niets over de bezoeker verlaat je server**.

## Geolocatie staat bij nieuwe installaties uit

Het bepalen van het land van een bezoeker aan de hand van het IP-adres is gegevensverwerking, dus bij een nieuwe installatie is het nu iets wat je bewust inschakelt, op het tabblad **Geavanceerd**. **Winkels die updaten behouden de instelling die ze al hadden** — er wordt niets voor je uitgeschakeld.

## ⚠️ Als je geolocatie gebruikt zonder CloudFlare of MaxMind

Detectie vindt nu niets in plaats van een externe dienst te raadplegen, en bezoekers houden je basisvaluta totdat ze zelf een valuta kiezen. Wil je de functie behouden, voeg dan een gratis MaxMind GeoLite2-licentiesleutel toe onder **WooCommerce > Instellingen > Integratie > MaxMind-geolocatie**. WooCommerce downloadt dan de database en houdt die up-to-date, en elke opzoeking gebeurt op je eigen server. Het tabblad Geavanceerd vermeldt nu wat geolocatie nodig heeft, of het nu is ingeschakeld of niet. Details: [Geavanceerde instellingen](/docs/advanced-settings) en [Valutadetectie](/docs/currency-detection).

[2.2.0 op GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.2.0)
