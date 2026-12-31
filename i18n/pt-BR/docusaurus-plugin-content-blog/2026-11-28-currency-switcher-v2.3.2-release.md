---
slug: currency-switcher-v2.3.2-release
title: "Currency Switcher 2.3.2 — cabeçalhos de coluna mais organizados, testado com WooCommerce 11.3"
authors: [maxhandmade]
tags: [release, currency-switcher]
date: 2026-11-28T12:00
---

2.3.2 é uma pequena versão de manutenção. Cabeçalhos de coluna longos na aba Gerenciar moedas agora quebram entre sílabas, e o plugin foi testado com o WooCommerce 11.3. Não há nada para configurar.

{/* truncate */}

## Cabeçalhos de coluna quebram entre sílabas

Quando um cabeçalho de coluna na aba **Gerenciar moedas** é longo demais para a coluna, ele passa para uma segunda linha. Até agora, ele quebrava em qualquer letra que chegasse à borda; por exemplo, o alemão "Reihenfolge" (Ordem) era dividido como "Reihenf / olge". Agora ele quebra entre sílabas e adiciona um hífen: "Reihen- / folge". Os cabeçalhos em inglês e turco cabem em uma linha, como antes.

## Testado com WooCommerce 11.3

Os testes automatizados foram executados com o WooCommerce 11.3.1 no WordPress 7.1.5, com e sem HPOS, e passaram. O cabeçalho "WC tested up to" do plugin agora indica 11.3.

[2.3.2 no GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.3.2)
