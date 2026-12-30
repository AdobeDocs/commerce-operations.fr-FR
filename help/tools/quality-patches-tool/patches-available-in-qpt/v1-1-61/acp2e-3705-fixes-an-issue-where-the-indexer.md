---
title: 'ACP2E-3705 : l’exécution cron « indexer_update_all_views » échoue lorsque « MAGE_INDEXER_THREADS_COUNT » est défini'
description: Appliquez le correctif ACP2E-3705 pour résoudre le problème d’Adobe Commerce en raison duquel l’exécution cron « indexer_update_all_views » échoue lorsque « MAGE_INDEXER_THREADS_COUNT » est défini.
feature: Catalog Management, B2B
role: Admin, Developer
exl-id: 111325fa-8ed5-45f9-9e68-b52f4425d253
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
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
source-wordcount: '282'
ht-degree: 0%
---
# ACP2E-3705 : l’exécution cron `indexer_update_all_views` échoue lorsque `MAGE_INDEXER_THREADS_COUNT` est défini

>[!NOTE]
>
>Ce correctif remplace le [ACSD-64112](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-59/acsd-64112-indexer-update-all-views-cron-execution-fails.md) pour les versions 2.4.7 et ultérieures.

Le correctif ACP2E-3705 corrige le problème en raison duquel l’exécution cron `indexer_update_all_views` échoue lorsque `MAGE_INDEXER_THREADS_COUNT` est défini. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.61 est installée. L’ID du correctif est ACP2E-3705. Notez que ce problème doit être résolu dans Adobe Commerce 2.4.9.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.7-p4

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.7 - 2.4.7-p4

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

L’exécution de la commande cron `indexer_update_all_views` échoue lorsque `MAGE_INDEXER_THREADS_COUNT` est défini sur une valeur supérieure à *2*, ce qui affecte spécifiquement l’indexeur [!UICONTROL Customer Segments] avec B2B activé.

<u>Procédure à suivre</u> :

1. Appliquez le correctif QPT [ACSD-64112](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-59/acsd-64112-indexer-update-all-views-cron-execution-fails.md).
1. Accédez à **[!UICONTROL Admin]** > **[!UICONTROL Stores]** > **[!UICONTROL Configuration]** > **[!UICONTROL Catalog]** > **[!UICONTROL Category permissions]**.
1. Activer **[!UICONTROL Category Permissions]**.
1. Définissez les indexeurs suivants sur le mode **[!UICONTROL Update on Schedule]** :

   ```shell
   bin/magento indexer:set-mode schedule catalogpermissions_category catalogpermissions_product
   ```

1. Créez quelques produits et affectez-les à une catégorie.
1. Exécutez une réindexation complète.
1. Accédez à une catégorie et définissez **[!UICONTROL Category Permissions]**.
1. Exécutez la tâche cron `indexer_update_all_views` avec `MAGE_INDEXER_THREADS_COUNT` défini sur *8*.

<u>Résultats attendus</u> :

La réindexation s’est terminée sans erreur.

<u>Résultats réels</u> :

La tâche cron `indexer_update_all_views` rencontre l’erreur suivante :

```text
Magento\Framework\DB\Adapter\TableNotFoundException: SQLSTATE[42S02]: Base table or view not found: 1146 Table 'magento.catalogpermissions_category_cl__tmp67acb6582cec12_69065236' doesn't exist, query was: SELECT MAX(id) as max, COUNT(*) as cnt FROM (SELECT `catalogpermissions_category_cl__tmp67acb6582cec12_69065236`.* FROM
```


## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : mises à niveau et correctifs > Appliquer des correctifs dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
* [Réindexation en mode parallèle](/help/configuration/cli/manage-indexers.md#reindexing-in-parallel-mode) dans le Guide de configuration de Commerce.
