---
sidebar_position: 4
title: "Opções de exibição"
slug: /display-options
---

# Opções de exibição

**WooCommerce > MHM Currency > Opções de exibição**

## Aparência do seletor

| Configuração | O que faz | Padrão |
|---|---|---|
| **Mostrar ícone de bandeira** | Mostra a bandeira de um país ao lado da moeda | Ativado |
| **Mostrar nome da moeda** | Mostra o nome completo (por exemplo, "US Dollar") | **Desativado** |
| **Mostrar símbolo da moeda** | Mostra o símbolo (por exemplo, "$", "€") | Ativado |
| **Mostrar código da moeda** | Mostra o código ISO (por exemplo, "USD", "EUR") | Ativado |

O rótulo é montado a partir das partes que estiverem ativadas, nesta ordem: símbolo → código → nome. Desativar as quatro opções não deixa o rótulo vazio — o código da moeda é exibido como alternativa.

## Tamanho do seletor

| Tamanho | Tamanho da fonte |
|---|---|
| Pequeno | 12px |
| Médio (padrão) | 14px |
| Grande | 16px |

## Uso pelo teclado

O seletor pode ser usado sem mouse. Chegue até ele com Tab e pressione **Enter**, **Espaço**, **↓** ou **↑** para abrir a lista na moeda atual. **↑ ↓ Home End** percorrem a lista, **Enter** ou **Espaço** escolhe uma moeda e **Escape** fecha a lista sem alterar nada. O foco do teclado fica contornado, inclusive quando o seletor está em um menu de navegação.

## Widget de preço do produto

Uma faixa abaixo do preço principal nas páginas de produto, mostrando o preço convertido em várias moedas ao mesmo tempo.

| Configuração | O que faz |
|---|---|
| **Ativar widget de preço do produto** | Ativa ou desativa o widget |
| **Moedas a exibir** | Escolha até 5 moedas |
| **Mostrar bandeiras no widget** | Mostra uma bandeira ao lado de cada preço |

Quando ativado, ele aparece automaticamente dentro do resumo de preço do produto — você não precisa adicionar um shortcode para isso. Ele fica oculto se nenhuma moeda for selecionada. Também fica oculto sempre que o próprio preço do produto estiver oculto: se um tema ou plugin ocultar os preços (um modo catálogo ou de manutenção, "faça login para ver os preços"), os preços convertidos também ficam ocultos. Um plugin que apenas acrescenta algo ao preço, como um sufixo "impostos incluídos", não o oculta.

**Exemplo:**

```
Product price: $500.00

€459.20 | £395.10 | ¥75,300
```

Uma pré-visualização na parte inferior da aba reflete suas configurações atuais; trata-se de uma representação simplificada, e a aparência real depende do seu tema.

## Troca sem recarregar a página

Quando o modo de compatibilidade com cache está ativado (o padrão — veja [Configurações avançadas](/docs/advanced-settings)) e um visitante escolhe outra moeda em qualquer página que não seja a do carrinho, de finalização de compra ou da conta, a página não é recarregada: o plugin grava o cookie, converte os preços visíveis no próprio lugar e atualiza o minicarrinho. Na página do carrinho, de finalização de compra ou da conta, em uma página em que um tema ou plugin define a constante de carrinho do WooCommerce (veja as [Perguntas frequentes](/docs/faq)), para um visitante conectado ou com a compatibilidade com cache desativada, a página é recarregada como antes.

As perguntas frequentes completas estão na página [Perguntas frequentes](/docs/faq); a lista completa de limitações conhecidas está
na página [Limitações conhecidas](/docs/known-limits).
