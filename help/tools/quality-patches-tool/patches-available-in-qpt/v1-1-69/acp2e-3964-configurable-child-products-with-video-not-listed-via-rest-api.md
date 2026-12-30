---
title: 'ACP2E-3964 : produits enfants configurables avec vidéo non répertoriés via l’API REST'
description: Appliquez le correctif ACP2E-3964 pour résoudre le problème Adobe Commerce en raison duquel les produits enfants de produits configurables avec une vidéo dans le [!UICONTROL Media Gallery] ne sont pas répertoriés via l’API REST.
feature: Products, Media, REST, Catalog Management
role: Admin, Developer
type: Troubleshooting
exl-id: 61c5b97c-79aa-4ee7-96b3-70924d2c85a0
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: 4ca54350-01cb-5b22-8966-5f2873dc6d90
    internal-label: Media
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: c4f010fa-1478-4300-a88d-706fbc036a7a
    internal-label: APIs and SDKs
subfeature_v2:
  - id: e0ca0e7a-9738-48d1-b98b-615468ab4aaf
    internal-label: REST API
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
source-wordcount: '312'
ht-degree: 0%
---
# ACP2E-3964 : produits enfants configurables avec vidéo non répertoriés via l’API REST

Le correctif ACP2E-3964 corrige le problème où les produits enfants de produits configurables avec une vidéo dans le **[!UICONTROL Media Gallery]** ne sont pas répertoriés via l’API REST. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.69 est installée. L’ID du correctif est ACP2E-3964. Notez que ce problème doit être résolu dans Adobe Commerce 2.4.9.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.7-p3

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.7 - 2.4.7-p6

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Les produits enfants de produits configurables avec une vidéo dans le **[!UICONTROL Media Gallery]** ne peuvent pas être répertoriés via l’API REST, ce qui entraîne une réponse d’erreur.

<u>Procédure à suivre</u> :

1. Créez un produit configurable et ajoutez un seul produit enfant.
1. Modifiez le produit enfant et ajoutez une vidéo sous **[!UICONTROL Images and Videos]** (par exemple, [https://vimeo.com/1084537](https://vimeo.com/1084537)).
1. Enregistrez le produit enfant.
1. Envoyez une requête GET au point d’entrée de l’API REST : `rest/v1/configurable-products/%sku%/children` à l’aide d’un jeton porteur administrateur.

<u>Résultats attendus</u> :

L’API REST doit renvoyer les données de produit enfant sans erreur, y compris les informations vidéo dans le **[!UICONTROL Media Gallery]**.

<u>Résultats réels</u> :

L’API REST renvoie une erreur :

```text
Error: Call to a member function getVideoProvider() on null in vendor/magento/module-product-video/Model/Product/Attribute/Media/ExternalVideoEntryConverter.php:87
```

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
