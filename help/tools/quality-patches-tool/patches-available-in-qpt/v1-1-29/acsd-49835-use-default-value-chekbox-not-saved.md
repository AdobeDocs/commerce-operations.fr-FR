---
title: 'ACSD-49835 : la case à cocher [!UICONTROL Use Default Value] n’est pas enregistrée'
description: Appliquez le correctif ACSD-49835 pour résoudre le problème d’Adobe Commerce où la case à cocher [!UICONTROL Use Default Value] n’est pas correctement enregistrée au niveau du magasin pour un attribut à sélection multiple.
feature: Storefront
role: Admin
exl-id: e8d5a95f-b17d-49fc-a6d3-e03554667438
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '319'
ht-degree: 0%
---
# ACSD-49835 : la case à cocher [!UICONTROL Use Default Value] n’est pas enregistrée

Le correctif ACSD-49835 corrige le problème en raison duquel la case à cocher [!UICONTROL Use Default Value] n’est pas correctement enregistrée au niveau du magasin pour un attribut à sélection multiple. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.29 est installée. L’ID du correctif est ACSD-49835. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.5-p1

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.5 - 2.4.6

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

La case à cocher [!UICONTROL Use Default Value] n’est pas correctement enregistrée au niveau du magasin pour un attribut à sélection multiple.

<u>Procédure à suivre</u> :

1. Créez un **[!UICONTROL Multiple-select Attribute]** dans **[!UICONTROL Stores]** > **[!UICONTROL Attributes]** > **[!UICONTROL Product]** et ajoutez-le à un jeu d’attributs.
1. Accédez à un **[!UICONTROL Product]** et enregistrez **[!UICONTROL Values]** dans **[!UICONTROL All Store Views (Default Scope)]**.
1. Accédez à un **[!UICONTROL Store View Scope]** spécifique et enregistrez le produit.
1. Accédez à **[!UICONTROL Store View Scope]** et cochez la case **[!UICONTROL Use Default Value]**.

<u>Résultats attendus</u> :

Les valeurs d’attribut à sélection multiple sont correctement enregistrées lorsque vous cochez la case [!UICONTROL Use Default Value] dans [!UICONTROL Store View Scope].

<u>Résultats réels</u> :

Les valeurs d’attribut à sélection multiple ne sont pas correctement enregistrées lorsque vous cochez la case [!UICONTROL Use Default Value] dans le champ [!UICONTROL Store View Scope].

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
