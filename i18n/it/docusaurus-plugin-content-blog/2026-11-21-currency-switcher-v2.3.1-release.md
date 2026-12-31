---
slug: currency-switcher-v2.3.1-release
title: "Currency Switcher 2.3.1 — tedesco e spagnolo, e traduzioni che arrivano in ogni schermata"
authors: [maxhandmade]
tags: [release, currency-switcher]
date: 2026-11-21T09:40
---

 La 2.3.1 aggiunge le traduzioni in tedesco e spagnolo e cambia la traduzione che il plugin usa quando ce n'è più di una. Non cambia nient'altro e non c'è nulla da configurare.

{/* truncate */}

## Tedesco e spagnolo

Il plugin ora è disponibile in inglese, turco, tedesco e spagnolo. Su un sito in tedesco o in spagnolo la schermata delle impostazioni, le voci di menu, gli avvisi di amministrazione e il selettore di valuta appaiono in quella lingua. Consulta [Lingue](/docs/installation#languages).

## Le traduzioni di WordPress.org arrivano nella schermata delle impostazioni

Le traduzioni realizzate su [translate.wordpress.org](https://translate.wordpress.org/projects/wp-plugins/mhm-currency-switcher/) arrivano come pacchetto di lingua. Finora la schermata delle impostazioni ignorava il pacchetto per le lingue incluse nel plugin e mostrava sempre la traduzione del plugin stesso, quindi una correzione fatta su translate.wordpress.org non vi arrivava mai. Ora il pacchetto di lingua ha la precedenza in ogni schermata.

## Il testo mancante ricorre alla traduzione del plugin

Un pacchetto di lingua può restare indietro rispetto a una nuova versione: il testo aggiunto nella versione appare in inglese finché i traduttori non lo recuperano. Ora quel testo usa invece la traduzione del plugin stesso, e il pacchetto di lingua continua ad avere la precedenza ovunque contenga il testo.

## WordPress 6.6 e 6.7

Su WordPress 6.6 e 6.7, le voci di menu, gli avvisi di amministrazione e il selettore di valuta restavano in inglese anche quando il plugin includeva una traduzione per la tua lingua. Ora sono tradotti anche lì, così il plugin appare uguale in ogni versione supportata.

[La 2.3.1 su GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.3.1)
