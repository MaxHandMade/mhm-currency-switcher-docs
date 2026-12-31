---
sidebar_position: 11
title: "Personalizando com CSS"
---

# Personalizando com CSS

Adicione suas substituições em **Aparência > Personalizar > CSS adicional** ou na folha de estilos do seu tema. A forma mais rápida de encontrar o que você precisa é inspecionar o seletor de moeda nas ferramentas de desenvolvedor do navegador — as classes abaixo são as que realmente aparecem no HTML gerado pelo plugin, então nada aqui depende de suposições.

*Renomeadas na versão 2.1.0.* Todas as classes desta página usavam o prefixo `mhm-cs-` e agora usam `mhmcs-`. Nenhum alias é mantido para os nomes antigos, então CSS ou JavaScript personalizado escrito com os nomes antigos deixa de funcionar assim que você atualizar — troque seus seletores pelos nomes abaixo.

## Alterações comuns

**Mudar a cor do botão do seletor de moeda:**

```css
.mhmcs-selected {
    background-color: #1a1a2e;
    color: #ffffff;
    border-color: #16213e;
}
```

**Alargar o menu suspenso:**

```css
.mhmcs-switcher .mhmcs-dropdown {
    min-width: 200px;
}
```

As regras de posicionamento do menu suspenso usam `!important` (para resistir a conflitos com o tema), então substituir a posição ou a visibilidade geralmente exige um seletor pelo menos tão específico quanto o acima, em vez de um simples `.mhmcs-dropdown`.

**Alinhar o seletor de moeda dentro de um menu de navegação:**

```css
.menu-item.mhmcs-menu-item .mhmcs-dropdown {
    left: auto;
    right: 0;
    min-width: 160px;
}
```

**Redimensionar o widget de preço do produto:**

```css
.mhmcs-product-prices {
    font-size: 16px;
    color: #333;
}
```

Abaixo de 480px, o widget já se empilha verticalmente e oculta seus separadores sozinho — não é preciso nenhum trabalho extra para esse breakpoint.

## Referência de classes

| Área | Classes |
|---|---|
| Contêiner / tamanho do seletor de moeda | `.mhmcs-switcher`, `.mhmcs-size--small`, `.mhmcs-size--medium`, `.mhmcs-size--large` |
| Botão / menu suspenso do seletor de moeda | `.mhmcs-selected`, `.mhmcs-arrow`, `.mhmcs-label`, `.mhmcs-flag`, `.mhmcs-dropdown`, `.mhmcs-dropdown.mhmcs-open`, `.mhmcs-option`, `.mhmcs-active` |
| Item do menu de navegação | `.menu-item.mhmcs-menu-item` |
| Widget de preço do produto | `.mhmcs-product-prices`, `.mhmcs-product-price`, `.mhmcs-separator`, `.mhmcs-amount` |

Todas essas são classes do front-end. Classes de preço de variação, como `mhmcs-variation-prices`, não estão incluídas nesta página: elas pertencem ao painel de preços de variação, exclusivo da administração, que aparece apenas na tela de Produtos do WooCommerce.
