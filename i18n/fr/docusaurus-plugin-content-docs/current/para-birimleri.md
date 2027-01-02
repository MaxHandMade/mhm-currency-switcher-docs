---
sidebar_position: 3
title: "Gérer les devises"
slug: /managing-currencies
---

# Gérer les devises

**WooCommerce > MHM Currency > Gérer les devises**

C’est ici que vous configurez les devises proposées par votre boutique.

## Le tableau des devises

| Colonne | Rôle |
|---|---|
| **Activé** | Active ou désactive une devise. Les devises désactivées n’apparaissent pas dans le sélecteur. |
| **Code** | Le code ISO 4217, le drapeau et le nom complet de la devise. |
| **Taux** | Le type de taux (Automatique / Manuel) et la valeur du taux. |
| **Majoration** | Une majoration supplémentaire appliquée au taux (Aucun / Pourcentage / Fixe). |
| **Arrondi** | La règle d’arrondi appliquée au montant converti. |
| **Ordre** | Des flèches haut/bas pour réordonner la liste déroulante du sélecteur. |
| **Actions** | Retire la devise de la liste. |

La devise de base ne figure **pas** sous forme de ligne ici : elle est indiquée au-dessus du tableau et provient de
**WooCommerce > Réglages > Général**. Sur la boutique, elle constitue la première entrée du sélecteur.

## Ce que verra le client

*Depuis la version 1.3.0.*

Sous chaque ligne figure une ligne d’aperçu : `Le client voit : 100.00 <base> → …`. Elle est calculée sur le
serveur par le formateur de prix de la boutique elle-même, et non estimée dans le navigateur ; elle applique donc le même
taux, la même majoration, le même arrondi et le même format de nombre que la boutique — **y compris les modifications que vous n’avez
pas encore enregistrées**. Une ligne dont le taux ne permet pas de produire un prix affiche un tiret à la place.

## Format de nombre par devise

*Depuis la version 1.3.0.*

**Modifier le format** sur une ligne ouvre cinq champs propres à cette seule devise :

| Champ | Rôle |
|---|---|
| **Symbole** | Le symbole affiché avec le montant |
| **Position** | À gauche, À droite, À gauche avec espace ou À droite avec espace |
| **Décimales** | Le nombre de décimales, de 0 à 4 |
| **Séparateur décimal** | Un seul caractère |
| **Séparateur de milliers** | Un seul caractère |

WooCommerce enregistre un seul jeu de ces réglages pour toute la boutique, car il part du principe qu’une boutique n’a
qu’une seule devise. Ces valeurs-ci sont définies par devise et ne s’appliquent qu’à cette devise.

Les saisies sont corrigées plutôt qu’acceptées en silence : un séparateur de plus d’un caractère, un
nombre de décimales hors de la plage 0–4, ou un séparateur de milliers identique au séparateur décimal. Lorsqu’une
correction a lieu, l’écran l’indique, au lieu de modifier votre saisie sans rien dire.

## Le taux est-il à jour ?

*Depuis la version 1.3.0.*

Chaque ligne comporte une ligne d’état, et l’en-tête de l’onglet affiche une pastille de synthèse :

| Ligne | Signification |
|---|---|
| **saisi manuellement** | Le taux est une valeur **Manuel** ; aucune synchronisation ne l’a produit |
| **Aucun taux pour l’instant — cette devise n’est pas affichée dans la boutique** | Le taux est égal à 0 ou absent, la boutique omet donc cette devise |
| **taux enregistré, aucune synchronisation consignée** | Un taux existe, mais aucun horodatage de synchronisation n’est associé à cette ligne |
| **mis à jour il y a N** | Une synchronisation a produit cette valeur, il y a N |

« Aucune synchronisation enregistrée pour l’instant » signifie exactement cela : aucun enregistrement. Cela ne prétend pas qu’aucune synchronisation n’a jamais eu lieu,
ce qui est la lecture honnête pour une boutique mise à jour depuis une version qui ne conservait aucun horodatage.

## Lorsque la devise de base de votre boutique change {/* #base-currency-change */}

*Depuis la version 2.4.1.*

Chaque taux est lié à la devise de base par rapport à laquelle il a été saisi ou synchronisé. Si vous changez la devise de base dans **WooCommerce > Réglages > Général**, les taux existants produiraient des prix erronés. L’extension masque donc toute devise dont le taux repose encore sur l’ancienne devise de base : le sélecteur ne la propose plus et les visiteurs voient les prix dans la nouvelle devise de base. Les commandes existantes ne sont pas concernées.

Tant qu’une devise est en attente, une notice s’affiche sur les écrans d’administration et **Gérer les devises** indique les devises masquées. Pour les rétablir :

- Taux **Automatique** : une synchronisation s’exécute d’elle-même peu après le changement. Pour ne pas attendre, cliquez sur **Synchroniser les taux maintenant**. Si la source ne renvoie pas de taux pour une devise, sa ligne propose **Réessayer**, ou vous pouvez la passer en **Manuel** et saisir le taux vous-même.
- Taux **Manuel** : une synchronisation n’y touche pas. Saisissez le nouveau taux et enregistrez, ou, si la valeur est déjà correcte pour la nouvelle devise de base, cliquez sur **Ce taux est correct pour …** sur cette ligne.

