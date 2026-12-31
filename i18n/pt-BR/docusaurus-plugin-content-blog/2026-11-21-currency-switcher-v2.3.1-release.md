---
slug: currency-switcher-v2.3.1-release
title: "Currency Switcher 2.3.1 — alemão e espanhol, e traduções que chegam a todas as telas"
authors: [maxhandmade]
tags: [release, currency-switcher]
date: 2026-11-21T09:40
---

 A versão 2.3.1 adiciona traduções para alemão e espanhol e muda qual tradução o plugin usa quando há mais de uma. Nada mais muda, e não há nada a configurar.

{/* truncate */}

## Alemão e espanhol

O plugin agora vem em inglês, turco, alemão e espanhol. Em um site em alemão ou espanhol, a tela de configurações, os rótulos do menu, os avisos do painel e o seletor aparecem nesse idioma. Consulte [Idiomas](/docs/installation#languages).

## As traduções do WordPress.org chegam à tela de configurações

As traduções feitas em [translate.wordpress.org](https://translate.wordpress.org/projects/wp-plugins/mhm-currency-switcher/) chegam como um pacote de idioma. Até agora, a tela de configurações ignorava o pacote para os idiomas que o plugin já traz e sempre mostrava a tradução do próprio plugin, de modo que uma correção feita em translate.wordpress.org nunca chegava a ela. Agora o pacote de idioma tem prioridade em todas as telas.

## Textos ausentes usam a tradução do plugin

Um pacote de idioma pode ficar atrás de uma nova versão: os textos adicionados na versão aparecem em inglês até que os tradutores os alcancem. Agora esses textos usam a tradução do próprio plugin, e o pacote de idioma continua prevalecendo sempre que tiver o texto.

## WordPress 6.6 e 6.7

No WordPress 6.6 e 6.7, os rótulos do menu, os avisos do painel e o seletor continuavam em inglês mesmo quando o plugin trazia uma tradução para o seu idioma. Agora eles também são traduzidos nessas versões, para que o plugin tenha a mesma aparência em todas as versões compatíveis.

[2.3.1 no GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.3.1)
