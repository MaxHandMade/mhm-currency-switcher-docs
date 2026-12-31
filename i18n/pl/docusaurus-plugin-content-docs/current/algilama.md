---
sidebar_position: 9
title: "Wykrywanie waluty"
slug: /currency-detection
---

# Wykrywanie waluty

Każde miejsce w witrynie, w którym wyświetlane są ceny — renderowanie stron, koszyk, punkt końcowy konwersji — ustala walutę odwiedzającego za pomocą dokładnie tego samego czteroetapowego łańcucha, w tej kolejności:

1. **Ciasteczko** — najwyższy priorytet.
2. **Parametr URL** (`?currency=EUR`).
3. **Geolokalizacja** — tylko wtedy, gdy jest włączona w [ustawieniach zaawansowanych](/docs/advanced-settings).
4. **Waluta bazowa** — wartość awaryjna.

Kod znaleziony na dowolnym etapie jest odrzucany (a łańcuch przechodzi dalej), chyba że jest to waluta bazowa sklepu albo waluta, którą włączono. Istnieje dokładnie jedna implementacja tej reguły, wspólna dla wszystkich wywołujących — żadna strona ani punkt końcowy nie ma własnej kopii, która mogłaby niepostrzeżenie zacząć się od niej różnić.

## Ciasteczko

To ciasteczko jest zapisywane w **trzech** różnych miejscach — jeśli odwiedzający utknął w niewłaściwej walucie, sposób naprawy zależy od tego, które z nich jest zaangażowane:

1. **Wybór w przełączniku.** Gdy odwiedzający wybierze walutę z listy rozwijanej, przeglądarka (`switcher.js`) sama zapisuje ciasteczko.
2. **Geolokalizacja po stronie serwera.** `detect_from_geolocation()` kolejkuje to, co znajdzie, a `prime_currency_cookie()` — podpięte do `template_redirect` z priorytetem 0 — zapisuje to w ciasteczku, **chyba że bieżące renderowanie ma zostać zapisane przez pamięć podręczną stron.** Przy renderowaniu nadającym się do zapisania w pamięci podręcznej (włączony tryb zgodności z pamięcią podręczną, odwiedzający niezalogowany, dowolna strona front-endu inna niż koszyk, zamówienie lub konto — i nie strona, na której motyw lub wtyczka definiuje stałą koszyka WooCommerce, zobacz [FAQ](/docs/faq)) ten zapis jest celowo pomijany: zapisanie go w tym miejscu utrwaliłoby w buforowanym kodzie HTML walutę jednego odwiedzającego ustaloną na podstawie geolokalizacji i przekazało ją każdemu, kto później wczyta tę stronę.
3. **Geolokalizacja po stronie klienta.** Dokładnie przy tych renderowaniach nadających się do zapisania w pamięci podręcznej, przy których krok 2 się wycofuje, przeglądarka sama wywołuje [punkt końcowy konwersji](/docs/rest-api); jeśli odpowiedź zwróci `detected: true`, ciasteczko zapisuje zamiast tego `price-converter.js`. Kroki 2 i 3 się uzupełniają, a nie nakładają — przy danym renderowaniu uruchamia się zawsze tylko jeden z nich.

Wszystkie trzy zapisują te same atrybuty (30 dni, `path=/`, `SameSite=Lax`, `Secure` tylko przy HTTPS) — celowo zsynchronizowane między dwoma oddzielnymi skryptami a stroną PHP, ponieważ jeden niezgodny atrybut sprawia, że wybór odwiedzającego po cichu przestaje być zapamiętywany w jednym trybie, ale nie w pozostałych.

| Właściwość | Wartość |
|---|---|
| Nazwa | `mhmcs_currency` |
| Czas życia | 30 dni |
| Ścieżka | `/` (cała witryna) |
| Secure | Tak, w witrynach HTTPS |
| SameSite | Lax |
| HttpOnly | Nie |

## Parametr URL

Dodanie `?currency=EUR` do odnośnika wybiera walutę dla danego wyświetlenia strony:

```
https://yourstore.com/product-page/?currency=EUR
https://yourstore.com/shop/?currency=USD
```

Przydatne w odnośnikach kampanii. Parametr działa **tylko do odczytu** w ramach tego żądania — celowo nie zapisuje ciasteczka, więc przy następnym wczytaniu strony odwiedzający wraca do tego, co wskazuje ciasteczko (lub geolokalizacja), a nie parametr. Jeśli ciasteczko jest już ustawione, parametr nie ma żadnego efektu, ponieważ ciasteczko jest sprawdzane jako pierwsze. Jeśli chcesz, aby wybór został zapamiętany, użyj samego przełącznika.

## Geolokalizacja

Działa tylko wtedy, gdy jest włączona, i tylko wtedy, gdy nie ma jeszcze ciasteczka. Kolejność wyszukiwania CloudFlare/MaxMind oraz to, co się dzieje, gdy nie da się ustalić kraju, opisano w [ustawieniach zaawansowanych](/docs/advanced-settings).

## Waluta bazowa

Wartość awaryjna, gdy żaden z powyższych etapów nie dał użytecznej waluty — czyli waluta bazowa ustawiona w samym WooCommerce.

## Jeden wyjątek: punkt końcowy konwersji

Wysyłane przez przeglądarkę w trybie zgodności z pamięcią podręczną żądanie [`POST /convert`](/docs/rest-api) przechodzi przez ten sam łańcuch, ale z wyłączonym zarówno zapisywaniem ciasteczka, jak i geolokalizacją dla tego jednego żądania — w tym trybie ciasteczkiem zarządza przeglądarka, a zapis po stronie serwera w tym miejscu konkurowałby z nią.
