---
title: 'ACSD-46683 : Affichage des prix d''expédition *Pas encore calculé*'
description: Appliquez le correctif ACSD-46683 pour résoudre le problème d’Adobe Commerce où le prix d’expédition indique *Pas encore calculé*.
feature: Marketing Tools, Orders, Shipping/Delivery
role: Admin
exl-id: ebd79187-2835-403b-945d-80ac34d6fb9c
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 125c1f49-aefd-5f34-a252-288937f95f6b
    internal-label: Marketing Tools
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 04d3134c-2afb-5bd7-ac14-e19fa935e848
    internal-label: Shipping/Delivery
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '440'
ht-degree: 0%
---
# ACSD-46683 : Les prix d&#39;expédition indiquent *Pas encore calculé*

Le correctif ACSD-46683 corrige le problème en raison duquel le prix d’expédition indique *Pas encore calculé*. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.30 est installée. L’ID du correctif est ACSD-46683. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.3-p2

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.2 - 2.4.6

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Le prix d&#39;expédition indique *Pas encore calculé*.

<u>Conditions Préalables</u> :

Les modules Adobe Commerce Inventory management (MSI) sont installés.

<u>Procédure à suivre</u> :

1. Créez un produit simple et définissez son prix sur *$34*.
1. Configurez la méthode de livraison gratuite.
1. Configurez au moins une autre méthode de diffusion.
1. Accédez à **[!UICONTROL Marketing]** > **[!UICONTROL Cart Price Rules]** et créez une règle :
   * Nom = *75more*
   * Coupon = Aucun
   * Priorité = 1
   * Conditions : le sous-total est égal ou supérieur à *$75*
   * Actions :
     * Appliquer au montant d&#39;expédition = Oui
     * Ignorer les règles suivantes = Non
     * Livraison gratuite = pour les envois avec articles correspondants
1. Créez une autre règle de prix de panier :
   * Nom = *35off*
   * Priorité = 0
   * Coupon = Coupon Spécifique
   * Code de coupon = 35off
   * Actions :
     * Appliquer = pourcentage de la remise sur le prix du produit
     * Montant de remise = 35
     * Appliquer au montant d&#39;expédition = Non
     * Ignorer les règles suivantes = Oui
     * Livraison gratuite = Non
1. Ouvrez le storefront et ajoutez trois produits au panier afin que le sous-total dépasse 75 $.
1. Passez en caisse en tant qu’invité.
1. À l’étape d’expédition, sélectionnez **$0 - expédition gratuite** et passez à l’étape de paiement.
1. Vérifiez le [!UICONTROL Order Summary] à l’étape de paiement. Il affiche *[!UICONTROL $0 - Free Shipping - Free]*.
1. Appliquez le code de coupon *35off*, il mettra à jour le sous-total et le rendra inférieur à 75 $.
1. Vérifiez [!UICONTROL Order Summary] sur l&#39;étape de paiement.

<u>Résultats attendus</u> :

Le message suivant s&#39;affiche : *Le mode d&#39;expédition sélectionné n&#39;est pas disponible. Veuillez sélectionner une autre méthode d&#39;expédition pour cette commande.*

<u>Résultats réels</u> :

Le prix d&#39;expédition affiche *Pas encore calculé*.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
