---
title: 'ACSD-51204 : le produit ne revient pas en stock après la création de l''avoir'
description: Appliquez le correctif ACSD-51204 pour résoudre le problème d'Adobe Commerce en raison duquel le produit n'est pas retourné en stock après la création de l'avoir.
feature: Orders, Products, Returns
role: Admin
exl-id: a4dba28c-c239-4812-8b3a-ce0493f9b1aa
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: ac07462c-732c-5c1c-947b-4ce533b4fcfb
    internal-label: Returns
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '363'
ht-degree: 0%
---
# ACSD-51204 : le produit ne revient pas en stock après la création de l&#39;avoir

Le correctif ACSD-51204 corrige le problème lorsque le produit ne revient pas en stock après la création de l&#39;avoir. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.32 est installée. L’ID du correctif est ACSD-51204. Notez que le problème a été résolu dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.3 - 2.4.6-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Le produit épuisé ne revient pas en stock après la création de l&#39;avoir.

<u>Procédure à suivre</u> :

1. Installez **[!UICONTROL Adobe Commerce]** et activez **[!UICONTROL Inventory Management Module]** avec *source* et *stock* par défaut uniquement.
1. Ajoutez un **[!UICONTROL new product]** avec une quantité de *10*.
1. Affectez le produit à **[!UICONTROL default stock]**.
1. Sur le Storefront, ajoutez le produit au panier et passez une commande pour une quantité totale disponible 10.
1. Dans le panneau d’administration, générez une *facture* et un *envoi* pour la commande.
1. Créez un **[!UICONTROL Credit Memo]** avec la case *Retour au stock* sélectionnée pour tous les éléments.
1. Vérifiez le **[!UICONTROL Salable Quantity]** du produit dans l’administrateur.

<u>Résultats attendus</u> :

La quantité commercialisable du produit doit revenir à *10*.

<u>Résultats réels</u> :

La quantité commercialisable du produit est conservée sous la forme *0*.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
