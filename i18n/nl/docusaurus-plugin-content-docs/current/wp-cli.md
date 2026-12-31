---
sidebar_position: 8
title: "WP-CLI-opdrachten"
---

# WP-CLI-opdrachten

Als je de site vanuit een terminal beheert, dekken vijf `wp mhmcs <subcommand>`-opdrachten alles wat het beheerscherm doet voor koersen en status.

*Hernoemd in 2.1.0.* Vóór deze release was de namespace van de opdrachten `wp mhm-cs`. De spelling met koppelteken bestaat niet meer, dus een script of cron-item dat nog `wp mhm-cs rates-sync` aanroept, mislukt nu met een foutmelding over een onbekende opdracht — laat het koppelteken weg.

### Koersen synchroniseren

```bash
wp mhmcs rates-sync
```

Haalt de actuele koersen voor je basisvaluta op en slaat alleen de koersen op die daadwerkelijk zijn gewijzigd.

```
Fetching rates for base currency: TRY...
Success: Synced 3 exchange rates successfully.
```

### Eén koers opzoeken

```bash
wp mhmcs rates-get EUR
```

Toont de ruwe koers en de effectieve koers inclusief opslag voor één valuta.

```
Currency:       EUR
Raw rate:       0.0267
Effective rate: 0.0274
Success: Rate retrieved for EUR.
```

### De koerscache legen

```bash
wp mhmcs cache-flush
```

Wist de gecachete koersen voor je basisvaluta, zodat de volgende synchronisatie verse waarden van de API ophaalt in plaats van de gecachete waarden terug te geven.

### Valuta's weergeven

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

### Pluginstatus controleren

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

De versieregel geeft altijd weer wat je hebt geïnstalleerd — `1.2.0` hierboven is slechts voorbeelduitvoer, geen minimumversie.

Dit zijn de enige vijf `wp mhmcs`-subopdrachten die de plugin registreert.
