---
title: 'ACSD-53845 : problème de délai d’expiration de connexion MySQL lorsque max_messages du client = 0'
description: Appliquez le correctif ACSD-53845 pour résoudre le problème d’Adobe Commerce où la connexion MySQL expire lorsque le client « max_messages = 0 ».
feature: REST, Configuration
role: Admin, Developer
exl-id: 437e29f4-b11a-466c-9928-3867821d2b8d
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: c4f010fa-1478-4300-a88d-706fbc036a7a
    internal-label: APIs and SDKs
subfeature_v2:
  - id: e0ca0e7a-9738-48d1-b98b-615468ab4aaf
    internal-label: REST API
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-18
source-git-commit: ac422b32b3f7ae6980aef7a4f9f136ef23018701
workflow-type: tm+mt
source-wordcount: '294'
ht-degree: 0%
---
# ACSD-53845 : problème de délai d’expiration de connexion MySQL lors du client `max_messages = 0`

Le correctif ACSD-53845 corrige le problème où la connexion MySQL expire lorsque le client `max_messages = 0`. Ce correctif est disponible lorsque la version [!DNL Quality Patches Tool (QPT)] 1.1.42 est installée. L’ID du correctif est ACSD-53845. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.6

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.0 - 2.4.6-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

La connexion MySQL expire lorsque le client `max_messages = 0`.

Cependant, la connexion à la base de données sera restaurée lors du démarrage d&#39;une transaction.

<u>Procédure à suivre</u> :

1. Envoyez une requête pour mettre à jour les produits en bloc à l’aide du point d’entrée de l’API REST `async/bulk/V1/products`.
1. Vérifiez le statut dans la table `magento_operation`.

<u>Résultats attendus</u> :

Les produits sont mis à jour.

<u>Résultats réels</u> :

1. Une erreur est consignée :

   ```yaml
   report.CRITICAL: Message has been rejected: SQLSTATE[HY000]: General error: 2006 MySQL server has gone away [] []
   ```

1. Le *statut* de cette opération reste *4* dans la table `magento_operation`.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool]
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool]
* [Bonnes pratiques relatives à la modification des tables de base de données](/help/implementation-playbook/best-practices/development/modifying-core-and-third-party-tables.md#why-adobe-recommends-avoiding-modifications) dans le manuel Commerce Implementation Playbook

Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
