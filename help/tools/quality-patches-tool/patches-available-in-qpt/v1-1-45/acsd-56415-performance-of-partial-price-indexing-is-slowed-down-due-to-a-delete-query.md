---
title: 'ACSD-56415 : ralentissement des performances de [!UICONTROL Partial Price Indexing] en raison d’une requête « DELETE »'
description: Appliquez le correctif ACSD-56415 pour résoudre le problème d’Adobe Commerce où les performances de [!UICONTROL Partial Price Indexing] sont ralenties en raison d’une requête « DELETE » lorsque la base de données contient de nombreuses données de prix partielles à indexer.
feature: Catalog Service
role: Admin, Developer
exl-id: c877844e-79d3-4756-97a5-de44e6fb5170
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4273989f-0bf2-5361-a17a-6909488d18ab
    internal-label: Catalog Service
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
# ACSD-56415 : les performances de [!UICONTROL Partial Price Indexing] sont ralenties en raison de la requête `DELETE`

Le correctif ACSD-56415 corrige le problème en raison duquel les performances de [!UICONTROL Partial Price Indexing] sont ralenties en raison d’une requête `DELETE` lorsque la base de données contient un grand nombre d’index de données de prix partiels. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.45 est installée. L’ID du correctif est ACSD-56023. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.6-p3

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.5 - 2.4.6-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Les performances de [!UICONTROL Partial Price Indexing] sont ralenties en raison d’une requête `DELETE` lorsque la base de données contient un grand nombre d’index de données de prix partiels.

<u>Procédure à suivre</u> :

1. Créez *300000 produits* et *10 sites web* à l’aide du profil de performances étendu.
1. Connectez-vous au Panneau d’administration.
1. Créez *10 groupes de clients*.
1. Exécutez la requête ci-dessous pour ajouter des produits à la table `_cl` :

   &grave;&grave;
    insert into catalog_product_price_cl (entity_id) select entity_id from catalog_product_entity
 &grave;&grave;

1. Exécutez la commande ci-dessous pour déclencher le processus d’indexation partielle des prix :

   &grave;&grave;
    bin/magento cron:run --group=index --bootstrap=standaloneProcessStarted=1
 &grave;&grave;

<u>Résultats attendus</u> :

La requête SQL DELETE `main_table` FROM `catalog_product_index_price` est exécutée rapidement.

<u>Résultats réels</u> :

La requête SQL DELETE `main_table` FROM `catalog_product_index_price` est exécutée très lentement.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool]
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool]
* [Bonnes pratiques relatives à la modification des tables de base de données](/help/implementation-playbook/best-practices/development/modifying-core-and-third-party-tables.md#why-adobe-recommends-avoiding-modifications) dans le manuel Commerce Implementation Playbook

Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
