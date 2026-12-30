---
title: 'ACSD-61199 : l’onglet de la page CMS [!UICONTROL Hierarchy] n’affiche pas la structure d’arborescence appropriée'
description: Appliquez le correctif ACSD-61199 pour résoudre le problème d’Adobe Commerce en raison duquel l’onglet *[!UICONTROL Hierarchy]* de la page CMS n’affiche pas une arborescence appropriée lors de la modification d’une page CMS avec un existant *[!UICONTROL Hierarchy]*.
feature: Page Content
role: Admin, Developer
exl-id: f541d001-9680-431a-9a62-816c2d10b6d5
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 17d326fa-534a-55a5-b46f-8ae1de1e2f75
    internal-label: Page Content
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
source-wordcount: '289'
ht-degree: 0%
---
# ACSD-61199 : l’onglet [!UICONTROL Hierarchy] de la page CMS n’affiche pas la structure d’arborescence appropriée

Le correctif ACSD-61199 corrige le problème où l’onglet *[!UICONTROL Hierarchy]* de la page CMS n’affiche pas une arborescence appropriée lors de la modification d’une page CMS avec un *[!UICONTROL Hierarchy]* existant. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.54 est installée. L’ID du correctif est ACSD-61199. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.8.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.7

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

L’onglet *[!UICONTROL Hierarchy]* de la page CMS n’affiche pas une arborescence appropriée lors de la modification d’une page CMS avec un *[!UICONTROL Hierarchy]* existant.

<u>Procédure à suivre</u> :

1. Accédez à **[!UICONTROL Admin]** > **[!UICONTROL Content]** > **[!UICONTROL Pages]**.
1. Créez un nouveau **[!UICONTROL CMS page]**. Il est ajouté à la racine du site web à l’emplacement *[!UICONTROL Hierarchy]*.
1. Enregistrez la page.
1. Accédez à **[!UICONTROL Admin]** > **[!UICONTROL Content]** > **[!UICONTROL Hierarchy]**.
1. Ajoutez d’autres pages existantes à *[!UICONTROL Hierarchy]*.
1. Enregistrez le *[!UICONTROL Hierarchy]*.
1. Accédez à **[!UICONTROL Admin]** > **[!UICONTROL Content]** > **[!UICONTROL Pages]**.
1. Modifiez l’une des pages existantes et ouvrez *[!UICONTROL Hierarchy]*.

<u>Résultats attendus</u> :

Le *[!UICONTROL Hierarchy]* se charge comme prévu.

<u>Résultats réels</u> :

Le *[!UICONTROL Hierarchy]* n&#39;est pas chargé dans l&#39;onglet.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

[[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
