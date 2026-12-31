---
sidebar_position: 14
title: "Bekende beperkingen"
slug: /known-limits
---

# Bekende beperkingen

Dit zijn gevolgen van de manier waarop de plugin werkt, geen fouten. Ze staan hier zodat je een weloverwogen keuze kunt maken.

## Cachecompatibiliteitsmodus

### De modus uitschakelen herstelt niet precies het gedrag van 1.0.0

Drie oplossingen staan los van de instelling en blijven van kracht, of die nu aan of uit staat: prijzen worden niet meer omgerekend op beheerschermen of in admin-AJAX (waardoor vroeger een omgerekende prijs in een orderregel werd geschreven), `wc/v3` REST-leesverzoeken zijn vastgezet op de basisvaluta, en geplande taken en WP-CLI rekenen niet meer om. Als je de modus uitschakelt, wordt het *weergave*gedrag van 1.0.0 hersteld — prijzen die op de server worden omgerekend — en verder niets.

*Sinds 1.1.0.* Als een van die regels niet klopt voor een context van derden die de plugin niet kan zien, is het filter `mhmcs_should_convert` de nooduitgang. Het ontvangt de beslissing en de tak die deze heeft opgeleverd — een van `force`, `admin`, `rest`, `cron_cli`, `cache_compat_off`, `money`, `logged_in`, `pre_wp`, `display` — en het teruggeven van `true` rekent om, terwijl `false` de basisvaluta behoudt. Zodra een verzoek heeft besloten om te rekenen, wordt het filter voor dat verzoek niet opnieuw geraadpleegd: het antwoord halverwege het renderen opnieuw openen was precies wat er vroeger voor zorgde dat een pagina basisprijzen toonde terwijl de AJAX-afrekening het omgerekende bedrag in rekening bracht.

### Zoekmachines en crawlers zien je basisprijzen

Met de modus ingeschakeld is de pagina die een crawler ophaalt niet door de browser gegaan, dus bevat die prijzen in de basisvaluta, net als de machineleesbare productgegevens erin. Zie de bijbehorende vraag in de [FAQ](/docs/faq); het verschil is bewust.

### Omgerekende prijzen vervangen de basisprijzen een moment nadat de pagina verschijnt

De pagina komt binnen met je prijzen in de basisvaluta al op het scherm — er wordt niets verborgen in afwachting van JavaScript — en de browser vervangt ze door de omgerekende prijzen zodra zijn verzoek terugkomt, waarbij elke prijs in 200ms overvloeit terwijl hij verandert. Bij een trage verbinding is de basisprijs langer leesbaar voordat de vervanging plaatsvindt. Bezoekers die in hun systeem om minder beweging hebben gevraagd, krijgen de vervanging zonder overvloei-effect.

### Met JavaScript uitgeschakeld, of als het endpoint onbereikbaar is, blijven de basisprijzen staan

Er gaat niets kapot en de bezoeker krijgt geen foutmelding te zien — de pagina behoudt gewoon de prijzen in de basisvaluta waarmee hij is gerenderd, en de reden wordt in de browserconsole geschreven. Winkelwagen en afrekenen worden niet beïnvloed, omdat die nooit afhankelijk waren van de browser.

### Variabele producten doen één extra verzoek, en sommige swatch-plugins verliezen de prijs

Op een cachebare pagina dwingt de plugin WooCommerce om variatieprijzen via AJAX op te halen, omdat de variatie-JSON die WooCommerce anders in de pagina zou insluiten prijzen in de basisvaluta bevat die de eigen scripts van WooCommerce rechtstreeks in de pagina schrijven. De prijs daarvan is één verzoek wanneer een bezoeker een variatie kiest, en die `data-product_variations` is `false`: swatch-plugins van derden voor kleur of maat die prijzen uit die JSON lezen in plaats van ze aan WooCommerce te vragen, tonen mogelijk geen prijs meer. Gebruik je zo'n plugin, controleer dan een variabel product voordat je live gaat.

### De mini-winkelwagen is afhankelijk van WooCommerce-winkelwagenfragmenten

Een mini-winkelwagen wordt op elke pagina gerenderd en kan dus niet per verzoek worden ingedeeld. Hij wordt in de basisvaluta gerenderd en daarna gecorrigeerd door de eigen vernieuwing van winkelwagenfragmenten van WooCommerce, wat een omrekening aan de serverzijde is. Als winkelwagenfragmenten op je site zijn uitgeschakeld — sommige thema's en optimalisatieplugins laden ze niet — blijft het gecachte totaal van de mini-winkelwagen in de basisvaluta staan terwijl de rest van de pagina wordt omgerekend. De plugin let hierop en meldt het in de beheeromgeving wanneer het gebeurt; een site zonder mini-winkelwagen krijgt daar nooit een waarschuwing over.

### Een winkelwagen of afrekenpagina op een pagina die WooCommerce niet kent, moet je uitsluiten van je cache

