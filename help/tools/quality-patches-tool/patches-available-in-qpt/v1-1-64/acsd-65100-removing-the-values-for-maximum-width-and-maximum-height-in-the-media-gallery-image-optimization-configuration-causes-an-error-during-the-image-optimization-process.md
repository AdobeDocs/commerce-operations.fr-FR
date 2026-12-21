---
title: 'ACSD-65100 : la suppression des valeurs [!UICONTROL Maximum Width] et [!UICONTROL Maximum Height] dans la configuration [!UICONTROL Media Gallery Image Optimization] entraîne une erreur'
description: Appliquez le correctif ACSD-65100 pour résoudre le problème d’Adobe Commerce où la suppression des valeurs [!UICONTROL Maximum Width] et [!UICONTROL Maximum Height] dans la configuration [!UICONTROL Media Gallery Image Optimization] provoque une erreur lors du processus d’optimisation des images.
feature: Media
role: Admin, Developer
exl-id: 86197602-19a1-41c2-b129-1f695f303ce5
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4ca54350-01cb-5b22-8966-5f2873dc6d90
    internal-label: Media
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-18
source-git-commit: ac422b32b3f7ae6980aef7a4f9f136ef23018701
workflow-type: tm+mt
source-wordcount: '286'
ht-degree: 0%
---
# ACSD-65100 : la suppression des valeurs [!UICONTROL Maximum Width] et [!UICONTROL Maximum Height] dans la configuration [!UICONTROL Media Gallery Image Optimization] entraîne une erreur

Le correctif ACSD-65100 corrige le problème en raison duquel la suppression des valeurs **[!UICONTROL Maximum Width]** et **[!UICONTROL Maximum Height]** dans la configuration **[!UICONTROL Media Gallery Image Optimization]** provoquait une erreur lors du processus d’optimisation des images. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.64 est installée. L’ID du correctif est ACSD-65100. Notez que ce problème doit être résolu dans Adobe Commerce 2.4.9.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.7-p3

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.7-P5

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Une erreur se produit lors du processus d’optimisation d’image lorsque les valeurs de **[!UICONTROL Maximum Width]** et **[!UICONTROL Maximum Height]** sont supprimées dans la configuration **[!UICONTROL Media Gallery Image Optimization]**.

<u>Procédure à suivre</u> :

1. Accédez à **[!UICONTROL Stores]** > *[!UICONTROL Settings]* > **[!UICONTROL Configuration]** > **[!UICONTROL Advanced]** > **[!UICONTROL System]** > **[!UICONTROL Media Gallery Image Optimization]**.
1. Supprimez les valeurs de **[!UICONTROL Maximum Width]** et **[!UICONTROL Maximum Height]**.
1. Nettoyez le cache de configuration.
1. Accédez à **[!UICONTROL Content]** > *[!UICONTROL Elements]* > **[!UICONTROL Pages]**.
1. Ouvrez n’importe quelle page à modifier.
1. Dans la zone de contenu :
   1. Select **[!UICONTROL Add Layout]** > **[!UICONTROL Row]**.
   1. Select **[!UICONTROL Add Elements]** > **[!UICONTROL Text]**.
   1. Dans l&#39;éditeur WYSIWYG, cliquez sur **[!UICONTROL Add Image]**.
   1. Chargez une image et sélectionnez **[!UICONTROL Add Selected]**.
1. Vérifiez le fichier `var/log/exception.log`.

<u>Résultats attendus</u> :

Aucune erreur.

<u>Résultats réels</u> :

Une erreur similaire à la suivante est consignée :

```text
report.ERROR: InvalidArgumentException: Invalid image dimensions. in /var/www/html/vendor/magento/framework/Image/Adapter/AbstractAdapter.php:630
```

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
