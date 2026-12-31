---
sidebar_position: 12.5
title: "Voor ontwikkelaars"
slug: /developers
---

# Voor ontwikkelaars

*Sinds 2.4.0.* De plugin biedt vier globale functies voor andere plugins die een bedrag vanuit de basisvaluta van de winkel moeten omrekenen, en één filter voor plugins die zelf de prijzen van producten bepalen. Ze bestaan alleen zolang WooCommerce actief is.

De belofte is deze: `mhmcs_convert()` gebruikt dezelfde koers, opslag en afrondingsregel als de winkel voor een winkelwagenregel. Er wordt geen bit-identiek floating-pointresultaat beloofd, en aantal, belasting en de eigen totaalafronding van WooCommerce blijven in je eigen formule. De API rekent een bedrag om; hij weet niets van de [vaste prijs per product](/docs/fixed-prices) van een product.

## De vier functies

```php
mhmcs_convert( float $amount, string $to ): float
mhmcs_can_convert( string $to ): bool
mhmcs_get_rate( string $to ): float
mhmcs_get_decimals( string $currency ): int
```

Valutacodes worden ontdaan van spaties en omgezet naar hoofdletters. Een code die niet uit drie letters bestaat, wordt behandeld als een onbekende valuta.

- `mhmcs_convert()` rekent een bedrag in de basisvaluta om naar de doelvaluta, met de effectieve koers (inclusief opslag) en de afrondingsregel van de valuta. Voor de basisvaluta wordt het bedrag ongewijzigd teruggegeven en nul geeft `0.0`. Het resultaat wordt niet afgerond op het aantal decimalen van de valuta; gebruik daarvoor `mhmcs_get_decimals()`.
- `mhmcs_can_convert()` geeft aan of er naar de valuta kan worden omgerekend. Dit is true voor de basisvaluta, en verder alleen voor een valuta die is geconfigureerd, ingeschakeld en een bruikbare koers heeft. Deze functie gooit nooit een exception.
- `mhmcs_get_rate()` geeft de effectieve koers (inclusief opslag) terug die de plugin bij een bestelling vastlegt als `_mhmcs_exchange_rate`. Voor de basisvaluta is dit `1.0`.
- `mhmcs_get_decimals()` geeft terug met hoeveel decimalen de prijzen van de valuta worden getoond: de eigen instelling van de valuta (0 inbegrepen), of de WooCommerce-optie `woocommerce_price_num_decimals` als de valuta er geen heeft en voor de basisvaluta. Een valuta die is geconfigureerd maar uitgeschakeld, geeft nog steeds antwoord, omdat decimalen een opmaakgegeven zijn en geen toestemming om te verkopen.

## Exceptions

`mhmcs_convert()`, `mhmcs_get_rate()` en `mhmcs_get_decimals()` gooien `MhmCurrencySwitcher\Api\ConversionUnavailable` (een `RuntimeException`, niet final, zodat je hem in tests kunt mocken) als de valuta niet kan worden gebruikt. `get_reason()` geeft de reden terug:

| Reden | Betekenis |
|---|---|
| `unknown_currency` | De code is niet geconfigureerd, of is geen code van drie letters. |
| `disabled` | De valuta is geconfigureerd maar niet ingeschakeld. |
| `no_usable_rate` | De koers is nul of lager, of de opslag brengt de effectieve koers daar. |
| `not_finite` | Het omgerekende bedrag is oneindig of geen getal. |
| `stale_base` | *Sinds 2.4.1.* De koers is ingevoerd, of voor het laatst gesynchroniseerd, ten opzichte van een eerdere basisvaluta. Hij wordt niet gebruikt totdat hij opnieuw is gesynchroniseerd of bevestigd, omdat hij een verkeerd bedrag zou opleveren. |

De verzameling redenen is open. Een latere versie kan redenen toevoegen, dus behandel een reden die je niet kent als een gewone ‘kan niet omrekenen’. Het bericht is in het Engels, bedoeld voor ontwikkelaars, en bevat alleen een genormaliseerde code van drie letters, nooit willekeurige invoer van de aanroeper.

`mhmcs_convert()` gooit ook `InvalidArgumentException` als het bedrag negatief, `NAN` of `INF` is. `mhmcs_get_decimals()` gooit `unknown_currency` voor een valuta die uit de lijst is verwijderd, dus vang deze af als je de decimalen opvraagt van de valuta van een oude bestelling.

## De API detecteren

