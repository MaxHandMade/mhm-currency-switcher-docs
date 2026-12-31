---
sidebar_position: 12.5
title: "Para desenvolvedores"
slug: /developers
---

# Para desenvolvedores

*Desde a versão 2.4.0.* O plugin oferece quatro funções globais para outros plugins que precisam converter um valor da moeda base da loja e um filtro para plugins que definem eles mesmos o preço dos produtos. Elas existem apenas enquanto o WooCommerce estiver ativo.

A promessa é esta: `mhmcs_convert()` usa a mesma taxa, o mesmo acréscimo e a mesma regra de arredondamento que a loja usa para um item do carrinho. Não há promessa de resultados de ponto flutuante idênticos bit a bit, e a quantidade, os impostos e o arredondamento de totais do próprio WooCommerce continuam na sua própria fórmula. A API converte um valor; ela não sabe nada sobre o [preço fixo por produto](/docs/fixed-prices) de um produto.

## As quatro funções

```php
mhmcs_convert( float $amount, string $to ): float
mhmcs_can_convert( string $to ): bool
mhmcs_get_rate( string $to ): float
mhmcs_get_decimals( string $currency ): int
```

Os códigos de moeda são aparados e convertidos para maiúsculas. Um código que não tenha três letras é tratado como uma moeda desconhecida.

- `mhmcs_convert()` converte um valor na moeda base para a moeda de destino, com a taxa efetiva (acréscimo incluído) e a regra de arredondamento da moeda. Para a moeda base, retorna o valor inalterado, e zero retorna `0.0`. O resultado não é arredondado para as casas decimais da moeda; use `mhmcs_get_decimals()` para isso.
- `mhmcs_can_convert()` informa se é possível converter para a moeda. É verdadeiro para a moeda base e, fora isso, apenas para uma moeda que esteja configurada, ativada e tenha uma taxa utilizável. Nunca lança exceção.
- `mhmcs_get_rate()` retorna a taxa efetiva (acréscimo incluído) que o plugin registra em um pedido como `_mhmcs_exchange_rate`. Para a moeda base, é `1.0`.
- `mhmcs_get_decimals()` retorna com quantas casas decimais os preços da moeda são exibidos: a configuração da própria moeda (incluindo 0) ou a opção `woocommerce_price_num_decimals` do WooCommerce quando a moeda não tem nenhuma e para a moeda base. Uma moeda configurada, mas desativada, ainda responde, porque as casas decimais são um dado de formatação, não uma permissão para vender.

## Exceções

`mhmcs_convert()`, `mhmcs_get_rate()` e `mhmcs_get_decimals()` lançam `MhmCurrencySwitcher\Api\ConversionUnavailable` (uma `RuntimeException`, não final, para que você possa simulá-la em testes) quando a moeda não pode ser usada. `get_reason()` retorna o motivo:

| Motivo | Significado |
|---|---|
| `unknown_currency` | O código não está configurado ou não é um código de três letras. |
| `disabled` | A moeda está configurada, mas não está ativada. |
| `no_usable_rate` | A taxa é zero ou menor, ou o acréscimo leva a taxa efetiva a esse ponto. |
| `not_finite` | O valor convertido é infinito ou não é um número. |
| `stale_base` | *Desde a versão 2.4.1.* A taxa foi inserida, ou sincronizada pela última vez, com base em uma moeda base anterior. Ela não é usada até ser sincronizada novamente ou confirmada, porque daria um valor errado. |

O conjunto de motivos é aberto. Uma versão futura pode adicionar motivos, então trate um motivo que você não conhece como um simples "não é possível converter". A mensagem está em inglês, é destinada a desenvolvedores e contém apenas um código de três letras normalizado, nunca uma entrada arbitrária de quem chamou a função.

`mhmcs_convert()` também lança `InvalidArgumentException` quando o valor é negativo, `NAN` ou `INF`. `mhmcs_get_decimals()` lança `unknown_currency` para uma moeda que foi removida da lista, então capture a exceção se você consultar as casas decimais da moeda de um pedido antigo.

## Detectando a API

As funções são definidas em `plugins_loaded` com prioridade 10. Verifique a existência delas com prioridade 11 ou posterior; antes disso, `function_exists()` retorna false e parece que o plugin não está presente.

