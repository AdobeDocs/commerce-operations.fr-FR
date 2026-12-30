---
title: 'ACSD-61667 : améliore les performances de l''inventaire pour créer l''expédition'
description: Appliquez le correctif ACSD-60584 pour améliorer les performances de l'inventaire pour créer l'expédition dans le cas de nombreuses sources avec ramassage en magasin.
feature: Customers, Shipping/Delivery
role: Admin, Developer
exl-id: 47682daf-9117-45f1-ab09-a66c13132ff3
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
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
source-wordcount: '311'
ht-degree: 0%
---
# ACSD-61667 : améliore les performances de l&#39;inventaire pour créer l&#39;expédition

Le correctif ACSD-61667 corrige le problème en raison duquel le commerçant ne peut pas expédier la commande lorsque la boutique [[!DNL Inventory Management for Commerce]](https://experienceleague.adobe.com/fr/docs/commerce-admin/inventory/introduction) (anciennement MSI) est activée avec plusieurs sources. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.53 est installée. L’ID du correctif est ACSD-61667. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.8.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.6-p5

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Vous ne pouvez pas expédier la commande lorsque la boutique de retrait MSI est activée, avec plusieurs sources. Ce correctif améliore les performances de l’inventaire afin de créer une expédition dans le cas de nombreuses sources avec ramassage en magasin.

<u>Conditions préalables :</u> :

Les modules Adobe Commerce Inventory sont installés et activés.

<u>Procédure à suivre</u> :

1. Créez plus de *10* sources et activez leurs emplacements de collecte.
1. Le Pickup Store est activé sous **[!UICONTROL Admin]** > **[!UICONTROL Stores]** > **[!UICONTROL Configuration]** > **[!UICONTROL Sales]** > **[!UICONTROL Delivery Methods]** > **[!UICONTROL In-Store Delivery]**.
1. Créez un grand volume d&#39;ordres de prélèvement.
1. Accédez à **[!UICONTROL Admin login]** et sélectionnez **[!UICONTROL Sales]** > **[!UICONTROL Orders]** > **[!UICONTROL View]**.
1. Filtrer et vérifier les commandes en attente.
1. Cliquez sur **[!UICONTROL Ship]**.

<u>Résultats attendus</u> :

La page d’expédition se charge comme prévu.

<u>Résultats réels</u> :

Vous obtenez une erreur de *503 Délai d&#39;exécution maximum*.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
