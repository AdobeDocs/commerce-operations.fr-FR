---
title: 'ACSD-54319 : le prix du produit affiche zéro dans le rapport *[!UICONTROL Products in Carts]*'
description: Appliquez le correctif ACSD-54319 pour résoudre le problème Adobe Commerce où le prix du produit affiche zéro dans le rapport *[!UICONTROL Products in Carts]*
feature: Reporting, Products
role: Admin, Developer
exl-id: 10052d32-99f8-4b45-9fe9-a4c45bcaaa44
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: f42e0a1a-0d79-488d-a83f-f2c30672b137
    internal-label: Reporting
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
source-wordcount: '296'
ht-degree: 0%
---
# ACSD-54319 : le prix du produit affiche zéro dans le rapport *[!UICONTROL Products in Carts]*

Le correctif ACSD-54319 corrige le problème en raison duquel le prix du produit affichait zéro dans le rapport *[!UICONTROL Products in Carts]*. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.40 est installée. L’ID du correctif est ACSD-54319. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.5-p3

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.2 - 2.4.5-p5

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Le prix du produit affiche zéro dans le rapport *[!UICONTROL Products in Carts]*.

<u>Procédure à suivre</u> :

1. Définir **[!UICONTROL Catalog Price Scope]** sur **[!UICONTROL Website]** de **[!UICONTROL Stores]** > **[!UICONTROL Configuration]** > **[!UICONTROL Catalog]** > **[!UICONTROL Catalog]** > **[!UICONTROL Price]** > **[!UICONTROL Catalog Price Scope]**.
1. Créez un second site web à partir de **[!UICONTROL Stores]** > **[!UICONTROL All Stores]**.
1. Créez un produit à partir de **[!UICONTROL Catalog]** > **[!UICONTROL Products]**.
1. Affectez ce produit au deuxième site web uniquement.
1. Ajoutez un produit au panier à partir du deuxième site web.
1. Accédez à la grille **[!UICONTROL Admin]** > **[!UICONTROL Reports]** > **[!UICONTROL Marketing]** > **[!UICONTROL Products In Carts]**.
1. Vérifiez la colonne *[!UICONTROL Price]* dans la grille *[!UICONTROL Products In Carts]*.

<u>Résultats attendus</u> :

Le prix du produit n&#39;est pas nul dans la grille de rapports *[!UICONTROL Products in Carts]*.

<u>Résultats réels</u> :

Le prix du produit est nul dans la grille de rapports *[!UICONTROL Products in Carts]*.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
