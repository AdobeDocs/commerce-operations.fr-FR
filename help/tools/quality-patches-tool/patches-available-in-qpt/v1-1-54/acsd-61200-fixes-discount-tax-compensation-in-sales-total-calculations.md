---
title: 'ACSD-61200 : fixe la compensation de taxe de remise dans les calculs de total des ventes'
description: Appliquez le correctif ACSD-61200 pour résoudre le problème Adobe Commerce où *[!UICONTROL Discount Tax Compensation Amount]* et *[!UICONTROL Shipping Discount Tax Compensation Amount]* sont absents des calculs de total des ventes, ce qui entraîne des incohérences entre les données des commandes client et les données des rapports sur les coupons.
feature: Reporting, Taxes
role: Admin, Developer
exl-id: eb908827-de29-4b2c-b094-b5db0931cd52
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: f42e0a1a-0d79-488d-a83f-f2c30672b137
    internal-label: Reporting
  - id: 42e094d8-211b-5acf-b52f-d8979151ab30
    internal-label: Taxes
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
source-wordcount: '392'
ht-degree: 16%
---
# ACSD-61200 : fixe la compensation de taxe de remise dans les calculs de total des ventes

Le correctif ACSD-61200 corrige le problème en raison duquel *[!UICONTROL Discount Tax Compensation Amount]* et *[!UICONTROL Shipping Discount Tax Compensation Amount]* sont absents des calculs *[!UICONTROL Total Amount]* et *[!UICONTROL Total Amount Actual]*, ce qui entraîne des incohérences entre les données des commandes client et les données des rapports sur les coupons. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.54 est installée. L’ID du correctif est ACSD-61200. Notez que le problème est planifié pour être corrigé dans la version 2.4.8 d’Adobe Commerce.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

- Adobe Commerce (toutes les méthodes de déploiement) 2.4.6

**Compatible avec les versions d’Adobe Commerce :**

- Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Inexactitudes dans les données de rapport des commandes client et des coupons en raison de *[!UICONTROL Discount Tax Compensation Amount]* et *[!UICONTROL Shipping Discount Tax Compensation Amount]* manquants dans les calculs du total des ventes.

<u>Procédure à suivre</u> :

1. Créez un [!UICONTROL Tax Zone] et un [!UICONTROL Tax Rule].
1. Définissez les configurations de taxe suivantes :
   - **[!UICONTROL Tax Class for Shipping]** = [!UICONTROL Taxable Goods]
   - **[!UICONTROL Catalog Prices]** = [!UICONTROL Including Tax]
   - **[!UICONTROL Shipping Prices]** = [!UICONTROL Including Tax]
   - **[!UICONTROL Apply Discount on Prices]** = [!UICONTROL Including Tax]
   - **[!UICONTROL Display Product Prices in Catalog]** = [!UICONTROL Including Tax]
   - **[!UICONTROL Display Shipping Prices]** = [!UICONTROL Including Tax]
1. Mettez à jour les paramètres d&#39;affichage suivants pour les commandes, les factures et les avoirs :
   - **[!UICONTROL Display Prices]** = [!UICONTROL Including Tax]
   - **[!UICONTROL Display Subtotal]**= [!UICONTROL Including Tax]
   - **[!UICONTROL Display Shipping Amount]** = [!UICONTROL Including Tax]
1. Créez un [!UICONTROL Cart Price Rule] avec un coupon pour une remise de 10 %.
1. Terminez une commande à l’aide du bon et générez une facture et une expédition.
1. Accédez à **[!UICONTROL Reports]** > **[!UICONTROL Sales]** > **[!UICONTROL Coupons]** et générez un rapport.
1. Comparez les données de la synthèse des commandes à celles du rapport.

<u>Résultats attendus</u> :

Les calculs *[!UICONTROL Total Amount]* et *[!UICONTROL Total Amount Actual]* incluent à la fois *[!UICONTROL Discount Tax Compensation Amount]* et *[!UICONTROL Shipping Discount Tax Compensation Amount]*, correspondant au résumé de la commande avec les données du rapport.

<u>Résultats réels</u> :

Les données de commande client et de rapport de coupon ne correspondent pas, car les valeurs *[!UICONTROL Discount Tax Compensation Amount]* et *[!UICONTROL Shipping Discount Tax Compensation Amount]* sont absentes des calculs.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

- Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
- Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

[[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
