---
title: 'ACSD-51735 : le statut de l''article de commande est incorrectement défini sur *[!UICONTROL Ordered]* lorsque le stock de produits est de 0'
description: Appliquez le correctif ACSD-51735 pour résoudre le problème d’Adobe Commerce où le statut de l’élément de commande est incorrectement défini sur *[!UICONTROL Ordered]* lorsque le stock de produits est de 0.
feature: Orders, Products
role: Admin
exl-id: 56c8b58c-819f-46bd-8912-f543f56b66d6
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '388'
ht-degree: 0%
---
# ACSD-51735 : le statut de l&#39;article de commande est incorrectement défini sur *[!UICONTROL Ordered]* lorsque le stock de produits est de 0

Le correctif ACSD-51735 corrige le problème en raison duquel le statut de l&#39;article de commande est incorrectement défini sur *[!UICONTROL Ordered]* lorsque le stock de produits est de 0. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.33 est installée. L’ID du correctif est ACSD-50895. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4-p1

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.4-p4

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Le statut de l&#39;article de commande est incorrectement défini sur *[!UICONTROL Ordered]* lorsque le stock de produits est de 0.

<u>Conditions Préalables</u> :

* Les modules Adobe Commerce Inventory management (MSI) sont installés.
* Les reliquats sont activés dans **[!UICONTROL Admin]** > **[!UICONTROL Store]** > **[!UICONTROL Configuration]** > **[!UICONTROL Catalog]** > **[!UICONTROL Inventory]** > **[!UICONTROL Product Stock Options]** > **[!UICONTROL Backorders]**.

<u>Procédure à suivre</u> :

1. Créez un nouveau stock.
1. Créez une nouvelle source.
1. Affectez le site web par défaut au nouveau stock et affectez la nouvelle source.
1. Créez un produit.

   * Définissez la quantité source par défaut sur 10 et la nouvelle quantité source sur 0.

1. Ajoutez le produit au panier sur la vitrine.
1. Observez l’avertissement de backorder lors du passage en caisse, indiquant que le produit provient d’une nouvelle source.
1. Passez la commande.
1. Ouvrez la commande dans Admin et vérifiez l’état de la commande en attente.

<u>Résultats attendus</u> :

La commande indique que la Qté 1 est en reliquat.

<u>Résultats réels</u> :

La commande indique que la Qté 1 est commandée, et non en différé.

>[!MORELIKETHIS]
>
>Le statut de l&#39;élément de commande [est incorrectement défini sur *[!UICONTROL Backordered]*](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-33/acsd-51408-order-item-status-is-set-to-backordered.md)

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
