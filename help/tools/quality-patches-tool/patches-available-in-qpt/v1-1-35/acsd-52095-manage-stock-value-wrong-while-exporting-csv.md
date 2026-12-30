---
title: 'ACSD-52095 : la gestion de la valeur boursière est incorrecte lors de l’exportation du fichier CSV'
description: Appliquez le correctif ACSD-52095 pour résoudre le problème d’Adobe Commerce en raison duquel la valeur du stock de gestion de produit est incorrecte lors de l’exportation du fichier CSV.
feature: Inventory, Products
role: Admin, Developer
exl-id: 1f8415aa-23c6-480a-b54d-37b2b2d3199a
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 8dc0e58b-adf0-51bb-8db5-bb36e3e656fb
    internal-label: Inventory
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
source-wordcount: '341'
ht-degree: 0%
---
# ACSD-52095 : valeur [!UICONTROL Manage Stock] incorrecte lors de l’exportation du fichier CSV

Le correctif ACSD-52095 corrige le problème en raison duquel la valeur du produit `manage_stock` est incorrecte lors de l’exportation du fichier CSV. Ce correctif est disponible lorsque la version [!DNL Quality Patches Tool (QPT)] 1.1.35 est installée. L’ID du correctif est ACSD-52095. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.5-p2

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.3.7 - 2.4.5-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

La valeur `manage_stock` est incorrectement définie sur 0 dans le fichier CSV après l’exportation du produit.

<u>Procédure à suivre</u> :

1. Accédez à **[!UICONTROL Admin]** > **[!UICONTROL Store]** > **[!UICONTROL Configuration]** > **[!UICONTROL Catalog]** > **[!UICONTROL Inventory]** > **[!UICONTROL Product Stock Options]** et définissez **[!UICONTROL Manage Stock]** = *[!UICONTROL No]*.
1. Créez un nouveau produit et enregistrez-le.
1. Accédez à **[!UICONTROL System]** > **[!UICONTROL Export]**.
1. Select *[!UICONTROL Entity Type]* = *[!UICONTROL Products]* et exportez les produits.
1. Vérifiez le fichier CSV généré : `manage_stock` = 0, `use_config_manage_stock` = 1.
1. Accédez à nouveau à **[!UICONTROL Admin]** > **[!UICONTROL Store]** > **[!UICONTROL Configuration]** > **[!UICONTROL Catalog]** > **[!UICONTROL Inventory]** > **[!UICONTROL Product Stock Options]**, puis définissez **[!UICONTROL Manage Stock]** = *[!UICONTROL Yes]*.
1. Accédez à **Système** > **Exporter**.
Select *[!UICONTROL Entity Type]* = *[!UICONTROL Products and export the products]*.
1. Vérifiez le fichier CSV généré : `manage_stock` = 0, `use_config_manage_stock` = 1.
1. Ouvrez le produit dans l’administration, accédez à **[!UICONTROL Advanced Inventory]** et vérifiez la valeur **[!UICONTROL Manage Stock]**.

<u>Résultats attendus</u>

La valeur **[!UICONTROL Manage Stock]** est *1* lorsqu’elle est activée pour les produits.

<u>Résultats réels</u>

La valeur **[!UICONTROL Manage Stock]** est *0* lorsqu’elle est activée pour les produits.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
