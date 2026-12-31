---
sidebar_position: 13
title: "Domande frequenti"
slug: /faq
---

# Domande frequenti

Questa pagina unisce le FAQ del file readme.txt del plugin con alcune domande specifiche per i lettori di questa guida. Quando una domanda compare in entrambi i posti, qui viene usata la risposta del readme: il file readme.txt è la fonte ufficiale.

### Quante valute posso aggiungere?

Tutte quelle di cui il tuo negozio ha bisogno: puoi attivare ogni valuta offerta da WooCommerce e nulla è riservato a una versione a pagamento. La REST API rifiuta una richiesta che contiene più di 500 righe di valute; si tratta di una protezione contro payload troppo grandi ed è ben al di sopra del numero di codici offerti da WooCommerce stesso, quindi il pannello non può raggiungerla. L'unico punto in cui un limite è visibile all'utente è il widget del prezzo del prodotto: la scheda **Opzioni di visualizzazione** ti permette di mostrarvi al massimo 5 valute contemporaneamente.

### Come vengono recuperati i tassi di cambio?

I tassi di cambio vengono recuperati da ExchangeRate-API in tempo reale, su richiesta oppure secondo una pianificazione che configuri tu (ogni ora, due volte al giorno, una volta al giorno o solo manualmente), così i tuoi tassi restano aggiornati senza interventi manuali.

Se questa fonte non è raggiungibile, il plugin prova una sola fonte di riserva, il feed di riferimento giornaliero della Banca Centrale Europea, prima di rinunciare e lasciare invariati i tassi esistenti. Entrambe sono indicate, con i relativi termini, nella pagina [Gestire le valute](/docs/managing-currencies). Se la tua rete blocca la fonte di riserva, il filtro `mhmcs_fallback_rates_url` può puntarla altrove; dalla versione 2.1.0 l'argomento source del filtro è sempre `ecb`, perché la catena ha un'unica fonte di riserva.

I tassi recuperati vengono memorizzati in cache per 1 giorno, e questa cache serve solo per la visualizzazione dei prezzi che vedono gli acquirenti: una sincronizzazione la salta sempre e va direttamente alla fonte, sia che tu prema **Sincronizza tassi**, esegua il comando WP-CLI o lasci partire l'attività pianificata.

### Quali sono gli shortcode?

`[mhmcs_currency_switcher]` mostra il menu a tendina delle valute. Accetta un solo attributo, `size`, che può essere `small`, `medium` o `large`; omettilo per usare la dimensione salvata in Opzioni di visualizzazione.

`[mhmcs_currency_prices]` mostra lo stesso prezzo del prodotto in più valute. I suoi attributi sono tutti facoltativi:

- `currencies` — codici separati da virgole, ad esempio `currencies="USD,EUR"`. Senza questo attributo vengono usate le valute scelte in Opzioni di visualizzazione. I codici che non hai configurato come valute vengono ignorati.
- `product_id` — calcola il prezzo di un prodotto specifico invece di quello visualizzato.
- `price` — calcola il prezzo di un importo specifico invece di quello di un prodotto.
- `show_flags` — `true` o `false`, sovrascrive l'impostazione salvata in Opzioni di visualizzazione.

Entrambi sono disponibili anche come widget di Elementor. Consulta [Posizionare il selettore](/docs/placing-the-switcher) per la cronologia dei nomi degli shortcode e tutti i modi per aggiungerli al tuo sito.

### Posso impostare un prezzo fisso per un prodotto specifico?

Sì. Usa la scheda **Prezzi in valuta** nella schermata di modifica del prodotto; consulta [Prezzi fissi per prodotto](/docs/fixed-prices) per i dettagli. Una cosa da sapere: un prezzo fisso viene salvato per prodotto e valuta, non per tipo di prezzo, quindi lo stesso importo viene usato sia per il prezzo normale sia per il prezzo in offerta. Un prodotto in offerta nella tua valuta di base appare come non in offerta in una valuta a cui hai assegnato un prezzo fisso. Se vuoi che l'offerta venga mantenuta, lascia quella valuta al tasso di cambio invece di fissarne il prezzo.

### Il plugin è compatibile con HPOS di WooCommerce?

Sì. MHM Currency Switcher supporta pienamente l'archiviazione degli ordini ad alte prestazioni di WooCommerce (HPOS / Custom Order Tables).

