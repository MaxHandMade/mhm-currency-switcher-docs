---
sidebar_position: 12.5
title: "Dla programistów"
slug: /developers
---

# Dla programistów

*Od wersji 2.4.0.* Wtyczka udostępnia cztery funkcje globalne dla innych wtyczek, które muszą przeliczyć kwotę z waluty bazowej sklepu, oraz jeden filtr dla wtyczek, które same ustalają ceny produktów. Istnieją one tylko wtedy, gdy WooCommerce jest aktywny.

Obietnica jest następująca: `mhmcs_convert()` używa tego samego kursu, narzutu i reguły zaokrąglania co witryna sklepu dla pozycji w koszyku. Nie obiecuje wyników zmiennoprzecinkowych identycznych co do bitu, a ilość, podatek i własne zaokrąglanie sum przez WooCommerce pozostają w twojej własnej formule. API przelicza kwotę; nie wie nic o [stałej cenie produktu](/docs/fixed-prices).

## Cztery funkcje

```php
mhmcs_convert( float $amount, string $to ): float
mhmcs_can_convert( string $to ): bool
mhmcs_get_rate( string $to ): float
mhmcs_get_decimals( string $currency ): int
```

Kody walut są przycinane i zamieniane na wielkie litery. Kod, który nie składa się z trzech liter, jest traktowany jako nieznana waluta.

- `mhmcs_convert()` przelicza kwotę w walucie bazowej na walutę docelową, z użyciem efektywnego kursu (z narzutem) i reguły zaokrąglania waluty. Dla waluty bazowej zwraca kwotę bez zmian, a dla zera zwraca `0.0`. Wynik nie jest zaokrąglany do liczby miejsc dziesiętnych waluty; użyj do tego `mhmcs_get_decimals()`.
- `mhmcs_can_convert()` informuje, czy można przeliczyć na daną walutę. Zwraca true dla waluty bazowej, a poza tym tylko dla waluty, która jest skonfigurowana, włączona i ma użyteczny kurs. Nigdy nie zgłasza wyjątku.
- `mhmcs_get_rate()` zwraca efektywny kurs (z narzutem), który wtyczka zapisuje w zamówieniu jako `_mhmcs_exchange_rate`. Dla waluty bazowej jest to `1.0`.
- `mhmcs_get_decimals()` zwraca, z iloma miejscami dziesiętnymi wyświetlane są ceny w danej walucie: własne ustawienie waluty (łącznie z 0) lub opcję WooCommerce `woocommerce_price_num_decimals`, gdy waluta go nie ma, oraz dla waluty bazowej. Waluta, która jest skonfigurowana, ale wyłączona, nadal zwraca odpowiedź, ponieważ miejsca dziesiętne to kwestia formatowania, a nie zgoda na sprzedaż.

## Wyjątki

`mhmcs_convert()`, `mhmcs_get_rate()` i `mhmcs_get_decimals()` zgłaszają `MhmCurrencySwitcher\Api\ConversionUnavailable` (`RuntimeException`, nie final, więc możesz go mockować w testach), gdy waluty nie można użyć. `get_reason()` zwraca przyczynę:

| Przyczyna | Znaczenie |
|---|---|
| `unknown_currency` | Kod nie jest skonfigurowany lub nie jest kodem trzyliterowym. |
| `disabled` | Waluta jest skonfigurowana, ale nie jest włączona. |
| `no_usable_rate` | Kurs wynosi zero lub mniej albo narzut obniża efektywny kurs do takiej wartości. |
| `not_finite` | Przeliczona kwota jest nieskończona lub nie jest liczbą. |
| `stale_base` | *Od wersji 2.4.1.* Kurs został wprowadzony lub ostatnio zsynchronizowany względem wcześniejszej waluty bazowej. Nie jest używany, dopóki nie zostanie ponownie zsynchronizowany lub potwierdzony, ponieważ dawałby błędną kwotę. |

Zbiór przyczyn jest otwarty. Późniejsza wersja może dodać nowe przyczyny, więc traktuj nieznaną ci przyczynę jako zwykłe „nie można przeliczyć”. Komunikat jest po angielsku, przeznaczony dla programistów, i zawiera wyłącznie znormalizowany trzyliterowy kod, nigdy dowolne dane wejściowe wywołującego.

`mhmcs_convert()` zgłasza też `InvalidArgumentException`, gdy kwota jest ujemna, `NAN` lub `INF`. `mhmcs_get_decimals()` zgłasza `unknown_currency` dla waluty, która została usunięta z listy, więc przechwyć go, jeśli pytasz o miejsca dziesiętne waluty starego zamówienia.

## Wykrywanie API

Funkcje są definiowane w `plugins_loaded` z priorytetem 10. Sprawdzaj je z priorytetem 11 lub późniejszym; wcześniej `function_exists()` zwraca false i wygląda to tak, jakby wtyczki nie było.

