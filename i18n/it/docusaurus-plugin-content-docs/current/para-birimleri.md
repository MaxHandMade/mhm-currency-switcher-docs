---
sidebar_position: 3
title: "Gestire le valute"
slug: /managing-currencies
---

# Gestire le valute

**WooCommerce > MHM Currency > Gestisci valute**

Qui configuri quali valute offre il tuo negozio.

## La tabella delle valute

| Colonna | Cosa fa |
|---|---|
| **Abilitato** | Attiva o disattiva una valuta. Le valute disattivate non compaiono nel selettore di valuta. |
| **Codice** | Il codice ISO 4217, la bandiera e il nome completo della valuta. |
| **Tasso** | Il tipo di tasso (Auto / Manuale) e il valore del tasso. |
| **Maggiorazione** | Una maggiorazione aggiuntiva applicata sopra il tasso (Nessuna / Percentuale / Fissa). |
| **Arrotondamento** | La regola di arrotondamento applicata all'importo convertito. |
| **Ordinamento** | Frecce su/giù per riordinare il menu a discesa del selettore di valuta. |
| **Azioni** | Rimuove la valuta dall'elenco. |

La valuta di base **non** è una riga di questa tabella: è indicata sopra la tabella e proviene da
**WooCommerce > Impostazioni > Generale**. Nel negozio è la prima voce del selettore di valuta.

## Cosa vedrà il cliente

*Dalla versione 1.3.0.*

Sotto ogni riga c'è una riga di anteprima: `Il cliente vede: 100.00 <base> → …`. Viene calcolata sul
server dal formattatore dei prezzi del negozio stesso, non stimata nel browser, quindi applica lo stesso
tasso, la stessa maggiorazione, lo stesso arrotondamento e lo stesso formato numerico che applicherà il negozio, **comprese le modifiche che non hai
ancora salvato**. Una riga il cui tasso non può produrre un prezzo mostra invece un trattino.

## Formato numerico per valuta

*Dalla versione 1.3.0.*

**Modifica formato** su una riga apre cinque campi solo per quella valuta:

| Campo | Cosa fa |
|---|---|
| **Simbolo** | Il simbolo mostrato insieme all'importo |
| **Posizione** | Sinistra, Destra, Sinistra, con spazio oppure Destra, con spazio |
| **Decimali** | Quante cifre decimali, da 0 a 4 |
| **Separatore decimale** | Un carattere |
| **Separatore delle migliaia** | Un carattere |

WooCommerce memorizza esattamente un solo insieme di questi valori per l'intero negozio, perché presuppone che un negozio abbia
una sola valuta. Questi valori invece sono per valuta e si applicano solo a quella valuta.

I valori inseriti vengono corretti anziché accettati in silenzio: un separatore più lungo di un carattere, un
numero di decimali fuori dall'intervallo 0–4 o un separatore delle migliaia identico al separatore decimale. Quando avviene una
correzione, la schermata la segnala, invece di modificare quello che hai inserito senza dirtelo.

## Il tasso è aggiornato?

*Dalla versione 1.3.0.*

Ogni riga riporta una riga di stato e l'intestazione della scheda riporta un badge di riepilogo:

| Riga | Significato |
|---|---|
| **inserito manualmente** | Il tasso è un valore **Manuale**; non è stato prodotto da una sincronizzazione |
| **Ancora nessun tasso: questa valuta non viene mostrata nel negozio** | Il tasso è 0 o mancante, quindi il negozio esclude questa valuta |
| **tasso salvato, nessuna sincronizzazione registrata** | C'è un tasso, ma nessun orario di sincronizzazione per questa riga |
| **aggiornato N fa** | Una sincronizzazione ha prodotto questo valore, N fa |

"Nessuna sincronizzazione ancora registrata" significa esattamente questo: nessuna registrazione. Non afferma che una sincronizzazione non sia mai stata eseguita,
che è l'interpretazione corretta per un negozio che si aggiorna da una versione che non registrava alcun orario.

## Quando cambia la valuta di base del tuo negozio {/* #base-currency-change */}

*Dalla versione 2.4.1.*

Ogni tasso appartiene alla valuta di base rispetto alla quale è stato inserito o sincronizzato. Se cambi la valuta di base in **WooCommerce > Impostazioni > Generale**, i tassi che hai già produrrebbero prezzi sbagliati. Per questo il plugin nasconde ogni valuta il cui tasso si basa ancora sulla vecchia valuta di base: il selettore di valuta non la elenca e i visitatori vedono i prezzi nella nuova valuta di base. Gli ordini già esistenti non vengono modificati.

Finché qualcosa è in attesa, nelle schermate di amministrazione compare un avviso e **Gestisci valute** indica le valute nascoste. Per ripristinarle:

- Tassi **Auto**: poco dopo la modifica viene eseguita automaticamente una sincronizzazione. Per non dover aspettare, fai clic su **Sincronizza i tassi ora**. Se la fonte non restituisce un tasso per una valuta, la sua riga offre **Riprova**, oppure puoi impostarla su **Manuale** e inserire il tasso tu stesso.
- Tassi **Manuale**: una sincronizzazione non li modifica. Inserisci il nuovo tasso e salva oppure, se il valore è già corretto per la nuova valuta di base, fai clic su **Questo tasso è corretto rispetto a …** in quella riga.

