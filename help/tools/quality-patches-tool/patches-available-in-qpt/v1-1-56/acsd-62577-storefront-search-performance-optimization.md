---
title: 'ACSD-62577 : optimisation des performances de recherche Storefront'
description: Appliquez le correctif ACSD-62577 pour résoudre le problème d’Adobe Commerce où les performances de recherche de storefront sont dégradées en raison de la lenteur de l’exécution des requêtes due à une table « search_query » volumineuse.
feature: Search
role: Admin, Developer
exl-id: 211c1e3c-0739-4ff6-a25c-b27d335920d1
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
subfeature_v2:
  - id: a1d22079-48b9-5e69-9ee6-eb236068ef34
    internal-label: Search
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
source-wordcount: '325'
ht-degree: 0%
---
# ACSD-62577 : optimisation des performances de recherche Storefront

Le correctif ACSD-62577 corrige le problème en ralentissant les performances des requêtes de recherche storefront en optimisant les index de requête et de table. Ce correctif est disponible avec la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.56. L’ID du correctif est ACSD-62577. Notez que le problème devait être résolu dans Adobe Commerce 2.4.8.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

Adobe Commerce (toutes les méthodes de déploiement) 2.4.6, 2.4.7-p2

**Compatible avec les versions d’Adobe Commerce :**

Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Les tables `search_query` volumineuses ralentissent considérablement les recherches de storefront, ce qui augmente les temps de réponse front-end en raison de requêtes inefficaces et du manque d’index de table optimisés.

<u>Procédure à suivre</u> :

1. Configurez Adobe Commerce Development à l’aide de la boîte à outils de performances `small.xml`.
1. Accédez à la ligne de commande SQL et supprimez la table `search_query` à l&#39;aide des commandes suivantes :

   ```text
   SET FOREIGN_KEY_CHECKS = 0;  
   DROP TABLE search_query;  
   SET FOREIGN_KEY_CHECKS = 1;  
   ```

1. Renseignez la table `search_query` avec un grand nombre d&#39;enregistrements, par exemple : 4 millions d&#39;enregistrements.
1. Déclenchez la réindexation et videz les caches.

   ```shell
   bin/magento indexer:reindex  
   bin/magento c:c  
   bin/magento c:f  
   ```

1. Activez les journaux de débogage de la base de données :

   ```shell
   bin/magento dev:query-log:enable  
   ```

1. Rechercher un terme dans la barre de recherche de storefront, par exemple,
   `http://your_magento_instance/default/catalogsearch/result/?q=test.`
1. Vérifiez `db.log` le temps d&#39;exécution de la requête pour le SQL suivant :

   ```sql
   SELECT COUNT(*) FROM (  
   SELECT DISTINCT `main_table`.`query_text`  
   FROM `search_query` AS `main_table`  
   WHERE (main_table.store_id IN (1))  
   AND (main_table.num_results > 0)  
   ORDER BY `main_table`.`popularity` DESC  
   LIMIT 100  ) AS `result` WHERE (result.query_text = 'test')  
   ```

<u>Résultats attendus</u> :

Le temps d’exécution de la requête est optimisé, ce qui entraîne une augmentation moins significative du temps de réponse lors du traitement de tables `search_query` volumineuses.

<u>Résultats réels</u> :

Le temps d&#39;exécution de la requête augmente considérablement en raison d&#39;une gestion inefficace de la grande table `search_query` :

```text
TIME: 10.8520 seconds  
```

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
