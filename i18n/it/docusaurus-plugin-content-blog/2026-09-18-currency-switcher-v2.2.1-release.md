---
slug: currency-switcher-v2.2.1-release
title: "Currency Switcher 2.2.1 — Il turco all'interno del plugin e avvisi della cache che restano al loro posto"
authors: [maxhandmade]
tags: [release, currency-switcher, translation, cache]
date: 2026-09-18T20:07
---

La versione 2.2.1 corregge due problemi visibili. Su un sito in turco il plugin appariva in inglese, e i due avvisi di compatibilità con la cache continuavano a sparire e ricomparire. Entrambi sono stati risolti e dopo l'aggiornamento non devi fare nulla.

{/* truncate */}

## La traduzione turca è inclusa nel plugin

Se installato da WordPress.org, il plugin appariva in inglese su un sito in turco: il pacchetto della versione non includeva i file di traduzione compilati e non esisteva alcun pacchetto di lingua di WordPress.org che li sostituisse. Ora sono di nuovo nel pacchetto. Su WordPress 6.8 e versioni successive l'intero plugin è in turco. Su 6.6 e 6.7 la schermata delle impostazioni è in turco, ma i testi che provengono dal codice PHP del plugin, come l'etichetta del menu, restano in inglese — vedi [Limiti noti](/docs/known-limits). Altre lingue possono essere aggiunte su [translate.wordpress.org](https://translate.wordpress.org/projects/wp-plugins/mhm-currency-switcher/).

## Gli avvisi della cache non vanno e vengono più

I due avvisi di compatibilità con la cache venivano rimossi, insieme al posticipo di ogni amministratore, ogni volta che una pagina non era in grado di mostrare il problema — un cliente che apriva il carrello, oppure tu che navigavi nel negozio da utente connesso — e la visualizzazione di pagina successiva li faceva ricomparire. Ora ogni controllo arriva a una di tre risposte: il problema c'è, la pagina è a posto, oppure questa pagina non può stabilirlo. Un avviso continua a indicare la prima pagina in cui è stato rilevato il problema e viene rimosso solo quando quella stessa pagina viene visualizzata senza il problema, quando quella pagina non esiste più o quando salvi le impostazioni con la compatibilità con la cache disattivata. **Posticipa finché non cambia** ora viene mantenuto, ed entrambi gli avvisi indicano quando verranno rimossi. Il funzionamento di ciascun avviso è descritto nelle [FAQ](/docs/faq).

[2.2.1 su GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.2.1)
