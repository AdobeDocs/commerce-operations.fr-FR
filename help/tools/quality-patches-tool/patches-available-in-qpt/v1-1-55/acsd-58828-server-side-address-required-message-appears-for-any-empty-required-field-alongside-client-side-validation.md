---
title: 'ACSD-58828 : le message *l’adresse est requise* côté serveur s’affiche pour tout champ obligatoire vide, avec la validation côté client'
description: Appliquez le correctif ACSD-58828 pour résoudre le problème d’Adobe Commerce où le message de validation côté serveur *address est obligatoire* apparaît si un champ obligatoire reste vide, à côté du message de validation côté client.
feature: Shipping/Delivery, Checkout
role: Admin, Developer
exl-id: 6c19773d-cb75-409f-bbd7-78d285a0252a
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 04d3134c-2afb-5bd7-ac14-e19fa935e848
    internal-label: Shipping/Delivery
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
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
source-wordcount: '328'
ht-degree: 0%
---
# ACSD-58828 : le message *adresse requise côté serveur* apparaît pour tout champ obligatoire vide, avec la validation côté client

Le correctif ACSD-58828 corrige le problème où le message de validation côté serveur *address est obligatoire* apparaît si un champ obligatoire reste vide, à côté du message de validation côté client. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.55 est installée. L’ID du correctif est ACSD-58828. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.8.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**
* Adobe Commerce (toutes les méthodes de déploiement) 2.4.6-p2

**Compatible avec les versions d’Adobe Commerce :**
* Adobe Commerce (toutes les méthodes de déploiement) 2.4.6 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Le message de validation côté serveur *l’adresse est requise* s’affiche si un champ obligatoire reste vide, à côté du message de validation côté client.

Procédure à suivre :

1. Connectez-vous en tant que client.
1. Ajoutez un produit au panier.
1. Passer en caisse.
1. Laissez l’adresse de livraison inchangée.
1. Select le **[!UICONTROL Flat rate]** et sélectionnez **[!UICONTROL Next]**.
1. Décocher **[!UICONTROL My billing and shipping address are the same]**.
1. Ajoutez une nouvelle adresse à partir de la liste déroulante.
1. Laissez tout champ obligatoire vide et sélectionnez **[!UICONTROL Update]**.

Résultats attendus :

Le message d’erreur décrit des informations manquantes ou incorrectes requises pour l’extraction.

Résultats réels :

L&#39;adresse d&#39;erreur *est requise. Saisissez , puis réessayez.* s’affiche.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
