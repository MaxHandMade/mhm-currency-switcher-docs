---
sidebar_position: 12
title: "Riferimento della REST API"
---

# Riferimento della REST API

**Namespace:** `mhmcs/v1` · **URL di base:** `/wp-json/mhmcs/v1/`

La maggior parte dei siti non chiama mai direttamente questi endpoint: il selettore di valuta, il widget del prodotto e la modalità di compatibilità con la cache li usano tutti automaticamente. Sono documentati qui per chi sviluppa un'integrazione o deve fare il debug di una configurazione di cache.

## Endpoint pubblici

### GET `/rates` — rimosso

*Rimosso nella 2.1.0.* L'endpoint pubblico e non autenticato `/mhmcs/v1/rates` è stato eliminato e non ha sostituti: duplicava informazioni che la pagina mostra già nei suoi prezzi. Le route autenticate `/rates/sync` e `/rates/preview` usate dalla schermata delle impostazioni non sono interessate.

### POST `/convert`

*Dalla 1.1.0.* È ciò che il browser chiama, automaticamente, quando la [modalità di compatibilità con la cache](/docs/advanced-settings) è attiva: richiede i prezzi reali dei prodotti contrassegnati in una pagina altrimenti memorizzata in cache nella valuta di base. Invia `product_ids` (fino a 50 per richiesta; il server applica il limite indipendentemente da ciò che invii) e, facoltativamente, un `currency`; omettilo per lasciare che sia il server a [rilevare](/docs/currency-detection) la valuta del visitatore al posto tuo. La risposta riporta quale valuta è stata usata e l'HTML con il prezzo per ciascun ID:

```json
{
    "currency": "EUR",
    "detected": false,
    "prices": { "101": "<span class=\"woocommerce-Price-amount amount\">€13,68</span>" }
}
```

`detected` è `true` solo quando è stato il server stesso a determinare la valuta (la geolocalizzazione è riuscita e nella richiesta non è stato inviato alcun `currency`): è `false` per un `currency` esplicito, e `false` quando anche il rilevamento non ha dato risultati. È importante perché la scrittura del cookie da parte del browser dipende da questo valore: `price-converter.js` salva il cookie solo quando `detected: true`, così un rilevamento non riuscito non viene fissato sulla valuta di base e la geolocalizzazione viene ritentata alla pagina successiva del visitatore.

È non autenticato per scelta progettuale (le pagine che serve sono lette da visitatori non connessi, che non hanno alcun nonce da inviare), ma con un ambito molto ristretto: solo HTML di prodotti già pubblico, nessuna scrittura lato server e un limite di frequenza per indirizzo di **120 richieste al minuto**, modificabile tramite il filtro `mhmcs_convert_rate_limit`. Se lo superi, viene restituito `429` con un header `Retry-After`. Per la spiegazione completa del perché è strutturato così, consulta la domanda ["C'è un limite alla frequenza con cui si può chiamare l'endpoint di conversione?"](/docs/faq) nelle nostre FAQ.

## Endpoint di amministrazione

> Tutti questi endpoint richiedono la capacità `manage_woocommerce`. La schermata delle impostazioni stessa è un client di queste stesse route.

| Metodo | Endpoint | Cosa fa |
|---|---|---|
| GET | `/settings` | Recupera le impostazioni del plugin |
| POST | `/settings` | Salva le impostazioni del plugin |
| GET | `/currencies` | Recupera la valuta di base e le valute configurate |
| POST | `/currencies` | Salva le valute |
| POST | `/currencies/confirm-rate` | Contrassegna un tasso manuale salvato come corretto per la valuta di base attuale *(2.4.1)* |
| POST | `/rates/sync` | Recupera e aggiorna i tassi dalla fonte |
| GET | `/rates/preview` | Tasso grezzo ed effettivo per ciascuna valuta |
| POST | `/rates/preview` | Come sopra, per una configurazione inviata (non salvata): non salva nulla |
| POST | `/cache-notice/snooze-anomaly` | Posticipa l'avviso di amministrazione sull'anomalia della cache *(2.1.0)* |
| POST | `/cache-notice/snooze-fragments` | Posticipa l'avviso di amministrazione sui frammenti della cache *(2.1.0)* |

## Valuta nell'API dei prodotti di WooCommerce

Aggiungi un parametro `currency` agli endpoint dei prodotti di WooCommerce per ottenere i prezzi convertiti:

```bash
curl https://yourstore.com/wp-json/wc/v3/products?currency=EUR
```

`price`, `regular_price` e `sale_price` vengono restituiti convertiti, e viene aggiunto un campo `currency_code`. Se ometti il parametro, o ne invii uno che il tuo negozio non offre, la risposta viene fissata sulla tua valuta di base: in questo modo il risultato dipende solo dalla richiesta, mai dai cookie del chiamante.

Le FAQ complete sono nella pagina [FAQ](/docs/faq); l'elenco completo dei limiti noti è
nella pagina [Limiti noti](/docs/known-limits).
