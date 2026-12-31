---
slug: currency-switcher-v2.3.0-release
title: "Currency Switcher 2.3.0 — un sélecteur utilisable au clavier et des prix convertis qui suivent le prix réel"
authors: [maxhandmade]
tags: [release, currency-switcher]
date: 2026-11-04T02:30
---

 La version 2.3.0 rend le sélecteur de devise utilisable au clavier, masque les prix convertis chaque fois que le prix propre d’un produit est masqué, et charge moins de ressources sur les pages qui n’ont pas besoin du sélecteur. Elle relève également la version minimale de WooCommerce à 9.1 ; vérifiez donc votre version de WooCommerce avant de mettre à jour.

{/* truncate */}

## WooCommerce 9.1 ou version ultérieure

L’extension indiquait auparavant prendre en charge WooCommerce 7.4, mais rien ne le vérifiait. La version minimale correspond désormais à la plus ancienne version de WooCommerce que les tests automatisés de l’extension installent réellement : **9.1**. Si votre boutique utilise WooCommerce 7.4 à 9.0, mettez d’abord WooCommerce à jour. La liste complète des prérequis figure sur la [page d’installation](/docs/installation).

## Le sélecteur fonctionne au clavier

Vous pouviez atteindre le sélecteur avec la touche Tab et l’ouvrir avec Entrée, mais aucune touche ne permettait de choisir une devise. Désormais, **Entrée**, **Espace**, **↓** ou **↑** ouvrent la liste sur la devise actuelle. **↑ ↓ Début Fin** permettent de la parcourir, **Entrée** ou **Espace** sélectionne une devise, et **Échap** ferme la liste sans rien modifier. Le focus clavier est mis en évidence par un contour, y compris lorsque le sélecteur se trouve dans un menu de navigation, où il était auparavant invisible. Ce fonctionnement est identique dans le code court, le widget Elementor et l’élément de menu. Consultez les [options d’affichage](/docs/display-options).

## Les prix convertis sont masqués lorsque le prix l’est

Si un thème ou une extension masquait le prix d’un produit (mode catalogue ou maintenance, « connectez-vous pour voir les prix »), le prix de WooCommerce disparaissait, mais les prix convertis restaient affichés en dessous. Le widget de prix du produit suit désormais le prix propre du produit. Lorsque le prix est masqué ou remplacé par un message, les prix convertis disparaissent également. Lorsqu’une extension se contente d’ajouter un élément au prix, comme une mention « TVA incluse », ils restent affichés.

## Moins de ressources chargées là où le sélecteur n’est pas utilisé

Lorsque les prix sont convertis sur votre serveur (compatibilité avec le cache désactivée, clients connectés, panier et validation de commande), le script du sélecteur n’est désormais chargé que sur les pages qui affichent un sélecteur. Lorsque c’est le navigateur qui convertit les prix (compatibilité avec le cache activée, ce qui est le réglage par défaut, pour les visiteurs non connectés, en dehors du panier et de la validation de commande), rien ne change.

[La version 2.3.0 sur GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.3.0)
