---
sidebar_position: 10
title: "Conversão de moeda"
slug: /currency-conversion
---

# Conversão de moeda

## A fórmula

```
Converted price = Base price × Effective rate   → rounding (if set)
```

A taxa efetiva incorpora o tipo de acréscimo que a moeda tiver:

| Tipo de acréscimo | Fórmula |
|---|---|
| Nenhum | Taxa efetiva = Taxa bruta |
| Percentual | Taxa efetiva = Taxa bruta × (1 + Acréscimo / 100) |
| Fixo | Taxa efetiva = Taxa bruta + Acréscimo fixo |

**Exemplo** — moeda base TRY, preço do produto 500:

| Moeda | Taxa bruta | Acréscimo | Taxa efetiva | Preço convertido |
|---|---|---|---|---|
| EUR | 0.0267 | 2.5% | 0.0274 | €13.68 |
| USD | 0.0293 | Nenhum | 0.0293 | $14.65 |
| GBP | 0.0230 | 0.002 fixo | 0.0250 | £12.50 |

Se a taxa de uma moeda for 0, ou se a moeda não for encontrada, o preço fica sem conversão em vez de ser exibido como zero.

O arredondamento (Mais próximo / Arredondar para cima / Arredondar para baixo, por um passo e um valor opcional a subtrair — consulte [Gerenciar moedas](/docs/managing-currencies)) é aplicado **depois** da taxa e do acréscimo. Ele não se limita aos preços dos produtos — desde a versão 1.1.0, também se aplica ao frete e às taxas do carrinho, além dos cupons de valor fixo.

## O que é convertido

| Campo | Comportamento |
|---|---|
| Preço do produto (normal e promocional) | Convertido, arredondado |
| Preços de variações e faixas de preço | Convertidos, arredondados |
| Totais do carrinho e do pedido | Calculados a partir dos itens já convertidos |
| Taxas do carrinho | Convertidas, arredondadas |
| Custo de frete | Convertido, arredondado |
| Imposto sobre o frete | Convertido, **não arredondado** — acompanha o custo de frete |
| Cupons de valor fixo | Convertidos, arredondados |
| Gasto mínimo/máximo do cupom | Convertido, **não arredondado** |

Os cupons percentuais não são alterados — um desconto de 10% é 10% em qualquer moeda.

As duas linhas "não arredondado" são intencionais, não descuidos: nem uma linha de imposto sobre o frete nem um limite de gasto de cupom são valores que o cliente paga diretamente, portanto arredondar qualquer um deles alteraria uma regra (um cálculo de imposto, um limite definido pelo lojista) em vez de apenas ajustar um preço na tela.

## Pedidos

A moeda, a taxa e a moeda base ativas no momento da finalização da compra são armazenadas no pedido. As telas de administração de pedidos e os e-mails de pedidos sempre mostram o valor que o cliente realmente pagou, na moeda em que pagou — e os pedidos feitos antes de você instalar o plugin, ou antes de uma determinada alteração de preço, nunca são reescritos retroativamente.
