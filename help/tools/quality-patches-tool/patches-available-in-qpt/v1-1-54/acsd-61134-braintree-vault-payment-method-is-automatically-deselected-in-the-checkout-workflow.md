---
title: 'ACSD-61134 : méthode de paiement [!UICONTROL Braintree Vault] automatiquement désélectionnée dans le workflow de paiement'
description: Appliquez le correctif ACSD-61134 pour résoudre le problème d’Adobe Commerce où le mode de paiement *[!UICONTROL Braintree Vault]* est automatiquement désélectionné dans le workflow de passage en caisse lorsqu’un acheteur met à jour son adresse de facturation en décochant la case *[!UICONTROL My billing and shipping address are the same]*.
feature: Checkout
role: Admin, Developer
exl-id: 8aad34e2-89ef-460c-8921-91098bd1645b
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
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
source-wordcount: '288'
ht-degree: 0%
---
# ACSD-61134 : méthode de paiement *[!UICONTROL Braintree Vault]* automatiquement désélectionnée dans le workflow de paiement

Le correctif ACSD-61134 corrige le problème en raison duquel le mode de paiement *[!UICONTROL Braintree Vault]* est automatiquement désélectionné dans le workflow de passage en caisse lorsqu’un acheteur met à jour son adresse de facturation en décochant la case *[!UICONTROL My billing and shipping address are the same]*. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.54 est installée. L’ID du correctif est ACSD-61134. Notez que ce problème doit être corrigé dans la version 2.4.7-bêta1 d’Adobe Commerce.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

Adobe Commerce (toutes les méthodes de déploiement) 2.4.6-p7

**Compatible avec les versions d’Adobe Commerce :**

Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.6-p8

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Le mode de paiement *[!UICONTROL Braintree Vault]* est automatiquement désélectionné dans le workflow de passage en caisse.

<u>Procédure à suivre</u> :

1. Configurez le mode de paiement *[!DNL Braintree]* avec *[!UICONTROL Vault]* activé.
1. Extrayez et enregistrez une carte dans le *[!UICONTROL Vault]*.
1. Extrayez un autre produit.
1. Sur la page *[!UICONTROL Shipping]*, ajoutez une nouvelle adresse de livraison afin d&#39;avoir deux adresses à sélectionner.
1. Sur la page *[!UICONTROL Payment]*, sélectionnez votre mode de paiement et cliquez sur **[!UICONTROL My billing and shipping addresses are the same]**.

<u>Résultats attendus</u> :

Le mode de paiement sélectionné reste sélectionné.

<u>Résultats réels</u> :

Le mode de paiement sélectionné est désélectionné.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
