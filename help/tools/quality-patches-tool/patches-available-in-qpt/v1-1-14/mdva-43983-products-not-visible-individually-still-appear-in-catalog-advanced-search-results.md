---
title: 'MDVA-43983 : les produits définis comme « Non visibles individuellement » apparaissent dans les résultats de recherche'
description: Le correctif MDVA-43983 résout le problème où les produits définis comme « Non visibles individuellement » apparaissent toujours dans les résultats de la recherche avancée du catalogue. Ce correctif est disponible lorsque l’[Outil de correctifs de la qualité (QPT)](https://experienceleague.adobe.com/fr/docs/commerce-operations/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches) 1.1.14 est installé. L’ID du correctif est MDVA-43983. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.5.
feature: Catalog Management, Products, Search
role: Admin
exl-id: d494d263-016b-43fd-aa87-0d74eadc4a6a
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
subfeature_v2:
  - id: a1d22079-48b9-5e69-9ee6-eb236068ef34
    internal-label: Search
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '457'
ht-degree: 0%
---
# MDVA-43983 : les produits définis comme « Non visibles individuellement » apparaissent dans les résultats de recherche

Le correctif MDVA-43983 résout le problème où les produits définis comme « Non visibles individuellement » apparaissent toujours dans les résultats de la recherche avancée du catalogue. Ce correctif est disponible lorsque l&#39;outil [Quality Patches Tool (QPT)](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.14 est installé. L’ID du correctif est MDVA-43983. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.5.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.3

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.2 - 2.4.4

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Les produits définis comme « Non visibles individuellement » apparaissent toujours dans les résultats de la recherche avancée du catalogue.

<u>Procédure à suivre</u> :

1. Créez un attribut avec **Type d’entrée de catalogue pour le propriétaire de la boutique** en tant que **Liste déroulante** ou **Échantillon visuel** (par exemple, Couleur).
1. Définissez **Utiliser dans la recherche** sur **Oui** et **Visible dans la recherche avancée** sur **Oui**.
1. Ajoutez des options d’attribut.
1. Créez des produits avec **Visibilité** comme **Non visible individuellement**.
1. Attribuez des options d’attribut de couleur.
1. Accédez à la page **Recherche avancée de catalogue** sur le storefront.
1. Select uniquement l’option Attribut de couleur du champ Attribut de couleur et laissez les autres champs vides ou inchangés.
1. Envoyez un formulaire de recherche avancée.
1. Observez les résultats de la recherche.

<u>Résultats attendus</u> :

Les produits définis comme « Non visibles individuellement » n’apparaissent pas dans les résultats de la recherche avancée du catalogue.

<u>Résultats réels</u> :

Les produits définis comme « Non visibles individuellement » apparaissent dans les résultats de la recherche avancée du catalogue.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur l’outil de correctifs de la qualité, voir :

* Publication de l’outil de correctifs de qualité [Un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant l&#39;outil de correctifs de qualité](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!DNL Quality Patches Tool].

Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
