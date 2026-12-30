---
title: 'MDVA-44188 : les e-mails ne sont pas envoyés aux identifiants contenant « .- »'
description: Le correctif MDVA-44188 corrige le problème en raison duquel les e-mails ne sont pas envoyés aux ID d’e-mail contenant « .- ». Ce correctif est disponible lorsque l’outil [Outil de correctifs de la qualité (QPT)](https://experienceleague.adobe.com/fr/docs/commerce-operations/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches) 1.1.13 est installé. L’ID du correctif est MDVA-44188. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.5.
feature: Communications
role: Admin
exl-id: 9029c7f1-3e62-44a1-8962-9730ae54db7d
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: bb03f6c4-cab9-560e-9d02-5816e1808d17
    internal-label: Communications
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '365'
ht-degree: 0%
---
# MDVA-44188 : les e-mails ne sont pas envoyés aux identifiants contenant « .- »

Le correctif MDVA-44188 corrige le problème où les e-mails ne sont pas envoyés aux ID d’e-mail contenant `.-`. Ce correctif est disponible lorsque l&#39;outil [Quality Patches Tool (QPT)](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.13 est installé. L’ID du correctif est MDVA-44188. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.5.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.3-p1

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.3 - 2.4.4

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Impossible d&#39;envoyer des e-mails aux ID de messagerie dont le nom d&#39;utilisateur contient `.-`.

<u>Procédure à suivre</u> :

1. Enregistrez un client avec une adresse e-mail contenant `.-`. Par exemple, `.-foo@example.com`.
1. Passer une commande.

<u>Résultats attendus</u> :

L’utilisateur avec l’ID d’e-mail contenant `.-` reçoit les e-mails comme d’habitude.

<u>Résultats réels</u> :

L&#39;e-mail n&#39;est pas envoyé à l&#39;ID contenant `.-`. L&#39;erreur suivante s&#39;affiche dans les journaux d&#39;erreurs : *Impossible d&#39;ajouter une adresse e-mail non valide à la file d&#39;attente de publipostage*.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur l’outil de correctifs de la qualité, voir :

* Publication de l’outil de correctifs de qualité [Un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant l&#39;outil de correctifs de qualité](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!DNL Quality Patches Tool].

Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
