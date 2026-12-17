---
slug: currency-switcher-v2.4.1-release
title: "Currency Switcher 2.4.1: sin precios incorrectos al cambiar la moneda base"
authors: [maxhandmade]
tags: [release, currency-switcher]
date: 2026-12-17T12:00
---

La versión 2.4.1 protege tus precios cuando cambia la moneda base de la tienda: una moneda cuyo tipo de cambio sigue perteneciendo a la anterior se oculta hasta que se actualice ese tipo. Además, el plugin está probado con WordPress 7.2.

{/* truncate */}

## Una moneda con un tipo de cambio desactualizado se oculta en lugar de mostrar un precio incorrecto

Cada tipo de cambio se basa en la moneda base de tu tienda. Si cambiabas la moneda base en WooCommerce, los tipos antiguos se seguían usando hasta que se actualizaban y, mientras tanto, los precios convertidos eran incorrectos. Ahora cada tipo recuerda su moneda base. Cuando esta cambia, el plugin oculta todas las monedas cuyo tipo pertenece a la anterior y los visitantes ven los precios en la nueva moneda base. Los pedidos existentes no se ven afectados.

Los tipos automáticos vuelven con una sincronización que se ejecuta por sí sola poco después del cambio, o al momento si haces clic en **Sincronizar tipos de cambio ahora**. Los manuales vuelven cuando introduces el nuevo tipo o confirmas con un clic que el número ya es correcto. Un aviso en la administración y la pestaña **Gestionar monedas** muestran qué queda pendiente. Los pasos están en [Cuando cambia la moneda base de tu tienda](/docs/managing-currencies#base-currency-change).

## Antes de actualizar

- **Si cambiaste la moneda base hace tiempo y desde entonces no se ha ejecutado ninguna sincronización,** tus monedas con tipo automático se ocultan justo después de actualizar. Sus precios ya eran incorrectos. Haz clic en **Sincronizar tipos de cambio ahora** para recuperarlas.
- **Si la cambiaste mientras usabas la 2.4.0 y desde entonces se ha ejecutado una sincronización,** revisa tú mismo los tipos manuales. El plugin no puede saber que se introdujeron respecto a la moneda base anterior. Consulta [Límites conocidos](/docs/known-limits#manual-rates-before-241).

Si nunca has cambiado la moneda base, no verás ninguna diferencia.

## Para desarrolladores

La [API de conversión](/docs/developers) indica que esa moneda no está disponible con el nuevo motivo `stale_base`. Si tu plugin ya trata un motivo desconocido como «no se puede convertir», no tienes que cambiar nada.

[2.4.1 en GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.4.1)
