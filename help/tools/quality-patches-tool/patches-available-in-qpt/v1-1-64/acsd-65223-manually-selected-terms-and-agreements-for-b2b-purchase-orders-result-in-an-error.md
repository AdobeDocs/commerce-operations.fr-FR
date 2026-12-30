---
title: 'ACSD-65223 : les termes et accords sélectionnés manuellement pour les commandes fournisseur B2B génèrent une erreur'
description: Appliquez le correctif ACSD-65223 pour résoudre le problème d'Adobe Commerce en raison duquel les commandes créées à l'aide de [!UICONTROL Purchase Orders] ne peuvent pas être exécutées avec des méthodes de paiement en ligne telles que les cartes de crédit lorsque des conditions générales sont requises pour le passage en caisse.
feature: B2B, Purchase Orders
role: Admin, Developer
exl-id: 5a5d0774-3801-4688-86bd-58a390394cc0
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
source-wordcount: '398'
ht-degree: 0%
---
# ACSD-65223 : les termes et accords sélectionnés manuellement pour les commandes fournisseur B2B génèrent une erreur

Le correctif ACSD-65223 corrige le problème en raison duquel les commandes créées à l&#39;aide de **[!UICONTROL Purchase Orders]** ne peuvent pas être exécutées avec des méthodes de paiement en ligne telles que les cartes de crédit lorsque les conditions générales sont requises pour le paiement. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.64 est installée. L’ID du correctif est ACSD-65223.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) B2B 1.5.1

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) B2B 1.5.1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Si les conditions générales sont requises pour passer une commande et que vous essayez de finaliser une commande créée à l&#39;aide de [!UICONTROL Purchase Orders], la commande ne peut pas être passée à l&#39;aide de méthodes de paiement en ligne telles que les cartes de crédit.

<u>Procédure à suivre</u> :

1. Créez un produit simple.
1. Accédez à **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL General]** et choisissez **[!UICONTROL B2B Features]**.
1. Définir **[!UICONTROL Enable Company]** et **[!UICONTROL Enable Purchase Orders]** sur *Oui*.
1. Accédez à **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Terms and Conditions]** et créez une condition. Définir **[!UICONTROL Applied]** sur *[!UICONTROL Manually]*.
1. Accédez à **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Sales]** > **[!UICONTROL Checkout]** et définissez **[!UICONTROL Enable Terms and Conditions]** sur *Oui*.
1. Accédez à **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Sales]** > **[!UICONTROL Payment Methods]** et configurez [!DNL Braintree].
1. Sur le storefront, créez une entreprise.
1. Dans l’administration, accédez à **[!UICONTROL Customers]** > **[!UICONTROL Companies]**.
1. Valider la société et autoriser **[!UICONTROL Purchase Orders]**.
1. Sur le front-end, connectez-vous au compte .
1. Ajoutez un article au panier.
1. Passer une commande à l’aide de **[!UICONTROL Purchase Order]**.
1. Dans le tableau de bord du client, cliquez sur l&#39;onglet **[!UICONTROL Purchase Orders]**.
1. Créez une commande à partir de la nouvelle commande fournisseur. Sélectionnez ensuite carte de crédit comme mode de paiement.
1. Acceptez les conditions générales.
1. Passez la commande.

<u>Résultats attendus</u> :

Vous pouvez passer une commande à l&#39;aide d&#39;un mode de paiement en ligne sur les commandes fournisseur approuvées lorsque les conditions générales sont requises pour le passage en caisse.

<u>Résultats réels</u> :

Vous ne pouvez pas passer de commande à l&#39;aide d&#39;un mode de paiement en ligne sur des commandes fournisseur approuvées lorsque les conditions générales sont requises pour le passage en caisse.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
