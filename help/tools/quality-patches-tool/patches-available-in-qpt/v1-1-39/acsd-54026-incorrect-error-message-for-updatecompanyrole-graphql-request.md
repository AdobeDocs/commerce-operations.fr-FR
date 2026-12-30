---
title: 'ACSD-54026 : message d’erreur incorrect pour la requête GraphQL updateCompanyRole'
description: Appliquez le correctif ACSD-54026 pour résoudre le problème d’Adobe Commerce en présence d’un message d’erreur incorrect pour une requête de GraphQL updateCompanyRole destinée à un utilisateur non autorisé.
feature: Roles/Permissions
role: Admin, Developer
exl-id: 21695333-5f18-48db-acde-246f269dd691
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: e439352c-5b67-587d-b34e-d2a0aa5a0242
    internal-label: Roles/Permissions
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
source-wordcount: '321'
ht-degree: 0%
---
# ACSD-54026 : message d’erreur incorrect pour la requête GraphQL `updateCompanyRole`

Le correctif ACSD-54026 corrige le problème en raison duquel un message d’erreur incorrect apparaît pour une requête GraphQL `updateCompanyRole` pour un utilisateur non autorisé. Ce correctif est disponible lorsque la version [!DNL Quality Patches Tool (QPT)] 1.1.39 est installée. L’ID du correctif est ACSD-54026. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.6

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.6 - 2.4.6-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Obtention d&#39;un message d&#39;erreur incorrect pour une requête GraphQL `updateCompanyRole` pour un utilisateur non autorisé.

<u>Procédure à suivre</u> :

1. Activez la société B2B dans la configuration.
1. Créez une entreprise.
1. Envoyez une requête GraphQL `updateCompanyRole` sans transmettre de jeton porteur ou avec un jeton porteur non valide.
1. Observez le message d’erreur dans la réponse de GraphQL.

<u>Résultats attendus</u> :

Le message d&#39;erreur suivant s&#39;affiche : *Le client actuel n&#39;est pas autorisé.*

<u>Résultats réels</u> :

Le message d&#39;erreur suivant s&#39;affiche : *Le client n&#39;est pas un utilisateur de la société.*

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
