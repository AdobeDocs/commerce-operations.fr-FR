---
title: 'ACSD-65331 : le magasin sélectionné dans [!UICONTROL Pick in Store] a été effacé après être revenu en caisse'
description: Appliquez le correctif ACSD-65331 pour résoudre le problème d’Adobe Commerce où le magasin sélectionné sous l’option [!UICONTROL Pick In Store] est effacé lorsque les utilisateurs reviennent à plusieurs reprises sur la page de passage en caisse.
feature: Inventory
role: Admin, Developer
type: Troubleshooting
exl-id: 10aaf898-feca-4485-90f6-6b3a9ea013b2
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 8dc0e58b-adf0-51bb-8db5-bb36e3e656fb
    internal-label: Inventory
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
source-wordcount: '402'
ht-degree: 0%
---
# ACSD-65331 : le magasin sélectionné dans **[!UICONTROL Pick in Store]** a été effacé après être revenu en caisse

Le correctif ACSD-65331 corrige le problème où le magasin sélectionné sous l’option **[!UICONTROL Pick In Store]** est effacé lorsque les utilisateurs reviennent à plusieurs reprises sur la page de passage en caisse. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.65 est installée. L’ID du correctif est ACSD-65331. Notez que ce problème doit être résolu dans Adobe Commerce 2.4.9.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.7-p3

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.7-p5

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Le magasin sélectionné sous l’option **[!UICONTROL Pick In Store]** est effacé lorsque les utilisateurs reviennent à plusieurs reprises sur la page de passage en caisse.

<u>Procédure à suivre</u> :

1. Activez **[!UICONTROL In-Store Delivery]** en accédant à **[!UICONTROL Stores]** > **[!UICONTROL Configuration]** > **[!UICONTROL Sales]** > **[!UICONTROL Delivery Methods]** > **[!UICONTROL In-Store Delivery]**.
1. Configurez une clé API [!DNL Google] valide pour [!UICONTROL Google Distance Provider] en accédant à **[!UICONTROL Stores]** > **[!UICONTROL Configuration]** > **[!UICONTROL Catalog]** > **[!UICONTROL Inventory]** > **[!UICONTROL Google Distance Provider]**.
1. Accédez à **[!UICONTROL Stores]** > **[!UICONTROL Sources]** > **[!UICONTROL Add New Source]** pour ajouter une nouvelle source avec les détails suivants :

   * **[!UICONTROL Latitude]**: *41.917344*
   * **[!UICONTROL Longitude]**: *-88.102569*
   * **[!UICONTROL Use as Pickup Location]** : *Oui*
   * **[!UICONTROL Country]** : *États-Unis*
   * **[!UICONTROL State]** : *Illinois*
   * **[!UICONTROL City]** : *Flux Carol*
   * **[!UICONTROL Street]** : *565 E. Fullerton Ave.*
   * **[!UICONTROL Postcode]**: *60188*

1. Accédez à **[!UICONTROL Stores]** > **[!UICONTROL Stocks]** > **[!UICONTROL Add New Stock]** pour créer un nouveau stock.

   Affectez la source nouvellement créée et le site web principal à ce stock.
1. Modifiez un produit et :

   1. Attribuez-le à la source nouvellement créée.
   1. Définissez son statut sur *[!UICONTROL In Stock]* et sa quantité sur une valeur supérieure à 0.

1. Exécutez vos réindexeurs.
1. Sur le storefront, créez un nouveau client et définissez une adresse Californie comme adresse de facturation et d’expédition par défaut.
1. Ajoutez une adresse Illinois supplémentaire au même client (non par défaut).
1. Ajoutez le produit configuré au panier et passez à **[!UICONTROL Checkout]**.
1. Select l&#39;adresse Illinois, choisissez **[!UICONTROL Pick In Store]** comme méthode d&#39;expédition, puis cliquez sur **[!UICONTROL Next]**.
1. Attendez que la source se charge et cliquez sur **[!UICONTROL Next]**.
1. Revenez à la page d’accueil.
1. Revisitez la page **[!UICONTROL Checkout]**.

<u>Résultats attendus</u> :

Le magasin sélectionné doit rester disponible sous **[!UICONTROL Pick In Store]**.

<u>Résultats réels</u> :

L’étape d’expédition commence à charger et à rediriger vers **[!UICONTROL Pick In Store]**, mais aucun magasin n’est visible.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
