---
title: 'ACSD-57045 : les réécritures d’URL entraînent une boucle infinie de page après [!UICONTROL Website Root] décochée de [!UICONTROL Hierarchy]'
description: Appliquez le correctif ACSD-57045 pour résoudre le problème d’Adobe Commerce où les réécritures d’URL provoquent un bouclage de page infini après la désactivation de [!UICONTROL Website Root] dans [!UICONTROL Hierarchy].
feature: CMS
role: Admin, Developer
exl-id: 7beaee40-a392-4644-917e-c507e79bddcc
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ddbd0f6e-b569-5a04-8a70-55058777c373
    internal-label: CMS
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
source-wordcount: '481'
ht-degree: 0%
---
# ACSD-57045 : les réécritures d’URL entraînent une boucle infinie de page après [!UICONTROL Website Root] décochée de [!UICONTROL Hierarchy]

Le correctif ACSD-57045 corrige le problème où les réécritures d’URL entraînent une boucle infinie de page après que **[!UICONTROL Website Root]** a été décoché de **[!UICONTROL Hierarchy]**. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.49 est installée. L’ID du correctif est ACSD-57045. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.5.0.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.6-p2

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.5 - 2.4.6-p7

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Les réécritures d&#39;URL entraînent une boucle infinie de page après la désélection de **[!UICONTROL Website Root]** dans **[!UICONTROL Hierarchy]**.

<u>Procédure à suivre</u> :

1. Créez une page CMS nommée *Test-Parent*.
1. Créez une page nommée *Test-Child*, puis, dans la section **[!UICONTROL Hierarchy]**, sélectionnez **[!UICONTROL Website Root]** > **[!UICONTROL Parent]** et enregistrez.
1. Accédez à **[!UICONTROL Marketing]** > **[!UICONTROL URL Rewrites]**.
1. Notez qu’il existe deux nouvelles réécritures :
   * Chemin de requête vers *Test-Parent* qui pointe vers *cms/page/view/page_id/ID_NUMBER_FOR_PAGE*
   * Chemin d’accès de la requête vers *Test-Child* qui pointe vers *cms/page/view/page_id/ID_NUMBER_FOR_PAGE*
1. Rendez-vous sur le storefront et ajoutez *test-child* à l’URL. Vous devriez voir la page enfant.
1. Faites de même, mais ajoutez *test-parent/test-child/* à l’URL et affichez la même page.
1. Accédez à **[!UICONTROL Marketing]** > **[!UICONTROL URL Rewrites]** et sélectionnez **[!UICONTROL Add URL Rewrite]**. Choisissez les paramètres suivants :
   * Type : *Personnalisé*
   * Chemin d’accès de la requête : *test-parent/test-child*
   * Chemin cible : *test-child*
   * Type De Redirection : *Permanent (301)*
1. Rendez-vous sur le chemin *test-parent/test-child* et vous devriez être redirigé vers *test-child*.
1. Modifiez la page enfant (**[!UICONTROL Content]** > **[!UICONTROL Elements]** > **[!UICONTROL Pages]** > Choisir un enfant et sélectionner **[!UICONTROL Edit]**).
1. Dans la section **[!UICONTROL Hierarchy]**, conservez *Test-Parent* sélectionné, mais désélectionnez **[!UICONTROL Website Root]** et enregistrez.
1. Accédez à **[!UICONTROL Marketing]** > **[!UICONTROL URL Rewrites]** et notez que la redirection *test-child* vers *cms/page/view/page_id* est manquante et qu’à ce stade, elle est remplacée par un chemin qui pointe *test-child* vers *test-parent/test-child*.
1. Rendez-vous sur le storefront et essayez de consulter la page *Test-Child*.

<u>Résultats attendus</u> :

La page *Test-Child* est ouverte.

<u>Résultats réels</u> :

La page *Test-Child* n&#39;est pas ouverte. Le navigateur tente d’ouvrir la page *test-parent/test-child* en boucle infinie.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
