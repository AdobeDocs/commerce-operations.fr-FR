---
title: 'ACSD-54376 : exception dans le panier lorsque le produit a été supprimé de [!UICONTROL shared catalog]'
description: Appliquez le correctif ACSD-54376 pour résoudre le problème Adobe Commerce où une exception se produit dans le panier lorsqu’un produit est supprimé du [!UICONTROL shared catalog] après avoir été ajouté au panier.
feature: Shopping Cart, B2B
role: Admin, Developer
exl-id: 59047ccb-d434-46cd-8d2f-ceb0c85a785a
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
subfeature_v2:
  - id: f56d26ed-050b-4fb7-b29b-8e6e994e80a2
    internal-label: B2B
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
source-wordcount: '342'
ht-degree: 0%
---
# ACSD-54376 : exception dans le panier lorsque le produit a été supprimé de [!UICONTROL shared catalog]

Le correctif ACSD-54376 corrige le problème où une exception se produit dans le panier lorsqu’un produit est supprimé du [!UICONTROL shared catalog] après avoir été ajouté au panier. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.41 est installée. L’ID du correctif est ACSD-54376. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.5

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.2 - 2.4.6-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Une exception se produit dans le panier lorsqu’un produit est supprimé du [!UICONTROL shared catalog] après avoir été ajouté au panier.

<u>Procédure à suivre</u> :

1. Installez Adobe Commerce avec B2B.
1. Activer [!UICONTROL shared catalog].
1. Créez un produit et affectez-le au [!UICONTROL shared catalog] par défaut.
1. Ajoutez un produit au panier à partir de la vitrine.
1. Supprimez le produit de [!UICONTROL shared catalog].
1. Accédez à la page de passage en caisse à l’aide de la liste déroulante de mini-panier.

<u>Résultats attendus</u> :

Les exceptions sont gérées et ne s’affichent pas.

<u>Résultats réels</u> :

Une exception non gérée s’affiche sur la page de passage en caisse.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
