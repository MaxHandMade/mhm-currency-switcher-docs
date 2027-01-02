---
slug: currency-switcher-v2.5.0-release
title: "Currency Switcher 2.5.0 — dokładniejsze małe kursy i pięć nowych języków"
authors: [maxhandmade]
tags: [release, currency-switcher]
date: 2027-01-02T12:00
---

Wersja 2.5.0 zwiększa dokładność małych kursów wymiany, pokazuje, co naprawdę robi stały narzut, i dodaje pięć języków. Rosną też minimalne wersje, dlatego najpierw przeczytaj następną sekcję.

{/* truncate */}

## Przed aktualizacją

Wersja 2.5.0 wymaga **WordPressa 7.0, WooCommerce 11.1 i PHP 8.2** lub nowszych.

- **Przy starszej wersji WordPressa lub PHP** WordPress nie zainstaluje aktualizacji. Twoja obecna wersja będzie nadal działać.
- **Przy starszej wersji WooCommerce** najpierw zaktualizuj WooCommerce, a potem tę wtyczkę.

## Małe kursy są dokładniejsze

Jeśli waluta bazowa sklepu jest słaba, jego kursy są małymi liczbami, a źródło podaje dla nich tylko około trzech cyfr. Przy lirze tureckiej jako walucie bazowej źródło podawało dla jednej liry 0.0193 dolara amerykańskiego zamiast 0.01933. Wtyczka pobiera teraz także tabelę dla dolara i wylicza z niej brakujące cyfry. Nie musisz niczego ustawiać — zrobi to następna synchronizacja. Zobacz [Zarządzanie walutami](/docs/managing-currencies).

## Zobacz, co robi stały narzut

Stały narzut jest dodawany do kursu wymiany, nie do ceny. Przy małym kursie różnica jest duża: narzut 1 przy kursie 0.0193 sprawia, że ceny są około 53 razy wyższe. Karta **Zarządzaj walutami** pokazuje teraz sumę pod narzutem i ostrzega, gdy ceny mocno rosną. Samo obliczenie się nie zmieniło.

## Pięć kolejnych języków

Wtyczka jest teraz dostępna także po francusku, włosku, portugalsku (Brazylia), niderlandzku i polsku. Są to tłumaczenia maszynowe, których nie sprawdził jeszcze żaden rodzimy użytkownik języka. Poprawki możesz zaproponować na [translate.wordpress.org](https://translate.wordpress.org/projects/wp-plugins/mhm-currency-switcher/).

## Poprawki

- Po zmianie waluty bazowej produkt z wariantami mógł nadal pokazywać stary zakres cen. W koszyku zawsze naliczana była właściwa cena.
- W menu motywu Storefront lista walut mogła otwierać się poza ekranem.
- W menu motywu Astra lista walut była kilkakrotnie za wysoka.
- Na telefonie ostatnia karta ustawień znajdowała się poza ekranem.

[2.5.0 w serwisie GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.5.0)
