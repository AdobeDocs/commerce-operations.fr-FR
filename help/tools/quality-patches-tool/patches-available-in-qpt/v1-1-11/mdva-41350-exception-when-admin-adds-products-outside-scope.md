---
title: 'MDVA-41350 : exception lorsque l’administrateur ajoute des produits en dehors de son accès'
description: Le correctif MDVA-41350 corrige le problème où une erreur d’exception est déclenchée au lieu d’une notification d’accès limité lorsqu’un utilisateur administrateur ajoute un produit dans la commande par SKU qui n’est pas accessible. Ce correctif est disponible lorsque l’outil [Outil de correctifs de la qualité (QPT)](https://experienceleague.adobe.com/fr/docs/commerce-operations/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches) 1.1.11 est installé. L’ID du correctif est MDVA-41350. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.5.
feature: Admin Workspace, Products
role: Admin
exl-id: 4dc5ee5c-bd93-42e1-9c63-93ffb8e5f21c
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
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
source-wordcount: '445'
ht-degree: 0%
---
# MDVA-41350 : exception lorsque l’administrateur ajoute des produits en dehors de son accès

Le correctif MDVA-41350 corrige le problème où une erreur d’exception est déclenchée au lieu d’une notification d’accès limité lorsqu’un utilisateur administrateur ajoute un produit dans la commande par SKU qui n’est pas accessible. Ce correctif est disponible lorsque l&#39;outil [Quality Patches Tool (QPT)](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.11 est installé. L’ID du correctif est MDVA-41350. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.5.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.3.5-p1

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.3.0 - 2.4.3-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Lorsqu’un utilisateur administrateur à accès restreint ajoute un produit par SKU en dehors de son accès dans la commande, une exception se produit au lieu d’un message informant l’utilisateur de son accès limité.

<u>Procédure à suivre</u> :

1. Connectez-vous à l’administrateur en tant qu’utilisateur ayant accès à un site web spécifique uniquement.
1. Accédez à **Ventes** > **Commandes** et cliquez sur **Créer une nouvelle commande**.
1. Select un client et une vue de magasin.
1. Cliquez sur **Ajouter des produits par SKU**.
1. Recherchez un SKU qui n’est affecté à aucun site web ou qui n’est pas affecté au site web auquel vous avez accès.
1. Cliquez sur **Ajouter à la commande**.

<u>Résultats attendus</u> :

Un message d’erreur approprié s’affiche.

<u>Résultats réels</u> :

Une exception se produit.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur l’outil de correctifs de la qualité, voir :

* Publication de l’outil de correctifs de qualité [Un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant l&#39;outil de correctifs de qualité](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!DNL Quality Patches Tool].

Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
