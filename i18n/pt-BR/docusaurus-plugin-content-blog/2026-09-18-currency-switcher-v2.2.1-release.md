---
slug: currency-switcher-v2.2.1-release
title: "Currency Switcher 2.2.1 — Turco dentro do plugin e avisos de cache que não somem mais"
authors: [maxhandmade]
tags: [release, currency-switcher, translation, cache]
date: 2026-09-18T20:07
---

A versão 2.2.1 corrige dois problemas visíveis. Em um site em turco, o plugin aparecia em inglês, e os dois avisos de compatibilidade de cache ficavam sumindo e voltando. Ambos foram corrigidos, e não há nada a fazer depois de atualizar.

{/* truncate */}

## A tradução para o turco vem com o plugin

Quando instalado pelo WordPress.org, o plugin aparecia em inglês em um site em turco: o pacote da versão deixou de fora os arquivos de tradução compilados, e não havia nenhum pacote de idioma do WordPress.org para substituí-los. Eles estão de volta no pacote. No WordPress 6.8 e posteriores, o plugin inteiro aparece em turco. No 6.6 e no 6.7, a tela de configurações aparece em turco, mas os textos que vêm do código PHP do plugin, como o rótulo do menu, permanecem em inglês — veja [Limitações conhecidas](/docs/known-limits). Outros idiomas podem ser adicionados em [translate.wordpress.org](https://translate.wordpress.org/projects/wp-plugins/mhm-currency-switcher/).

## Os avisos de cache não somem e voltam mais

Os dois avisos de compatibilidade de cache eram removidos, junto com o adiamento de cada administrador, sempre que uma página não conseguia mostrar o problema — um cliente abrindo o carrinho ou você navegando pela loja enquanto conectado — e a próxima visualização de página os trazia de volta. Agora cada verificação chega a uma de três respostas: o problema existe, a página está limpa ou esta página não consegue dizer. Um aviso continua indicando a primeira página em que o problema foi visto e só é removido quando essa mesma página é renderizada sem o problema, quando essa página não existe mais ou quando você salva com a compatibilidade de cache desativada. **Adiar até que isso mude** agora se mantém, e ambos os avisos informam quando serão removidos. O funcionamento de cada aviso está descrito nas [Perguntas frequentes](/docs/faq).

[2.2.1 no GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.2.1)
