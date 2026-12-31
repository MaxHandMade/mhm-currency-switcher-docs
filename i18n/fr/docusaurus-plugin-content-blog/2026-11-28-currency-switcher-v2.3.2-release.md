---
slug: currency-switcher-v2.3.2-release
title: "Currency Switcher 2.3.2 — des en-têtes de colonnes plus soignés, testé avec WooCommerce 11.3"
authors: [maxhandmade]
tags: [release, currency-switcher]
date: 2026-11-28T12:00
---

2.3.2 est une petite version de maintenance. Les en-têtes de colonnes trop longs de l’onglet Gérer les devises se coupent désormais entre les syllabes, et l’extension est testée avec WooCommerce 11.3. Il n’y a rien à configurer.

{/* truncate */}

## Les en-têtes de colonnes se coupent entre les syllabes

Lorsqu’un en-tête de colonne de l’onglet **Gérer les devises** est trop long pour sa colonne, il passe sur une deuxième ligne. Jusqu’à présent, il se coupait à la lettre qui atteignait le bord : par exemple, l’allemand « Reihenfolge » (Ordre) était coupé en « Reihenf / olge ». Il se coupe désormais entre les syllabes et ajoute un trait d’union : « Reihen- / folge ». Les en-têtes en anglais et en turc tiennent sur une seule ligne, comme auparavant.

## Testé avec WooCommerce 11.3

Les tests automatisés ont été exécutés avec WooCommerce 11.3.1 sur WordPress 7.1.5, avec et sans HPOS, et ont réussi. L’en-tête « WC tested up to » de l’extension indique désormais 11.3.

[2.3.2 sur GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.3.2)
