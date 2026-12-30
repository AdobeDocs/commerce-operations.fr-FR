---
title: 'MDVA-42584 : statut des stocks du produit configurable non mis à jour automatiquement'
description: Le correctif MDVA-42584 résout le problème où l'état du stock du produit configurable n'est pas mis à jour automatiquement lorsque son produit simple est mis à jour. Ce correctif est disponible lorsque l’[Outil de correctifs de la qualité (QPT)](https://experienceleague.adobe.com/fr/docs/commerce-operations/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches) 1.1.10 est installé. L’ID du correctif est MDVA-42584. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.5.
feature: Configuration, Orders, Products
role: Admin
exl-id: 6311f069-f08f-4d58-9f4b-fa1246c02640
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '498'
ht-degree: 0%
---
# MDVA-42584 : statut des stocks du produit configurable non mis à jour automatiquement

Le correctif MDVA-42584 résout le problème où l&#39;état du stock du produit configurable n&#39;est pas mis à jour automatiquement lorsque son produit simple est mis à jour. Ce correctif est disponible lorsque l&#39;outil [Quality Patches Tool (QPT)](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.10 est installé. L’ID du correctif est MDVA-42584. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.5.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.2-p2

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.2 - 2.4.2-p2

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

L’état de stock du produit configurable sur le serveur principal n’est pas mis à jour automatiquement lorsque son produit simple est défini sur **En stock** par le biais de l’API ou de l’importation.

<u>Conditions Préalables</u> :

MSI installé.

<u>Procédure à suivre</u> :

1. Créez un produit configurable, **InvCheck001**, avec deux options : **InvCheck001-M** et **InvCheck001-L**.
1. Les deux produits simples doivent avoir une Quantité et ils doivent être **En stock** afin que le produit configurable soit également **En stock** en arrière-plan.
1. À présent, mettez à jour les produits simples et définissez Quantité sur **0** et État du stock sur **En rupture de stock**.
1. Actualisez le produit configurable et vérifiez que le statut du stock est mis à jour à **En rupture de stock**.
1. Utilisez le point d’entrée d’API suivant et définissez le produit simple **InvCheck001-M** sur **En stock** avec une quantité > 0.

   ```JSON
   /rest/V1/inventory/source-items
   
   {
     "sourceItems":
     [
       {
         "sku": "InvCheck001-M",
         "source_code": "default",
         "quantity": 10,
         "status": 1
       }
     ]
   }
   ```

1. Accédez au serveur principal et vérifiez la quantité et l’état du stock du produit simple **InvCheck001-M**. Il est mis à jour à **En stock**.
1. Actualisez le produit configurable et vérifiez l’état du stock.

<u>Résultats attendus</u> :

Le statut de stock du produit configurable **InvCheck001** dans le serveur principal est automatiquement mis à jour à **En stock**.

<u>Résultats réels</u> :

Le statut de stock du produit configurable est toujours **En rupture de stock**.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur l’outil de correctifs de la qualité, voir :

* Publication de l’outil de correctifs de qualité [Un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant l&#39;outil de correctifs de qualité](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!DNL Quality Patches Tool].

Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
