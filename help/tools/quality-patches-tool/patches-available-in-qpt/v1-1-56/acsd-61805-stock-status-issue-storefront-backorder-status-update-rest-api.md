---
title: 'ACSD-61805 : corrige le problème de stock sur le storefront après la mise à jour du statut de la commande en souffrance via l’API REST'
description: Appliquez le correctif ACSD-61805 pour résoudre le problème Adobe Commerce où les produits restent en rupture de stock sur le storefront après la mise à jour du statut de la commande en attente via l’API REST
feature: REST, Catalog Management, Inventory
role: Admin, Developer
exl-id: ff85e747-6394-43db-a02a-87b1e5e59f00
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: 8dc0e58b-adf0-51bb-8db5-bb36e3e656fb
    internal-label: Inventory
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
source-wordcount: '341'
ht-degree: 0%
---
# ACSD-61805 : corrige le problème de stock sur le storefront après la mise à jour du statut de la commande en souffrance via l’API REST

Le correctif ACSD-61805 corrige le problème où les produits restent en rupture de stock sur le storefront après la mise à jour du statut de la commande en attente via l’API REST. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.56 est installée. L’ID du correctif est ACSD-61805. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.8.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Les produits restent en rupture de stock sur le storefront après la mise à jour du statut de la commande en souffrance via l’API REST.

<u>Procédure à suivre</u> :

1. Installez une instance propre avec des exemples de données.
1. Créez une nouvelle source de stock.
1. Créez un nouveau stock de stock et affectez-lui la nouvelle source.
1. Affectez la nouvelle source au produit 24-MB01.
1. Définissez **[!UICONTROL Source Item Status]** sur `In Stock` pour les deux sources de produit.
1. Définissez la quantité (**[!UICONTROL QTY]**) sur *0* pour les deux quantités de produit.
1. Enregistrez le produit.
1. Récupérez le jeton administrateur à partir de cette URL de point d’entrée : `/rest/default/V1/integration/admin/token`

   ```json
   {
     "username":"admin", 
     "password":"password" 
   }
   ```

1. Mettez à jour le produit à l’aide du point d’entrée : `/rest/default/V1/products`

   ```json
   {
     "product":{
       "sku": "24-MB01",
       "extension_attributes": {
           "stock_item": {
               "stock_id": "1",
               "is_in_stock": "0",
               "use_config_backorders": "false",
               "backorders": "0"
           }
       }
     }
   }
   ```

1. Exécutez deux fois les tâches cron (une fois pour créer des planifications et une fois pour exécuter la planification) :

   ```shell
   bin/magento cron:run
   ```

1. Accédez au serveur frontal et vérifiez le produit.

<u>Résultats attendus</u> :

Le produit doit être *En stock*.

<u>Résultats réels</u> :

Le produit est *En rupture de stock*.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
