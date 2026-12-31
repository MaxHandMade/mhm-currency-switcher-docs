---
sidebar_position: 12.5
title: "Per sviluppatori"
slug: /developers
---

# Per sviluppatori

*Dalla versione 2.4.0.* Il plugin offre quattro funzioni globali per altri plugin che devono convertire un importo dalla valuta di base del negozio e un filtro per i plugin che calcolano autonomamente il prezzo dei prodotti. Esistono solo mentre WooCommerce è attivo.

La garanzia è questa: `mhmcs_convert()` usa lo stesso tasso, la stessa maggiorazione e la stessa regola di arrotondamento che il negozio usa per una riga del carrello. Non garantisce risultati in virgola mobile identici bit per bit, e quantità, imposte e l'arrotondamento dei totali di WooCommerce restano nella tua formula. L'API converte un importo; non sa nulla del [prezzo fisso per prodotto](/docs/fixed-prices) di un prodotto.

## Le quattro funzioni

```php
mhmcs_convert( float $amount, string $to ): float
mhmcs_can_convert( string $to ): bool
mhmcs_get_rate( string $to ): float
mhmcs_get_decimals( string $currency ): int
```

I codici valuta vengono ripuliti dagli spazi e convertiti in maiuscolo. Un codice che non è di tre lettere viene trattato come valuta sconosciuta.

- `mhmcs_convert()` converte un importo nella valuta di base nella valuta di destinazione, con il tasso effettivo (maggiorazione inclusa) e la regola di arrotondamento della valuta. Per la valuta di base restituisce l'importo invariato e per zero restituisce `0.0`. Il risultato non è arrotondato ai decimali della valuta; usa `mhmcs_get_decimals()` per questo.
- `mhmcs_can_convert()` indica se è possibile convertire nella valuta. È vero per la valuta di base e, altrimenti, solo per una valuta configurata, abilitata e con un tasso utilizzabile. Non genera mai eccezioni.
- `mhmcs_get_rate()` restituisce il tasso effettivo (maggiorazione inclusa) che il plugin registra su un ordine come `_mhmcs_exchange_rate`. Per la valuta di base è `1.0`.
- `mhmcs_get_decimals()` restituisce con quanti decimali vengono mostrati i prezzi della valuta: l'impostazione della valuta stessa (0 incluso), oppure l'opzione `woocommerce_price_num_decimals` di WooCommerce quando la valuta non ne ha una e per la valuta di base. Una valuta configurata ma disabilitata risponde comunque, perché i decimali sono un dato di formattazione, non un permesso di vendita.

## Eccezioni

`mhmcs_convert()`, `mhmcs_get_rate()` e `mhmcs_get_decimals()` generano `MhmCurrencySwitcher\Api\ConversionUnavailable` (una `RuntimeException`, non final, quindi puoi farne il mock nei test) quando la valuta non può essere usata. `get_reason()` restituisce il motivo:

| Motivo | Significato |
|---|---|
| `unknown_currency` | Il codice non è configurato o non è un codice di tre lettere. |
| `disabled` | La valuta è configurata ma non abilitata. |
| `no_usable_rate` | Il tasso è zero o inferiore, oppure la maggiorazione porta lì il tasso effettivo. |
| `not_finite` | L'importo convertito è infinito o non è un numero. |
| `stale_base` | *Dalla versione 2.4.1.* Il tasso è stato inserito, o sincronizzato l'ultima volta, rispetto a una valuta di base precedente. Non viene usato finché non viene sincronizzato di nuovo o confermato, perché darebbe un importo errato. |

L'insieme dei motivi è aperto. Una versione successiva potrebbe aggiungere motivi, quindi tratta un motivo che non conosci come un semplice "impossibile convertire". Il messaggio è in inglese, è destinato agli sviluppatori e contiene solo un codice di tre lettere normalizzato, mai input arbitrario del chiamante.

`mhmcs_convert()` genera anche `InvalidArgumentException` quando l'importo è negativo, `NAN` o `INF`. `mhmcs_get_decimals()` genera `unknown_currency` per una valuta che è stata rimossa dall'elenco, quindi intercettala se chiedi i decimali della valuta di un vecchio ordine.

## Rilevare l'API

Le funzioni vengono definite su `plugins_loaded` con priorità 10. Verificane la presenza con priorità 11 o successiva; prima, `function_exists()` restituisce false e sembra che il plugin non sia presente.

