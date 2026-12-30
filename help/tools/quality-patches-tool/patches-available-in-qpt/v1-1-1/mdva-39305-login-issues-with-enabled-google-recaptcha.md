---
title: 'MDVA-39305 : problème de connexion lié à l’activation de Google reCAPTCHA'
description: Appliquez le correctif MDVA-39305 pour résoudre le problème Adobe Commerce en raison duquel les clients enregistrés ne peuvent pas se connecter lorsque Google reCAPTCHA est activé.
feature: Console
role: Admin
exl-id: c40fd84a-73dc-42bd-8cda-58738615fbba
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 125c1f49-aefd-5f34-a252-288937f95f6b
    internal-label: Marketing Tools
subfeature_v2:
  - id: c4af0798-d497-5e6b-8380-19812c26d00a
    internal-label: Console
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
# MDVA-39305 : problème de connexion lié à l’activation de Google reCAPTCHA

>[!NOTE]
>
>Ce correctif a été mis à jour et le dernier identifiant de correctif est MDVA-39305-V3. Le nouveau correctif est destiné aux versions 2.4.4, 2.4.5-p2 et 2.4.7 d’Adobe Commerce. Pour plus d’informations, reportez-vous à l’article de correctif [MDVA-39305-V3](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-58/mdva-39305-v3-login-issue-with-enabled-google-recaptcha.md).

Le correctif MDVA-39305 corrige le problème en raison duquel les clients enregistrés ne peuvent pas se connecter lorsque Google reCAPTCHA est activé. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.1 est installée. L’ID du correctif est MDVA-39305. Notez que le problème a été corrigé dans les versions 2.4.4 et 2.4.7 d’Adobe Commerce.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce sur les infrastructures cloud 2.4.2-p1, 2.4.3-p3, 2.4.5-p2

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.1-p1 - 2.4.3-p3, 2.4.4-p1 - 2.4.4-p5, 2.4.5 - 2.4.6-p2

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Les clients enregistrés ne peuvent pas se connecter à l’aide du reCAPTCHA Google activé.

<u>Procédure à suivre</u> :

1. Accédez à **Store** > **Configuration** > **Sécurité** > **Storefront reCAPTCHA de Google** et activez **reCAPTCHA de Google**.
1. Accédez à **Frontend**.
1. Ouvrez **Developer Tool Console** dans le navigateur.

<u>Résultats attendus</u> :

Aucun avertissement de CSP dans la console.

<u>Résultats réels</u> :

Avertissements de la CSP dans la console.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur l’outil de correctifs de la qualité, voir :

* Publication de l’outil de correctifs de qualité [Un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant l&#39;outil de correctifs de qualité](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!DNL Quality Patches Tool].

Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
