---
title: 'ACSD-55231 : erreur de SKU introuvable lors de l’utilisation de la fonctionnalité de commande rapide'
description: Appliquez le correctif ACSD-55231 pour résoudre le problème Adobe Commerce où vous obtenez l’erreur « Le SKU n’a pas été trouvé dans le catalogue » lors de la tentative d’ajout d’un produit au panier à l’aide de la fonctionnalité de commande rapide.
feature: Products, Checkout, B2B
role: Admin, Developer
exl-id: f0a04773-7395-4945-a72b-5a6a018bc94e
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
subfeature_v2:
  - id: f56d26ed-050b-4fb7-b29b-8e6e994e80a2
    internal-label: B2B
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
source-wordcount: '460'
ht-degree: 0%
---
# ACSD-55231 : erreur de SKU introuvable lors de l’utilisation de la fonctionnalité de commande rapide

Le correctif ACSD-55231 corrige le problème suivant : « *» Le SKU est introuvable dans l’erreur «* » du catalogue lors de la tentative d’ajout d’un produit au panier à l’aide de la fonctionnalité de commande rapide. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.44 est installée. L’ID du correctif est ACSD-55231. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4-p3

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.3 - 2.4.6-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Obtention de *du SKU introuvable dans l’erreur «* » du catalogue lors de la recherche de produits à ajouter au panier à l’aide de la fonctionnalité de commande rapide.

<u>Procédure à suivre</u> :

1. Installez Adobe Commerce avec les modules B2B.
1. Accédez à **[!UICONTROL Admin]** > **[!UICONTROL Stores]** > **[!UICONTROL Configuration]** > **[!UICONTROL B2B Features]** et définissez :
   * **[!UICONTROL Enable company]** : *Oui*
   * **[!UICONTROL Enable Shared Catalog]** : *Oui*
   * **[!UICONTROL Enable Quick Order]** : *Oui*
1. Enregistrez la configuration ci-dessus.
1. Accédez à **[!UICONTROL Catalog]** > **[!UICONTROL Shared Catalogs]** et créez un catalogue partagé.
1. Accédez à **[!UICONTROL Customers]** > **[!UICONTROL All Customers]** et créez un nouveau client :
   * Dans le champ de groupe, choisissez le catalogue partagé récemment créé et définissez *[!UICONTROL Allow remote shopping assistance]* sur *Oui*.
1. Générez un produit simple avec le SKU *p12*, associez-le à la catégorie *c1*, puis optez pour le catalogue partagé nouvellement créé dans la section [!UICONTROL Product in Shared Catalog].
1. Exécuter :

   ```shell
   bin/magento ind:rei 
   bin/magento c:f 
   bin/magento cron:run (multiple times)
   ```

1. Actualisez la page d’administration.
1. Accédez à **[!UICONTROL Customers]** > **[!UICONTROL All Customers]** et modifiez le client créé précédemment.
1. Cliquez sur **[!UICONTROL Login as customer]**.
1. Accédez à **[!UICONTROL Quick order]**.
1. Recherchez le SKU *p12* et cliquez sur **[!UICONTROL Product Suggestion]**.
1. Ajoutez ce produit au panier et passez la commande.
1. Revenez à **[!UICONTROL Quick Order]**, recherchez à nouveau le SKU *p12*, puis cliquez sur **[!UICONTROL Product Suggestion]**.

<u>Résultats attendus</u> :

Vous pouvez ajouter le produit au panier à l’aide de la fonctionnalité de commande rapide.

<u>Résultats réels</u> :

Vous ne pouvez pas ajouter le produit au panier à l’aide de la fonctionnalité de commande rapide et obtenir *&#39;. L’erreur «* » de SKU est introuvable dans le catalogue lors de la recherche du SKU du produit.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
