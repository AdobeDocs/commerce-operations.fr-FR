---
title: 'MDVA-40619 : les modifications de hiérarchie rompent la modification intégrée de la page CMS et génèrent une erreur 500.'
description: Le correctif MDVA-40619 résout le problème où les modifications de la hiérarchie de page CMS rompent la modification de la page CMS en ligne et génèrent une « erreur 500 ». Ce correctif est disponible lorsque l’outil [Outil de correctifs de la qualité (QPT)](https://experienceleague.adobe.com/en/docs/commerce-operations/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches) 1.1.5 est installé. L’ID du correctif est MDVA-40619. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.4.
feature: CMS
role: Admin
exl-id: 148cb0a5-5a6c-4cfa-bf95-4bafc57beec6
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ddbd0f6e-b569-5a04-8a70-55058777c373
    internal-label: CMS
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '409'
ht-degree: 0%
---
# MDVA-40619 : les modifications de hiérarchie rompent la modification intégrée de la page CMS et génèrent une erreur 500.

Le correctif MDVA-40619 résout le problème où les modifications de la hiérarchie de page CMS rompent la modification de la page CMS en ligne et génèrent une « erreur 500 ». Ce correctif est disponible lorsque l&#39;outil [Quality Patches Tool (QPT)](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.5 est installé. L’ID du correctif est MDVA-40619. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.4.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.3

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.3.0 - 2.4.3-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Les modifications de la hiérarchie des pages de CMS interrompent la modification de la page de CMS sur la ligne et génèrent une « erreur 500 ».

<u>Procédure à suivre</u> :

1. Accédez au Panneau d’administration > **Contenu** > **Hiérarchie**.
1. Select « Affichage du magasin par défaut ».
1. Décochez la case « Utiliser la hiérarchie de nœuds parents ».
1. Page Select manuellement et cliquez sur **Enregistrer**.
1. Accédez ensuite à **Contenu** > **Pages**.
1. Essayez de modifier n’importe quelle page CMS de la grille.
1. Cliquez Sur **Enregistrer**.

<u>Résultats attendus</u> :

La page a été enregistrée.

<u>Résultats réels</u> :

Vous obtenez l’erreur suivante :

*Un problème technique du serveur a provoqué une erreur. Réessayez pour continuer ce que vous étiez en train de faire. Si le problème persiste, réessayez plus tard.*

`Error: Call to a member function getData() on null in /magento2ee/app/code/Magento/VersionsCms/Controller/Adminhtml/Cms/Page/InlineEdit/Plugin.php:62`

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur l’outil de correctifs de la qualité, voir :

* Publication de l’outil de correctifs de qualité [Un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant l&#39;outil de correctifs de qualité](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!DNL Quality Patches Tool].

Pour plus d&#39;informations sur les autres correctifs disponibles dans QPT, reportez-vous à la section [Correctifs disponibles dans QPT](https://support.magento.com/hc/en-us/sections/360010506631-Patches-available-in-MQP-tool-).
