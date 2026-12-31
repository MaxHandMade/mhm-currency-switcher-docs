---
sidebar_position: 14
title: "Limites connues"
slug: /known-limits
---

# Limites connues

Il s’agit de conséquences du fonctionnement de l’extension, et non de défauts. Elles sont listées ici pour que vous puissiez décider en toute connaissance de cause.

## Mode de compatibilité avec le cache

### Désactiver le mode ne rétablit pas exactement le comportement de la version 1.0.0

Trois correctifs se situent au-dessus du réglage et restent en place, que celui-ci soit activé ou non : les prix ne sont plus convertis sur les écrans d’administration ni dans les requêtes AJAX d’administration (qui écrivaient auparavant un prix converti dans une ligne de commande), les lectures REST `wc/v3` sont fixées sur la devise de base, et les tâches planifiées ainsi que WP-CLI ne convertissent plus. Désactiver le mode rétablit le comportement d’*affichage* de la version 1.0.0 — des prix convertis sur le serveur — et rien d’autre.

*Depuis la version 1.1.0.* Si l’une de ces règles est inadaptée à un contexte tiers que l’extension ne peut pas voir, le filtre `mhmcs_should_convert` sert d’échappatoire. Il reçoit la décision et la branche qui l’a produite — l’une des valeurs `force`, `admin`, `rest`, `cron_cli`, `cache_compat_off`, `money`, `logged_in`, `pre_wp`, `display` — et renvoyer `true` déclenche la conversion, tandis que `false` conserve la devise de base. Une fois qu’une requête a opté pour la conversion, le filtre n’est plus consulté pour cette requête : c’est justement la remise en cause de la réponse en cours de rendu qui permettait autrefois à une page d’afficher les prix de base alors que son paiement AJAX facturait le montant converti.

### Les moteurs de recherche et les robots d’indexation voient vos prix de base

Lorsque le mode est activé, la page récupérée par un robot n’est pas passée par le navigateur ; elle contient donc des prix dans la devise de base, tout comme les données produit lisibles par machine qu’elle contient. Consultez la question correspondante dans la [FAQ](/docs/faq) ; ce décalage est voulu.

### Les prix convertis remplacent les prix de base un instant après l’affichage de la page

La page arrive avec vos prix dans la devise de base déjà affichés — rien n’est masqué en attendant JavaScript — et le navigateur les remplace par les prix convertis dès que sa requête revient, chaque prix changeant avec un fondu de 200 ms. Sur une connexion lente, le prix de base reste lisible plus longtemps avant le remplacement. Les visiteurs qui ont demandé à leur système de réduire les animations obtiennent le remplacement sans fondu.

### Si JavaScript est désactivé ou si le point de terminaison est inaccessible, les prix de base restent affichés

Rien ne casse et aucune erreur n’est affichée au visiteur — la page conserve simplement les prix dans la devise de base avec lesquels elle a été générée, et la raison est inscrite dans la console du navigateur. Le panier et la validation de commande ne sont pas affectés, car ils n’ont jamais dépendu du navigateur.

### Les produits variables effectuent une requête supplémentaire, et certaines extensions de nuanciers perdent le prix

Sur une page pouvant être mise en cache, l’extension oblige WooCommerce à récupérer les prix des variations via AJAX, car le JSON des variations que WooCommerce intégrerait sinon dans la page contient des prix dans la devise de base que ses propres scripts écrivent directement dans la page. Le coût est d’une requête lorsqu’un visiteur choisit une variation, et `data-product_variations` vaut `false` : les extensions tierces de nuanciers de couleur ou de taille qui lisent les prix dans ce JSON au lieu de les demander à WooCommerce peuvent cesser d’afficher un prix. Si vous utilisez une telle extension, vérifiez un produit variable avant la mise en ligne.

### Le mini-panier s’appuie sur les fragments de panier de WooCommerce

Un mini-panier est affiché sur chaque page ; il ne peut donc pas être classé requête par requête. Il est généré dans la devise de base, puis corrigé par l’actualisation des fragments de panier de WooCommerce, qui est une conversion côté serveur. Si les fragments de panier sont désactivés sur votre site — certains thèmes et extensions d’optimisation les retirent de la file — le total du mini-panier mis en cache reste dans la devise de base tandis que le reste de la page est converti. L’extension surveille ce cas et le signale dans l’administration lorsqu’il se produit ; un site sans aucun mini-panier ne reçoit jamais cet avertissement.

### Un panier ou une validation de commande placé sur une page que WooCommerce ne connaît pas doit être exclu de votre cache

