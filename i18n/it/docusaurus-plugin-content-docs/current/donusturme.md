---
sidebar_position: 10
title: "Conversione di valuta"
slug: /currency-conversion
---

# Conversione di valuta

## La formula

```
Converted price = Base price × Effective rate   → rounding (if set)
```

Il tasso effettivo incorpora qualunque tipo di maggiorazione abbia una valuta:

| Tipo di maggiorazione | Formula |
|---|---|
| Nessuna | Tasso effettivo = Tasso grezzo |
| Percentuale | Tasso effettivo = Tasso grezzo × (1 + Maggiorazione / 100) |
| Fissa | Tasso effettivo = Tasso grezzo + Maggiorazione fissa |

**Esempio** — valuta di base TRY, prezzo del prodotto 500:

| Valuta | Tasso grezzo | Maggiorazione | Tasso effettivo | Prezzo convertito |
|---|---|---|---|---|
| EUR | 0.0267 | 2,5% | 0.0274 | €13.68 |
| USD | 0.0293 | Nessuna | 0.0293 | $14.65 |
| GBP | 0.0230 | 0.002 fissa | 0.0250 | £12.50 |

Se il tasso di una valuta è 0, o se la valuta non viene trovata, il prezzo resta non convertito invece di essere mostrato come zero.

L'arrotondamento (Al più vicino / Per eccesso / Per difetto, in base a un passo e a un importo da sottrarre facoltativo — vedi [Gestire le valute](/docs/managing-currencies)) viene applicato **dopo** il tasso e la maggiorazione. Non si limita ai prezzi dei prodotti: dalla versione 1.1.0 si applica anche alle spedizioni e alle commissioni del carrello, oltre ai coupon a importo fisso.

## Cosa viene convertito

| Campo | Comportamento |
|---|---|
| Prezzo del prodotto (normale e in saldo) | Convertito, arrotondato |
| Prezzi delle varianti e intervalli di prezzo | Convertiti, arrotondati |
| Totali del carrello e dell'ordine | Calcolati a partire dalle voci già convertite |
| Commissioni del carrello | Convertite, arrotondate |
| Costo di spedizione | Convertito, arrotondato |
| Imposta sulla spedizione | Convertita, **non arrotondata** — segue il costo di spedizione |
| Coupon a importo fisso | Convertiti, arrotondati |
| Spesa minima/massima del coupon | Convertita, **non arrotondata** |

I coupon in percentuale non vengono modificati: uno sconto del 10% resta del 10% indipendentemente dalla valuta.

Le due righe "non arrotondata" sono intenzionali, non sviste: né una riga di imposta sulla spedizione né una soglia di spesa di un coupon sono importi che il cliente paga direttamente, quindi arrotondarli significherebbe modificare una regola (un calcolo fiscale, una soglia stabilita dal commerciante) anziché sistemare un prezzo sullo schermo.

## Ordini

La valuta, il tasso e la valuta di base attivi al momento del pagamento vengono salvati nell'ordine. Le schermate di amministrazione degli ordini e le email degli ordini mostrano sempre l'importo effettivamente pagato dal cliente, nella valuta in cui l'ha pagato; inoltre, gli ordini effettuati prima che installassi il plugin, o prima di una determinata modifica di prezzo, non vengono mai riscritti retroattivamente.
