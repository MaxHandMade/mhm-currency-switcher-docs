---
slug: currency-switcher-v2.3.1-release
title: "Currency Switcher 2.3.1 — niemiecki i hiszpański oraz tłumaczenia docierające do każdego ekranu"
authors: [maxhandmade]
tags: [release, currency-switcher]
date: 2026-11-21T09:40
---

 Wersja 2.3.1 dodaje tłumaczenia niemieckie i hiszpańskie oraz zmienia to, którego tłumaczenia wtyczka używa, gdy dostępne jest więcej niż jedno. Nic więcej się nie zmienia i nie ma niczego do skonfigurowania.

{/* truncate */}

## Niemiecki i hiszpański

Wtyczka jest teraz dostępna po angielsku, turecku, niemiecku i hiszpańsku. Na witrynie niemieckojęzycznej lub hiszpańskojęzycznej ekran ustawień, etykiety menu, powiadomienia administracyjne i przełącznik walut wyświetlają się w tym języku. Zobacz [Języki](/docs/installation#languages).

## Tłumaczenia z WordPress.org docierają do ekranu ustawień

Tłumaczenia wykonane na [translate.wordpress.org](https://translate.wordpress.org/projects/wp-plugins/mhm-currency-switcher/) trafiają na witrynę jako pakiet językowy. Do tej pory ekran ustawień ignorował ten pakiet w przypadku języków dostarczanych z wtyczką i zawsze pokazywał własne tłumaczenie wtyczki, więc poprawka wprowadzona na translate.wordpress.org nigdy do niego nie docierała. Teraz pakiet językowy ma pierwszeństwo na każdym ekranie.

## Brakujące teksty korzystają z tłumaczenia wtyczki

Pakiet językowy może nie nadążać za nowym wydaniem: teksty dodane w danym wydaniu wyświetlają się po angielsku, dopóki tłumacze ich nie uzupełnią. Teraz takie teksty korzystają zamiast tego z własnego tłumaczenia wtyczki, a pakiet językowy nadal ma pierwszeństwo wszędzie tam, gdzie zawiera dany tekst.

## WordPress 6.6 i 6.7

W WordPressie 6.6 i 6.7 etykiety menu, powiadomienia administracyjne i przełącznik walut pozostawały po angielsku, nawet jeśli wtyczka zawierała tłumaczenie na twój język. Teraz również tam są przetłumaczone, więc wtyczka wygląda tak samo w każdej obsługiwanej wersji.

[Wersja 2.3.1 na GitHubie](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.3.1)
