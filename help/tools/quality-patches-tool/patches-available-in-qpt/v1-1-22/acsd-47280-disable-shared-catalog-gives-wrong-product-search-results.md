---
title: '[!DNL ACSD-47280] : la désactivation du catalogue partagé donne des résultats de recherche de produit incorrects'
description: Appliquez le correctif [!DNL ACSD-47280] pour corriger l’affichage des résultats de recherche corrects lorsque la fonctionnalité de catalogue partagé est désactivée.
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
source-wordcount: '305'
ht-degree: 0%
---
# [!DNL ACSD-47280] : la désactivation du catalogue partagé donne des résultats de recherche de produit incorrects

Le correctif [!DNL ACSD-47280] corrige l’affichage des résultats de recherche corrects lorsque la fonctionnalité [!DNL shared catalog] est désactivée. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.22 est installée. Le [!DNL patch ID] est [!DNL ACSD-47280]. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.6.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**
* Adobe Commerce (toutes les méthodes de déploiement) 2.4.5

**Compatible avec les versions d’Adobe Commerce :**
* Adobe Commerce (toutes les méthodes de déploiement) 2.4.0 - 2.4.5-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

La désactivation de [!DNL shared catalog] donne des résultats de recherche de produit incorrects.

<u>Conditions Préalables</u> :

* [!DNL B2B] modules installés

<u>Procédure à suivre</u> :

1. Créez un second site web.
1. Attribuez un produit au deuxième site web.
1. Vérifiez les produits sur le **deuxième site web** à l’aide de [!DNL GraphQL] :

   ```GraphQL
   {
     products(search: "bag", pageSize: 2) {
       total_count
       items {
         name
         sku
       }
       page_info {
         page_size
         current_page
       }
     }
   }
   ```

1. Activer **[!UICONTROL Shared Catalog]** sur la valeur [!DNL scope] par défaut.
1. La requête [!DNL GraphQL] n’affiche plus aucun produit pour le deuxième site web, ce qui est le résultat correct.
1. Accédez au [!DNL scope] du deuxième site web et désactivez **[!UICONTROL Company]**.

<u>Résultats attendus</u> :

La requête [!DNL GraphQL] doit toujours afficher les produits du deuxième site web.

<u>Résultats réels</u> :

La requête [!DNL GraphQL] n’affiche aucun produit pour le deuxième site web.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
