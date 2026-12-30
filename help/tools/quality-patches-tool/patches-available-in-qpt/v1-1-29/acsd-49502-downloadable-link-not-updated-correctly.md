---
title: 'ACSD-49502 : lien téléchargeable non mis à jour correctement après la mise à jour de [!DNL staging]'
description: Appliquez le correctif ACSD-49502 pour résoudre le problème d’Adobe Commerce en raison duquel le lien téléchargeable n’est pas correctement mis à jour après l’application d’une mise à jour [!DNL staging] au produit téléchargeable.
feature: Staging
role: Admin
exl-id: 9bdc9a7e-4291-4438-9ba0-65fcab1f95bb
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 0054e3a7-7067-583b-bfd2-ab39dada9ab5
    internal-label: Staging
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '347'
ht-degree: 0%
---
# ACSD-49502 : lien téléchargeable non mis à jour correctement après la mise à jour de [!DNL staging]

Le correctif ACSD-49502 corrige le problème où le lien téléchargeable n&#39;est pas mis à jour correctement après l&#39;application d&#39;une mise à jour [!DNL staging] au produit téléchargeable. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.29 est installée. L’ID du correctif est ACSD-49502. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.5-p1

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.3 - 2.4.6

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Le lien téléchargeable n’est pas correctement mis à jour après l’application d’une mise à jour [!DNL staging] au produit téléchargeable.

<u>Procédure à suivre</u> :

1. Créez un produit téléchargeable avec des liens.
1. Créer un compte client et se connecter.
1. Ajoutez le produit téléchargeable au panier à partir du storefront.
1. Dans **[!UICONTROL Admin]**, planifiez une nouvelle mise à jour pour le produit téléchargeable et attendez la fin de la mise à jour planifiée.
1. Effectuez la commande sur le storefront.

<u>Résultats attendus</u> :

Les liens téléchargeables sont conservés lors de l’utilisation de mises à jour planifiées lorsque des produits précédemment ajoutés se trouvent dans le panier.

<u>Résultats réels</u> :

Il manque des liens téléchargeables sous les pages d&#39;affichage *[!UICONTROL My Account]* ([!UICONTROL My Downloadable Products]) et de commande du client dans **[!UICONTROL Admin]**.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
