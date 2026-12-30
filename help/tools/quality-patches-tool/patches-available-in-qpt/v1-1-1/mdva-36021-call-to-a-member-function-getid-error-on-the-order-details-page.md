---
title: 'MDVA-36021 : les utilisateurs reçoivent un message d’erreur lors de l’ouverture des détails de la commande'
description: Le correctif MDVA-36021 résout le problème où les utilisateurs reçoivent le message d’erreur « getId()* Appel à une fonction membre » lors de la tentative d’ouverture des détails de la commande. Ce correctif est disponible lorsque l’outil [Outil de correctifs de la qualité (QPT)](https://experienceleague.adobe.com/fr/docs/commerce-operations/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches) 1.1.1 est installé. L’ID du correctif est MDVA-36021. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.4.
feature: Orders
role: Admin
exl-id: 737479fe-f363-4974-9c58-7ed9cd113fdb
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '426'
ht-degree: 0%
---
# MDVA-36021 : les utilisateurs reçoivent un message d’erreur lors de l’ouverture des détails de la commande

Le correctif MDVA-36021 résout le problème où les utilisateurs reçoivent le message d&#39;erreur *Call to a member function getId()* lors de l&#39;ouverture des détails de la commande. Ce correctif est disponible lorsque l&#39;outil [Quality Patches Tool (QPT)](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.1 est installé. L’ID du correctif est MDVA-36021. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.4.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce sur les infrastructures cloud 2.4.1 et 2.4.2

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.0 - 2.4.2-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Lorsque les utilisateurs tentent d’ouvrir les détails de la commande, le message d’erreur suivant s’affiche sur la page des détails de la commande dans l’Administration : *report.CRITICAL : Error: Call to a member function getId() on array in /magento2ce/app/code/Magento/Sales/view/adminhtml/templates/order/totals/tax.phtml:62*.

<u>Conditions Préalables</u> :

Le système doit comporter des paramètres de taxe et des commandes avec des taux de taxe spécifiques.

<u>Procédure à suivre</u> :

1. Connectez-vous à l’administration Commerce.
1. Accédez à **Ventes** > **Commandes** > **Commande ouverte**.

<u>Résultats attendus</u> :

La commande est ouverte sans erreur.

<u>Résultats réels</u> :

Un message d’erreur similaire au suivant s’affiche : *report.CRITICAL : Error : Call to a member function getId() on array in /magento2ce/app/code/Magento/Sales/view/adminhtml/templates/order/totals/tax.phtml:62*.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur l’outil de correctifs de la qualité, voir :

* Publication de l’outil de correctifs de qualité [Un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant l&#39;outil de correctifs de qualité](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!DNL Quality Patches Tool].

Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
