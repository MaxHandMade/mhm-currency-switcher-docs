---
slug: currency-switcher-v2.4.1-release
title: "Currency Switcher 2.4.1 – keine falschen Preise nach einem Wechsel der Basiswährung"
authors: [maxhandmade]
tags: [release, currency-switcher]
date: 2026-12-17T12:00
---

2.4.1 schützt deine Preise, wenn sich die Basiswährung des Shops ändert: Eine Währung, deren Kurs noch zur alten Basis gehört, wird ausgeblendet, bis dieser Kurs aktualisiert ist. Das Plugin ist außerdem mit WordPress 7.2 getestet.

{/* truncate */}

## Eine Währung mit veraltetem Kurs wird ausgeblendet statt mit falschem Preis angezeigt

Jeder Wechselkurs beruht auf der Basiswährung deines Shops. Hast du die Basiswährung in WooCommerce geändert, blieben die alten Kurse bisher in Gebrauch, bis sie aktualisiert wurden, und die umgerechneten Preise waren so lange falsch. Jetzt merkt sich jeder Kurs seine Basis. Ändert sich die Basis, blendet das Plugin jede Währung aus, deren Kurs zur alten gehört, und Besucher sehen die Preise in der neuen Basiswährung. Vorhandene Bestellungen sind nicht betroffen.

Automatische Kurse kommen durch eine Synchronisierung zurück, die kurz nach der Änderung von selbst läuft, oder sofort, wenn du auf **Kurse jetzt synchronisieren** klickst. Manuelle Kurse kommen zurück, sobald du den neuen Kurs eingibst oder mit einem Klick bestätigst, dass die Zahl bereits stimmt. Ein Hinweis im Adminbereich und der Tab **Währungen verwalten** zeigen, was noch aussteht. Die Schritte findest du unter [Wenn sich die Basiswährung deines Shops ändert](/docs/managing-currencies#base-currency-change).

## Vor dem Update

- **Wenn du die Basiswährung früher geändert hast und seitdem keine Synchronisierung gelaufen ist,** werden deine Währungen mit automatischem Kurs direkt nach dem Update ausgeblendet. Ihre Preise waren bereits falsch. Klicke auf **Kurse jetzt synchronisieren**, um sie zurückzuholen.
- **Wenn du sie unter 2.4.0 geändert hast und seitdem eine Synchronisierung gelaufen ist,** prüfe deine manuellen Kurse selbst. Das Plugin kann nicht erkennen, dass sie gegenüber der alten Basis eingegeben wurden. Siehe [Bekannte Einschränkungen](/docs/known-limits#manual-rates-before-241).

Wenn du deine Basiswährung nie geändert hast, sieht nichts anders aus.

## Für Entwickler

Die [Umrechnungs-API](/docs/developers) meldet eine solche Währung mit dem neuen Grund `stale_base` als nicht verfügbar. Wenn dein Plugin einen unbekannten Grund bereits als „nicht umrechenbar“ behandelt, musst du nichts ändern.

[2.4.1 auf GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.4.1)
