---
title: 'ACSD-52398 : quantité demandée non disponible lors de la tentative de mise à jour de la quantité de produit groupé'
description: Appliquez le correctif ACSD-52398 pour résoudre le problème d’Adobe Commerce en raison duquel la quantité demandée n’est pas disponible lors de la tentative de mise à jour de la quantité d’un produit groupé dans le panier sur le storefront.
feature: Shopping Cart, Quotes, Products
role: Admin
exl-id: 75fa5f96-22e7-40a2-8b8a-f44452e5124d
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: 792a7e9b-6519-5e99-a913-56c3dd2408da
    internal-label: Quotes
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '372'
ht-degree: 0%
---
# ACSD-52398 : quantité demandée non disponible lors de la tentative de mise à jour de la quantité de produit groupé

Le correctif ACSD-52398 corrige le problème où la quantité demandée n’est pas disponible lors de la tentative de mise à jour de la quantité d’un produit groupé dans le panier sur le storefront. Ce correctif est disponible lorsque la version [!DNL Quality Patches Tool (QPT)] 1.1.35 est installée. L’ID du correctif est ACSD-52398. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.3-p3

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.0 - 2.4.6-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

La quantité demandée n’est pas disponible lors de la tentative de mise à jour de la quantité d’un produit groupé dans le panier sur le storefront.

<u>Procédure à suivre</u> :

1. Créez deux produits simples avec la quantité *1* et *10*.
1. Créez un produit groupé à l’aide des produits simples.
1. Ajoutez le produit groupé au panier.
1. Modifiez le produit et essayez de mettre à jour la quantité sur *3* pour l&#39;option où *10* éléments sont disponibles.

<u>Résultats attendus</u> :

Il n’y a aucune erreur. La quantité a été mise à jour avec succès, car *10* articles sont en stock pour cette option.

<u>Résultats réels</u> :

L&#39;erreur suivante est générée : *La quantité demandée n&#39;est pas disponible*.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
