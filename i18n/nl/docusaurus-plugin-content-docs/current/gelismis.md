---
sidebar_position: 5
title: "Geavanceerde instellingen"
slug: /advanced-settings
---

# Geavanceerde instellingen

**WooCommerce > MHM Currency > Geavanceerd**

Dit tabblad bevat vier instellingen.

## Geolocatiedetectie

| Instelling | Wat het doet |
|---|---|
| **Valutadetectie op basis van geolocatie inschakelen** | Detecteert het land van de bezoeker en toont de bijbehorende valuta |

Landdetectie probeert twee bronnen, in deze volgorde, en **geen van beide stuurt iets over de bezoeker buiten je server** (wisselkoersen zijn een aparte kwestie — zie Automatische koersupdates hieronder):

1. **CloudFlare (primair)** — als je site achter CloudFlare draait, wordt de landcode uit de `CF-IPCountry`-header gelezen. Geen configuratie nodig, en snel. Codes voor een onbekend land en voor Tor-exitnodes worden genegeerd.
2. **Lokale MaxMind-database (terugval)** — als er geen CloudFlare-header is, wordt in plaats daarvan het MaxMind GeoIP-databasebestand van WooCommerce geraadpleegd, dat **op je eigen server is opgeslagen**. Hiervoor is een gratis licentiesleutel nodig, die je invoert onder **WooCommerce > Instellingen > Integratie > MaxMind geolocatie**.

**Als geen van beide beschikbaar is:** de detectie vindt niets en de bezoeker ziet de basisvaluta totdat hij zelf een valuta kiest. Er wordt geen derde partij geraadpleegd. Het tabblad Geavanceerd vermeldt dit direct onder de instelling, of de instelling nu aan of uit staat.

> **Gewijzigd in 2.2.0.** Eerdere versies riepen `geolocate_ip()` van WooCommerce aan met de standaardargumenten. In een winkel zonder MaxMind-database stuurde dat het IP-adres van elke nieuwe bezoeker naar een externe geolocatiedienst. Versie 2.2.0 sluit die terugval af. Als je zonder CloudFlare of een MaxMind-database op geolocatie vertrouwde, vindt die nu niets meer — voeg een gratis MaxMind-licentiesleutel toe om dit terug te krijgen. WooCommerce downloadt het databasebestand van MaxMind en ververst het volgens een schema; dat verzoek bevat je licentiesleutel, nooit het adres van een bezoeker, en elke opzoeking daarna vindt plaats op je eigen server.

**De MaxMind-database instellen (gratis):**

1. Maak een MaxMind-account aan en voltooi de aanmelding voor **GeoLite2**.
2. Genereer een licentiesleutel onder **Manage License Keys**.
3. Plak de sleutel in **WooCommerce > Instellingen > Integratie > MaxMind geolocatie** en sla op.
4. WooCommerce downloadt de database naar een map `woocommerce_uploads/` binnen de uploadmap van je site — op een standaard enkele site is dat `wp-content/uploads/woocommerce_uploads/`; op een subsite in een multisite-netwerk, of als de uploadlocatie is aangepast, is het in plaats daarvan de eigen uploadmap van die site. De bestandsnaam begint bewust met een onvoorspelbaar voorvoegsel, zodat het adres van buitenaf niet te raden is — zoek het dus niet in de hoofdmap van de uploadmap.

**Hoe het werkt:**

1. Detectie draait alleen als de bezoeker nog geen valutacookie heeft.
2. De landcode wordt aan een valuta gekoppeld.
3. Als die valuta niet is **ingeschakeld** in je winkel, wordt de detectie als mislukt beschouwd en wordt de basisvaluta gebruikt.
4. Bij een geslaagde detectie wordt een cookie geschreven, zodat de detectie op volgende pagina's niet opnieuw draait.
5. Als de bezoeker in de valutawisselaar een andere valuta kiest, wordt die keuze in de cookie opgeslagen en heeft die vanaf dat moment voorrang op geolocatie.

## Automatische koersupdates

Koersen kunnen automatisch worden bijgewerkt via het systeem voor geplande taken van WordPress (WP-Cron).

