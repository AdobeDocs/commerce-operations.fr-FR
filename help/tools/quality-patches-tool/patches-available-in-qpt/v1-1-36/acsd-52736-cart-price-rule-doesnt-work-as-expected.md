---
title: 'ACSD-52736 : [!UICONTROL Cart Price Rule] ne fonctionne pas comme prévu'
description: Appliquez le correctif ACSD-52736 pour résoudre le problème d’Adobe Commerce en raison duquel un [!UICONTROL Cart Price Rule] qui inclut les exigences relatives à la quantité de produit configurable ne fonctionne pas comme prévu.
feature: Shopping Cart, Products
role: Admin, Developer
exl-id: 80c3b14e-62ce-4cfc-b1ff-968e70e3a6f8
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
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
source-wordcount: '341'
ht-degree: 0%
---
# ACSD-52736 : [!UICONTROL Cart Price Rule] ne fonctionne pas comme prévu

Le correctif ACSD-52736 corrige le problème en raison duquel un [!UICONTROL Cart Price Rule] qui inclut les exigences relatives à la quantité de produit configurable ne fonctionne pas comme prévu. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.36 est installée. L’ID du correctif est ACSD-52736. Notez que le problème a été résolu dans Adobe Commerce 2.4.6.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.5-p1

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.3.7 - 2.4.5-p4

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Un [!UICONTROL Cart Price Rule] qui inclut les exigences pour la quantité configurable de produit ne fonctionne pas comme prévu.

<u>Procédure à suivre</u> :

1. Créez une règle de panier :
   * [!UICONTROL Apply] = pourcentage de remise sur le prix du produit
   * [!UICONTROL Discount Amount] = 60
   * [!UICONTROL Maximum Qty Discount is Applied to] = 1
   * [!UICONTROL Discount Qty Step (Buy X)] = 1
   * Appliquez la règle uniquement aux articles du panier correspondant aux conditions suivantes : La quantité dans le panier est 1
2. Ajoutez un produit avec [!UICONTROL Qty] = 2 au panier.
3. Vérifiez les prix du panier.

<u>Résultats attendus</u> :

La règle n&#39;est pas appliquée, car la quantité de produits dans le panier est de *2*.

<u>Résultats réels</u> :

La remise est appliquée.

<u> Étapes supplémentaires requises après l’installation du correctif</u> :

Après l’application du correctif, les conditions des règles du panier utilisant l’attribut *Quantité* doivent être supprimées et ajoutées de nouveau.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
