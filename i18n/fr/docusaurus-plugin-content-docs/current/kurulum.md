---
sidebar_position: 2
title: "Installation"
slug: /installation
---

# Installation et prérequis

## Prérequis

| Prérequis | Version minimale |
|---|---|
| WordPress | 7.0 |
| PHP | 8.2 |
| WooCommerce | 11.1 |

Avec une version plus ancienne de WordPress ou de PHP, WordPress n’installe pas la mise à jour et votre version actuelle continue de fonctionner. Avec une version plus ancienne de WooCommerce, mettez WooCommerce à jour avant cette extension.

Cette page est la seule de ce site à indiquer ces versions minimales — consultez-les ici, et non ailleurs.

## Installer l’extension

1. Téléversez le dossier `mhm-currency-switcher` dans `/wp-content/plugins/`, ou installez l’extension directement depuis l’écran des extensions de WordPress.
2. Activez-la depuis le menu **Extensions**.
3. Assurez-vous que WooCommerce est installé et activé — l’extension ne fait rien sans lui et affiche une notice d’administration pour vous le signaler.
4. Rendez-vous dans **WooCommerce > MHM Currency**.

Vous devez disposer de la capacité `manage_woocommerce` pour voir l’écran des réglages (les rôles Gestionnaire de boutique et Administrateur en disposent par défaut).

## Ce que vous obtenez juste après l’activation

- **La liste des devises est vide au départ.** Aucune devise n’est ajoutée d’avance ; vous ajoutez celles que vous souhaitez.
- La détection par géolocalisation est **désactivée** au départ (depuis la version 2.2.0). Déterminer le pays d’un visiteur à partir de son adresse IP constitue un traitement de données ; c’est donc à vous de l’activer délibérément. Les boutiques qui effectuent une mise à jour conservent le choix qu’elles avaient déjà fait.
- L’apparence du sélecteur commence avec ces valeurs par défaut : drapeau **activé**, symbole **activé**, code **activé**, nom de la devise **désactivé**, taille **Moyenne**.
- Le mode de compatibilité avec le cache est **activé** au départ — consultez [Réglages avancés](/docs/advanced-settings) pour savoir ce qu’il fait.

La devise de base de votre boutique provient toujours des réglages de WooCommerce lui-même (**WooCommerce > Réglages > Général > Options de devise**). Vous ne pouvez pas ajouter la devise de base à la liste des devises de l’extension — elle constitue déjà le point de départ de la conversion.

## Les cinq onglets de réglages

| Onglet | Contenu |
|---|---|
| **Gérer les devises** | La liste des devises : taux, majoration, arrondi, ordre |
| **Options d’affichage** | L’apparence du sélecteur et le widget de prix produit |
| **Avancé** | La géolocalisation, la planification de la mise à jour automatique des taux et la compatibilité avec le cache |
| **Mode d’emploi** | Des extraits à copier pour chaque emplacement de votre site où le sélecteur peut être placé |
| **À propos** | La version de l’extension, avec des liens vers la documentation, l’assistance et le code source |

Les modifications non enregistrées font apparaître une barre en haut de l’écran. **Enregistrer les modifications** figure à la fois dans cette barre et en bas de la page, et enregistre tous les onglets en une seule requête.

## Langues {/* #languages */}

L’extension est fournie en anglais, en turc, en allemand, en espagnol, en français, en italien, en portugais du Brésil, en néerlandais et en polonais ; sur un site dans l’une de ces langues, l’ensemble de l’extension s’affiche dans cette langue sur toutes les versions de WordPress prises en charge (7.0 et ultérieures). Lorsque WordPress.org propose un paquet de langue pour votre langue, ce paquet est prioritaire, et la traduction propre à l’extension complète les textes que le paquet ne contient pas encore. Les traductions dans d’autres langues sont réalisées sur [translate.wordpress.org](https://translate.wordpress.org/projects/wp-plugins/mhm-currency-switcher/), où toute personne disposant d’un compte WordPress.org peut contribuer.

La FAQ complète se trouve sur la page [FAQ](/docs/faq) ; la liste complète des limites connues se trouve
sur la page [Limites connues](/docs/known-limits).
