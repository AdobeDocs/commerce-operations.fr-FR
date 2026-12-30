---
title: 'ACSD-47292 : les produits groupés en rupture de stock ne sont pas disponibles dans la réponse GraphQL'
description: Appliquez le correctif ACSD-47292 pour résoudre le problème d’Adobe Commerce en raison duquel les produits en rupture de stock ne sont pas disponibles dans la réponse de GraphQL, même si l’option « Afficher les produits en rupture de stock » est définie sur Oui.
feature: Admin Workspace, Categories, GraphQL, Orders, Products
role: Admin
exl-id: 3b8114a3-cc45-4d65-af74-cb3e905d7f75
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: e7dae43f-215c-4cdf-90d3-c5a461a6e669
    internal-label: Admin tools and workspace
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: c32adafa-ed01-4b31-997e-2413013911b0
    internal-label: Integrations
subfeature_v2:
  - id: bb2df8be-afdd-4818-b6b5-95ca1dd3bc3a
    internal-label: Admin workspace
  - id: e91a50b1-0b31-436e-9033-00e4776e94cb
    internal-label: Categories
  - id: e396cff5-f586-484c-89f0-7f1da3308f92
    internal-label: GraphQL
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '421'
ht-degree: 0%
---
# ACSD-47292 : les produits groupés en rupture de stock ne sont pas disponibles dans la réponse GraphQL

Le correctif ACSD-47292 corrige le problème en raison duquel les produits en rupture de stock groupés ne sont pas disponibles dans la réponse GraphQL, même si [!UICONTROL Display Out-of-Stock Products] est défini sur *[!UICONTROL Yes]*. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.25 est installée. L’ID du correctif est ACSD-47292. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.6.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.5-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Les produits en rupture de stock groupés ne sont pas disponibles dans la réponse de GraphQL, même si [!UICONTROL Display Out-of-Stock Products] est défini sur *[!UICONTROL Yes]*.

<u>Procédure à suivre</u> :

1. Accédez à Admin Adobe Commerce > **[!UICONTROL System]** > **[!UICONTROL Configuration]** > **[!UICONTROL Catalog]** > **[!UICONTROL Inventory]** et définissez [!UICONTROL Display Out-of-Stock Products] sur *[!UICONTROL Yes]*.
1. Créez deux produits simples, s1 et s2.
1. Rendre s1 en rupture de stock et non visibles individuellement et s2 en stock et non visibles individuellement, et les affecter à une catégorie.
1. Créez un produit groupé avec au moins une option de produit et affectez s1 et s2 à cette option (type d’entrée « RadioButton »).
1. Enregistrez le produit groupé et affectez-le à une catégorie.
1. Accédez à la vitrine et ouvrez ce produit groupé. L’option en rupture de stock s1 est grisée mais visible.
1. Envoyer une requête GraphQL :

```GraphQL
{
  categoryList(filters: { ids: { in: ["3"] } }) {
    id
    name
    products(pageSize: 8, sort: { position: ASC }) {
      total_count
      items {
        id
        sku
        name
        ... on BundleProduct {
          url_key
          items {
            title
            sku
            options {
              quantity
              position
              is_default
              product {
                id
                name
                sku
              }
            }
          }
        }
      }
    }
  }
}
```

<u>Résultats attendus</u> :

l’option de lot s1 est répertoriée dans la réponse GraphQL, car [!UICONTROL Display Out-of-Stock Products] est défini sur *[!UICONTROL Yes]* et il est visible sur le storefront.

<u>Résultats réels</u> :

l’option de lot s1 n’est pas répertoriée dans la réponse GraphQL.

```GraphQL
"items": [
                                {
                                    "title": "oo1",
                                    "sku": "bundle2",
                                    "options": [
                                        {
                                            "quantity": 1,
                                            "position": 2,
                                            "is_default": false,
                                            "product": {
                                                "id": 2,
                                                "name": "s2",
                                                "sku": "s2"
                                            }
                                        }
                                    ]
                                }
                            ]
```

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
