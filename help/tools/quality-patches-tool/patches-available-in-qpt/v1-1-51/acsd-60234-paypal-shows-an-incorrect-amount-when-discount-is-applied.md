---
title: 'ACSD-60234 : [!DNL PayPal] affiche un montant incorrect lorsque la remise est appliquée'
description: Appliquez le correctif ACSD-60234 pour résoudre le problème Adobe Commerce où [!DNL PayPal] affiche un montant incorrect lorsque la remise est appliquée via le mode de paiement.
feature: Products, Configuration
role: Admin, Developer
exl-id: 2ce7bde5-02a4-4989-80d6-ab1be0ca5fe9
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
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
source-wordcount: '364'
ht-degree: 0%
---
# ACSD-60234 : [!DNL PayPal] affiche un montant incorrect lorsque la remise est appliquée

Le correctif ACSD-60234 corrige le problème où [!DNL PayPal] affiche un montant incorrect lorsque la remise est appliquée via le mode de paiement. Ce correctif est disponible lorsque la version [!DNL Quality Patches Tool (QPT)] 1.1.51 est installée. L’ID du correctif est ACSD-60234. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.5.0.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

Adobe Commerce (toutes les méthodes de déploiement) 2.4.5-p1

**Compatible avec les versions d’Adobe Commerce :**

Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.7-p2

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

[!DNL PayPal] affiche un montant incorrect lorsque la remise est appliquée via le mode de paiement.

<u>Procédure à suivre</u> :

1. Configurez *[!DNL PayPal Express]* dans **[!UICONTROL Stores]** > **[!UICONTROL Config]** > **[!UICONTROL Sales]** > **[!UICONTROL Payment methods]** > **[!DNL PayPal]** > **[!UICONTROL Express checkout]**.
   * [!UICONTROL Enable In-Context Checkout] peut être [!UICONTROL Yes] ou [!UICONTROL NO], le problème se reproduit dans les deux scénarios.
1. Créez un *[!UICONTROL Cart Rule]* dans **[!UICONTROL Marketing]** > **[!UICONTROL Promotions]** > **[!UICONTROL Cart Price Rules]** > **[!UICONTROL Add New Rule]**.
   * Condition : si toutes ces conditions sont vraies : *[!UICONTROL Payment Method]* est *[!DNL PayPal Express Checkout]*.
   * Actions : toutes les actions.
1. Créez un produit.
1. Accédez à la vitrine, ajoutez le produit au panier, puis passez à l’étape **[!UICONTROL Payment Method]** du passage en caisse.
1. Veillez à sélectionner *[!DNL PayPal Express]* et à vérifier que la remise est correctement appliquée.
1. Cliquez sur le bouton **[!DNL PayPal]**.
1. Connectez-vous et observez le contenu de la fenêtre contextuelle.

<u>Résultats attendus</u> :

Le montant à payer transmis à [!DNL PayPal] inclut la remise telle qu&#39;elle figure dans le panier.

<u>Résultats réels</u> :

Le montant total à payer n&#39;inclut pas la remise.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!DNL Quality Patches Tool].

Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
