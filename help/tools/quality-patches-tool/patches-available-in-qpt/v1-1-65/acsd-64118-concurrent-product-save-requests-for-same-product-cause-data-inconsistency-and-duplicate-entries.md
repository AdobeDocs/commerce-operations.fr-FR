---
title: 'ACSD-64118 : les demandes d’enregistrement de produit simultanées pour un même produit entraînent une incohérence des données et des entrées en double'
description: Appliquez le correctif ACSD-64118 pour résoudre le problème d’Adobe Commerce où des requêtes simultanées d’enregistrement et de mise à jour du même produit entraînent une incohérence des données ou des produits dupliqués.
feature: REST
role: Admin, Developer
type: Troubleshooting
exl-id: e014645e-72b2-4b3d-8b44-3daca502c950
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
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
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '360'
ht-degree: 0%
---
# ACSD-64118 : les demandes d’enregistrement de produit simultanées pour un même produit entraînent une incohérence des données et des entrées en double

Le correctif ACSD-64118 corrige le problème lorsque des requêtes simultanées d’enregistrement et de mise à jour d’un même produit entraînent une incohérence des données ou des produits dupliqués. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.65 est installée. L’ID du correctif est ACSD-64118. Notez que ce problème doit être résolu dans Adobe Commerce 2.4.9.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.5-p7

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.6-p10

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Les requêtes simultanées d’enregistrement et de mise à jour d’un même produit entraînent une incohérence des données ou la duplication de produits.

<u>Procédure à suivre</u> :

1. Configurer le multiprocessus pour les consommateurs dans `env.php` :

   ```text
   'multiple_processes' =>
       array (
           'async.operations.all' => 4,
       ),
   ```

1. Ajoutez une boutique supplémentaire et une nouvelle boutique sur le site web principal.
1. Envoyez une requête API en bloc au point d’entrée de magasin par défaut `/rest/default/async/bulk/V1/products` avec la payload suivante pour créer un produit :

   ```text
   [
     {
       "product": {
         "sku": "Test_Prod",
         "name": "Test Product",
         "attribute_set_id": 4
       }
     }
   ]
   ```

1. Utilisez la même payload pour envoyer une requête API en bloc au nouveau point d’entrée de magasin `/rest/store/async/bulk/V1/products` pour mettre à jour le produit.
1. Videz le cache.
1. Exécutez les traitements cron.
1. Vérifiez la table `catalog_product_entity` pour les entrées du produit des étapes précédentes.

<u>Résultats attendus</u> :

* Une seule entrée pour le SKU du produit doit être présente dans le tableau `catalog_product_entity`.
* La première requête d’API REST doit créer une entrée de base de données et toutes les requêtes suivantes doivent mettre à jour cette entrée de base de données.

<u>Résultats réels</u> :

Plusieurs entrées pour le même SKU sont présentes dans la table `catalog_product_entity`.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
