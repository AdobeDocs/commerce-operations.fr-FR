---
title: 'ACSD-49737 : le coupon est incorrectement marqué comme utilisé après un échec de paiement par carte'
description: Appliquez le correctif ACSD-49737 pour résoudre le problème d’Adobe Commerce en raison duquel le coupon est incorrectement marqué comme utilisé après un échec de paiement par carte.
feature: Orders, Payments
role: Admin
exl-id: 09060026-8d64-49f6-a85a-3230a52030fb
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '387'
ht-degree: 0%
---
# ACSD-49737 : le coupon est incorrectement marqué comme *utilisé* après un échec de paiement par carte

Le correctif ACSD-49737 corrige le problème en raison duquel le coupon est incorrectement marqué comme *utilisé* après un échec de paiement par carte. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.30 est installée. L’ID du correctif est ACSD-49737. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.1-p1 - 2.4.6

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Le coupon est incorrectement marqué comme *utilisé* après un échec de paiement par carte.

<u>Conditions Préalables</u> :

1. Configurez la méthode **[!UICONTROL Braintree sandbox payment]**.
1. Assurez-vous que le client [*sales.rule.update.coupon.usage*](https://experienceleague.adobe.com/docs/commerce-operations/configuration-guide/message-queues/consumers.html?lang=fr) est configuré et en cours d’exécution.

<u>Procédure à suivre</u> :

1. Créez un **[!UICONTROL Cart Price Rule]** avec des codes de coupon générés automatiquement.
1. Connectez-vous en tant que client.
1. Ajoutez un ou plusieurs produits au panier.
1. Appliquez un code de coupon généré automatiquement.
1. Essayez de passer une commande avec un paiement en échec.
1. Vérifiez l’utilisation des coupons dans **[!UICONTROL Cart Price Rule]**, sous l’onglet **[!UICONTROL Manage Coupon Codes]**.

<u>Résultats attendus</u> :

Le coupon ne doit pas être marqué comme *utilisé* si le paiement a échoué.

<u>Résultats réels</u> :

* Le code de coupon indique - Utilisé : *Oui*, Temps utilisés : *1*
* Le code de coupon n’est valide que pour une utilisation unique.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Étapes supplémentaires requises après l’installation du correctif

(Cette section est facultative ; certaines étapes peuvent être nécessaires après l’application du correctif pour résoudre le problème.) 

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
