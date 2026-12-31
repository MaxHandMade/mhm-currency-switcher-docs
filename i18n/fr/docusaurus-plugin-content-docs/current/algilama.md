---
sidebar_position: 9
title: "Détection de la devise"
slug: /currency-detection
---

# Détection de la devise

Toutes les surfaces du site qui affichent des prix — rendu des pages, panier, point de terminaison de conversion — déterminent la devise du visiteur au moyen de la même chaîne en quatre étapes, dans cet ordre :

1. **Cookie** — priorité la plus élevée.
2. **Paramètre d’URL** (`?currency=EUR`).
3. **Géolocalisation** — uniquement lorsqu’elle est activée dans les [réglages avancés](/docs/advanced-settings).
4. **Devise de base** — la solution de repli.

Un code trouvé à n’importe quelle étape est écarté (et la chaîne passe à l’étape suivante), sauf s’il s’agit de la devise de base de la boutique ou d’une devise que vous avez activée. Cette règle n’a qu’une seule implémentation, partagée par tous les appelants — aucune page ni aucun point de terminaison n’en possède sa propre copie qui pourrait s’en écarter discrètement.

## Cookie

Ce cookie est écrit à **trois** endroits distincts — si un visiteur reste bloqué sur la mauvaise devise, la solution dépend de l’endroit concerné :

1. **Sélection dans le sélecteur.** Lorsqu’un visiteur choisit une devise dans la liste déroulante, le navigateur (`switcher.js`) écrit lui-même le cookie.
2. **Géolocalisation, côté serveur.** `detect_from_geolocation()` met en file d’attente ce qu’il trouve, et `prime_currency_cookie()` — accroché à `template_redirect`, priorité 0 — l’écrit dans le cookie, **sauf si le rendu en cours est sur le point d’être stocké par un cache de page.** Lors d’un rendu pouvant être mis en cache (mode de compatibilité avec le cache activé, visiteur déconnecté, toute page front-end autre que la page du panier, de validation de commande ou du compte — et pas une page sur laquelle un thème ou une extension définit la constante de panier de WooCommerce, voir la [FAQ](/docs/faq)), cette écriture est volontairement ignorée : l’effectuer à ce moment-là figerait la devise géolocalisée d’un visiteur dans le HTML mis en cache et la servirait à toutes les personnes qui chargeraient ensuite cette page.
3. **Géolocalisation, côté client.** Précisément lors des rendus pouvant être mis en cache pour lesquels l’étape 2 s’abstient, le navigateur appelle lui-même le [point de terminaison de conversion](/docs/rest-api) ; si la réponse renvoie `detected: true`, c’est `price-converter.js` qui écrit le cookie. Les étapes 2 et 3 sont complémentaires et ne se chevauchent pas — pour un rendu donné, une seule d’entre elles se déclenche.

Les trois écrivent les mêmes attributs (30 jours, `path=/`, `SameSite=Lax`, `Secure` en HTTPS uniquement) — volontairement synchronisés entre deux scripts distincts et le côté PHP, car un seul attribut désaccordé suffit pour que le choix d’un visiteur cesse silencieusement d’être conservé dans un mode mais pas dans les autres.

| Propriété | Valeur |
|---|---|
| Nom | `mhmcs_currency` |
| Durée de vie | 30 jours |
| Chemin | `/` (tout le site) |
| Secure | Oui, sur les sites en HTTPS |
| SameSite | Lax |
| HttpOnly | Non |

## Paramètre d’URL

Ajouter `?currency=EUR` à un lien choisit une devise pour l’affichage de cette page :

```
https://yourstore.com/product-page/?currency=EUR
https://yourstore.com/shop/?currency=USD
```

Pratique pour les liens de campagne. Il est en **lecture seule** pour cette requête — il n’écrit volontairement aucun cookie, de sorte qu’au chargement de page suivant, le visiteur revient à ce qu’indique le cookie (ou la géolocalisation), et non le paramètre. Si un cookie est déjà défini, le paramètre n’a aucun effet, puisque le cookie est vérifié en premier. Utilisez le sélecteur lui-même si vous souhaitez qu’un choix soit conservé.

## Géolocalisation

Ne s’exécute que si elle est activée, et uniquement lorsqu’aucun cookie n’existe encore. Consultez les [réglages avancés](/docs/advanced-settings) pour l’ordre de recherche CloudFlare/MaxMind et pour ce qui se passe lorsqu’aucun pays ne peut être déterminé.

## Devise de base

La solution de repli lorsqu’aucune des étapes ci-dessus n’a produit de devise utilisable — c’est-à-dire la devise de base définie dans WooCommerce.

## Une exception : le point de terminaison de conversion

La requête [`POST /convert`](/docs/rest-api) effectuée côté navigateur par le mode de compatibilité avec le cache passe par cette même chaîne, mais avec l’écriture du cookie et la géolocalisation toutes deux désactivées pour cette seule requête — dans ce mode, c’est le navigateur qui gère le cookie, et une écriture côté serveur à ce moment-là entrerait en concurrence avec lui.