```php
add_action( 'plugins_loaded', function () {
    if ( ! function_exists( 'mhmcs_convert' ) ) {
        return; // Currency Switcher (2.4.0 or later) is not active.
    }

    try {
        $converted = mhmcs_convert( (float) $product->get_price(), 'EUR' );
        $decimals  = mhmcs_get_decimals( 'EUR' );
        $price     = round( $converted, $decimals );
    } catch ( \MhmCurrencySwitcher\Api\ConversionUnavailable $e ) {
        // Sell in the base currency only: $e->get_reason() says why.
    }
}, 11 );
```

In un'integrazione reale la chiamata va dove ti serve l'importo, non all'interno della callback `plugins_loaded`; la callback qui sopra mostra solo il rilevamento e la priorità.

## Importi, tassi e arrotondamento

- `$amount` è un float. I prezzi di WooCommerce sono stringhe, quindi convertili tu con `(float) $product->get_price()`. Da un file che dichiara `strict_types=1`, passare una stringa causa un `TypeError`.
- Fornisci l'importo di base come float con al massimo 6 decimali. È così che il negozio passa a una riga del carrello il suo prezzo di base, ed è il percorso descritto dalla garanzia del plugin.
- Un importo negativo viene rifiutato. Converti il suo valore assoluto e rimetti tu il segno, come fa il plugin per le maggiorazioni.
- Il tasso è un'informazione. `mhmcs_convert()` non è sempre `amount × mhmcs_get_rate()`, perché si applica in aggiunta la regola di arrotondamento della valuta. Usa `mhmcs_convert()` per ottenere un importo.
- All'interno di una stessa richiesta, una sincronizzazione dei tassi di cambio può modificare il tasso tra due chiamate. Se ti servono più importi coerenti tra loro, esegui le chiamate una dopo l'altra.

## API di conversione o filtro `mhmcs_should_convert`?

Rispondono a domande diverse. `mhmcs_can_convert( 'EUR' )` chiede "questo negozio può vendere in EUR?", il che dipende solo dall'elenco delle valute e dai loro tassi. Il filtro `mhmcs_should_convert` chiede "i prezzi di questa richiesta devono essere convertiti?", il che dipende dalla richiesta (amministrazione, REST, modalità cache). L'API ignora il cookie del visitatore e il contesto della richiesta; risponde sempre per il negozio.

## Limiti

- Multisite: chiamare l'API dopo `switch_to_blog()` non è supportato. Il plugin carica l'elenco delle valute una volta per richiesta, quindi continua a descrivere il sito da cui è partita la richiesta.
- Se la valuta di base del negozio viene cambiata in WooCommerce, l'API segue la regola attuale del negozio per la nuova base. Dalla versione 2.4.1 una valuta il cui tasso è ancora basato sulla base precedente non è disponibile (`stale_base`) finché il suo tasso non viene sincronizzato o confermato rispetto alla nuova; vedi [Quando cambia la valuta di base del tuo negozio](/docs/managing-currencies#base-currency-change).
- La base è l'opzione `woocommerce_currency` letta con `get_option()`, quindi si applica un eventuale filtro `option_woocommerce_currency`. `get_woocommerce_currency()` è la valuta visualizzata, che in una pagina memorizzabile in cache è la base anche quando il visitatore ha scelto un'altra valuta.

## Il filtro `mhmcs_use_fixed_price`

Un [prezzo fisso per prodotto](/docs/fixed-prices) sostituisce il prezzo convertito. Un plugin che imposta da sé il prezzo di ogni riga del carrello, come un prodotto prenotabile il cui importo varia per ogni prenotazione, può escludere un prodotto in modo che il suo prezzo di base venga invece convertito al tasso di cambio:

```php
add_filter( 'mhmcs_use_fixed_price', function ( $use, $product_id, $currency, $price ) {
    return my_plugin_owns_product( $product_id ) ? false : $use;
}, 10, 4 );
```

Argomenti: `bool $use` (predefinito `true`), `int $product_id` (prodotto o variazione), `string $currency` (la valuta per cui si calcola il prezzo) e `float $price` (il prezzo fisso che verrebbe usato). Solo un `false` stretto esclude il prodotto. Il filtro viene interrogato solo quando esiste un prezzo fisso e si applica ovunque il plugin legga un prezzo fisso: prezzi del negozio, variazioni, la REST API `wc/v3` e il widget del prodotto.

Mantieni stabile la risposta per un prodotto: WooCommerce memorizza in cache l'intervallo di prezzo di un prodotto variabile per ogni valuta, e una risposta modificata appare lì solo dopo che quella cache è stata ricostruita. Non chiamare `$product->get_price()` dalla tua callback, perché esegue di nuovo questo filtro.
