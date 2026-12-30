---
title: 'ACSD-48234 : le nombre d’éléments de catégorie du résultat de la recherche catalogue est incorrect lorsque [!UICONTROL Display Out of Stock Products] est activé'
description: Appliquez le correctif ACSD-48234 pour résoudre le problème d’Adobe Commerce où le résultat de la recherche catalogue affiche un nombre d’éléments de catégorie incorrect lorsque l’option [!UICONTROL Display Out of Stock Products] est activée.
feature: Admin Workspace, Categories, Catalog Management, Orders, Products, Search
role: Admin
exl-id: c177f12d-2db5-48e2-8f88-ff589cea4dd4
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: e7dae43f-215c-4cdf-90d3-c5a461a6e669
    internal-label: Admin tools and workspace
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
subfeature_v2:
  - id: bb2df8be-afdd-4818-b6b5-95ca1dd3bc3a
    internal-label: Admin workspace
  - id: e91a50b1-0b31-436e-9033-00e4776e94cb
    internal-label: Categories
  - id: a1d22079-48b9-5e69-9ee6-eb236068ef34
    internal-label: Search
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '349'
ht-degree: 0%
---
# ACSD-48234 : le résultat de la recherche catalogue indique un nombre d’éléments de catégorie **[!UICONTROL Display Out of Stock Products]** incorrect activé

Le correctif ACSD-48234 résout le problème où le résultat de la recherche catalogue affiche un nombre d’éléments de catégorie incorrect lorsque l’option **[!UICONTROL Display Out of Stock Products]** est activée. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.25 est installée. L’ID du correctif est ACSD-48234. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.6.


## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**
* Adobe Commerce (toutes les méthodes de déploiement) 2.4.5-p1

**Compatible avec les versions d’Adobe Commerce :**
* Adobe Commerce (toutes les méthodes de déploiement) 2.4.5 - 2.4.5-p4

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Le résultat de la recherche catalogue affiche un nombre d’éléments de catégorie incorrect lorsque l’option **[!UICONTROL Display Out of Stock Products]** est activée.

<u>Procédure à suivre</u> :

1. Accédez à **[!UICONTROL Stores]** > **[!UICONTROL Attributes]** > **[!UICONTROL Product]** et ouvrez l’attribut **[!UICONTROL color]**.
1. Ajoutez deux options, par exemple orange et vert. Enregistrez l’attribut.
1. Accédez à **[!UICONTROL Stores]** > **[!UICONTROL Attributes]** > **[!UICONTROL Attribute Set]** et ajoutez l’attribut **[!UICONTROL color]** au jeu d’attributs **[!UICONTROL Default]**.
1. Accédez à **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL CATALOG]** > **[!UICONTROL Inventory]** > **[!UICONTROL Stock Options]** et définissez **[!UICONTROL Display Out of Stock Products]** sur _Oui_.
1. Créez la catégorie « cat1 ».
1. Créez deux produits :
   1. Nom : prod1, Couleur : orange, Catégories : cat1.
   1. Nom : prod2, Couleur : vert, Catégories : cat1.
1. Ouvrez la catégorie cat1 sur le storefront.
1. Select la couleur orange au niveau de la navigation superposée.

<u>Résultats attendus</u> :

Seul le produit prod1 s&#39;affiche.

<u>Résultats réels</u> :

Les produits prod1 et prod2 sont affichés.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
