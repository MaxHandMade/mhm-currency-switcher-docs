---
sidebar_position: 11
title: "Personalizzare con il CSS"
---

# Personalizzare con il CSS

Aggiungi le tue sovrascritture in **Aspetto > Personalizza > CSS aggiuntivo** oppure nel foglio di stile del tuo tema. Il modo più rapido per trovare ciò che ti serve è ispezionare il selettore di valuta con gli strumenti per sviluppatori del browser: le classi riportate qui sotto sono quelle che compaiono effettivamente nel markup generato dal plugin, quindi nulla di ciò che trovi qui si basa su supposizioni.

*Rinominate nella versione 2.1.0.* Tutte le classi di questa pagina avevano in precedenza il prefisso `mhm-cs-` e ora hanno il prefisso `mhmcs-`. Non viene mantenuto alcun alias per i vecchi nomi, quindi il CSS o il JavaScript personalizzato scritto con i vecchi nomi smette di funzionare dopo l'aggiornamento: aggiorna i tuoi selettori con i nomi riportati qui sotto.

## Modifiche comuni

**Cambiare il colore del pulsante del selettore di valuta:**

```css
.mhmcs-selected {
    background-color: #1a1a2e;
    color: #ffffff;
    border-color: #16213e;
}
```

**Allargare il menu a discesa:**

```css
.mhmcs-switcher .mhmcs-dropdown {
    min-width: 200px;
}
```

Le regole di posizionamento del menu a discesa usano `!important` (per resistere ai conflitti con il tema), quindi per sovrascrivere la posizione o la visibilità di solito serve un selettore specifico almeno quanto quello qui sopra, anziché un semplice `.mhmcs-dropdown`.

**Allineare il selettore di valuta all'interno di un menu di navigazione:**

```css
.menu-item.mhmcs-menu-item .mhmcs-dropdown {
    left: auto;
    right: 0;
    min-width: 160px;
}
```

**Ridimensionare il widget del prezzo del prodotto:**

```css
.mhmcs-product-prices {
    font-size: 16px;
    color: #333;
}
```

Sotto i 480px il widget si dispone già in verticale e nasconde da solo i propri separatori: per quel breakpoint non serve alcun intervento aggiuntivo.

## Riferimento delle classi

| Area | Classi |
|---|---|
| Contenitore / dimensione del selettore di valuta | `.mhmcs-switcher`, `.mhmcs-size--small`, `.mhmcs-size--medium`, `.mhmcs-size--large` |
| Pulsante / menu a discesa del selettore di valuta | `.mhmcs-selected`, `.mhmcs-arrow`, `.mhmcs-label`, `.mhmcs-flag`, `.mhmcs-dropdown`, `.mhmcs-dropdown.mhmcs-open`, `.mhmcs-option`, `.mhmcs-active` |
| Voce del menu di navigazione | `.menu-item.mhmcs-menu-item` |
| Widget del prezzo del prodotto | `.mhmcs-product-prices`, `.mhmcs-product-price`, `.mhmcs-separator`, `.mhmcs-amount` |

Sono tutte classi del front-end. Le classi dei prezzi delle variazioni, come `mhmcs-variation-prices`, non sono incluse in questa pagina: appartengono al pannello dei prezzi delle variazioni riservato all'amministrazione, che compare solo nella schermata Prodotti di WooCommerce.
