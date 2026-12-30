---
title: 'ACSD-65775 : valeurs « base_row_total » et « row_total » incorrectes dans les détails de commande de l’API REST pour plusieurs quantités'
description: Appliquez le correctif ACSD-65775 pour résoudre le problème d’Adobe Commerce où les détails de commande de l’API REST renvoient des valeurs « base_row_total » et « row_total » incorrectes lorsque plusieurs quantités du même article sont commandées.
feature: REST
role: Admin, Developer
type: Troubleshooting
exl-id: c2a8f4ef-3998-4e73-af9e-69b17a10d684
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
source-wordcount: '351'
ht-degree: 0%
---
# ACSD-65775 : valeurs `base_row_total` et `row_total` incorrectes dans les détails de commande de l’API REST pour plusieurs quantités

Le correctif ACSD-65775 corrige le problème où les détails de commande de l’API REST renvoient des valeurs `base_row_total` et `row_total` incorrectes lorsque plusieurs quantités du même élément sont commandées. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.66 est installée. L’ID du correctif est ACSD-65775. Notez que ce problème doit être résolu dans Adobe Commerce 2.4.9.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.8

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.8

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Les `base_row_total` et `row_total` dans la réponse de l’API REST des détails de la commande affichent le prix unitaire au lieu du prix total lorsque plusieurs quantités du même article sont commandées.

<u>Procédure à suivre</u> :

1. Créez deux produits simples : simple1 à 10 $ et simple2 à 15 $.
1. Créez un compte client.
1. Ajoutez simple1 au panier avec la quantité 2 et simple2 avec la quantité 3.
1. Passez la commande à l’aide du compte client.
1. Obtenez un jeton d’administration en envoyant une requête POST à `/rest/V1/integration/admin/token` avec la payload suivante :

   ```json
   {
     "username": "admin",
     "password": "password"
   }
   ```

1. Récupérez les détails de la commande à l’aide d’une requête GET sur `/rest/default/V1/orders/1`.

<u>Résultats attendus</u> :

`base_row_total` et `row_total` doivent refléter le prix total calculé en multipliant la quantité par le prix de l’article (par exemple, 2 × 10 $ = 20 $ pour simple1).

<u>Résultats réels</u> :

`base_row_total` et `row_total` renvoient uniquement le prix unitaire (par exemple, 10 $ pour simple1 au lieu de 20 $).

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
