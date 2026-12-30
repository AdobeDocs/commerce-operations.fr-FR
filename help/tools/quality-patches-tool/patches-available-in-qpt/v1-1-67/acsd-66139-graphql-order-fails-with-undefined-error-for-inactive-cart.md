---
title: 'ACSD-66139 : la commande GraphQL échoue avec une erreur UNDEFINED pour le panier inactif'
description: Appliquez le correctif ACSD-66139 pour résoudre le problème d’Adobe Commerce où, lors de la commande d’un panier inexistant ou inactif, GraphQL renvoie un code d’erreur UNDEFINED au lieu d’un code spécifique lorsque les messages d’erreur sont traduits.
feature: GraphQL
role: Admin, Developer
type: Troubleshooting
exl-id: 5a1a94ca-f274-4098-8b44-d3f1a0ea65a1
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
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
source-wordcount: '316'
ht-degree: 0%
---
# ACSD-66139 : la commande GraphQL échoue avec l’erreur « UNDEFINED » pour le panier inactif

Le correctif ACSD-66139 corrige le problème où, lors de la commande d’un panier inexistant ou inactif, GraphQL renvoie un code d’erreur *UNDEFINED* au lieu d’un code spécifique lorsque les messages d’erreur sont traduits. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.67 est installée. L’ID du correctif est ACSD-66139. Notez que ce problème doit être résolu dans Adobe Commerce 2.4.9.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.7-p5

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.7 - 2.4.7-p6

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

GraphQL renvoie un code d’erreur *UNDEFINED* au lieu d’un code spécifique lors de la commande d’un panier inexistant ou inactif, si le message d’erreur est traduit.

<u>Procédure à suivre</u> :

1. Ajoutez `app/i18n/Magento/de_DE/de_DE.csv` et incluez la traduction de chaîne d&#39;erreur suivante :

```shell
"Could not find a cart with ID ""%masked_cart_id""","Oh noo, we have an UNDEFINED issue, see!",module,Magento_QuoteGraphQl
```

1. Dans le panneau d’administration, accédez à **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL All Stores]** > **[!UICONTROL Create Store View]** pour créer une vue de magasin.
1. Définissez **[!UICONTROL Code]** sur *test*.
1. Attribuez la langue `german` à la vue de magasin nouvellement créée.
1. Exécutez `setup:upgrade` et `setup:static-content:deploy -f`.
1. Exécutez la requête GraphQL suivante avec l’en-tête `Store:test` :

```graphql
mutation {
    placeOrder(input: { cart_id: "test" }) {
        orderV2 {
            id
            number
        }
    }
}
```

<u>Résultats attendus</u> :

Réponse d’erreur correcte :

```graphql
{
    "errors": [
        {
            "message": "Oh noo, we have an UNDEFINED issue, see!",
            "locations": [
                {
                    "line": 2,
                    "column": 2
                }
            ],
            "path": [
                "placeOrder"
            ],
            "extensions": {
                "category": "graphql-input",
                "error_code": "CART_NOT_FOUND"
            }
        }
    ],
    "data": {
        "placeOrder": null
    }
}
```

<u>Résultats réels</u> :

Le `error_code` renvoyé est *UNDEFINED* :

```graphql
{
    "errors": [
        {
            "message": "Oh noo, we have an UNDEFINED issue, see!",
            "locations": [
                {
                    "line": 2,
                    "column": 2
                }
            ],
            "path": [
                "placeOrder"
            ],
            "extensions": {
                "category": "graphql-input",
                "error_code": "UNDEFINED"
            }
        }
    ],
    "data": {
        "placeOrder": null
    }
}
```

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
