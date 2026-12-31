---
slug: currency-switcher-v2.2.0-release
title: "Currency Switcher 2.2.0 — Gli indirizzi IP dei visitatori non lasciano più il tuo server"
authors: [maxhandmade]
tags: [release, currency-switcher, privacy, geolocation]
date: 2026-09-07T13:25
---

La 2.2.0 è una correzione per la privacy. Su un negozio senza un database MaxMind locale, la geolocalizzazione poteva inviare l'indirizzo IP di ogni nuovo visitatore a un servizio di geolocalizzazione remoto. Ora non può più farlo. Inoltre, la geolocalizzazione è disattivata per impostazione predefinita sulle nuove installazioni. Se la usi, leggi l'ultima sezione: su alcuni negozi ora serve un'impostazione per continuare a farla funzionare.

{/* truncate */}

## Cosa è cambiato

Per rilevare la valuta di un visitatore, il plugin chiede a WooCommerce in quale paese si trova il visitatore. Quando WooCommerce non aveva un database MaxMind locale, questa richiesta poteva ripiegare su un servizio di geolocalizzazione remoto, che riceveva l'indirizzo IP del visitatore. Il codice del negozio di WooCommerce disattiva questo ripiego; questo plugin chiamava la stessa funzione con i valori predefiniti, quindi per questa funzionalità il ripiego restava attivo. La 2.2.0 lo disattiva anch'essa. Il rilevamento ora usa solo l'header del paese di CloudFlare o un database MaxMind sul tuo server: **nessun dato sul visitatore lascia il tuo server**.

## La geolocalizzazione è disattivata sulle nuove installazioni

Ricavare il paese di un visitatore dal suo indirizzo IP è un trattamento di dati, quindi su una nuova installazione ora è qualcosa che attivi deliberatamente, nella scheda **Avanzate**. **I negozi che si aggiornano mantengono l'impostazione che avevano già**: nulla viene disattivato al posto tuo.

## ⚠️ Se usi la geolocalizzazione senza CloudFlare o MaxMind

Il rilevamento ora non troverà nulla invece di interrogare un servizio remoto, e i visitatori mantengono la tua valuta di base finché non ne scelgono una. Per mantenere la funzionalità, aggiungi una chiave di licenza gratuita MaxMind GeoLite2 in **WooCommerce > Impostazioni > Integrazione > MaxMind Geolocation**. WooCommerce scarica quindi il database e lo mantiene aggiornato, e ogni ricerca avviene sul tuo server. La scheda Avanzate ora indica cosa richiede la geolocalizzazione, che sia attivata o meno. Dettagli: [Impostazioni avanzate](/docs/advanced-settings) e [Rilevamento della valuta](/docs/currency-detection).

[2.2.0 su GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.2.0)
