---
sidebar_position: 3
title: "Valuta's beheren"
slug: /managing-currencies
---

# Valuta's beheren

**WooCommerce > MHM Currency > Valuta's beheren**

Hier stel je in welke valuta's je winkel aanbiedt.

## De valutatabel

| Kolom | Wat het doet |
|---|---|
| **Ingeschakeld** | Schakelt een valuta in of uit. Uitgeschakelde valuta's worden niet in de valutawisselaar getoond. |
| **Code** | De ISO 4217-code, de vlag en de volledige naam van de valuta. |
| **Koers** | Koerstype (Automatisch / Handmatig) en de waarde van de koers. |
| **Opslag** | Een extra opslag bovenop de koers (Geen / Percentage / Vast). |
| **Afronding** | De afrondingsregel die op het omgerekende bedrag wordt toegepast. |
| **Volgorde** | Pijlen omhoog/omlaag om de volgorde in de vervolgkeuzelijst van de valutawisselaar te wijzigen. |
| **Acties** | Verwijder de valuta uit de lijst. |

De basisvaluta is hier **geen** rij — die wordt boven de tabel vermeld en komt uit
**WooCommerce > Instellingen > Algemeen**. In de winkel is het de eerste optie in de valutawisselaar.

## Wat de klant te zien krijgt

*Sinds 1.3.0.*

Onder elke rij staat een voorbeeldregel: `Klant ziet: 100.00 <base> → …`. Deze wordt op de
server berekend door de eigen prijsopmaak van de winkel, niet geschat in de browser, dus er worden dezelfde
koers, opslag, afronding en getalnotatie toegepast als in de winkel — **inclusief wijzigingen die je
nog niet hebt opgeslagen**. Een rij waarvan de koers geen prijs kan opleveren, toont in plaats daarvan een streepje.

## Getalnotatie per valuta

*Sinds 1.3.0.*

**Format bewerken** op een rij opent vijf velden die alleen voor die valuta gelden:

| Veld | Wat het doet |
|---|---|
| **Symbool** | Het symbool dat bij het bedrag wordt getoond |
| **Positie** | Links, rechts, links met spatie of rechts met spatie |
| **Decimalen** | Hoeveel decimalen, 0 tot 4 |
| **Decimaalteken** | Eén teken |
| **Scheidingsteken voor duizendtallen** | Eén teken |

WooCommerce slaat precies één set van deze waarden op voor de hele winkel, omdat het ervan uitgaat dat een winkel
één valuta heeft. Deze waarden gelden per valuta en zijn alleen op die valuta van toepassing.

Invoer wordt gecorrigeerd in plaats van stilzwijgend geaccepteerd — een scheidingsteken van meer dan één teken, een
aantal decimalen buiten 0–4, of een scheidingsteken voor duizendtallen dat gelijk is aan het decimaalteken. Wanneer er een
correctie plaatsvindt, meldt het scherm dat, in plaats van je invoer ongemerkt te wijzigen.

## Is de koers actueel?

*Sinds 1.3.0.*

Elke rij heeft een statusregel en de koptekst van het tabblad toont een samenvattend label:

| Regel | Betekenis |
|---|---|
| **handmatig ingevoerd** | De koers is een **Handmatig**-waarde; er is geen synchronisatie aan te pas gekomen |
| **Nog geen koers — deze valuta wordt niet in de winkel getoond** | De koers is 0 of ontbreekt, dus de winkel laat deze valuta weg |
| **koers opgeslagen, geen synchronisatie geregistreerd** | Er is een koers, maar geen tijdstempel van een synchronisatie voor deze rij |
| **N geleden geüpdatet** | Een synchronisatie heeft deze waarde N geleden opgeleverd |

'Nog geen synchronisatie geregistreerd' betekent precies dat — er is niets geregistreerd. Het beweert niet dat er nooit een synchronisatie is uitgevoerd;
dat is de eerlijke lezing bij een winkel die bijwerkt vanaf een versie die geen tijdstempel bijhield.

## Wanneer de basisvaluta van je winkel verandert {/* #base-currency-change */}

*Sinds 2.4.1.*

Elke koers hoort bij de basisvaluta waarmee hij is ingevoerd of gesynchroniseerd. Als je de basisvaluta wijzigt onder **WooCommerce > Instellingen > Algemeen**, zouden de koersen die je al hebt verkeerde prijzen opleveren. De plugin verbergt daarom elke valuta waarvan de koers nog op de oude basis is gebaseerd: de valutawisselaar toont die niet en bezoekers zien prijzen in de nieuwe basisvaluta. Bestaande bestellingen worden niet beïnvloed.

Zolang er iets wacht, verschijnt er een melding op de beheerschermen en vermeldt **Valuta's beheren** welke valuta's verborgen zijn. Zo maak je ze weer zichtbaar:

- **Automatisch**-koersen: kort na de wijziging wordt vanzelf één synchronisatie uitgevoerd. Wil je niet wachten, klik dan op **Koersen nu synchroniseren**. Als de bron geen koers voor een valuta teruggeeft, biedt de rij **Opnieuw proberen**, of je kunt de koers op **Handmatig** zetten en zelf invoeren.
- **Handmatig**-koersen: een synchronisatie laat deze ongemoeid. Voer de nieuwe koers in en sla op, of klik, als het getal al klopt voor de nieuwe basis, op die rij op **Deze koers is correct ten opzichte van …**.

