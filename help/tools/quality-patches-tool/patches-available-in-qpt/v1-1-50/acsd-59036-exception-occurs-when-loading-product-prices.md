---
title: 'ACSD-59036 : une exception se produit lors du chargement des prix de produit avec des limites inférieure et supérieure définies sur 0 $'
description: Appliquez le correctif ACSD-59036 pour résoudre le problème d’Adobe Commerce où une exception se produit lors du chargement des prix des produits avec des limites inférieure et supérieure définies sur *$0*.
feature: Categories, Products, Storefront, Search
role: Admin, Developer
exl-id: a7d05108-0b03-4eb4-84ab-0dc5601530cb
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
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
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '406'
ht-degree: 0%
---
# ACSD-59036 : une exception se produit lors du chargement des prix de produit avec des limites inférieure et supérieure définies sur *$0*

Le correctif ACSD-59036 corrige le problème où une exception se produit lors du chargement des prix de produits avec des limites inférieure et supérieure définies sur *$0*. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.50 est installée. L’ID du correctif est ACSD-59036. Notez que ce problème doit être résolu dans Adobe Commerce 2.4.8.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

Adobe Commerce (toutes les méthodes de déploiement) 2.4.7

**Compatible avec les versions d’Adobe Commerce :**

Adobe Commerce (toutes les méthodes de déploiement) 2.4.7 - 2.4.7-p2

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Une exception se produit lors du chargement des prix de produit avec des limites inférieure et supérieure définies sur *$0*.

Le problème se produit car l’algorithme ne tient pas compte des valeurs NULL lors du chargement de la requête avec des plages de prix. Pour corriger ce problème, nous pouvons vérifier si les plages inférieure et supérieure sont NULL et, si elles le sont, attribuer une valeur de *0* pour les deux limites. Cela permet d’éviter la génération d’erreurs.

<u>Procédure à suivre</u> :

1. Créez *13* produits simples.
1. Affectez tous les *13* produits à une catégorie.
1. Définissez le prix d’un produit sur *$1322.94*.
1. Définissez le prix de tous les autres produits sur *$0*.
1. Configurez [!DNL OpenSearch] comme moteur de recherche.
1. Accédez à **[!UICONTROL Stores]** > **[!UICONTROL Configuration]** > **[!UICONTROL Catalog]** > **[!UICONTROL Storefront]** et définissez le nombre **[!UICONTROL PLP]** sur *16*.
1. Définir **[!UICONTROL Price Navigation Step Calculation]** sur *Automatique (égaliser le nombre de produits)*.
1. Exécutez la réindexation complète.
1. Ouvrez la page *[!UICONTROL Category]*.

<u>Résultats attendus</u> :

La page *[!UICONTROL Category]* affiche tous les produits.

<u>Résultats réels</u> :

Une erreur se produit :

```JSON
report.CRITICAL: OpenSearch\Common\Exceptions\BadRequest400Exception: {"error":{"root_cause":[{"type":"x_content_parse_exception","reason":"[1:193] [bool] failed to parse field [must]"}],"type":"x_content_parse_exception","reason":"[1:193] [bool] failed to parse field [filter]","caused_by":{"type":"x_content_parse_exception","reason":"[1:193] [bool] failed to parse field [must]","caused_by":{"type":"illegal_argument_exception","reason":"field name is null or empty"}}},"status":400} in /vendor/opensearch-project/opensearch-php/src/OpenSearch/Connections/Connection.php:664
```

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