L'avviso non può essere ignorato. Scompare quando nessuna valuta abilitata è più in attesa.

## Aggiungere una valuta

1. Fai clic su **+ Nuova valuta**.
2. Scegli una valuta dal menu a discesa (la valuta di base e quelle che hai già aggiunto sono escluse).
3. Fai clic su **Aggiungi**.
4. Imposta il tasso, la maggiorazione e l'arrotondamento.
5. Fai clic su **Salva le modifiche**.

Una valuta appena aggiunta parte con: abilitata, tipo di tasso **Auto**, maggiorazione **Nessuna**, arrotondamento **Nessuna**.

## Tipi di tasso

- **Auto**: il campo del tasso è di sola lettura; il suo valore proviene da una sincronizzazione.
- **Manuale**: inserisci tu il tasso, con un massimo di 6 cifre decimali.

La sincronizzazione aggiorna solo i tassi **Auto**. Un tasso **Manuale** mantiene il valore che hai inserito finché non lo modifichi tu.

## Maggiorazioni

Tre modi per aggiungere una maggiorazione sopra il tasso di cambio:

| Tipo | Effetto | Esempio (tasso 0.92) |
|---|---|---|
| **Nessuna** | Nessuna maggiorazione | Tasso effettivo 0.92 |
| **Percentuale** | Il tasso viene aumentato di una percentuale | 2.5% → 0.92 × 1.025 = 0.943 |
| **Fissa** | Al tasso viene aggiunto un importo fisso | 0.03 → 0.92 + 0.03 = 0.95 |

Una maggiorazione **Fissa** si aggiunge al tasso, non al prezzo, quindi lo stesso numero pesa di più quando il tasso è piccolo: 1 su un tasso di 0.0193 moltiplica i prezzi per circa 53. *Dalla versione 2.5.0* la riga mostra la somma sotto una maggiorazione fissa superiore a zero e un avviso quando i prezzi vengono moltiplicati per almeno uno e mezzo.

## Arrotondamento

L'arrotondamento viene eseguito **dopo** l'applicazione del tasso e della maggiorazione e non si limita ai prezzi dei prodotti: dalla versione 1.1.0 arrotonda allo stesso modo anche spedizioni, commissioni e sconti dei coupon.

| Tipo | Effetto |
|---|---|
| **Nessuna** | Nessun arrotondamento |
| **Al più vicino** | Arrotonda al multiplo del passo più vicino |
| **Arrotonda per eccesso** | Arrotonda al multiplo successivo del passo |
| **Arrotonda per difetto** | Arrotonda al multiplo precedente del passo |

Scegliendo qualsiasi opzione diversa da **Nessuna** si aprono due campi aggiuntivi:

- **Passo**: il valore a cui arrotondare (ad es. `1`, `5`, `0.5`)
- **Sottrai**: un importo detratto dopo l'arrotondamento, utile per i prezzi psicologici

**Esempio:** un prezzo convertito di 47.30, Arrotonda per eccesso, passo 1, sottrai 0.01 → **47.99**.

Un passo di `0` disattiva l'arrotondamento.

## Sincronizzare i tassi

**Sincronizza tassi** recupera immediatamente i tassi correnti e li scrive nella tabella. Richiede che il tuo server possa effettuare richieste HTTP in uscita: non funziona offline.

I tassi provengono, in ordine, da:

1. **ExchangeRate-API** (principale): `api.exchangerate-api.com`
2. **Banca centrale europea** (riserva): il feed di riferimento giornaliero all'indirizzo `www.ecb.europa.eu`

Entrambi sono gratuiti e non richiedono una chiave API. Il plugin li prova in ordine e si ferma
al primo che risponde; se nessuno dei due risponde, i tassi esistenti restano invariati.
I tassi recuperati vengono memorizzati nella cache per 1 giorno ed è questa cache a fornire i prezzi
mostrati agli acquirenti. **Sincronizza tassi**, sia che tu faccia clic sul pulsante, esegua
`wp mhmcs rates-sync` o lasci partire l'attività pianificata, ignora sempre la cache
e interroga direttamente l'API.

*Dalla versione 2.5.0.* Se la tua valuta di base non è USD, il plugin invia a ExchangeRate-API una seconda richiesta, per la sua tabella in USD, e la usa per calcolare con più precisione i tassi piccoli. Se questa richiesta non riesce, i tassi vengono usati così come li fornisce la fonte.

*Modificato nella versione 2.1.0.* La catena prevedeva due fonti di riserva, Currency API e poi
Frankfurter, e ora ne ha una sola. La copertura è invariata (il feed della BCE era già
l'ultimo stadio della vecchia catena, circa trenta valute): è stato eliminato solo lo
stadio intermedio. Se il tuo negozio limita le richieste in uscita a una lista di indirizzi consentiti, autorizza `www.ecb.europa.eu`.

Se hai accesso al server, puoi invece sincronizzare i tassi o svuotare la cache dalla riga di comando: consulta [Comandi WP-CLI](/docs/wp-cli).

Le FAQ complete si trovano nella pagina [FAQ](/docs/faq); l'elenco completo dei limiti noti si trova
nella pagina [Limiti noti](/docs/known-limits).
