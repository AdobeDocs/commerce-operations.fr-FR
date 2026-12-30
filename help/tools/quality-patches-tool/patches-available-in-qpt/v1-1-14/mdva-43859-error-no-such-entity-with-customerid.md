---
title: 'MDVA-43859 : erreur « Aucune entité de ce type avec customerId = » consignée lors de la suppression d’une connexion client.'
description: Le correctif MDVA-43859 corrige le problème où l’erreur *Aucune entité de ce type avec customerId =* n’est consignée lorsqu’un client supprimé tente de se connecter. Ce correctif est disponible lorsque l’[Outil de correctifs de la qualité (QPT)](https://experienceleague.adobe.com/fr/docs/commerce-operations/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches) 1.1.14 est installé. L’ID du correctif est MDVA-43859. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.5.
feature: Variables
role: Admin
exl-id: b8451b08-978a-44a2-8664-4369e832423b
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 8d0b446f-5b16-5a10-b272-01143504a11c
    internal-label: System
subfeature_v2:
  - id: 2191e157-828a-5358-ad69-ebcaa8402915
    internal-label: Variables
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '415'
ht-degree: 0%
---
# MDVA-43859 : erreur « Aucune entité de ce type avec customerId = » consignée lors de la suppression d’une connexion client.

Le correctif MDVA-43859 corrige le problème où l’erreur *Aucune entité de ce type avec customerId =* n’est consignée lorsqu’un client supprimé tente de se connecter. Ce correctif est disponible lorsque l&#39;outil [Quality Patches Tool (QPT)](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.14 est installé. L’ID du correctif est MDVA-43859. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.5.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.2

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.1 - 2.4.4

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

L&#39;erreur *Aucune entité de ce type avec customerId =* n&#39;est consignée lorsqu&#39;un client supprimé tente de se connecter.

<u>Procédure à suivre</u> :

1. Créez un compte client à partir du serveur frontal.
1. Déconnectez-vous et connectez-vous au compte client créé à l’étape 1.
1. Chargez le serveur principal dans un autre navigateur et accédez à la grille du client.
1. Supprimez le client créé à l’étape 1.
1. Revenez au premier navigateur et essayez de vous déconnecter.

<u>Résultats attendus</u> :

Le client est redirigé vers la page de connexion sans erreur.

<u>Résultats réels</u> :

Le client obtient l&#39;erreur suivante : *Aucune entité de ce type avec customerId =*.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur l’outil de correctifs de la qualité, voir :

* Publication de l’outil de correctifs de qualité [Un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant l&#39;outil de correctifs de qualité](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!DNL Quality Patches Tool].

Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
