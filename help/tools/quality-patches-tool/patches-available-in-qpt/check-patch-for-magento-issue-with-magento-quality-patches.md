---
title: Vérifiez que le correctif ne présente aucun problème avec l’outil de correctifs de qualité d’Adobe Commerce.
description: Cet article présente l’outil de correctifs de la qualité (QPT) et contient des liens vers des ressources expliquant comment l’utiliser.
feature: Tools and External Services
role: Admin
exl-id: 4d651c3c-95ad-4b53-bf77-92758acb795d
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 125c1f49-aefd-5f34-a252-288937f95f6b
    internal-label: Marketing Tools
subfeature_v2:
  - id: 618ab558-d6ad-5352-99d6-d5702c6fdf80
    internal-label: Tools and External Services
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: a3013213045d429e3534415b035c1967d5f57d72
workflow-type: tm+mt
source-wordcount: '456'
ht-degree: 0%
---
# Vérifiez que le correctif ne présente aucun problème avec l’outil de correctifs de qualité d’Adobe Commerce.

Cet article présente l’outil de correctifs de la qualité (QPT) et contient des liens vers des ressources expliquant comment l’utiliser.

## Produits et versions concernés

* Adobe Commerce On-premise, toutes les [versions prises en charge](https://www.adobe.com/content/dam/cc/en/legal/terms/enterprise/pdfs/Adobe-Commerce-Software-Lifecycle-Policy.pdf)
* Adobe Commerce sur les infrastructures cloud, toutes les [versions prises en charge](https://www.adobe.com/content/dam/cc/en/legal/terms/enterprise/pdfs/Adobe-Commerce-Software-Lifecycle-Policy.pdf)

## Qu’est-ce que l’outil de correctifs de qualité ?

L’outil [Correctifs de qualité](https://github.com/magento/quality-patches) (QPT) est un correctif individuel développé par Adobe et la communauté Magento Open Source.

Il permet d’effectuer les opérations suivantes :

* appliquez les correctifs de qualité inclus dans le package
* rétablir les correctifs précédemment appliqués
* affichez les informations générales sur les correctifs de qualité disponibles pour la version installée d’Adobe Commerce.

Voici un exemple du tableau d’état auquel vous pouvez accéder pour afficher les correctifs disponibles :

![Tableau de statut de l&#39;outil de correctifs de qualité indiquant les correctifs disponibles et leur statut d&#39;installation](/help/assets/tools/status_table.png)

L’outil a pour but de vous permettre d’utiliser des correctifs en libre-service pour résoudre les problèmes que vous pourriez rencontrer avec Adobe Commerce, ou d’appliquer facilement des correctifs recommandés par la prise en charge d’Adobe Commerce.

>[!NOTE]
>
>QPT est réservé aux correctifs de qualité uniquement. Les correctifs de sécurité sont disponibles dans le [Centre de sécurité Magento](/help/release/release-notes/overview.md).

## Correctifs disponibles dans l’outil de correctifs de la qualité

Consultez [Outil de correctifs de qualité](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans notre documentation destinée aux développeurs pour obtenir la liste des correctifs disponibles.

## Installation et utilisation de l’outil de correctifs de qualité

Les commandes d’installation et d’utilisation sont différentes pour Adobe Commerce On-Premise et Adobe Commerce sur l’infrastructure cloud, car pour le cloud, le package QPT est inclus dans le package ece-tools.

### Installation et utilisation de QPT pour Adobe Commerce On-Premise

Veuillez consulter le [Guide de mise à jour logicielle > Correctifs](/help/tools/quality-patches-tool/usage.md) dans notre documentation destinée aux développeurs pour plus d&#39;informations sur l&#39;installation et l&#39;utilisation de QPT pour appliquer et rétablir des correctifs.

### Installation et utilisation de QPT pour Adobe Commerce sur une infrastructure cloud

Consultez [Cloud for Adobe Commerce > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans notre documentation destinée aux développeurs pour plus d’informations sur l’installation et l’utilisation de QPT pour appliquer et rétablir des correctifs sur Adobe Commerce sur l’infrastructure cloud.

## Lecture connexe

* Notes de mise à jour de l’outil de correctifs de qualité {#quality-patches-tool-release-notes}
  * [Notes de mise à jour de l’outil de correctifs de qualité version 1.0.3-1.0.26](/help/tools/quality-patches-tool/quality-patches-tool-release-notes/release-notes-1-0-x.md)
  * [Notes de mise à jour de l’outil de correctifs de qualité v1.1.0-1.1.X](/help/tools/quality-patches-tool/quality-patches-tool-release-notes/release-notes-1-1-x.md)
* [Comment appliquer les correctifs de compositeur fournis par Adobe](https://experienceleague.adobe.com/fr/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/how-to-apply-a-composer-patch-provided-by-magento) dans le _Guide des outils et de l&#39;assistance d&#39;Adobe_.
