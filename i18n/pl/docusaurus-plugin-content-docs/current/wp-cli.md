---
sidebar_position: 8
title: "Polecenia WP-CLI"
---

# Polecenia WP-CLI

Jeśli zarządzasz witryną z terminala, pięć poleceń `wp mhmcs <subcommand>` obejmuje wszystko, co ekran administracyjny robi w zakresie kursów i stanu.

*Zmieniono nazwę w wersji 2.1.0.* Przed tym wydaniem przestrzeń nazw poleceń brzmiała `wp mhm-cs`. Pisownia z łącznikiem została usunięta, więc skrypt lub wpis cron, który nadal wywołuje `wp mhm-cs rates-sync`, kończy się teraz błędem nieznanego polecenia — usuń łącznik.

### Synchronizowanie kursów

```bash
wp mhmcs rates-sync
```

Pobiera aktualne kursy dla twojej waluty bazowej i zapisuje tylko te, które faktycznie się zmieniły.

```
Fetching rates for base currency: TRY...
Success: Synced 3 exchange rates successfully.
```

### Sprawdzanie jednego kursu

```bash
wp mhmcs rates-get EUR
```

Wyświetla surowy kurs oraz efektywny kurs uwzględniający narzut dla pojedynczej waluty.

```
Currency:       EUR
Raw rate:       0.0267
Effective rate: 0.0274
Success: Rate retrieved for EUR.
```

### Czyszczenie pamięci podręcznej kursów

```bash
wp mhmcs cache-flush
```

Czyści kursy zapisane w pamięci podręcznej dla twojej waluty bazowej, dzięki czemu następna synchronizacja pobierze świeże wartości z API zamiast zwracać te z pamięci podręcznej.

### Wyświetlanie listy walut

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

### Sprawdzanie stanu wtyczki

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

Wiersz z wersją zawsze odzwierciedla to, co masz zainstalowane — `1.2.0` powyżej to tylko przykładowy wynik, a nie wersja minimalna.

Te pięć to jedyne podpolecenia `wp mhmcs` rejestrowane przez wtyczkę.
