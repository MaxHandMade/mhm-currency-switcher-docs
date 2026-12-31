---
slug: currency-switcher-v2.3.2-release
title: "Currency Switcher 2.3.2 — czytelniejsze nagłówki kolumn, przetestowano z WooCommerce 11.3"
authors: [maxhandmade]
tags: [release, currency-switcher]
date: 2026-11-28T12:00
---

2.3.2 to małe wydanie konserwacyjne. Długie nagłówki kolumn na karcie Zarządzaj walutami dzielą się teraz między sylabami, a wtyczka została przetestowana z WooCommerce 11.3. Nie musisz niczego konfigurować.

{/* truncate */}

## Nagłówki kolumn dzielą się między sylabami

Gdy nagłówek kolumny na karcie **Zarządzaj walutami** jest za długi dla swojej kolumny, zawija się do drugiego wiersza. Do tej pory dzielił się na tej literze, która dotarła do krawędzi, na przykład niemieckie „Reihenfolge” (Kolejność) dzieliło się jako „Reihenf / olge”. Teraz dzieli się między sylabami i dodaje łącznik: „Reihen- / folge”. Nagłówki angielskie i tureckie mieszczą się w jednym wierszu, tak jak wcześniej.

## Przetestowano z WooCommerce 11.3

Testy automatyczne zostały uruchomione z WooCommerce 11.3.1 na WordPress 7.1.5, z HPOS i bez niego, i zakończyły się powodzeniem. Nagłówek „WC tested up to” wtyczki wskazuje teraz 11.3.

[2.3.2 w serwisie GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.3.2)
