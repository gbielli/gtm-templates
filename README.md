# GTM Server-Side Templates

Templates personnalisés pour Google Tag Manager Server-Side.

## array-field-override.tpl

Variable server-side générique qui réécrit un champ donné sur chaque objet d'un tableau (ex : `items`), à partir d'un pattern combinant du texte statique et des valeurs d'autres champs (`{field_name}`), avec une valeur de repli optionnelle si le pattern principal ne se résout pas.

Paramètres à configurer :

- **arrayKey** : le chemin du tableau dans l'event data (ex : `items`)
- **targetField** : le champ à réécrire sur chaque objet (ex : `item_id`)
- **newValue** : le pattern de la nouvelle valeur (ex : `shopify_FR_{item_id}_{item_variant_id}`)
- **fallbackValue** : pattern de repli si `newValue` ne se résout pas (optionnel)
- **Exclude items with price 0** : case cochée par défaut, qui retire du tableau les objets dont le champ `price` vaut 0 (cadeau offert, échantillon). Les objets sans champ `price` sont conservés

Utile pour corriger l'erreur **"Basket data needs attention"** dans Google Ads causée par un mismatch de format d'ID entre le dataLayer et le Merchant Center.

Le pas à pas complet est dans l'article : [Google Ads basket data needs attention : comment corriger l'erreur ?](https://guillaumebielli.fr/blog/google-ads-basket-data-needs-attention)

### Installation

1. Dans votre conteneur GTM Server-Side, allez dans **Templates > Variables** > "Nouveau"
2. Importez le fichier `array-field-override.tpl`
3. Créez une variable à partir de ce template et configurez les champs
4. Utilisez la variable dans une transformation appliquée à votre tag de conversion Google Ads
