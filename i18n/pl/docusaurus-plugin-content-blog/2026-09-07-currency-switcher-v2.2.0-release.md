---
slug: currency-switcher-v2.2.0-release
title: "Currency Switcher 2.2.0 — adresy IP odwiedzających nie opuszczają już twojego serwera"
authors: [maxhandmade]
tags: [release, currency-switcher, privacy, geolocation]
date: 2026-09-07T13:25
---

2.2.0 to poprawka dotycząca prywatności. W sklepie bez lokalnej bazy danych MaxMind geolokalizacja mogła wysyłać adres IP każdego nowego odwiedzającego do zdalnej usługi geolokalizacji. Teraz już nie może. Geolokalizacja jest też domyślnie wyłączona w nowych instalacjach. Jeśli z niej korzystasz, przeczytaj ostatnią sekcję: w niektórych sklepach do dalszego działania potrzebuje teraz jednego ustawienia.

{/* truncate */}

## Co się zmieniło

Aby wykryć walutę odwiedzającego, wtyczka pyta WooCommerce, w jakim kraju znajduje się odwiedzający. Gdy WooCommerce nie miał lokalnej bazy danych MaxMind, to zapytanie mogło zostać przekazane do zdalnej usługi geolokalizacji, która otrzymywała adres IP odwiedzającego. Kod witryny sklepu WooCommerce wyłącza tę awaryjną ścieżkę; ta wtyczka wywoływała tę samą funkcję z ustawieniami domyślnymi, więc w przypadku tej funkcji ścieżka awaryjna pozostawała włączona. Wersja 2.2.0 również ją wyłącza. Wykrywanie korzysta teraz wyłącznie z nagłówka kraju CloudFlare lub z bazy danych MaxMind na twoim własnym serwerze — **żadne dane o odwiedzającym nie opuszczają twojego serwera**.

## Geolokalizacja jest domyślnie wyłączona w nowych instalacjach

Ustalanie kraju odwiedzającego na podstawie jego adresu IP to przetwarzanie danych, dlatego w nowej instalacji jest to teraz coś, co świadomie włączasz na karcie **Zaawansowane**. **Sklepy, które się aktualizują, zachowują dotychczasowe ustawienie** — nic nie zostaje wyłączone za ciebie.

## ⚠️ Jeśli korzystasz z geolokalizacji bez CloudFlare lub MaxMind

Wykrywanie nie znajdzie teraz niczego zamiast pytać zdalną usługę, a odwiedzający będą widzieć twoją walutę bazową, dopóki sami nie wybiorą waluty. Aby zachować tę funkcję, dodaj darmowy klucz licencyjny MaxMind GeoLite2 w **WooCommerce > Ustawienia > Integracja > MaxMind Geolocation**. WooCommerce pobierze wtedy bazę danych i będzie ją aktualizować, a każde wyszukiwanie odbywa się na twoim własnym serwerze. Karta Zaawansowane informuje teraz, czego potrzebuje geolokalizacja, niezależnie od tego, czy jest włączona. Szczegóły: [Ustawienia zaawansowane](/docs/advanced-settings) i [Wykrywanie waluty](/docs/currency-detection).

[2.2.0 w serwisie GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.2.0)
