---
title: 'ACSD-48318 : erreur d’imbrication de l’émulation d’environnement dans « system.log »'
description: Appliquez le correctif ACSD-48318 pour résoudre le problème d’Adobe Commerce où un message d’erreur *main.ERROR:Environment emulation nested is not allowed* apparaît dans « system.log » chaque fois qu’un e-mail de facture est envoyé.
feature: System, Orders
role: Admin, Developer
exl-id: 24af18de-80dd-4e0a-bdf9-5b9c075fc608
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 8d0b446f-5b16-5a10-b272-01143504a11c
    internal-label: System
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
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
source-wordcount: '270'
ht-degree: 0%
---
# ACSD-48318 : erreur d’imbrication de l’émulation d’environnement dans `system.log`

Le correctif ACSD-48318 corrige le problème où un message d’erreur *main.ERROR:Environment l’imbrication de l’émulation n’est pas autorisée* apparaît dans `system.log` chaque fois qu’un e-mail de facture est envoyé. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.53 est installée. L’ID du correctif est ACSD-48318. Notez que le problème a été résolu dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.6-p8

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Le message d’erreur *L’imbrication de l’émulation d’environnement n’est pas autorisée* s’affiche dans `system.log` chaque fois qu’un e-mail de facture est envoyé.

<u>Procédure à suivre</u> :

1. Passer une commande et générer une facture.
1. Ouvrez la facture de l&#39;administrateur et cliquez sur **[!UICONTROL Send Email]**.
1. Suivez la même étape pour *avoir* et *expédition* en cliquant sur **[!UICONTROL Send Email]**.

<u>Résultats attendus</u> :

Aucune erreur dans `system.log`.

<u>Résultats réels</u> :

`system.log` est inondé avec *main.ERROR : l’imbrication de l’émulation d’environnement n’est pas autorisée* erreur.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

[[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
