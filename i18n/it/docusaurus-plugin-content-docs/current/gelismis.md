---
sidebar_position: 5
title: "Impostazioni avanzate"
slug: /advanced-settings
---

# Impostazioni avanzate

**WooCommerce > MHM Currency > Avanzate**

Questa scheda contiene quattro impostazioni.

## Rilevamento tramite geolocalizzazione

| Impostazione | Cosa fa |
|---|---|
| **Abilita il rilevamento della valuta basato sulla geolocalizzazione** | Rileva il paese del visitatore e mostra la valuta corrispondente |

Il rilevamento del paese prova due fonti, in ordine, e **nessuna delle due invia alcuna informazione sul visitatore al di fuori del tuo server** (i tassi di cambio sono una questione a parte: vedi Aggiornamenti automatici dei tassi più avanti):

1. **CloudFlare (primaria)**: se il tuo sito è dietro CloudFlare, il codice del paese viene letto dall'header `CF-IPCountry`. Non richiede alcuna configurazione ed è veloce. I codici di paese sconosciuto e dei nodi di uscita Tor vengono ignorati.
2. **Database MaxMind locale (fallback)**: se non c'è l'header di CloudFlare, viene interrogato invece il file del database GeoIP MaxMind di WooCommerce, **salvato sul tuo server**. Questo richiede una chiave di licenza gratuita inserita in **WooCommerce > Impostazioni > Integrazione > MaxMind Geolocation**.

**Se nessuna delle due è disponibile:** il rilevamento non trova nulla e il visitatore vede la valuta di base finché non ne sceglie una lui stesso. Nessuna terza parte viene interpellata. La scheda Avanzate lo indica direttamente sotto l'impostazione, che sia attiva o disattivata.

> **Modificato nella 2.2.0.** Le versioni precedenti chiamavano `geolocate_ip()` di WooCommerce con i suoi argomenti predefiniti. In un negozio senza database MaxMind, questo inviava l'indirizzo IP di ogni nuovo visitatore a un servizio di geolocalizzazione remoto. La 2.2.0 elimina questo fallback. Se ti affidavi alla geolocalizzazione senza CloudFlare o un database MaxMind, ora non trova nulla: aggiungi una chiave di licenza MaxMind gratuita per ripristinarla. WooCommerce scarica il file del database da MaxMind e lo aggiorna periodicamente; quella richiesta contiene la tua chiave di licenza, mai l'indirizzo di un visitatore, e ogni ricerca successiva avviene sul tuo server.

**Configurare il database MaxMind (gratuito):**

1. Crea un account MaxMind e completa la registrazione a **GeoLite2**.
2. Genera una chiave di licenza in **Manage License Keys**.
3. Incolla la chiave in **WooCommerce > Impostazioni > Integrazione > MaxMind Geolocation** e salva.
4. WooCommerce scarica il database in una cartella `woocommerce_uploads/` all'interno della directory degli upload del tuo sito: su un sito singolo standard è `wp-content/uploads/woocommerce_uploads/`; su un sottosito multisito, o quando la posizione degli upload è stata personalizzata, è invece la directory degli upload di quel sito. Il nome del file inizia di proposito con un prefisso imprevedibile, così il suo indirizzo non può essere indovinato dall'esterno: non cercarlo nella radice della directory degli upload.

**Come funziona:**

1. Il rilevamento viene eseguito solo quando il visitatore non ha ancora un cookie della valuta.
2. Il codice del paese viene associato a una valuta.
3. Se quella valuta non è **abilitata** nel tuo negozio, il rilevamento viene considerato fallito e viene usata la valuta di base.
4. Quando il rilevamento riesce, viene scritto un cookie in modo che il rilevamento non venga eseguito di nuovo nelle pagine successive.
5. Se il visitatore sceglie una valuta diversa dal selettore di valuta, quella scelta viene salvata nel cookie e da quel momento ha la priorità sulla geolocalizzazione.

## Aggiornamenti automatici dei tassi

