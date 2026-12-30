---
title: 'ACSD-58790 : corrige la fonctionnalité de pincement pour zoomer sur les images de la page des détails du produit en mode mobile sur [!DNL Chrome]'
description: ACSD-58790 corrige le problème d’Adobe Commerce en raison duquel l’image en mode mobile sur [!DNL Chrome] n’a pas effectué le zoom avant prévu sur l’image.
feature: Storefront
role: Admin, Developer
exl-id: 46b324bf-c2a0-4086-87ee-96e8c4883494
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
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
source-wordcount: '357'
ht-degree: 0%
---
# ACSD-58790 : corrige la fonctionnalité de pincement pour zoomer sur les images de la page des détails du produit en mode mobile sur [!DNL Chrome]

Le correctif ACSD-58790 corrige le problème d’Adobe Commerce en raison duquel l’image dans la vue mobile sur [!DNL Chrome] n’a pas effectué le zoom avant prévu sur l’image. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.50 est installée. L’ID du correctif est ACSD-58790. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.8.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.6-p1

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.6-p7

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Correction de la fonctionnalité de pincement pour zoomer sur les images de la page des détails du produit dans la vue mobile sur [!DNL Chrome].

<u>Procédure à suivre</u> :

1. Créez un produit avec une image.
1. Ouvrez le produit à partir d&#39;un navigateur [!DNL Chrome].
1. Cliquez sur l’image et vérifiez que l’image effectue un zoom sur un double-clic.
1. Basculez vers la vue mobile à l’aide des outils de développement [!DNL Chrome].
1. Cliquez sur l’image.
1. Appuyez deux fois.

<u>Résultats attendus</u> :

Lorsque vous double-cliquez dessus, l’image effectue un zoom avant.

<u>Résultats réels</u> :

L’image n’effectue pas de zoom avant lorsque vous double-cliquez dessus. Ce problème est spécifique à [!DNL Chrome] en mode mobile, car la fonctionnalité de zoom fonctionne comme prévu dans [!DNL Firefox].

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
