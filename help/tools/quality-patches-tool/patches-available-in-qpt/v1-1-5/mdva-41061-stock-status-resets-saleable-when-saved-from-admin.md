---
title: 'MDVA-41061 : le statut du stock est réinitialisé sur vendable lorsque le produit est enregistré depuis l’administrateur'
description: Le correctif MDVA-41061 corrige le problème en raison duquel l’état du stock est réinitialisable lorsque le produit est enregistré auprès de l’administrateur. Ce correctif est disponible lorsque l’outil [Outil de correctifs de la qualité (QPT)](https://experienceleague.adobe.com/fr/docs/commerce-operations/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches) 1.1.5 est installé. L’ID du correctif est MDVA-41061. La dernière version du correctif est disponible dans QPT 1.1.15 avec l’ID de correctif MDVA-41061-V3. Notez que le problème a été résolu dans Adobe Commerce 2.4.4.
feature: Admin Workspace, Orders, Products
role: Admin
exl-id: ddbc30ef-bc88-4878-8bd8-6880823819a2
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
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
source-wordcount: '463'
ht-degree: 0%
---
# MDVA-41061 : le statut du stock est réinitialisé sur vendable lorsque le produit est enregistré depuis l’administrateur

Le correctif MDVA-41061 corrige le problème en raison duquel l’état du stock est réinitialisable lorsque le produit est enregistré auprès de l’administrateur. Ce correctif est disponible lorsque l&#39;outil [Quality Patches Tool (QPT)](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.5 est installé. L’ID du correctif est MDVA-41061. La dernière version du correctif est disponible dans QPT 1.1.15 avec l’ID de correctif MDVA-41061-V3. Notez que le problème a été résolu dans Adobe Commerce 2.4.4.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

Adobe Commerce (toutes les méthodes de déploiement) 2.4.2-p1

**Compatible avec les versions d’Adobe Commerce :**

Adobe Commerce (toutes les méthodes de déploiement) 2.4.2 - 2.4.2-p2, 2.4.3 - 2.4.3-p2

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Le statut du stock est réinitialisé à la vente lorsque le produit est enregistré auprès de l’administrateur.

<u>Conditions Préalables</u> :

Les modules d&#39;inventaire sont installés.

<u>Procédure à suivre</u> :

1. Créez un produit simple avec Qté = 1.
1. Commandez en utilisant le produit créé à l&#39;étape 1.
1. Exécutez cron - assurez-vous que la file d’attente `inventory.reservations.updateSalabilityStatus` est exécutée et que le statut du stock de produit a été modifié sur zéro dans la table `cataloginventory_stock_status`.
1. Vérifiez le produit sur le serveur frontal. Il doit être marqué comme **En rupture de stock**.
1. Enregistrez le produit dans l’Admin sans aucune modification.

<u>Résultats attendus</u> :

* L’état des stocks ne doit pas être mis à jour.
* Le produit doit être **En rupture de stock** sur le serveur frontal.

<u>Résultats réels</u> :

* Le produit simple est marqué comme **En stock** sur le front-end.
* Les utilisateurs reçoivent *Le message de quantité demandée n&#39;est pas disponible* lorsqu&#39;ils tentent de l&#39;ajouter au panier.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur l’outil de correctifs de la qualité, voir :

* Publication de l’outil de correctifs de qualité [Un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant l&#39;outil de correctifs de qualité](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!DNL Quality Patches Tool].

Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
