---
slug: currency-switcher-v2.1.0-release
title: "Currency Switcher 2.1.0 — Su WordPress.org, con un unico prefisso ovunque"
authors: [maxhandmade]
tags: [release, currency-switcher, css, rest-api]
date: 2026-08-30T15:27
---

MHM Currency Switcher è ora presente su WordPress.org e la 2.1.0 è la versione con cui è arrivato: da qui in avanti WordPress ne propone gli aggiornamenti come per qualsiasi altro plugin. La release completa inoltre una revisione dei nomi che cambia tre cose su cui il codice personalizzato può fare affidamento, quindi se hai scritto CSS, JavaScript o PHP che interagiscono con il plugin, leggi la prima sezione prima di aggiornare.

{/* truncate */}

## Prima di aggiornare: tre cose hanno cambiato nome o forma

**Classi CSS.** Ogni classe usata dal selettore di valuta ha cambiato il prefisso da `mhm-cs-` a `mhmcs-`: `.mhm-cs-switcher` ora è `.mhmcs-switcher`, `.mhm-cs-dropdown` ora è `.mhmcs-dropdown`, e così via per ogni classe. Non viene mantenuto alcun alias per i vecchi nomi, quindi il CSS o il JavaScript personalizzato scritto su di essi smette di corrispondere una volta aggiornato. L'elenco completo è nella pagina [Classi CSS](/docs/css).

**Il fallback dei tassi di cambio.** Quando la fonte principale dei tassi non è raggiungibile, il plugin ora effettua una sola richiesta al feed giornaliero dei tassi di riferimento della Banca Centrale Europea. La catena in due fasi aggiunta nella 2.0.0 (prima Currency API, poi Frankfurter) è stata eliminata. La copertura non cambia, circa trenta valute, perché la BCE era già l'ultimo passaggio della vecchia catena. Se il tuo codice filtra l'indirizzo di fallback, l'argomento `$source` del filtro `mhmcs_fallback_rates_url` ora è sempre `ecb`. Consulta [Gestire le valute](/docs/managing-currencies).

**L'endpoint pubblico dei tassi.** La route REST `GET /mhmcs/v1/rates` non autenticata è stata rimossa: ripeteva ciò che la pagina mostra già nei prezzi. Le route autenticate usate dalla schermata delle impostazioni non sono interessate. Consulta il [riferimento della REST API](/docs/rest-api).

## Avvisi più discreti, nel posto giusto

- I due avvisi di compatibilità con la cache possono essere posticipati. Il posticipo nasconde un avviso solo per il problema rilevato in quel momento: se più avanti compare un problema di cache nuovo e diverso, l'avviso ritorna invece di restare in silenzio per sempre. *In seguito: nella 2.2.1 un posticipo dura finché l'avviso non si risolve; consulta le [note della 2.2.1](/blog/currency-switcher-v2.2.1-release).*
- L'avviso di WooCommerce mancante e i due avvisi sulla cache ora compaiono solo nelle schermate a cui appartengono invece che in ogni schermata di amministrazione, e solo alle persone che possono intervenire: gli utenti che possono attivare i plugin per il primo, gli utenti che possono gestire WooCommerce per gli altri due.

## Inoltre in questa release

- La migrazione delle impostazioni per le installazioni mai aggiornate oltre la release 2026-03 è stata rimossa, insieme ai corrispondenti rami per le vecchie opzioni nella routine di disinstallazione. Tutte le versioni rilasciate dalla 1.0.0 (2026-07) in poi non sono interessate.
- Gli ultimi nomi `mhm-cs-`, `mhm_cs_` e `mhm_currency_switcher_` rimasti nel plugin sono stati rinominati con il prefisso `mhmcs`.
- Il pacchetto della release non include più i file di traduzione compilati. *In seguito: la 2.2.1 reintegra la traduzione turca nel plugin; consulta le [note della 2.2.1](/blog/currency-switcher-v2.2.1-release).*

[2.1.0 su GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.1.0)
