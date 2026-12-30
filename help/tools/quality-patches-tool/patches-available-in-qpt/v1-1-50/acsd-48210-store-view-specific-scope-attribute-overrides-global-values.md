---
title: 'ACSD-48210 : l’attribut d’étendue spécifique à la vue de magasin remplace les valeurs globales'
description: Appliquez le correctif ACSD-48210 pour résoudre le problème Adobe Commerce de mise à jour d’un attribut *[!UICONTROL Website Scope]* dans une vue de magasin spécifique qui remplace les valeurs d’attribut dans la portée globale.
feature: Products, Attributes
role: Admin, Developer
exl-id: 944089c6-2f05-4c51-86ea-ede124bff80b
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: 76cfaac4-e563-56dd-8938-708bf8b84956
    internal-label: Attributes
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
source-wordcount: '374'
ht-degree: 0%
---
# ACSD-48210 : les attributs d’étendue spécifiques à la vue de magasin remplacent les valeurs globales

Le correctif ACSD-48210 corrige le problème en raison duquel, lors de la mise à jour d’un attribut *[!UICONTROL Website Scope]* dans une vue de magasin spécifique, remplace les valeurs d’attribut dans la portée globale. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.50 est installée. L’ID du correctif est ACSD-48210. Notez que le problème a été résolu dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4-p2

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.6-p7

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Lors de la mise à jour d’un attribut *[!UICONTROL Website Scope]* dans une vue de magasin spécifique, remplace les valeurs d’attribut dans la portée globale.

L&#39;importation de prix de produit avec plusieurs lignes partageant les mêmes `SKU` et `store_view_code` a provoqué des mises à jour incorrectes des prix dans les étendues *[!UICONTROL All Store View]* et *[!UICONTROL Default Store]*. La modification de l’attribut de portée de site web dans une vue de magasin spécifique ne remplace plus la valeur de l’attribut dans la portée globale.
<u>Procédure à suivre</u> :

1. Configurez le *[!UICONTROL Catalog Price Scope]* en *[!UICONTROL Website]*.
1. Créez un produit simple nommé *SP01* et définissez le prix sur *$84.50*.
1. Importez le produit à l’aide du fichier CSV suivant fourni ci-dessous :

   ```text
   sku,store_view_code,price
   SP01,default,99.99
   SP01,default,86.59
   ```

1. Vérifiez le prix du produit dans les portées *[!UICONTROL All Store View]* et *[!UICONTROL Default Store]*.

<u>Résultats attendus</u> :

* La première valeur non vide est utilisée pour la portée *[!UICONTROL Default Store]*.
* La portée *[!UICONTROL All Store View]* reste inchangée.

<u>Résultats réels</u> :

* Le prix de l’étendue *[!UICONTROL All Store View]* passe à *$86.59*.
* Le prix de l’étendue *[!UICONTROL Default Store]* passe à *$86.59*.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
