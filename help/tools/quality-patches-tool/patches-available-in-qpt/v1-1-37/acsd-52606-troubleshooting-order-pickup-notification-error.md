---
title: 'ACSD-52606 : message d''erreur affiché lorsque l''utilisateur clique sur « Notifier la commande prête pour le retrait »'
description: Appliquez le correctif ACSD-52606 pour résoudre le problème Adobe Commerce où un message d'erreur s'affiche lorsque l'utilisateur clique sur **[!UICONTROL Notify Order is Ready for Pickup]**.
feature: Orders, User Account
role: Admin, Developer
exl-id: d0b5a7a6-0d32-4019-8f28-60722fce1a99
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 4560f5f5-d00c-5b5d-b61b-369d85ef7a26
    internal-label: User Account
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
source-wordcount: '376'
ht-degree: 0%
---
# ACSD-52606 : message d&#39;erreur affiché lorsque l&#39;utilisateur clique sur « Notifier la commande prête pour le retrait »

Le correctif ACSD-52606 corrige le problème où un message d&#39;erreur *Votre commande n&#39;est pas prête pour la collecte* s&#39;affiche lorsque l&#39;utilisateur clique sur **[!UICONTROL Notify Order is Ready for Pickup]**. Ce correctif est disponible lorsque la version [!DNL Quality Patches Tool (QPT)] 1.1.37 est installée. L’ID du correctif est ACSD-52606. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.0 - 2.4.6-p2

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Un message d&#39;erreur *Votre commande n&#39;est pas prête pour l&#39;enlèvement* s&#39;affiche à l&#39;écran lorsque l&#39;utilisateur clique sur **[!UICONTROL Notify Order is Ready for Pickup]**.

<u>Conditions Préalables</u> :

Les modules d’inventaire sont installés.

<u>Procédure à suivre</u> :

1. Installez une nouvelle instance.
1. Créez une nouvelle source et un nouveau stock.
1. Affectez la nouvelle source au site web par défaut.
1. Activez l’emplacement de retrait pour la source nouvellement créée.
1. Accédez à **[!UICONTROL Stores]** > **[!UICONTROL Configuration]** > **[!UICONTROL Sales]** > **[!UICONTROL Delivery Methods]** > **[!UICONTROL In-Store Delivery]** et activez **[!UICONTROL In-Store Delivery]**.
1. Créez un produit simple *En stock* avec *QTÉ=0* pour tous les stocks et *[!UICONTROL Manage Stock = No]* et affectez-le aux deux sources.
1. Créez une commande à partir du serveur frontal avec le produit créé à l’étape précédente, en choisissant *[!UICONTROL In-Store Pickup]* comme méthode de livraison.
1. Dans Admin, accédez à **[!UICONTROL Sales]** > **[!UICONTROL Orders]** > **[!UICONTROL Invoice that order]**.
1. Cliquez sur **[!UICONTROL Notify order is ready for pickup]**.

<u>Résultats attendus</u> :

Vous êtes averti sans erreur.

<u>Résultats réels</u> :

Vous recevez le message d&#39;erreur suivant : *Votre commande n&#39;est pas prête pour la collecte*.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
