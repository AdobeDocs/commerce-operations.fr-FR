---
title: 'ACSD-57315 : une nouvelle transaction est créée dans [!DNL PayPal Payflow Pro] chaque fois que l’utilisateur clique sur le bouton de récupération'
description: Appliquez le correctif ACSD-57315 pour résoudre le problème d’Adobe Commerce où une nouvelle transaction est créée dans [!DNL PayPal Payflow Pro] chaque fois que l’utilisateur clique sur le bouton de récupération sur l’écran d’affichage des transactions dans le [!UICONTROL Admin].
feature: Payments
role: Admin, Developer
exl-id: 1fb8a5af-fda1-4c24-859d-d45424bde12f
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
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
source-wordcount: '344'
ht-degree: 0%
---
# ACSD-57315 : une nouvelle transaction est créée dans [!DNL PayPal Payflow Pro] chaque fois que l’utilisateur clique sur le bouton de récupération

Le correctif ACSD-57315 corrige le problème où une nouvelle transaction est créée dans [!DNL PayPal Payflow Pro] chaque fois que l’on clique sur le bouton de récupération sur l’écran d’affichage des transactions dans [!UICONTROL Admin]. Ce correctif est disponible lorsque la version [!DNL Quality Patches Tool (QPT)] 1.1.48 est installée. L’ID du correctif est ACSD-57315. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.5.0.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4-p4

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.2 - 2.4.6-p4

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Une nouvelle transaction est créée dans [!DNL PayPal Payflow Pro] chaque fois que l’utilisateur clique sur le bouton de récupération sur l’écran d’affichage de la transaction dans [!UICONTROL Admin].

<u>Procédure à suivre</u> :

1. Configurez [!DNL PayPal Payflow Pro].
1. Définissez la méthode de transaction sur *[!UICONTROL Sale]*.
1. Passez une commande avec *Carte de crédit*.
1. Ouvrez la transaction depuis [!UICONTROL Admin].
1. Cliquez sur le bouton **[!UICONTROL Fetch]**.
1. Vérifiez le compte [!DNL PayPal] pour les transactions liées à la commande passée.

<u>Résultats attendus</u> :

Aucune nouvelle transaction de paiement n&#39;est créée.

<u>Résultats réels</u> :

Une nouvelle transaction de paiement est créée pour une commande qui a déjà été payée.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
