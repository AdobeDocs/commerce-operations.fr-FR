---
title: 'ACSD-45675 : l’exportation de produits utilise des noms de catégories provenant de la portée d’affichage du magasin par défaut'
description: Le correctif ACSD-45675 corrige le problème en raison duquel l’exportation du produit utilise des noms de catégorie de la portée d’affichage du magasin par défaut. Ce correctif est disponible lorsque l’[Outil de correctifs de la qualité (QPT)](https://experienceleague.adobe.com/en/docs/commerce-operations/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches) 1.1.20 est installé. L’ID du correctif est ACSD-45675. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.6.
feature: Categories, Data Import/Export, Products
role: Admin
exl-id: ebe72038-511d-43e1-bd65-e5b468342f05
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 601e4abe-d9bf-58de-a779-32ed6794dcbe
    internal-label: Data Import/Export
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
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '359'
ht-degree: 0%
---
# ACSD-45675 : l’exportation de produits utilise des noms de catégories provenant de la portée d’affichage du magasin par défaut

Le correctif ACSD-45675 corrige le problème en raison duquel l’exportation du produit utilise des noms de catégorie de la portée d’affichage du magasin par défaut. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.20 est installée. L’ID du correctif est ACSD-45675. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.6.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.3

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.0 - 2.4.5

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

L’exportation de produits utilise des noms de catégorie de la portée d’affichage du magasin par défaut.

<u>Procédure à suivre</u> :

1. Créez une vue de magasin personnalisée **[!UICONTROL Thai]** dans le magasin principal.
1. Faire de **[!UICONTROL Thai]** la vue de magasin par défaut du site web principal.
1. Créez la structure de catégories suivante sous **[!UICONTROL Default Category]** :

   *[!UICONTROL Default category/Tea/Black]*

1. Select la catégorie **[!UICONTROL Tea]** et modifiez **[!UICONTROL Scope]** en **[!UICONTROL Thai]**.
1. Définissez **[!UICONTROL Category Name]** comme **[!UICONTROL ชาดำ]**.
1. Créez un produit simple **[!UICONTROL SP001]** et attribuez la catégorie **[!UICONTROL Black]**.
1. Assurez-vous que la commande cron ne s’exécute pas.
1. Effectuez une exportation de produit. Filtrez par SKU et sélectionnez **[!UICONTROL SP001]**.
1. Vérifiez la colonne **[!UICONTROL categories]** dans le fichier CSV exporté.

<u>Résultats attendus</u> :

Comme aucun magasin n’a été sélectionné lors de l’exportation, vous devriez obtenir un chemin d’accès à la catégorie comme celui-ci : *[!UICONTROL Default Category/Tea/Black]*.

<u>Résultats réels</u> :

Le chemin d&#39;accès à la catégorie comprend plusieurs langues : *[!UICONTROL Default Category/ชาดำ/Black]*.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tools] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide de l’outil de correctifs de qualité.
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
