---
slug: currency-switcher-v2.3.0-release
title: "Currency Switcher 2.3.0 — um seletor de moeda acessível pelo teclado e preços convertidos que acompanham o preço real"
authors: [maxhandmade]
tags: [release, currency-switcher]
date: 2026-11-04T02:30
---

 A versão 2.3.0 torna o seletor de moeda utilizável pelo teclado, oculta os preços convertidos sempre que o próprio preço de um produto estiver oculto e carrega menos recursos em páginas que não precisam do seletor. Ela também eleva a versão mínima do WooCommerce para 9.1, então verifique sua versão do WooCommerce antes de atualizar.

{/* truncate */}

## WooCommerce 9.1 ou posterior

O plugin dizia oferecer suporte ao WooCommerce 7.4, mas nada testava isso. Agora a versão mínima indica o WooCommerce mais antigo que os testes automatizados do plugin realmente instalam: **9.1**. Se a sua loja usa o WooCommerce 7.4–9.0, atualize o WooCommerce primeiro. A lista completa de requisitos está na [página de instalação](/docs/installation).

## O seletor funciona pelo teclado

Você conseguia chegar ao seletor com Tab e abri-lo com Enter, mas nenhuma tecla permitia escolher uma moeda. Agora **Enter**, **Espaço**, **↓** ou **↑** abrem a lista na moeda atual. **↑ ↓ Home End** percorrem a lista, **Enter** ou **Espaço** escolhem uma moeda e **Escape** fecha a lista sem alterar nada. O foco do teclado fica destacado com um contorno, inclusive quando o seletor está em um menu de navegação, onde antes ficava invisível. Isso funciona da mesma forma no shortcode, no widget do Elementor e no item de menu. Consulte [Opções de exibição](/docs/display-options).

## Os preços convertidos ficam ocultos quando o preço está oculto

Se um tema ou plugin ocultava o preço de um produto (um modo catálogo ou de manutenção, "faça login para ver os preços"), o preço do WooCommerce desaparecia, mas os preços convertidos continuavam exibidos abaixo dele. O widget de preço do produto agora acompanha o próprio preço do produto. Quando o preço é ocultado ou substituído por uma mensagem, os preços convertidos também somem. Quando um plugin apenas acrescenta algo ao preço, como uma observação "impostos inclusos", eles permanecem.

## Menos para carregar onde o seletor não é usado

Quando os preços são convertidos no seu servidor (compatibilidade com cache desativada, clientes conectados, o carrinho e a finalização da compra), o script do seletor agora é carregado apenas nas páginas que exibem um seletor. Onde o navegador converte os preços (compatibilidade com cache ativada, que é o padrão, para visitantes não conectados, fora do carrinho e da finalização da compra), nada muda.

[2.3.0 no GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.3.0)
