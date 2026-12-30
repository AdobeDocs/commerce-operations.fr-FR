---
title: 'ACSD-66302 : éléments de liste de souhaits filtrés par ID de magasin au lieu de site web'
description: Appliquez le correctif ACSD-66302 pour résoudre le problème Adobe Commerce où les éléments de liste de souhaits sont filtrés par identifiant de magasin au lieu de site web dans les requêtes [!DNL GraphQL].
feature: GraphQL
role: Admin, Developer
type: Troubleshooting
exl-id: c1a9eadc-0321-4f5c-ba82-533286a1f24f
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
source-wordcount: '336'
ht-degree: 0%
---
# ACSD-66302 : éléments de liste de souhaits filtrés par ID de magasin au lieu de site web

Le correctif ACSD-66302 corrige le problème de filtrage des éléments de liste de souhaits par ID de magasin plutôt que par site web dans les requêtes [!DNL GraphQL]. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.69 est installée. L’ID du correctif est ACSD-66302. Notez que ce problème doit être résolu dans Adobe Commerce 2.4.9.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.8

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.8 - 2.4.8-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Les éléments de liste de souhaits sont incorrectement filtrés par ID de boutique plutôt que par site web.

<u>Procédure à suivre</u> :

1. Créez un produit simple.
1. Créez un magasin supplémentaire.
1. Dans Admin, accédez à **[!UICONTROL Stores]** > *[!UICONTROL Settings]* > **[!UICONTROL Configuration]** > **[!UICONTROL Customers]** > **[!UICONTROL Wish List]** > **[!UICONTROL General Options]**, puis définissez **[!UICONTROL Enable Multiple Wish Lists]** sur `Yes`.
1. Accédez à **[!UICONTROL Stores]** > *[!UICONTROL Settings]* > **[!UICONTROL Configuration]** > **[!UICONTROL General]** > **[!UICONTROL Web]** > **[!UICONTROL Url Options]**, puis définissez **[!UICONTROL Add Store Code to Urls]** sur `Yes`.
1. Créez un compte client.
1. Utilisez une requête [!DNL GraphQL] pour récupérer le jeton d’authentification du client.
1. Connectez-vous en tant que client.
1. Select le **[!UICONTROL Default Store View]** et ajoutez le produit à la liste de souhaits.
1. Basculez l&#39;affichage du magasin sur *test*.
1. Vérifiez que le produit apparaît toujours dans la liste de souhaits (comportement correct).
1. Exécutez la requête [!DNL GraphQL] suivante :

   ```text
   {
     customer {
       wishlists {
         id
         name
         items_count
         items_v2 {
           items {
             id
             product {
               uid
               name
               sku
             }
           }
         }
       }
     }
   }
   ```

1. Exécutez la requête sur le magasin par défaut. Le produit s’affiche alors comme prévu.
1. Exécutez la même requête sur le magasin de test - le produit n’apparaît pas.

<u>Résultats attendus</u> :

Le produit doit être visible dans toutes les vues de magasin sur le même site web via les requêtes [!DNL GraphQL].

<u>Résultats réels</u> :

Le produit disparaît de la liste de souhaits lors du changement d’affichage de la boutique.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