Paginacaches sluiten winkelwagen en afrekenen automatisch uit omdat ze de pagina's herkennen die WooCommerce heeft toegewezen. Heb je een shortcode of blok voor de winkelwagen of het afrekenen op een andere pagina geplaatst, sluit die pagina dan zelf uit. Anders gaan er twee dingen mis: de omrekenbeslissing springt halverwege het renderen naar 'omrekenen', waardoor de rest van de pagina al omgerekend wordt weergegeven en zonder de markeringen waar de browser naar zoekt, en de op blokken gebaseerde winkelwagen en afrekenpagina sluiten hun bedragen tijdens het renderen als JSON in de pagina in. Hoe dan ook geeft de cache daarna de valuta van de eerste bezoeker aan iedereen. De inhoud van een winkelwagen is sowieso persoonlijk; zo'n pagina hoort niet gecachet te worden.

### `?currency=` vermenigvuldigt je cache-items

Een valuta kan in de URL worden opgevraagd, en een cache behandelt elke afzonderlijke URL als een apart item, dus als je linkt naar `?currency=EUR` en `?currency=GBP` wordt dezelfde pagina meer dan eens opgeslagen. De wisselaar zelf maakt deze URL's niet aan — hij schrijft een cookie en laat het adres ongemoeid. Op een gecachete pagina rekent hij de prijzen ter plekke om; op de winkelwagenpagina, voor een ingelogde bezoeker of met cachecompatibiliteit uitgeschakeld, laadt hij in plaats daarvan de pagina opnieuw. In beide gevallen is de URL de URL waarop de bezoeker al was, dus er wordt geen extra cache-item aangemaakt.

Een `?currency=`-link geldt bovendien alleen voor die paginaweergave: hij zet bewust geen cookie, dus de volgende pagina die de bezoeker opent, staat weer in je basisvaluta, tenzij hij de wisselaar gebruikt. Dat is geen vergissing — een link die ongemerkt een valuta vastzet, zou in de catalogus de ene valuta kunnen tonen terwijl de winkelwagen, die de cookie leest, in een andere afrekent. Wil je een campagnelink die blijft hangen, stuur bezoekers dan naar een pagina met de wisselaar in plaats van op de parameter te vertrouwen.

### WooCommerce Analytics telt verschillende valuta's bij elkaar op

Een bestelling wordt opgeslagen in de valuta waarin de klant heeft betaald, en WooCommerce Analytics rapporteert de cijfers van elke bestelling in je winkelvaluta zonder ze terug te rekenen. Een bestelling van 4,38 USD wordt geteld als 4,38 in je basisvaluta, dus zodra je bestellingen in meer dan één valuta ontvangt, zijn de omzetcijfers in Analytics, en de totalen in het klantpaneel op het bestelscherm, optellingen van ongelijke bedragen. De bestellingen zelf kloppen — elke bestelling behoudt haar eigen valuta, totaal en de wisselkoers waartegen ze is geplaatst, en deze plugin slaat die koers op bij de bestelling. Het zijn de samengevoegde rapporten die niet als geldbedragen gelezen kunnen worden. Niets in deze plugin kan dat van buitenaf oplossen; heb je nauwkeurige rapportage over meerdere valuta's nodig, exporteer dan de bestellingen en reken ze om met de koers die bij elke bestelling is vastgelegd.

### Ingelogde bezoekers worden op de server omgerekend

Ingelogde bezoekers volgen het pad aan de serverzijde, wat correct is zolang je cache doet wat bijna alle caches doen en nooit gecachete pagina's aan ingelogde gebruikers serveert. Een edge-cache of CDN die is ingesteld om te cachen zonder naar cookies te kijken, is de uitzondering; daar kan de omgerekende pagina van een ingelogde bezoeker worden opgeslagen en aan anderen worden geserveerd. Cache je aan de edge, controleer dan of die varieert op de inlogcookie.

## De basisvaluta van de winkel wijzigen

Sinds 2.4.1 wordt een valuta waarvan de koers bij de vorige basis hoort verborgen totdat de koers is bijgewerkt; zie [Wanneer de basisvaluta van je winkel verandert](/docs/managing-currencies#base-currency-change). Twee gevallen glippen langs die controle. Controleer na elk van beide zelf je koersen.

### Een wijziging die de plugin niet kon opmerken

De plugin merkt een wijziging op door de WooCommerce-instelling in de gaten te houden en door elke koers te vergelijken met de basis waartegen die is ingevoerd of gesynchroniseerd. Als de basis is gewijzigd terwijl de plugin inactief was, of via een database-import, en de plugin nog nooit eerder een valutalijst had opgeslagen, is er niets om mee te vergelijken en worden de koersen als actueel beschouwd.

### Handmatige koersen ingevoerd vóór 2.4.1 {/* #manual-rates-before-241 */}

Een handmatige koers bevat geen gegevens over zijn basis, tenzij de plugin de wijziging heeft gezien. Als je de basisvaluta hebt gewijzigd terwijl je 2.4.0 gebruikte en er sindsdien een synchronisatie is uitgevoerd, lijken je handmatige koersen actueel, hoewel ze tegen de oude basis zijn ingevoerd. Open **Valuta's beheren** en controleer ze.
