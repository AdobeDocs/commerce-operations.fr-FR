---
title: 'ACSD-54972 : l’URL de catégorie canonique n’est pas mise à jour'
description: Appliquez le correctif ACSD-54972 pour résoudre le problème d’Adobe Commerce en raison duquel l’URL de catégorie canonique ne se met pas à jour après avoir modifié l’URL de catégorie.
feature: Catalog Management, Products, Categories
role: Admin, Developer
exl-id: c4b17c08-9a2b-44a2-925e-f4c5cce7b760
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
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
source-wordcount: '307'
ht-degree: 0%
---
# ACSD-54972 : l’URL de catégorie canonique ne se met pas à jour après avoir modifié l’URL de catégorie

Le correctif ACSD-54972 corrige le problème en raison duquel l’URL de catégorie canonique ne se met pas à jour après avoir modifié l’URL de catégorie. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.43 est installée. L’ID du correctif est ACSD-54972. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.6-p2

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.2 - 2.4.6-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

L’URL de catégorie canonique ne se met pas à jour après avoir modifié l’URL de catégorie.

<u>Procédure à suivre</u> :

1. Accédez à **[!UICONTROL Stores]** > **[!UICONTROL Configuration]** > **[!UICONTROL Catalog]** > **[!UICONTROL Catalog]** > **[!UICONTROL Search Engine Optimization]**.

   * Définir *[!UICONTROL Use Canonical Link Meta Tag for Categories]* : *OUI*

2. Créez une catégorie (par exemple, *Nom* : *Catégorie 01*, *Clé d&#39;URL* : *catégorie-01*).
3. Mettez à jour la *clé d’URL* sur une valeur différente de la valeur d’origine tout en gardant la case **[!UICONTROL Create Permanent Redirect for old URL]** cochée.
4. Nettoyez le cache.
5. Accédez à *[!UICONTROL Category Page]* sur le front-end.
6. Vérifiez la source de la page et recherchez la balise *canonical*.

<u>Résultats attendus</u> :

`<link rel="canonical" href="http://127.0.0.1/pub/category-01-new.html" />`

<u>Résultats réels</u> :

`<link rel="canonical" href="http://127.0.0.1/pub/category-01.html" />`

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
