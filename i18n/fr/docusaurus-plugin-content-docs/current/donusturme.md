---
sidebar_position: 10
title: "Conversion des devises"
slug: /currency-conversion
---

# Conversion des devises

## La formule

```
Converted price = Base price × Effective rate   → rounding (if set)
```

Le taux effectif intègre le type de majoration défini pour la devise, quel qu’il soit :

| Type de majoration | Formule |
|---|---|
| Aucune | Taux effectif = Taux brut |
| Pourcentage | Taux effectif = Taux brut × (1 + Majoration / 100) |
| Fixe | Taux effectif = Taux brut + Majoration fixe |

**Exemple** — devise de base TRY, prix du produit 500 :

| Devise | Taux brut | Majoration | Taux effectif | Prix converti |
|---|---|---|---|---|
| EUR | 0.0267 | 2.5% | 0.0274 | €13.68 |
| USD | 0.0293 | Aucune | 0.0293 | $14.65 |
| GBP | 0.0230 | 0.002 fixe | 0.0250 | £12.50 |

Si le taux d’une devise est égal à 0, ou si la devise est introuvable, le prix n’est pas converti plutôt que d’être affiché à zéro.

L’arrondi (au plus proche / supérieur / inférieur, selon un pas et un montant à soustraire facultatif — voir [Gérer les devises](/docs/managing-currencies)) s’applique **après** le taux et la majoration. Il ne se limite pas aux prix des produits : depuis la version 1.1.0, il s’applique également aux frais d’expédition et aux frais du panier, ainsi qu’aux codes promo à montant fixe.

## Ce qui est converti

| Champ | Comportement |
|---|---|
| Prix du produit (normal et promo) | Converti, arrondi |
| Prix des variations et fourchettes de prix | Converti, arrondi |
| Totaux du panier et de la commande | Calculés à partir des lignes déjà converties |
| Frais du panier | Convertis, arrondis |
| Frais d’expédition | Convertis, arrondis |
| Taxe d’expédition | Convertie, **non arrondie** — elle suit les frais d’expédition |
| Codes promo à montant fixe | Convertis, arrondis |
| Dépense minimale/maximale des codes promo | Convertie, **non arrondie** |

Les codes promo en pourcentage ne sont pas modifiés : une remise de 10 % reste de 10 %, quelle que soit la devise.

Les deux lignes « non arrondie » sont délibérées, et non des oublis : ni une ligne de taxe d’expédition ni un seuil de dépense d’un code promo ne constituent un montant que le client paie directement. Les arrondir reviendrait donc à modifier une règle (un calcul de taxe, un seuil fixé par le marchand) plutôt qu’à rendre un prix plus lisible à l’écran.

## Commandes

La devise, le taux et la devise de base actifs au moment de la validation de la commande sont enregistrés dans la commande. Les écrans d’administration des commandes et les e-mails de commande affichent toujours le montant réellement payé par le client, dans la devise dans laquelle il l’a payé — et les commandes passées avant l’installation de l’extension, ou avant une modification de prix donnée, ne sont jamais réécrites rétroactivement.
