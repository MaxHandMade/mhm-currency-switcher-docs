---
slug: currency-switcher-v2.4.0-release
title: "Currency Switcher 2.4.0 — une API de conversion pour les autres extensions"
authors: [maxhandmade]
tags: [release, currency-switcher]
date: 2026-12-05T12:00
---

La version 2.4.0 permet aux autres extensions de convertir des montants avec les taux de votre boutique, et de soustraire un produit à son prix fixe. Le paiement d’une commande existante conserve désormais la devise dans laquelle la commande a été passée. Il n’y a rien à configurer.

{/* truncate */}

## Une API de conversion pour les autres extensions

Une extension qui affiche ou facture ses propres montants, comme une extension de réservation ou de location, peut désormais les convertir avec quatre fonctions : `mhmcs_convert()`, `mhmcs_can_convert()`, `mhmcs_get_rate()` et `mhmcs_get_decimals()`. `mhmcs_convert()` utilise le même taux, la même majoration et la même règle d’arrondi que ceux que votre boutique applique à une ligne du panier, de sorte que le montant affiché par une autre extension correspond à ce que facture le panier. Une devise dans laquelle il est impossible de vendre est refusée avec un motif, au lieu de produire un montant erroné. Les détails figurent sur la nouvelle page [Pour les développeurs](/docs/developers).

## Une autre extension peut soustraire un produit à son prix fixe

Un [prix fixe par produit](/docs/fixed-prices) remplace le prix converti. C’est le bon comportement pour un produit ordinaire, mais pas pour un produit dont le montant est défini par une autre extension sur chaque ligne du panier, comme une réservation dont le prix varie d’une réservation à l’autre. Le nouveau filtre `mhmcs_use_fixed_price` permet à cette extension d’indiquer « convertir plutôt le prix de ce produit au taux de change ». Rien ne change tant qu’aucune extension n’utilise ce filtre.

## Le paiement d’une commande existante conserve sa devise

Lorsqu’une commande existante était payée via la validation de commande en blocs, par exemple depuis un lien de paiement ouvert sur un autre appareil ou pour une commande créée par une autre extension dans une devise définie, l’extension y enregistrait la devise du visiteur qui payait. La devise et le taux enregistrés pour la commande pouvaient alors ne pas concorder avec ses totaux. La commande conserve désormais la devise dans laquelle elle a été passée. La validation de commande ordinaire reste inchangée.

## Également dans cette version

L’onglet À propos répertorie désormais les quatre langues dans lesquelles cette documentation est rédigée : anglais, turc, allemand et espagnol.

[La version 2.4.0 sur GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.4.0)
