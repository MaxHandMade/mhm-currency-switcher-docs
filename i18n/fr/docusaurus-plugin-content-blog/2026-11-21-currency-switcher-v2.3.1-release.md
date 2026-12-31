---
slug: currency-switcher-v2.3.1-release
title: "Currency Switcher 2.3.1 — allemand et espagnol, et des traductions qui atteignent chaque écran"
authors: [maxhandmade]
tags: [release, currency-switcher]
date: 2026-11-21T09:40
---

2.3.1 ajoute les traductions allemande et espagnole et modifie la traduction utilisée par l’extension lorsqu’il en existe plusieurs. Rien d’autre ne change, et il n’y a rien à configurer.

{/* truncate */}

## Allemand et espagnol

L’extension est désormais disponible en anglais, en turc, en allemand et en espagnol. Sur un site en allemand ou en espagnol, l’écran des réglages, les libellés de menu, les notifications d’administration et le sélecteur de devise s’affichent dans cette langue. Consultez [Langues](/docs/installation#languages).

## Les traductions de WordPress.org atteignent l’écran des réglages

Les traductions réalisées sur [translate.wordpress.org](https://translate.wordpress.org/projects/wp-plugins/mhm-currency-switcher/) sont livrées sous forme de paquet de langue. Jusqu’à présent, l’écran des réglages ignorait ce paquet pour les langues fournies avec l’extension et affichait toujours la traduction propre à l’extension ; une correction apportée sur translate.wordpress.org ne l’atteignait donc jamais. Le paquet de langue est désormais prioritaire sur tous les écrans.

## Le texte manquant utilise la traduction de l’extension

Un paquet de langue peut être en retard sur une nouvelle version : le texte ajouté dans cette version s’affiche en anglais jusqu’à ce que les traducteurs le rattrapent. Désormais, ce texte utilise à la place la traduction propre à l’extension, et le paquet de langue reste prioritaire partout où il contient le texte.

## WordPress 6.6 et 6.7

Sur WordPress 6.6 et 6.7, les libellés de menu, les notifications d’administration et le sélecteur de devise restaient en anglais, même lorsque l’extension contenait une traduction pour votre langue. Ils sont désormais traduits là aussi, de sorte que l’extension s’affiche de la même façon sur toutes les versions prises en charge.

[2.3.1 sur GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.3.1)
