---
title: 'ACSD-64112 : l’exécution cron « indexer_update_all_views » échoue lorsque « MAGE_INDEXER_THREADS_COUNT » est défini'
description: Appliquez le correctif ACSD-64112 pour résoudre le problème d’Adobe Commerce en raison duquel l’exécution cron « indexer_update_all_views » échoue lorsque « MAGE_INDEXER_THREADS_COUNT » est défini.
feature: Catalog Management, B2B
role: Admin, Developer
exl-id: c95f179d-5291-481f-b655-08a9db608513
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
source-wordcount: '355'
ht-degree: 0%
---
# ACSD-64112 : l’exécution de la commande cron `indexer_update_all_views` échoue lorsque `MAGE_INDEXER_THREADS_COUNT` est défini

>[!NOTE]
>
>Ce correctif a été remplacé par [ACP2E-3705](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-61/acp2e-3705-fixes-an-issue-where-the-indexer.md) pour les versions d’Adobe Commerce supérieures à la version 2.4.7.

Le correctif ACSD-64112 corrige le problème en raison duquel l’exécution de la commande cron `indexer_update_all_views` échoue lorsque `MAGE_INDEXER_THREADS_COUNT` est défini. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.59 est installée. L’ID du correctif est ACSD-64112. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.8.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.5-p10

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.5 - 2.4.6-p10

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

L’exécution de la commande cron `indexer_update_all_views` échoue lorsque `MAGE_INDEXER_THREADS_COUNT` est défini sur une valeur supérieure à 2, ce qui affecte spécifiquement l’indexeur [!UICONTROL Customer Segments] avec B2B activé.

<u>Procédure à suivre</u> :

1. Installez une instance propre avec B2B.
1. Activer **[!UICONTROL B2B Company]** et **[!UICONTROL Shared Catalog]**.
1. Créez une catégorie.
1. Créez quelques produits et affectez-les à la catégorie .
1. Exécutez une réindexation complète.
1. Définissez les indexeurs suivants sur **[!UICONTROL Update on Schedule]** :

   ```shell
   bin/magento indexer:set-mode schedule catalogpermissions_category catalogpermissions_product
   ```

1. Accédez au serveur principal et chargez la catégorie que vous venez de créer.
1. Cliquez sur **[!UICONTROL Category Permissions]** et créez un **[!UICONTROL New Permission]** pour un groupe de clients existant.
1. Assurez-vous que l&#39;indexeur `catalogpermissions_category` a une liste d&#39;attente. Exécutez la commande suivante pour le vérifier :

   ```shell
   bin/magento indexer:status
   ```

1. Définissez le nombre de threads de l&#39;indexeur suivant dans `env.php` :

   ```php
   'MAGE_INDEXER_THREADS_COUNT' => 8
   ```

1. Exécutez la tâche cron :

   ```shell
   bin/magento cron:run
   ```

<u>Résultats attendus</u> :

La tâche cron doit s’exécuter sans problème.

<u>Résultats réels</u> :

La tâche cron `indexer_update_all_views` rencontre l’erreur suivante :

```text
report.CRITICAL: PDOException: There is no active transaction in /home/vendor/magento/zend-db/library/Zend/Db/Adapter/Pdo/Abstract.php:326
```

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Étapes supplémentaires requises après l’installation du correctif

(Cette section est facultative ; certaines étapes peuvent être nécessaires après l’application du correctif pour résoudre le problème.) 

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
* [Réindexation en mode parallèle](/help/configuration/cli/manage-indexers.md#reindexing-in-parallel-mode) dans le Guide de configuration de Commerce.
