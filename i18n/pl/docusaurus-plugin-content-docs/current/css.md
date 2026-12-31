---
sidebar_position: 11
title: "Dostosowywanie za pomocą CSS"
---

# Dostosowywanie za pomocą CSS

Dodaj swoje nadpisania w **Wygląd > Dostosuj > Dodatkowy CSS** albo w arkuszu stylów motywu. Najszybszy sposób, by znaleźć to, czego potrzebujesz, to zbadanie przełącznika walut w narzędziach deweloperskich przeglądarki — poniższe klasy to te, które faktycznie pojawiają się w kodzie HTML generowanym przez wtyczkę, więc nic tutaj nie opiera się na zgadywaniu.

*Zmieniono nazwy w wersji 2.1.0.* Każda klasa na tej stronie miała wcześniej prefiks `mhm-cs-`, a teraz ma prefiks `mhmcs-`. Dla starych nazw nie zachowano aliasów, więc własny kod CSS lub JavaScript napisany pod stare nazwy przestanie działać po aktualizacji — zmień swoje selektory na poniższe nazwy.

## Typowe zmiany

**Zmień kolor przycisku przełącznika walut:**

```css
.mhmcs-selected {
    background-color: #1a1a2e;
    color: #ffffff;
    border-color: #16213e;
}
```

**Poszerz listę rozwijaną:**

```css
.mhmcs-switcher .mhmcs-dropdown {
    min-width: 200px;
}
```

Reguły pozycjonowania listy rozwijanej używają `!important` (aby uniknąć konfliktów z motywem), więc nadpisanie położenia lub widoczności zwykle wymaga selektora co najmniej tak szczegółowego jak powyższy, a nie samego `.mhmcs-dropdown`.

**Wyrównaj przełącznik walut w menu nawigacyjnym:**

```css
.menu-item.mhmcs-menu-item .mhmcs-dropdown {
    left: auto;
    right: 0;
    min-width: 160px;
}
```

**Zmień rozmiar widgetu ceny produktu:**

```css
.mhmcs-product-prices {
    font-size: 16px;
    color: #333;
}
```

Poniżej 480px widget sam układa elementy pionowo i ukrywa separatory — dla tego punktu przerwania nie musisz nic robić.

## Lista klas

| Obszar | Klasy |
|---|---|
| Kontener / rozmiar przełącznika walut | `.mhmcs-switcher`, `.mhmcs-size--small`, `.mhmcs-size--medium`, `.mhmcs-size--large` |
| Przycisk / lista rozwijana przełącznika walut | `.mhmcs-selected`, `.mhmcs-arrow`, `.mhmcs-label`, `.mhmcs-flag`, `.mhmcs-dropdown`, `.mhmcs-dropdown.mhmcs-open`, `.mhmcs-option`, `.mhmcs-active` |
| Element menu nawigacyjnego | `.menu-item.mhmcs-menu-item` |
| Widget ceny produktu | `.mhmcs-product-prices`, `.mhmcs-product-price`, `.mhmcs-separator`, `.mhmcs-amount` |

Wszystkie te klasy dotyczą frontu sklepu. Klasy cen wariantów, takie jak `mhmcs-variation-prices`, nie zostały uwzględnione na tej stronie: należą do panelu cen wariantów dostępnego tylko w panelu administracyjnym, który pojawia się wyłącznie na ekranie Produkty w WooCommerce.
