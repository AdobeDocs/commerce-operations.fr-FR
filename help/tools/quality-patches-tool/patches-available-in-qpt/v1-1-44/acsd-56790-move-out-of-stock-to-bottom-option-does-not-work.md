---
title: 'ACSD-56790 : l''option **[!UICONTROL move out of stock to bottom]** ne fonctionne pas lors du tri des produits dans le [!DNL Visual Merchandiser]'
description: Appliquez le correctif ACSD-56790 pour résoudre le problème d’Adobe Commerce en raison duquel l’option Déplacer le stock vers le bas ne fonctionne pas lors du tri des produits dans le marchandiseur visuel.
feature: Products, Categories
role: Admin, Developer
exl-id: a5e5f208-793d-45a5-a000-f8ff1c31d049
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
subfeature_v2:
  - id: e91a50b1-0b31-436e-9033-00e4776e94cb
    internal-label: Categories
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
source-wordcount: '436'
ht-degree: 0%
---
# ACSD-56790 : l’option **[!UICONTROL move out of stock to bottom]** ne fonctionne pas lors du tri des produits dans [!DNL Visual Merchandiser]

Le correctif ACSD-56790 corrige le problème en raison duquel l’option Déplacer les stocks vers le bas ne fonctionne pas lors du tri des produits dans le [!DNL Visual Merchandiser]. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.44 est installée. L’ID du correctif est ACSD-56790. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.6-p1

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.6 - 2.4.6-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

L&#39;option **[!UICONTROL move out of stock to bottom]** ne fonctionne pas lors du tri des produits dans le [!DNL Visual Merchandiser]

<u>Procédure à suivre</u> :

1. Installez Adobe Commerce.
1. Accédez à **[!UICONTROL Admin]** > **[!UICONTROL Stores]** > **[!UICONTROL Attributes]** > **[!UICONTROL Product]** et créez les attributs suivants.
1. Créez un nouveau site web : **Non principal**.
1. Créez une **Boutique non principale** sur ce nouveau site Web.
1. Créez deux magasins :

   * Première dans la **Boutique du site web principal**.
   * Deuxième dans le **Magasin non principal**.

1. Créez deux sources :
   * Lettres.
   * Nombres.

1. Créer deux stocks :
   * Première main - canaux de vente : site web principal - sources attribuées : lettres.
   * Deuxième non-principal - canaux de vente : non-principal - sources affectées : nombres.

1. Créez trois produits simples sur les deux sites web, tous dans la catégorie Par défaut, tous affectés aux deux sources :

   * ProduitA - Qté *10* en lettres, Qté *0* en chiffres.
   * Produit1 - Qté *0* en lettres, Qté *10* en chiffres.
   * ProduitA1 - Qté *10* en lettres, Qté *10* en chiffres.

1. Accédez à **[!UICONTROL Catalog]** > **[!UICONTROL Categories]** et sélectionnez **[!UICONTROL Default category]**.
1. Modifiez l’étendue en **First**.
1. Développez les Produits dans la section Catégorie .
1. Choisissez l&#39;ordre de tri comme suit : **[!UICONTROL move out of stock to bottom]**

<u>Résultats attendus</u> :

La liste des produits avec les **produits en rupture de stock** est déplacée en bas.

<u>Résultats réels</u> :

Le chargement des produits échoue. Une page redirige vers le tableau de bord d’administration avec le message d’erreur : `Invalid security or form key. Please refresh the page`

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
