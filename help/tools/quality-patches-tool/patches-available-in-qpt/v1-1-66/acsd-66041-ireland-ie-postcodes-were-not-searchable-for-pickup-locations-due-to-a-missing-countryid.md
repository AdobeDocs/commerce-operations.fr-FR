---
title: 'ACSD-66041 : code postal de l''Irlande (IE) impossible à rechercher pour les lieux de retrait en raison de l''absence de CountryID'
description: Appliquez le correctif ACSD-66041 pour résoudre le problème Adobe Commerce en raison duquel les codes postaux Irlande (IE) ne pouvaient pas être recherchés dans les lieux de retrait en raison d’un ID de pays manquant.
feature: Shipping/Delivery, Shopping Cart
role: Admin, Developer
type: Troubleshooting
exl-id: 4c33da14-38b2-4a3c-a680-849b62dfb896
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 04d3134c-2afb-5bd7-ac14-e19fa935e848
    internal-label: Shipping/Delivery
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-18
source-git-commit: ac422b32b3f7ae6980aef7a4f9f136ef23018701
workflow-type: tm+mt
source-wordcount: '260'
ht-degree: 0%
---
# ACSD-66041 : code postal de l&#39;Irlande (IE) impossible à rechercher pour les emplacements de retrait en raison de l&#39;absence de `CountryID`

Le correctif ACSD-66041 corrige le problème en raison duquel les codes postaux Irlande (IE) ne peuvent pas être recherchés pour les emplacements de retrait en raison d&#39;un `CountryID` manquant. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.66 est installée. L’ID du correctif est ACSD-66041. Notez que ce problème doit être résolu dans Adobe Commerce 2.4.9.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.7-p5

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.8

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Les codes postaux Irlande (IE) ne peuvent pas être recherchés pour les emplacements de retrait en raison d&#39;un `CountryID` manquant.

<u>Procédure à suivre</u> :

1. Exécutez la requête GraphQL suivante :

   ```graphql
   query getStoresTestError($term: String!, $radius: Int!) {
       pickupLocations(
           sort: { distance: ASC }
           area: { radius: $radius, search_term: $term }
       ) {
           items {
                   pickup_location_code
                   name
                   description
           latitude
           longitude
           country_id
           region
           city
           street
           postcode
           phone
           }
       }
   }
   ```

1. Utilisez les variables suivantes :

   ```json
   {
       "radius": 81,
       "term": "dublin:IE"
   }
   ```

<u>Résultats attendus</u> :

Les codes postaux de l&#39;Irlande sont disponibles pour rechercher les lieux de retrait.

<u>Résultats réels</u> :

* Une *erreur de serveur interne* est renvoyée.
* `var/log/exception.log` contient l&#39;erreur suivante :

  ```yaml
  report.ERROR: Provided countryId does not exist.  {"exception":"[object] (GraphQL\\Error\\Error(code: 0): Provided countryId does not exist.
  ```

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
