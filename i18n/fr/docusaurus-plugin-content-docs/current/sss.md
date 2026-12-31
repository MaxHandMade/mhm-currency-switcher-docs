---
sidebar_position: 13
title: "FAQ"
slug: /faq
---

# FAQ

Cette page fusionne la FAQ du fichier readme.txt de l’extension avec quelques questions propres aux lecteurs de ce guide. Lorsqu’une question figure aux deux endroits, c’est la réponse du readme qui est reprise ici — readme.txt fait foi.

### Combien de devises puis-je ajouter ?

Autant que votre boutique en a besoin — toutes les devises proposées par WooCommerce peuvent être activées, et rien n’est réservé à une version payante. L’API REST refuse une requête contenant plus de 500 lignes de devises ; il s’agit d’une protection contre les charges utiles surdimensionnées, et ce chiffre dépasse largement le nombre de codes que WooCommerce propose lui-même, si bien que le panneau ne peut pas l’atteindre. Le seul endroit où une limite est visible pour l’utilisateur est le widget de prix produit : l’onglet **Options d’affichage** vous permet d’y afficher au maximum 5 devises à la fois.

### Comment les taux de change sont-ils récupérés ?

Les taux de change sont récupérés auprès d’ExchangeRate-API en temps réel, soit à la demande, soit selon une planification que vous configurez (toutes les heures, deux fois par jour, une fois par jour ou uniquement en manuel), afin que vos taux restent à jour sans intervention manuelle.

Si cette source est injoignable, l’extension essaie une source de secours — le flux de référence quotidien de la Banque centrale européenne — avant d’abandonner et de conserver vos taux existants. Les deux sources sont citées, avec leurs conditions, sur la page [Gérer les devises](/docs/managing-currencies). Si votre réseau bloque la source de secours, le filtre `mhmcs_fallback_rates_url` permet de la rediriger ailleurs ; depuis la version 2.1.0, l’argument de source de ce filtre vaut toujours `ecb`, car la chaîne ne comporte qu’une seule source de secours.

Les taux récupérés sont mis en cache pendant 1 jour, et ce cache ne sert qu’à l’affichage des prix vus par les clients — une synchronisation l’ignore toujours et interroge directement la source, que vous cliquiez sur **Synchroniser les taux**, que vous lanciez la commande WP-CLI ou que la tâche planifiée se déclenche.

### Quels sont les shortcodes ?

`[mhmcs_currency_switcher]` affiche la liste déroulante des devises. Il accepte un attribut, `size`, qui peut valoir `small`, `medium` ou `large` ; omettez-le pour utiliser la taille enregistrée dans les options d’affichage.

`[mhmcs_currency_prices]` affiche le prix d’un même produit dans plusieurs devises. Tous ses attributs sont facultatifs :

- `currencies` — codes séparés par des virgules, par exemple `currencies="USD,EUR"`. Sans cet attribut, les devises choisies dans les options d’affichage sont utilisées. Les codes que vous n’avez pas configurés comme devises sont ignorés.
- `product_id` — calcule le prix d’un produit précis au lieu de celui qui est consulté.
- `price` — calcule le prix d’un montant précis au lieu de celui d’un produit.
- `show_flags` — `true` ou `false`, en remplacement du réglage enregistré dans les options d’affichage.

Tous deux sont également disponibles sous forme de widgets Elementor. Consultez [Placer le sélecteur](/docs/placing-the-switcher) pour l’historique des changements de nom des codes courts et toutes les façons de les ajouter à votre site.

### Puis-je définir un prix fixe pour un produit spécifique ?

Oui. Utilisez l’onglet **Prix en devises** de l’écran de modification du produit — consultez [Prix fixes par produit](/docs/fixed-prices) pour plus de détails. Un point à connaître : un prix fixe est enregistré par produit et par devise, et non par type de prix ; le même montant est donc utilisé pour le prix normal et pour le prix promotionnel. Un produit en promotion dans votre devise de base apparaît comme n’étant pas en promotion dans une devise pour laquelle vous avez défini un prix fixe. Si vous voulez que la promotion s’applique aussi, laissez cette devise suivre le taux de change au lieu de la fixer.

### L’extension est-elle compatible avec HPOS de WooCommerce ?

Oui. MHM Currency Switcher prend entièrement en charge le stockage des commandes haute performance de WooCommerce (HPOS / tables de commandes personnalisées).

