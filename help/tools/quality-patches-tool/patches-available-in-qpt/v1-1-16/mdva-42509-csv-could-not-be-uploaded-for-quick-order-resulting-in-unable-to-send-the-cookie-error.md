---
title: 'MDVA-42509 : impossible de charger le fichier CSV pour une commande rapide, ce qui entraîne l’erreur « Impossible d’envoyer le cookie »'
description: Le correctif MDVA-42509 résout le problème où un fichier CSV ne pouvait pas être chargé pour une commande rapide, ce qui entraînait l’erreur *Impossible d’envoyer le cookie*. Ce correctif est disponible lorsque l’outil [Outil de correctifs de la qualité (QPT)](https://experienceleague.adobe.com/fr/docs/commerce-operations/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches) 1.1.16 est installé. L’ID du correctif est MDVA-42509. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.5.
feature: B2B, Orders
role: Admin
exl-id: 6319931b-9cf1-4004-b302-737863c53ff8
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
subfeature_v2:
  - id: f56d26ed-050b-4fb7-b29b-8e6e994e80a2
    internal-label: B2B
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '417'
ht-degree: 0%
---
# MDVA-42509 : impossible de charger le fichier CSV pour une commande rapide, ce qui entraîne l’erreur « Impossible d’envoyer le cookie »

Le correctif MDVA-42509 résout le problème où un fichier CSV n’a pas pu être chargé pour une commande rapide, ce qui entraînait l’erreur *Impossible d’envoyer le cookie*. Ce correctif est disponible lorsque l&#39;outil [Quality Patches Tool (QPT)](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.16 est installé. L’ID du correctif est MDVA-42509. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.5.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.1

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.3.3 - 2.4.4

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

La création d’une commande rapide avec un grand nombre de produits à l’aide d’un fichier CSV affiche une erreur de cookie : *Impossible d’envoyer le cookie*

<u>Procédure à suivre</u> :

1. Activez la commande rapide en accédant à **Magasins** > **Paramètres** > **Configurations** > **Général** > **Fonctionnalités B2B**.
1. Créez un compte client et accédez à **Commande rapide** sur le lien supérieur.
1. Essayez de créer une commande rapide à l’aide d’un fichier CSV contenant plus de 100 SKU.

<u>Résultats attendus</u> :

Vous pouvez créer une commande rapide avec un grand nombre de SKU.

<u>Résultats réels</u> :

Un message d’erreur lié à la taille du cookie s’affiche.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur l’outil de correctifs de la qualité, voir :

* Publication de l’outil de correctifs de qualité [Un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant l&#39;outil de correctifs de qualité](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!DNL Quality Patches Tool].

Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
