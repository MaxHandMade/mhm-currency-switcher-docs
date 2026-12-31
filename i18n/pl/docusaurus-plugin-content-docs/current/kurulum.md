---
sidebar_position: 2
title: "Instalacja"
slug: /installation
---

# Instalacja i wymagania

## Wymagania

| Wymaganie | Minimalna wersja |
|---|---|
| WordPress | 6.6 |
| PHP | 7.4 |
| WooCommerce | 9.1 |

To jedyna strona w tej dokumentacji, która podaje te minimalne wersje — sprawdzaj je tutaj, a nie gdzie indziej.

## Instalacja wtyczki

1. Prześlij katalog `mhm-currency-switcher` do `/wp-content/plugins/` albo zainstaluj wtyczkę bezpośrednio z ekranu wtyczek WordPressa.
2. Włącz ją w menu **Wtyczki**.
3. Upewnij się, że WooCommerce jest zainstalowany i włączony — bez niego wtyczka nic nie robi i wyświetla o tym powiadomienie w panelu administracyjnym.
4. Przejdź do **WooCommerce > MHM Currency**.

Aby zobaczyć ekran ustawień, potrzebujesz uprawnienia `manage_woocommerce` (role Kierownik sklepu i Administrator mają je domyślnie).

## Co otrzymujesz zaraz po włączeniu

- **Lista walut jest na początku pusta.** Żadne waluty nie są dodane z góry; dodajesz te, których potrzebujesz.
- Wykrywanie przez geolokalizację jest na początku **wyłączone** (od wersji 2.2.0). Ustalanie kraju odwiedzającego na podstawie adresu IP to przetwarzanie danych, dlatego jego włączenie pozostawiono twojej świadomej decyzji. Sklepy, które aktualizują wtyczkę, zachowują to, co już wcześniej wybrały.
- Wygląd przełącznika walut ma na początku następujące ustawienia domyślne: flaga **włączona**, symbol **włączony**, kod **włączony**, nazwa waluty **wyłączona**, rozmiar **Średni**.
- Tryb zgodności z pamięcią podręczną jest na początku **włączony** — zobacz [Ustawienia zaawansowane](/docs/advanced-settings), aby dowiedzieć się, co robi.

Waluta bazowa twojego sklepu zawsze pochodzi z ustawień samego WooCommerce (**WooCommerce > Ustawienia > Ogólne > Opcje waluty**). Nie możesz dodać waluty bazowej do listy walut wtyczki — jest ona już punktem wyjścia przeliczania.

## Pięć kart ustawień

| Karta | Co zawiera |
|---|---|
| **Zarządzaj walutami** | Listę walut: kurs, narzut, zaokrąglanie, kolejność |
| **Opcje wyświetlania** | Wygląd przełącznika walut i widżet ceny produktu |
| **Zaawansowane** | Geolokalizację, harmonogram automatycznej aktualizacji kursów i zgodność z pamięcią podręczną |
| **Jak używać** | Fragmenty kodu do skopiowania dla każdego miejsca w witrynie, w którym można umieścić przełącznik walut |
| **Informacje** | Wersję wtyczki oraz linki do dokumentacji, pomocy technicznej i kodu źródłowego |

Niezapisane zmiany powodują wyświetlenie paska u góry ekranu. Przycisk **Zapisz zmiany** pojawia się zarówno na tym pasku, jak i na dole strony, i zapisuje wszystkie karty w jednym żądaniu.

## Języki {/* #languages */}

Wtyczka jest dostarczana w języku angielskim, tureckim, niemieckim i hiszpańskim, a w witrynie w jednym z tych języków cała wtyczka wyświetla się w tym języku w każdej obsługiwanej wersji WordPressa (6.6 i nowszych). Gdy WordPress.org ma pakiet językowy dla twojego języka, pakiet ma pierwszeństwo, a własne tłumaczenie wtyczki uzupełnia teksty, których pakiet jeszcze nie zawiera. Tłumaczenia na inne języki powstają na [translate.wordpress.org](https://translate.wordpress.org/projects/wp-plugins/mhm-currency-switcher/), gdzie każdy z kontem WordPress.org może dołączyć do tłumaczenia.

Pełne FAQ znajdziesz na stronie [FAQ](/docs/faq); pełna lista znanych ograniczeń jest
na stronie [Znane ograniczenia](/docs/known-limits).