| Optie | Effect |
|---|---|
| **Alleen handmatig** | Geen automatische updates; de geplande taak wordt verwijderd |
| **Elk uur** | Werkt één keer per uur bij |
| **Twee keer per dag** | Werkt twee keer per dag bij |
| **Dagelijks** | Werkt één keer per dag bij |

Als je het interval wijzigt, wordt de bestaande geplande taak gewist en opnieuw ingepland. Als je de plugin deactiveert, wordt de taak volledig verwijderd.

WP-Cron is geen echte systeemcron — het wordt alleen uitgevoerd bij binnenkomend verkeer. Laat op een site met weinig verkeer de crontab van je server naar `wp-cron.php` wijzen, zodat de updates volgens schema blijven draaien.

Koersbronnen hebben geen API-sleutel nodig, dus dit tabblad heeft geen providerkeuze of sleutelveld.

## Cachecompatibiliteitsmodus

*Sinds 1.1.0.*

Een paginacache slaat de HTML op die je server heeft gegenereerd voor degene die er als eerste om vroeg. Als prijzen op de server worden omgerekend, betekent dat dat elke volgende bezoeker de valuta van de eerste bezoeker voorgeschoteld krijgt.

De **cachecompatibiliteitsmodus**, standaard ingeschakeld, voorkomt dit: voor uitgelogde bezoekers wordt elke front-endpagina behalve de winkelwagen-, afreken- en accountpagina's — inclusief winkel-, categorie- en productpagina's — altijd weergegeven in je **basisvaluta**, zodat dezelfde gecachte pagina voor iedereen klopt. De browser rekent de getoonde prijzen vervolgens om nadat de pagina is geladen, via een verzoek aan deze plugin. Als een thema of plugin de winkelwagenconstante van WooCommerce op elke pagina definieert, geldt dit niet meer — de plugin waarschuwt je daarover in de beheeromgeving; zie de [FAQ](/docs/faq).

Deze tweedeling is bewust: alleen *getoonde* prijzen worden in de browser omgerekend. Winkelwagen, afrekenen, ordertotalen, order-e-mails en de WooCommerce REST API worden altijd op de server berekend, in de valuta die de klant daadwerkelijk heeft gekozen — zodat het in rekening gebrachte bedrag niet vanuit de browser kan worden gewijzigd.

| Instelling | Wat het doet |
|---|---|
| **Pagina's cachen in de basisvaluta** | Als je dit uitschakelt, worden prijzen weer op de server omgerekend, zoals vóór 1.1.0 — wat niet goed samengaat met een plugin voor paginacaching. Winkelwagen-, afreken- en ordertotalen worden in beide gevallen altijd op de server omgerekend. |

Als je de modus uitschakelt, wordt het gedrag van 1.0.0 niet precies hersteld — de verbeteringen voor de beheeromgeving, de REST API en geplande taken blijven in beide modi actief.

## Wat er gebeurt als de plugin wordt verwijderd

*Sinds 1.3.0.*

| Instelling | Wat het doet |
|---|---|
| **Alle gegevens verwijderen wanneer de plugin wordt verwijderd** | Standaard uitgeschakeld. Als dit uit blijft, blijven je instellingen en de valuta en wisselkoers die bij elke order zijn vastgelegd behouden wanneer de plugin wordt verwijderd. |

Die gegevens per order vormen de enige basis voor de verkoopgeschiedenis in meerdere valuta's en kunnen
achteraf niet opnieuw worden opgebouwd. Daarom is de destructieve keuze degene die je
bewust moet maken, en niet degene die standaard gebeurt. Het deactiveren van de plugin verwijdert nooit
iets; alleen het verwijderen doet dat, en alleen als deze schakelaar aan staat.

In een multisite-netwerk wist de schakelaar de gegevens van de site waarvan de plugin wordt verwijderd.

De volledige FAQ staat op de pagina [FAQ](/docs/faq); de volledige lijst met bekende beperkingen staat
op de pagina [Bekende beperkingen](/docs/known-limits).
