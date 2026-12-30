---
title: 'ACSD-49464 : factures, expéditions et avoirs non retirés de l''archive'
description: Appliquez le correctif ACSD-49464 pour résoudre le problème d’Adobe Commerce en raison duquel les factures, les expéditions et les avoirs ne sont pas retirés de l’archive lorsque l’orderId est différent.
feature: Admin Workspace, Invoices, Orders, Returns, Shipping/Delivery
role: Admin
exl-id: d9ccd043-cbd3-4be5-ab29-c5351da53030
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 591c578b-908e-5b79-a9d3-931dfe60c24c
    internal-label: Invoices
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: ac07462c-732c-5c1c-947b-4ce533b4fcfb
    internal-label: Returns
  - id: 04d3134c-2afb-5bd7-ac14-e19fa935e848
    internal-label: Shipping/Delivery
  - id: e7dae43f-215c-4cdf-90d3-c5a461a6e669
    internal-label: Admin tools and workspace
subfeature_v2:
  - id: bb2df8be-afdd-4818-b6b5-95ca1dd3bc3a
    internal-label: Admin workspace
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '385'
ht-degree: 0%
---
# ACSD-49464 : factures, expéditions et avoirs non retirés de l&#39;archive

Le correctif ACSD-49464 corrige le problème en raison duquel les factures, les expéditions et les avoirs ne sont pas retirés de l’archive lorsque l’ID de commande est différent. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.29 est installée. L’ID du correctif est ACSD-49464. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.5

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.3.7 - 2.4.6

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Les factures, les livraisons et les avoirs ne sont pas retirés de l&#39;archive lorsque l&#39;ID de commande est différent.

<u>Procédure à suivre</u> :

1. Activez l&#39;archivage des commandes, des factures, des expéditions et des avoirs.
1. Créez et exécutez une commande, y compris l&#39;expédition, la facture et l&#39;avoir.
1. Assurez-vous que les identifiants d&#39;expédition, de facture et d&#39;avoir ne sont pas identiques au numéro de commande.
1. Déplacez l’ordre vers l’archive.
1. Restaurez la commande archivée pour la gestion des commandes.
1. Vérifiez les détails de la facture, de l’expédition et de l’avoir dans les pages de grille [!UICONTROL Invoice], [!UICONTROL Shipping] et [!UICONTROL Credit Memo] respectives.

<u>Résultats attendus</u> :

Les enregistrements associés d&#39;origine sont restaurés lorsque la commande est déplacée de la liste d&#39;archives vers la gestion des commandes.

<u>Résultats réels</u> :

* Aucun enregistrement pour l&#39;expédition, la facture et les avoirs si tous les ID sont différents.
* Si la commande et les enregistrements associés ont le même ID, les enregistrements sont renvoyés.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
