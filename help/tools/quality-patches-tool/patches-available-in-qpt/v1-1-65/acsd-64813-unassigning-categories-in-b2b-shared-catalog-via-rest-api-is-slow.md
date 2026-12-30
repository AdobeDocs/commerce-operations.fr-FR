---
title: 'ACSD-64813 : l’annulation de l’affectation de catégories dans le catalogue partagé [!DNL B2B] via l’API REST est lente'
description: Appliquez le correctif ACSD-64813 pour résoudre le problème d’Adobe Commerce en raison duquel l’annulation de l’affectation de catégories dans un catalogue partagé [!DNL B2B] via l’API REST est lente.
feature: B2B, REST, Categories
role: Admin, Developer
type: Troubleshooting
exl-id: e6fd89c2-d3c0-462f-b328-7a80b456d96d
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
  - id: c4f010fa-1478-4300-a88d-706fbc036a7a
    internal-label: APIs and SDKs
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
subfeature_v2:
  - id: f56d26ed-050b-4fb7-b29b-8e6e994e80a2
    internal-label: B2B
  - id: e0ca0e7a-9738-48d1-b98b-615468ab4aaf
    internal-label: REST API
  - id: e91a50b1-0b31-436e-9033-00e4776e94cb
    internal-label: Categories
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
source-wordcount: '339'
ht-degree: 0%
---
# ACSD-64813 : l’annulation de l’affectation de catégories dans le catalogue partagé [!DNL B2B] via l’API REST est lente

Le correctif ACSD-64813 corrige le problème de lenteur de l’annulation de l’affectation de catégories dans un catalogue partagé [!DNL B2B] via l’API REST. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.65 est installée. L’ID du correctif est ACSD-64813. Notez que ce problème doit être résolu dans Adobe Commerce 2.4.9.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.7-p3

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.8

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

L’annulation de l’affectation de catégories dans un catalogue partagé [!DNL B2B] via l’API REST est lente.

<u>Procédure à suivre</u> :

1. Activer **[!UICONTROL B2B]**, **[!UICONTROL Company]** et **[!UICONTROL Shared Catalog]**.
1. générer 30 000 produits actifs en stock ;
1. Créez un [catalogue partagé personnalisé](https://experienceleague.adobe.com/fr/docs/commerce-admin/b2b/shared-catalogs/catalog-shared#actions-controls) et affectez-y tous les produits.
1. Créez une catégorie sous la catégorie racine par défaut et attribuez-lui quelques produits.
1. Utilisez le jeton d’administration pour appeler le point d’entrée de l’API REST `rest/all/V1/sharedCatalog/<shared_catalog_id>/assignCategories` avec le nouvel ID de catégorie.

   ```json
   {
     "categories": [
       { "id": <new category id> }
     ]
   }
   ```

1. Vérifiez que la réponse est *true*.
1. Exécuter `bin/magento cron:run` deux fois ou effectuer une réindexation.
1. Utilisez le jeton d’administration pour appeler le point d’entrée de l’API REST `rest/all/V1/sharedCatalog/<shared_catalog_id>/unassignCategories` avec le nouvel ID de catégorie.

   ```json
   {
     "categories": [
       { "id": <new category id> }
     ]
   }
   ```

<u>Résultats attendus</u> :

L&#39;opération devrait être terminée dans un délai raisonnable (moins de deux minutes).

<u>Résultats réels</u> :

L’exécution prend environ 30 minutes ou génère une erreur de temporisation.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
