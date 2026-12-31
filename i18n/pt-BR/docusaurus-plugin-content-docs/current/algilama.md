---
sidebar_position: 9
title: "Detecção de moeda"
slug: /currency-detection
---

# Detecção de moeda

Todos os pontos do site que exibem preços — renderizações de página, o carrinho, o endpoint de conversão — determinam a moeda do visitante pela mesma cadeia de quatro etapas, nesta ordem:

1. **Cookie** — prioridade mais alta.
2. **Parâmetro de URL** (`?currency=EUR`).
3. **Geolocalização** — somente quando ativada em [Configurações avançadas](/docs/advanced-settings).
4. **Moeda base** — o valor de reserva.

Um código encontrado em qualquer etapa é descartado (e a cadeia passa para a próxima) a menos que seja a moeda base da loja ou uma moeda que você ativou. Existe exatamente uma implementação dessa regra, compartilhada por todos os chamadores — nenhuma página ou endpoint tem uma cópia própria que possa, silenciosamente, divergir dela.

## Cookie

Há **três** lugares diferentes em que esse cookie é gravado — se um visitante ficar preso na moeda errada, a solução depende de qual deles está envolvido:

1. **Seleção no seletor.** Quando um visitante escolhe uma moeda no menu suspenso, o próprio navegador (`switcher.js`) grava o cookie.
2. **Geolocalização, no servidor.** `detect_from_geolocation()` enfileira o que encontrar, e `prime_currency_cookie()` — vinculado a `template_redirect`, prioridade 0 — grava isso no cookie, **a menos que a renderização atual seja uma que um cache de página está prestes a armazenar.** Em uma renderização armazenável em cache (modo de compatibilidade com cache ativado, visitante desconectado, qualquer página do front-end que não seja a página do carrinho, de finalização de compra ou da conta — e não uma página em que um tema ou plugin define a constante de carrinho do WooCommerce, consulte as [Perguntas frequentes](/docs/faq)), essa gravação é ignorada de propósito: gravá-la ali fixaria a moeda geolocalizada de um visitante no HTML em cache e a entregaria a todos que carregassem essa página depois.
3. **Geolocalização, no navegador.** Exatamente nas renderizações armazenáveis em cache em que a etapa 2 recua, o próprio navegador chama o [endpoint de conversão](/docs/rest-api); se a resposta voltar `detected: true`, `price-converter.js` grava o cookie no lugar dela. As etapas 2 e 3 são complementares, não sobrepostas — em qualquer renderização, apenas uma delas é executada.

As três gravam os mesmos atributos (30 dias, `path=/`, `SameSite=Lax`, `Secure` somente em HTTPS) — mantidos sincronizados de propósito entre dois scripts separados e o lado PHP, porque um único atributo fora de sincronia faz com que a escolha do visitante deixe de persistir, silenciosamente, em um modo, mas não nos outros.

| Propriedade | Valor |
|---|---|
| Nome | `mhmcs_currency` |
| Duração | 30 dias |
| Caminho | `/` (em todo o site) |
| Secure | Sim, em sites HTTPS |
| SameSite | Lax |
| HttpOnly | Não |

## Parâmetro de URL

Adicionar `?currency=EUR` a um link escolhe uma moeda para aquela visualização de página:

```
https://yourstore.com/product-page/?currency=EUR
https://yourstore.com/shop/?currency=USD
```

Útil para links de campanhas. Ele é **somente leitura** para aquela requisição — de propósito, não grava nenhum cookie, então o próximo carregamento de página do visitante volta ao que o cookie (ou a geolocalização) indicar, e não ao parâmetro. Se já existir um cookie, o parâmetro não tem efeito algum, pois o cookie é verificado primeiro. Use o próprio seletor se quiser que uma escolha seja mantida.

## Geolocalização

É executada somente quando ativada, e somente quando ainda não há cookie. Consulte [Configurações avançadas](/docs/advanced-settings) para ver a ordem de consulta CloudFlare/MaxMind e o que acontece quando não é possível identificar um país.

## Moeda base

O valor de reserva quando nenhuma das etapas acima produziu uma moeda utilizável — a moeda base definida no próprio WooCommerce.

## Uma exceção: o endpoint de conversão

A requisição [`POST /convert`](/docs/rest-api) feita pelo navegador no modo de compatibilidade com cache passa por essa mesma cadeia, mas com a gravação do cookie e a geolocalização desativadas para essa requisição — nesse modo, o cookie é controlado pelo navegador, e uma gravação no servidor ali entraria em conflito com ele.
