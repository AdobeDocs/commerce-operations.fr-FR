---
title: 'ACSD-53628 : le rapport de commande client CSV affiche des caractères spéciaux incorrects'
description: Appliquez le correctif ACSD-53628 pour résoudre le problème d’Adobe Commerce où le rapport de commande client CSV affiche des caractères spéciaux incorrects.
feature: Orders, Data Import/Export
role: Admin, Developer
exl-id: b6293efe-fbeb-4b1e-b408-34dc86228b8e
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 601e4abe-d9bf-58de-a779-32ed6794dcbe
    internal-label: Data Import/Export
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
source-wordcount: '295'
ht-degree: 0%
---
# ACSD-53628 : le rapport de commande client CSV affiche des caractères spéciaux incorrects

Le correctif ACSD-53628 corrige le problème en raison duquel le rapport de commande client CSV affiche des caractères spéciaux incorrects. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.37 est installée. L’ID du correctif est ACSD-53628. Notez que le problème a été résolu dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) : 2.4.5-p2

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) : 2.3.7 - 2.4.6-p2

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Le rapport de commande client CSV affiche des caractères spéciaux incorrects.

<u>Procédure à suivre</u> :

1. Remplacez **[!UICONTROL Base Currency]** et **[!UICONTROL Default Display Currency]** par l’euro dans la configuration de la devise.
1. Passer une commande.
1. Dans la barre latérale d’administration, accédez à **[!UICONTROL Reports]** > **[!UICONTROL Sales]** > **[!UICONTROL Orders]**.
1. Dates Select. Cliquez sur **[!UICONTROL Show Report]**. Cliquez sur **[!UICONTROL Export]** pour exporter le fichier CSV.

<u>Résultats attendus</u> :

Les caractères spéciaux d’un fichier CSV exporté s’affichent correctement dans Excel.

<u>Résultats réels</u> :

Le rapport de commande client CSV n’affiche pas correctement les caractères spéciaux.


## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
