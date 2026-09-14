# GTM Server-Side Templates

Templates personnalisés pour Google Tag Manager Server-Side.

## rewrite-items-id-for-google-ads.tpl

Variable server-side qui réécrit `item_id` (et `item_variant`) dans le tableau `items` d'un event, afin de faire correspondre le format d'ID envoyé à Google Ads avec celui du Google Merchant Center (ex : `shopify_FR_{item_id}_{item_variant}`).

Utile pour corriger l'erreur **"Basket data needs attention"** dans Google Ads causée par un mismatch de format d'ID entre le dataLayer et le Merchant Center.

### Installation

1. Dans votre conteneur GTM Server-Side, allez dans **Templates > Variables** > "Nouveau"
2. Importez le fichier `rewrite-items-id-for-google-ads.tpl`
3. Créez une variable à partir de ce template et configurez les champs (clé de l'item ID, clé de la variante, préfixe)
4. Utilisez la variable dans une transformation appliquée à votre tag de conversion Google Ads
