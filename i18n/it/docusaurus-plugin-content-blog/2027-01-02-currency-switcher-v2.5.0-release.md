---
slug: currency-switcher-v2.5.0-release
title: "Currency Switcher 2.5.0 — tassi piccoli più precisi e cinque nuove lingue"
authors: [maxhandmade]
tags: [release, currency-switcher]
date: 2027-01-02T12:00
---

La versione 2.5.0 rende più precisi i tassi di cambio piccoli, mostra che cosa fa davvero una maggiorazione fissa e aggiunge cinque lingue. Aumentano anche le versioni minime, quindi leggi prima la sezione seguente.

{/* truncate */}

## Prima di aggiornare

La versione 2.5.0 richiede **WordPress 7.0, WooCommerce 11.1 e PHP 8.2** o versioni successive.

- **Con una versione precedente di WordPress o PHP,** WordPress non installa l'aggiornamento. La tua versione attuale continua a funzionare.
- **Con una versione precedente di WooCommerce,** aggiorna prima WooCommerce e poi questo plugin.

## I tassi piccoli sono più precisi

Se la valuta di base del tuo negozio è debole, i suoi tassi sono numeri piccoli e la fonte ne fornisce solo circa tre cifre. Con la lira turca come base, una lira arrivava come 0.0193 dollari statunitensi invece di 0.01933. Ora il plugin richiede anche la tabella in dollari e ne ricava le cifre mancanti. Non devi impostare nulla: ci pensa la prossima sincronizzazione. Vedi [Gestire le valute](/docs/managing-currencies).

## Guarda che cosa fa una maggiorazione fissa

Una maggiorazione fissa si aggiunge al tasso di cambio, non al prezzo. Con un tasso piccolo la differenza è grande: una maggiorazione di 1 su un tasso di 0.0193 moltiplica i prezzi per circa 53. **Gestisci valute** ora mostra la somma sotto la maggiorazione e ti avvisa quando i prezzi aumentano molto. Il calcolo in sé non è cambiato.

## Altre cinque lingue

Il plugin è ora disponibile anche in francese, italiano, portoghese brasiliano, olandese e polacco. Sono traduzioni automatiche che nessun madrelingua ha ancora revisionato. Puoi proporre correzioni su [translate.wordpress.org](https://translate.wordpress.org/projects/wp-plugins/mhm-currency-switcher/).

## Correzioni

- Dopo un cambio della valuta di base, un prodotto con variazioni poteva continuare a mostrare la vecchia fascia di prezzo. Il carrello ha sempre addebitato il prezzo corretto.
- Nel menu di Storefront l'elenco delle valute poteva aprirsi fuori dallo schermo.
- Nel menu di Astra l'elenco delle valute era diverse volte più alto del dovuto.
- Sul telefono l'ultima scheda delle impostazioni era fuori dallo schermo.

[2.5.0 su GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.5.0)