De melding kan niet worden weggeklikt. Ze verdwijnt zodra er geen ingeschakelde valuta meer wacht.

## Een valuta toevoegen

1. Klik op **+ Nieuwe valuta**.
2. Kies een valuta uit de vervolgkeuzelijst (de basisvaluta en valuta's die je al hebt toegevoegd, staan er niet in).
3. Klik op **Toevoegen**.
4. Stel de koers, opslag en afronding in.
5. Klik op **Wijzigingen opslaan**.

Een nieuw toegevoegde valuta begint met: ingeschakeld, koerstype **Automatisch**, opslag **Geen**, afronding **Geen**.

## Koerstypen

- **Automatisch** — het koersveld is alleen-lezen; de waarde komt uit een synchronisatie.
- **Handmatig** — je typt de koers zelf in, met maximaal 6 decimalen.

Synchroniseren werkt alleen **Automatisch**-koersen bij. Een **Handmatig**-koers behoudt de waarde die je hebt ingevoerd totdat je die zelf wijzigt.

## Opslagen

Drie manieren om een opslag bovenop de wisselkoers toe te voegen:

| Type | Effect | Voorbeeld (koers 0.92) |
|---|---|---|
| **Geen** | Geen opslag | Effectieve koers 0.92 |
| **Percentage** | De koers wordt met een percentage verhoogd | 2.5% → 0.92 × 1.025 = 0.943 |
| **Vast** | Er wordt een vast bedrag bij de koers opgeteld | 0.03 → 0.92 + 0.03 = 0.95 |

Een opslag van het type **Vast** wordt bij de koers opgeteld, niet bij de prijs. Hetzelfde getal telt daardoor zwaarder als de koers klein is: 1 bij een koers van 0.0193 maakt prijzen ongeveer 53 keer zo hoog. *Sinds 2.5.0* toont de rij de som onder een vaste opslag boven nul, en een waarschuwing als prijzen minstens anderhalf keer zo hoog worden.

## Afronding

Afronding vindt plaats **nadat** de koers en opslag zijn toegepast, en is niet beperkt tot productprijzen — sinds 1.1.0 worden verzendkosten, toeslagen en kortingen van kortingsbonnen op dezelfde manier afgerond.

| Type | Effect |
|---|---|
| **Geen** | Geen afronding |
| **Dichtstbijzijnde** | Rondt af naar het dichtstbijzijnde veelvoud van de stap |
| **Naar boven afronden** | Rondt naar boven af naar het volgende veelvoud van de stap |
| **Naar beneden afronden** | Rondt naar beneden af naar het vorige veelvoud van de stap |

Als je iets anders dan **Geen** kiest, verschijnen er twee extra velden:

- **Step** — waarop wordt afgerond (bijv. `1`, `5`, `0.5`)
- **Aftrekken** — een bedrag dat na het afronden wordt afgetrokken, handig voor psychologische prijzen

**Voorbeeld:** een omgerekende prijs van 47.30, Naar boven afronden, stap 1, aftrekken 0.01 → **47.99**.

Een stap van `0` schakelt afronding uit.

## Koersen synchroniseren

**Koersen synchroniseren** haalt direct de actuele koersen op en schrijft ze in de tabel. Hiervoor heeft je server uitgaande HTTP-toegang nodig — het werkt niet offline.

Koersen komen, in deze volgorde, van:

1. **ExchangeRate-API** (primair) — `api.exchangerate-api.com`
2. **Europese Centrale Bank** (terugvaloptie) — de dagelijkse referentiefeed op `www.ecb.europa.eu`

Beide zijn gratis en vereisen geen API-sleutel. De plugin probeert ze in volgorde en stopt
bij de eerste die antwoordt; als geen van beide antwoordt, blijven je bestaande koersen behouden.
Opgehaalde koersen worden 1 dag in de cache bewaard, en die cache vormt de basis voor de
prijsweergave die klanten zien. **Koersen synchroniseren** — of je nu op de knop klikt,
`wp mhmcs rates-sync` uitvoert of de geplande taak laat draaien — slaat de cache altijd over
en gaat rechtstreeks naar de API.

*Sinds 2.5.0.* Als je basisvaluta niet USD is, stuurt de plugin ExchangeRate-API een tweede verzoek, voor de USD-tabel, en berekent kleine koersen daarmee nauwkeuriger. Mislukt dat verzoek, dan worden de koersen gebruikt zoals de bron ze geeft.

*Gewijzigd in 2.1.0.* De keten had vroeger twee terugvalopties, Currency API en daarna
Frankfurter, en heeft er nu één. De dekking is ongewijzigd — de ECB-feed was al
de laatste stap van de oude keten, ongeveer dertig valuta's — alleen de
tussenstap is verdwenen. Als je winkel uitgaande verzoeken beperkt tot een
toegestane lijst, sta dan `www.ecb.europa.eu` toe.

Als je toegang tot de server hebt, kun je koersen ook via de opdrachtregel synchroniseren of de cache legen — zie [WP-CLI-opdrachten](/docs/wp-cli).

De volledige veelgestelde vragen staan op de pagina [Veelgestelde vragen](/docs/faq); de volledige lijst met bekende beperkingen staat
op de pagina [Bekende beperkingen](/docs/known-limits).
