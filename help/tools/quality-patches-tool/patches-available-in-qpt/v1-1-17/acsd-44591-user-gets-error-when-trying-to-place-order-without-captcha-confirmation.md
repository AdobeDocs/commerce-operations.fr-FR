---
title: 'ACSD-44591 : erreurs lors de la commande sans confirmation CAPTCHA'
description: Le correctif ACSD-44591 résout le problème où l'utilisateur obtient des erreurs lors de la tentative de passer une commande sans confirmation CAPTCHA.
feature: Orders
role: Admin
exl-id: 4b8a8090-a2ba-428c-9a04-7c0842e94a6f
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
source-wordcount: '353'
ht-degree: 0%
---
# ACSD-44591 : erreurs lors de la commande sans confirmation CAPTCHA

Le correctif ACSD-44591 résout le problème où l&#39;utilisateur obtient des erreurs lors de la tentative de passer une commande sans confirmation CAPTCHA.
Ce correctif est disponible lorsque l&#39;outil [Quality Patches Tool (QPT)](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.17 est installé. L’ID du correctif est ACSD-44591. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.6.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.3-p1

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.3 - 2.4.4

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

L’utilisateur reçoit des erreurs lors de la tentative de passation d’une commande sans confirmation CAPTCHA.

<u>Procédure à suivre</u> :

1. Configurez le Google ReCaptcha v2 (je ne suis pas un robot).
1. Activez ReCaptcha pour l’extraction.
1. Essayez de passer une commande sans cliquer sur le reCaptcha.
1. Une fois que vous avez reçu le message d’erreur concernant l’absence de ReCaptcha (*La validation de ReCaptcha a échoué, veuillez réessayer*), cliquez sur **ReCaptcha**, puis essayez de passer une commande.

<u>Résultats attendus</u> :

La commande ne sera pas passée avec un ReCaptcha incorrect.

<u>Résultats réels</u> :

Vous obtenez les erreurs suivantes :

* *Échec de la validation de ReCaptcha, veuillez réessayer*
* *Aucun panier de ce type avec un ID = 1*

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur l’outil de correctifs de la qualité, voir :

* Publication de l’outil de correctifs de qualité [Un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant l&#39;outil de correctifs de qualité](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!DNL Quality Patches Tool].

Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
