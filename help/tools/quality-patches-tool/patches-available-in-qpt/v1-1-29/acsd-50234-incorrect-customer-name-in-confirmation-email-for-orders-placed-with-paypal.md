---
title: 'ACSD-50234 : nom de client incorrect dans l’e-mail de confirmation pour les commandes passées à l’aide de [!DNL PayPal]'
description: Appliquez le correctif ACSD-50234 pour résoudre le problème Adobe Commerce où le nom du client s'affiche incorrectement dans l'e-mail de confirmation pour les commandes passées à l'aide de [!DNL PayPal].
feature: Admin Workspace, Communications, Orders, Payments
role: Admin
exl-id: 9a8a7cef-0166-4b4b-96a0-87fd4f1a0ef3
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: bb03f6c4-cab9-560e-9d02-5816e1808d17
    internal-label: Communications
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
  - id: e7dae43f-215c-4cdf-90d3-c5a461a6e669
    internal-label: Admin tools and workspace
subfeature_v2:
  - id: bb2df8be-afdd-4818-b6b5-95ca1dd3bc3a
    internal-label: Admin workspace
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '321'
ht-degree: 0%
---
# ACSD-50234 : nom de client incorrect dans l’e-mail de confirmation pour les commandes passées à l’aide de [!DNL PayPal]

Le correctif ACSD-50234 corrige le problème d&#39;affichage incorrect du nom du client dans l&#39;email de confirmation des commandes passées à l&#39;aide de [!DNL PayPal]. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.29 est installée. L’ID du correctif est ACSD-50234. Notez que le problème a été résolu dans Adobe Commerce 2.4.5.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.3.7 - 2.4.4-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

L&#39;e-mail de confirmation pour les commandes passées à l&#39;aide de [!DNL PayPal] affiche un nom de client incorrect.

<u>Étapes à suivre</u>

1. Activer **[!UICONTROL PayPal Express Checkout]**.
1. Accédez au serveur frontal en tant qu’invité.
1. Ajoutez des produits au panier.
1. Passage en caisse avec **[!UICONTROL PayPal Express Checkout]** comme mode de paiement.
1. Vérifiez l’e-mail de confirmation de commande.

<u>Résultats attendus</u>

L&#39;e-mail de confirmation de commande, l&#39;e-mail de facturation et tous les e-mails relatifs à l&#39;expédition sont adressés au nom du client.

<u>Résultats réels</u>

L&#39;e-mail de confirmation de commande, l&#39;e-mail de facture et tous les e-mails relatifs à l&#39;expédition sont adressés à *Invité*.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
