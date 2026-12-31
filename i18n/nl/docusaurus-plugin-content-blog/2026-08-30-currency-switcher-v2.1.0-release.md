---
slug: currency-switcher-v2.1.0-release
title: "Currency Switcher 2.1.0 — Op WordPress.org, met overal één prefix"
authors: [maxhandmade]
tags: [release, currency-switcher, css, rest-api]
date: 2026-08-30T15:27
---

MHM Currency Switcher staat nu op WordPress.org, en 2.1.0 is de versie waarmee de plugin daar verscheen — vanaf nu biedt WordPress de updates aan zoals bij elke andere plugin. Deze release rondt ook een opschoning van namen af die drie dingen verandert waarop eigen code kan vertrouwen. Heb je dus CSS, JavaScript of PHP voor de plugin geschreven, lees dan het eerste gedeelte voordat je bijwerkt.

{/* truncate */}

## Voordat je bijwerkt: drie dingen kregen een andere naam of vorm

**CSS-klassen.** Elke klasse die de valutawisselaar gebruikt, heeft een ander prefix gekregen: `mhmcs-` in plaats van `mhm-cs-`. `.mhm-cs-switcher` is nu `.mhmcs-switcher`, `.mhm-cs-dropdown` is nu `.mhmcs-dropdown`, en zo verder voor elke klasse. Er blijft geen alias voor de oude namen bestaan, dus eigen CSS of JavaScript die daarop is geschreven, matcht niet meer zodra je bijwerkt. De volledige lijst staat op de pagina [CSS-klassen](/docs/css).

**De terugvaloptie voor wisselkoersen.** Als de hoofdbron voor koersen niet bereikbaar is, doet de plugin nu één verzoek aan de dagelijkse referentiefeed van de Europese Centrale Bank. De keten in twee stappen die in 2.0.0 werd toegevoegd — eerst Currency API, dan Frankfurter — is verdwenen. De dekking verandert niet, ongeveer dertig valuta's, omdat de ECB al de laatste stap van de oude keten was. Filtert je code het terugvaladres, dan is het argument `$source` van de filter `mhmcs_fallback_rates_url` nu altijd `ecb`. Zie [Valuta's beheren](/docs/managing-currencies).

**Het openbare koersen-endpoint.** De REST-route `GET /mhmcs/v1/rates` zonder authenticatie is verwijderd; die herhaalde wat de pagina al in haar prijzen toont. De geauthenticeerde routes die het instellingenscherm gebruikt, blijven ongewijzigd. Zie de [REST API-referentie](/docs/rest-api).

## Rustigere meldingen, op de juiste plek

- De twee waarschuwingen over cachecompatibiliteit kun je uitstellen. Uitstellen verbergt een waarschuwing alleen voor het probleem dat op dat moment is gedetecteerd: als er later een nieuw, ander cacheprobleem opduikt, komt de waarschuwing terug in plaats van voorgoed stil te blijven. *Later: in 2.2.1 blijft een uitstel gelden totdat de waarschuwing verdwijnt — zie de [notities bij 2.2.1](/blog/currency-switcher-v2.2.1-release).*
- De melding dat WooCommerce ontbreekt en de twee cachewaarschuwingen verschijnen nu alleen op de schermen waar ze thuishoren in plaats van op elk beheerscherm, en alleen voor mensen die er iets mee kunnen: gebruikers die plugins kunnen activeren voor de eerste, gebruikers die WooCommerce kunnen beheren voor de andere twee.

## Ook in deze release

- De migratie van instellingen voor installaties die nooit verder zijn bijgewerkt dan de release van 2026-03 is verwijderd, samen met de bijbehorende takken voor oude opties in de verwijderroutine. Elke versie die sinds 1.0.0 (2026-07) is uitgebracht, blijft onaangetast.
- De laatste namen met `mhm-cs-`, `mhm_cs_` en `mhm_currency_switcher_` die nog in de plugin stonden, zijn hernoemd naar het prefix `mhmcs`.
- Het releasepakket bevat niet langer de gecompileerde vertaalbestanden. *Later: 2.2.1 zet de Turkse vertaling terug in de plugin — zie de [notities bij 2.2.1](/blog/currency-switcher-v2.2.1-release).*

[2.1.0 op GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.1.0)
