---
title: 'ACSD-45168 : URL compatibles avec l’optimisation du moteur de recherche non générées pour les produits pour lesquels les attributs url_key sont remplacés'
description: Appliquez le correctif ACSD-45168 pour résoudre le problème d’Adobe Commerce en raison duquel les URL compatibles avec l’optimisation du moteur de recherche ne sont pas générées pour les produits dont les attributs url_key sont remplacés au niveau de la vue du magasin.
feature: Attributes, Cache, Categories, Marketing Tools, Products
role: Admin
exl-id: 7d908307-f60c-4758-ad0f-f108ebb94558
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 76cfaac4-e563-56dd-8938-708bf8b84956
    internal-label: Attributes
  - id: 125c1f49-aefd-5f34-a252-288937f95f6b
    internal-label: Marketing Tools
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: e7dae43f-215c-4cdf-90d3-c5a461a6e669
    internal-label: Admin tools and workspace
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
subfeature_v2:
  - id: b673188e-f9fa-492a-b470-c8f949bf7827
    internal-label: Cache
  - id: e91a50b1-0b31-436e-9033-00e4776e94cb
    internal-label: Categories
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '368'
ht-degree: 0%
---
# ACSD-45168 : URL compatibles avec l’optimisation du moteur de recherche non générées pour les produits pour lesquels les attributs url_key sont remplacés

Le correctif ACSD-45168 corrige le problème où les URL compatibles avec l’optimisation du moteur de recherche ne sont pas générées pour les produits pour lesquels les attributs url_key sont remplacés au niveau de la vue du magasin. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.24 est installée. L’ID du correctif est ACSD-45168. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.6.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.5

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.2 - 2.4.5-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Les URL compatibles avec l’optimisation du moteur de recherche ne sont pas générées pour les produits pour lesquels les attributs url_key sont remplacés au niveau de la vue du magasin.

<u>Procédure à suivre</u> :

1. Définissez la configuration comme suit en accédant à **[!UICONTROL Commerce Admin]** > **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Catalog]** > **[!UICONTROL Search Engine Optimization]** :
   * [!UICONTROL Use Categories Path for Product URLs] = *Oui*
   * [!UICONTROL Generate "category/product" URL Rewrites] = *Oui*
1. Nettoyez le cache de configuration.
1. Créez deux catégories : [!UICONTROL Category 1] et [!UICONTROL Category 2].
1. Créez deux produits : [!UICONTROL Product 1] dans [!UICONTROL Category 1], [!UICONTROL Product 2] dans [!UICONTROL Category 1].
1. Modifiez l’étendue en [!UICONTROL Default Store View] pour [!UICONTROL Product 1].
1. Décochez l’URL facultative [!UICONTROL Key] dans [!UICONTROL Search Engine Optimization].
1. Enregistrez le produit.
1. Revenir à [!UICONTROL All Store Views].
1. Ajoutez [!UICONTROL Product 1] à [!UICONTROL Category 2] et ajoutez [!UICONTROL Product 2] à [!UICONTROL Category 2].
1. Vérifiez le tableau `url_rewrite` ou [!UICONTROL Marketing] > [!UICONTROL SEO & Search] > [!UICONTROL URL Rewrites].

<u>Résultats attendus</u> :

L’URL compatible avec l’optimisation pour les moteurs de recherche pour [!UICONTROL Category 2] est créée pour [!UICONTROL Product 1].

<u>Résultats réels</u> :

L’URL compatible avec l’optimisation du moteur de recherche pour [!UICONTROL Category 2] est manquante pour [!UICONTROL Product 1], car l’attribut de clé URL a été remplacé pour la portée d’affichage du magasin.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool]
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool]
* [Bonnes pratiques relatives à la modification des tables de base de données](/help/implementation-playbook/best-practices/development/modifying-core-and-third-party-tables.md#why-adobe-recommends-avoiding-modifications) dans le manuel Commerce Implementation Playbook

Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
