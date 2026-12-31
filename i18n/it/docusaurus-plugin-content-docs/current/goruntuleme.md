---
sidebar_position: 4
title: "Opzioni di visualizzazione"
slug: /display-options
---

# Opzioni di visualizzazione

**WooCommerce > MHM Currency > Opzioni di visualizzazione**

## Aspetto del selettore

| Impostazione | Cosa fa | Predefinito |
|---|---|---|
| **Mostra l'icona della bandiera** | Mostra la bandiera di un paese accanto alla valuta | Attivo |
| **Mostra il nome della valuta** | Mostra il nome completo (ad es. "Dollaro statunitense") | **Disattivo** |
| **Mostra il simbolo della valuta** | Mostra il simbolo (ad es. "$", "€") | Attivo |
| **Mostra il codice della valuta** | Mostra il codice ISO (ad es. "USD", "EUR") | Attivo |

L'etichetta viene composta dalle parti attive, in questo ordine: simbolo → codice → nome. Disattivandole tutte e quattro l'etichetta non resta vuota: come ripiego viene mostrato il codice della valuta.

## Dimensione del selettore

| Dimensione | Dimensione del carattere |
|---|---|
| Piccolo | 12px |
| Medio (predefinito) | 14px |
| Grande | 16px |

## Uso da tastiera

Il selettore di valuta può essere usato senza mouse. Raggiungilo con Tab, poi premi **Invio**, **Spazio**, **↓** o **↑** per aprire l'elenco sulla valuta corrente. **↑ ↓ Home Fine** consentono di spostarti nell'elenco, **Invio** o **Spazio** seleziona una valuta ed **Esc** chiude l'elenco senza modificare nulla. Il focus da tastiera è evidenziato da un contorno, anche quando il selettore si trova in un menu di navigazione.

## Widget prezzo prodotto

Una fascia sotto il prezzo principale nelle pagine prodotto, che mostra il prezzo convertito in più valute contemporaneamente.

| Impostazione | Cosa fa |
|---|---|
| **Abilita il widget prezzo prodotto** | Attiva o disattiva il widget |
| **Valute da visualizzare** | Scegli fino a 5 valute |
| **Mostra le bandiere nel widget** | Mostra una bandiera accanto a ciascun prezzo |

Quando è abilitato, compare automaticamente nel riepilogo del prezzo del prodotto: non è necessario aggiungere uno shortcode. Resta nascosto se non è selezionata alcuna valuta. È nascosto anche ogni volta che lo è il prezzo stesso del prodotto: se un tema o un plugin nasconde i prezzi (modalità catalogo o manutenzione, "accedi per vedere i prezzi"), anche i prezzi convertiti vengono nascosti. Un plugin che si limita ad aggiungere qualcosa al prezzo, come un suffisso "IVA inclusa", non lo nasconde.

**Esempio:**

```
Product price: $500.00

€459.20 | £395.10 | ¥75,300
```

Un'anteprima in fondo alla scheda riflette le impostazioni correnti; si tratta di una rappresentazione semplificata e l'aspetto reale dipende dal tuo tema.

## Cambio di valuta senza ricaricare la pagina

Quando la modalità di compatibilità con la cache è attiva (impostazione predefinita, vedi [Impostazioni avanzate](/docs/advanced-settings)) e un visitatore sceglie una valuta diversa in una pagina qualsiasi che non sia quella del carrello, del pagamento o dell'account, la pagina non viene ricaricata: il plugin scrive il cookie, converte sul posto i prezzi visibili e aggiorna il mini-carrello. Nella pagina del carrello, del pagamento o dell'account, in una pagina in cui un tema o un plugin definisce la costante del carrello di WooCommerce (vedi le [FAQ](/docs/faq)), per un visitatore connesso o con la compatibilità con la cache disattivata, la pagina viene ricaricata come prima.

Le FAQ complete si trovano nella pagina [FAQ](/docs/faq); l'elenco completo dei limiti noti si trova
nella pagina [Limiti noti](/docs/known-limits).
