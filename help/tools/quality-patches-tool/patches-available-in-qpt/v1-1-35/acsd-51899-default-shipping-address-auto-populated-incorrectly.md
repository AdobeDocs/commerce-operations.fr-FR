---
title: 'ACSD-51899 : l’adresse d’expédition par défaut n’est pas correctement renseignée'
description: Appliquez le correctif ACSD-51899 pour résoudre le problème d’Adobe Commerce où l’adresse d’expédition par défaut est automatiquement renseignée avec une adresse incorrecte.
feature: Checkout
role: Admin
exl-id: 14e48613-6af8-476c-978d-87c27a0b0d15
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '382'
ht-degree: 0%
---
# ACSD-51899 : l’adresse d’expédition par défaut n’est pas correctement renseignée

Le correctif ACSD-51899 corrige le problème en raison duquel l’adresse d’expédition par défaut est automatiquement renseignée avec une adresse incorrecte. Ce correctif est disponible lorsque la version [!DNL Quality Patches Tool (QPT)] 1.1.35 est installée. L’ID du correctif est ACSD-51899. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4-p3

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.0 - 2.4.6-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

L’adresse d’expédition par défaut est automatiquement renseignée avec une adresse incorrecte

<u>Procédure à suivre</u> :

1. Activez **En magasin** sous la méthode d&#39;expédition.
1. Créer *stock* et *source*.
1. Créez un produit et affectez-le à la source.
1. Ajouter un produit au panier.
1. Cliquez sur **Passer en caisse** à partir du mini-panier.
1. Saisissez l’adresse e-mail de test et sélectionnez **Choisir en magasin**.
1. Cliquez sur le bouton **Boutique Select**, puis sélectionnez l’emplacement de votre choix.
1. Cliquez sur le bouton **suivant**.
1. Accédez à la **Page d’accueil** en cliquant sur le logo de la boutique.
1. Ouvrez le **Mini panier**.
1. Cliquez sur le lien hypertexte du bas nommé **Afficher et modifier le panier**.
1. Cliquez sur **Passer en caisse**.
1. Cliquez sur le bouton d&#39;expédition de la page d&#39;expédition.

<u>Résultats attendus</u>

Le champ Adresse de livraison reste vide, à l’exception de *Pays, région et code postal*.

<u>Résultats réels</u>

L’adresse d’expédition par défaut est automatiquement renseignée avec l’adresse *Récupération en magasin* après actualisation de la page.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
