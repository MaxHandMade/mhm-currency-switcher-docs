---
slug: currency-switcher-v2.2.0-release
title: "Currency Switcher 2.2.0 — Les adresses IP des visiteurs ne quittent plus votre serveur"
authors: [maxhandmade]
tags: [release, currency-switcher, privacy, geolocation]
date: 2026-09-07T13:25
---

La version 2.2.0 est un correctif de confidentialité. Sur une boutique sans base de données MaxMind locale, la géolocalisation pouvait envoyer l’adresse IP de chaque nouveau visiteur à un service de géolocalisation distant. Ce n’est plus possible. La géolocalisation est également désactivée par défaut sur les nouvelles installations. Si vous l’utilisez, lisez la dernière section : sur certaines boutiques, elle nécessite désormais un réglage pour continuer à fonctionner.

{/* truncate */}

## Ce qui a changé

Pour détecter la devise d’un visiteur, l’extension demande à WooCommerce dans quel pays se trouve le visiteur. Lorsque WooCommerce ne disposait d’aucune base de données MaxMind locale, cette requête pouvait se rabattre sur un service de géolocalisation distant, qui recevait l’adresse IP du visiteur. Le code de la boutique de WooCommerce lui-même désactive ce repli ; cette extension appelait la même fonction avec ses valeurs par défaut, si bien que, pour cette fonctionnalité, le repli restait actif. La version 2.2.0 le désactive également. La détection utilise désormais uniquement l’en-tête de pays de CloudFlare ou une base de données MaxMind sur votre propre serveur — **aucune donnée concernant le visiteur ne quitte votre serveur**.

## La géolocalisation est désactivée sur les nouvelles installations

Déterminer le pays d’un visiteur à partir de son adresse IP constitue un traitement de données ; sur une nouvelle installation, c’est donc désormais une fonctionnalité que vous activez délibérément, dans l’onglet **Avancé**. **Les boutiques mises à jour conservent le réglage qu’elles avaient déjà** — rien n’est désactivé à votre place.

## ⚠️ Si vous utilisez la géolocalisation sans CloudFlare ni MaxMind

La détection ne trouvera désormais plus rien au lieu d’interroger un service distant, et les visiteurs conservent votre devise de base jusqu’à ce qu’ils en choisissent une. Pour conserver cette fonctionnalité, ajoutez une clé de licence MaxMind GeoLite2 gratuite dans **WooCommerce > Réglages > Intégration > Géolocalisation MaxMind**. WooCommerce télécharge alors la base de données et la tient à jour, et chaque recherche s’effectue sur votre propre serveur. L’onglet Avancé indique désormais ce dont la géolocalisation a besoin, qu’elle soit activée ou non. Détails : [Réglages avancés](/docs/advanced-settings) et [Détection de la devise](/docs/currency-detection).

[La version 2.2.0 sur GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/releases/tag/v2.2.0)
