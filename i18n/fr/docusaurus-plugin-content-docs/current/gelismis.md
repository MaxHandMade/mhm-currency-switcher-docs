---
sidebar_position: 5
title: "Paramètres avancés"
slug: /advanced-settings
---

# Paramètres avancés

**WooCommerce > MHM Currency > Avancé**

Cet onglet regroupe quatre paramètres.

## Détection par géolocalisation

| Paramètre | Rôle |
|---|---|
| **Activer la détection de la devise par géolocalisation** | Détecte le pays du visiteur et affiche la devise correspondante |

La détection du pays interroge deux sources, dans l’ordre, et **aucune d’elles n’envoie la moindre information sur le visiteur en dehors de votre serveur** (les taux de change sont une question distincte — voir Mises à jour automatiques des taux ci-dessous) :

1. **CloudFlare (source principale)** — si votre site est derrière CloudFlare, le code pays est lu dans l’en-tête `CF-IPCountry`. Aucune configuration n’est nécessaire, et c’est rapide. Les codes de pays inconnu et de nœud de sortie Tor sont ignorés.
2. **Base de données MaxMind locale (solution de repli)** — en l’absence d’en-tête CloudFlare, c’est le fichier de base de données GeoIP MaxMind de WooCommerce, **stocké sur votre propre serveur**, qui est interrogé. Cela nécessite une clé de licence gratuite, à saisir dans **WooCommerce > Réglages > Intégration > Géolocalisation MaxMind**.

**Si aucune des deux n’est disponible :** la détection ne trouve rien, et le visiteur voit la devise de base jusqu’à ce qu’il en choisisse une lui-même. Aucun tiers n’est sollicité. L’onglet Avancé l’indique directement sous le paramètre, que celui-ci soit activé ou non.

> **Modifié dans la version 2.2.0.** Les versions précédentes appelaient la fonction `geolocate_ip()` de WooCommerce avec ses arguments par défaut. Sur une boutique sans base de données MaxMind, cela envoyait l’adresse IP de chaque nouveau visiteur à un service de géolocalisation distant. La version 2.2.0 supprime cette solution de repli. Si vous utilisiez la géolocalisation sans CloudFlare ni base de données MaxMind, elle ne trouve désormais plus rien — ajoutez une clé de licence MaxMind gratuite pour la rétablir. WooCommerce télécharge le fichier de base de données depuis MaxMind et l’actualise selon un calendrier ; cette requête transmet votre clé de licence, jamais l’adresse d’un visiteur, et toutes les recherches ultérieures s’effectuent sur votre propre serveur.

**Configurer la base de données MaxMind (gratuite) :**

1. Créez un compte MaxMind et finalisez l’inscription à **GeoLite2**.
2. Générez une clé de licence dans **Manage License Keys**.
3. Collez la clé dans **WooCommerce > Réglages > Intégration > Géolocalisation MaxMind** et enregistrez.
4. WooCommerce télécharge la base de données dans un dossier `woocommerce_uploads/` situé dans le répertoire des téléversements de votre site — sur un site unique standard, il s’agit de `wp-content/uploads/woocommerce_uploads/` ; sur un sous-site multisite, ou lorsque l’emplacement des téléversements a été personnalisé, il s’agit du répertoire des téléversements propre à ce site. Le nom du fichier commence volontairement par un préfixe imprévisible, afin que son adresse ne puisse pas être devinée depuis l’extérieur — ne le cherchez pas à la racine du répertoire des téléversements.

**Fonctionnement :**

1. La détection ne s’exécute que si le visiteur n’a pas encore de cookie de devise.
2. Le code pays est associé à une devise.
3. Si cette devise n’est pas **activée** dans votre boutique, la détection est considérée comme un échec et la devise de base est utilisée.
4. En cas de détection réussie, un cookie est enregistré afin que la détection ne s’exécute plus sur les pages suivantes.
5. Si le visiteur choisit une autre devise dans le sélecteur, ce choix est enregistré dans le cookie et prime désormais sur la géolocalisation.

