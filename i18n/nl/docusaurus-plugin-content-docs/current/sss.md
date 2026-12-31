---
sidebar_position: 13
title: "Veelgestelde vragen"
slug: /faq
---

# Veelgestelde vragen

Deze pagina combineert de FAQ uit readme.txt van de plugin met een aantal vragen die specifiek zijn voor de lezers van deze handleiding. Waar een vraag op beide plekken voorkomt, wordt hier het antwoord uit de readme gebruikt — readme.txt is de leidende bron.

### Hoeveel valuta's kan ik toevoegen?

Zoveel als je winkel nodig heeft — elke valuta die WooCommerce aanbiedt kan worden ingeschakeld, en niets wordt achtergehouden voor een betaalde versie. De REST API weigert een verzoek met meer dan 500 valutaregels; dat is een beveiliging tegen te grote payloads en ligt ruim boven het aantal codes dat WooCommerce zelf aanbiedt, dus het paneel kan die grens niet bereiken. De enige plek waar een limiet zichtbaar is voor de gebruiker, is de productprijswidget: op het tabblad **Weergave opties** kun je daar maximaal 5 valuta's tegelijk tonen.

### Hoe worden wisselkoersen opgehaald?

Wisselkoersen worden in realtime opgehaald bij ExchangeRate-API, op verzoek of volgens een schema dat je instelt (elk uur, twee keer per dag, dagelijks of alleen handmatig), zodat je koersen actueel blijven zonder handmatige tussenkomst.

