---
title: 'ACSD-62146 : l’adresse de facturation sélectionnée disparaît de la page de paiement de la commande'
description: Appliquez le correctif ACSD-62146 pour résoudre le problème d’Adobe Commerce où l’adresse de facturation sélectionnée disparaît sur la page de paiement de la commande lorsque la recherche d’adresses est activée et que la limite du nombre d’adresses client est définie sur 1.
feature: Customers, Checkout
role: Admin, Developer
type: Troubleshooting
exl-id: 2a2f1afe-8a48-4beb-b78d-a894b685717d
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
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
source-wordcount: '342'
ht-degree: 0%
---
# ACSD-62146 : l’adresse de facturation sélectionnée disparaît de la page de paiement de la commande

Le correctif ACSD-62146 corrige le problème où l’adresse de facturation sélectionnée disparaît sur la page de paiement de la commande lorsque la recherche d’adresse est activée et que la valeur [!UICONTROL Number of Customer Addresses Limit] est définie sur 1. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.68 est installée. L’ID du correctif est ACSD-62146. Notez que ce problème doit être résolu dans Adobe Commerce 2.4.9.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.7-p1

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.7 - 2.4.7-p6

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

L&#39;adresse de facturation sélectionnée disparaît sur la page de paiement de la commande lorsque la recherche d&#39;adresse est activée et que la valeur **[!UICONTROL Number of Customer Addresses Limit]** est définie sur 1.

<u>Procédure à suivre</u> :

1. Pour activer la recherche d’adresses, accédez à **[!UICONTROL Stores]** > **[!UICONTROL Configuration]** > **[!UICONTROL Sales]** > **[!UICONTROL Checkout]** > **[!UICONTROL Checkout Options]**.
1. Définir **[!UICONTROL Number of Customer Addresses Limit]** sur 1.
1. Créez un client et ajoutez deux adresses différentes.
1. Ajoutez un produit au panier et passez en caisse.
1. Cliquez sur **[!UICONTROL Change Address]** et utilisez la fenêtre contextuelle pour modifier l’adresse.
1. Select Address 2 comme adresse d’expédition.
1. Cliquez sur **[!UICONTROL Next]** pour passer à l’étape de paiement.
1. Vérifiez que l’adresse de facturation et l’adresse d’expédition sont identiques.
1. Actualisez la page sans effectuer le paiement.

<u>Résultats attendus</u> :

L’adresse d’expédition est visible lorsque les adresses de facturation et d’expédition sont identiques.

<u>Résultats réels</u> :

L’adresse de facturation par défaut et l’adresse de livraison sélectionnée ne sont pas visibles.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
