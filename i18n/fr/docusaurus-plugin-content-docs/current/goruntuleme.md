---
sidebar_position: 4
title: "Options d’affichage"
slug: /display-options
---

# Options d’affichage

**WooCommerce > MHM Currency > Options d’affichage**

## Apparence du sélecteur

| Réglage | Ce qu’il fait | Par défaut |
|---|---|---|
| **Afficher l’icône du drapeau** | Affiche le drapeau d’un pays à côté de la devise | Activé |
| **Afficher le nom de la devise** | Affiche le nom complet (par ex. « Dollar américain ») | **Désactivé** |
| **Afficher le symbole de la devise** | Affiche le symbole (par ex. « $ », « € ») | Activé |
| **Afficher le code de la devise** | Affiche le code ISO (par ex. « USD », « EUR ») | Activé |

Le libellé est construit à partir des éléments activés, dans cet ordre : symbole → code → nom. Si vous désactivez les quatre, le libellé ne reste pas vide : le code de la devise est affiché par défaut.

## Taille du sélecteur

| Taille | Taille de police |
|---|---|
| Petite | 12px |
| Moyenne (par défaut) | 14px |
| Grande | 16px |

## Utilisation au clavier

Le sélecteur peut être utilisé sans souris. Atteignez-le avec la touche Tab, puis appuyez sur **Entrée**, **Espace**, **↓** ou **↑** pour ouvrir la liste sur la devise actuelle. **↑ ↓ Début Fin** permettent de parcourir la liste, **Entrée** ou **Espace** sélectionne une devise, et **Échap** ferme la liste sans rien modifier. Le focus clavier est mis en évidence par un contour, y compris lorsque le sélecteur se trouve dans un menu de navigation.

## Widget de prix du produit

Un bandeau sous le prix principal des pages produit, qui affiche le prix converti dans plusieurs devises à la fois.

| Réglage | Ce qu’il fait |
|---|---|
| **Activer le widget de prix du produit** | Active ou désactive le widget |
| **Devises à afficher** | Choisissez jusqu’à 5 devises |
| **Afficher les drapeaux dans le widget** | Affiche un drapeau à côté de chaque prix |

Une fois activé, il apparaît automatiquement dans le récapitulatif du prix du produit : vous n’avez pas besoin d’ajouter de code court pour cela. Il reste masqué si aucune devise n’est sélectionnée. Il est également masqué chaque fois que le prix du produit lui-même l’est : si un thème ou une extension masque les prix (mode catalogue ou maintenance, « connectez-vous pour voir les prix »), les prix convertis le sont aussi. Une extension qui se contente d’ajouter un élément au prix, comme un suffixe « TVA incluse », ne le masque pas.

**Exemple :**

```
Product price: $500.00

€459.20 | £395.10 | ¥75,300
```

Un aperçu en bas de l’onglet reflète vos réglages actuels ; il s’agit d’une représentation simplifiée et l’apparence réelle dépend de votre thème.

## Changement de devise sans rechargement de la page

Lorsque le mode de compatibilité avec le cache est activé (c’est le cas par défaut — voir [Réglages avancés](/docs/advanced-settings)) et qu’un visiteur choisit une autre devise sur n’importe quelle page autre que le panier, la validation de commande ou la page du compte, la page ne se recharge pas : l’extension écrit le cookie, convertit les prix visibles sur place et actualise le mini-panier. Sur le panier, la validation de commande ou la page du compte, sur une page où un thème ou une extension définit la constante de panier de WooCommerce (voir la [FAQ](/docs/faq)), pour un visiteur connecté, ou lorsque la compatibilité avec le cache est désactivée, la page se recharge comme auparavant.

La FAQ complète se trouve sur la page [FAQ](/docs/faq) ; la liste complète des limites connues se trouve
sur la page [Limites connues](/docs/known-limits).
