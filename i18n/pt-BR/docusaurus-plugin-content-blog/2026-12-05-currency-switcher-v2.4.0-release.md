---
slug: currency-switcher-v2.4.0-release
title: "Currency Switcher 2.4.0 — uma API de conversão para outros plugins"
authors: [maxhandmade]
tags: [release, currency-switcher]
date: 2026-12-05T12:00
---

A versão 2.4.0 permite que outros plugins convertam valores com as taxas da sua própria loja e que excluam um produto do seu preço fixo. Pagar um pedido existente agora mantém a moeda em que o pedido foi feito. Não há nada para configurar.

{/* truncate */}

## Uma API de conversão para outros plugins

Um plugin que exibe ou cobra seus próprios valores, como um plugin de reservas ou de aluguel, agora pode convertê-los com quatro funções: `mhmcs_convert()`, `mhmcs_can_convert()`, `mhmcs_get_rate()` e `mhmcs_get_decimals()`. `mhmcs_convert()` usa a mesma taxa, o mesmo acréscimo e a mesma regra de arredondamento que a sua loja aplica a uma linha do carrinho, de modo que o valor exibido por outro plugin corresponde ao que o carrinho cobra. Uma moeda em que não é possível vender é recusada com um motivo, em vez de gerar um número errado. Os detalhes estão na nova página [Para desenvolvedores](/docs/developers).

## Outro plugin pode excluir um produto do seu preço fixo

Um [preço fixo por produto](/docs/fixed-prices) substitui o preço convertido. Isso é o correto para um produto comum, mas não para um produto cujo valor outro plugin define em cada linha do carrinho, como uma reserva cujo preço varia de uma reserva para outra. O novo filtro `mhmcs_use_fixed_price` permite que esse plugin diga "converta o preço deste produto pela taxa de câmbio". Nada muda, a menos que um plugin use o filtro.

## Pagar um pedido existente mantém a sua moeda

Quando um pedido que já existe era pago pelo checkout em blocos, por exemplo a partir de um link de pagamento aberto em outro dispositivo ou de um pedido que outro plugin criou em uma moeda definida, o plugin registrava nele a moeda do visitante que estava pagando. A moeda e a taxa registradas no pedido podiam então não corresponder aos seus totais. Agora o pedido mantém a moeda em que foi feito. O checkout comum não foi alterado.

## Também nesta versão

A aba Sobre agora lista os quatro idiomas em que esta documentação está escrita: inglês, turco, alemão e espanhol.

[2.4.0 no GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.4.0)
