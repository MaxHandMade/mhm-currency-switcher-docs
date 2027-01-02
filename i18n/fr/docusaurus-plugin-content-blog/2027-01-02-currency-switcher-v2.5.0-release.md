---
slug: currency-switcher-v2.5.0-release
title: "Currency Switcher 2.5.0 — des petits taux plus précis et cinq nouvelles langues"
authors: [maxhandmade]
tags: [release, currency-switcher]
date: 2027-01-02T12:00
---

La version 2.5.0 rend les petits taux de change plus précis, montre ce que fait réellement une majoration fixe et ajoute cinq langues. Les versions minimales augmentent aussi : lisez d’abord la section suivante.

{/* truncate */}

## Avant la mise à jour

La version 2.5.0 nécessite **WordPress 7.0, WooCommerce 11.1 et PHP 8.2** ou une version ultérieure.

- **Avec une version plus ancienne de WordPress ou de PHP,** WordPress n’installe pas la mise à jour. Votre version actuelle continue de fonctionner.
- **Avec une version plus ancienne de WooCommerce,** mettez d’abord à jour WooCommerce, puis cette extension.

## Les petits taux sont plus précis

Si la devise de base de votre boutique est faible, ses taux sont de petits nombres, et la source n’en donne qu’environ trois chiffres. Avec la livre turque comme base, la source indiquait 0,0193 dollar américain pour une livre, au lieu de 0,01933. L’extension demande désormais aussi la table en dollars et en déduit les chiffres manquants. Vous n’avez rien à régler ; la prochaine synchronisation s’en charge. Consultez [Gérer les devises](/docs/managing-currencies).

## Voyez ce que fait une majoration fixe

Une majoration fixe s’ajoute au taux de change, pas au prix. Sur un petit taux, l’écart est grand : une majoration de 1 sur un taux de 0,0193 multiplie les prix par environ 53. **Gérer les devises** affiche désormais la somme sous la majoration et vous avertit lorsque les prix augmentent fortement. Le calcul lui-même n’a pas changé.

## Cinq langues de plus

L’extension est désormais aussi disponible en français, en italien, en portugais du Brésil, en néerlandais et en polonais. Ce sont des traductions automatiques qu’aucune personne de langue maternelle n’a encore relues. Vous pouvez proposer des corrections sur [translate.wordpress.org](https://translate.wordpress.org/projects/wp-plugins/mhm-currency-switcher/).

## Corrections

- Après un changement de devise de base, un produit avec des variations pouvait continuer d’afficher son ancienne fourchette de prix. Le panier a toujours facturé le bon prix.
- Dans le menu de Storefront, la liste des devises pouvait s’ouvrir en dehors de l’écran.
- Dans le menu d’Astra, la liste des devises était plusieurs fois trop haute.
- Sur un téléphone, le dernier onglet des réglages se trouvait en dehors de l’écran.

[La version 2.5.0 sur GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.5.0)