Als die bron niet bereikbaar is, probeert de plugin één terugvaloptie — de dagelijkse referentiefeed van de Europese Centrale Bank — voordat hij het opgeeft en je bestaande koersen laat staan. Beide worden, met hun voorwaarden, genoemd op de pagina [Valuta's beheren](/docs/managing-currencies). Als je netwerk de terugvaloptie blokkeert, kun je die met het filter `mhmcs_fallback_rates_url` naar een andere plek laten verwijzen; sinds 2.1.0 is het bronargument van het filter altijd `ecb`, omdat de keten één enkele terugvaloptie heeft.

Opgehaalde koersen worden 1 dag in de cache bewaard, en die cache dient alleen voor de prijsweergave die klanten zien — bij het synchroniseren wordt de cache altijd overgeslagen en wordt rechtstreeks de bron geraadpleegd, of je nu op **Koersen synchroniseren** klikt, het WP-CLI-commando uitvoert of de geplande taak laat lopen.

### Wat zijn de shortcodes?

`[mhmcs_currency_switcher]` toont de valutadropdown. Deze accepteert één attribuut, `size`, dat `small`, `medium` of `large` kan zijn; laat het weg om de grootte te gebruiken die in Weergave opties is opgeslagen.

`[mhmcs_currency_prices]` toont dezelfde productprijs in meerdere valuta's. De attributen zijn allemaal optioneel:

- `currencies` — codes gescheiden door komma's, bijv. `currencies="USD,EUR"`. Zonder dit attribuut worden de valuta's gebruikt die in Weergave opties zijn gekozen. Codes die je niet als valuta hebt ingesteld, worden genegeerd.
- `product_id` — de prijs van een specifiek product tonen in plaats van het product dat wordt bekeken.
- `price` — een specifiek bedrag omrekenen in plaats van de prijs van een product.
- `show_flags` — `true` of `false`, waarmee de opgeslagen instelling in Weergave opties wordt overschreven.

Beide zijn ook beschikbaar als Elementor-widgets. Zie [De valutawisselaar plaatsen](/docs/placing-the-switcher) voor de geschiedenis van de naamswijzigingen van de shortcodes en alle manieren om ze aan je site toe te voegen.

### Kan ik een vaste prijs instellen voor een specifiek product?

Ja. Gebruik het tabblad **Valutaprijzen** op het bewerkscherm van het product — zie [Vaste prijzen per product](/docs/fixed-prices) voor de details. Eén ding om te weten: een vaste prijs wordt per product en valuta opgeslagen, niet per prijstype, dus hetzelfde bedrag wordt gebruikt voor de normale prijs en de actieprijs. Een product dat in je basisvaluta in de aanbieding is, wordt getoond als niet in de aanbieding in een valuta waarvoor je een vaste prijs hebt ingesteld. Wil je dat de aanbieding ook daar geldt, laat die valuta dan over aan de wisselkoers in plaats van een vaste prijs in te stellen.

### Is de plugin compatibel met WooCommerce HPOS?

Ja. MHM Currency Switcher ondersteunt WooCommerce High-Performance Order Storage (HPOS / Custom Order Tables) volledig.

### In welke valuta worden bestellingen vastgelegd?

In de valuta die de klant gebruikte toen de bestelling werd geplaatst. De bestelling slaat de valutacode op, de wisselkoers die is toegepast en de basisvaluta van je winkel op dat moment. Met die gegevens kun je bestellingen exporteren en correct herberekenen met hun eigen koersen, ook al telt WooCommerce Analytics bestellingen in verschillende valuta's bij elkaar op tot één misleidend totaal.

### Worden de gegevens van een valuta verwijderd als ik die valuta verwijder?

Nee. Een valuta uit de lijst halen verwijdert die alleen uit je configuratie. Bestellingen die al in die valuta zijn geplaatst, en de wisselkoers die daarop is vastgelegd, blijven ongewijzigd.

### Is er een limiet op hoe vaak het conversie-endpoint kan worden aangeroepen?

Ja. Als de cachecompatibiliteitsmodus aan staat, worden prijzen op gecachte pagina's omgerekend via een openbaar REST-endpoint, en één adres mag dat standaard 120 keer per minuut aanroepen. Normaal surfen komt daar bij lange na niet aan — een pagina doet één verzoek. Als je winkel achter een reverse proxy of een CDN staat waardoor elke bezoeker hetzelfde adres lijkt te hebben, verhoog dan de limiet of schakel hem uit met het filter `mhmcs_convert_rate_limit`. Let op: het adres wordt gelezen uit de proxyheaders die WooCommerce doorgeeft, die WooCommerce onvoorwaardelijk vertrouwt en die kunnen worden vervalst; de limiet beperkt onbedoeld overbelasten, niet een vastberaden aanvaller.

### Ik zie een waarschuwing dat cachecompatibiliteit niet wordt toegepast. Wat betekent dat?

Sommige thema's en plugins definiëren de winkelwagenconstante van WooCommerce op elke pagina, meestal om een winkelwagentotaal in de header te tonen. Als dat gebeurt, behandelt de plugin elke pagina als een afrekenpagina — het geld van de klant staat op het spel — en rekent hij prijzen op de server om, precies wat de cachecompatibiliteitsmodus moet voorkomen. Op de site lijkt niets mis: de prijzen kloppen nog steeds voor wie de pagina als eerste laadt, en daarna kan een paginacache de valuta van die persoon aan iedereen tonen. Omdat er geen zichtbaar symptoom is, meldt de plugin het in plaats daarvan in de beheeromgeving.

**Welke pagina wordt genoemd.** De waarschuwing noemt de eerste pagina waarop het probleem is gezien (alleen het pad, zonder querystring) en blijft die pagina noemen zolang het probleem duurt, ook als andere pagina's hetzelfde probleem vertonen. Een bezoek aan de echte winkelwagen- of afrekenpagina telt in geen enkele richting mee: daar is de constante terecht gedefinieerd.

**Wanneer de waarschuwing verdwijnt.** Zodra diezelfde pagina weer normaal wordt weergegeven, zodra die pagina niet meer bestaat (een verzoek ervoor geeft "niet gevonden") of zodra je opslaat met cachecompatibiliteit uitgeschakeld. Een kopie uit je paginacache bereikt de controle van de plugin op de server nooit, dus leeg de cache nadat je het thema hebt gerepareerd.

**Wie de waarschuwing ziet, en waar.** Hij wordt alleen getoond aan gebruikers die WooCommerce mogen beheren, en alleen op drie schermen: de instellingenpagina van deze plugin, **WooCommerce > Instellingen** en **WooCommerce > Status**.

**Uitstellen.** **Uitstellen tot dit verandert** verbergt de waarschuwing alleen voor jou — andere gebruikers die WooCommerce mogen beheren zien hem nog steeds — totdat de waarschuwing verdwijnt. Als het probleem daarna terugkomt, wordt de waarschuwing opnieuw getoond, zelfs op dezelfde pagina.

### Ik zie een waarschuwing dat de mini-winkelwagen in de basisvaluta blijft hangen. Wat betekent dat?

Op een pagina die in de cache wordt opgeslagen, wordt de mini-winkelwagen in je basisvaluta weergegeven en daarna vernieuwd door het script `wc-cart-fragments` van WooCommerce. Die vernieuwing loopt via de server, waar de omrekening plaatsvindt. Thema's en optimalisatieplugins verwijderen het script vaak voor de snelheid, en als dat gebeurt, wordt elke andere prijs op de pagina in de browser omgerekend terwijl het totaal van de mini-winkelwagen in je basisvaluta blijft.

De waarschuwing verschijnt alleen als aan alle vier voorwaarden is voldaan: cachecompatibiliteit staat aan, de pagina wordt in de cache opgeslagen (een uitgelogde bezoeker op een pagina die niet de winkelwagen-, afreken- of accountpagina is), er is daadwerkelijk een mini-winkelwagen weergegeven, en WordPress heeft het script op die pagina niet geladen. Een winkel zonder mini-winkelwagen ziet de waarschuwing nooit, ook niet als het script is verwijderd. Om het op te lossen laat je het script weer laden of verwijder je de mini-winkelwagen van gecachte pagina's.

De waarschuwing noemt een pagina, wordt aan dezelfde mensen op dezelfde schermen getoond en kan op dezelfde manier worden uitgesteld als de waarschuwing over cachecompatibiliteit hierboven. Hij verdwijnt vanzelf zodra diezelfde pagina wordt weergegeven voor een uitgelogde bezoeker met het script geladen — of, als je de mini-winkelwagen hebt verwijderd, voor een uitgelogde bezoeker die iets in zijn winkelwagen heeft — of zodra je opslaat met cachecompatibiliteit uitgeschakeld. Ingelogd door je eigen winkel bladeren laat de waarschuwing nooit verdwijnen, omdat die weergave niet is wat een cache opslaat; en op elke pagina waar de winkelwagenconstante is gedefinieerd — het probleem dat de waarschuwing hierboven meldt — telt geen enkele weergave als cachebaar, dus los dat eerst op. Net als bij de andere waarschuwing leeg je na de oplossing je paginacache.

### Waarom tonen de gestructureerde gegevens een andere valuta dan de prijs op de pagina?

Met cachecompatibiliteit aan wordt de pagina in je basisvaluta gegenereerd en rekent de browser de prijzen daarna om, dus de machineleesbare productgegevens die een crawler leest, blijven in de basisvaluta. Dit is bewust zo en wordt niet gecorrigeerd: het andersom vastzetten zou ervoor zorgen dat de gegevens afwijken van de pagina in het enige geval waarin die twee nu overeenkomen — met cachecompatibiliteit uitgeschakeld, waarbij zowel de pagina als de gestructureerde gegevens op de server worden omgerekend.

### Geeft de WooCommerce REST API omgerekende prijzen terug?

Alleen als het verzoek om een valuta vraagt: `?currency=EUR` bij een `wc/v3`-productverzoek rekent `price`, `regular_price` en `sale_price` om en voegt een veld `currency_code` toe. Zonder de parameter wordt het antwoord vastgezet op je basisvaluta, zodat het antwoord nooit afhangt van de cookies van degene die het verzoek doet. Een vaste prijs per product gaat hier voor op de wisselkoers, precies zoals op de winkelpagina.

Eén bekende beperking: het veld `price_html` wordt niet op dezelfde manier vastgezet. Het kan in die toestand niet worden bereikt door een normale `wc/v3`-client — alleen door code die tijdens het weergeven van een pagina een intern REST-verzoek uitvoert — dus geen enkele integratie ziet het, maar het is niet consistent met de drie numerieke velden en wordt hier vermeld in plaats van onvermeld gelaten.

### De prijzen veranderen niet — wat moet ik controleren?

1. Zorg dat de valuta **Ingeschakeld** is.
2. Controleer of de koers niet nul is — bij een koers van nul worden prijzen niet omgerekend.
3. Haal een nieuwe koers op met de knop **Koersen synchroniseren**.
4. Leeg je browsercache (Ctrl+Shift+R).
5. Als je een plugin voor paginacaching gebruikt, leeg dan de cache daarvan — de gekozen valuta wordt in een cookie bewaard, dus een gecachte pagina kan een oude valuta blijven tonen.

### Wat gebeurt er met mijn gegevens als ik de plugin verwijder?

Standaard blijven bij het verwijderen van de plugin je instellingen, je valutaconfiguratie en de valuta en wisselkoers die op elke bestelling zijn vastgelegd behouden — bij het verwijderen wordt alleen opgeruimd wat nooit mag blijven bestaan, zoals gecachte koersen, geplande taken en geheimen die zijn opgeslagen door instellingen die inmiddels zijn verwijderd. Wil je dat de plugin in plaats daarvan alles verwijdert, inclusief de valutagegevens van bestellingen (zowel in de klassieke bestellingsmeta als in de bestellingstabellen van winkels die HPOS gebruiken), zet dan **Alle gegevens verwijderen wanneer de plugin wordt verwijderd** aan in [Geavanceerde instellingen](/docs/advanced-settings) voordat je de plugin verwijdert. Als die schakelaar uit blijft, blijft je verkoopgeschiedenis in meerdere valuta's bewaard, ook nadat de plugin is verwijderd.

Staat je vraag hier niet bij? Open een issue op
[GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/issues).
