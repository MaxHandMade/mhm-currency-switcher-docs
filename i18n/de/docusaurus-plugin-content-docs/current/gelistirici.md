---
sidebar_position: 12.5
title: "Für Entwickler"
slug: /developers
---

# Für Entwickler

*Seit 2.4.0.* Das Plugin bietet vier globale Funktionen für andere Plugins, die einen Betrag aus der Basiswährung des Shops umrechnen müssen, sowie einen Filter für Plugins, die Produkte selbst bepreisen. Sie existieren nur, solange WooCommerce aktiv ist.

Das Versprechen lautet: `mhmcs_convert()` verwendet denselben Kurs, denselben Aufschlag und dieselbe Rundungsregel wie die Storefront für eine Warenkorbposition. Bitgenau identische Gleitkommaergebnisse werden nicht versprochen, und Menge, Steuer sowie die eigene Summenrundung von WooCommerce bleiben in deiner eigenen Formel. Die API rechnet einen Betrag um; sie weiß nichts über den [Festpreis pro Produkt](/docs/fixed-prices) eines Produkts.

## Die vier Funktionen

```php
mhmcs_convert( float $amount, string $to ): float
mhmcs_can_convert( string $to ): bool
mhmcs_get_rate( string $to ): float
mhmcs_get_decimals( string $currency ): int
```

Währungscodes werden von Leerzeichen bereinigt und in Großbuchstaben umgewandelt. Ein Code, der nicht aus drei Buchstaben besteht, wird als unbekannte Währung behandelt.

- `mhmcs_convert()` rechnet einen Betrag in der Basiswährung in die Zielwährung um, mit dem effektiven Kurs (inklusive Aufschlag) und der Rundungsregel der Währung. Für die Basiswährung wird der Betrag unverändert zurückgegeben, und null ergibt `0.0`. Das Ergebnis wird nicht auf die Dezimalstellen der Währung gerundet; verwende dafür `mhmcs_get_decimals()`.
- `mhmcs_can_convert()` gibt an, ob in die Währung umgerechnet werden kann. Der Wert ist true für die Basiswährung und ansonsten nur für eine Währung, die konfiguriert und aktiviert ist und einen verwendbaren Kurs hat. Die Funktion wirft nie eine Exception.
- `mhmcs_get_rate()` gibt den effektiven Kurs (inklusive Aufschlag) zurück, den das Plugin bei einer Bestellung als `_mhmcs_exchange_rate` speichert. Für die Basiswährung ist er `1.0`.
- `mhmcs_get_decimals()` gibt zurück, mit wie vielen Dezimalstellen die Preise der Währung angezeigt werden: die eigene Einstellung der Währung (0 eingeschlossen) oder die WooCommerce-Option `woocommerce_price_num_decimals`, wenn die Währung keine hat, sowie für die Basiswährung. Eine Währung, die konfiguriert, aber deaktiviert ist, liefert trotzdem eine Antwort, denn Dezimalstellen sind eine Formatierungsangabe und keine Erlaubnis zum Verkaufen.

## Exceptions

`mhmcs_convert()`, `mhmcs_get_rate()` und `mhmcs_get_decimals()` werfen `MhmCurrencySwitcher\Api\ConversionUnavailable` (eine `RuntimeException`, nicht final, sodass du sie in Tests mocken kannst), wenn die Währung nicht verwendet werden kann. `get_reason()` gibt den Grund zurück:

| Grund | Bedeutung |
|---|---|
| `unknown_currency` | Der Code ist nicht konfiguriert oder ist kein dreibuchstabiger Code. |
| `disabled` | Die Währung ist konfiguriert, aber nicht aktiviert. |
| `no_usable_rate` | Der Kurs ist null oder kleiner, oder der Aufschlag bringt den effektiven Kurs dorthin. |
| `not_finite` | Der umgerechnete Betrag ist unendlich oder keine Zahl. |
| `stale_base` | *Seit 2.4.1.* Der Kurs wurde gegenüber einer früheren Basiswährung eingegeben oder zuletzt synchronisiert. Er wird erst wieder verwendet, wenn er neu synchronisiert oder bestätigt wurde, weil er sonst einen falschen Betrag ergäbe. |

Die Menge der Gründe ist offen. Eine spätere Version kann weitere Gründe hinzufügen, behandle einen Grund, den du nicht kennst, daher einfach als „kann nicht umrechnen“. Die Meldung ist auf Englisch, richtet sich an Entwickler und enthält nur einen normalisierten dreibuchstabigen Code, niemals beliebige Eingaben des Aufrufers.

`mhmcs_convert()` wirft außerdem `InvalidArgumentException`, wenn der Betrag negativ, `NAN` oder `INF` ist. `mhmcs_get_decimals()` wirft `unknown_currency` für eine Währung, die aus der Liste entfernt wurde, fange die Exception also ab, wenn du nach den Dezimalstellen der Währung einer alten Bestellung fragst.

## Die API erkennen