De functies worden gedefinieerd bij `plugins_loaded` met prioriteit 10. Controleer of ze bestaan bij prioriteit 11 of later; eerder geeft `function_exists()` false terug en lijkt het alsof de plugin ontbreekt.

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

In een echte integratie plaats je de aanroep waar je het bedrag nodig hebt, niet in de `plugins_loaded`-callback; de callback hierboven laat alleen de detectie en de prioriteit zien.

## Bedragen, koersen en afronding

- `$amount` is een float. WooCommerce-prijzen zijn strings, dus cast ze zelf met `(float) $product->get_price()`. Vanuit een bestand dat `strict_types=1` declareert, levert het doorgeven van een string een `TypeError` op.
- Geef het basisbedrag op als float met maximaal 6 decimalen. Zo geeft de winkel een winkelwagenregel zijn basisprijs mee, en dat is het pad dat de garantie van de plugin beschrijft.
- Een negatief bedrag wordt geweigerd. Reken de absolute waarde om en zet het teken zelf terug, zoals de plugin doet voor opslagen.
- De koers is ter informatie. `mhmcs_convert()` is niet altijd `amount × mhmcs_get_rate()`, omdat de afrondingsregel van de valuta daarbovenop wordt toegepast. Gebruik `mhmcs_convert()` voor een bedrag.
- Binnen één request kan een synchronisatie van wisselkoersen de koers tussen twee aanroepen wijzigen. Als meerdere bedragen met elkaar moeten overeenkomen, doe de aanroepen dan direct na elkaar.

## Conversie-API of de `mhmcs_should_convert`-filter?

Ze beantwoorden verschillende vragen. `mhmcs_can_convert( 'EUR' )` vraagt ‘kan deze winkel überhaupt in EUR verkopen’, wat alleen afhangt van de valutalijst en de koersen daarvan. De `mhmcs_should_convert`-filter vraagt ‘moeten de prijzen van dit request worden omgerekend’, wat afhangt van het request (beheer, REST, cachemodus). De API negeert de cookie van de bezoeker en de context van het request; hij antwoordt altijd voor de winkel.

## Beperkingen

- Multisite: de API aanroepen na `switch_to_blog()` wordt niet ondersteund. De plugin laadt de valutalijst één keer per request, dus hij blijft de site beschrijven waarop het request is begonnen.
- Als de basisvaluta van de winkel in WooCommerce wordt gewijzigd, volgt de API de huidige regel van de winkel voor de nieuwe basis. Sinds 2.4.1 is een valuta waarvan de koers nog op de eerdere basis is gebaseerd niet beschikbaar (`stale_base`) totdat de koers ten opzichte van de nieuwe basis is gesynchroniseerd of bevestigd; zie [Als de basisvaluta van je winkel verandert](/docs/managing-currencies#base-currency-change).
- De basis is de optie `woocommerce_currency`, gelezen met `get_option()`, dus een `option_woocommerce_currency`-filter wordt toegepast. `get_woocommerce_currency()` is de valuta die wordt weergegeven; op een cachebare pagina is dat de basis, zelfs als de bezoeker een andere valuta heeft gekozen.

## De `mhmcs_use_fixed_price`-filter

Een [vaste prijs per product](/docs/fixed-prices) vervangt de omgerekende prijs. Een plugin die zelf de prijs op elke winkelwagenregel instelt, zoals een boekingsproduct waarvan het bedrag per boeking verschilt, kan een product uitsluiten zodat de basisprijs in plaats daarvan tegen de wisselkoers wordt omgerekend:

```php
add_filter( 'mhmcs_use_fixed_price', function ( $use, $product_id, $currency, $price ) {
    return my_plugin_owns_product( $product_id ) ? false : $use;
}, 10, 4 );
```

Argumenten: `bool $use` (standaard `true`), `int $product_id` (product of variatie), `string $currency` (de valuta waarvoor de prijs wordt bepaald) en `float $price` (de vaste prijs die zou worden gebruikt). Alleen een strikte `false` sluit uit. De filter wordt alleen aangeroepen als er een vaste prijs bestaat, en geldt overal waar de plugin een vaste prijs leest: winkelprijzen, variaties, de `wc/v3` REST API en de productwidget.

Houd het antwoord stabiel voor een product: WooCommerce cachet de prijsklasse van een variabel product per valuta, en een gewijzigd antwoord is daar pas zichtbaar zodra die cache opnieuw is opgebouwd. Roep `$product->get_price()` niet aan vanuit je callback, omdat die deze filter opnieuw uitvoert.
