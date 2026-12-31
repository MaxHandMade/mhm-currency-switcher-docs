---
slug: currency-switcher-v2.4.1-release
title: "Currency Switcher 2.4.1 — plus de prix erronés après un changement de devise de base"
authors: [maxhandmade]
tags: [release, currency-switcher]
date: 2026-12-17T12:00
---

La version 2.4.1 protège vos prix lorsque la devise de base de la boutique change : une devise dont le taux se rapporte encore à l’ancienne devise de base est masquée jusqu’à la mise à jour de ce taux. L’extension est également testée avec WordPress 7.2.

{/* truncate */}

## Une devise dont le taux est obsolète est masquée au lieu d’être affichée avec un prix erroné

Chaque taux de change repose sur la devise de base de votre boutique. Si vous changiez la devise de base dans WooCommerce, les anciens taux restaient utilisés jusqu’à leur mise à jour, et les prix convertis étaient erronés entre-temps. Désormais, chaque taux mémorise sa devise de base. Lorsque la devise de base change, l’extension masque chaque devise dont le taux se rapporte à l’ancienne, et les visiteurs voient les prix dans la nouvelle devise de base. Les commandes existantes ne sont pas concernées.

Les taux automatiques réapparaissent grâce à une synchronisation qui s’exécute d’elle-même peu après le changement, ou immédiatement lorsque vous cliquez sur **Synchroniser les taux maintenant**. Les taux manuels réapparaissent lorsque vous saisissez le nouveau taux, ou lorsque vous confirmez en un clic que la valeur est déjà correcte. Une notification dans l’administration et l’onglet **Gérer les devises** indiquent ce qui est en attente. La marche à suivre est décrite dans [Lorsque la devise de base de votre boutique change](/docs/managing-currencies#base-currency-change).

## Avant de mettre à jour

- **Si vous avez changé votre devise de base auparavant et qu’aucune synchronisation n’a eu lieu depuis,** vos devises automatiques sont masquées juste après la mise à jour. Leurs prix étaient déjà erronés. Cliquez sur **Synchroniser les taux maintenant** pour les faire réapparaître.
- **Si vous l’avez changée sous la version 2.4.0 et qu’une synchronisation a eu lieu depuis,** vérifiez vous-même vos taux manuels. L’extension ne peut pas savoir qu’ils ont été saisis par rapport à l’ancienne devise de base. Consultez [Limites connues](/docs/known-limits#manual-rates-before-241).

Si vous n’avez jamais changé votre devise de base, rien ne change en apparence.

## Pour les développeurs

L’[API de conversion](/docs/developers) signale une telle devise comme indisponible avec le nouveau motif `stale_base`. Si votre extension traite déjà un motif inconnu comme « conversion impossible », vous n’avez rien à modifier.

[La version 2.4.1 sur GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.4.1)