Die Funktionen werden bei `plugins_loaded` mit Priorität 10 definiert. Prüfe bei Priorität 11 oder später auf sie; früher gibt `function_exists()` false zurück, und es sieht so aus, als wäre das Plugin nicht vorhanden.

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

In einer echten Integration steht der Aufruf dort, wo du den Betrag brauchst, nicht innerhalb des `plugins_loaded`-Callbacks; der Callback oben zeigt nur die Erkennung und die Priorität.

## Beträge, Kurse und Rundung

- `$amount` ist ein Float. WooCommerce-Preise sind Strings, wandle sie daher selbst mit `(float) $product->get_price()` um. Aus einer Datei, die `strict_types=1` deklariert, führt die Übergabe eines Strings zu einem `TypeError`.
- Übergib den Basisbetrag als Float mit höchstens 6 Dezimalstellen. So übergibt die Storefront einer Warenkorbposition ihren Basispreis, und das ist der Weg, den die Garantie des Plugins beschreibt.
- Ein negativer Betrag wird abgelehnt. Rechne seinen Betrag ohne Vorzeichen um und setze das Vorzeichen selbst wieder hinzu, so wie es das Plugin bei Aufschlägen macht.
- Der Kurs ist eine Information. `mhmcs_convert()` ist nicht immer `amount × mhmcs_get_rate()`, weil zusätzlich die Rundungsregel der Währung angewendet wird. Verwende `mhmcs_convert()` für einen Betrag.
- Innerhalb einer Anfrage kann eine Wechselkurs-Synchronisierung den Kurs zwischen zwei Aufrufen ändern. Wenn mehrere Beträge zueinander passen müssen, führe die Aufrufe direkt nacheinander aus.

## Umrechnungs-API oder der `mhmcs_should_convert`-Filter?

Sie beantworten unterschiedliche Fragen. `mhmcs_can_convert( 'EUR' )` fragt „Kann dieser Shop überhaupt in EUR verkaufen?“, was nur von der Währungsliste und ihren Kursen abhängt. Der `mhmcs_should_convert`-Filter fragt „Sollen die Preise dieser Anfrage umgerechnet werden?“, was von der Anfrage abhängt (Admin, REST, Cache-Modus). Die API ignoriert das Cookie des Besuchers und den Kontext der Anfrage; sie antwortet immer für den Shop.

## Einschränkungen

- Multisite: Ein Aufruf der API nach `switch_to_blog()` wird nicht unterstützt. Das Plugin lädt die Währungsliste einmal pro Anfrage und beschreibt daher weiterhin die Website, auf der die Anfrage begonnen hat.
- Wenn die Basiswährung des Shops in WooCommerce geändert wird, folgt die API der aktuellen Regel der Storefront für die neue Basis. Seit 2.4.1 ist eine Währung, deren Kurs noch auf der früheren Basis beruht, nicht verfügbar (`stale_base`), bis ihr Kurs gegenüber der neuen Basis synchronisiert oder bestätigt wurde; siehe [Wenn sich die Basiswährung deines Shops ändert](/docs/managing-currencies#base-currency-change).
- Die Basis ist die Option `woocommerce_currency`, gelesen mit `get_option()`, sodass ein `option_woocommerce_currency`-Filter greift. `get_woocommerce_currency()` ist die gerade angezeigte Währung, die auf einer cachebaren Seite die Basis ist, selbst wenn der Besucher eine andere Währung gewählt hat.

## Der `mhmcs_use_fixed_price`-Filter

Ein [Festpreis pro Produkt](/docs/fixed-prices) ersetzt den umgerechneten Preis. Ein Plugin, das den Preis für jede Warenkorbposition selbst festlegt, etwa ein Buchungsprodukt, dessen Betrag sich je Buchung unterscheidet, kann ein Produkt davon ausnehmen, sodass stattdessen sein Basispreis zum Wechselkurs umgerechnet wird:

```php
add_filter( 'mhmcs_use_fixed_price', function ( $use, $product_id, $currency, $price ) {
    return my_plugin_owns_product( $product_id ) ? false : $use;
}, 10, 4 );
```

Argumente: `bool $use` (Standard `true`), `int $product_id` (Produkt oder Variante), `string $currency` (die Währung, für die bepreist wird) und `float $price` (der Festpreis, der verwendet würde). Nur ein striktes `false` nimmt das Produkt aus. Der Filter wird nur abgefragt, wenn ein Festpreis existiert, und er gilt überall, wo das Plugin einen Festpreis liest: Shop-Preise, Varianten, die `wc/v3`-REST-API und das Produkt-Widget.

Halte die Antwort für ein Produkt stabil: WooCommerce cacht die Preisspanne eines variablen Produkts pro Währung, und eine geänderte Antwort wird dort erst sichtbar, wenn dieser Cache neu aufgebaut wurde. Rufe `$product->get_price()` nicht aus deinem Callback auf, da dadurch dieser Filter erneut ausgeführt wird.
