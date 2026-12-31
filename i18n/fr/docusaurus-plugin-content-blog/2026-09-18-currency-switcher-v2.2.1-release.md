---
slug: currency-switcher-v2.2.1-release
title: "Currency Switcher 2.2.1 — le turc intégré à l’extension et des avertissements de cache qui restent en place"
authors: [maxhandmade]
tags: [release, currency-switcher, translation, cache]
date: 2026-09-18T20:07
---

 La version 2.2.1 corrige deux problèmes visibles. Sur un site en turc, l’extension s’affichait en anglais, et les deux avertissements de compatibilité avec le cache disparaissaient puis réapparaissaient sans cesse. Les deux problèmes sont corrigés, et vous n’avez rien à faire après la mise à jour.

{/* truncate */}

## La traduction turque est fournie avec l’extension

Une fois installée depuis WordPress.org, l’extension s’affichait en anglais sur un site en turc : le paquet de la version ne contenait pas les fichiers de traduction compilés, et aucun paquet de langue WordPress.org n’existait pour les remplacer. Ils sont de nouveau inclus dans le paquet. Sous WordPress 6.8 et versions ultérieures, toute l’extension est en turc. Sous 6.6 et 6.7, l’écran des réglages est en turc, mais les textes provenant du code PHP de l’extension, comme le libellé du menu, restent en anglais — voir [Limites connues](/docs/known-limits). D’autres langues peuvent être ajoutées sur [translate.wordpress.org](https://translate.wordpress.org/projects/wp-plugins/mhm-currency-switcher/).

## Les avertissements de cache n’apparaissent et ne disparaissent plus sans cesse

Les deux avertissements de compatibilité avec le cache disparaissaient auparavant, en même temps que la mise en sourdine de chaque administrateur, dès qu’une page ne permettait pas d’observer le problème — un client ouvrant le panier, ou vous-même parcourant la boutique en étant connecté — et l’affichage de page suivant les faisait revenir. Chaque vérification aboutit désormais à l’une de trois réponses : le problème est présent, la page est saine, ou cette page ne permet pas de le déterminer. Un avertissement continue d’indiquer la première page sur laquelle le problème a été constaté, et ne disparaît que lorsque cette même page s’affiche sans le problème, lorsque cette page n’existe plus, ou lorsque vous enregistrez la compatibilité avec le cache désactivée. **Ignorer jusqu’au prochain changement** est désormais respecté, et les deux avertissements indiquent quand ils disparaîtront. Le fonctionnement de chaque avertissement est décrit dans la [FAQ](/docs/faq).

[2.2.1 sur GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.2.1)
