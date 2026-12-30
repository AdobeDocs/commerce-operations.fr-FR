---
title: 'ACP2E-3767 : l’option Dernier lot réapparaît après l’enregistrement d’un produit groupé'
description: Appliquez le correctif ACP2E-3767 pour résoudre le problème d’Adobe Commerce en raison duquel la dernière option de bundle d’un produit groupé n’a pas pu être supprimée.
feature: Products, Catalog Management
role: Admin, Developer
type: Troubleshooting
exl-id: 8c0645e3-47ab-4604-a9db-b070c3779e78
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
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
source-wordcount: '295'
ht-degree: 0%
---
# ACP2E-3767 : l’option Dernier lot réapparaît après l’enregistrement d’un produit groupé

Le correctif ACP2E-3767 corrige le problème où la dernière option de lot réapparaît après l’enregistrement du produit du lot. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.69 est installée. L’ID du correctif est ACP2E-3767. Notez que ce problème doit être résolu dans Adobe Commerce 2.4.9.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.7-p1

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.8-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Impossible de supprimer la dernière option de lot d’un produit du lot.

<u>Procédure à suivre</u> :

1. Accédez à **[!UICONTROL Catalog]** > **[!UICONTROL Products]** > **[!UICONTROL Add Product]**.
1. Select **[!UICONTROL Simple Product]** dans la liste déroulante.
1. Saisissez les données requises et enregistrez-les.
1. Accédez à **[!UICONTROL Catalog]** > **[!UICONTROL Products]** > **[!UICONTROL Add Product]**.
1. Select **[!UICONTROL Bundle Product]** dans la liste déroulante.
1. Saisissez les données requises.
1. Dans Éléments de bundle, cliquez sur **[!UICONTROL Add Option]**.
1. Ajoutez un titre à la nouvelle option, puis cliquez sur **[!UICONTROL Add Products to Option]**.
1. Select le produit simple créé précédemment, puis **[!UICONTROL Add Selected Products]**.
1. Enregistrez le produit groupé.
1. Supprimez l’option de lot et enregistrez.

<u>Résultats attendus</u> :

1. L’option de lot a été supprimée.
1. Un message s’affiche si la suppression n’est pas autorisée.

<u>Résultats réels</u> :

1. L’option de lot reste active.
1. Aucune erreur ou notification n’est affichée.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
