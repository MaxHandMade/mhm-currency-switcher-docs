---
sidebar_position: 11
title: "Personnaliser avec CSS"
---

# Personnaliser avec CSS

Ajoutez vos surcharges dans **Apparence > Personnaliser > CSS additionnel**, ou dans la feuille de style de votre thème. Le moyen le plus rapide de trouver ce dont vous avez besoin est d’inspecter le sélecteur dans les outils de développement de votre navigateur — les classes ci-dessous sont celles qui apparaissent réellement dans le balisage généré par l’extension, rien ici ne repose donc sur des suppositions.

*Renommées dans la version 2.1.0.* Toutes les classes de cette page portaient auparavant le préfixe `mhm-cs-` et portent désormais `mhmcs-`. Aucun alias n’est conservé pour les anciens noms : le CSS ou le JavaScript personnalisé écrit avec les anciennes graphies cesse donc de correspondre dès la mise à jour — remplacez vos sélecteurs par les noms ci-dessous.

## Modifications courantes

**Changer la couleur du bouton du sélecteur de devise :**

```css
.mhmcs-selected {
    background-color: #1a1a2e;
    color: #ffffff;
    border-color: #16213e;
}
```

**Élargir la liste déroulante :**

```css
.mhmcs-switcher .mhmcs-dropdown {
    min-width: 200px;
}
```

Les règles de positionnement de la liste déroulante utilisent `!important` (pour résister aux conflits avec le thème) ; pour surcharger la position ou la visibilité, il faut donc généralement un sélecteur au moins aussi spécifique que celui ci-dessus plutôt qu’un simple `.mhmcs-dropdown`.

**Aligner le sélecteur de devise dans un menu de navigation :**

```css
.menu-item.mhmcs-menu-item .mhmcs-dropdown {
    left: auto;
    right: 0;
    min-width: 160px;
}
```

**Redimensionner le widget de prix du produit :**

```css
.mhmcs-product-prices {
    font-size: 16px;
    color: #333;
}
```

En dessous de 480 px, le widget s’empile déjà verticalement et masque ses séparateurs de lui-même — aucun travail supplémentaire n’est nécessaire pour ce point de rupture.

## Référence des classes

| Zone | Classes |
|---|---|
| Conteneur / taille du sélecteur | `.mhmcs-switcher`, `.mhmcs-size--small`, `.mhmcs-size--medium`, `.mhmcs-size--large` |
| Bouton / liste déroulante du sélecteur | `.mhmcs-selected`, `.mhmcs-arrow`, `.mhmcs-label`, `.mhmcs-flag`, `.mhmcs-dropdown`, `.mhmcs-dropdown.mhmcs-open`, `.mhmcs-option`, `.mhmcs-active` |
| Élément de menu de navigation | `.menu-item.mhmcs-menu-item` |
| Widget de prix du produit | `.mhmcs-product-prices`, `.mhmcs-product-price`, `.mhmcs-separator`, `.mhmcs-amount` |

Ce sont toutes des classes de l’interface publique. Les classes de prix des variations, telles que `mhmcs-variation-prices`, ne figurent pas sur cette page : elles appartiennent au panneau de tarification des variations réservé à l’administration, qui n’apparaît que sur l’écran Produits de WooCommerce.
