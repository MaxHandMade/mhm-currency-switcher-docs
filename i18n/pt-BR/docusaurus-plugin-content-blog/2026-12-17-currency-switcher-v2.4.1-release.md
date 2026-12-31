---
slug: currency-switcher-v2.4.1-release
title: "Currency Switcher 2.4.1 — sem preços errados após uma mudança da moeda base"
authors: [maxhandmade]
tags: [release, currency-switcher]
date: 2026-12-17T12:00
---

A versão 2.4.1 protege seus preços quando a moeda base da loja muda: uma moeda cuja taxa ainda pertence à base antiga fica oculta até que essa taxa seja atualizada. O plugin também foi testado com o WordPress 7.2.

{/* truncate */}

## Uma moeda com taxa desatualizada fica oculta, em vez de aparecer com um preço errado

Toda taxa de câmbio se baseia na moeda base da sua loja. Se você alterava a moeda base no WooCommerce, as taxas antigas continuavam em uso até serem atualizadas, e os preços convertidos ficavam errados nesse meio-tempo. Agora cada taxa guarda a sua base. Quando a base muda, o plugin oculta cada moeda cuja taxa pertence à base antiga, e os visitantes veem os preços na nova moeda base. Os pedidos existentes não são afetados.

As taxas automáticas voltam com uma sincronização que é executada sozinha logo após a mudança, ou na hora, quando você clica em **Sincronizar taxas agora**. As taxas manuais voltam quando você informa a nova taxa ou confirma com um clique que o valor já está correto. Um aviso no painel administrativo e a aba **Gerenciar moedas** mostram o que está pendente. As etapas estão em [Quando a moeda base da sua loja muda](/docs/managing-currencies#base-currency-change).

## Antes de atualizar

- **Se você alterou sua moeda base antes e nenhuma sincronização foi executada desde então,** suas moedas automáticas ficam ocultas logo após a atualização. Os preços delas já estavam errados. Clique em **Sincronizar taxas agora** para trazê-las de volta.
- **Se você a alterou usando a versão 2.4.0 e uma sincronização já foi executada desde então,** verifique você mesmo as suas taxas manuais. O plugin não tem como saber que elas foram informadas com base na moeda antiga. Consulte [Limitações conhecidas](/docs/known-limits#manual-rates-before-241).

Se você nunca alterou sua moeda base, nada muda na aparência.

## Para desenvolvedores

A [API de conversão](/docs/developers) informa uma moeda nessa situação como indisponível, com o novo motivo `stale_base`. Se o seu plugin já trata um motivo desconhecido como "não é possível converter", não há nada a alterar.

[2.4.1 no GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.4.1)