### Dans quelle devise les commandes sont-elles enregistrées ?

Dans la devise qu’utilisait le client au moment de passer la commande. La commande enregistre le code de la devise, le taux de change appliqué et la devise de base de votre boutique à ce moment-là. C’est cet enregistrement qui vous permet d’exporter les commandes et de les recalculer correctement avec leurs propres taux, même si WooCommerce Analytics additionne les commandes passées dans différentes devises en un seul total trompeur.

### Supprimer une devise supprime-t-il ses données ?

Non. Retirer une devise de la liste la supprime uniquement de votre configuration. Les commandes déjà passées dans cette devise, ainsi que le taux de change qui y est enregistré, ne sont pas affectées.

### Le nombre d’appels au point de terminaison de conversion est-il limité ?

Oui. Lorsque le mode de compatibilité avec le cache est activé, les prix des pages en cache sont convertis via un point de terminaison REST public, et une même adresse peut l’appeler 120 fois par minute par défaut. Une navigation ordinaire en est très loin — une page effectue une seule requête. Si votre boutique se trouve derrière un proxy inverse ou un CDN qui fait apparaître tous les visiteurs sous la même adresse, augmentez ou désactivez la limite avec le filtre `mhmcs_convert_rate_limit`. Notez que l’adresse est lue à partir des en-têtes de proxy transmis par WooCommerce, qui leur fait confiance sans condition et qui peuvent être falsifiés ; la limite borne les sollicitations excessives accidentelles plutôt qu’un attaquant déterminé.

### Je vois un avertissement indiquant que la compatibilité avec le cache n’est pas appliquée. De quoi s’agit-il ?

Certains thèmes et extensions définissent la constante de panier de WooCommerce sur chaque page, généralement pour afficher un total de panier dans l’en-tête. Dans ce cas, l’extension traite chaque page comme une page de validation de commande — l’argent du client est en jeu — et convertit les prix sur le serveur, ce qui est précisément ce que le mode de compatibilité avec le cache vise à éviter. Rien ne semble anormal sur le site : les prix restent corrects pour la personne qui charge la page en premier, puis un cache de page peut servir la devise de cette personne à tous les autres. Comme il n’y a aucun symptôme visible, l’extension le signale dans l’administration.

**Quelle page est citée.** L’avertissement cite la première page sur laquelle le problème a été constaté (le chemin uniquement, sans chaîne de requête) et continue de citer cette page tant que le problème persiste, même si d’autres pages présentent le même problème. Une visite sur la véritable page du panier ou de validation de commande n’est prise en compte dans aucun sens : la constante y est légitimement définie.

**Quand il disparaît.** Dès que cette même page s’affiche à nouveau normalement, dès que cette page n’existe plus (une requête vers elle renvoie « introuvable ») ou dès que vous enregistrez avec la compatibilité avec le cache désactivée. Une copie servie par votre cache de page n’atteint jamais la vérification effectuée par l’extension sur le serveur ; videz donc le cache après avoir corrigé le thème.

**Qui le voit, et où.** Il n’est affiché qu’aux utilisateurs pouvant gérer WooCommerce, et uniquement sur trois écrans : la page de réglages de cette extension, **WooCommerce > Réglages** et **WooCommerce > État**.

**Le mettre en veille.** **Ignorer jusqu’au prochain changement** masque l’avertissement pour vous seul — les autres utilisateurs pouvant gérer WooCommerce le voient toujours — jusqu’à ce que l’avertissement disparaisse. Si le problème réapparaît ensuite, l’avertissement s’affiche de nouveau, même sur la même page.

### Je vois un avertissement indiquant que le mini-panier reste bloqué dans la devise de base. De quoi s’agit-il ?

Sur une page mise en cache, le mini-panier est affiché dans votre devise de base, puis actualisé par le script `wc-cart-fragments` de WooCommerce. Cette actualisation passe par le serveur, là où la conversion a lieu. Les thèmes et les extensions d’optimisation suppriment souvent ce script pour gagner en vitesse ; dans ce cas, tous les autres prix de la page sont convertis dans le navigateur, tandis que le total du mini-panier reste dans votre devise de base.

