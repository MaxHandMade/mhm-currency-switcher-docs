---
slug: currency-switcher-v2.5.0-release
title: "Currency Switcher 2.5.0 — taxas pequenas mais exatas e cinco novos idiomas"
authors: [maxhandmade]
tags: [release, currency-switcher]
date: 2027-01-02T12:00
---

A versão 2.5.0 torna as taxas de câmbio pequenas mais exatas, mostra o que um acréscimo fixo realmente faz e adiciona cinco idiomas. As versões mínimas também aumentaram, então leia primeiro a próxima seção.

{/* truncate */}

## Antes de atualizar

A versão 2.5.0 exige **WordPress 7.0, WooCommerce 11.1 e PHP 8.2** ou posterior.

- **Com uma versão mais antiga do WordPress ou do PHP,** o WordPress não instala a atualização. Sua versão atual continua funcionando.
- **Com uma versão mais antiga do WooCommerce,** atualize primeiro o WooCommerce e depois este plugin.

## Taxas pequenas são mais exatas

Se a moeda base da sua loja é fraca, as taxas são números pequenos, e a fonte fornece apenas cerca de três dígitos para elas. Com a lira turca como base, uma lira vinha como 0.0193 dólar americano em vez de 0.01933. Agora o plugin também pede a tabela em dólar e calcula a partir dela os dígitos que faltam. Você não precisa configurar nada; a próxima sincronização cuida disso. Veja [Gerenciar moedas](/docs/managing-currencies).

## Veja o que um acréscimo fixo faz

Um acréscimo fixo é somado à taxa de câmbio, não ao preço. Com uma taxa pequena, a diferença é grande: um acréscimo de 1 sobre uma taxa de 0.0193 multiplica os preços por cerca de 53. **Gerenciar moedas** agora mostra a soma abaixo do acréscimo e avisa quando os preços sobem muito. O cálculo em si não mudou.

## Mais cinco idiomas

O plugin agora também vem em francês, italiano, português do Brasil, holandês e polonês. São traduções automáticas que nenhum falante nativo revisou ainda. Você pode sugerir correções em [translate.wordpress.org](https://translate.wordpress.org/projects/wp-plugins/mhm-currency-switcher/).

## Correções

- Depois de uma mudança da moeda base, um produto com variações podia continuar mostrando a faixa de preço antiga. O carrinho sempre cobrou o preço certo.
- No menu do Storefront, a lista de moedas podia abrir fora da tela.
- No menu do Astra, a lista de moedas ficava várias vezes mais alta do que deveria.
- No celular, a última aba das configurações ficava fora da tela.

[2.5.0 no GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.5.0)
