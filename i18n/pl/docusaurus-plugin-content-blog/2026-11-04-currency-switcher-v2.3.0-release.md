---
slug: currency-switcher-v2.3.0-release
title: "Currency Switcher 2.3.0 — przełącznik walut obsługiwany z klawiatury i przeliczone ceny, które podążają za rzeczywistą ceną"
authors: [maxhandmade]
tags: [release, currency-switcher]
date: 2026-11-04T02:30
---

 Wersja 2.3.0 umożliwia obsługę przełącznika walut z klawiatury, ukrywa przeliczone ceny zawsze wtedy, gdy ukryta jest cena samego produktu, i wczytuje mniej zasobów na stronach, które nie potrzebują przełącznika. Podnosi też minimalną wymaganą wersję WooCommerce do 9.1, więc przed aktualizacją sprawdź swoją wersję WooCommerce.

{/* truncate */}

## WooCommerce 9.1 lub nowszy

Wtyczka deklarowała wcześniej obsługę WooCommerce 7.4, ale nic tego nie testowało. Minimalna wersja wskazuje teraz najstarszą wersję WooCommerce, którą faktycznie instalują automatyczne testy wtyczki: **9.1**. Jeśli twój sklep działa na WooCommerce 7.4–9.0, najpierw zaktualizuj WooCommerce. Pełna lista wymagań znajduje się na [stronie instalacji](/docs/installation).

## Przełącznik działa z klawiatury

Do przełącznika można było dojść klawiszem Tab i otworzyć go klawiszem Enter, ale żaden klawisz nie pozwalał wybrać waluty. Teraz **Enter**, **Spacja**, **↓** lub **↑** otwierają listę na bieżącej walucie. **↑ ↓ Home End** przesuwają po niej, **Enter** lub **Spacja** wybierają walutę, a **Escape** zamyka listę bez wprowadzania zmian. Fokus klawiatury jest obramowany, także wtedy, gdy przełącznik znajduje się w menu nawigacyjnym, gdzie wcześniej był niewidoczny. Działa to tak samo w shortcodzie, widżecie Elementora i elemencie menu. Zobacz [Opcje wyświetlania](/docs/display-options).

## Przeliczone ceny są ukrywane razem z ceną

Jeśli motyw lub wtyczka ukrywały cenę produktu (tryb katalogu lub tryb konserwacji, „zaloguj się, aby zobaczyć ceny”), cena WooCommerce znikała, ale przeliczone ceny pozostawały wyświetlone pod nią. Widżet ceny produktu podąża teraz za ceną samego produktu. Gdy cena jest ukryta lub zastąpiona komunikatem, przeliczone ceny także znikają. Gdy wtyczka jedynie coś do ceny dodaje, na przykład informację „zawiera VAT”, pozostają widoczne.

## Mniej do wczytania tam, gdzie przełącznik nie jest używany

Gdy ceny są przeliczane na twoim serwerze (wyłączona zgodność z pamięcią podręczną, zalogowani klienci, koszyk i zamówienie), skrypt przełącznika wczytuje się teraz tylko na stronach, które wyświetlają przełącznik. Tam, gdzie ceny przelicza przeglądarka (włączona zgodność z pamięcią podręczną, co jest ustawieniem domyślnym, dla niezalogowanych odwiedzających, poza koszykiem i zamówieniem), nic się nie zmienia.

[2.3.0 w serwisie GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.3.0)
