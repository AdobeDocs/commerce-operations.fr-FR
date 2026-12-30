---
title: 'ACSD-50512 : erreur lors de la mise à jour de la date de début d’une mise à jour d’évaluation de produit téléchargeable'
description: Appliquez le correctif ACSD-51892 pour résoudre le problème de performances d’Adobe Commerce où l’erreur *Le lien téléchargeable n’est pas associé au produit.Vérifiez le lien et réessayez*. Cela se produit lors de la mise à jour de la date de début d’une mise à jour d’évaluation de produit téléchargeable.
feature: Products, Staging
role: Admin
exl-id: 9c3b4d45-c500-46a7-8679-a8aa9e0a66d6
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: 0054e3a7-7067-583b-bfd2-ab39dada9ab5
    internal-label: Staging
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '382'
ht-degree: 0%
---
# ACSD-50512 : erreur lors de la mise à jour de la date de début de la mise à jour intermédiaire du produit téléchargeable

Le correctif ACSD-50512 corrige le problème où l&#39;erreur *Le lien téléchargeable n&#39;est pas lié au produit. Vérifiez le lien et réessayez*, se produit lors de la mise à jour de la date de début d&#39;une mise à jour d&#39;évaluation de produit téléchargeable. Ce correctif est disponible lorsque la version [!DNL Quality Patches Tool (QPT)] 1.1.33 est installée. L’ID du correctif est ACSD-51502. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.5-p1

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.5 - 2.4.6-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

L&#39;erreur *Le lien téléchargeable n&#39;est pas lié au produit. Vérifiez le lien et réessayez*, se produit lors de la mise à jour de la date de début d&#39;une mise à jour d&#39;évaluation de produit téléchargeable.

<u>Procédure à suivre</u> :

1. Créez un produit téléchargeable, avec *liens de téléchargement* et *exemples de liens*.
1. Créez une mise à jour planifiée pour le même produit et enregistrez-le.
1. Modifiez la mise à jour planifiée préconfigurée (à partir de l’étape 2) et modifiez la date de début.
1. Enregistrez la mise à jour planifiée.

<u>Résultats attendus</u> :

Les modifications apportées à la mise à jour planifiée sont enregistrées avec succès.

<u>Résultats réels</u> :

Vous obtenez l&#39;erreur : *Le lien téléchargeable n&#39;est pas lié au produit. Vérifiez le lien et réessayez*.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
