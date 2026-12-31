---
slug: currency-switcher-v2.4.0-release
title: "Currency Switcher 2.4.0 — un'API di conversione per altri plugin"
authors: [maxhandmade]
tags: [release, currency-switcher]
date: 2026-12-05T12:00
---

La versione 2.4.0 permette ad altri plugin di convertire gli importi con i tassi del tuo negozio e di escludere un prodotto dal suo prezzo fisso. Il pagamento di un ordine esistente ora mantiene la valuta in cui l'ordine è stato effettuato. Non c'è nulla da configurare.

{/* truncate */}

## Un'API di conversione per altri plugin

Un plugin che mostra o addebita importi propri, come un plugin di prenotazioni o di noleggi, ora può convertirli con quattro funzioni: `mhmcs_convert()`, `mhmcs_can_convert()`, `mhmcs_get_rate()` e `mhmcs_get_decimals()`. `mhmcs_convert()` usa lo stesso tasso, la stessa maggiorazione e la stessa regola di arrotondamento che il tuo negozio applica a una riga del carrello, quindi l'importo mostrato da un altro plugin corrisponde a quanto addebitato dal carrello. Una valuta in cui non è possibile vendere viene rifiutata con un motivo, invece di restituire un numero sbagliato. I dettagli si trovano nella nuova pagina [Per sviluppatori](/docs/developers).

## Un altro plugin può escludere un prodotto dal suo prezzo fisso

Un [prezzo fisso per prodotto](/docs/fixed-prices) sostituisce il prezzo convertito. Questo va bene per un prodotto normale, ma non per un prodotto il cui importo viene impostato da un altro plugin su ogni riga del carrello, come una prenotazione il cui prezzo varia da prenotazione a prenotazione. Il nuovo filtro `mhmcs_use_fixed_price` permette a quel plugin di dire "converti invece il prezzo di questo prodotto al tasso di cambio". Non cambia nulla a meno che un plugin non usi il filtro.

## Il pagamento di un ordine esistente ne mantiene la valuta

Quando un ordine già esistente veniva pagato tramite il pagamento a blocchi, ad esempio da un link di pagamento aperto su un altro dispositivo o per un ordine creato da un altro plugin in una valuta prestabilita, il plugin vi registrava la valuta del visitatore che stava pagando. La valuta e il tasso registrati nell'ordine potevano quindi non corrispondere ai suoi totali. Ora l'ordine mantiene la valuta in cui è stato effettuato. Il pagamento normale non cambia.

## Inoltre in questa versione

La scheda Informazioni ora elenca tutte e quattro le lingue in cui è scritta questa documentazione: inglese, turco, tedesco e spagnolo.

[2.4.0 su GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.4.0)
