---
slug: currency-switcher-v2.5.0-release
title: "Currency Switcher 2.5.0 – genauere kleine Kurse und fünf neue Sprachen"
authors: [maxhandmade]
tags: [release, currency-switcher]
date: 2027-01-02T12:00
---

2.5.0 macht kleine Wechselkurse genauer, zeigt, was ein fester Aufschlag wirklich bewirkt, und bringt fünf Sprachen mit. Auch die Mindestversionen steigen, lies deshalb zuerst den nächsten Abschnitt.

{/* truncate */}

## Vor dem Update

2.5.0 benötigt **WordPress 7.0, WooCommerce 11.1 und PHP 8.2** oder neuer.

- **Bei einer älteren WordPress- oder PHP-Version** installiert WordPress das Update nicht. Deine aktuelle Version läuft weiter.
- **Bei einer älteren WooCommerce-Version** aktualisiere zuerst WooCommerce und dann dieses Plugin.

## Kleine Kurse sind genauer

Wenn dein Shop eine schwache Basiswährung hat, sind seine Kurse kleine Zahlen, und die Kursquelle liefert dafür nur etwa drei Stellen. Mit der türkischen Lira als Basis kam eine Lira als 0,0193 US-Dollar zurück statt als 0,01933. Das Plugin ruft jetzt zusätzlich die US-Dollar-Tabelle ab und berechnet daraus die fehlenden Stellen. Du musst nichts einstellen, die nächste Synchronisierung erledigt das. Siehe [Währungen verwalten](/docs/managing-currencies).

## Sieh, was ein fester Aufschlag bewirkt

Ein fester Aufschlag wird zum Wechselkurs addiert, nicht zum Preis. Bei einem kleinen Kurs macht das viel aus: Ein Aufschlag von 1 bei einem Kurs von 0,0193 lässt die Preise auf etwa das 53-Fache steigen. **Währungen verwalten** zeigt jetzt die Summe unter dem Aufschlag an und warnt dich, wenn die Preise stark steigen. Die Berechnung selbst hat sich nicht geändert.

## Fünf weitere Sprachen

Das Plugin gibt es jetzt auch auf Französisch, Italienisch, brasilianischem Portugiesisch, Niederländisch und Polnisch. Das sind maschinelle Übersetzungen, die noch niemand mit dieser Muttersprache geprüft hat. Korrekturen kannst du auf [translate.wordpress.org](https://translate.wordpress.org/projects/wp-plugins/mhm-currency-switcher/) vorschlagen.

## Fehlerbehebungen

- Nach einem Wechsel der Basiswährung konnte ein Produkt mit Varianten weiterhin seine alte Preisspanne anzeigen. Im Warenkorb wurde immer der richtige Preis berechnet.
- Im Menü von Storefront konnte sich die Währungsliste außerhalb des Bildschirms öffnen.
- Im Menü von Astra war die Währungsliste um ein Mehrfaches zu hoch.
- Auf dem Smartphone lag der letzte Einstellungs-Tab außerhalb des Bildschirms.

[2.5.0 auf GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.5.0)
