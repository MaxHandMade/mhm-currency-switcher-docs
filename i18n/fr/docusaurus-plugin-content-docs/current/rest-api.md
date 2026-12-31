---
sidebar_position: 12
title: "Référence de l’API REST"
---

# Référence de l’API REST

**Espace de noms :** `mhmcs/v1` · **URL de base :** `/wp-json/mhmcs/v1/`

La plupart des sites n’appellent jamais ces points de terminaison directement — le sélecteur de devise, le widget produit et le mode de compatibilité avec le cache les utilisent tous automatiquement. Ils sont documentés ici pour toute personne qui développe une intégration ou débogue une configuration de cache.

## Points de terminaison publics

### GET `/rates` — supprimé

*Supprimé dans la version 2.1.0.* Le point de terminaison public et non authentifié `/mhmcs/v1/rates` n’existe plus et n’a pas de remplaçant — il dupliquait des informations que la page affiche déjà dans ses prix. Les routes authentifiées `/rates/sync` et `/rates/preview` utilisées par l’écran des réglages ne sont pas concernées.

### POST `/convert`

*Depuis la version 1.1.0.* C’est ce que le navigateur appelle, automatiquement, lorsque le [mode de compatibilité avec le cache](/docs/advanced-settings) est activé — il demande les prix réels des produits marqués sur une page par ailleurs mise en cache dans la devise de base. Envoyez `product_ids` (jusqu’à 50 par requête ; le serveur applique cette limite quoi que vous envoyiez) et, éventuellement, un `currency` ; omettez-le pour laisser le serveur [détecter](/docs/currency-detection) la devise du visiteur à votre place. La réponse renvoie la devise utilisée ainsi que le HTML avec prix pour chaque ID :

```json
{
    "currency": "EUR",
    "detected": false,
    "prices": { "101": "<span class=\"woocommerce-Price-amount amount\">€13,68</span>" }
}
```

`detected` vaut `true` uniquement lorsque le serveur a lui-même déterminé la devise (la géolocalisation a réussi, sans `currency` envoyé dans la requête) — il vaut `false` pour un `currency` explicite, et `false` lorsque la détection n’a rien donné non plus. C’est important, car l’écriture du cookie par le navigateur en dépend : `price-converter.js` n’enregistre le cookie que lorsque `detected: true`, de sorte qu’une détection échouée n’est pas figée sur la devise de base et que la géolocalisation est retentée à la page suivante du visiteur.

Il est non authentifié par conception — les pages qu’il sert sont consultées par des visiteurs déconnectés qui n’ont aucun nonce à envoyer — mais son périmètre est strictement limité : uniquement du HTML produit déjà public, aucune écriture côté serveur, et une limite de débit par adresse de **120 requêtes par minute**, modifiable via le filtre `mhmcs_convert_rate_limit`. Le dépassement de cette limite renvoie `429` avec un en-tête `Retry-After`. Pour l’explication complète de cette conception, consultez la question [« Le nombre d’appels au point de terminaison de conversion est-il limité ? »](/docs/faq) de notre FAQ.

## Points de terminaison d’administration

> Tous nécessitent la capacité `manage_woocommerce`. L’écran des réglages est lui-même un client de ces mêmes routes.

| Méthode | Point de terminaison | Rôle |
|---|---|---|
| GET | `/settings` | Récupérer les réglages de l’extension |
| POST | `/settings` | Enregistrer les réglages de l’extension |
| GET | `/currencies` | Récupérer la devise de base et les devises configurées |
| POST | `/currencies` | Enregistrer les devises |
| POST | `/currencies/confirm-rate` | Marquer un taux manuel enregistré comme correct pour la devise de base actuelle *(2.4.1)* |
| POST | `/rates/sync` | Récupérer et mettre à jour les taux depuis la source |
| GET | `/rates/preview` | Taux brut et taux effectif par devise |
| POST | `/rates/preview` | Idem, pour une configuration soumise (non enregistrée) — n’enregistre rien |
| POST | `/cache-notice/snooze-anomaly` | Reporter la notice d’administration d’anomalie de cache *(2.1.0)* |
| POST | `/cache-notice/snooze-fragments` | Reporter la notice d’administration des fragments de cache *(2.1.0)* |

## Devise dans l’API produits de WooCommerce

Ajoutez un paramètre `currency` aux points de terminaison produits de WooCommerce pour obtenir des prix convertis :

```bash
curl https://yourstore.com/wp-json/wc/v3/products?currency=EUR
```

`price`, `regular_price` et `sale_price` sont renvoyés convertis, et un champ `currency_code` est ajouté. Si vous omettez le paramètre, ou si vous envoyez une devise que votre boutique ne propose pas, la réponse est figée sur votre devise de base — ainsi, la réponse dépend uniquement de la requête, jamais des cookies de l’appelant.

La FAQ complète se trouve sur la page [FAQ](/docs/faq) ; la liste complète des limites connues se trouve
sur la page [Limites connues](/docs/known-limits).
