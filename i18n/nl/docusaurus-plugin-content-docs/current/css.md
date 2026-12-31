---
sidebar_position: 11
title: "Aanpassen met CSS"
---

# Aanpassen met CSS

Voeg je aanpassingen toe via **Weergave > Customizer > Extra CSS** of in de stylesheet van je thema. De snelste manier om te vinden wat je nodig hebt, is de valutawisselaar te inspecteren met de ontwikkelaarstools van je browser — de onderstaande classes zijn precies de classes die in de markup van de plugin voorkomen, dus hier berust niets op giswerk.

*Hernoemd in 2.1.0.* Elke class op deze pagina had vroeger het voorvoegsel `mhm-cs-` en heeft nu het voorvoegsel `mhmcs-`. Er blijft geen alias voor de oude namen bestaan, dus eigen CSS of JavaScript die op de oude schrijfwijzen is gebaseerd, werkt na de update niet meer — pas je selectors aan naar de onderstaande namen.

## Veelvoorkomende aanpassingen

**De knop van de valutawisselaar een andere kleur geven:**

```css
.mhmcs-selected {
    background-color: #1a1a2e;
    color: #ffffff;
    border-color: #16213e;
}
```

**Het dropdownmenu breder maken:**

```css
.mhmcs-switcher .mhmcs-dropdown {
    min-width: 200px;
}
```

De positioneringsregels van het dropdownmenu gebruiken `!important` (om conflicten met thema's te doorstaan), dus om de positie of zichtbaarheid te overschrijven heb je meestal een selector nodig die minstens zo specifiek is als de bovenstaande, in plaats van alleen `.mhmcs-dropdown`.

**De valutawisselaar uitlijnen in een navigatiemenu:**

```css
.menu-item.mhmcs-menu-item .mhmcs-dropdown {
    left: auto;
    right: 0;
    min-width: 160px;
}
```

**De grootte van de productprijswidget aanpassen:**

```css
.mhmcs-product-prices {
    font-size: 16px;
    color: #333;
}
```

Onder 480px plaatst de widget de onderdelen al vanzelf onder elkaar en verbergt hij zijn scheidingstekens — voor dat breekpunt hoef je niets extra's te doen.

## Overzicht van classes

| Onderdeel | Classes |
|---|---|
| Container / grootte van de valutawisselaar | `.mhmcs-switcher`, `.mhmcs-size--small`, `.mhmcs-size--medium`, `.mhmcs-size--large` |
| Knop / dropdownmenu van de valutawisselaar | `.mhmcs-selected`, `.mhmcs-arrow`, `.mhmcs-label`, `.mhmcs-flag`, `.mhmcs-dropdown`, `.mhmcs-dropdown.mhmcs-open`, `.mhmcs-option`, `.mhmcs-active` |
| Item in navigatiemenu | `.menu-item.mhmcs-menu-item` |
| Productprijswidget | `.mhmcs-product-prices`, `.mhmcs-product-price`, `.mhmcs-separator`, `.mhmcs-amount` |

Dit zijn allemaal front-end classes. Classes voor variatieprijzen, zoals `mhmcs-variation-prices`, staan niet op deze pagina: ze horen bij het paneel voor variatieprijzen dat alleen in de beheeromgeving bestaat en uitsluitend op het WooCommerce-scherm Producten verschijnt.
