---
title: 'ACSD-63323 : résout la fonctionnalité [!UICONTROL Select All] et améliore la pagination et le nombre d’enregistrements dans la fenêtre contextuelle de la catégorie de produits'
description: Appliquez le correctif ACSD-63323 pour résoudre le problème d’Adobe Commerce en raison duquel l’option [!UICONTROL Select All] ne fonctionne pas lors de l’ajout de produits à une catégorie. En outre, cela garantit que la pagination et le libellé du nombre d’enregistrements fonctionnent correctement lors de l’ajout de produits à une catégorie via la grille contextuelle.
feature: Products
role: Admin, Developer
exl-id: 96e318fd-f1dd-4b15-b171-78ae1c8e4e0d
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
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
source-wordcount: '348'
ht-degree: 0%
---
# ACSD-63323 : résout la fonctionnalité [!UICONTROL Select All] et améliore la pagination et le nombre d’enregistrements dans la fenêtre contextuelle de la catégorie de produits

Le correctif ACSD-63323 corrige le problème en raison duquel l’option **[!UICONTROL Select All]** ne fonctionne pas lors de l’ajout de produits à une catégorie. En outre, cela garantit que la pagination et le libellé du nombre d’enregistrements fonctionnent correctement lors de l’ajout de produits à une catégorie via la grille contextuelle. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.60 est installée. L’ID du correctif est ACSD-63323. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.8.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**
* Adobe Commerce (toutes les méthodes de déploiement) 2.4.7-p2

**Compatible avec les versions d’Adobe Commerce :**
* Adobe Commerce (toutes les méthodes de déploiement) 2.4.7 - 2.4.7-p4

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Correction du problème en raison duquel l’option **[!UICONTROL Select All]** ne fonctionne pas dans Admin > **[!UICONTROL Categories]** > choisir une catégorie > **[!UICONTROL Products in Category]** > **[!UICONTROL Add Products]**. Elle permet également à la pagination et au libellé du nombre d’enregistrements de fonctionner correctement lors de l’ajout de produits à une catégorie via la grille contextuelle.


<u>Procédure à suivre</u> :

1. Générez *1200* produits à l’aide de la commande :

   ```shell
   bin/magento setup:perf:generate-fixtures ./setup/performance-toolkit/profiles/ce/small.xml
   ```

1. Ouvrez **[!UICONTROL Catalog]** > **[!UICONTROL Products]** et affichez le nombre de produits : *1200* enregistrements trouvés.
1. Ouvrez une catégorie par défaut > **[!UICONTROL Products in Category]** > **[!UICONTROL Add Products]**.
1. Cliquez sur **[!UICONTROL Assign]** > **[!UICONTROL Select All]**.
1. Remplacez le nombre de produits sur la page par la valeur = *5*.


**Résultats attendus** :

*Le message doit être : 1 200 enregistrements trouvés (1 200 sélectionnés)*

**Résultats réels** :

* La pagination ne fonctionne pas.
* Le message affiché est incorrect : *5* enregistrements trouvés (*20* sélectionnés)

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .


## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
