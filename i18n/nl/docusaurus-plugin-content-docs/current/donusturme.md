---
sidebar_position: 10
title: "Valutaconversie"
slug: /currency-conversion
---

# Valutaconversie

## De formule

```
Converted price = Base price × Effective rate   → rounding (if set)
```

De effectieve koers verwerkt het type opslag dat een valuta heeft:

| Type opslag | Formule |
|---|---|
| Geen | Effectieve koers = Ruwe koers |
| Percentage | Effectieve koers = Ruwe koers × (1 + Opslag / 100) |
| Vast | Effectieve koers = Ruwe koers + Vaste opslag |

**Voorbeeld** — basisvaluta TRY, productprijs 500:

| Valuta | Ruwe koers | Opslag | Effectieve koers | Omgerekende prijs |
|---|---|---|---|---|
| EUR | 0.0267 | 2,5% | 0.0274 | €13.68 |
| USD | 0.0293 | Geen | 0.0293 | $14.65 |
| GBP | 0.0230 | 0.002 vast | 0.0250 | £12.50 |

Als de koers van een valuta 0 is, of de valuta niet gevonden kan worden, blijft de prijs onomgerekend in plaats van dat deze als nul wordt getoond.

Afronding (Dichtstbijzijnde / Naar boven / Naar beneden, met een stapgrootte en een optioneel af te trekken bedrag — zie [Valuta's beheren](/docs/managing-currencies)) wordt **na** de koers en opslag toegepast. Dit is niet beperkt tot productprijzen — sinds 1.1.0 geldt het ook voor verzendkosten en winkelwagenkosten, en voor kortingsbonnen met een vast bedrag.

## Wat wordt omgerekend

| Veld | Gedrag |
|---|---|
| Productprijs (normaal en uitverkoop) | Omgerekend, afgerond |
| Variatieprijzen en prijsbereiken | Omgerekend, afgerond |
| Winkelwagen- en bestellingstotalen | Berekend op basis van de al omgerekende regelitems |
| Winkelwagenkosten | Omgerekend, afgerond |
| Verzendkosten | Omgerekend, afgerond |
| Verzendbelasting | Omgerekend, **niet afgerond** — deze volgt de verzendkosten |
| Kortingsbonnen met een vast bedrag | Omgerekend, afgerond |
| Minimale/maximale besteding voor kortingsbon | Omgerekend, **niet afgerond** |

Kortingsbonnen op basis van een percentage blijven ongemoeid — 10% korting is 10%, ongeacht de valuta.

De twee rijen met "niet afgerond" zijn bewust zo, geen vergissingen: noch een verzendbelastingregel, noch een bestedingsdrempel voor een kortingsbon is een bedrag dat de klant rechtstreeks betaalt, dus door een van beide af te ronden zou je een regel wijzigen (een belastingberekening, een door de verkoper ingestelde drempel) in plaats van een prijs op het scherm netjes te maken.

## Bestellingen

De valuta, koers en basisvaluta die actief waren bij het afrekenen worden bij de bestelling opgeslagen. Beheerschermen voor bestellingen en bestellings-e-mails tonen altijd het bedrag dat de klant daadwerkelijk heeft betaald, in de valuta waarin hij heeft betaald — en bestellingen die zijn geplaatst voordat je de plugin installeerde, of vóór een bepaalde prijswijziging, worden nooit met terugwerkende kracht herschreven.
