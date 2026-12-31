---
sidebar_position: 12
title: "REST API-referentie"
---

# REST API-referentie

**Namespace:** `mhmcs/v1` · **Basis-URL:** `/wp-json/mhmcs/v1/`

De meeste sites roepen deze nooit rechtstreeks aan — de valutawisselaar, de productwidget en de cachecompatibiliteitsmodus gebruiken ze allemaal automatisch. Ze staan hier voor iedereen die een integratie bouwt of een cache-opzet debugt.

## Openbare endpoints

### GET `/rates` — verwijderd

*Verwijderd in 2.1.0.* Het openbare, niet-geauthenticeerde endpoint `/mhmcs/v1/rates` is verdwenen en heeft geen vervanging — het dupliceerde informatie die de pagina al in haar prijzen toont. De geauthenticeerde routes `/rates/sync` en `/rates/preview` die het instellingenscherm gebruikt, worden hierdoor niet beïnvloed.

### POST `/convert`

*Sinds 1.1.0.* Dit is wat de browser automatisch aanroept wanneer de [cachecompatibiliteitsmodus](/docs/advanced-settings) aan staat — het vraagt de echte prijzen op van alle producten die gemarkeerd zijn op een pagina die verder in de basisvaluta in de cache staat. Stuur `product_ids` (maximaal 50 per verzoek; de server dwingt deze limiet af, ongeacht wat je stuurt) en optioneel een `currency`; laat die weg om de server de valuta van de bezoeker voor je te laten [detecteren](/docs/currency-detection). Het antwoord geeft terug welke valuta is gebruikt en de geprijsde HTML voor elke ID:

```json
{
    "currency": "EUR",
    "detected": false,
    "prices": { "101": "<span class=\"woocommerce-Price-amount amount\">€13,68</span>" }
}
```

`detected` is alleen `true` wanneer de server zelf de valuta heeft bepaald (geolocatie is gelukt, zonder dat er een `currency` in het verzoek is meegestuurd) — het is `false` bij een expliciete `currency`, en `false` wanneer ook de detectie niets opleverde. Dit is belangrijk omdat het schrijven van de cookie door de browser zelf hiervan afhangt: `price-converter.js` slaat de cookie alleen op wanneer `detected: true`, zodat een mislukte detectie niet wordt vastgezet op de basisvaluta en de geolocatie bij de volgende pagina van de bezoeker opnieuw wordt geprobeerd.

Het is bewust niet geauthenticeerd — de pagina's die het bedient worden gelezen door uitgelogde bezoekers die geen nonce kunnen meesturen — maar het is strikt afgebakend: alleen productie-HTML die al openbaar is, er wordt niets aan de serverkant weggeschreven, en er geldt een limiet per adres van **120 verzoeken per minuut**, aan te passen via de filter `mhmcs_convert_rate_limit`. Wie daaroverheen gaat, krijgt `429` terug met een `Retry-After`-header. Voor de volledige uitleg waarom het zo is opgezet, zie de vraag ["Is er een limiet op hoe vaak het conversie-endpoint kan worden aangeroepen?"](/docs/faq) in onze FAQ.

## Beheer-endpoints

> Voor al deze endpoints is de capability `manage_woocommerce` vereist. Het instellingenscherm zelf is een client van precies deze routes.

| Methode | Endpoint | Wat het doet |
|---|---|---|
| GET | `/settings` | Plugin-instellingen ophalen |
| POST | `/settings` | Plugin-instellingen opslaan |
| GET | `/currencies` | De basisvaluta en de geconfigureerde valuta's ophalen |
| POST | `/currencies` | Valuta's opslaan |
| POST | `/currencies/confirm-rate` | Eén opgeslagen handmatige koers markeren als correct voor de huidige basisvaluta *(2.4.1)* |
| POST | `/rates/sync` | Koersen ophalen en bijwerken vanuit de bron |
| GET | `/rates/preview` | Ruwe en effectieve koers per valuta |
| POST | `/rates/preview` | Hetzelfde, voor een ingediende (niet-opgeslagen) configuratie — slaat niets op |
| POST | `/cache-notice/snooze-anomaly` | De beheermelding over cache-afwijkingen uitstellen *(2.1.0)* |
| POST | `/cache-notice/snooze-fragments` | De beheermelding over cachefragmenten uitstellen *(2.1.0)* |

## Valuta in de product-API van WooCommerce

Voeg een parameter `currency` toe aan de eigen product-endpoints van WooCommerce om omgerekende prijzen terug te krijgen:

```bash
curl https://yourstore.com/wp-json/wc/v3/products?currency=EUR
```

`price`, `regular_price` en `sale_price` worden omgerekend teruggegeven, en er wordt een veld `currency_code` toegevoegd. Laat je de parameter weg, of stuur je een valuta die je winkel niet aanbiedt, dan wordt het antwoord vastgezet op je basisvaluta — zodat het antwoord alleen van het verzoek afhangt, nooit van de cookies van de aanroeper.

De volledige FAQ staat op de pagina [FAQ](/docs/faq); de volledige lijst met bekende beperkingen staat
op de pagina [Bekende beperkingen](/docs/known-limits).
