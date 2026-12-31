---
sidebar_position: 14
title: "Limiti noti"
slug: /known-limits
---

# Limiti noti

Queste sono conseguenze del modo in cui funziona il plugin, non difetti. Sono elencate qui perché tu possa decidere con piena consapevolezza.

## Modalità di compatibilità con la cache

### Disattivare la modalità non ripristina esattamente il comportamento della 1.0.0

Tre correzioni stanno al di sopra dell'impostazione e restano attive sia che sia attivata sia che sia disattivata: i prezzi non vengono più convertiti nelle schermate di amministrazione né nelle chiamate AJAX di amministrazione (che in passato scrivevano un prezzo convertito in una voce dell'ordine), le letture REST di `wc/v3` sono vincolate alla valuta di base e le attività pianificate e WP-CLI non effettuano più conversioni. Disattivare la modalità ripristina il comportamento di *visualizzazione* della 1.0.0 — prezzi convertiti sul server — e nient'altro.

*Dalla 1.1.0.* Se una di queste regole è sbagliata per un contesto di terze parti che il plugin non può vedere, il filtro `mhmcs_should_convert` è la via d'uscita. Riceve la decisione e il ramo che l'ha prodotta — uno tra `force`, `admin`, `rest`, `cron_cli`, `cache_compat_off`, `money`, `logged_in`, `pre_wp`, `display` — e restituire `true` effettua la conversione, mentre `false` mantiene la valuta di base. Una volta che una richiesta ha stabilito di convertire, il filtro non viene più consultato per quella richiesta: riaprire la decisione a metà del rendering è ciò che in passato permetteva a una pagina di mostrare i prezzi di base mentre il suo checkout AJAX addebitava l'importo convertito.

### I motori di ricerca e i crawler vedono i tuoi prezzi di base

Con la modalità attiva, la pagina che un crawler recupera non è passata dal browser, quindi contiene i prezzi nella valuta di base, così come i dati di prodotto leggibili dalle macchine al suo interno. Vedi la domanda correlata nelle [FAQ](/docs/faq); la discrepanza è voluta.

### I prezzi convertiti sostituiscono quelli di base un attimo dopo la comparsa della pagina

La pagina arriva con i prezzi nella valuta di base già visibili — nulla viene nascosto in attesa di JavaScript — e il browser li sostituisce con quelli convertiti non appena la sua richiesta riceve risposta, con ogni prezzo che sfuma in 200ms mentre cambia. Su una connessione lenta il prezzo di base resta leggibile più a lungo prima della sostituzione. I visitatori che hanno chiesto al proprio sistema di ridurre le animazioni ottengono la sostituzione senza la dissolvenza.

### Con JavaScript disattivato, o con l'endpoint irraggiungibile, restano i prezzi di base

Non si rompe nulla e al visitatore non viene mostrato alcun errore — la pagina mantiene semplicemente i prezzi nella valuta di base con cui è stata generata, e il motivo viene scritto nella console del browser. Carrello e pagamento non sono interessati, perché non sono mai dipesi dal browser.

### I prodotti variabili effettuano una richiesta in più, e alcuni plugin di swatch perdono il prezzo

Su una pagina memorizzabile in cache il plugin obbliga WooCommerce a recuperare i prezzi delle varianti tramite AJAX, perché il JSON delle varianti che WooCommerce altrimenti incorporerebbe nella pagina contiene prezzi nella valuta di base che i suoi stessi script scrivono direttamente nella pagina. Il costo è una richiesta quando un visitatore sceglie una variante, e il fatto che `data-product_variations` è `false`: i plugin di terze parti per gli swatch di colore o taglia che leggono i prezzi da quel JSON invece di interrogare WooCommerce potrebbero smettere di mostrare un prezzo. Se usi un plugin di questo tipo, controlla un prodotto variabile prima di andare online.

### Il mini-carrello si basa sui frammenti del carrello di WooCommerce

Un mini-carrello viene generato in ogni pagina, quindi non può essere classificato per singola richiesta. Viene generato nella valuta di base e poi corretto dall'aggiornamento dei frammenti del carrello di WooCommerce stesso, che è una conversione lato server. Se sul tuo sito i frammenti del carrello sono disattivati — alcuni temi e plugin di ottimizzazione li rimuovono dalla coda — il totale del mini-carrello in cache resta nella valuta di base mentre il resto della pagina viene convertito. Il plugin tiene d'occhio questa situazione e lo segnala nell'amministrazione quando accade; un sito senza alcun mini-carrello non riceve mai questo avviso.

### Un carrello o un checkout su una pagina che WooCommerce non conosce deve essere escluso dalla cache

