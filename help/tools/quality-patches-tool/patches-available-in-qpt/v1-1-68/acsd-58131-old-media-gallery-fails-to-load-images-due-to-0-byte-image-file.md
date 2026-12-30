---
title: 'ACSD-58131 : l’ancienne galerie de médias ne parvient pas à charger les images en raison du fichier image de 0 octet'
description: Appliquez le correctif ACSD-58131 pour résoudre le problème d’Adobe Commerce en raison duquel l’ancienne galerie de médias ne parvient pas à effectuer le rendu des images lorsqu’une image de 0 octet est présente dans le répertoire.
feature: Media
role: Admin, Developer
type: Troubleshooting
exl-id: 8fdca43d-b79f-4036-8694-de6fa1417a52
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
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '388'
ht-degree: 0%
---
# ACSD-58131 : l’ancienne galerie de médias ne parvient pas à charger les images en raison du fichier image de 0 octet

Le correctif ACSD-58131 corrige le problème où l’ancienne galerie de médias ne parvient pas à effectuer le rendu des images lorsqu’une image de 0 octet est présente dans le répertoire. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.68 est installée. L’ID du correctif est ACSD-58131. Notez que ce problème doit être résolu dans Adobe Commerce 2.5.0.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.6-p4

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.7-p6

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Lorsqu’une image de 0 octet est placée dans le répertoire de la galerie multimédia, l’ancienne galerie multimédia ne parvient pas à effectuer le rendu des images. Le système mis à jour ignore désormais les fichiers 0 octet non valides, affiche les images valides comme prévu et consigne un avertissement pour chaque fichier non valide.

```text
[2024-05-02T14:00:39.616459+00:00] report.WARNING: The image empty2.jpg is invalid and cannot be displayed in the gallery. [] []
```

<u>Procédure à suivre</u> :

1. Accédez à **[!UICONTROL Stores]** > **[!UICONTROL Configuration]** > **[!UICONTROL Advanced]** > **[!UICONTROL System]** > **[!UICONTROL Media Gallery]**.
1. Définir **[!UICONTROL Enable Old Media Gallery]** sur *Oui*.
1. Placez quelques images dans le répertoire `pub/media/wysiwyg`.
1. Créez une image de 0 octet dans le même répertoire à l’aide de `touch pub/media/wysiwyg/empty_image.png`.
1. Ajoutez une image à partir du répertoire `wysiwyg` via Page Builder sous n’importe quel contenu (par exemple, un bloc CMS) :
   1. Créez un bloc. Accédez à **[!UICONTROL Content]** > *[!UICONTROL Elements]* > **[!UICONTROL Blocks]** et cliquez sur **[!UICONTROL Add New Block]**.
   1. Modifiez la section de contenu à l’aide de Page Builder.
   1. Sous **[!UICONTROL Layout]**, faites glisser un nouveau **[!UICONTROL Row]** vers l’étape.
   1. Développez **[!UICONTROL Media]** et faites glisser un espace réservé **[!UICONTROL Image]** dans la ligne.
   1. Cliquez sur **[!UICONTROL Select from Gallery]**.
   1. Select le répertoire `wysiwyg` s&#39;il n&#39;est pas sélectionné par défaut.

<u>Résultats attendus</u> :

La galerie de médias reste fonctionnelle même si une image de 0 octet (ou tout autre fichier) existe.

<u>Résultats réels</u> :

La galerie de médias ne parvient pas à charger les images du répertoire `wysiwyg` en raison d’une erreur critique consignée `var/log/system.log` :

```text
[2024-03-22T05:00:55.100934+00:00] report.CRITICAL: Exception: Notice: getimagesizefromstring(): Error reading from ! in /app/project/vendor/magento/module-cms/Model/Wysiwyg/Images/Storage.php on line 426 in /app/project/vendor/magento/framework/App/ErrorHandler.php:62
```

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
