---
sidebar_position: 2
title: "Installazione"
slug: /installation
---

# Installazione e requisiti

## Requisiti

| Requisito | Versione minima |
|---|---|
| WordPress | 7.0 |
| PHP | 8.2 |
| WooCommerce | 11.1 |

Con una versione precedente di WordPress o PHP, WordPress non installa l'aggiornamento e la tua versione attuale continua a funzionare. Con una versione precedente di WooCommerce, aggiorna WooCommerce prima di questo plugin.

Questa è l'unica pagina di questo sito che indica questi requisiti minimi: consultali qui, non altrove.

## Installa il plugin

1. Carica la cartella `mhm-currency-switcher` in `/wp-content/plugins/`, oppure installalo direttamente dalla schermata dei plugin di WordPress.
2. Attivalo dal menu **Plugin**.
3. Assicurati che WooCommerce sia installato e attivo: senza di esso il plugin non fa nulla e lo segnala con un avviso nell'area di amministrazione.
4. Vai su **WooCommerce > MHM Currency**.

Per vedere la schermata delle impostazioni ti serve la capacità `manage_woocommerce` (i ruoli Shop manager e Amministratore la hanno per impostazione predefinita).

## Cosa trovi subito dopo l'attivazione

- **L'elenco delle valute è inizialmente vuoto.** Nessuna valuta è aggiunta in anticipo; aggiungi tu quelle che desideri.
- Il rilevamento tramite geolocalizzazione è inizialmente **disattivato** (dalla 2.2.0). Ricavare il paese di un visitatore dal suo indirizzo IP è un trattamento di dati, quindi spetta a te attivarlo consapevolmente. I negozi che effettuano l'aggiornamento mantengono la scelta che avevano già fatto.
- L'aspetto del selettore di valuta parte con queste impostazioni predefinite: bandiera **attiva**, simbolo **attivo**, codice **attivo**, nome della valuta **disattivato**, dimensione **Medio**.
- La modalità di compatibilità con la cache è inizialmente **attiva**: consulta [Impostazioni avanzate](/docs/advanced-settings) per sapere cosa fa.

La valuta di base del tuo negozio proviene sempre dalle impostazioni di WooCommerce (**WooCommerce > Impostazioni > Generale > Opzioni valuta**). Non puoi aggiungere la valuta di base all'elenco delle valute del plugin: è già il punto di partenza della conversione.

## Le cinque schede delle impostazioni

| Scheda | Cosa contiene |
|---|---|
| **Gestisci valute** | L'elenco delle valute: tasso, maggiorazione, arrotondamento, ordinamento |
| **Opzioni di visualizzazione** | L'aspetto del selettore di valuta e il widget del prezzo del prodotto |
| **Avanzate** | Geolocalizzazione, la pianificazione dell'aggiornamento automatico dei tassi e la compatibilità con la cache |
| **Come si usa** | Snippet da copiare per ogni punto del tuo sito in cui puoi inserire il selettore di valuta |
| **Info** | La versione del plugin, con i link alla documentazione, all'assistenza e al codice sorgente |

Le modifiche non salvate fanno comparire una barra nella parte superiore della schermata. **Salva le modifiche** compare sia in quella barra sia in fondo alla pagina e salva tutte le schede con un'unica richiesta.

## Lingue {/* #languages */}

Il plugin è disponibile in inglese, turco, tedesco, spagnolo, francese, italiano, portoghese brasiliano, olandese e polacco e, su un sito in una di queste lingue, l'intero plugin appare in quella lingua su ogni versione di WordPress supportata (7.0 e successive). Quando WordPress.org dispone di un pacchetto di lingua per la tua lingua, il pacchetto ha la precedenza e la traduzione propria del plugin completa i testi che il pacchetto non contiene ancora. Le traduzioni in altre lingue vengono realizzate su [translate.wordpress.org](https://translate.wordpress.org/projects/wp-plugins/mhm-currency-switcher/), dove chiunque abbia un account WordPress.org può contribuire.

Le FAQ complete si trovano nella pagina [FAQ](/docs/faq); l'elenco completo dei limiti noti si trova
nella pagina [Limiti noti](/docs/known-limits).
