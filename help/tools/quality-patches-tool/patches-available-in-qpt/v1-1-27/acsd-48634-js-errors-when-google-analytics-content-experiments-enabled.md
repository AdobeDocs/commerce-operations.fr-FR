---
title: 'ACSD-48634 : [!DNL JS] erreurs lorsque [!DNL Google Analytics Content Experiments] est activé'
description: Appliquez le correctif ACSD-48634 pour corriger [!DNL JS] erreurs sur une page de mise à jour [!DNL staging] lorsque [!DNL Google Analytics Content Experiments] est activé.
feature: Catalog Management, Categories, Console, Page Content
role: Admin
exl-id: 99368346-157f-4283-bb8c-192a62501717
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: 17d326fa-534a-55a5-b46f-8ae1de1e2f75
    internal-label: Page Content
  - id: 125c1f49-aefd-5f34-a252-288937f95f6b
    internal-label: Marketing Tools
subfeature_v2:
  - id: e91a50b1-0b31-436e-9033-00e4776e94cb
    internal-label: Categories
  - id: c4af0798-d497-5e6b-8380-19812c26d00a
    internal-label: Console
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '393'
ht-degree: 14%
---
# ACSD-48634 : [!DNL JS] erreurs lorsque [!DNL Google Analytics Content Experiments] est activé

Le correctif ACSD-48634 corrige [!DNL JS] erreurs sur une page de mise à jour [!DNL staging] lorsque [!DNL Google Analytics Content Experiments] est activé. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.27 est installée. L’ID du correctif est ACSD-48634. Notez que le problème a été résolu dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.5

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.3.7 - 2.4.6

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

[!DNL JS] erreurs se produisent sur une page de mise à jour [!DNL staging] lorsque [!DNL Google Analytics Content Experiments] est activé.

<u>Procédure à suivre</u> :

1. Dans **[!UICONTROL Admin]** > **[!UICONTROL Stores]** > **[!UICONTROL All Stores]**, créez un site web, un magasin et un **[!UICONTROL Store View]** supplémentaires. Vérifiez que **[!UICONTROL Store View]** est *[!UICONTROL Enabled]*.
1. Configurez **[!DNL Configure Google Analytics]** en accédant à **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Sales]** > **[!UICONTROL Google API]** :
   * Pour **[!DNL Main]** et les sites Web supplémentaires [!DNL scope] :
     * **[!UICONTROL Enabled]**: *[!UICONTROL Yes]*
     * **[!UICONTROL Account type]**: *[!UICONTROL Google Tag Manager]*
     * **[!UICONTROL Anonymize IP]**: *[!UICONTROL Yes]*
     * **[!UICONTROL Enable Content Experiments]**: *[!UICONTROL Yes]*
     * **[!UICONTROL Container Id]**: *[!UICONTROL (GTM container ID)]*
     * **[!DNL Uncheck]** *[!UICONTROL Use Default]* pour les autres champs, mais ne les modifiez pas.
   * Pour **[!DNL Default Config]** [!DNL scope] :
     * **[!UICONTROL Enabled]**: *[!UICONTROL Yes]*
     * **[!UICONTROL Account type]**: *[!UICONTROL Universal Analytics]*
     * **[!UICONTROL Account Number]**: *[!UICONTROL (Universal Analytics account number)]*
     * **[!UICONTROL Anonymize IP]**: *[!UICONTROL Yes]*
     * **[!UICONTROL Enable Content Experiments]**: *[!UICONTROL Yes]*
1. Désactivez **[!DNL Configure Google Analytics]** sur **[!DNL Default Config]** [!DNL scope] en modifiant **[!UICONTROL Enable]** de *[!UICONTROL Yes]* à *[!UICONTROL No]*. Veillez à ne rien changer d’autre !
1. Accédez à **[!UICONTROL Catalog]** > **[!UICONTROL Categories]**.
1. Créez et modifiez un(e) **[!UICONTROL category]** et ajoutez-y une mise à jour planifiée :
   * Tout nom, date de début dans le futur, date de fin dans le futur et toute modification dans **[!UICONTROL category]** ([!UICONTROL For Example] : *[!UICONTROL disable category]*).
1. Enregistrez la mise à jour et recherchez les erreurs dans [!DNL browser developer console].

<u>Résultats attendus</u> :

Aucune erreur [!DNL JS] et les modifications apportées à la mise à jour [!DNL staging] ont été enregistrées.

<u>Résultats réels</u> :

[!DNL JS] erreurs sont visibles dans la console, le formulaire est mal formé et le [!DNL spinner] n’est jamais désactivé après l’enregistrement.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