Le cache di pagina escludono automaticamente carrello e checkout perché riconoscono le pagine assegnate da WooCommerce. Se hai inserito uno shortcode o un blocco del carrello o del checkout in un'altra pagina, escludi tu stesso quella pagina. Altrimenti si verificano due problemi: la decisione di conversione passa a "converti" a metà del rendering, quindi il resto della pagina viene stampato già convertito e senza i marcatori che il browser cerca, e il carrello e il checkout basati sui blocchi incorporano i loro importi nella pagina come JSON durante il rendering. In entrambi i casi la valuta del primo visitatore è quella che la cache poi fornisce a tutti. Il contenuto del carrello è comunque personale; una pagina del genere non dovrebbe essere memorizzata in cache.

### `?currency=` moltiplica le voci della cache

Una valuta può essere richiesta nell'URL, e una cache tratta ogni URL distinto come una voce separata, quindi inserire link a `?currency=EUR` e `?currency=GBP` memorizza la stessa pagina più di una volta. Il selettore di valuta in sé non produce questi URL — scrive un cookie e lascia invariato l'indirizzo. Su una pagina in cache converte i prezzi lì dove si trovano; nella pagina del carrello, per un visitatore che ha effettuato l'accesso o con la compatibilità con la cache disattivata, ricarica invece la pagina. In entrambi i casi l'URL è quello su cui il visitatore si trovava già, quindi non viene creata alcuna voce di cache aggiuntiva.

Un link `?currency=` si applica inoltre solo a quella visualizzazione della pagina: di proposito non imposta alcun cookie, quindi la pagina successiva che il visitatore apre torna nella tua valuta di base a meno che non usi il selettore di valuta. Non è una svista — un link che fissasse silenziosamente una valuta potrebbe mostrare una valuta nel catalogo mentre il carrello, che legge il cookie, ne addebita un'altra. Se vuoi un link di campagna che resti valido, invia i visitatori a una pagina che contiene il selettore di valuta invece di affidarti al parametro.

### WooCommerce Analytics somma valute diverse

Un ordine viene salvato nella valuta in cui il cliente ha pagato, e WooCommerce Analytics riporta gli importi di ogni ordine nella valuta del negozio senza riconvertirli. Un ordine da 4,38 USD viene conteggiato come 4,38 nella tua valuta di base, quindi non appena ricevi ordini in più di una valuta, i dati sulle entrate in Analytics e i totali nel pannello cliente della schermata dell'ordine sono somme di importi non omogenei. Gli ordini in sé sono corretti — ognuno mantiene la propria valuta, il proprio totale e il tasso di cambio con cui è stato effettuato, e questo plugin salva quel tasso nell'ordine. Sono i report aggregati a non poter essere letti come importi in denaro. Nulla in questo plugin può risolvere la cosa dall'esterno; se hai bisogno di report multivaluta accurati, esporta gli ordini e convertili usando il tasso registrato su ciascuno.

### I visitatori che hanno effettuato l'accesso vengono convertiti sul server

I visitatori che hanno effettuato l'accesso seguono il percorso lato server, che è corretto purché la tua cache faccia ciò che fanno quasi tutte, ovvero non servire mai pagine in cache agli utenti connessi. Una edge cache o una CDN configurata per memorizzare senza tenere conto dei cookie è l'eccezione, e in quel caso la pagina convertita di un visitatore connesso può essere memorizzata e servita ad altri. Se usi una cache sull'edge, verifica che vari in base al cookie di accesso.

## Cambiare la valuta di base del negozio

Dalla 2.4.1 una valuta il cui tasso appartiene alla base precedente resta nascosta finché il suo tasso non viene aggiornato; vedi [Quando cambia la valuta di base del tuo negozio](/docs/managing-currencies#base-currency-change). Due casi sfuggono a questo controllo. Dopo uno qualsiasi dei due, controlla tu stesso i tassi.

### Una modifica effettuata quando il plugin non poteva accorgersene

Il plugin viene a sapere di una modifica osservando l'impostazione di WooCommerce e confrontando ogni tasso con la base rispetto alla quale è stato inserito o sincronizzato. Se la base è stata cambiata mentre il plugin era inattivo, o tramite un'importazione del database, e il plugin non aveva mai salvato prima un elenco di valute, non c'è nulla da confrontare e i tassi vengono considerati attuali.

### Tassi manuali inseriti prima della 2.4.1 {/* #manual-rates-before-241 */}

Un tasso manuale non conserva alcuna traccia della sua base, a meno che il plugin non abbia visto la modifica. Se hai cambiato la valuta di base mentre usavi la 2.4.0 e da allora è stata eseguita una sincronizzazione, i tuoi tassi manuali sembrano aggiornati anche se sono stati inseriti rispetto alla vecchia base. Apri **Gestisci valute** e controllali.
