---
title: 'ACSD-53636 : le prix normal n''est pas affiché sur la page [!UICONTROL Product Listing]'
description: Appliquez le correctif ACSD-53636 pour résoudre le problème d’Adobe Commerce où le prix normal n’est pas affiché sur les pages *[!UICONTROL Product Listing]* pour les produits configurables qui ont des produits enfants avec des prix spéciaux.
feature: Catalog Management, Products
role: Admin, Developer
exl-id: e6d66ae4-2c21-466a-b03c-a1f486e7fa29
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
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
source-wordcount: '403'
ht-degree: 0%
---
# ACSD-53636 : le prix normal n&#39;est pas affiché sur la page *[!UICONTROL Product Listing]*

Le correctif ACSD-53636 corrige le problème où le prix normal n&#39;est pas affiché sur *[!UICONTROL Product Listing]* pages pour les produits configurables qui ont des produits enfants avec des prix spéciaux. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.43 est installée. L’ID du correctif est ACSD-53636. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.3 - 2.4.4-p6

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Le prix normal ne s&#39;affiche pas sur *[!UICONTROL Product Listing]* pages pour les produits configurables qui ont des produits enfants avec des prix spéciaux.

<u>Procédure à suivre</u> :

1. Connectez-vous à l’administrateur, accédez à **[!UICONTROL Admin]** > **[!UICONTROL Catalog]** et créez ou ouvrez tout produit configurable.
2. Ouvrez le produit enfant et ajoutez un prix spécial à l&#39;ensemble ou à l&#39;un des produits enfants et enregistrez le produit.
3. Accédez à l’interface utilisateur et ouvrez la page **[!UICONTROL Product Detail]** du produit configurable. Sur les échantillons du produit enfant au prix spécial, le *[!UICONTROL Regular price]* est barré (prévu).
4. Accédez à l’interface utilisateur frontale et ouvrez la page **[!UICONTROL Product Listing]** pour le produit configurable avec un prix spécial. Veillez à ce que les modifications de l’échantillon de produit configurable n’affichent pas le prix normal, contrairement à *[!UICONTROL Product Detail Page]* et à d’autres produits simples.

<u>Résultats attendus</u> :

Sur la page *[!UICONTROL Product Listing]*, le produit configurable affiche le prix normal de son produit enfant.

<u>Résultats réels</u> :

Sur la page *[!UICONTROL Product Listing]*, le produit configurable n’affiche pas le prix normal de son produit enfant.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
