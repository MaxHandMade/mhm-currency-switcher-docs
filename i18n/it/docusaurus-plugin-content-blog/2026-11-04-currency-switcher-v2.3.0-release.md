---
slug: currency-switcher-v2.3.0-release
title: "Currency Switcher 2.3.0 — un selettore utilizzabile da tastiera e prezzi convertiti che seguono quello reale"
authors: [maxhandmade]
tags: [release, currency-switcher]
date: 2026-11-04T02:30
---

 La versione 2.3.0 rende il selettore di valuta utilizzabile da tastiera, nasconde i prezzi convertiti ogni volta che il prezzo del prodotto è nascosto e carica meno risorse nelle pagine che non hanno bisogno del selettore. Inoltre porta il requisito minimo di WooCommerce alla versione 9.1, quindi controlla la tua versione di WooCommerce prima di aggiornare.

{/* truncate */}

## WooCommerce 9.1 o successivo

In precedenza il plugin dichiarava di supportare WooCommerce 7.4, ma nessun test lo verificava. Ora il requisito minimo indica la versione più vecchia di WooCommerce che i test automatici del plugin installano effettivamente: **9.1**. Se il tuo negozio usa WooCommerce 7.4–9.0, aggiorna prima WooCommerce. L'elenco completo dei requisiti si trova nella [pagina di installazione](/docs/installation).

## Il selettore funziona da tastiera

Potevi raggiungere il selettore con Tab e aprirlo con Invio, ma nessun tasto permetteva di scegliere una valuta. Ora **Invio**, **Spazio**, **↓** o **↑** aprono l'elenco posizionandosi sulla valuta corrente. **↑ ↓ Home Fine** permettono di spostarsi al suo interno, **Invio** o **Spazio** selezionano una valuta ed **Esc** chiude l'elenco senza modificare nulla. Il focus da tastiera viene evidenziato con un contorno, anche quando il selettore si trova in un menu di navigazione, dove prima era invisibile. Funziona allo stesso modo nello shortcode, nel widget di Elementor e nella voce di menu. Consulta [Opzioni di visualizzazione](/docs/display-options).

## I prezzi convertiti sono nascosti quando lo è il prezzo

Se un tema o un plugin nascondeva il prezzo di un prodotto (una modalità catalogo o manutenzione, "accedi per vedere i prezzi"), il prezzo di WooCommerce scompariva ma i prezzi convertiti restavano visualizzati sotto di esso. Ora il widget del prezzo del prodotto segue il prezzo del prodotto stesso. Quando il prezzo è nascosto o sostituito da un messaggio, spariscono anche i prezzi convertiti. Quando un plugin si limita ad aggiungere qualcosa al prezzo, come una nota "IVA inclusa", restano visibili.

## Meno risorse da caricare dove il selettore non viene usato

Quando i prezzi vengono convertiti sul tuo server (compatibilità con la cache disattivata, clienti che hanno effettuato l'accesso, carrello e pagamento), lo script del selettore ora viene caricato solo nelle pagine che mostrano un selettore. Dove è il browser a convertire i prezzi (compatibilità con la cache attiva, che è l'impostazione predefinita, per i visitatori che non hanno effettuato l'accesso, al di fuori del carrello e del pagamento), non cambia nulla.

[2.3.0 su GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.3.0)
