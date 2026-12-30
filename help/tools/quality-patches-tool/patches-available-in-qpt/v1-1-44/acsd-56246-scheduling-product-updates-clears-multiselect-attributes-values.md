---
title: 'ACSD-56246 : planification des mises à jour de produits effacer les valeurs d’attribut multiselect'
description: Appliquez le correctif ACSD-56246 pour résoudre le problème d’Adobe Commerce où la planification des mises à jour de produits efface les valeurs d’attributs à sélection multiple.
feature: Products, Attributes, Staging
role: Admin, Developer
exl-id: 1751a03d-2610-423f-be2f-b9d060452904
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: 76cfaac4-e563-56dd-8938-708bf8b84956
    internal-label: Attributes
  - id: 0054e3a7-7067-583b-bfd2-ab39dada9ab5
    internal-label: Staging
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
source-wordcount: '373'
ht-degree: 6%
---
# ACSD-56246 : la planification des mises à jour de produits efface les valeurs d’attributs à sélection multiple

Le correctif ACSD-56246 corrige le problème où la planification des mises à jour de produits efface les valeurs d’attributs à sélection multiple. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.44 est installée. L’ID du correctif est ACSD-56246. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.6-p3

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.6 - 2.4.6-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Les mises à jour de produit planifiées effacent les valeurs d’attribut multiselect.

<u>Procédure à suivre</u> :

1. Installez Adobe Commerce.
1. Accédez à **[!UICONTROL Admin]** > **[!UICONTROL Stores]** > **[!UICONTROL Attributes]** > **[!UICONTROL Product]** et créez l’attribut suivant :

   * Libellé par défaut : Program
   * Type d’entrée de catalogue pour le propriétaire de la boutique : Select multiples
   * Gérer les options (valeurs de votre attribut) : Choix, Paysage de soleil, Safetyshield
   * Code d’attribut : customer_program
   * Portée : globale
   * Ajouter aux options de colonne : non
   * Utiliser dans les options de filtre : non
   * Propriétés du storefront
   * Position : *333*
   * Autoriser les balises HTML sur Storefront : non

1. Exécuter
   `bin/magento setup:perf:generate-fixtures setup/performance-toolkit/profiles/ce/small.xml`.
1. Exécuter
   `bin/magento setup:upgrade`.
1. Accédez à **[!UICONTROL Admin]** > Choisir un produit simple > Select tous les éléments dans l’attribut de programme > Cliquez sur **[!UICONTROL Save the product]**.
1. Planifiez une mise à jour pour ce produit dans la minute qui suit et exécutez la commande ci-dessous pour que l’évaluation de contenu fonctionne :
   `for i in {1..100}; do bin/magento cron:run; done`.

<u>Résultats attendus</u> :

L’attribut **[!UICONTROL program]** du produit ne doit pas être modifié.

<u>Résultats réels</u> :

L’attribut **[!UICONTROL program]** du produit est effacé.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
