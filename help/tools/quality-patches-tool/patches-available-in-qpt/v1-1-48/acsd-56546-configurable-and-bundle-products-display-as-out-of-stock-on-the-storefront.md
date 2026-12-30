---
title: 'ACSD-56546 : les produits configurables et groupés s''affichent comme étant en rupture de stock sur le storefront'
description: Appliquez le correctif ACSD-56546 pour résoudre le problème d’Adobe Commerce où les produits configurables et groupés s’affichent comme étant en rupture de stock sur le storefront lorsque l’option de configuration *[!UICONTROL Display Out of Stock Products]* est désactivée.
feature: Storefront, Products
role: Admin, Developer
exl-id: d9bb05ca-a84e-48bb-957e-55b28631b3cb
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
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
source-wordcount: '395'
ht-degree: 0%
---
# ACSD-56546 : les produits configurables et groupés s&#39;affichent comme étant en rupture de stock sur le storefront

Le correctif ACSD-56546 corrige le problème où les produits configurables et groupés s’affichent comme étant en rupture de stock sur le storefront. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.48 est installée. L’ID du correctif est ACSD-56546. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.6-p3

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.6-p4

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Les produits configurables et groupés s&#39;affichent comme étant en rupture de stock sur le storefront lorsque l&#39;option *[!UICONTROL Display Out of Stock Products]* est désactivée.

<u>Procédure à suivre</u> :

1. Définissez l’option **[!UICONTROL Display Out of Stock Products]** sur *Non*.
1. Créez un site web, un magasin et une révision de magasin.
1. Créez une source et un stock, puis affectez-les au second site web.
1. Créez un *produit configurable* avec deux produits enfants. Attribuez les deux produits enfants aux deux sources et aux deux sites web.
1. Mettez à jour le premier produit enfant ayant *qty=0* dans les deux sources.
1. Mettez à jour le deuxième produit enfant et désactivez-le sur le deuxième site web.
1. Effectuez une réindexation complète.
1. Vérifiez la catégorie qui contient le produit configurable sur le deuxième site web.

<u>Résultats attendus</u> :

Les produits configurables en rupture de stock ne sont pas visibles sur le storefront.

<u>Résultats réels</u> :

Les produits configurables en rupture de stock sont visibles sur le storefront même lorsque l&#39;option *[!UICONTROL Display Out of Stock Products]* est désactivée.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
