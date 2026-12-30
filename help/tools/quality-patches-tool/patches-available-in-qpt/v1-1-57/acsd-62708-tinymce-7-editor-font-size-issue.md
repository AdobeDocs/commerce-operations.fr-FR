---
title: 'ACSD-62708 : la taille de police de l’éditeur [!DNL TinyMCE] 7 dans le panneau d’administration affiche PT'
description: Appliquez le correctif ACSD-62708 pour résoudre le problème d’Adobe Commerce où la taille de police de l’éditeur [!DNL TinyMCE] 7 dans l’administration affiche PT et non PX. Désormais, vous pouvez également définir la taille de police en PX au lieu de PT.
feature: Admin Workspace
role: Admin, Developer
exl-id: 037a5831-dbc7-4834-ab8e-9b1f765b92b2
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: e7dae43f-215c-4cdf-90d3-c5a461a6e669
    internal-label: Admin tools and workspace
subfeature_v2:
  - id: bb2df8be-afdd-4818-b6b5-95ca1dd3bc3a
    internal-label: Admin workspace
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
source-wordcount: '290'
ht-degree: 0%
---
# ACSD-62708 : la taille de police de l’éditeur [!DNL TinyMCE] 7 dans le panneau d’administration affiche PT

Le correctif ACSD-62708 résout le problème où la taille de police de l’éditeur [!DNL TinyMCE] 7 dans le panneau d’administration s’affiche en PT au lieu de PX. Ce correctif vous permet de définir la taille de police en PX. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.57 est installée. L’ID du correctif est ACSD-62708. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.8.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.7-p3

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4-p11, 2.4.5-p10, 2.4.6-p8

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

L’éditeur [!DNL TinyMCE] 7 du panneau d’administration affiche la taille de la police en PT au lieu de PX.

<u>Procédure à suivre</u> :

1. Ouvrez la page de modification du produit dans le panneau d’administration.
1. Développez la section [!UICONTROL Content].
1. Vérifiez les contrôles de police dans l&#39;éditeur [!DNL TinyMCE].

<u>Résultats attendus</u> :

La taille de la police doit être en PX.

<u>Résultats réels</u> :

La taille de la police est en PT.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
