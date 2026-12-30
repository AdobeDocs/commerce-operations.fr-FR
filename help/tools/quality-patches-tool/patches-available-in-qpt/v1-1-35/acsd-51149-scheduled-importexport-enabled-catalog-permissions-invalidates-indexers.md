---
title: 'ACSD-51149 : le [!UICONTROL ImportExport] planifié avec activé [!UICONTROL Catalog Permissions] invalide les indexeurs'
description: Appliquez le correctif ACSD-51149 pour résoudre le problème de performances d’Adobe Commerce où le [!UICONTROL ImportExport] planifié avec activé [!UICONTROL Catalog Permissions] invalide les indexeurs.
feature: Cache, Data Import/Export
role: Admin
exl-id: eafc69ab-ec81-4192-85f8-a235f0a131a9
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 601e4abe-d9bf-58de-a779-32ed6794dcbe
    internal-label: Data Import/Export
  - id: e7dae43f-215c-4cdf-90d3-c5a461a6e669
    internal-label: Admin tools and workspace
subfeature_v2:
  - id: b673188e-f9fa-492a-b470-c8f949bf7827
    internal-label: Cache
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '305'
ht-degree: 0%
---
# ACSD-51149 : le [!UICONTROL ImportExport] planifié avec activé [!UICONTROL Catalog Permissions] invalide les indexeurs

Le correctif ACSD-51149 corrige le problème en raison duquel le [!UICONTROL ImportExport] planifié avec activé [!UICONTROL Catalog Permissions] invalide les indexeurs. Ce correctif est disponible lorsque la version [!DNL Quality Patches Tool (QPT)] 1.1.35 est installée. L’ID du correctif est ACSD-51149. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.5

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.3.7 - 2.4.6-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Le [!UICONTROL ImportExport] planifié avec [!UICONTROL Catalog Permissions] activé invalide les indexeurs.

<u>Procédure à suivre</u> :

1. Activer *[!UICONTROL Catalog Permissions]*.
1. Définissez tous les indexeurs sur *[!UICONTROL Update by Schedule]*.
1. Créez un produit simple.
1. Exportez ce produit via **[!UICONTROL System]** > **[!UICONTROL Data Transfer]** > **[!UICONTROL Export]**.
1. Téléchargez le fichier CSV exporté et placez-le dans `<AC root folder>/var/import`.
1. Créez une importation de produit planifiée avec le fichier CSV téléchargé.
1. Exécutez la réindexation complète.
1. Vérifiez le statut des indexeurs. Tous les indexeurs doivent avoir le statut *[!UICONTROL Ready]*.
1. Exécutez l’import planifié créé à partir de la grille.
1. Vérifiez à nouveau le statut des indexeurs.

<u>Résultats attendus</u> :

Tous les indexeurs ont le statut *[!UICONTROL Ready]*.

<u>Résultats réels</u> :

Certains indexeurs ont le statut *[!UICONTROL Reindex Required]*.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
