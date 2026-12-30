---
title: 'ACSD-62872 : les mises à jour de planification ne sont pas validées correctement'
description: Appliquez le correctif ACSD-62872 pour résoudre le problème d’Adobe Commerce avec la validation d’attribut unique où les mises à jour planifiées sont validées de manière incorrecte.
feature: Catalog Management, Admin Workspace
role: Admin, Developer
exl-id: bd0d452b-aae3-4682-8a2c-471a7f8bf132
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: e7dae43f-215c-4cdf-90d3-c5a461a6e669
    internal-label: Admin tools and workspace
subfeature_v2:
  - id: bb2df8be-afdd-4818-b6b5-95ca1dd3bc3a
    internal-label: Admin workspace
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
# ACSD-62872 : les mises à jour de planification ne sont pas validées correctement

Le correctif ACSD-62872 corrige le problème lié à la validation d’attributs uniques lorsque les mises à jour planifiées sont validées de manière incorrecte. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.56 est installée. L’ID du correctif est ACSD-62872. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.8.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.6-p5

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.7 - 2.4.7-p3

>[!NOTE]
>
>Le correctif est marqué comme obsolète pour les versions 2.4.4 à 2.4.6-p8 dans la version 1.1.58 de QPT.

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

La mise à jour planifiée d’un attribut personnalisé est incorrectement validée.

<u>Procédure à suivre</u> :

1. Créez un attribut personnalisé pour les catégories.
1. Accédez à **[!UICONTROL Catalog]** > **[!UICONTROL Categories]**.
1. Créez une nouvelle catégorie.
1. Dans la même catégorie, accédez à la section **[!UICONTROL Scheduled Updates]**.
1. Configurez une nouvelle mise à jour pour cette catégorie à tout moment ultérieur.
1. Avant de commencer la mise à jour planifiée, essayez de modifier la mise à jour planifiée créée pour la catégorie.

<u>Résultats attendus</u> :

Doit pouvoir mettre à jour la mise à jour planifiée.

<u>Résultats réels</u> :

Une erreur est générée : *La valeur de l&#39;attribut « Attribut personnalisé » n&#39;est pas unique. Définissez une valeur unique et réessayez.*

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
