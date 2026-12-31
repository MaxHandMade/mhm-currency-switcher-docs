---
slug: currency-switcher-v2.1.0-release
title: "Currency Switcher 2.1.0 — No WordPress.org, com um único prefixo em todo lugar"
authors: [maxhandmade]
tags: [release, currency-switcher, css, rest-api]
date: 2026-08-30T15:27
---

O MHM Currency Switcher agora está listado no WordPress.org, e a 2.1.0 é a versão com que ele chegou lá — a partir de agora, o WordPress oferece as atualizações dele como as de qualquer outro plugin. Esta versão também conclui uma padronização de nomes que muda três coisas das quais um código personalizado pode depender; portanto, se você escreveu CSS, JavaScript ou PHP para o plugin, leia a primeira seção antes de atualizar.

{/* truncate */}

## Antes de atualizar: três coisas mudaram de nome ou de formato

**Classes CSS.** Todas as classes usadas pelo seletor de moeda mudaram o prefixo de `mhm-cs-` para `mhmcs-`: `.mhm-cs-switcher` agora é `.mhmcs-switcher`, `.mhm-cs-dropdown` agora é `.mhmcs-dropdown`, e assim por diante para todas as classes. Nenhum alias é mantido para os nomes antigos, então CSS ou JavaScript personalizado escrito para eles deixa de funcionar assim que você atualizar. A lista completa está na página [Classes CSS](/docs/css).

**A alternativa de taxa de câmbio.** Quando a fonte principal de taxas não pode ser acessada, o plugin agora faz uma única solicitação ao feed diário de referência do Banco Central Europeu. A cadeia de duas etapas adicionada na 2.0.0 — Currency API e depois Frankfurter — foi removida. A cobertura não muda, cerca de trinta moedas, porque o BCE já era a última etapa da cadeia antiga. Se o seu código filtra o endereço alternativo, o argumento `$source` do filtro `mhmcs_fallback_rates_url` agora é sempre `ecb`. Veja [Gerenciar moedas](/docs/managing-currencies).

**O endpoint público de taxas.** A rota REST `GET /mhmcs/v1/rates` sem autenticação foi removida; ela repetia o que a página já mostra nos preços. As rotas autenticadas usadas pela tela de configurações não são afetadas. Veja a [referência da API REST](/docs/rest-api).

## Avisos mais discretos, no lugar certo

- Os dois avisos de compatibilidade de cache podem ser adiados. Adiar remove um aviso apenas para o problema detectado naquele momento: se depois surgir um problema de cache novo e diferente, o aviso volta, em vez de ficar em silêncio para sempre. *Mais tarde: na 2.2.1, o adiamento vale até o aviso deixar de se aplicar — veja as [notas da 2.2.1](/blog/currency-switcher-v2.2.1-release).*
- O aviso de WooCommerce ausente e os dois avisos de cache agora aparecem apenas nas telas a que pertencem, em vez de em todas as telas do painel, e somente para quem pode agir sobre eles: usuários que podem ativar plugins, no caso do primeiro, e usuários que podem gerenciar o WooCommerce, no caso dos outros dois.

## Também nesta versão

- A migração de configurações para instalações que nunca foram atualizadas além da versão de 2026-03 foi removida, junto com os trechos correspondentes de opções antigas na rotina de desinstalação. Nenhuma versão lançada desde a 1.0.0 (2026-07) é afetada.
- Os últimos nomes `mhm-cs-`, `mhm_cs_` e `mhm_currency_switcher_` que restavam no plugin foram renomeados para o prefixo `mhmcs`.
- O pacote de lançamento não inclui mais os arquivos de tradução compilados. *Mais tarde: a 2.2.1 traz de volta a tradução para turco ao plugin — veja as [notas da 2.2.1](/blog/currency-switcher-v2.2.1-release).*

[2.1.0 no GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.1.0)
