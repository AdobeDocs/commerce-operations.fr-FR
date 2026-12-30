---
title: 'ACSD-51291 : l’administration restreinte peut ajouter des images/vidéos au produit affecté à plusieurs sites web'
description: Appliquez le correctif ACSD-51291 pour résoudre le problème d’Adobe Commerce où un administrateur restreint ayant accès à un site web peut ajouter des images/vidéos à un produit attribué à plusieurs sites web.
feature: Admin Workspace, Products, Page Content
role: Admin
exl-id: a4edd034-f718-4559-9993-11609f0d0efa
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: 17d326fa-534a-55a5-b46f-8ae1de1e2f75
    internal-label: Page Content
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
source-wordcount: '438'
ht-degree: 0%
---
# ACSD-51291 : l’administration restreinte peut ajouter des images/vidéos au produit affecté à plusieurs sites web

Le correctif ACSD-51291 corrige le problème où un administrateur restreint ayant accès à un site web peut ajouter des images/vidéos à un produit affecté à plusieurs sites web. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.32 est installée. L’ID du correctif est ACSD-51291. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.5-p2

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.4-p3, 2.4.5 - 2.4.5-p2

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Un administrateur restreint ayant accès à un site web peut ajouter des images/vidéos à un produit affecté à plusieurs sites web.

<u>Étapes à suivre</u>

1. Connectez-vous en tant qu’administrateur
1. Créez une deuxième vue de site web, de magasin et de magasin.
1. Créez un second rôle d’administrateur avec des ressources uniquement pour la seconde vue de site web, de magasin et de magasin.
1. Créez un second administrateur et affectez-le au nouveau rôle d’administrateur restreint.
1. Créez un produit et affectez-le à la fois au site web par défaut et au nouveau site web.
1. Déconnectez-vous du profil d’administration principal.
1. Connectez-vous en tant que nouvel administrateur restreint.
1. Modifiez le produit créé, qui a été affecté aux deux sites web.
1. Ouvrez l’onglet **[!UICONTROL Images and Videos]**.

<u>Résultats attendus</u> :

* Le message suivant s’affiche :

  *L&#39;administrateur restreint est autorisé à effectuer des actions avec des images ou des vidéos, uniquement lorsque l&#39;administrateur dispose de droits sur tous les sites Web auxquels le produit est affecté.*

* Le bouton **[!UICONTROL Add Video]** n&#39;est pas actif.

<u>Résultats réels</u> :

L’administrateur restreint peut ajouter des images et des vidéos même lorsque le produit est affecté à un site web auquel il n’a pas accès.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
