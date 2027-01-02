---
slug: currency-switcher-v2.5.0-release
title: "Currency Switcher 2.5.0: tipos de cambio pequeños más exactos y cinco idiomas nuevos"
authors: [maxhandmade]
tags: [release, currency-switcher]
date: 2027-01-02T12:00
---

La versión 2.5.0 hace más exactos los tipos de cambio pequeños, muestra qué hace realmente un recargo fijo y añade cinco idiomas. También suben las versiones mínimas, así que lee primero la sección siguiente.

{/* truncate */}

## Antes de actualizar

La versión 2.5.0 necesita **WordPress 7.0, WooCommerce 11.1 y PHP 8.2** o posterior.

- **Con una versión anterior de WordPress o PHP,** WordPress no instala la actualización. Tu versión actual sigue funcionando.
- **Con una versión anterior de WooCommerce,** actualiza primero WooCommerce y después este plugin.

## Los tipos de cambio pequeños son más exactos

Si la moneda base de tu tienda es débil, sus tipos de cambio son números pequeños, y la fuente solo da unas tres cifras para ellos. Con la lira turca como base, una lira llegaba como 0,0193 dólares estadounidenses en lugar de 0,01933. Ahora el plugin pide también la tabla en dólares y calcula a partir de ella las cifras que faltan. No tienes que configurar nada; la próxima sincronización lo hace. Consulta [Gestionar monedas](/docs/managing-currencies).

## Mira qué hace un recargo fijo

Un recargo fijo se suma al tipo de cambio, no al precio. Con un tipo de cambio pequeño, la diferencia es grande: un recargo de 1 sobre un tipo de cambio de 0,0193 multiplica los precios aproximadamente por 53. **Gestionar monedas** muestra ahora la suma debajo del recargo y te avisa cuando los precios suben mucho. El cálculo en sí no ha cambiado.

## Cinco idiomas más

El plugin viene ahora también en francés, italiano, portugués de Brasil, neerlandés y polaco. Son traducciones automáticas que aún no ha revisado ningún hablante nativo. Puedes proponer correcciones en [translate.wordpress.org](https://translate.wordpress.org/projects/wp-plugins/mhm-currency-switcher/).

## Correcciones

- Después de cambiar la moneda base, un producto con variaciones podía seguir mostrando su rango de precios anterior. El carrito siempre cobró el precio correcto.
- En el menú de Storefront, la lista de monedas podía abrirse fuera de la pantalla.
- En el menú de Astra, la lista de monedas era varias veces más alta de lo debido.
- En el móvil, la última pestaña de ajustes quedaba fuera de la pantalla.

[2.5.0 en GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.5.0)
