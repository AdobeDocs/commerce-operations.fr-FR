---
title: 'ACSD-59083 : erreur de table ou de vue de base introuvable lors de mises à jour simultanées de mview'
description: Appliquez le correctif ACSD-59083 pour résoudre le problème d'Adobe Commerce où certaines opérations de mise à jour de base de données échouent avec l'erreur 'Table ou vue de base introuvable'.
feature: System
role: Admin, Developer
exl-id: a0fa2ac9-e61f-43d5-81ff-edf178b1abc0
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 8d0b446f-5b16-5a10-b272-01143504a11c
    internal-label: System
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
source-wordcount: '298'
ht-degree: 0%
---
# ACSD-59083 : *Erreur de table ou de vue de base* lors des mises à jour simultanées de `mview`

Le correctif ACSD-59083 corrige le problème où certaines opérations de mise à jour de base de données échouent avec l&#39;erreur « Table ou vue de base introuvable » lorsque les mises à jour `mview` s&#39;exécutent simultanément. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.57 est installée. L’ID du correctif est ACSD-59083. Notez que le problème a été résolu dans Adobe Commerce 2.4.8.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

Adobe Commerce (toutes les méthodes de déploiement) 2.4.5-p5

**Compatible avec les versions d’Adobe Commerce :**

Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Certaines opérations de mise à jour de la base de données entraînent des erreurs « Table ou vue de base introuvable » lorsque `mview` mises à jour s&#39;exécutent simultanément.

<u>Procédure à suivre</u> :

1. Définissez le mode indexeur sur **[!UICONTROL Update on Schedule]**.
1. Insérer des enregistrements dans les tables `cl` à l&#39;aide des commandes SQL suivantes :

   ```sql
   INSERT INTO catalogrule_product_cl SELECT NULL, entity_id FROM catalog_product_entity;
   INSERT INTO catalogrule_rule_cl SELECT NULL, entity_id FROM catalog_product_entity;
   INSERT INTO catalogsearch_fulltext_cl SELECT NULL, entity_id FROM catalog_product_entity;
   INSERT INTO catalog_category_product_cl SELECT NULL, entity_id FROM catalog_product_entity;
   INSERT INTO catalog_product_attribute_cl SELECT NULL, entity_id FROM catalog_product_entity;
   INSERT INTO catalog_product_category_cl SELECT NULL, entity_id FROM catalog_product_entity;
   INSERT INTO catalog_product_price_cl SELECT NULL, entity_id FROM catalog_product_entity;
   INSERT INTO customer_dummy_cl SELECT NULL, entity_id FROM catalog_product_entity;
   INSERT INTO design_config_dummy_cl SELECT NULL, entity_id FROM catalog_product_entity;
   INSERT INTO salesrule_rule_cl SELECT NULL, entity_id FROM catalog_product_entity;
   INSERT INTO targetrule_product_rule_cl SELECT NULL, entity_id FROM catalog_product_entity;
   INSERT INTO targetrule_rule_product_cl SELECT NULL, entity_id FROM catalog_product_entity;
   ```

1. Installez le profil `setup/performance-toolkit/profiles/ce/small.xml`.
1. Ajoutez un point d&#39;arrêt dans le fichier `magento2ee/lib/internal/Magento/Framework/ForeignKey/Config/DbReader.php`, ligne 72.
1. Effacez le cache.
1. Cliquez sur **[!UICONTROL Add to Cart]** sur n&#39;importe quel produit.
1. Démarrez la tâche cron lorsque l’exécution atteint le point d’arrêt.
1. Reprenez le processus après avoir démarré la tâche cron.

<u>Résultats attendus</u> :

Les opérations de base de données s’exécutent correctement sans erreur.

<u>Résultats réels</u> :

Une erreur se produit lors de l’exécution :

```text
SQLSTATE[42S02]: Base table or view not found: 1146 Table 'magento24.design_config_dummy_cl__tmp663bb682960345_17794892' doesn't exist in /www/magento24/lib/internal/Magento/Framework/DB/Statement/Pdo/Mysql.php:90
```

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .


## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
