---
title: 'ACSD-46703 : le glisser-déposer de la personnalisation du produit ne fonctionne pas'
description: Cet article fournit une solution au problème de fonctionnement inattendu du glisser-déposer des options personnalisables du produit.
feature: Products
role: Developer
exl-id: 38b9490a-c9d4-4f8e-b90f-69bf50a6b571
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '329'
ht-degree: 0%
---
# ACSD-46703 : le glisser-déposer de la personnalisation du produit ne fonctionne pas

Le correctif ACSD-46703 corrige le problème en raison duquel les options personnalisables du produit (glisser-déposer) ne fonctionnent pas comme prévu. Ce correctif est disponible lorsque l&#39;outil [Quality Patches Tool (QPT)](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.20 est installé. L’ID du correctif est ACSD-46703. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.6.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4-p1

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.5

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Les utilisateurs ne peuvent pas faire glisser les options personnalisables d’une page à une autre.

<u>Procédure à suivre</u> :

1. Créez un produit simple.
1. Ajoutez des options personnalisables au produit simple et veillez à ajouter plus de 20 options pour obtenir une pagination.
1. Essayez de déplacer une option personnalisable (glisser-déposer) dans la même page.
1. Essayez maintenant de déplacer une option personnalisable de la page 2 vers la page 1.

<u>Résultats attendus</u> :

* Vous pouvez faire glisser les options personnalisables d’une page à une autre.
* Vous pouvez trier les valeurs à l’aide de la fonctionnalité de glisser-déposer, même pour plusieurs pages.

<u>Résultats réels</u> :

Vous ne pouvez déplacer aucune valeur vers une autre page à l’aide de la fonctionnalité de glisser-déposer.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [Outils de correctifs de qualité > Utilisation](/help/tools/quality-patches-tool/usage.md) dans le guide de l’outil de correctifs de qualité.
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
