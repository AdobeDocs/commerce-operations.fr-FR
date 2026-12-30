---
title: 'MDVA-42768 : GraphQL affiche un prix incorrect lorsque les produits enfants sont en rupture de stock'
description: Le correctif MDVA-42768 corrige le problème en raison duquel GraphQL affiche un prix incorrect lorsque les produits enfants qu’un produit configurable est en rupture de stock. Ce correctif est disponible lorsque l’[Outil de correctifs de la qualité (QPT)](https://experienceleague.adobe.com/fr/docs/commerce-operations/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches) 1.1.10 est installé. L’ID du correctif est MDVA-42768. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.5.
feature: GraphQL, Orders, Products
role: Admin
exl-id: 9f6ab418-2267-4548-952a-17dc8295f632
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: c32adafa-ed01-4b31-997e-2413013911b0
    internal-label: Integrations
subfeature_v2:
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
source-wordcount: '432'
ht-degree: 0%
---
# MDVA-42768 : GraphQL affiche un prix incorrect lorsque les produits enfants sont en rupture de stock

Le correctif MDVA-42768 corrige le problème en raison duquel GraphQL affiche un prix incorrect lorsque les produits enfants qu’un produit configurable est en rupture de stock. Ce correctif est disponible lorsque l&#39;outil [Quality Patches Tool (QPT)](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.10 est installé. L’ID du correctif est MDVA-42768. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.5.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.2

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.3.4 - 2.4.3-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Lorsque les produits enfants d&#39;un produit configurable sont en rupture de stock et que le paramètre Afficher les produits en rupture de stock est activé, la requête GraphQL affiche le prix normal du produit comme **0**.

<u>Conditions Préalables</u> :

Des exemples de données sont installés.

<u>Procédure à suivre</u> :

1. Activez le paramètre Afficher le produit en rupture de stock dans l’administration Commerce en accédant à **Magasins** > **Configuration** > **Catalogue** > **Inventaire**.
1. Créez un produit configurable et affectez-lui un produit enfant simple.
1. Définissez l’inventaire de la variante (simple) du produit sur **En rupture de stock**.
1. Réindexez.
1. Exécutez la requête GraphQL ci-dessous :

   ```GraphQL
   query {
     products(filter: { sku: { eq: "MH01" } }) {
       items {
         sku
         price_range {
           minimum_price {
             regular_price {
               value
               currency
             }
             final_price {
               value
               currency
             }
             discount {
               amount_off
               percent_off
             }
           }
           maximum_price {
             regular_price {
               value
               currency
             }
             final_price {
               value
               currency
             }
             discount {
               amount_off
               percent_off
             }
           }
         }
       }
     }
   }
   ```

1. Vérifiez la section de réponse `minimum_price` > `regular price`.

<u>Résultats attendus</u> :

Le prix normal minimum ne s’affiche pas en tant que 0 en réponse.

<u>Résultats réels</u> :

Le prix normal minimum = 0 en réponse.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur l’outil de correctifs de la qualité, voir :

* Publication de l’outil de correctifs de qualité [Un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant l&#39;outil de correctifs de qualité](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!DNL Quality Patches Tool].

Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
