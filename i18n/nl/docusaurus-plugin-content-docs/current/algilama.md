---
sidebar_position: 9
title: "Valutadetectie"
slug: /currency-detection
---

# Valutadetectie

Elke plek op de site waar prijzen verschijnen — paginaweergaven, de winkelwagen, het convert-endpoint — bepaalt de valuta van de bezoeker via exact dezelfde keten van vier stappen, in deze volgorde:

1. **Cookie** — hoogste prioriteit.
2. **URL-parameter** (`?currency=EUR`).
3. **Geolocatie** — alleen als die is ingeschakeld onder [Geavanceerde instellingen](/docs/advanced-settings).
4. **Basisvaluta** — de terugval.

Een code die bij een stap wordt gevonden, wordt verworpen (en de keten gaat verder), tenzij het de basisvaluta van de winkel is of een valuta die je hebt ingeschakeld. Er is precies één implementatie van deze regel, gedeeld door elke aanroeper — geen enkele pagina of endpoint heeft een eigen kopie die er ongemerkt van zou kunnen afwijken.

## Cookie

Deze cookie wordt op **drie** verschillende plekken geschreven — als een bezoeker vastzit in de verkeerde valuta, hangt de oplossing af van welke daarbij betrokken is:

1. **Keuze in de wisselaar.** Als een bezoeker een valuta kiest in de keuzelijst, schrijft de browser (`switcher.js`) de cookie zelf.
2. **Geolocatie, server-side.** `detect_from_geolocation()` zet wat het vindt in de wachtrij, en `prime_currency_cookie()` — gekoppeld aan `template_redirect`, prioriteit 0 — schrijft het naar de cookie, **tenzij de huidige weergave er een is die een paginacache op het punt staat op te slaan.** Bij een cachebare weergave (cachecompatibiliteitsmodus aan, bezoeker uitgelogd, elke front-end pagina behalve de winkelwagen-, afreken- of accountpagina — en geen pagina waarop een thema of plugin de winkelwagenconstante van WooCommerce definieert, zie de [FAQ](/docs/faq)) wordt deze schrijfactie bewust overgeslagen: als die daar zou plaatsvinden, zou de via geolocatie bepaalde valuta van één bezoeker in de gecachete HTML terechtkomen en aan iedereen worden getoond die die pagina daarna laadt.
3. **Geolocatie, client-side.** Precies bij de cachebare weergaven waarbij stap 2 zich terugtrekt, roept de browser zelf het [convert-endpoint](/docs/rest-api) aan; als het antwoord `detected: true` teruggeeft, schrijft `price-converter.js` in plaats daarvan de cookie. Stap 2 en 3 vullen elkaar aan en overlappen niet — bij een bepaalde weergave wordt er altijd maar één van beide uitgevoerd.

Alle drie schrijven ze dezelfde attributen (30 dagen, `path=/`, `SameSite=Lax`, `Secure` alleen op HTTPS) — bewust gelijk gehouden tussen twee aparte scripts en de PHP-kant, omdat één afwijkend attribuut betekent dat de keuze van een bezoeker ongemerkt niet meer wordt bewaard in de ene modus, maar wel in de andere.

| Eigenschap | Waarde |
|---|---|
| Naam | `mhmcs_currency` |
| Levensduur | 30 dagen |
| Pad | `/` (hele site) |
| Secure | Ja, op HTTPS-sites |
| SameSite | Lax |
| HttpOnly | Nee |

## URL-parameter

Als je `?currency=EUR` aan een link toevoegt, wordt er een valuta gekozen voor die paginaweergave:

```
https://yourstore.com/product-page/?currency=EUR
https://yourstore.com/shop/?currency=USD
```

Handig voor campagnelinks. De parameter is **alleen-lezen** voor dat verzoek — er wordt bewust geen cookie geschreven, dus bij het volgende laden van een pagina valt de bezoeker terug op wat de cookie (of geolocatie) aangeeft, niet op de parameter. Als er al een cookie is ingesteld, heeft de parameter helemaal geen effect, omdat de cookie eerst wordt gecontroleerd. Gebruik de wisselaar zelf als je wilt dat een keuze blijft hangen.

## Geolocatie

Wordt alleen uitgevoerd als die is ingeschakeld, en alleen als er nog geen cookie is. Zie [Geavanceerde instellingen](/docs/advanced-settings) voor de opzoekvolgorde van CloudFlare/MaxMind en wat er gebeurt als er geen land kan worden bepaald.

## Basisvaluta

De terugval als geen van de bovenstaande stappen een bruikbare valuta heeft opgeleverd — de basisvaluta die in WooCommerce zelf is ingesteld.

## Eén uitzondering: het convert-endpoint

Het browser-side [`POST /convert`](/docs/rest-api)-verzoek van de cachecompatibiliteitsmodus doorloopt dezelfde keten, maar met het schrijven van cookies en geolocatie allebei uitgeschakeld voor dat ene verzoek — in die modus beheert de browser de cookie, en een server-side schrijfactie zou daarmee in conflict komen.
