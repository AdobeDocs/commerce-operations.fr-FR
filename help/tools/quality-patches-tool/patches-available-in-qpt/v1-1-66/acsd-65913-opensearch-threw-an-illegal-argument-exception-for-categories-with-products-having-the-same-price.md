---
title: 'ACSD-65913 : [!DNL OpenSearch] renvoie une exception legal_argument_exception pour les catégories dont les produits ont le même prix'
description: Appliquez le correctif ACSD-65913 pour résoudre le problème d'Adobe Commerce où [!DNL Opensearch] lance une exception d'argument_illégal (« le paramètre [from] ne peut pas être négatif ») sur les catégories contenant tous les produits au même prix.
feature: Search
role: Admin, Developer
type: Troubleshooting
exl-id: 984db32e-1a0d-4e0a-a83b-7fe909226ed3
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
subfeature_v2:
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
source-wordcount: '384'
ht-degree: 0%
---
# ACSD-65913 : [!DNL OpenSearch] lance un `illegal_argument_exception` pour les catégories dont les produits ont le même prix

Le correctif ACSD-65913 corrige le problème où [!DNL OpenSearch] lançait un `illegal_argument_exception` pour les catégories dont les produits avaient le même prix. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.66 est installée. L’ID du correctif est ACSD-65913. Notez que ce problème doit être résolu dans Adobe Commerce 2.4.9.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.7-p5

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.7 - 2.4.8

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

[!DNL OpenSearch] renvoie un paramètre `illegal_argument_exception` (*[from] ne peut pas être négatif*) lors du chargement de catégories dans lesquelles tous les produits partagent le même prix.

<u>Procédure à suivre</u> :

1. Installez [!DNL OpenSearch] version 2.19.1 et définissez-la comme moteur de recherche par défaut.
1. Configurez l’attribut de produit **[!UICONTROL Price]** pour qu’il soit visible dans la navigation superposée :
   1. **[!UICONTROL Visible in Advanced Search]** : *Oui*
   1. **[!UICONTROL Comparable on Storefront]** : *Oui*
   1. **[!UICONTROL Use in Layered Navigation]** : *Filtrable (avec résultats)*
1. Accédez à **[!UICONTROL Stores]** > **[!UICONTROL Configuration]** > **[!UICONTROL Catalog]** > **[!UICONTROL Catalog]** > **[!UICONTROL Layered Navigation]**. Définir **[!UICONTROL Price Navigation Step Calculation]** sur *Automatique (égaliser le nombre de produits)*.
1. Créez une catégorie avec six produits ayant tous le même prix :
   1. SKU : product_super_0-1-1-1, Prix : 150 $
   1. SKU : product_super_0-1-1, Prix : 48 $
   1. SKU : product_super_0-1, Prix : 48 $
   1. SKU : product_super_0, Prix : 48 $
   1. SKU : product_super_0-1-1-1-1-1-1-1-1-1-1-1-1-1-1-1, Prix : 48 $
   1. SKU : product_super_0-1-1-1-1-1-1-1-1-1-1-1, Prix : 48 $
1. Exécutez la commande suivante :
   `bin/magento indexer:reindex`
1. Ouvrez la page de catégorie. Une erreur s’affiche :
   Le paramètre *[from] ne peut pas être négatif, trouvé [-1]*

<u>Résultats attendus</u> :

[!DNL OpenSearch] ne doit pas lancer de `illegal_argument_exception` lorsque tous les produits d’une catégorie ont le même prix.

<u>Résultats réels</u> :

* [!DNL OpenSearch] renvoie un `illegal_argument_exception` avec le message :
  Le paramètre *[from] ne peut pas être négatif, trouvé [-1]*

* Le fichier `var/log/exception.log` contient :

  ```text
  [2025-05-14T22:39:33.595272+00:00] report.CRITICAL: [!DNL OpenSearch]\Common\Exceptions\BadRequest400Exception: {"error":{"root_cause":[{"type":"illegal_argument_exception","reason":"[from] parameter cannot be negative, found [-1]"}],"type":"illegal_argument_exception","reason":"[from] parameter cannot be negative, found [-1]"},"status":400}
  ```

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
