---
slug: currency-switcher-v2.4.0-release
title: "Currency Switcher 2.4.0: una API de conversión para otros plugins"
authors: [maxhandmade]
tags: [release, currency-switcher]
date: 2026-12-05T12:00
---

La versión 2.4.0 permite que otros plugins conviertan importes con los tipos de cambio de tu propia tienda y que excluyan un producto de su precio fijo. Al pagar un pedido existente, ahora se mantiene la moneda en la que se realizó el pedido. No hay nada que configurar.

{/* truncate */}

## Una API de conversión para otros plugins

Un plugin que muestra o cobra sus propios importes, como un plugin de reservas o de alquiler, ahora puede convertirlos con cuatro funciones: `mhmcs_convert()`, `mhmcs_can_convert()`, `mhmcs_get_rate()` y `mhmcs_get_decimals()`. `mhmcs_convert()` usa el mismo tipo de cambio, recargo y regla de redondeo que tu tienda aplica a una línea del carrito, de modo que el importe que muestra otro plugin coincide con lo que cobra el carrito. Una moneda en la que no se puede vender se rechaza indicando un motivo, en lugar de devolver una cifra incorrecta. Tienes los detalles en la nueva página [Para desarrolladores](/docs/developers).

## Otro plugin puede excluir un producto de su precio fijo

Un [precio fijo por producto](/docs/fixed-prices) sustituye al precio convertido. Eso es lo correcto para un producto normal, pero no para un producto cuyo importe establece otro plugin en cada línea del carrito, como una reserva cuyo precio varía en cada reserva. El nuevo filtro `mhmcs_use_fixed_price` permite a ese plugin indicar «convierte el precio de este producto con el tipo de cambio». No cambia nada a menos que un plugin use el filtro.

## Al pagar un pedido existente se mantiene su moneda

Cuando un pedido que ya existe se paga a través de la finalización de compra por bloques, por ejemplo desde un enlace de pago abierto en otro dispositivo o un pedido que otro plugin ha creado en una moneda concreta, el plugin registraba en él la moneda del visitante que pagaba. La moneda y el tipo de cambio registrados en el pedido podían entonces no coincidir con sus totales. Ahora el pedido mantiene la moneda en la que se realizó. La finalización de compra normal no cambia.

## También en esta versión

La pestaña Acerca de ahora indica los cuatro idiomas en los que está escrita esta documentación: inglés, turco, alemán y español.

[2.4.0 en GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.4.0)
