---
sidebar_position: 12.5
title: "Para desarrolladores"
slug: /developers
---

# Para desarrolladores

*Desde la 2.4.0.* El plugin ofrece cuatro funciones globales para otros plugins que necesiten convertir un importe desde la moneda base de la tienda, y un filtro para plugins que ponen precio a los productos por su cuenta. Solo existen mientras WooCommerce está activo.

La garantía es esta: `mhmcs_convert()` usa el mismo tipo de cambio, recargo y regla de redondeo que la tienda usa para una línea del carrito. No garantiza resultados de coma flotante idénticos bit a bit, y la cantidad, los impuestos y el redondeo de totales propio de WooCommerce quedan en tu propia fórmula. La API convierte un importe; no sabe nada del [precio fijo por producto](/docs/fixed-prices) de un producto.

## Las cuatro funciones

```php
mhmcs_convert( float $amount, string $to ): float
mhmcs_can_convert( string $to ): bool
mhmcs_get_rate( string $to ): float
mhmcs_get_decimals( string $currency ): int
```

A los códigos de moneda se les quitan los espacios y se pasan a mayúsculas. Un código que no tenga tres letras se trata como una moneda desconocida.

- `mhmcs_convert()` convierte un importe en moneda base a la moneda de destino, con el tipo de cambio efectivo (recargo incluido) y la regla de redondeo de la moneda. La moneda base devuelve el importe sin cambios y cero devuelve `0.0`. El resultado no se redondea a los decimales de la moneda; usa `mhmcs_get_decimals()` para eso.
- `mhmcs_can_convert()` indica si se puede convertir a la moneda. Es verdadero para la moneda base y, en otro caso, solo para una moneda que esté configurada, activada y tenga un tipo de cambio utilizable. Nunca lanza excepciones.
- `mhmcs_get_rate()` devuelve el tipo de cambio efectivo (recargo incluido) que el plugin registra en un pedido como `_mhmcs_exchange_rate`. La moneda base es `1.0`.
- `mhmcs_get_decimals()` devuelve con cuántos decimales se muestran los precios de la moneda: el ajuste propio de la moneda (0 incluido), o la opción `woocommerce_price_num_decimals` de WooCommerce cuando la moneda no tiene ninguno y para la moneda base. Una moneda configurada pero desactivada sigue respondiendo, porque los decimales son un dato de formato, no un permiso para vender.

## Excepciones

`mhmcs_convert()`, `mhmcs_get_rate()` y `mhmcs_get_decimals()` lanzan `MhmCurrencySwitcher\Api\ConversionUnavailable` (una `RuntimeException`, no final, para que puedas simularla en las pruebas) cuando no se puede usar la moneda. `get_reason()` devuelve el motivo:

| Motivo | Significado |
|---|---|
| `unknown_currency` | El código no está configurado o no es un código de tres letras. |
| `disabled` | La moneda está configurada pero no activada. |
| `no_usable_rate` | El tipo de cambio es cero o inferior, o el recargo lleva el tipo de cambio efectivo a ese valor. |
| `not_finite` | El importe convertido es infinito o no es un número. |
| `stale_base` | *Desde la 2.4.1.* El tipo de cambio se introdujo, o se sincronizó por última vez, respecto a una moneda base anterior. No se usa hasta que se sincronice de nuevo o se confirme, porque daría un importe incorrecto. |

El conjunto de motivos es abierto. Una versión posterior puede añadir motivos, así que trata un motivo que no conozcas como un simple «no se puede convertir». El mensaje está en inglés, está pensado para desarrolladores y solo contiene un código normalizado de tres letras, nunca datos arbitrarios del llamante.

`mhmcs_convert()` también lanza `InvalidArgumentException` cuando el importe es negativo, `NAN` o `INF`. `mhmcs_get_decimals()` lanza `unknown_currency` para una moneda que se ha eliminado de la lista, así que captúrala si consultas los decimales de la moneda de un pedido antiguo.

## Detectar la API

