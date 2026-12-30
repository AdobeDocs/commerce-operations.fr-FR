---
title: 'AC-14985 : erreur lors de l’envoi d’e-mails SMTP à l’aide de TLS'
description: Appliquez le correctif AC-14985 pour résoudre le problème d’Adobe Commerce en raison duquel une erreur se produit lors de l’envoi d’e-mails SMTP (Simple Mail Transfer Protocol) à l’aide de TLS (Transport Layer Security).
feature: Configuration
role: Admin, Developer
type: Troubleshooting
exl-id: 98d91421-ebfd-4414-ade3-f25d29541874
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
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
source-wordcount: '252'
ht-degree: 0%
---
# AC-14985 : erreur lors de l’envoi d’e-mails SMTP à l’aide de TLS

Le correctif AC-14985 corrige un problème en raison duquel une erreur se produit lors de l’envoi d’e-mails SMTP (Simple Mail Transfer Protocol) à l’aide de TLS (Transport Layer Security). Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.67 est installée. L’ID du correctif est AC-14985. Notez que ce problème doit être résolu dans Adobe Commerce 2.4.9.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.8

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.8 - 2.4.8-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Une erreur se produit lors de l’envoi d’e-mails via SMTP avec TLS activé.

<u>Procédure à suivre</u> :

1. Paramétrez la configuration SMTP comme suit :
* Transport : SMTP
* Hôte : url.to.smtp.host
* 587 Port
* SSL : TLS

<u>Résultats attendus</u> :

L’e-mail est envoyé avec succès sans erreur.

<u>Résultats réels</u> :

L’erreur suivante s’affiche :

```text
error:1408F10B:SSL routines:ssl3_get_record:wrong version number [] []
```

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