La notice ne peut pas être masquée. Elle disparaît dès qu’aucune devise activée n’est plus en attente.

## Ajouter une devise

1. Cliquez sur **+ Nouvelle devise**.
2. Choisissez une devise dans la liste déroulante (la devise de base et celles que vous avez déjà ajoutées en sont exclues).
3. Cliquez sur **Ajouter**.
4. Définissez son taux, sa majoration et son arrondi.
5. Cliquez sur **Enregistrer les modifications**.

Une devise nouvellement ajoutée est créée ainsi : activée, type de taux **Automatique**, majoration **Aucun**, arrondi **Aucun**.

## Types de taux

- **Automatique** — le champ du taux est en lecture seule ; sa valeur provient d’une synchronisation.
- **Manuel** — vous saisissez le taux vous-même, avec jusqu’à 6 décimales.

La synchronisation ne met à jour que les taux **Automatique**. Un taux **Manuel** conserve la valeur saisie jusqu’à ce que vous la modifiiez vous-même.

## Majorations

Trois façons d’ajouter une majoration au taux de change :

| Type | Effet | Exemple (taux 0,92) |
|---|---|---|
| **Aucun** | Aucune majoration | Taux effectif 0,92 |
| **Pourcentage** | Le taux est augmenté d’un pourcentage | 2,5 % → 0,92 × 1,025 = 0,943 |
| **Fixe** | Un montant fixe est ajouté au taux | 0,03 → 0,92 + 0,03 = 0,95 |

Une majoration **Fixe** s’ajoute au taux, pas au prix ; le même nombre pèse donc davantage quand le taux est petit : 1 sur un taux de 0,0193 multiplie les prix par environ 53. *Depuis la version 2.5.0*, la ligne affiche la somme sous une majoration fixe supérieure à zéro, et un avertissement lorsque les prix sont multipliés par au moins un et demi.

## Arrondi

L’arrondi s’applique **après** le taux et la majoration, et il ne se limite pas aux prix des produits : depuis la version 1.1.0, il arrondit aussi de la même manière les frais de livraison, les frais et les remises des codes promo.

| Type | Effet |
|---|---|
| **Aucun** | Aucun arrondi |
| **Au plus proche** | Arrondit au multiple du pas le plus proche |
| **Arrondir au supérieur** | Arrondit au multiple supérieur du pas |
| **Arrondir à l’inférieur** | Arrondit au multiple inférieur du pas |

Tout choix autre que **Aucun** fait apparaître deux champs supplémentaires :

- **Pas** — la valeur à laquelle arrondir (par ex. `1`, `5`, `0.5`)
- **Soustraire** — un montant déduit après l’arrondi, utile pour les prix psychologiques

**Exemple :** un prix converti de 47,30, Arrondir au supérieur, pas de 1, soustraire 0,01 → **47,99**.

Un pas de `0` désactive l’arrondi.

## Synchroniser les taux

**Synchroniser les taux** récupère immédiatement les taux actuels et les inscrit dans le tableau. Votre serveur doit disposer d’un accès HTTP sortant : cela ne fonctionne pas hors ligne.

Les taux proviennent, dans l’ordre, de :

1. **ExchangeRate-API** (source principale) — `api.exchangerate-api.com`
2. **Banque centrale européenne** (source de secours) — le flux de référence quotidien à l’adresse `www.ecb.europa.eu`

Les deux sont gratuites et ne nécessitent aucune clé d’API. L’extension les essaie dans l’ordre et s’arrête
à la première qui répond ; si aucune ne répond, vos taux existants sont conservés.
Les taux récupérés sont mis en cache pendant 1 jour, et c’est ce cache qui alimente l’affichage
des prix présenté aux clients. **Synchroniser les taux** — que vous cliquiez sur le bouton, exécutiez
`wp mhmcs rates-sync` ou laissiez la tâche planifiée se déclencher — ignore toujours le cache
et interroge directement l’API.

*Depuis la version 2.5.0.* Si votre devise de base n’est pas l’USD, l’extension envoie à ExchangeRate-API une seconde requête, pour sa table en USD, et s’en sert pour calculer les petits taux avec plus de précision. Si cette requête échoue, les taux sont utilisés tels que la source les fournit.

*Modifié dans la version 2.1.0.* La chaîne comportait auparavant deux sources de secours, Currency API puis
Frankfurter, et n’en compte plus qu’une. La couverture est inchangée — le flux de la BCE était déjà
la dernière étape de l’ancienne chaîne, soit une trentaine de devises environ — seule l’étape
intermédiaire a disparu. Si votre boutique limite les requêtes sortantes à une liste d’autorisation,
autorisez `www.ecb.europa.eu`.

Si vous avez accès au serveur, vous pouvez plutôt synchroniser les taux ou vider le cache en ligne de commande — consultez [Commandes WP-CLI](/docs/wp-cli).

La FAQ complète se trouve sur la page [FAQ](/docs/faq) ; la liste complète des limites connues se trouve
sur la page [Limites connues](/docs/known-limits).
