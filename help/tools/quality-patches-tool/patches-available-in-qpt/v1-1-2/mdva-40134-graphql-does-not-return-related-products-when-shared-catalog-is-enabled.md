---
title: 'MDVA-40134 : GraphQL ne renvoie pas les produits associés lorsque le catalogue partagé est activé'
description: Le correctif MDVA-40134 corrige le problème en raison duquel GraphQL ne renvoie pas les produits associés lorsque le catalogue partagé est activé. Ce correctif est disponible lorsque l’outil [Outil de correctifs de la qualité (QPT)](https://experienceleague.adobe.com/fr/docs/commerce-operations/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches) 1.1.2 est installé. L’ID du correctif est MDVA-40134. Notez que le problème a été résolu dans Adobe Commerce 2.4.3.
feature: B2B, Catalog Management, GraphQL, Products
role: Admin
exl-id: 5d31e042-4396-40ce-8bf1-63ad9a55214d
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
  - id: c32adafa-ed01-4b31-997e-2413013911b0
    internal-label: Integrations
subfeature_v2:
  - id: f56d26ed-050b-4fb7-b29b-8e6e994e80a2
    internal-label: B2B
  - id: e396cff5-f586-484c-89f0-7f1da3308f92
    internal-label: GraphQL
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '460'
ht-degree: 0%
---
# MDVA-40134 : GraphQL ne renvoie pas les produits associés lorsque le catalogue partagé est activé

Le correctif MDVA-40134 corrige le problème en raison duquel GraphQL ne renvoie pas les produits associés lorsque le catalogue partagé est activé. Ce correctif est disponible lorsque l&#39;outil [Quality Patches Tool (QPT)](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.2 est installé. L’ID du correctif est MDVA-40134. Notez que le problème a été résolu dans Adobe Commerce 2.4.3.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

Adobe Commerce (toutes les méthodes de déploiement) 2.4.2-p1

**Compatible avec les versions d’Adobe Commerce :**

Adobe Commerce (toutes les méthodes de déploiement) 2.4.2-p1 - 2.4.2-p2

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

GraphQL ne renvoie pas les produits associés lorsque le catalogue partagé est activé.

<u>Conditions Préalables</u> :

Les modules B2B doivent être installés.
L’instance doit être propre avec uniquement les données d’exemple.

<u>Procédure à suivre</u> :

1. Accédez à **Magasins** > **Configuration** > **Général** > **Fonctionnalités B2B** et activez **Société et catalogue partagé**.
1. Accédez au **catalogue** > **catalogue partagé** et ajoutez tous les produits au **catalogue général**.
1. Utilisez les données d’exemple et modifiez le sac de voyage Joust (SKU 24-MB01).
1. Sous **Produits connexes**, ajoutez les deux sacs Duffle (ID 7 et 13).
1. Envoyer une requête **Post** :

<pre>&lbrace;
  products(filter : {sku : {eq : « 24-MB01 »}&#x200B;}, sort : {name : ASC}) &lbrace;
    items &lbrace;
      related_products &lbrace;
        uid
        name
      &rbrace;
    &rbrace;
  &rbrace;
&rbrace;</pre>

<u>Résultats attendus</u> :

Les produits associés sont affichés dans la réponse de GraphQL.

<u>Résultats réels</u> :

L’erreur suivante s’affiche pour les utilisateurs :

<pre>La valeur renvoyée par Magento\CatalogPermissionsGraphQl\Model\Store\StoreProcessor::getStoreId() doit être du type int, la valeur renvoyée par null &lbrace;« exception »:« [object] (GraphQL\\Error\\Error(code : 0) : la valeur renvoyée par Magento\\CatalogPermissionsGraphQl\\Model\\Store\\StoreProcessor::getStoreId() doit être du type int, la valeur renvoyée par null </pre>

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur l’outil de correctifs de la qualité, voir :

* Publication de l’outil de correctifs de qualité [Un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant l&#39;outil de correctifs de qualité](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!DNL Quality Patches Tool].

Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