## Mises à jour automatiques des taux

Les taux peuvent être mis à jour automatiquement grâce au système de tâches planifiées de WordPress (WP-Cron).

| Option | Effet |
|---|---|
| **Manuelle uniquement** | Aucune mise à jour automatique ; la tâche planifiée est supprimée |
| **Toutes les heures** | Mise à jour une fois par heure |
| **Deux fois par jour** | Mise à jour deux fois par jour |
| **Tous les jours** | Mise à jour une fois par jour |

Modifier l’intervalle supprime la tâche planifiée existante et la reprogramme. Désactiver l’extension supprime entièrement la tâche.

WP-Cron n’est pas un véritable cron système — il ne se déclenche qu’en présence de trafic entrant. Sur un site peu fréquenté, faites pointer la crontab de votre serveur vers `wp-cron.php` afin que les mises à jour continuent de s’exécuter selon le calendrier prévu.

Les sources de taux ne nécessitent aucune clé d’API ; cet onglet ne comporte donc ni sélecteur de fournisseur ni champ de clé.

## Mode de compatibilité avec le cache

*Depuis la version 1.1.0.*

Un cache de pages stocke le HTML produit par votre serveur pour la première personne qui l’a demandé. Lorsque les prix sont convertis côté serveur, cela signifie que la devise du premier visiteur est celle servie à tous les visiteurs suivants.

Le **mode de compatibilité avec le cache**, activé par défaut, évite ce problème : pour les visiteurs non connectés, toutes les pages publiques, à l’exception des pages du panier, de validation de commande et du compte — pages de boutique, de catégorie et de produit comprises —, sont toujours générées dans votre **devise de base**, de sorte que la même page en cache est correcte pour tout le monde. Le navigateur convertit ensuite les prix affichés, une fois la page chargée, au moyen d’une requête adressée à cette extension. Si un thème ou une extension définit la constante de panier de WooCommerce sur toutes les pages, ce mécanisme ne s’applique plus — l’extension vous en avertit dans l’administration ; consultez la [FAQ](/docs/faq).

Cette séparation est volontaire : seuls les prix *affichés* sont convertis dans le navigateur. Le panier, la validation de commande, les totaux de commande, les e-mails de commande et l’API REST de WooCommerce sont toujours calculés côté serveur, dans la devise réellement choisie par le client — le montant débité ne peut donc pas être modifié depuis le navigateur.

| Paramètre | Rôle |
|---|---|
| **Mettre en cache les pages dans la devise de base** | Désactiver ce paramètre rétablit la conversion des prix côté serveur, comme avant la version 1.1.0 — ce qui ne fonctionne pas bien avec une extension de cache de pages. Dans tous les cas, le panier, la validation de commande et les totaux de commande sont toujours convertis côté serveur. |

Désactiver ce mode ne rétablit pas exactement le comportement de la version 1.0.0 — les correctifs concernant l’administration, l’API REST et les tâches planifiées restent actifs dans les deux modes.

## Ce qui se passe lors de la suppression de l’extension

*Depuis la version 1.3.0.*

| Paramètre | Rôle |
|---|---|
| **Supprimer toutes les données lors de la suppression de l’extension** | Désactivé par défaut. S’il reste désactivé, vos réglages ainsi que la devise et le taux de change enregistrés sur chaque commande sont conservés lors de la suppression de l’extension. |

Ces enregistrements par commande constituent la seule base de l’historique des ventes multidevises et ne peuvent pas être
reconstitués par la suite ; c’est pourquoi le choix destructeur est celui que vous devez faire
délibérément, et non celui qui s’applique par défaut. Désactiver l’extension ne supprime jamais
rien ; seule sa suppression le fait, et uniquement si ce paramètre est activé.

Sur un réseau multisite, ce paramètre efface les données du site depuis lequel l’extension est supprimée.

La FAQ complète se trouve sur la page [FAQ](/docs/faq) ; la liste complète des limites connues se trouve
sur la page [Limites connues](/docs/known-limits).
