---
title: 'ACSD-60344 : duplication des e-mails de confirmation de commande lors de l’utilisation de [!UICONTROL Purchase Order] avec approbation automatique'
description: Appliquez le correctif ACSD-60344 pour résoudre le problème d’Adobe Commerce où des e-mails de confirmation de commande en double sont envoyés lors de l’utilisation d’un [!UICONTROL Purchase Order] avec approbation automatique.
feature: Purchase Orders
role: Admin, Developer
exl-id: c4d415ee-b1ac-4094-9209-19b91f9a7666
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
subfeature_v2:
  - id: 2d6d41d4-a5c1-5baf-8dbe-bf7300b68bb3
    internal-label: Purchase Orders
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
source-wordcount: '282'
ht-degree: 0%
---
# ACSD-60344 : duplication des e-mails de confirmation de commande lors de l’utilisation de *[!UICONTROL Purchase Order]* avec approbation automatique

Le correctif ACSD-60344 corrige le problème d’envoi d’e-mails de confirmation de commande en double lors de l’utilisation d’un *[!UICONTROL Purchase Order]* avec approbation automatique. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.55 est installée. L’ID du correctif est ACSD-60344. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.8.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

Adobe Commerce (toutes les méthodes de déploiement) 2.4.6-p4

**Compatible avec les versions d’Adobe Commerce :**

Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.7-p3


{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Des e-mails de confirmation de commande en double sont envoyés lors de l’utilisation d’un *[!UICONTROL Purchase Order]* avec approbation automatique.

<u>Conditions Préalables</u>

Activez les modules B2B et *[!UICONTROL Purchase Order]*.

<u>Procédure à suivre</u> :

1. Créez un compte d’entreprise et activez-en un *[!UICONTROL Purchase Order]*.
1. Créez un compte utilisateur standard et ajoutez-le au compte d’entreprise en tant qu’utilisateur d’entreprise.
1. Passer une commande à l’aide de ce compte.
1. Exécutez cron et vérifiez les e-mails.

<u>Résultats attendus</u> :

Un seul e-mail de confirmation de commande est reçu par commande.

<u>Résultats réels</u> :

Deux e-mails de confirmation de commande sont reçus.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .


## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
