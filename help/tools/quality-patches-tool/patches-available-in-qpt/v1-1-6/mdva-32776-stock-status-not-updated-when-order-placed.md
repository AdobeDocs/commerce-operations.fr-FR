---
title: 'MDVA-32776 : statut des stocks non mis à jour avec le placement de la commande'
description: Le correctif MDVA-32776 corrige le problème en raison duquel le statut du stock n’est pas mis à jour lorsqu’une commande est passée mais n’est pas envoyée. Ce correctif est disponible lorsque l’outil [Outil de correctifs de la qualité (QPT)](https://experienceleague.adobe.com/fr/docs/commerce-operations/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches) 1.1.6 est installé. L’ID du correctif est MDVA-32776. Notez que le problème a été résolu dans Adobe Commerce 2.4.2.
feature: Orders
role: Admin
exl-id: 6f872c72-c96f-4c23-b6df-44e3da3a81c2
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '452'
ht-degree: 0%
---
# MDVA-32776 : statut des stocks non mis à jour avec le placement de la commande

Le correctif MDVA-32776 corrige le problème en raison duquel le statut du stock n’est pas mis à jour lorsqu’une commande est passée mais n’est pas envoyée. Ce correctif est disponible lorsque l&#39;outil [Quality Patches Tool (QPT)](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.6 est installé. L’ID du correctif est MDVA-32776. Notez que le problème a été résolu dans Adobe Commerce 2.4.2.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

Adobe Commerce (toutes les méthodes de déploiement) 2.4.0

**Compatible avec les versions d’Adobe Commerce :**

Adobe Commerce (toutes les méthodes de déploiement) 2.4.0 - 2.4.1-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Le statut du stock n&#39;est pas mis à jour lorsqu&#39;une commande est passée mais non expédiée.

<u>Conditions Préalables</u> :

1. Le module Inventaire est installé.
1. Afficher les produits en rupture de stock est défini sur *Oui*.

   Pour définir, accédez à **Magasins** > **Configuration** > **Catalogue** > **Inventaire** > **Afficher les produits en rupture de stock** = *Oui*.

<u>Procédure à suivre</u> :

1. Créez deux produits simples avec qté = 11 et 22.
1. Créez un produit regroupé à l’aide des produits simples créés à l’étape 1.
1. Ajoutez des produits groupés au panier en définissant l’une des quantités de produit sur 11 et en provoquant une rupture de stock de l’autre produit simple.
1. Effectuez le passage en caisse et passez la commande.

<u>Résultats attendus</u> :

Les produits regroupés affichent `out-of-stock` étiquettes lorsque les produits simples associés sont en rupture de stock.

<u>Résultats réels</u> :

1. Le produit simple avec qty = 11 est en rupture de stock.
1. Le produit groupé n&#39;affiche pas de message de *rupture de stock* pour le produit avec qté = 11. Cependant, l’ajout de ce produit au panier génère une erreur de *rupture de stock*.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur l’outil de correctifs de la qualité, voir :

* Publication de l’outil de correctifs de qualité [Un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant l&#39;outil de correctifs de qualité](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!DNL Quality Patches Tool].

Pour plus d&#39;informations sur les autres correctifs disponibles dans QPT, reportez-vous à la section [Correctifs disponibles dans QPT](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr).
