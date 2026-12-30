---
title: 'ACSD-61133 : le cron « sales_clean_quotes » supprime les devis des commandes fournisseur non approuvées'
description: Appliquez le correctif ACSD-61133 pour résoudre le problème d’Adobe Commerce où « sales_clean_quotes » cron supprime les devis des commandes fournisseur non approuvées.
feature: B2B, Purchase Orders
role: Admin, Developer
exl-id: 06979d4b-08ea-40fe-a211-3d950c9afb47
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
subfeature_v2:
  - id: f56d26ed-050b-4fb7-b29b-8e6e994e80a2
    internal-label: B2B
  - id: 2d6d41d4-a5c1-5baf-8dbe-bf7300b68bb3
    internal-label: Purchase Orders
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
source-wordcount: '322'
ht-degree: 0%
---
# ACSD-61133 : `sales_clean_quotes` cron supprime les devis des commandes fournisseur non approuvées

Le correctif ACSD-61133 corrige le problème où le cron `sales_clean_quotes` supprime les devis des commandes fournisseur non approuvées. Ce correctif est disponible lorsque la version [!DNL Quality Patches Tool (QPT)] 1.1.53 est installée. L’ID du correctif est ACSD-61133. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.8.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

Adobe Commerce (toutes les méthodes de déploiement) 2.4.7-p1

**Compatible avec les versions d’Adobe Commerce :**

Adobe Commerce (toutes les méthodes de déploiement) 2.4.4-p5 - 2.4.4-p11, 2.4.5-p4 - 2.4.5-p10 et 2.4.6-p2 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

`sales_clean_quotes` cron supprime les devis des commandes fournisseur non approuvées. Impossible de convertir la commande achat *[B2B]* en commande du devis associé à la commande achat, car le cron la supprime.

<u>Conditions Préalables</u> :

Les modules Adobe Commerce [!UICONTROL B2B] sont installés et activés.

<u>Procédure à suivre</u> :

1. Activez la fonctionnalité *[!UICONTROL B2B Purchase Order]*.
1. Créez une entreprise.
1. Créer un *[!UICONTROL Purchase Order]*.
1. Patientez jusqu’à l’expiration du devis et sa suppression par le cron. La période d’expiration du devis peut être définie avec **[!UICONTROL Stores]** > **[!UICONTROL Configuration]** > **[!UICONTROL Sales]** > **[!UICONTROL Quotes]** > **[!UICONTROL General]** > **[!UICONTROL Default Expiration Period configuration]**.
1. Convertissez *[!UICONTROL Purchase Order]* en ordre via *[!UICONTROL My Purchase Order in Customer Dashboard]* ou avec la mutation [!DNL GraphQL] `placeOrderForPurchaseOrder`.

<u>Résultats attendus</u> :

Le devis associé au *[!UICONTROL Purchase Order]* actif n&#39;est pas supprimé, car il a expiré par le cron. La commande est passée avec succès sur le storefront ou via [!DNL GraphQL].

<u>Résultats réels</u> :

La commande n&#39;est pas passée et une erreur est affichée sur le storefront ou renvoyée dans la réponse [!DNL GraphQL].

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
