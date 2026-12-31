---
slug: currency-switcher-v2.4.0-release
title: "Currency Switcher 2.4.0 — API konwersji dla innych wtyczek"
authors: [maxhandmade]
tags: [release, currency-switcher]
date: 2026-12-05T12:00
---

Wersja 2.4.0 pozwala innym wtyczkom przeliczać kwoty według kursów twojego sklepu oraz wyłączać dla produktu jego stałą cenę. Opłacenie istniejącego zamówienia zachowuje teraz walutę, w której zamówienie zostało złożone. Nie musisz niczego konfigurować.

{/* truncate */}

## API konwersji dla innych wtyczek

Wtyczka, która wyświetla lub pobiera własne kwoty, na przykład wtyczka do rezerwacji lub wypożyczeń, może teraz przeliczać je za pomocą czterech funkcji: `mhmcs_convert()`, `mhmcs_can_convert()`, `mhmcs_get_rate()` i `mhmcs_get_decimals()`. `mhmcs_convert()` stosuje ten sam kurs, narzut i regułę zaokrąglania, które twój sklep stosuje do pozycji w koszyku, dzięki czemu kwota wyświetlana przez inną wtyczkę zgadza się z kwotą naliczaną w koszyku. Waluta, w której nie można prowadzić sprzedaży, zostaje odrzucona wraz z podaniem przyczyny zamiast zwrócenia błędnej liczby. Szczegóły znajdziesz na nowej stronie [Dla programistów](/docs/developers).

## Inna wtyczka może wyłączyć stałą cenę produktu

[Stała cena produktu](/docs/fixed-prices) zastępuje przeliczoną cenę. To właściwe rozwiązanie dla zwykłego produktu, ale nie dla produktu, którego kwotę inna wtyczka ustala dla każdej pozycji w koszyku, na przykład rezerwacji, której cena różni się w zależności od rezerwacji. Nowy filtr `mhmcs_use_fixed_price` pozwala takiej wtyczce przekazać informację „zamiast tego przelicz cenę tego produktu według kursu wymiany”. Nic się nie zmienia, dopóki żadna wtyczka nie użyje tego filtra.

## Opłacenie istniejącego zamówienia zachowuje jego walutę

Gdy istniejące już zamówienie jest opłacane przez blokowy proces zamówienia, na przykład z linku do płatności otwartego na innym urządzeniu lub w przypadku zamówienia utworzonego przez inną wtyczkę w określonej walucie, wtyczka zapisywała w nim dotychczas walutę płacącego odwiedzającego. Zapisana waluta i kurs zamówienia mogły wtedy nie zgadzać się z jego sumami. Teraz zamówienie zachowuje walutę, w której zostało złożone. Zwykły proces zamówienia pozostaje bez zmian.

## Również w tym wydaniu

Karta Informacje zawiera teraz listę wszystkich czterech języków, w których napisana jest ta dokumentacja: angielskiego, tureckiego, niemieckiego i hiszpańskiego.

[Wersja 2.4.0 w serwisie GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.4.0)
