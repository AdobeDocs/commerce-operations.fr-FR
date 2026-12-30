---
title: 'ACSD-46617 : bouton **[!UICONTROL Continue to Checkout]** grisé lorsque le sous-total est supérieur au montant de commande minimum configuré'
description: Appliquez le correctif ACSD-46617 pour résoudre le problème d'Adobe Commerce où le bouton **[!UICONTROL Continue to Checkout]** est grisé même si le sous-total est supérieur au montant minimum de commande configuré.
feature: Checkout, Orders
role: Admin
exl-id: 8e808fce-d31c-49ef-94e5-f5c89fffaa73
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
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
source-wordcount: '424'
ht-degree: 7%
---
# ACSD-46617 : bouton « [!UICONTROL Continue to Checkout] » grisé lorsque le sous-total est supérieur à « [!UICONTROL Minimum Order Amount] »

Ce correctif ACSD-46617 résout le problème où le bouton **[!UICONTROL Continue to Checkout]** est grisé même si le sous-total est supérieur au montant de commande minimum configuré. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.24 est installée. L’ID du correctif est ACSD-46617. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.6.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.3-p1

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.0 - 2.4.5-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Le bouton **[!UICONTROL Continue to Checkout]** est grisé même si le sous-total est supérieur au montant minimum de commande configuré.

<u>Procédure à suivre</u> :

1. Accédez à Admin Adobe Commerce > **[!UICONTROL Store]** > **[!UICONTROL Configuration]** > **[!UICONTROL Sales]** > **[!UICONTROL Minimum Order Amount]** et définissez les éléments suivants :
   * [!UICONTROL Enable]: *[!UICONTROL Yes]*
   * &#x200B;
     [!UICONTROL Minimum Amount]&#x200B;: *2*

1. Créer un [!UICONTROL Cart Price Rule].
   * [!UICONTROL Coupon Code]: *[!UICONTROL TEST (optional)]*
   * [!UICONTROL Conditions]: *[!UICONTROL Keep empty]*
   * [!UICONTROL Actions]:
     * [!UICONTROL Apply]: *[!UICONTROL Percent of product price discount]*
     * &#x200B;
       [!UICONTROL Discount Amount]&#x200B;: *92*
     * [!UICONTROL Apply to Shipping Amount]: *[!UICONTROL Yes]*
1. Créez un produit au prix de 25 $.
1. Ajoutez le produit au panier.
1. Accédez au panier, sélectionnez la méthode $5 **[!UICONTROL Flat Rate shipping]** et appliquez le code de coupon.
1. Accédez au passage en caisse, effectuez l’expédition, puis accédez à la section **[!UICONTROL Paytment]**.
1. Revenez au panier.

<u>Résultats attendus</u> :

Il n&#39;y a pas d&#39;erreur liée au montant minimum de la commande, car le total général de 2,4 $ est supérieur au montant requis de 2 $.

<u>Résultats réels</u> :

* Il y a une erreur liée au montant minimum de la commande même lorsque le total général de 2,4 $ est supérieur au montant minimum de la commande de 2 $.
* Le bouton **[!UICONTROL Continue to Checkout]** est grisé.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
