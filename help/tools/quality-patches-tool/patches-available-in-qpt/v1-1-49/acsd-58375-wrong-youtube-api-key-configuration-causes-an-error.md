---
title: 'ACSD-58375 : une clé API YouTube mal configurée entraîne une erreur lors de l’ajout de vidéo au niveau de la vue du magasin'
description: Appliquez le correctif ACSD-58375 pour résoudre le problème d’Adobe Commerce où une configuration incorrecte de la clé API YouTube provoque une erreur lors de l’ajout d’une vidéo YouTube au niveau de la vue du magasin.
feature: Catalog Management, Configuration
role: Admin, Developer
exl-id: 24187308-d9dc-4ce2-9cfa-70ccb7726a5b
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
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
source-wordcount: '372'
ht-degree: 0%
---
# ACSD-58735 : une clé API YouTube mal configurée entraîne une erreur lors de l’ajout de vidéo au niveau de la vue du magasin

Le correctif ACSD-58735 corrige le problème en raison duquel une configuration incorrecte de la clé API YouTube provoque une erreur lors de l’ajout d’une vidéo YouTube au niveau de la vue du magasin. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.49 est installée. L’ID du correctif est ACSD-58735. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.8.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.5-p2

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.2 - 2.4.6-p7

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Une mauvaise configuration de la clé API YouTube entraîne une erreur lors de l’ajout d’une vidéo YouTube au niveau de l’affichage du magasin.

<u>Procédure à suivre</u> :

1. Accédez à Admin > **[!UICONTROL Stores]** > **[!UICONTROL Configuration]** > **[!UICONTROL Catalog]** > **[!UICONTROL Product Video]**.
1. Remplacez le niveau *Étendue* par *[!UICONTROL Main Website]*.
1. Ajoutez la clé API YouTube.
1. Accédez à **[!UICONTROL Catalog]** > **[!UICONTROL Products]**.
1. Select un produit et faites défiler l’écran jusqu’à *[!UICONTROL Images and Video]*. Cliquez sur **[!UICONTROL Add Video]**.
1. Copiez un lien vidéo YouTube et collez-le dans le champ Lien vidéo . Sortez du champ .

<u>Résultats attendus</u> :

La clé API YouTube a une portée globale et est masquée au niveau du site web.

<u>Résultats réels</u> :

L’erreur suivante est générée : *La vidéo n’est pas affichée pour la raison suivante : clé API non valide. Transmettez une clé API valide*.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
