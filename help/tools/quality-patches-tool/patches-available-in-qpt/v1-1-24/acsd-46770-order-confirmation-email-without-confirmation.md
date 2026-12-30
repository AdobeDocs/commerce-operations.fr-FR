---
title: 'ACSD-46770 : un e-mail de confirmation de commande est envoyé même lorsque [!UICONTROL Email Order Confirmation] n’est pas coché'
description: Appliquez le correctif ACSD-46770 pour résoudre le problème d’Adobe Commerce où les e-mails de confirmation de commande sont envoyés même lorsque [!UICONTROL Email Order Confirmation] n’est pas sélectionné.
feature: Communications, Orders
role: Admin
exl-id: d25ca121-7551-417c-b598-d8ed3a3da969
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: bb03f6c4-cab9-560e-9d02-5816e1808d17
    internal-label: Communications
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
source-wordcount: '330'
ht-degree: 0%
---
# ACSD-46770 : un e-mail de confirmation de commande est envoyé même lorsque **[!UICONTROL Email Order Confirmation]** n’est pas coché

Le correctif ACSD-46770 corrige le problème où les commandes peuvent être passées via l’API REST en tant qu’utilisateur invité, même lorsque **[!UICONTROL Email Order Confirmation]** n’est pas sélectionné. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.24 est installée. L’ID du correctif est ACSD-46770. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.6.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.0 - 2.4.5-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Un e-mail de confirmation de commande est envoyé même lorsque **[!UICONTROL Email Order Confirmation]** n’est pas sélectionné.

<u>Procédure à suivre</u> :

1. Créez un compte client.
1. Accédez à **[!UICONTROL Sales]** > **[!UICONTROL Order]** et cliquez sur **[!UICONTROL Create New Order]**.
1. Select le client, ajoutez les produits à la commande, indiquez l&#39;adresse et sélectionnez les Modes d&#39;expédition et de paiement.
1. Avant d’envoyer la commande, désélectionnez la case **[!UICONTROL Email Order confirmation]**.
1. Cliquez sur **[!UICONTROL Submit Order]** pour créer la commande.

<u>Résultats attendus</u> :

Un e-mail de confirmation de commande ne doit pas être envoyé si **[!UICONTROL Email Order Confirmation]** est désélectionné.

<u>Résultats réels</u> :

Un e-mail de confirmation de commande est envoyé, quelle que soit la case à cocher **[!UICONTROL Email Order Confirmation]** désélectionnée.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
