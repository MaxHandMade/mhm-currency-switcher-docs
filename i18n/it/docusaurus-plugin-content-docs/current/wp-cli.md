---
sidebar_position: 8
title: "Comandi WP-CLI"
---

# Comandi WP-CLI

Se gestisci il sito da un terminale, cinque comandi `wp mhmcs <subcommand>` coprono tutto ciò che la schermata di amministrazione fa per i tassi e lo stato.

*Rinominato nella 2.1.0.* Prima di questa release il namespace dei comandi era `wp mhm-cs`. La grafia con il trattino non esiste più, quindi uno script o una voce cron che chiama ancora `wp mhm-cs rates-sync` ora fallisce con un errore di comando sconosciuto: rimuovi il trattino.

### Sincronizzare i tassi

```bash
wp mhmcs rates-sync
```

Recupera i tassi attuali per la tua valuta di base e scrive solo quelli che sono effettivamente cambiati.

```
Fetching rates for base currency: TRY...
Success: Synced 3 exchange rates successfully.
```

### Consultare un singolo tasso

```bash
wp mhmcs rates-get EUR
```

Mostra il tasso grezzo e il tasso effettivo comprensivo di maggiorazione per una singola valuta.

```
Currency:       EUR
Raw rate:       0.0267
Effective rate: 0.0274
Success: Rate retrieved for EUR.
```

### Svuotare la cache dei tassi

```bash
wp mhmcs cache-flush
```

Cancella i tassi in cache per la tua valuta di base, così la sincronizzazione successiva recupera valori aggiornati dall'API invece di restituire quelli in cache.

### Elencare le valute

```bash
wp mhmcs currencies-list
```

```
Base currency: TRY

+------+--------+---------+--------+
| Code | Rate   | Enabled | Symbol |
+------+--------+---------+--------+
| EUR  | 0.0267 | Yes     | €      |
| USD  | 0.0293 | Yes     | $      |
| GBP  | 0.0230 | Yes     | £      |
+------+--------+---------+--------+
```

### Verificare lo stato del plugin

```bash
wp mhmcs status
```

```
MHM Currency Switcher v1.2.0
Base currency:      TRY
Total currencies:   3
Enabled currencies: 3
Success: Status check complete.
```

La riga della versione riflette sempre ciò che hai installato: `1.2.0` qui sopra è solo un output di esempio, non una versione minima.

Questi cinque sono gli unici sottocomandi `wp mhmcs` che il plugin registra.
