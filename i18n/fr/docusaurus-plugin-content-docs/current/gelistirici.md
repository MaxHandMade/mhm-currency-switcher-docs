---
sidebar_position: 12.5
title: "Pour les développeurs"
slug: /developers
---

# Pour les développeurs

*Depuis la version 2.4.0.* L’extension propose quatre fonctions globales destinées aux autres extensions qui doivent convertir un montant depuis la devise de base de la boutique, ainsi qu’un filtre pour les extensions qui fixent elles-mêmes le prix des produits. Elles n’existent que lorsque WooCommerce est actif.

La garantie est la suivante : `mhmcs_convert()` utilise le même taux, la même majoration et la même règle d’arrondi que la boutique pour une ligne de panier. Elle ne garantit pas des résultats à virgule flottante identiques au bit près, et la quantité, les taxes ainsi que l’arrondi des totaux propre à WooCommerce restent du ressort de votre propre formule. L’API convertit un montant ; elle ignore tout du [prix fixe par produit](/docs/fixed-prices).

## Les quatre fonctions

```php
mhmcs_convert( float $amount, string $to ): float
mhmcs_can_convert( string $to ): bool
mhmcs_get_rate( string $to ): float
mhmcs_get_decimals( string $currency ): int
```

Les codes de devise sont débarrassés des espaces superflus et mis en majuscules. Un code qui ne comporte pas trois lettres est traité comme une devise inconnue.

- `mhmcs_convert()` convertit un montant en devise de base vers la devise cible, avec le taux effectif (majoration incluse) et la règle d’arrondi de la devise. Pour la devise de base, le montant est renvoyé inchangé, et zéro renvoie `0.0`. Le résultat n’est pas arrondi au nombre de décimales de la devise ; utilisez `mhmcs_get_decimals()` pour cela.
- `mhmcs_can_convert()` indique si la conversion vers la devise est possible. Elle renvoie vrai pour la devise de base et, sinon, uniquement pour une devise configurée, activée et disposant d’un taux utilisable. Elle ne lève jamais d’exception.
- `mhmcs_get_rate()` renvoie le taux effectif (majoration incluse) que l’extension enregistre sur une commande sous `_mhmcs_exchange_rate`. Pour la devise de base, il vaut `1.0`.
- `mhmcs_get_decimals()` renvoie le nombre de décimales avec lequel les prix de la devise sont affichés : le réglage propre à la devise (0 compris), ou l’option `woocommerce_price_num_decimals` de WooCommerce lorsque la devise n’en a pas, ainsi que pour la devise de base. Une devise configurée mais désactivée répond tout de même, car les décimales relèvent de la mise en forme, et non de l’autorisation de vendre.

## Exceptions

`mhmcs_convert()`, `mhmcs_get_rate()` et `mhmcs_get_decimals()` lèvent `MhmCurrencySwitcher\Api\ConversionUnavailable` (une `RuntimeException`, non finale, afin que vous puissiez la simuler dans vos tests) lorsque la devise ne peut pas être utilisée. `get_reason()` renvoie le motif :

| Motif | Signification |
|---|---|
| `unknown_currency` | Le code n’est pas configuré, ou ne comporte pas trois lettres. |
| `disabled` | La devise est configurée mais n’est pas activée. |
| `no_usable_rate` | Le taux est inférieur ou égal à zéro, ou la majoration y amène le taux effectif. |
| `not_finite` | Le montant converti est infini ou n’est pas un nombre. |
| `stale_base` | *Depuis la version 2.4.1.* Le taux a été saisi, ou synchronisé pour la dernière fois, par rapport à une ancienne devise de base. Il n’est pas utilisé tant qu’il n’a pas été à nouveau synchronisé ou confirmé, car il donnerait un montant erroné. |

La liste des motifs est ouverte. Une version ultérieure pourra en ajouter : traitez donc un motif que vous ne connaissez pas comme un simple « conversion impossible ». Le message est en anglais, destiné aux développeurs, et ne contient qu’un code normalisé à trois lettres, jamais une donnée arbitraire fournie par l’appelant.

`mhmcs_convert()` lève également `InvalidArgumentException` lorsque le montant est négatif, `NAN` ou `INF`. `mhmcs_get_decimals()` lève `unknown_currency` pour une devise qui a été retirée de la liste : interceptez-la donc si vous demandez les décimales de la devise d’une ancienne commande.

## Détecter l’API

Les fonctions sont définies sur `plugins_loaded` avec la priorité 10. Vérifiez leur présence avec la priorité 11 ou plus ; avant, `function_exists()` renvoie false et tout se passe comme si l’extension était absente.