Les caches de pages excluent automatiquement le panier et la validation de commande, car ils reconnaissent les pages que WooCommerce leur a attribuées. Si vous avez placé un code court ou un bloc de panier ou de validation de commande sur une autre page, excluez vous-même cette page. Sinon, deux problèmes surviennent : la décision de conversion bascule sur « convertir » en cours de rendu, si bien que le reste de la page est produit déjà converti et sans les marqueurs que recherche le navigateur, et le panier et la validation de commande en blocs intègrent leurs montants dans la page sous forme de JSON lors du rendu. Dans les deux cas, c’est la devise du premier visiteur que le cache sert ensuite à tout le monde. Le contenu du panier est de toute façon personnel ; une telle page ne doit pas être mise en cache.

### `?currency=` multiplie vos entrées de cache

Une devise peut être demandée dans l’URL, et un cache traite chaque URL distincte comme une entrée séparée ; ainsi, des liens vers `?currency=EUR` et `?currency=GBP` stockent la même page plusieurs fois. Le sélecteur de devise lui-même ne produit pas ces URL — il écrit un cookie et ne modifie pas l’adresse. Sur une page mise en cache, il convertit les prix sur place ; sur la page du panier, pour un visiteur connecté ou lorsque la compatibilité avec le cache est désactivée, il recharge la page à la place. Dans tous les cas, l’URL reste celle sur laquelle se trouvait déjà le visiteur, si bien qu’aucune entrée de cache supplémentaire n’est créée.

Un lien `?currency=` ne s’applique en outre qu’à l’affichage de cette page : il ne définit délibérément aucun cookie, de sorte que la page suivante ouverte par le visiteur revient à votre devise de base, sauf s’il utilise le sélecteur de devise. Ce n’est pas un oubli — un lien qui fixerait une devise sans le dire pourrait afficher une devise dans le catalogue tandis que le panier, qui lit le cookie, en facturerait une autre. Si vous voulez un lien de campagne persistant, envoyez les visiteurs vers une page comportant le sélecteur de devise plutôt que de compter sur le paramètre.

### WooCommerce Analytics additionne des devises différentes

Une commande est enregistrée dans la devise dans laquelle le client a payé, et WooCommerce Analytics présente les chiffres de chaque commande dans la devise de votre boutique sans les reconvertir. Une commande de 4,38 USD est comptée comme 4,38 dans votre devise de base ; dès que vous acceptez des commandes dans plusieurs devises, les chiffres d’affaires dans Analytics, ainsi que les totaux du panneau client sur l’écran de commande, sont donc des sommes de montants hétérogènes. Les commandes elles-mêmes sont correctes — chacune conserve sa propre devise, son total et le taux de change en vigueur au moment où elle a été passée, et cette extension enregistre ce taux sur la commande. Ce sont les rapports agrégés qui ne peuvent pas être lus comme des montants monétaires. Rien dans cette extension ne peut corriger cela de l’extérieur ; si vous avez besoin de rapports multidevises exacts, exportez les commandes et convertissez-les à l’aide du taux enregistré sur chacune d’elles.

### Pour les visiteurs connectés, la conversion se fait sur le serveur

Les visiteurs connectés passent par la conversion côté serveur, ce qui est correct tant que votre cache fait ce que font presque tous les caches : ne jamais servir de pages en cache aux utilisateurs connectés. Un cache en périphérie (edge) ou un CDN configuré pour mettre en cache sans tenir compte des cookies fait exception : la page convertie d’un visiteur connecté peut alors être stockée et resservie. Si vous utilisez un cache en périphérie, vérifiez qu’il varie selon le cookie de connexion.

## Modification de la devise de base de la boutique

Depuis la version 2.4.1, une devise dont le taux se rapporte à l’ancienne devise de base est masquée jusqu’à la mise à jour de son taux ; consultez [Lorsque la devise de base de votre boutique change](/docs/managing-currencies#base-currency-change). Deux cas échappent à cette vérification. Contrôlez vous-même vos taux après l’un ou l’autre.

### Une modification effectuée alors que l’extension ne pouvait pas la détecter

L’extension détecte une modification en surveillant le réglage WooCommerce et en comparant chaque taux avec la devise de base par rapport à laquelle il a été saisi ou synchronisé. Si la devise de base a été modifiée alors que l’extension était inactive, ou par une importation de base de données, et que l’extension n’avait encore jamais enregistré de liste de devises, il n’y a rien à comparer et les taux sont considérés comme à jour.

### Taux manuels saisis avant la version 2.4.1 {/* #manual-rates-before-241 */}

Un taux manuel ne conserve aucune trace de sa devise de base, sauf si l’extension a vu la modification. Si vous avez changé la devise de base sous la version 2.4.0 et qu’une synchronisation a eu lieu depuis, vos taux manuels semblent à jour alors qu’ils ont été saisis par rapport à l’ancienne devise de base. Ouvrez **Gérer les devises** et vérifiez-les.
