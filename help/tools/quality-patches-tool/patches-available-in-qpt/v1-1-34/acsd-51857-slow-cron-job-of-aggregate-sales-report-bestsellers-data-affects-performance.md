---
title: 'ACSD-51857 : la tâche cron lente de « aggregate_sales_report_bestsellers_data » affecte les performances'
description: Appliquez le correctif ACSD-51857 pour résoudre le problème d’Adobe Commerce en raison duquel la tâche cron lente « aggregate_sales_report_bestsellers_data » affecte les tables de base de données « sales_order » et « sales_order_item » volumineuses.
exl-id: 48e9852d-2cf6-411c-adf6-f91ac7743338
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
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
source-wordcount: '342'
ht-degree: 0%
---
# ACSD-51857 : la tâche cron lente de `aggregate_sales_report_bestsellers_data` affecte les performances

Le correctif ACSD-51857 corrige le problème où la tâche cron lente `aggregate_sales_report_bestsellers_data` affecte les tables de base de données `sales_order` et `sales_order_item` volumineuses. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.34 est installée. L’ID du correctif est ACSD-51857. Notez que le problème a été résolu dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.3-p2

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.0 - 2.4.6-p2

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Les performances de la tâche cron de `aggregate_sales_report_bestsellers_data` sont lentes sur `sales_order` et `sales_order_item` tables de base de données.

Pour résoudre ce problème, la requête de données principale qui récupère les données du rapport a été réécrite dans un formulaire plus efficace. Elle utilise désormais une sous-requête pour déterminer le sous-ensemble de données.

Afin que la sous-requête fonctionne aussi rapidement que possible, un nouvel index a été ajouté pour la table de base de données `sales_order` : `SALES_ORDER_STORE_STATE_CREATED` sur la base des colonnes `store_id`, `state` et `created_at`.

<u>Conditions Préalables</u>

Assurer un grand nombre de commandes par jour.

<u>Étapes à suivre</u>

1. Exécutez la tâche cron `aggregate_sales_report_bestsellers_data`.
1. Vérifiez les données à afficher dans le tableau de bord d&#39;administration, sous l&#39;onglet **[!UICONTROL Bestsellers]**.

<u>Résultats attendus</u> :

*[!UICONTROL Quantity per source]* sous l’onglet **[!UICONTROL Configuration]** ne doit pas être vide.

<u>Résultats réels</u> :

*[!UICONTROL Quantity per source]* sous l’onglet **[!UICONTROL Configuration]** est vide.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
