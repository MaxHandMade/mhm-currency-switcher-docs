---
slug: currency-switcher-v2.4.0-release
title: "Currency Switcher 2.4.0 – eine Umrechnungs-API für andere Plugins"
authors: [maxhandmade]
tags: [release, currency-switcher]
date: 2026-12-05T12:00
---

2.4.0 ermöglicht es anderen Plugins, Beträge mit den eigenen Kursen deines Shops umzurechnen, und erlaubt ihnen, ein Produkt von seinem Festpreis auszunehmen. Wird eine bestehende Bestellung bezahlt, bleibt jetzt die Währung erhalten, in der die Bestellung aufgegeben wurde. Du musst nichts konfigurieren.

{/* truncate */}

## Eine Umrechnungs-API für andere Plugins

Ein Plugin, das eigene Beträge anzeigt oder berechnet, etwa ein Buchungs- oder Vermietungs-Plugin, kann diese jetzt mit vier Funktionen umrechnen: `mhmcs_convert()`, `mhmcs_can_convert()`, `mhmcs_get_rate()` und `mhmcs_get_decimals()`. `mhmcs_convert()` verwendet denselben Kurs, denselben Aufschlag und dieselbe Rundungsregel, die dein Shop auf eine Warenkorbposition anwendet, sodass der Betrag, den ein anderes Plugin anzeigt, mit dem übereinstimmt, was der Warenkorb berechnet. Eine Währung, in der nicht verkauft werden kann, wird mit einer Begründung abgelehnt, statt eine falsche Zahl zu liefern. Die Details findest du auf der neuen Seite [Für Entwickler](/docs/developers).

## Ein anderes Plugin kann ein Produkt von seinem Festpreis ausnehmen

Ein [produktbezogener Festpreis](/docs/fixed-prices) ersetzt den umgerechneten Preis. Das ist für ein gewöhnliches Produkt richtig, aber nicht für ein Produkt, dessen Betrag ein anderes Plugin für jede Warenkorbposition festlegt, etwa eine Buchung, deren Preis sich von Buchung zu Buchung unterscheidet. Mit dem neuen Filter `mhmcs_use_fixed_price` kann dieses Plugin sagen: „Rechne den Preis dieses Produkts stattdessen zum Wechselkurs um.“ Es ändert sich nichts, solange kein Plugin den Filter verwendet.

## Beim Bezahlen einer bestehenden Bestellung bleibt ihre Währung erhalten

Wenn eine bereits bestehende Bestellung über die Block-Kasse bezahlt wurde, zum Beispiel über einen Zahlungslink, der auf einem anderen Gerät geöffnet wurde, oder bei einer Bestellung, die ein anderes Plugin in einer festgelegten Währung erstellt hat, hat das Plugin bisher die Währung des bezahlenden Besuchers darin gespeichert. Die gespeicherte Währung und der Kurs der Bestellung konnten dann von ihren Summen abweichen. Die Bestellung behält jetzt die Währung, in der sie aufgegeben wurde. Die normale Kasse bleibt unverändert.

## Außerdem in diesem Release

Der Tab „Über“ listet jetzt alle vier Sprachen auf, in denen diese Dokumentation verfasst ist: Englisch, Türkisch, Deutsch und Spanisch.

[2.4.0 auf GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.4.0)
