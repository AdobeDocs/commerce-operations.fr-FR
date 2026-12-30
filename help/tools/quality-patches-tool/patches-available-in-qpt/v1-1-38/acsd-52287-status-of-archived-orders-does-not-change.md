---
title: 'ACSD-52287 : le statut des commandes archivées ne change pas'
description: Appliquez le correctif ACSD-52287 pour résoudre le problème Adobe Commerce où le statut des commandes archivées ne change pas de *terminé* à *fermé* sur la grille après la soumission de l'avoir.
feature: Orders, Checkout
role: Admin, Developer
exl-id: 012f49ba-fdc1-4e1e-87fe-7b9c661f231b
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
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
source-wordcount: '422'
ht-degree: 0%
---
# ACSD-52287 : le statut des commandes archivées ne change pas

Le correctif ACSD-52287 corrige le problème où le statut des commandes archivées ne change pas de *terminées* à *fermées* sur la grille après la soumission de l&#39;avoir. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.38 est installée. L’ID du correctif est ACSD-52287. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.5-p2

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.3.7 - 2.4.6-p2

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Le statut des commandes archivées ne change pas de *terminées* à *clôturées* sur la grille après l&#39;envoi de l&#39;avoir.

<u>Procédure à suivre</u> :

1. Configurez *[!UICONTROL Asynchronous Indexing]*.
   * Dans la barre latérale d’administration, accédez à **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]**.
   * Dans le panneau de gauche, développez la section **[!UICONTROL Advanced]** et choisissez **[!UICONTROL Developer]** sous-jacent.
   * Développez la section **[!UICONTROL Grid Settings]**.
   * Définir *[!UICONTROL Asynchronous indexing]* sur *Oui*.
   * Cliquez sur **[!UICONTROL Save Config]**.
1. Configurez le *[!UICONTROL Order Archive]*.
   * Dans la barre latérale d’administration, accédez à **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]**.
   * Dans le panneau de gauche, développez la section **[!UICONTROL Sales]** et choisissez **[!UICONTROL Sales]** sous-jacent.
   * Développez la section **[!UICONTROL Orders, Invoices, Shipments, Credit Memos Archiving]**.
   * Définir *[!UICONTROL Enable Archiving]* sur *Oui* (laisser le reste des configurations par défaut).
   * Cliquez sur **[!UICONTROL Save Config]**.
1. Passer une commande sur le serveur frontal.
1. Exécutez [!DNL cron] pour que l’ordre d’apparition dans le *[!UICONTROL Admin Order Grid]* soit respecté.
1. Facturer et expédier la commande pour mettre à jour le statut de la commande sur *Terminé*.
1. Exécutez [!DNL cron] pour mettre à jour *[!UICONTROL Sales Order Grid]* avec le dernier statut de commande.
1. Archivez la commande.
1. Accédez à *[!UICONTROL Archived order grid]*.
1. Ouvrez la commande archivée et remboursez la commande hors ligne en créant un [!UICONTROL Credit Memo] pour que le [!UICONTROL Order status] : *Fermé*.
1. Exécutez [!DNL cron] plusieurs fois.
1. Vérifiez le *[!UICONTROL Archived order grid]* pour connaître le nouveau statut de la commande.

<u>Résultats attendus</u> :

La commande s&#39;affiche sous la forme *Fermée*.

<u>Résultats réels</u> :

La commande s&#39;affiche comme *Terminée*.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