I tassi possono aggiornarsi automaticamente tramite il sistema di attività pianificate di WordPress (WP-Cron).

| Opzione | Effetto |
|---|---|
| **Solo manuale** | Nessun aggiornamento automatico; l'attività pianificata viene rimossa |
| **Ogni ora** | Aggiorna una volta all'ora |
| **Due volte al giorno** | Aggiorna due volte al giorno |
| **Ogni giorno** | Aggiorna una volta al giorno |

Modificare l'intervallo cancella l'attività pianificata esistente e la ripianifica. Disattivare il plugin rimuove completamente l'attività.

WP-Cron non è un vero cron di sistema: si attiva solo con il traffico in arrivo. Su un sito con poco traffico, fai puntare il crontab del tuo server a `wp-cron.php` in modo che gli aggiornamenti continuino a essere eseguiti secondo la pianificazione.

Le fonti dei tassi non richiedono una chiave API, quindi questa scheda non ha né un selettore del fornitore né un campo per la chiave.

## Modalità di compatibilità con la cache

*Dalla versione 1.1.0.*

Una cache delle pagine memorizza l'HTML che il tuo server ha prodotto per chi l'ha richiesto per primo. Quando i prezzi vengono convertiti sul server, significa che la valuta del primo visitatore è quella servita a tutti i visitatori successivi.

La **modalità di compatibilità con la cache**, attiva per impostazione predefinita, evita questo problema: per i visitatori non collegati, ogni pagina del front-end tranne le pagine del carrello, del pagamento e dell'account (comprese le pagine del negozio, delle categorie e dei prodotti) viene sempre generata nella tua **valuta di base**, così la stessa pagina in cache è corretta per tutti. Il browser poi converte i prezzi visualizzati, dopo il caricamento della pagina, tramite una richiesta a questo plugin. Se un tema o un plugin definisce la costante del carrello di WooCommerce in ogni pagina, questo non si applica più: il plugin ti avvisa nell'amministrazione; consulta le [FAQ](/docs/faq).

La separazione è voluta: solo i prezzi *visualizzati* vengono convertiti nel browser. Carrello, pagamento, totali dell'ordine, email dell'ordine e la REST API di WooCommerce vengono sempre calcolati sul server, nella valuta effettivamente scelta dal cliente, così l'importo addebitato non può essere alterato dal browser.

| Impostazione | Cosa fa |
|---|---|
| **Metti in cache le pagine nella valuta di base** | Disattivandola, i prezzi vengono di nuovo convertiti sul server, come prima della 1.1.0, il che non funziona bene con un plugin di cache delle pagine. Carrello, pagamento e totali dell'ordine vengono comunque sempre convertiti sul server. |

Disattivare la modalità non ripristina esattamente il comportamento della 1.0.0: le correzioni relative all'amministrazione, alla REST API e alle attività pianificate restano attive in entrambe le modalità.

## Cosa succede quando il plugin viene rimosso

*Dalla versione 1.3.0.*

| Impostazione | Cosa fa |
|---|---|
| **Elimina tutti i dati quando il plugin viene rimosso** | Disattivata per impostazione predefinita. Se la lasci disattivata, le tue impostazioni e la valuta e il tasso di cambio registrati in ogni ordine restano al loro posto quando il plugin viene eliminato. |

Questi dati per singolo ordine sono l'unica base per lo storico delle vendite multivaluta e non possono essere
ricostruiti in seguito, ed è per questo che la scelta distruttiva è quella che devi fare
consapevolmente anziché quella che avviene per impostazione predefinita. Disattivare il plugin non elimina mai
nulla; lo fa solo eliminarlo, e solo con questa opzione attiva.

In una rete multisito l'opzione cancella i dati del sito da cui il plugin viene rimosso.

Le FAQ complete si trovano nella pagina [FAQ](/docs/faq); l'elenco completo dei limiti noti si trova
nella pagina [Limiti noti](/docs/known-limits).
