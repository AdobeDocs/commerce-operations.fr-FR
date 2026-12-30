---
title: 'ACSD-62118 : table « sales_order_tax_item » non entièrement mise à jour pour les commandes B2B passées à l’aide de la méthode [!UICONTROL Purchase Order]'
description: Appliquez le correctif ACSD-62118 pour résoudre le problème Adobe Commerce en raison duquel la table « sales_order_tax_item » n’est pas entièrement mise à jour lorsque des commandes B2B sont passées à l’aide de la méthode [!UICONTROL Purchase Order].
feature: Purchase Orders, B2B
role: Admin, Developer
exl-id: 8ace73ad-f5a5-47ab-aca7-62c818775d2f
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
subfeature_v2:
  - id: 2d6d41d4-a5c1-5baf-8dbe-bf7300b68bb3
    internal-label: Purchase Orders
  - id: f56d26ed-050b-4fb7-b29b-8e6e994e80a2
    internal-label: B2B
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
source-wordcount: '366'
ht-degree: 0%
---
# ACSD-62118 : table `sales_order_tax_item` pas entièrement mise à jour pour les commandes B2B passées à l&#39;aide de la méthode [!UICONTROL Purchase Order]

Le correctif ACSD-62118 corrige le problème où la table `sales_order_tax_item` n’est pas entièrement mise à jour lorsqu’une commande B2B est passée à l’aide de la méthode *[!UICONTROL Purchase Order]*. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.58 est installée. L’ID du correctif est ACSD-62118. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.8.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.6-p3

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.6 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Lorsque des commandes B2B sont passées à l’aide de la méthode *[!UICONTROL Purchase Order]*, la table `sales_order_tax_item` n’est pas entièrement mise à jour. Ce problème affecte les calculs de taxe et le traitement des commandes. Plus précisément, le tableau `applied_taxes` est vide lors de l’interrogation de la commande via l’API et les valeurs `tax_item_amount` et `tax_item_percent` sont NULLES.

<u>Procédure à suivre</u> :

1. Ajoutez des règles fiscales pour **[!UICONTROL Product]** et **[!UICONTROL Shipping]**.
1. Activez la méthode **[!UICONTROL Purchase Order]** dans les paramètres d&#39;entreprise.
1. Connectez-vous en tant qu’utilisateur administrateur d’entreprise.
1. Placez un **[!UICONTROL Purchase Order]** à l’aide d’un mode de paiement hors ligne.
1. Une fois que le/la [!UICONTROL Purchase Order] a été automatiquement approuvé(e) et converti(e) en commande, vérifiez les données de taxe dans la table `sales_order_tax_item` et via l’API REST.

<u>Résultats attendus</u> :

* La table `sales_order_tax_item` doit contenir `tax_item` données.
* Le tableau `applied_taxes` doit afficher les informations fiscales correctes dans la réponse de l’API pour les commandes fournisseur, comme pour d’autres méthodes de paiement (par exemple, chèque/mandat).

<u>Résultats réels</u> :

* La table `sales_order_tax_item` ne contient aucune donnée `tax_item`.
* Les tableaux `applied_taxes` et `item_applied_taxes` sont vides dans la réponse API pour le *[!UICONTROL Purchase Order]*.
* Aucune donnée de taxe n&#39;est affichée lors de l&#39;utilisation du mode de paiement *[!UICONTROL Purchase Order]*.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