```php
add_action( 'plugins_loaded', function () {
    if ( ! function_exists( 'mhmcs_convert' ) ) {
        return; // Currency Switcher (2.4.0 or later) is not active.
    }

    try {
        $converted = mhmcs_convert( (float) $product->get_price(), 'EUR' );
        $decimals  = mhmcs_get_decimals( 'EUR' );
        $price     = round( $converted, $decimals );
    } catch ( \MhmCurrencySwitcher\Api\ConversionUnavailable $e ) {
        // Sell in the base currency only: $e->get_reason() says why.
    }
}, 11 );
```

Dans une intégration réelle, l’appel se place là où vous avez besoin du montant, et non dans le rappel `plugins_loaded` ; le rappel ci-dessus ne sert qu’à illustrer la détection et la priorité.

## Montants, taux et arrondi

- `$amount` est un nombre à virgule flottante. Les prix WooCommerce sont des chaînes : convertissez-les vous-même avec `(float) $product->get_price()`. Depuis un fichier qui déclare `strict_types=1`, transmettre une chaîne provoque une `TypeError`.
- Fournissez le montant de base sous forme de nombre à virgule flottante comportant au plus 6 décimales. C’est ainsi que la boutique transmet son prix de base à une ligne de panier, et c’est le cas décrit par la garantie de l’extension.
- Un montant négatif est refusé. Convertissez sa valeur absolue et rétablissez le signe vous-même, comme le fait l’extension pour les majorations.
- Le taux est une information. `mhmcs_convert()` n’est pas toujours égal à `amount × mhmcs_get_rate()`, car la règle d’arrondi de la devise s’applique en plus. Utilisez `mhmcs_convert()` pour obtenir un montant.
- Au cours d’une même requête, une synchronisation des taux de change peut modifier le taux entre deux appels. Si plusieurs montants doivent concorder, effectuez les appels les uns à la suite des autres.

## API de conversion ou filtre `mhmcs_should_convert` ?

Ils répondent à des questions différentes. `mhmcs_can_convert( 'EUR' )` demande « cette boutique peut-elle seulement vendre en EUR ? », ce qui dépend uniquement de la liste des devises et de leurs taux. Le filtre `mhmcs_should_convert` demande « les prix de cette requête doivent-ils être convertis ? », ce qui dépend de la requête (administration, REST, mode de cache). L’API ignore le cookie du visiteur et le contexte de la requête ; elle répond toujours pour la boutique.

## Limites

- Multisite : l’appel de l’API après `switch_to_blog()` n’est pas pris en charge. L’extension charge la liste des devises une seule fois par requête ; elle continue donc de décrire le site sur lequel la requête a démarré.
- Si la devise de base de la boutique est modifiée dans WooCommerce, l’API suit la règle actuelle de la boutique pour la nouvelle devise de base. Depuis la version 2.4.1, une devise dont le taux repose encore sur l’ancienne devise de base est indisponible (`stale_base`) jusqu’à ce que son taux soit synchronisé ou confirmé par rapport à la nouvelle ; consultez [Lorsque la devise de base de votre boutique change](/docs/managing-currencies#base-currency-change).
- La devise de base est l’option `woocommerce_currency` lue avec `get_option()` : un filtre `option_woocommerce_currency` s’applique donc. `get_woocommerce_currency()` correspond à la devise affichée, qui, sur une page pouvant être mise en cache, est la devise de base même lorsque le visiteur a choisi une autre devise.

## Le filtre `mhmcs_use_fixed_price`

Un [prix fixe par produit](/docs/fixed-prices) remplace le prix converti. Une extension qui définit elle-même le prix de chaque ligne de panier, comme un produit de réservation dont le montant varie selon la réservation, peut exclure un produit afin que son prix de base soit plutôt converti au taux de change :

```php
add_filter( 'mhmcs_use_fixed_price', function ( $use, $product_id, $currency, $price ) {
    return my_plugin_owns_product( $product_id ) ? false : $use;
}, 10, 4 );
```

Arguments : `bool $use` (par défaut `true`), `int $product_id` (produit ou variation), `string $currency` (la devise pour laquelle le prix est calculé) et `float $price` (le prix fixe qui serait utilisé). Seul un `false` strict exclut le produit. Le filtre n’est appelé que lorsqu’un prix fixe existe, et il s’applique partout où l’extension lit un prix fixe : prix de la boutique, variations, API REST `wc/v3` et widget de produit.

Gardez une réponse stable pour un même produit : WooCommerce met en cache la fourchette de prix d’un produit variable par devise, et une réponse modifiée n’y apparaît qu’une fois ce cache reconstruit. N’appelez pas `$product->get_price()` depuis votre rappel, car cela exécute à nouveau ce filtre.
