---
title: 'ACSD-57477 : le traitement des règles de vente ralentit les performances des requêtes liées au panier'
description: Appliquez le correctif ACSD-57477 pour résoudre le problème d’Adobe Commerce où, dans un projet avec de nombreux attributs de produit disponibles (par exemple, 1 000 attributs), lorsque l’opération AddProductsToCart GraphQL est exécutée avec des variables, Commerce tente de charger tous ces attributs de produit et entraîne des problèmes de performances lentes à partir de l’opération AddProductsToCart GraphQL.
feature: GraphQL, Shopping Cart
role: Admin, Developer
type: Troubleshooting
exl-id: 3944b4d4-09c0-49a4-9a7e-8e1758d9d73c
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: c32adafa-ed01-4b31-997e-2413013911b0
    internal-label: Integrations
subfeature_v2:
  - id: e396cff5-f586-484c-89f0-7f1da3308f92
    internal-label: GraphQL
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '343'
ht-degree: 0%
---
# ACSD-57477 : le traitement des règles de vente ralentit les performances des requêtes liées au panier

Le correctif ACSD-57477 corrige le problème en raison duquel le traitement des règles de vente ralentit les performances des requêtes liées au panier. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.69 est installée. L’ID du correctif est ACSD-57477. Notez que ce problème doit être résolu dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.6-p2

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.6 - 2.4.6-p11

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Le traitement des règles de vente ralentit les performances des requêtes liées au panier si vous envoyez les paramètres sous forme de variables GraphQL.

<u>Procédure à suivre</u> :

1. Ajoutez 1 000 attributs de produit.
1. Créez un panier à l’aide de la requête GraphQL ci-dessous.

   ```graphql
   mutation {createEmptyCart}{noformat}
   ```

1. Ajoutez un produit au panier à l’aide de la requête GraphQL ci-dessous.

   ```graphql
   mutation AddProductsToCart($cartId: String!, $products: [CartItemInput!]!) {
       addProductsToCart(cartId: $cartId, cartItems: $products) {
         cart {
           id
           __typename
         }
         __typename
       }
     }
   ```

1. Définissez ces variables.

   ```json
   {
     "cartId": "id_here",
     "products": [
       {
         "sku": "product_dynamic_1",
         "parent_sku": "product_dynamic_1",
         "quantity": 1
       }
     ]
   }
   ```

1. Ce problème se produit uniquement lorsque vous envoyez les paramètres sous forme de variables GraphQL. Si vous incluez les paramètres dans la requête GraphQL elle-même, ce problème ne se produit pas.
1. Envoyez la même requête **Ajouter au panier** après l’ajout de paramètres dans la requête GraphQL elle-même.

   ```graphql
   mutation {
    addProductsToCart(
      cartId: "id_here"
      cartItems:  [
       {
         sku: "product_dynamic_1",
         parent_sku: "product_dynamic_1",
         quantity: 1
       }
     ]
    ) {
      cart {
           id
           __typename
         }
         __typename
    }
   }
   ```

<u>Résultats attendus</u> :

Les performances de l&#39;opération GraphQL `AddProductsToCart` ne doivent pas être dégradées.

<u>Résultats réels</u> :

Les performances de l’opération GraphQL `AddProductsToCart` se dégradent, car elle charge tous les attributs de produit lorsque les paramètres sont envoyés en tant que variables.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool]
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils
