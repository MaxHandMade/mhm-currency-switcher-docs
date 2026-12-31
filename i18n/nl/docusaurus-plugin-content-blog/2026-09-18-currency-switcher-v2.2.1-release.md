---
slug: currency-switcher-v2.2.1-release
title: "Currency Switcher 2.2.1 — Turks in de plugin, en cachewaarschuwingen die blijven staan"
authors: [maxhandmade]
tags: [release, currency-switcher, translation, cache]
date: 2026-09-18T20:07
---

2.2.1 lost twee dingen op die je kon zien. Op een Turkse site verscheen de plugin in het Engels, en de twee waarschuwingen over cachecompatibiliteit verdwenen steeds en kwamen dan weer terug. Beide zijn opgelost, en na de update hoef je niets te doen.

{/* truncate */}

## De Turkse vertaling wordt met de plugin meegeleverd

Als je de plugin vanaf WordPress.org installeerde, verscheen hij op een Turkse site in het Engels: in het releasepakket ontbraken de gecompileerde vertaalbestanden, en er was geen WordPress.org-taalpakket dat hun plaats kon innemen. Ze zitten weer in het pakket. Op WordPress 6.8 en later is de hele plugin in het Turks. Op 6.6 en 6.7 is het instellingenscherm in het Turks, maar tekst die uit de PHP-code van de plugin komt, zoals het menulabel, blijft in het Engels — zie [Bekende beperkingen](/docs/known-limits). Andere talen kunnen worden toegevoegd op [translate.wordpress.org](https://translate.wordpress.org/projects/wp-plugins/mhm-currency-switcher/).

## Cachewaarschuwingen komen en gaan niet meer

De twee waarschuwingen over cachecompatibiliteit verdwenen vroeger, samen met het uitstel van elke beheerder, zodra een pagina het probleem niet kon laten zien — een klant die de winkelwagen opende, of jij die ingelogd door de winkel bladerde — en bij de volgende paginaweergave kwamen ze weer terug. Elke controle komt nu uit op een van drie antwoorden: het probleem is er, de pagina is schoon, of deze pagina kan het niet zeggen. Een waarschuwing blijft de eerste pagina noemen waarop het probleem werd gezien, en verdwijnt alleen wanneer diezelfde pagina zonder het probleem wordt weergegeven, wanneer die pagina niet meer bestaat, of wanneer je opslaat met cachecompatibiliteit uitgeschakeld. **Uitstellen tot dit verandert** blijft nu staan, en beide waarschuwingen vermelden wanneer ze verdwijnen. Hoe elke waarschuwing werkt, staat beschreven in de [FAQ](/docs/faq).

[2.2.1 op GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.2.1)
