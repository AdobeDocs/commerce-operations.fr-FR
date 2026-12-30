---
title: 'ACSD-54106 : Correction du tri des caractères accentués turcs dans la catégorie de produits'
description: Appliquez le correctif ACSD-54106 pour résoudre le problème d’Adobe Commerce en raison duquel le tri des produits de catégorie par nom pour les caractères accentués turcs est incorrect.
feature: Categories, Products, Search
role: Admin
exl-id: 45c8efbb-85d0-4d25-9d7e-9c41a97e80fa
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
subfeature_v2:
  - id: e91a50b1-0b31-436e-9033-00e4776e94cb
    internal-label: Categories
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
source-wordcount: '366'
ht-degree: 0%
---
# ACSD-54106 : Correction du tri des caractères accentués turcs dans la catégorie de produits

Le correctif ACSD-54106 corrige le problème en raison duquel le tri des produits de catégorie par nom pour les caractères accentués turcs est incorrect. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.39 est installée. L’ID du correctif est ACSD-54106. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4-p3

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.1 - 2.4.4-p5

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Le tri des produits dans les catégories par nom est incorrect pour les caractères accentués turcs.

<u>Procédure à suivre</u> :

1. Connectez-vous au panneau d’administration.
1. Créez des produits simples nommés comme suit et affectez-les à n’importe quelle catégorie :

* Nommer Un
* Nom Ç
* ID du nom
* Nom ‣
* Nom M
* Nom Ö
* Nom Ü
* Nom Y
* Nom Z

1. Accédez à la vitrine et à la catégorie contenant les produits.
1. Modifiez l’ordre de tri sur *[!UICONTROL By Name]*.

<u>Résultats attendus</u> :

Les produits sont correctement triés dans l’ordre suivant :

* Nommer Un
* Nom Ç
* ID du nom
* Nom ‣
* Nom M
* Nom Ö
* Nom Ü
* Nom Y
* Nom Z

<u>Résultats réels</u> :

Les produits ne sont pas triés correctement dans l’ordre suivant :

* Nommer Un
* ID du nom
* Nom M
* Nom Y
* Nom Z
* Nom Ç
* Nom Ö
* Nom Ü
* Nom ‣

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
