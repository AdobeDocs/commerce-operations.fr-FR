---
title: 'ACSD-65777 : champ « types » manquant pour les types d’images de produit dans la requête GraphQL « MediaGallery »'
description: Appliquez le correctif ACSD-65777 pour résoudre le problème Adobe Commerce en raison duquel le champ « types » était manquant pour les types d’images de produit dans la requête GraphQL « MediaGallery ».
feature: GraphQL, Media
role: Admin, Developer
type: Troubleshooting
exl-id: 20866963-54a3-4859-9c2d-716945e37156
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4ca54350-01cb-5b22-8966-5f2873dc6d90
    internal-label: Media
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
source-wordcount: '261'
ht-degree: 0%
---
# ACSD-65777 : champ **[!UICONTROL types]** manquant pour les types d’images de produit dans la requête GraphQL `MediaGallery`

Le correctif ACSD-65777 corrige le problème en raison duquel le champ **[!UICONTROL types]** était manquant pour les types d’images de produit dans la requête GraphQL `MediaGallery`. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.66 est installée. L’ID du correctif est ACSD-65777. Notez que ce problème doit être résolu dans Adobe Commerce 2.4.9.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.8

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.8

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Le champ **[!UICONTROL types]** est manquant pour les types d’images de produit lors de la récupération de données multimédia via la requête GraphQL `MediaGallery`.

<u>Procédure à suivre</u> :

1. Créez un produit.
1. Chargez une image sur le produit.
1. Récupérez les données multimédia à l’aide du GraphQL suivant.

   ```text
   query{
     products(search:"",filter:{sku:{eq:"p1"}})\{
       items{
         media_gallery{
           disabled
           label
           position
           url
         }
         media_gallery_entries\{
           types
         }
       }
     }
   }
   ```

<u>Résultats attendus</u> :

L’interface GraphQL `media_gallery` doit inclure le champ **[!UICONTROL types]**.

<u>Résultats réels</u> :

Le `media_gallery` ne contient pas le champ **[!UICONTROL types]** de média.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
