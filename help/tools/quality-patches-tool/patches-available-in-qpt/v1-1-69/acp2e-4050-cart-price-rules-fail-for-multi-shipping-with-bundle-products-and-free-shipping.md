---
title: 'ACP2E-4050 : [!UICONTROL Free Shipping] non appliqué avec le passage en caisse multi-expédition'
description: Appliquez le correctif ACP2E-4050 pour résoudre le problème d’Adobe Commerce en raison duquel [!UICONTROL Free Shipping] n’est pas appliqué lors de la passage en caisse multi-adresses lorsque [!UICONTROL Cart Price Rules] inclut des conditions de sous-sélection et des produits à des prix spécifiques.
feature: Shopping Cart, Shipping/Delivery
role: Admin, Developer
type: Troubleshooting
exl-id: 447d2460-5c29-4849-81d0-a9aaf0a758b4
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: 04d3134c-2afb-5bd7-ac14-e19fa935e848
    internal-label: Shipping/Delivery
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
source-wordcount: '312'
ht-degree: 0%
---
# ACP2E-4050 : **[!UICONTROL Free Shipping]** non appliqué avec le passage en caisse multi-expédition

Le correctif ACP2E-4050 corrige le problème où **[!UICONTROL Free Shipping]** n’est pas appliqué lors d’une commande avec expédition multiple lorsque **[!UICONTROL Cart Price Rules]** inclut des conditions de sous-sélection et des produits à des prix spécifiques. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.69 est installée. L’ID du correctif est ACP2E-4050. Notez que ce problème doit être résolu dans Adobe Commerce 2.4.9.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.6-p10

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.5 - 2.4.7-p6

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

**[!UICONTROL Free Shipping]** n’est pas appliqué lors d’une commande avec expédition multiple lorsque **[!UICONTROL Cart Price Rules]** incluent des conditions de sous-sélection et des produits à des prix spécifiques.

<u>Procédure à suivre</u> :

1. Créez un compte client avec deux adresses.
1. Activez **[!UICONTROL Free Shipping]** et définissez **[!UICONTROL Minimum Order Amount]** sur *999999*.
1. Accédez à [!UICONTROL Admin] > [!UICONTROL Marketing] > [!UICONTROL Cart Price Rules] et créez une règle de prix de panier avec les conditions suivantes :

```text
If ALL of these conditions are TRUE:
 * Subtotal is at least 50
 * The subtotal is at most 500
 * Apply this condition if the total amount is 50 or more for a subset of cart items that meet all specified criteria:
 * Category is 23
```

1. Installer les exemples de données.
1. Ajoutez les produits suivants au panier dans l’ordre spécifié :
   * Wayfarer Messenger Bag
   * Olivia 1/4 Zip Light Jacket
   * Sprite Yoga Companion Kit.
1. Ouvrez le panier et vérifiez que l’option **[!UICONTROL Free Shipping]** est disponible.
1. Cliquez sur **[!UICONTROL Check Out with Multiple Addresses]**.
1. Select : adresse de livraison différente pour le produit simple.
1. Cliquez sur **[!UICONTROL Go to Shipping Information]**.

<u>Résultats attendus</u> :

**[!UICONTROL Free Shipping]** s&#39;applique aux expéditions de produits configurables et groupées.

<u>Résultats réels</u> :

**[!UICONTROL Free Shipping]** n&#39;est pas disponible.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
