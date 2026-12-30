---
title: 'ACSD-63329 : les attributs Date et Heure ne sont pas définis lors de la création de produits avec l’API REST'
description: Appliquez le correctif ACSD-63329 pour résoudre le problème Adobe Commerce où les valeurs par défaut ne sont pas définies pour les champs de date et d’heure lors de la création de produits avec l’API REST.
feature: REST
Role: Admin, Developers
exl-id: d8e7917b-07a5-465b-944b-fd6168dea63c
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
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
source-wordcount: '334'
ht-degree: 0%
---
# ACSD-63329 : les valeurs par défaut des champs date et heure ne sont pas définies lors de la création de produits avec l’API REST

Le correctif ACSD-63329 corrige le problème où les valeurs par défaut n’étaient pas définies pour les champs de date et d’heure lors de la création d’un nouveau produit à l’aide de l’API REST : `/rest/default/V1/products`. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.58 est installée. L’ID du correctif est ACSD-63329. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.8.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.6

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Les valeurs par défaut ne sont pas définies pour les champs date et heure lors de la création de produits avec l’API REST : `/rest/default/V1/products`

<u>Procédure à suivre</u> :

1. Créez un attribut **[!UICONTROL Product]**, définissez sa valeur par défaut sur `12/31/2020` et définissez **[!UICONTROL Catalog Input Type for Store Owner]** sur ***[!UICONTROL Date]*** ou ***[!UICONTROL Date and Time]***.
1. Créez un autre attribut de type texte et définissez la valeur par défaut sur ***valeur de test***.
1. Créez un produit à l’aide d’une requête POST d’API REST à `/rest/all/V1/products/`.

   ```json
       {
           "product": {
               "sku": "testsku2",
               "name": "Test Api Product 2",
               "attribute_set_id": 4,
               "price": 100,
               "status": 1,
               "visibility": 4,
               "type_id": "simple",
               "weight": 20,
               "extension_attributes": {
                   "website_ids": [
                       1
                   ]
               }
           }
       }
   ```

1. Vérifiez les valeurs enregistrées pour les attributs mentionnés ci-dessus.

<u>Résultats attendus</u> :

La valeur par défaut doit être enregistrée dans les attributs de type **[!UICONTROL Date/Datetime]** lors de la création d’un produit à l’aide de l’API.

<u>Résultats réels</u> :

La valeur par défaut est enregistrée pour l’attribut **[!UICONTROL Text]**, mais pas pour l’attribut **[!UICONTROL Date type]**. La valeur de l&#39;attribut **[!UICONTROL Date]** est vide.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