Las funciones se definen en `plugins_loaded` con prioridad 10. Comprueba si existen con prioridad 11 o posterior; antes, `function_exists()` devuelve false y parece que el plugin no estuviera presente.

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

En una integración real, la llamada va donde necesites el importe, no dentro de la función de retorno de `plugins_loaded`; la función de retorno de arriba solo muestra la detección y la prioridad.

## Importes, tipos de cambio y redondeo

- `$amount` es un float. Los precios de WooCommerce son cadenas, así que conviértelos tú mismo con `(float) $product->get_price()`. Desde un archivo que declare `strict_types=1`, pasar una cadena provoca un `TypeError`.
- Pasa el importe base como un float con 6 decimales como máximo. Así es como la tienda entrega a una línea del carrito su precio base, y es el camino que describe la garantía del plugin.
- Se rechaza un importe negativo. Convierte su valor absoluto y vuelve a poner el signo tú mismo, como hace el plugin con los recargos.
- El tipo de cambio es informativo. `mhmcs_convert()` no siempre es `amount × mhmcs_get_rate()`, porque encima se aplica la regla de redondeo de la moneda. Usa `mhmcs_convert()` para obtener un importe.
- Dentro de una misma petición, una sincronización de tipos de cambio puede cambiar el tipo de cambio entre dos llamadas. Si necesitas que varios importes concuerden, haz las llamadas una tras otra.

## ¿API de conversión o el filtro `mhmcs_should_convert`?

Responden a preguntas distintas. `mhmcs_can_convert( 'EUR' )` pregunta «¿puede esta tienda vender en EUR?», lo que depende solo de la lista de monedas y sus tipos de cambio. El filtro `mhmcs_should_convert` pregunta «¿deben convertirse los precios de esta petición?», lo que depende de la petición (administración, REST, modo de caché). La API ignora la cookie del visitante y el contexto de la petición; siempre responde para la tienda.

## Límites

- Multisitio: no se admite llamar a la API después de `switch_to_blog()`. El plugin carga la lista de monedas una vez por petición, así que sigue describiendo el sitio en el que empezó la petición.
- Si se cambia la moneda base de la tienda en WooCommerce, la API sigue la regla actual de la tienda para la nueva moneda base. Desde la 2.4.1, una moneda cuyo tipo de cambio sigue basado en la moneda base anterior no está disponible (`stale_base`) hasta que ese tipo se sincronice o se confirme respecto a la nueva; consulta [Cuando cambia la moneda base de tu tienda](/docs/managing-currencies#base-currency-change).
- La moneda base es la opción `woocommerce_currency` leída con `get_option()`, así que se aplica un filtro `option_woocommerce_currency`. `get_woocommerce_currency()` es la moneda que se está mostrando, que en una página almacenable en caché es la moneda base aunque el visitante haya elegido otra moneda.

## El filtro `mhmcs_use_fixed_price`

Un [precio fijo por producto](/docs/fixed-prices) sustituye al precio convertido. Un plugin que establece por su cuenta el precio de cada línea del carrito, como un producto de reserva cuyo importe varía en cada reserva, puede excluir un producto para que su precio base se convierta con el tipo de cambio:

```php
add_filter( 'mhmcs_use_fixed_price', function ( $use, $product_id, $currency, $price ) {
    return my_plugin_owns_product( $product_id ) ? false : $use;
}, 10, 4 );
```

Argumentos: `bool $use` (por defecto `true`), `int $product_id` (producto o variación), `string $currency` (la moneda en la que se pone el precio) y `float $price` (el precio fijo que se usaría). Solo un `false` estricto excluye el producto. El filtro solo se consulta cuando existe un precio fijo, y se aplica dondequiera que el plugin lea un precio fijo: precios de la tienda, variaciones, la API REST de `wc/v3` y el widget de producto.

Mantén la respuesta estable para cada producto: WooCommerce guarda en caché el rango de precios de un producto variable por moneda, y una respuesta modificada solo se refleja ahí cuando se reconstruye esa caché. No llames a `$product->get_price()` desde tu función de retorno, porque vuelve a ejecutar este filtro.
