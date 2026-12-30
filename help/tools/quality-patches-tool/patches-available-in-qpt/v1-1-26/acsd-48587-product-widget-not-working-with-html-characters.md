---
title: 'ACSD-48587 : le widget de produit ne fonctionne pas avec les SKU contenant des caractères HTML'
description: Appliquez le correctif ACSD-48587 pour résoudre le problème d’Adobe Commerce en raison duquel les caractères spéciaux HTML dans les règles de correspondance du widget de produits les empêchent d’afficher les produits correspondants.
feature: Admin Workspace, CMS, Orders, Products
role: Admin
exl-id: c3e31835-03be-46b4-a080-09edf55b5b4e
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ddbd0f6e-b569-5a04-8a70-55058777c373
    internal-label: CMS
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: e7dae43f-215c-4cdf-90d3-c5a461a6e669
    internal-label: Admin tools and workspace
subfeature_v2:
  - id: bb2df8be-afdd-4818-b6b5-95ca1dd3bc3a
    internal-label: Admin workspace
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '357'
ht-degree: 0%
---
# ACSD-48587 : le widget de produit ne fonctionne pas avec les SKU contenant des caractères HTML

Le correctif ACSD-48587 corrige le problème en raison duquel les caractères spéciaux HTML dans les règles de correspondance du widget de produits les empêchent d’afficher les produits correspondants. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.26 est installée. L’ID du correctif est ACSD-48587. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.3.7 - 2.4.6

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Le widget de produit ne fonctionne pas avec les SKU contenant les symboles *« &amp;«*.

<u>Procédure à suivre</u> :

1. Créez un produit contenant *« &amp;«* dans le SKU (par exemple, s000&amp;01).
1. Modifiez le contenu d’une page CMS sur le *Page Builder*.
1. Ajoutez un widget de produits.
1. Modifier le widget et définir **[!UICONTROL Select Products by]** = **[!UICONTROL SKU]**.
1. Saisissez le SKU qui contient *»&amp; »* dans le champ SKU du produit .
1. Enregistrez le contenu et la page CMS.
1. Vérifiez le contenu de la *page CMS* pour l’*aperçu de Page Builder* et le storefront du produit.

<u>Résultats attendus</u> :

Le produit avec *« &amp;«* dans le SKU s’affiche dans l’aperçu de Page Builder et sur le storefront.

<u>Résultats réels</u> :

Le produit avec *« &amp;«* dans le SKU n’est pas affiché dans l’aperçu de Page Builder.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
