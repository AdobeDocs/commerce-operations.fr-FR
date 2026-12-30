---
title: 'ACSD-56760 : l’utilisateur administrateur est limité à un site web spécifique et ne peut pas trier ni ajouter de nouveaux produits'
description: Appliquez le correctif ACSD-56760 pour résoudre le problème d’Adobe Commerce en raison duquel l’utilisateur administrateur limité à un site web spécifique ne peut pas trier ni ajouter de nouveaux produits à l’intérieur d’une catégorie dans le cas où la boutique web possède sa propre catégorie racine.
role: Admin
exl-id: 2d75164e-c463-4e1a-aa6f-f420dbe0aaeb
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '421'
ht-degree: 0%
---
# ACSD-56760 : l’utilisateur administrateur est limité à un site web spécifique et ne peut pas trier ni ajouter de nouveaux produits

Le correctif ACSD-56760 corrige le problème en raison duquel l’utilisateur administrateur restreint à un site web spécifique et ne peut pas trier ni ajouter de nouveaux produits à l’intérieur d’une catégorie dans le cas où la boutique web possède sa propre catégorie racine. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.47 est installée. L’ID du correctif est ACSD-56760. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.8-beta1.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.6-p2

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.6 - 2.4.6-p4

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

L’utilisateur administrateur limité à un site web spécifique ne peut pas trier ni ajouter de nouveaux produits à l’intérieur d’une catégorie dans le cas où la boutique web possède sa propre catégorie racine.

<u>Procédure à suivre</u> :

1. Créer *2* sites web.
1. Créez un **[!UICONTROL restricted admin user]** avec un accès limité au site web *1*.
1. Connectez-vous en tant que **[!UICONTROL restricted admin user]** et essayez de modifier la position des produits dans une catégorie.

*Cas 1* :

* *2* magasins.
* *2* catégories racine, chaque site web étant affecté à sa propre racine de catégorie.

*Cas 2* :

* *2* magasins.
* Seule la catégorie racine *1* est affectée aux deux sites Web.

<u>Résultats attendus</u> :

* *Cas 1* : l’administrateur restreint doit pouvoir trier les produits dans la catégorie disponible.
* *Cas 2* : l’administrateur restreint ne peut pas trier les produits dans la catégorie disponible, car cela affectera également le magasin restreint.

<u>Résultats réels</u> :

* *Cas 1* : l’administrateur restreint ne peut pas trier les produits dans la catégorie disponible.
* *Cas 2* : l’administrateur restreint peut trier les produits dans la catégorie disponible, ce qui affecte les magasins restreints.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