### In quale valuta vengono registrati gli ordini?

Nella valuta che il cliente stava usando quando ha effettuato l'ordine. L'ordine memorizza il codice della valuta, il tasso di cambio applicato e la valuta di base del tuo negozio in quel momento. È questa registrazione che ti permette di esportare gli ordini e ricalcolarli correttamente con i rispettivi tassi, anche se WooCommerce Analytics somma gli ordini effettuati in valute diverse in un unico totale fuorviante.

### Rimuovere una valuta ne elimina i dati?

No. Togliere una valuta dall'elenco la rimuove solo dalla tua configurazione. Gli ordini già effettuati in quella valuta, e il tasso di cambio registrato su di essi, non vengono toccati.

### C'è un limite alla frequenza con cui si può chiamare l'endpoint di conversione?

Sì. Quando la modalità di compatibilità con la cache è attiva, i prezzi nelle pagine in cache vengono convertiti tramite un endpoint REST pubblico, e per impostazione predefinita un indirizzo può chiamarlo 120 volte al minuto. La normale navigazione è molto lontana da questo valore: una pagina effettua una sola richiesta. Se il tuo negozio si trova dietro un reverse proxy o una CDN che fa sembrare ogni visitatore lo stesso indirizzo, aumenta o disattiva il limite con il filtro `mhmcs_convert_rate_limit`. Tieni presente che l'indirizzo viene letto dalle intestazioni del proxy trasmesse da WooCommerce, che le considera affidabili senza condizioni e che possono essere falsificate; il limite contiene le richieste eccessive accidentali, non un attaccante determinato.

### Vedo un avviso che la compatibilità con la cache non viene applicata. Di cosa si tratta?

Alcuni temi e plugin definiscono la costante del carrello di WooCommerce in ogni pagina, di solito per mostrare il totale del carrello nell'intestazione. Quando succede, il plugin tratta ogni pagina come un checkout (sono in gioco i soldi del cliente) e converte i prezzi sul server, che è esattamente ciò che la modalità di compatibilità con la cache serve a evitare. Sul sito non sembra esserci nulla di sbagliato: i prezzi sono comunque corretti per chi carica la pagina per primo, e poi una cache di pagina può servire la valuta di quella persona a tutti gli altri. Poiché non c'è alcun sintomo visibile, il plugin lo segnala nell'amministrazione.

**Quale pagina indica.** L'avviso indica la prima pagina in cui è stato rilevato il problema (solo il percorso, senza alcuna query string) e continua a indicare quella pagina finché il problema persiste, anche quando altre pagine presentano lo stesso problema. Una visita alla vera pagina del carrello o del checkout non conta in nessun senso: lì la costante è definita legittimamente.

**Quando scompare.** Quando quella stessa pagina viene di nuovo generata normalmente, quando quella pagina non esiste più (una richiesta restituisce "non trovato") oppure non appena salvi con la compatibilità con la cache disattivata. Una copia servita dalla cache di pagina non raggiunge mai il controllo del plugin sul server, quindi svuota la cache dopo aver corretto il tema.

**Chi lo vede e dove.** Viene mostrato solo agli utenti che possono gestire WooCommerce, e solo in tre schermate: la pagina delle impostazioni di questo plugin, **WooCommerce > Impostazioni** e **WooCommerce > Stato**.

**Posticiparlo.** **Posticipa finché non cambia** nasconde l'avviso solo per te (gli altri utenti che possono gestire WooCommerce continuano a vederlo) finché l'avviso non scompare. Se il problema si ripresenta in seguito, l'avviso viene mostrato di nuovo, anche sulla stessa pagina.

### Vedo un avviso che il mini-carrello è bloccato nella valuta di base. Di cosa si tratta?

In una pagina che viene messa in cache, il mini-carrello viene stampato nella tua valuta di base e poi aggiornato dallo script `wc-cart-fragments` di WooCommerce. Questo aggiornamento passa dal server, dove avviene la conversione. Temi e plugin di ottimizzazione spesso rimuovono lo script per migliorare la velocità e, quando lo fanno, tutti gli altri prezzi della pagina vengono convertiti nel browser mentre il totale del mini-carrello resta nella tua valuta di base.

