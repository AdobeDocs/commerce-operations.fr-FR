---
title: 'ACSD-51431 : le statut de l''indexeur est *[!UICONTROL Working]* même s''il n''y a aucune entrée dans le journal des modifications'
description: Appliquez le correctif ACSD-51431 pour résoudre le problème Adobe Commerce où le statut de l'indexeur est *[!UICONTROL Working]* même s'il n'y a aucune entrée dans le journal des modifications.
feature: Logs, Price Indexer
role: Admin
exl-id: c87c059b-f435-468d-a7fe-e6786fdba1f8
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 125c1f49-aefd-5f34-a252-288937f95f6b
    internal-label: Marketing Tools
subfeature_v2:
  - id: 3c398179-d35a-51ba-b317-6c5b95feef5e
    internal-label: Logs
  - id: b0d35b91-b9b0-5983-b37c-f35bd2650b53
    internal-label: Price Indexer
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '322'
ht-degree: 0%
---
# ACSD-51431 : le statut de l&#39;indexeur est *[!UICONTROL Working]* même s&#39;il n&#39;y a aucune entrée dans le journal des modifications

Le correctif ACSD-51431 corrige le problème de performances en raison duquel le statut de l&#39;indexeur est *[!UICONTROL Working]* même s&#39;il n&#39;existe aucune entrée dans le journal des modifications. Ce correctif est disponible lorsque la version [!DNL Quality Patches Tool (QPT)] 1.1.33 est installée. L’ID du correctif est ACSD-51431. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.6

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.3.7 - 2.4.6-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Le statut de l&#39;indexeur est *[!UICONTROL Working]* même s&#39;il n&#39;existe aucune entrée dans le journal des modifications.

<u>Procédure à suivre</u> :

1. Définir **[!UICONTROL indexers]** sur [!UICONTROL Update on Schedule].
1. Configurez la tâche cron pour qu’elle s’exécute toutes les minutes.
1. Enregistrez les modifications apportées à différents produits simultanément.
1. Exécuter `bin/magento indexer:status` dans quelques minutes.

<u>Résultats attendus</u> :

Les modifications sont traitées et les indexeurs ont le statut *[!UICONTROL Ready]*. Le statut *[!UICONTROL Schedule]* est *[!UICONTROL idle (0 in the backlog)]*.

<u>Résultats réels</u> :

Les modifications sont traitées et les indexeurs ont le statut *[!UICONTROL Ready]*. Cependant, le statut *[!UICONTROL Schedule]* affiche *[!UICONTROL working (0 in the backlog)]*.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
