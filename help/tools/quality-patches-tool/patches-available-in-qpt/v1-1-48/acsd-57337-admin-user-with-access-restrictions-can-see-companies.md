---
title: 'ACSD-57337 : l’utilisateur administrateur avec des restrictions d’accès peut afficher toutes les sociétés dans la grille *Sociétés*'
description: Appliquez le correctif ACSD-57337 pour résoudre le problème d’Adobe Commerce en raison duquel un utilisateur administrateur disposant de restrictions d’accès à des sites web spécifiques pouvait afficher les sociétés de tous les sites web dans la grille *Sociétés*.
feature: Companies, B2B, Configuration
role: Admin, Developer
exl-id: 7a05d335-5ed8-460e-80c4-dbc51d06c5bd
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: e9004f3c-09ae-5d24-acd2-fa0987fdb66e
    internal-label: Companies
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
subfeature_v2:
  - id: f56d26ed-050b-4fb7-b29b-8e6e994e80a2
    internal-label: B2B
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
source-wordcount: '368'
ht-degree: 0%
---
# ACSD-57337 : l’utilisateur administrateur avec des restrictions d’accès peut afficher toutes les sociétés dans la grille *Sociétés*

Le correctif ACSD-57337 corrige le problème en raison duquel un utilisateur administrateur disposant de restrictions d’accès à des sites web spécifiques pouvait afficher les sociétés de tous les sites web dans la grille *Sociétés*. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.48 est installée. L’ID du correctif est ACSD-57337. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.5.0.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.5

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.5-p6

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Un utilisateur administrateur disposant de restrictions d’accès à des sites web spécifiques peut afficher les sociétés de tous les sites web dans la grille *Sociétés*.

<u>Procédure à suivre</u> :

1. Créez un site web, un magasin et une révision supplémentaires.
1. Créez quelques sociétés affectées à différents sites web.
1. Créez un rôle d’utilisateur administrateur et définissez l’étendue du rôle sur le site web créé.
1. Créez un administrateur et affectez-le au rôle créé.
1. Connectez-vous avec un nouvel administrateur.
1. Ouvrez **[!UICONTROL Customers]** > **[!UICONTROL Companies]** et observez la liste des sociétés.

<u>Résultats attendus</u> :

Les sociétés qui ont été affectées au site web supplémentaire sont visibles dans la grille *Sociétés*.

<u>Résultats réels</u> :

Toutes les sociétés sont visibles dans la grille *Sociétés*.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
