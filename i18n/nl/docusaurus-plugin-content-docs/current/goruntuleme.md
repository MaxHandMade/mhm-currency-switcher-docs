---
sidebar_position: 4
title: "Weergaveopties"
slug: /display-options
---

# Weergaveopties

**WooCommerce > MHM Currency > Weergave opties**

## Uiterlijk van de wisselaar

| Instelling | Wat het doet | Standaard |
|---|---|---|
| **Vlagicoon tonen** | Toont een landvlag naast de valuta | Aan |
| **Valutanaam tonen** | Toont de volledige naam (bijv. "US Dollar") | **Uit** |
| **Valutasymbool tonen** | Toont het symbool (bijv. "$", "€") | Aan |
| **Valutacode tonen** | Toont de ISO-code (bijv. "USD", "EUR") | Aan |

Het label wordt opgebouwd uit de onderdelen die aan staan, in deze volgorde: symbool → code → naam. Als je alle vier uitzet, blijft het label niet leeg — dan wordt als terugvaloptie de valutacode getoond.

## Grootte van de wisselaar

| Grootte | Lettergrootte |
|---|---|
| Klein | 12px |
| Gemiddeld (standaard) | 14px |
| Groot | 16px |

## Bediening met het toetsenbord

De valutawisselaar kan zonder muis worden gebruikt. Ga er met Tab naartoe en druk dan op **Enter**, **Spatie**, **↓** of **↑** om de lijst te openen bij de huidige valuta. Met **↑ ↓ Home End** beweeg je door de lijst, met **Enter** of **Spatie** kies je een valuta en met **Escape** sluit je de lijst zonder iets te wijzigen. De toetsenbordfocus krijgt een omlijning, ook wanneer de wisselaar in een navigatiemenu staat.

## Productprijs-widget

Een strook onder de hoofdprijs op productpagina's die de prijs in één keer omgerekend naar meerdere valuta's toont.

| Instelling | Wat het doet |
|---|---|
| **Productprijs-widget inschakelen** | Schakelt de widget in of uit |
| **Te tonen valuta's** | Kies maximaal 5 valuta's |
| **Vlaggen tonen in widget** | Toont een vlag naast elke prijs |

Als de widget is ingeschakeld, verschijnt hij automatisch in het prijsoverzicht van het product — je hoeft er geen shortcode voor toe te voegen. Hij blijft verborgen als er geen valuta is geselecteerd. Hij wordt ook verborgen wanneer de eigen prijs van het product verborgen is: als een thema of plugin prijzen verbergt (een catalogus- of onderhoudsmodus, "log in om prijzen te zien"), verdwijnen de omgerekende prijzen mee. Een plugin die alleen iets aan de prijs toevoegt, zoals een achtervoegsel "incl. btw", verbergt hem niet.

**Voorbeeld:**

```
Product price: $500.00

€459.20 | £395.10 | ¥75,300
```

Een voorbeeldweergave onderaan het tabblad toont je huidige instellingen; het is een vereenvoudigde weergave en het werkelijke uiterlijk hangt af van je thema.

## Wisselen zonder de pagina te herladen

Wanneer de cachecompatibiliteitsmodus aan staat (de standaard — zie [Geavanceerde instellingen](/docs/advanced-settings)) en een bezoeker een andere valuta kiest op een andere pagina dan de winkelwagen-, afreken- of accountpagina, wordt de pagina niet herladen: de plugin schrijft de cookie, rekent de zichtbare prijzen ter plekke om en vernieuwt de mini-winkelwagen. Op de winkelwagen-, afreken- of accountpagina, op een pagina waar een thema of plugin de winkelwagenconstante van WooCommerce definieert (zie de [FAQ](/docs/faq)), voor een ingelogde bezoeker of met cachecompatibiliteit uitgeschakeld, wordt de pagina zoals voorheen herladen.

De volledige FAQ staat op de pagina [FAQ](/docs/faq); de volledige lijst met bekende beperkingen staat
op de pagina [Bekende beperkingen](/docs/known-limits).