```php
add_action( 'plugins_loaded', function () {
    if ( ! function_exists( 'mhmcs_convert' ) ) {
        return; // Currency Switcher (2.4.0 or later) is not active.
    }

    try {
        $converted = mhmcs_convert( (float) $product->get_price(), 'EUR' );
        $decimals  = mhmcs_get_decimals( 'EUR' );
        $price     = round( $converted, $decimals );
    } catch ( \MhmCurrencySwitcher\Api\ConversionUnavailable $e ) {
        // Sell in the base currency only: $e->get_reason() says why.
    }
}, 11 );
```

Em uma integração real, a chamada fica onde você precisa do valor, não dentro do callback de `plugins_loaded`; o callback acima mostra apenas a detecção e a prioridade.

## Valores, taxas e arredondamento

- `$amount` é um float. Os preços do WooCommerce são strings, então converta-os você mesmo com `(float) $product->get_price()`. Em um arquivo que declara `strict_types=1`, passar uma string gera um `TypeError`.
- Informe o valor base como um float com no máximo 6 casas decimais. É assim que a loja entrega a um item do carrinho seu preço base, e é esse o caminho descrito pela garantia do plugin.
- Um valor negativo é rejeitado. Converta o valor absoluto e recoloque o sinal você mesmo, como o plugin faz com os acréscimos.
- A taxa é informativa. `mhmcs_convert()` nem sempre é `amount × mhmcs_get_rate()`, porque a regra de arredondamento da moeda é aplicada por cima. Use `mhmcs_convert()` para obter um valor.
- Dentro de uma mesma requisição, uma sincronização de taxas de câmbio pode alterar a taxa entre duas chamadas. Se você precisa que vários valores sejam coerentes entre si, faça as chamadas uma logo após a outra.

## API de conversão ou o filtro `mhmcs_should_convert`?

Eles respondem a perguntas diferentes. `mhmcs_can_convert( 'EUR' )` pergunta "esta loja pode vender em EUR de alguma forma?", o que depende apenas da lista de moedas e de suas taxas. O filtro `mhmcs_should_convert` pergunta "os preços desta requisição devem ser convertidos?", o que depende da requisição (admin, REST, modo de cache). A API ignora o cookie do visitante e o contexto da requisição; ela sempre responde pela loja.

## Limitações

- Multisite: chamar a API depois de `switch_to_blog()` não é suportado. O plugin carrega a lista de moedas uma vez por requisição, então continua descrevendo o site em que a requisição começou.
- Se a moeda base da loja for alterada no WooCommerce, a API segue a regra atual da loja para a nova base. Desde a versão 2.4.1, uma moeda cuja taxa ainda se baseia na moeda base anterior fica indisponível (`stale_base`) até que sua taxa seja sincronizada ou confirmada em relação à nova; veja [Quando a moeda base da sua loja muda](/docs/managing-currencies#base-currency-change).
- A base é a opção `woocommerce_currency` lida com `get_option()`, portanto um filtro `option_woocommerce_currency` é aplicado. `get_woocommerce_currency()` é a moeda que está sendo exibida, que em uma página armazenável em cache é a base, mesmo quando o visitante escolheu outra moeda.

## O filtro `mhmcs_use_fixed_price`

Um [preço fixo por produto](/docs/fixed-prices) substitui o preço convertido. Um plugin que define ele mesmo o preço em cada item do carrinho, como um produto de reserva cujo valor varia a cada reserva, pode excluir um produto desse comportamento para que seu preço base seja convertido pela taxa de câmbio:

```php
add_filter( 'mhmcs_use_fixed_price', function ( $use, $product_id, $currency, $price ) {
    return my_plugin_owns_product( $product_id ) ? false : $use;
}, 10, 4 );
```

Argumentos: `bool $use` (padrão `true`), `int $product_id` (produto ou variação), `string $currency` (a moeda em que o preço está sendo calculado) e `float $price` (o preço fixo que seria usado). Apenas um `false` estrito faz a exclusão. O filtro só é consultado quando existe um preço fixo e se aplica em todos os lugares em que o plugin lê um preço fixo: preços da loja, variações, a API REST `wc/v3` e o widget de produto.

Mantenha a resposta estável para um mesmo produto: o WooCommerce armazena em cache a faixa de preços de um produto variável por moeda, e uma resposta alterada só aparece ali depois que esse cache for reconstruído. Não chame `$product->get_price()` a partir do seu callback, porque isso executa este filtro novamente.
