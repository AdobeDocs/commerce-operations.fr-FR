---
title: 'ACSD-64111 : corrige l’erreur *InvalidArgumentException: La classe n’existe pas* lors de la définition de conditions imbriquées pour un composant de produit dans [!DNL Page Builder]'
description: Appliquez le correctif ACSD-64111 pour résoudre le problème d’Adobe Commerce où l’ajout d’une combinaison de conditions à une condition de widget Produits dans Page Builder renvoie une InvalidArgumentException car la classe n’existe pas dans vendor/magento/module-rule/Model/ConditionFactory.php.
feature: Products, Page Builder
role: Admin, Developer
exl-id: dc39c65b-fb78-4105-b0e8-92a78b49adaf
type: Troubleshooting
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '339'
ht-degree: 0%
---
# ACSD-64111 : corrige l’erreur *InvalidArgumentException: la classe n’existe pas* lors de la définition de conditions imbriquées pour un composant de produit dans [!DNL Page Builder]

Le correctif ACSD-64111 corrige le problème suivant : *InvalidArgumentException: La classe n’existe pas*. L’erreur se produit dans `vendor/magento/module-rule/Model/ConditionFactory.php:50` lors de la définition de conditions imbriquées pour un composant de produit dans [!DNL Page Builder]. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.60 est installée. L’ID du correctif est ACSD-64111. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.8.

## Produits et versions concernés


* Adobe Commerce (toutes les méthodes de déploiement) 2.4.6-p8

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.7-p4

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Une erreur *InvalidArgumentException : la classe n’existe pas dans /app/&lt;id de projet\>/vendor/magento/module-rule/Model/ConditionFactory.php* est générée lors de l’ajout d’un *[!UICONTROL Conditions Combination]* dans la condition de widget Produits [!DNL Page Builder].

<u>Procédure à suivre</u> :

1. Connectez-vous à l’administration d’Adobe Commerce.
1. Accédez à **[!UICONTROL Content]** > *[!UICONTROL Elements]* > **[!UICONTROL Pages]**.
1. Ajoutez une nouvelle page (ou modifiez une page existante).
1. Développez la section **[!UICONTROL Content]** et cliquez sur **[!UICONTROL Edit with Page Builder]**.
1. Ajoutez une nouvelle ligne, puis le widget **[!UICONTROL Products]**.
1. Configurez le widget **[!UICONTROL Products]**.
1. Sélectionnez **[!UICONTROL Condition]** sous **[!UICONTROL Select Products By]**.
1. Ajoutez une nouvelle condition et sélectionnez **[!UICONTROL Conditions Combination]** dans la liste déroulante.

<u>Résultats attendus</u> :

Aucune erreur dans les journaux.

<u>Résultats réels</u> :

L’exception ci-dessous est enregistrée dans les journaux :

*report.CRITICAL : InvalidArgumentException : la classe n’existe pas dans vendor/magento/module-rule/Model/ConditionFactory.php:50*

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .


## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
