---
title: 'ACSD-52277 : redirection incorrecte de l’utilisateur administrateur lors de la sélection de la vue de magasin lors de la création d’une commande'
description: Appliquez le correctif ACSD-52277 pour résoudre le problème d’Adobe Commerce en raison duquel un utilisateur administrateur n’est pas correctement redirigé après avoir sélectionné la vue du magasin lors de la création d’une nouvelle commande dans Admin.
exl-id: 61ef59a9-7a31-441f-a763-2d8016498fa7
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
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
source-wordcount: '332'
ht-degree: 0%
---
# ACSD-52277 : redirection incorrecte de l’utilisateur administrateur lors de la sélection de la vue de magasin lors de la création d’une commande

Le correctif ACSD-52277 corrige le problème où un utilisateur administrateur n’est pas redirigé correctement après avoir sélectionné la vue de magasin lors de la création d’une nouvelle commande dans Admin. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.34 est installée. L’ID du correctif est ACSD-52277. Notez que le problème a été résolu dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4, 2.4.6

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.0 - 2.4.6-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Un utilisateur administrateur n’est pas correctement redirigé après avoir sélectionné la vue de magasin lors de la création d’une commande.

<u>Étapes à suivre</u>

1. Installez une instance propre.
1. Créez un produit.
1. Créez un site web supplémentaire, un magasin et deux vues de magasin.
1. Créez une commande auprès de l’administrateur en sélectionnant *vue de magasin 1*.

<u>Résultats attendus</u> :

L’utilisateur est redirigé vers la page de commande.

<u>Résultats réels</u> :

L’utilisateur n’est pas redirigé vers la page de commande après avoir sélectionné la vue du magasin.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
