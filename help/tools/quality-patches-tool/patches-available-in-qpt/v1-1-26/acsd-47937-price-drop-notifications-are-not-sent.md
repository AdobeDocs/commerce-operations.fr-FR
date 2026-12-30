---
title: 'ACSD-47937 : notifications de baisse de prix non envoyées en raison de la mise en cache au niveau de l’application'
description: Appliquez le correctif ACSD-47937 pour résoudre le problème d’Adobe Commerce où les notifications de baisse de prix ne sont pas toujours envoyées en raison de la mise en cache au niveau de l’application.
feature: Admin Workspace, Cache, Orders
role: Admin
exl-id: 91d8e677-c2bb-4230-bbe3-a2c5f9b82e16
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: e7dae43f-215c-4cdf-90d3-c5a461a6e669
    internal-label: Admin tools and workspace
subfeature_v2:
  - id: bb2df8be-afdd-4818-b6b5-95ca1dd3bc3a
    internal-label: Admin workspace
  - id: b673188e-f9fa-492a-b470-c8f949bf7827
    internal-label: Cache
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '378'
ht-degree: 0%
---
# ACSD-47937 : notifications de baisse de prix non envoyées en raison de la mise en cache au niveau de l’application

Le correctif ACSD-47937 corrige le problème où les notifications de baisse de prix ne sont pas toujours envoyées en raison de la mise en cache au niveau de l’application. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.26 est installée. L’ID du correctif est ACSD-47937. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.6.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 et 2.4.5-p1

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4, 2.4.5 et 2.4.5-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Les clients ne reçoivent pas d’e-mail de baisse du prix du produit pour les modifications ultérieures du prix du produit.

<u>Procédure à suivre</u> :

1. Activer **[!UICONTROL Product Alert]** pour *[!UICONTROL Price Changes]* et *[!UICONTROL Back in Stock]* dans **[!UICONTROL Store]** > **[!UICONTROL Configuration]** > **[!UICONTROL Catalog]** > **[!UICONTROL Product Alert]**.
1. Activer **[!UICONTROL Display Out of Stock Products]**.
1. Créez un produit simple (ABC) avec qté = 0.
1. Créez un client à partir du storefront et abonnez-vous au produit ci-dessus pour obtenir des alertes sur les produits en cas de chute des prix.
1. Démarrer l’alerte produit pour les clients.

   ```PHP
   bin/magento queue:consumers:start product_alert
   ```

1. Baissez le prix du produit ABC.
1. Déclenchez l’icône d’alerte du produit .

   ```PHP
   php n98-magerun2.phar sys:cron:run catalog_product_alert
   ```

1. Baissez à nouveau le prix du produit ABC.
1. Déclenchez l’icône d’alerte du produit .

   ```PHP
   php n98-magerun2.phar sys:cron:run catalog_product_alert
   ```

>[!NOTE]
>
>Si vous ne connaissez pas l’outil [!DNL n98], vous pouvez exécuter `bin/magento cron:run command` comme d’habitude et surveiller la table `cron_schedule` pour vous assurer que la tâche `catalog_product_alert` obtient le statut de réussite.

<u>Résultats attendus</u> :

Le deuxième e-mail de baisse de prix est envoyé.

<u>Résultats réels</u> :

Le deuxième e-mail de baisse de prix n’est pas envoyé.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool]
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool]
* [Bonnes pratiques relatives à la modification des tables de base de données](/help/implementation-playbook/best-practices/development/modifying-core-and-third-party-tables.md#why-adobe-recommends-avoiding-modifications) dans le manuel Commerce Implementation Playbook


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