```php
add_action( 'plugins_loaded', function () {
    if ( ! function_exists( 'mhmcs_convert' ) ) {
        return; // Currency Switcher (2.4.0 or later) is not active.
    }

    try {
        $converted = mhmcs_convert( (float) $product->get_price(), 'EUR' );
        $decimals  = mhmcs_get_decimals( 'EUR' );
        $price     = round( $converted, $decimals );
    } catch ( \MhmCurrencySwitcher\Api\ConversionUnavailable $e ) {
        // Sell in the base currency only: $e->get_reason() says why.
    }
}, 11 );
```

W prawdziwej integracji wywołanie umieszczasz tam, gdzie potrzebujesz kwoty, a nie wewnątrz callbacku `plugins_loaded`; powyższy callback pokazuje jedynie wykrywanie i priorytet.

## Kwoty, kursy i zaokrąglanie

- `$amount` jest typu float. Ceny w WooCommerce są ciągami znaków, więc rzutuj je samodzielnie za pomocą `(float) $product->get_price()`. W pliku deklarującym `strict_types=1` przekazanie ciągu znaków powoduje `TypeError`.
- Podawaj kwotę bazową jako float z maksymalnie 6 miejscami dziesiętnymi. W ten sposób witryna sklepu przekazuje pozycji koszyka jej cenę bazową i tę ścieżkę opisuje gwarancja wtyczki.
- Kwota ujemna jest odrzucana. Przelicz jej wartość bezwzględną i samodzielnie przywróć znak, tak jak wtyczka robi to dla opłat.
- Kurs ma charakter informacyjny. `mhmcs_convert()` nie zawsze równa się `amount × mhmcs_get_rate()`, ponieważ dodatkowo stosowana jest reguła zaokrąglania waluty. Do uzyskania kwoty używaj `mhmcs_convert()`.
- W obrębie jednego żądania synchronizacja kursów wymiany może zmienić kurs między dwoma wywołaniami. Jeśli kilka kwot musi być ze sobą zgodnych, wykonuj wywołania jedno po drugim.

## API przeliczania czy filtr `mhmcs_should_convert`?

Odpowiadają na różne pytania. `mhmcs_can_convert( 'EUR' )` pyta „czy ten sklep w ogóle może sprzedawać w EUR”, co zależy wyłącznie od listy walut i ich kursów. Filtr `mhmcs_should_convert` pyta „czy ceny w tym żądaniu powinny być przeliczane”, co zależy od żądania (panel administracyjny, REST, tryb pamięci podręcznej). API ignoruje ciasteczko odwiedzającego i kontekst żądania; zawsze odpowiada w imieniu sklepu.

## Ograniczenia

- Multisite: wywoływanie API po `switch_to_blog()` nie jest obsługiwane. Wtyczka wczytuje listę walut raz na żądanie, więc nadal opisuje witrynę, od której żądanie się rozpoczęło.
- Jeśli waluta bazowa sklepu zostanie zmieniona w WooCommerce, API stosuje bieżącą regułę witryny sklepu dla nowej waluty bazowej. Od wersji 2.4.1 waluta, której kurs nadal opiera się na wcześniejszej walucie bazowej, jest niedostępna (`stale_base`), dopóki jej kurs nie zostanie zsynchronizowany lub potwierdzony względem nowej; zobacz [Gdy zmienia się waluta bazowa sklepu](/docs/managing-currencies#base-currency-change).
- Waluta bazowa to opcja `woocommerce_currency` odczytywana za pomocą `get_option()`, więc stosowany jest filtr `option_woocommerce_currency`. `get_woocommerce_currency()` to waluta aktualnie wyświetlana, która na stronie z możliwością buforowania jest walutą bazową, nawet gdy odwiedzający wybrał inną walutę.

## Filtr `mhmcs_use_fixed_price`

[Stała cena produktu](/docs/fixed-prices) zastępuje przeliczoną cenę. Wtyczka, która sama ustala cenę każdej pozycji koszyka, np. produkt rezerwacyjny, którego kwota różni się w zależności od rezerwacji, może wyłączyć produkt, tak aby zamiast tego jego cena bazowa była przeliczana po kursie wymiany:

```php
add_filter( 'mhmcs_use_fixed_price', function ( $use, $product_id, $currency, $price ) {
    return my_plugin_owns_product( $product_id ) ? false : $use;
}, 10, 4 );
```

Argumenty: `bool $use` (domyślnie `true`), `int $product_id` (produkt lub wariant), `string $currency` (waluta, dla której ustalana jest cena) i `float $price` (stała cena, która zostałaby użyta). Wyłączenie następuje tylko przy ścisłym `false`. Filtr jest wywoływany tylko wtedy, gdy istnieje stała cena, i działa wszędzie tam, gdzie wtyczka odczytuje stałą cenę: w cenach sklepu, wariantach, REST API `wc/v3` i widżecie produktu.

Zachowaj stałą odpowiedź dla danego produktu: WooCommerce przechowuje w pamięci podręcznej zakres cen produktu zmiennego dla każdej waluty, a zmieniona odpowiedź pojawi się tam dopiero po odbudowaniu tej pamięci podręcznej. Nie wywołuj `$product->get_price()` ze swojego callbacku, ponieważ ponownie uruchamia on ten filtr.
