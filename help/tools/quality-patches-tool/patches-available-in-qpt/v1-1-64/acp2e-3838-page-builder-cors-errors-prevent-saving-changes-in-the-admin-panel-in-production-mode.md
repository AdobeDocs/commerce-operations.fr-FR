---
title: 'ACP2E-3838 : [!DNL Page Builder] erreurs CORS empêchant l’enregistrement des modifications dans le panneau d’administration en mode production'
description: Appliquez le correctif ACP2E-3838 pour résoudre le problème d’Adobe Commerce où les erreurs CORS [!DNL Page Builder] empêchent l’enregistrement des modifications dans le panneau d’administration en mode production.
feature: Page Builder, Page Content, Admin Workspace
role: Admin, Developer
exl-id: 0d590c0e-e21c-4553-a0a3-9332e22796f3
type: Troubleshooting
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '309'
ht-degree: 0%
---
# ACP2E-3838 : [!DNL Page Builder] erreurs CORS empêchant l’enregistrement des modifications dans le panneau d’administration en mode production

Le correctif ACP2E-3838 corrige le problème en raison duquel les erreurs CORS [!DNL Page Builder] empêchent l’enregistrement des modifications dans le panneau d’administration en mode production. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.64 est installée. L’ID du correctif est ACP2E-3838. Notez que ce problème doit être résolu dans Adobe Commerce 2.4.8.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.7-p3

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4-p9 - 2.4.4-p12, 2.4.5-p8 - 2.4.5-p11, 2.4.6-p6 - 2.4.6-p9, 2.4.7 - 2.4.7-p4

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

[!DNL Page Builder] erreurs CORS empêchent l’enregistrement des modifications dans le panneau d’administration en mode production.

<u>Procédure à suivre</u> :

1. Connectez-vous au panneau d’administration.
1. Accédez à **[!UICONTROL Content]** > **[!UICONTROL Pages]**.
1. Cliquez sur **[!UICONTROL Add New Page]** ou sélectionnez une page CMS existante et cliquez sur **[!UICONTROL Edit]**.
1. Cliquez sur **[!UICONTROL Edit with Page Builder]** pour ajouter un nouveau bloc de contenu ou modifier un bloc existant.
1. Apportez des modifications au contenu, par exemple en ajoutant du texte, des images ou d’autres éléments.
1. Cliquez sur le bouton **[!UICONTROL Save]**.

<u>Résultats attendus</u> :

Le contenu de la page doit être enregistré sans erreur.

<u>Résultats réels</u> :

1. L&#39;enregistrement des modifications [!DNL Page Builder] échoue.
1. La console du navigateur consigne les erreurs CORS.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
