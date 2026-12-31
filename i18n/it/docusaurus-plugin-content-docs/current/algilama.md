---
sidebar_position: 9
title: "Rilevamento della valuta"
slug: /currency-detection
---

# Rilevamento della valuta

Ogni punto del sito in cui compare un prezzo — il rendering delle pagine, il carrello, l'endpoint di conversione — determina la valuta del visitatore attraverso la stessa identica catena di quattro passaggi, in quest'ordine:

1. **Cookie** — priorità più alta.
2. **Parametro URL** (`?currency=EUR`).
3. **Geolocalizzazione** — solo quando è attivata nelle [Impostazioni avanzate](/docs/advanced-settings).
4. **Valuta di base** — il fallback.

Un codice trovato in qualsiasi passaggio viene scartato (e la catena passa al successivo) a meno che non sia la valuta di base del negozio o una valuta che hai abilitato. Esiste un'unica implementazione di questa regola, condivisa da tutti i chiamanti — nessuna pagina o endpoint ha una propria copia che potrebbe discostarsene silenziosamente.

## Cookie

Ci sono **tre** punti distinti in cui questo cookie viene scritto — se un visitatore resta bloccato sulla valuta sbagliata, la soluzione dipende da quale di essi è coinvolto:

1. **Selezione dal selettore.** Quando un visitatore sceglie una valuta dal menu a tendina, è il browser (`switcher.js`) a scrivere direttamente il cookie.
2. **Geolocalizzazione, lato server.** `detect_from_geolocation()` mette in coda ciò che trova e `prime_currency_cookie()` — agganciato a `template_redirect`, priorità 0 — lo scrive nel cookie, **a meno che il rendering corrente non sia uno che una cache di pagina sta per memorizzare.** Su un rendering memorizzabile in cache (modalità di compatibilità con la cache attiva, visitatore non connesso, qualsiasi pagina front-end diversa da carrello, pagamento o account — e non una pagina in cui un tema o un plugin definisce la costante del carrello di WooCommerce, vedi le [FAQ](/docs/faq)) questa scrittura viene saltata di proposito: scriverla lì incorporerebbe nell'HTML in cache la valuta geolocalizzata di un visitatore, servendola poi a chiunque carichi quella pagina in seguito.
3. **Geolocalizzazione, lato client.** Esattamente sui rendering memorizzabili in cache in cui il passaggio 2 si ritira, il browser chiama direttamente l'[endpoint di conversione](/docs/rest-api); se la risposta restituisce `detected: true`, è `price-converter.js` a scrivere il cookie. I passaggi 2 e 3 sono complementari, non sovrapposti — per ogni rendering ne viene eseguito sempre solo uno.

Tutti e tre scrivono gli stessi attributi (30 giorni, `path=/`, `SameSite=Lax`, `Secure` solo su HTTPS) — mantenuti volutamente allineati tra due script separati e il lato PHP, perché un solo attributo non allineato significa che la scelta di un visitatore smette silenziosamente di essere mantenuta in una modalità ma non nelle altre.

| Proprietà | Valore |
|---|---|
| Nome | `mhmcs_currency` |
| Durata | 30 giorni |
| Percorso | `/` (su tutto il sito) |
| Secure | Sì, sui siti HTTPS |
| SameSite | Lax |
| HttpOnly | No |

## Parametro URL

Aggiungere `?currency=EUR` a un link seleziona una valuta per quella visualizzazione di pagina:

```
https://yourstore.com/product-page/?currency=EUR
https://yourstore.com/shop/?currency=USD
```

Utile per i link delle campagne. È **di sola lettura** per quella richiesta — di proposito non scrive alcun cookie, quindi al caricamento della pagina successiva il visitatore torna a ciò che indica il cookie (o la geolocalizzazione), non il parametro. Se un cookie è già impostato, il parametro non ha alcun effetto, poiché il cookie viene controllato per primo. Usa il selettore stesso se vuoi che una scelta venga mantenuta.

## Geolocalizzazione

Viene eseguita solo quando è abilitata e solo se non esiste ancora un cookie. Consulta le [Impostazioni avanzate](/docs/advanced-settings) per l'ordine di ricerca CloudFlare/MaxMind e per cosa succede quando non riesce a determinare un paese.

## Valuta di base

Il fallback quando nessuno dei passaggi precedenti ha prodotto una valuta utilizzabile — qualunque sia la valuta di base impostata in WooCommerce.

## Un'eccezione: l'endpoint di conversione

La richiesta [`POST /convert`](/docs/rest-api) lato browser della modalità di compatibilità con la cache passa attraverso questa stessa catena, ma con la scrittura del cookie e la geolocalizzazione entrambe disattivate per quella singola richiesta — in quella modalità il cookie è gestito dal browser e una scrittura lato server entrerebbe in conflitto con esso.
