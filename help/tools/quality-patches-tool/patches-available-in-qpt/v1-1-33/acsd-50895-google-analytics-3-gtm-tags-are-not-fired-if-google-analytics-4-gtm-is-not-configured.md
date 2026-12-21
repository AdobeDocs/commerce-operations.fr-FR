---
title: 'ACSD-50895 : [!DNL Google Analytics] les balises 3 GTM ne sont pas déclenchées si [!DNL Google Analytics] 4 GTM n’est pas configuré'
description: Appliquez le correctif ACSD-50895 pour résoudre le problème d’Adobe Commerce où [!DNL Google Analytics] 3 GTM balises ne sont pas déclenchées si [!DNL Google Analytics] 4 GTM n’est pas configuré.
role: Admin
exl-id: 871e2ca1-dc10-435c-9325-62f5b9b673ad
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-18
source-git-commit: ac422b32b3f7ae6980aef7a4f9f136ef23018701
workflow-type: tm+mt
source-wordcount: '321'
ht-degree: 0%
---
# ACSD-50895 : [!DNL Google Analytics] les balises 3 GTM ne sont pas déclenchées si [!DNL Google Analytics] 4 GTM n’est pas configuré

Le correctif ACSD-50895 corrige le problème où [!DNL Google Analytics] 3 GTM balises ne sont pas déclenchées si [!DNL Google Analytics] 4 GTM n’est pas configuré. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.33 est installée. L’ID du correctif est ACSD-50895. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.5-p1

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.5 - 2.4.6-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

[!DNL Google Analytics] 3 GTM ne sont pas déclenchés si [!DNL Google Analytics] 4 GTM n’est pas configuré.

<u>Procédure à suivre</u> :

1. Connectez-vous en tant qu’utilisateur administrateur.
1. Activer **[!DNL Google Analytics 3]** et **[!DNL Google Tag Manager]** dans **Admin** > **Store** > **Configuration** > **Sales** > **Google API** > **Google Analytics**.
1. Ne pas activer **[!DNL Google Analytics 4]** et **[!DNL Google Tag Manager]**.
1. Ouvrez la page produit sur le storefront.

<u>Résultats attendus</u> :

Les balises GTM sont déclenchées lorsque seulement **[!DNL Google Analytics]** 3 GTM est activé.

<u>Résultats réels</u> :

Les balises GTM ne sont pas déclenchées lorsque **[!DNL Google Analytics]** 4 GTM est désactivé.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
