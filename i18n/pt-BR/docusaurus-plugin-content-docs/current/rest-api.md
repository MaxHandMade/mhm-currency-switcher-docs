---
sidebar_position: 12
title: "Referência da REST API"
---

# Referência da REST API

**Namespace:** `mhmcs/v1` · **URL base:** `/wp-json/mhmcs/v1/`

A maioria dos sites nunca chama esses endpoints diretamente — o seletor de moeda, o widget de produto e o modo de compatibilidade com cache usam todos eles automaticamente. Eles estão aqui para quem está criando uma integração ou depurando uma configuração de cache.

## Endpoints públicos

### GET `/rates` — removido

*Removido na versão 2.1.0.* O endpoint público e não autenticado `/mhmcs/v1/rates` deixou de existir e não tem substituto — ele duplicava informações que a página já mostra nos preços. As rotas autenticadas `/rates/sync` e `/rates/preview`, usadas pela tela de configurações, não foram afetadas.

### POST `/convert`

*Desde a versão 1.1.0.* É isso que o navegador chama, automaticamente, quando o [modo de compatibilidade com cache](/docs/advanced-settings) está ativado — ele solicita os preços reais dos produtos marcados em uma página que, fora isso, está em cache na moeda base. Envie `product_ids` (até 50 por solicitação; o servidor aplica esse limite independentemente do que você enviar) e, opcionalmente, um `currency`; omita-o para deixar o servidor [detectar](/docs/currency-detection) a moeda do visitante para você. A resposta informa qual moeda foi usada e o HTML com o preço para cada ID:

```json
{
    "currency": "EUR",
    "detected": false,
    "prices": { "101": "<span class=\"woocommerce-Price-amount amount\">€13,68</span>" }
}
```

`detected` é `true` somente quando o próprio servidor determinou a moeda (a geolocalização funcionou, sem nenhum `currency` enviado na solicitação) — é `false` para um `currency` explícito e `false` quando a detecção também não trouxe resultado. Isso é importante porque a gravação do cookie pelo próprio navegador depende disso: `price-converter.js` só salva o cookie quando `detected: true`, de modo que uma detecção malsucedida não fica fixada na moeda base e a geolocalização é tentada novamente na próxima página do visitante.

Ele é não autenticado de propósito — as páginas que ele atende são lidas por visitantes não conectados, sem nenhum nonce para enviar —, mas tem escopo bem restrito: apenas HTML de produto que já é público, nada gravado no servidor e um limite de taxa por endereço de **120 solicitações por minuto**, ajustável pelo filtro `mhmcs_convert_rate_limit`. Ultrapassar esse limite retorna `429` com um cabeçalho `Retry-After`. Para a explicação completa de por que ele funciona assim, consulte a pergunta ["Existe um limite de quantas vezes o endpoint de conversão pode ser chamado?"](/docs/faq) em nossas Perguntas frequentes.

## Endpoints de administração

> Todos eles exigem a capacidade `manage_woocommerce`. A própria tela de configurações é cliente dessas mesmas rotas.

| Método | Endpoint | O que faz |
|---|---|---|
| GET | `/settings` | Obtém as configurações do plugin |
| POST | `/settings` | Salva as configurações do plugin |
| GET | `/currencies` | Obtém a moeda base e as moedas configuradas |
| POST | `/currencies` | Salva as moedas |
| POST | `/currencies/confirm-rate` | Marca uma taxa manual salva como correta para a moeda base atual *(2.4.1)* |
| POST | `/rates/sync` | Obtém e atualiza as taxas a partir da fonte |
| GET | `/rates/preview` | Taxa bruta e efetiva por moeda |
| POST | `/rates/preview` | O mesmo, para uma configuração enviada (não salva) — não salva nada |
| POST | `/cache-notice/snooze-anomaly` | Adia o aviso administrativo de anomalia de cache *(2.1.0)* |
| POST | `/cache-notice/snooze-fragments` | Adia o aviso administrativo de fragmentos de cache *(2.1.0)* |

## Moeda na API de produtos do WooCommerce

Adicione um parâmetro `currency` aos próprios endpoints de produtos do WooCommerce para receber os preços convertidos:

```bash
curl https://yourstore.com/wp-json/wc/v3/products?currency=EUR
```

`price`, `regular_price` e `sale_price` retornam convertidos, e um campo `currency_code` é adicionado. Se você omitir o parâmetro ou enviar uma moeda que sua loja não oferece, a resposta fica fixada na sua moeda base — assim, a resposta depende apenas da solicitação, nunca dos cookies de quem faz a chamada.

As perguntas frequentes completas estão na página [Perguntas frequentes](/docs/faq); a lista completa de limitações conhecidas está
na página [Limitações conhecidas](/docs/known-limits).
