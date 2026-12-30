---
title: 'ACSD-66118 : la mise à jour de [!UICONTROL Store View Code] efface [!UICONTROL Design Configuration] paramètres si [!UICONTROL Configuration Cache] n’est pas actualisé'
description: Appliquez le correctif ACSD-66118 pour résoudre le problème d’Adobe Commerce où la mise à jour de [!UICONTROL Store View Code] efface le [!UICONTROL Design Configuration] (thème et paramètres personnalisés) si le [!UICONTROL Configuration Cache] n’est pas correctement actualisé.
feature: Cache, Configuration, Themes
role: Admin, Developer
type: Troubleshooting
exl-id: ecfdff54-99e0-4dbe-a0bb-80f60aafc7b6
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 8b440f30-6794-5ed6-981f-391de4e9b0cc
    internal-label: Themes
  - id: e7dae43f-215c-4cdf-90d3-c5a461a6e669
    internal-label: Admin tools and workspace
subfeature_v2:
  - id: b673188e-f9fa-492a-b470-c8f949bf7827
    internal-label: Cache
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
source-wordcount: '288'
ht-degree: 0%
---
# ACSD-66118 : la mise à jour de **[!UICONTROL Store View Code]** efface **[!UICONTROL Design Configuration]** paramètres si **[!UICONTROL Configuration Cache]** n’est pas actualisé

Le correctif ACSD-66118 corrige le problème en raison duquel la mise à jour de **[!UICONTROL Store View Code]** efface les paramètres **[!UICONTROL Design Configuration]** si le **[!UICONTROL Configuration Cache]** n’est pas actualisé. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.67 est installée. L’ID du correctif est ACSD-66118. Notez que ce problème doit être résolu dans Adobe Commerce 2.4.9.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.7-p4

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.8-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Les paramètres **[!UICONTROL Design Configuration]** (tels que le thème et les paramètres personnalisés) sont effacés lors de la mise à jour du champ **[!UICONTROL Store View Code]**, si le champ **[!UICONTROL Configuration Cache]** n’est pas actualisé.

<u>Procédure à suivre</u> :

1. Se connecter au panneau **[!UICONTROL Admin]**.
2. Accédez à **[!UICONTROL Stores]** > *[!UICONTROL Settings]* > **[!UICONTROL All Stores]**.
3. Modifiez une vue de magasin dont le thème personnalisé est configuré dans **[!UICONTROL Content]** > *[!UICONTROL Design]* > **[!UICONTROL Configuration]**.
4. Modifiez le champ **[!UICONTROL Code]** (par exemple, de `storeview_1` à `storeview_main`).
5. Cliquez sur **[!UICONTROL Save Store View]** pour enregistrer les modifications.
6. Actualisez ou rouvrez la page **[!UICONTROL Content]** > *[!UICONTROL Design]* > **[!UICONTROL Configuration]** pour le **[!UICONTROL Store View]** mis à jour et aucun thème ne sera sélectionné.

<u>Résultats attendus</u> :

Après la mise à jour du **[!UICONTROL Store View Code]**, le **[!UICONTROL Design Configuration]** (y compris le thème et les paramètres personnalisés) doit rester intact.

<u>Résultats réels</u> :

Le **[!UICONTROL Design Configuration]** est effacé. Le thème revient aux valeurs par défaut et les paramètres personnalisés sont perdus.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