L’avertissement n’apparaît que lorsque les quatre conditions sont réunies : la compatibilité avec le cache est activée, la page est de celles qui sont mises en cache (un visiteur déconnecté sur une page qui n’est ni le panier, ni la validation de commande, ni le compte), un mini-panier a effectivement été affiché, et WordPress n’a pas inclus le script sur cette page. Une boutique sans mini-panier ne le voit jamais, même si le script est supprimé. Pour corriger le problème, laissez le script se charger de nouveau ou retirez le mini-panier des pages mises en cache.

Il cite une page, est affiché aux mêmes personnes sur les mêmes écrans et se met en veille de la même façon que l’avertissement de compatibilité avec le cache ci-dessus. Il disparaît de lui-même dès que cette même page s’affiche pour un visiteur déconnecté avec le script chargé — ou, si vous avez retiré le mini-panier, pour un visiteur déconnecté ayant quelque chose dans son panier — ou dès que vous enregistrez avec la compatibilité avec le cache désactivée. Parcourir votre propre boutique en étant connecté ne le fait jamais disparaître, car cet affichage n’est pas celui qu’un cache enregistre ; et sur toute page où la constante de panier est définie — le problème signalé par l’avertissement ci-dessus — aucun affichage n’est considéré comme pouvant être mis en cache non plus ; corrigez donc d’abord celui-là. Comme pour l’autre avertissement, videz votre cache de page après la correction.

### Pourquoi les données structurées affichent-elles une devise différente du prix affiché sur la page ?

Lorsque la compatibilité avec le cache est activée, la page est générée dans votre devise de base et le navigateur convertit ensuite les prix ; les données produit lisibles par machine qu’un robot d’indexation lit restent donc dans la devise de base. C’est voulu et cela n’est pas corrigé : les fixer dans l’autre sens rendrait les données incohérentes avec la page dans le seul cas où les deux concordent actuellement — lorsque la compatibilité avec le cache est désactivée, où la page et les données structurées sont toutes deux converties sur le serveur.

### L’API REST de WooCommerce renvoie-t-elle des prix convertis ?

Uniquement lorsque la requête demande une devise : `?currency=EUR` sur une requête produit `wc/v3` convertit `price`, `regular_price` et `sale_price` et ajoute un champ `currency_code`. Sans ce paramètre, la réponse est fixée à votre devise de base, de sorte que la réponse ne dépend jamais des cookies de l’appelant. Un prix fixe par produit a ici priorité sur le taux de change, exactement comme sur la page boutique.

Une limite connue : le champ `price_html` n’est pas fixé de la même façon. Un client `wc/v3` normal ne peut pas l’obtenir dans cet état — seul du code qui envoie une requête REST interne pendant l’affichage d’une page le peut — aucune intégration ne le voit donc, mais il n’est pas cohérent avec les trois champs numériques, et cela est consigné ici plutôt que passé sous silence.

### Les prix ne changent pas — que dois-je vérifier ?

1. Assurez-vous que la devise est **Activé**.
2. Vérifiez que le taux n’est pas nul — avec un taux nul, les prix ne sont pas convertis.
3. Récupérez un taux à jour avec le bouton **Synchroniser les taux**.
4. Videz le cache de votre navigateur (Ctrl+Maj+R).
5. Si vous utilisez une extension de cache de page, videz son cache — la devise sélectionnée est conservée dans un cookie, si bien qu’une page en cache peut continuer à afficher une ancienne devise.

### Qu’advient-il de mes données si je supprime l’extension ?

Par défaut, la suppression de l’extension conserve vos réglages, votre configuration des devises ainsi que la devise et le taux de change enregistrés sur chaque commande — la suppression n’efface que ce qui ne doit jamais subsister, comme les taux en cache, les tâches planifiées et les secrets enregistrés par des réglages qui ont depuis été supprimés. Pour que l’extension supprime au contraire tout, y compris les données de devise des commandes (à la fois dans les métadonnées de commande classiques et dans les tables de commandes des boutiques utilisant HPOS), activez **Supprimer toutes les données lors de la suppression de l’extension** dans les [Réglages avancés](/docs/advanced-settings) avant de la supprimer. Si cette option reste désactivée, votre historique de ventes multidevise est conservé même après la disparition de l’extension.

Votre question ne trouve pas de réponse ici ? Ouvrez un ticket sur
[GitHub](https://github.com/MaxHandMade/mhm-currency-switcher/issues).
