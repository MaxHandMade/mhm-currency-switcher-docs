---
slug: currency-switcher-v2.4.1-release
title: "Currency Switcher 2.4.1 — koniec z błędnymi cenami po zmianie waluty bazowej"
authors: [maxhandmade]
tags: [release, currency-switcher]
date: 2026-12-17T12:00
---

2.4.1 chroni twoje ceny, gdy zmienia się waluta bazowa sklepu: waluta, której kurs nadal odnosi się do poprzedniej waluty bazowej, jest ukrywana do czasu aktualizacji tego kursu. Wtyczka została też przetestowana z WordPress 7.2.

{/* truncate */}

## Waluta z nieaktualnym kursem jest ukrywana, a nie wyświetlana z błędną ceną

Każdy kurs wymiany opiera się na walucie bazowej sklepu. Jeśli zmieniłeś walutę bazową w WooCommerce, stare kursy pozostawały w użyciu do czasu ich aktualizacji, a przeliczone ceny były w tym czasie błędne. Teraz każdy kurs zapamiętuje swoją walutę bazową. Gdy waluta bazowa się zmienia, wtyczka ukrywa każdą walutę, której kurs odnosi się do poprzedniej, a odwiedzający widzą ceny w nowej walucie bazowej. Zmiana nie dotyczy istniejących zamówień.

Kursy automatyczne wracają po synchronizacji, która uruchamia się samoczynnie wkrótce po zmianie, lub od razu po kliknięciu **Synchronizuj kursy teraz**. Kursy ręczne wracają, gdy wprowadzisz nowy kurs lub jednym kliknięciem potwierdzisz, że wartość jest już prawidłowa. Powiadomienie w panelu administracyjnym oraz karta **Zarządzaj walutami** pokazują, co czeka na działanie. Kroki opisano w sekcji [Gdy zmienia się waluta bazowa sklepu](/docs/managing-currencies#base-currency-change).

## Przed aktualizacją

- **Jeśli zmieniłeś walutę bazową wcześniej i od tego czasu nie została uruchomiona żadna synchronizacja,** twoje waluty z kursem automatycznym zostaną ukryte zaraz po aktualizacji. Ich ceny już wcześniej były błędne. Kliknij **Synchronizuj kursy teraz**, aby je przywrócić.
- **Jeśli zmieniłeś ją, korzystając z wersji 2.4.0, i od tego czasu została uruchomiona synchronizacja,** sprawdź samodzielnie swoje kursy ręczne. Wtyczka nie jest w stanie rozpoznać, że zostały wprowadzone względem poprzedniej waluty bazowej. Zobacz [Znane ograniczenia](/docs/known-limits#manual-rates-before-241).

Jeśli nigdy nie zmieniałeś waluty bazowej, nic nie wygląda inaczej.

## Dla programistów

[API przeliczania](/docs/developers) zgłasza taką walutę jako niedostępną z nowym powodem `stale_base`. Jeśli twoja wtyczka już traktuje nieznany powód jako „nie można przeliczyć”, nie musisz niczego zmieniać.

[2.4.1 w serwisie GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.4.1)