L'avviso compare solo quando sono vere tutte e quattro le condizioni: la compatibilità con la cache è attiva, la pagina è una di quelle che vengono messe in cache (un visitatore non connesso su una pagina che non è il carrello, il checkout o l'account), un mini-carrello è stato effettivamente generato e WordPress non ha stampato lo script in quella pagina. Un negozio senza mini-carrello non lo vede mai, anche se lo script è stato rimosso. Per risolvere, consenti di nuovo il caricamento dello script oppure rimuovi il mini-carrello dalle pagine in cache.

Indica una pagina, viene mostrato alle stesse persone nelle stesse schermate e si posticipa allo stesso modo dell'avviso di compatibilità con la cache descritto sopra. Scompare da solo quando quella stessa pagina viene generata per un visitatore non connesso con lo script caricato (oppure, se hai rimosso il mini-carrello, per un visitatore non connesso che ha qualcosa nel carrello) o non appena salvi con la compatibilità con la cache disattivata. Navigare nel tuo negozio da connesso non lo fa mai scomparire, perché quella visualizzazione non è quella che una cache memorizza; inoltre, in qualsiasi pagina in cui è definita la costante del carrello (il problema segnalato dall'avviso precedente) nessuna generazione conta come memorizzabile in cache, quindi risolvi prima quello. Come per l'altro avviso, svuota la cache di pagina dopo la correzione.

### Perché i dati strutturati mostrano una valuta diversa dal prezzo nella pagina?

Con la compatibilità con la cache attiva, la pagina viene generata nella tua valuta di base e il browser converte i prezzi in seguito, quindi i dati di prodotto leggibili dalle macchine che un crawler legge restano nella valuta di base. È una scelta voluta e non viene corretta: forzarli nell'altro senso farebbe sì che i dati non corrispondano alla pagina nell'unico caso in cui attualmente corrispondono, cioè con la compatibilità con la cache disattivata, quando sia la pagina sia i dati strutturati vengono convertiti sul server.

### La REST API di WooCommerce restituisce i prezzi convertiti?

Solo quando la richiesta specifica una valuta: `?currency=EUR` in una richiesta di prodotto `wc/v3` converte `price`, `regular_price` e `sale_price` e aggiunge un campo `currency_code`. Senza il parametro la risposta resta fissata alla tua valuta di base, quindi il risultato non dipende mai dai cookie di chi effettua la chiamata. Un prezzo fisso per prodotto ha la precedenza sul tasso di cambio, esattamente come nella pagina del negozio.

Un limite noto: il campo `price_html` non viene fissato allo stesso modo. Un normale client `wc/v3` non può raggiungerlo in quello stato (solo il codice che invia una richiesta REST interna durante la generazione di una pagina può farlo), quindi nessuna integrazione lo vede, ma non è coerente con i tre campi numerici e viene segnalato qui anziché essere taciuto.

### I prezzi non cambiano: cosa devo controllare?

1. Assicurati che la valuta sia **Attiva**.
2. Verifica che il tasso non sia zero: con un tasso pari a zero, i prezzi non vengono convertiti.
3. Recupera un tasso aggiornato con il pulsante **Sincronizza tassi**.
4. Svuota la cache del browser (Ctrl+Shift+R).
5. Se usi un plugin di cache delle pagine, svuotane la cache: la valuta selezionata viene conservata in un cookie, quindi una pagina in cache può continuare a mostrare una valuta vecchia.

### Cosa succede ai miei dati se elimino il plugin?

Per impostazione predefinita, l'eliminazione del plugin conserva le impostazioni, la configurazione delle valute e la valuta e il tasso di cambio registrati su ogni ordine: l'eliminazione rimuove solo ciò che non dovrebbe mai restare, come i tassi in cache, le attività pianificate e i segreti memorizzati da impostazioni che nel frattempo sono state rimosse. Se vuoi invece che il plugin rimuova tutto, compresi i dati sulla valuta degli ordini (sia nei meta degli ordini classici sia nelle tabelle degli ordini dei negozi che usano HPOS), attiva **Elimina tutti i dati quando il plugin viene rimosso** nelle [Impostazioni avanzate](/docs/advanced-settings) prima di eliminarlo. Lasciando disattivata questa opzione, la cronologia delle tue vendite multivaluta resta disponibile anche dopo la rimozione del plugin.

Non trovi qui la risposta che cerchi? Apri una segnalazione su
[GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/issues).
