---
title: 'ACSD-46541 : un utilisateur administrateur ne peut pas créer d''avoir si un article de commande est supprimé'
description: Appliquez le correctif ACSD-46541 pour résoudre le problème d’Adobe Commerce en raison duquel, une fois qu’un produit est supprimé, vous ne pouvez pas créer d’avoir dans l’administrateur Adobe Commerce.
feature: Admin Workspace, Orders, Returns
role: Admin
exl-id: c46ee888-92b1-4798-bd2b-1a082fd1406a
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: ac07462c-732c-5c1c-947b-4ce533b4fcfb
    internal-label: Returns
  - id: e7dae43f-215c-4cdf-90d3-c5a461a6e669
    internal-label: Admin tools and workspace
subfeature_v2:
  - id: bb2df8be-afdd-4818-b6b5-95ca1dd3bc3a
    internal-label: Admin workspace
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '335'
ht-degree: 0%
---
# ACSD-46541 : un utilisateur administrateur ne peut pas créer d&#39;avoir si un article de commande est supprimé

Le correctif ACSD-46541 corrige le problème en raison duquel un utilisateur administrateur ne peut pas créer d’avoir en cas de suppression d’un élément de commande. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.21 est installée. L’ID du correctif est ACSD-46541. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.6.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.3-p1

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.0 - 2.4.3-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Une fois qu’un produit est supprimé, vous ne pouvez pas créer d’avoir dans l’administrateur Commerce.

<u>Procédure à suivre</u> :

1. Connectez-vous à l’administration Commerce.
1. Créer une commande.
1. Facture la commande.
1. Supprimez le produit de la commande.
1. Cliquez sur le lien **[!UICONTROL Credit Memo]** sur la page de modification de la commande.
1. Cliquez sur **[!UICONTROL Refund Offline]** pour créer un avoir.

<u>Résultats attendus</u> :

Un avoir a été créé.

<u>Résultats réels</u> :

Les _produits suivants avec les SKU demandés sont introuvables : SKU001_ affichages d&#39;erreur.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
