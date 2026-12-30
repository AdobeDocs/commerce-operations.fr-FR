---
title: 'ACSD-48694 : l''erreur de demande de changement d''état non valide empêche le client de passer commande'
description: Appliquez le correctif ACSD-48694 pour résoudre le problème d'Adobe Commerce où l'erreur *Invalid state change requested* empêche un client de passer une commande.
feature: Admin Workspace, Orders
role: Admin
exl-id: 6b9fa474-1d9d-411d-bbca-ce7463cfeb0d
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: e7dae43f-215c-4cdf-90d3-c5a461a6e669
    internal-label: Admin tools and workspace
subfeature_v2:
  - id: bb2df8be-afdd-4818-b6b5-95ca1dd3bc3a
    internal-label: Admin workspace
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '418'
ht-degree: 0%
---
# ACSD-48694 : erreur *Le changement d&#39;état non valide demandé* empêche le client de passer commande

Le correctif ACSD-48694 corrige le problème en raison duquel l’erreur *Changement d’état non valide demandé* empêche un client de passer une commande. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.27 est installée. L’ID du correctif est ACSD-48694. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.3.7 - 2.37-p4, 2.4.1 - 2.4.6

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

L&#39;erreur *Changement d&#39;état non valide demandé* empêche un client de passer une commande.

<u>Procédure à suivre</u> :

1. Ajoutez un léger retard pendant la demande `/estimate-shipping-methods` en incluant une fonction `sleep()` à `app/code/Magento/Quote/Model/GuestCart/GuestShippingMethodManagement.php::estimateByExtendedAddress()`, de sorte que la demande `/estimate-shipping-methods` soit effectuée après le `/shipping-information` lorsque vous passez de l’étape d’expédition à l’étape de paiement pendant le passage en caisse.
1. Configurez la session pour utiliser [!DNL Redis] avec le paramètre *disable_lock: 1*.
1. Ouvrez **[!UICONTROL Stores]** > **[!UICONTROL Configuration]** > **[!UICONTROL Customers]** et activez *[!UICONTROL Persistent Shopping Cart]*.
1. Connectez-vous en tant que client et ajoutez un produit au panier.
1. Laissez la session du client expirer. Le cookie persistant et le panier persistent.
1. Accédez maintenant à Passer en caisse, ajoutez l’adresse de livraison et accédez à la section de paiement.
1. Revenez à la page d’accueil ou à toute autre page et connectez-vous avec le compte client.
1. Laissez la session expirer à nouveau.
1. Accédez maintenant directement à la page de passage en caisse et accédez à l’étape de paiement.
1. Essayez de passer la commande.

<u>Résultats attendus</u> :

* Il n’y a aucune erreur.
* La commande a été passée avec succès et une page de *remerciements* s&#39;affiche.

<u>Résultats réels</u> :

L&#39;erreur *Changement d&#39;état non valide demandé* s&#39;affiche, mais la commande est passée.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
