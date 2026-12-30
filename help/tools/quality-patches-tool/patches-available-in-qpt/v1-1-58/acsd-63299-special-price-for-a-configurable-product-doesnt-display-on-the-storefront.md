---
title: 'ACSD-63299 : Le prix spécial d''un produit configurable ne s''affiche pas sur le storefront'
description: Appliquez le correctif ACSD-63299 pour résoudre le problème d’Adobe Commerce où l’attribut de prix spécial n’affecte plus l’affichage des prix spéciaux pour les produits configurables.
feature: Catalog Management
Role: Admin, Developer
exl-id: cd1775c5-783e-4ed5-a148-1dae0b7542f8
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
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
source-wordcount: '362'
ht-degree: 0%
---
# ACSD-63299 : Le prix spécial d&#39;un produit configurable ne s&#39;affiche pas sur le storefront

Le correctif ACSD-63299 corrige le problème où l&#39;attribut de prix spécial n&#39;affecte plus l&#39;affichage des prix spéciaux pour les produits configurables. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.58 est installée. L’ID du correctif est ACSD-63299. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.8.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.5-p8

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Dans [!DNL Adobe Commerce], la modification de la valeur *Utilisée dans la liste de produits* pour l&#39;attribut de prix spécial n&#39;affecte plus l&#39;affichage des prix spéciaux pour les produits configurables.

<u>Procédure à suivre</u> :

1. Accédez à **[!UICONTROL Stores]** > *[!UICONTROL Attributes]* > **[!UICONTROL Products]**.
1. Recherchez l’attribut ***[!UICONTROL special_price]*** et accédez à **[!UICONTROL Storefront Properties]**.
1. Remplacez ***[!UICONTROL Used in Product Listing]*** par ***[!UICONTROL No]***.
1. Créez un produit configurable avec un enfant :
   * Nom et SKU : test
   * Prix : 159 $
   * Option de génération en fonction de la couleur. Ajoutez une nouvelle couleur : Bleu
   * Enregistrer
1. Ouvrez le produit enfant et procédez comme suit :
   * Définir un prix spécial de 99,90 $ dans **[!UICONTROL Advanced Pricing]**
   * Remplacez [!UICONTROL Visibility] par **[!UICONTROL Catalog, Search]**.
1. Ouvrez la page produit simple et confirmez que le prix spécial est visible.
1. Ouvrez la page de produit configurable.
1. Select le produit bleu.

<u>Résultats attendus</u> :

Le prix spécial est visible de la même manière qu&#39;il l&#39;est pour le produit simple.

<u>Résultats réels</u> :

1. Le prix complet s’affiche lorsqu’un produit configurable est sélectionné.
1. Il existe une incohérence entre les sections *Aussi bas que...* (99,90 $) et le prix réel (99,90 $ + 59,10 $ = 159,00 $).

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
