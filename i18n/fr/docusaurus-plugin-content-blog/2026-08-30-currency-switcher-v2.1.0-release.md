---
slug: currency-switcher-v2.1.0-release
title: "Currency Switcher 2.1.0 — Sur WordPress.org, avec un seul préfixe partout"
authors: [maxhandmade]
tags: [release, currency-switcher, css, rest-api]
date: 2026-08-30T15:27
---

MHM Currency Switcher est désormais référencé sur WordPress.org, et la version 2.1.0 est celle avec laquelle il y est arrivé — WordPress propose dorénavant ses mises à jour comme pour n’importe quelle autre extension. Cette version achève également un nettoyage des noms qui modifie trois éléments sur lesquels du code personnalisé peut s’appuyer : si vous avez écrit du CSS, du JavaScript ou du PHP ciblant l’extension, lisez la première section avant de mettre à jour.

{/* truncate */}

## Avant de mettre à jour : trois éléments ont changé de nom ou de forme

**Classes CSS.** Toutes les classes utilisées par le sélecteur ont changé de préfixe, de `mhm-cs-` à `mhmcs-` : `.mhm-cs-switcher` devient `.mhmcs-switcher`, `.mhm-cs-dropdown` devient `.mhmcs-dropdown`, et ainsi de suite pour chaque classe. Aucun alias n’est conservé pour les anciens noms : le CSS ou le JavaScript personnalisé qui les cible cesse donc de fonctionner dès la mise à jour. La liste complète figure sur la page [Classes CSS](/docs/css).

**La source de secours des taux de change.** Lorsque la source de taux principale est injoignable, l’extension effectue désormais une seule requête vers le flux de référence quotidien de la Banque centrale européenne. La chaîne en deux étapes ajoutée dans la version 2.0.0 — Currency API, puis Frankfurter — a été supprimée. La couverture ne change pas, environ trente devises, car la BCE constituait déjà la dernière étape de l’ancienne chaîne. Si votre code filtre l’adresse de secours, l’argument `$source` du filtre `mhmcs_fallback_rates_url` vaut désormais toujours `ecb`. Consultez [Gérer les devises](/docs/managing-currencies).

**Le point de terminaison public des taux.** La route REST non authentifiée `GET /mhmcs/v1/rates` a été supprimée ; elle répétait ce que la page affiche déjà dans ses prix. Les routes authentifiées utilisées par l’écran des réglages ne sont pas concernées. Consultez la [référence de l’API REST](/docs/rest-api).

## Des notifications plus discrètes, au bon endroit

- Les deux avertissements de compatibilité avec le cache peuvent être mis en veille. La mise en veille ne masque un avertissement que pour le problème détecté à ce moment-là : si un nouveau problème de cache, différent, apparaît plus tard, l’avertissement réapparaît au lieu de rester muet définitivement. *Par la suite : dans la version 2.2.1, une mise en veille dure jusqu’à ce que l’avertissement disparaisse — consultez les [notes de la version 2.2.1](/blog/currency-switcher-v2.2.1-release).*
- La notification signalant l’absence de WooCommerce et les deux avertissements de cache n’apparaissent désormais que sur les écrans concernés, et non plus sur tous les écrans d’administration, et uniquement pour les personnes en mesure d’agir : les utilisateurs pouvant activer des extensions pour la première, les utilisateurs pouvant gérer WooCommerce pour les deux autres.

## Également dans cette version

- La migration des réglages destinée aux installations jamais mises à jour au-delà de la version de 2026-03 a été supprimée, de même que les branches correspondantes pour les anciennes options dans la routine de désinstallation. Aucune version publiée depuis la 1.0.0 (2026-07) n’est concernée.
- Les derniers noms `mhm-cs-`, `mhm_cs_` et `mhm_currency_switcher_` restant dans l’extension ont été renommés avec le préfixe `mhmcs`.
- Le paquet de la version n’inclut plus les fichiers de traduction compilés. *Par la suite : la version 2.2.1 réintègre la traduction turque dans l’extension — consultez les [notes de la version 2.2.1](/blog/currency-switcher-v2.2.1-release).*

[La version 2.1.0 sur GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.1.0)
