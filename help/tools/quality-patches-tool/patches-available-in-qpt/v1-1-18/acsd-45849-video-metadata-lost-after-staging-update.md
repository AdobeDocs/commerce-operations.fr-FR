---
title: 'ACSD-45849 : les métadonnées vidéo sont perdues après la mise à jour de l’évaluation'
description: Le correctif ACSD-45849 corrige le problème de perte des métadonnées vidéo après l’application d’une mise à jour d’évaluation. Ce correctif est disponible lorsque l’outil [Outil de correctifs de la qualité (QPT)](https://experienceleague.adobe.com/fr/docs/commerce-operations/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches) 1.1.18 est installé. L’ID du correctif est ACSD-45849. Notez que le problème a été résolu dans Adobe Commerce 2.4.4.
feature: Staging, Page Content
role: Admin
exl-id: cbab0120-585a-47ef-8ed9-abb2da1ec3d6
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 0054e3a7-7067-583b-bfd2-ab39dada9ab5
    internal-label: Staging
  - id: 17d326fa-534a-55a5-b46f-8ae1de1e2f75
    internal-label: Page Content
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '391'
ht-degree: 0%
---
# ACSD-45849 : les métadonnées vidéo sont perdues après la mise à jour de l’évaluation

Le correctif ACSD-45849 corrige le problème de perte des métadonnées vidéo après l’application d’une mise à jour d’évaluation. Ce correctif est disponible lorsque l&#39;outil [Quality Patches Tool (QPT)](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.18 est installé. L’ID du correctif est ACSD-45849. Notez que le problème a été résolu dans Adobe Commerce 2.4.4.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.3-p2

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.3 - 2.4.3-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Les métadonnées vidéo sont perdues après l’application d’une mise à jour d’évaluation.

<u>Procédure à suivre</u> :

1. Configurez la clé API YouTube dans **Admin** > **Magasins** > **Configuration** > **Catalogue** > **Vidéo du produit**.
1. Création d’un produit avec une vidéo YouTube. Notez que l’URL, le titre et la description sont remplis.
1. Créez une mise à jour planifiée pour le produit avec des paramètres sans modifier la section *Images et vidéo*.
1. Cliquez sur **Afficher/Modifier** dans les modifications planifiées.
1. Accédez à **Images et vidéos** et cliquez sur la vidéo.

<u>Résultats attendus</u> :

L’URL, le titre et la description contiennent les données appropriées.

<u>Résultats réels</u> :

Les champs URL, titre et description sont vides.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur l’outil de correctifs de la qualité, voir :

* Publication de l’outil de correctifs de qualité [Un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant l&#39;outil de correctifs de qualité](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!DNL Quality Patches Tool].

Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
