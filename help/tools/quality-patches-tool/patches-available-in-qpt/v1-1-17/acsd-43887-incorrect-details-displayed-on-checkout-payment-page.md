---
title: 'ACSD-43887 : détails incorrects affichés sur la page de paiement de la commande'
description: Le correctif ACSD-43887 corrige le problème d’affichage de détails incorrects sur la page de paiement de la commande lorsque les bons de commande pour les entreprises sont activés. Ce correctif est disponible lorsque l’outil [Outil de correctifs de la qualité (QPT)](https://experienceleague.adobe.com/fr/docs/commerce-operations/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches) 1.1.17 est installé. L’ID du correctif est ACSD-43887. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.6.
feature: B2B, Checkout, Orders, Payments, User Account
role: Admin
exl-id: e150f093-9f1a-4ba5-bdcf-90e7f42a29c3
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
  - id: 4560f5f5-d00c-5b5d-b61b-369d85ef7a26
    internal-label: User Account
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
subfeature_v2:
  - id: f56d26ed-050b-4fb7-b29b-8e6e994e80a2
    internal-label: B2B
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '589'
ht-degree: 0%
---
# ACSD-43887 : détails incorrects affichés sur la page de paiement de la commande

Le correctif ACSD-43887 corrige le problème d’affichage de détails incorrects sur la page de paiement de la commande lorsque les bons de commande pour les entreprises sont activés. Ce correctif est disponible lorsque l&#39;outil [Quality Patches Tool (QPT)](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.17 est installé. L’ID du correctif est ACSD-43887. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.6.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.3

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.2 - 2.4.4

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Des détails incorrects s’affichent sur la page de paiement de la commande lorsque les commandes fournisseur pour les sociétés sont activées.

<u>Conditions Préalables</u> :

1. Les modules B2B sont installés.
1. Activer la société est défini sur _Oui_. Accédez à **Magasins** > **Configurations** > **Général** > **Fonctionnalités B2B** > **Activer l’entreprise** > **Oui**.
1. Activer les commandes fournisseur est défini sur _Oui_. Accédez à **Configuration de l&#39;approbation des commandes** > **Activer les commandes** > **Oui**.
1. PayPal Express est configuré comme mode de paiement.

<u>Procédure à suivre</u> :

1. Créez un produit virtuel.
1. Enregistrez un compte d’entreprise du serveur frontal auprès d’un administrateur d’entreprise.
1. Approuvez le compte d&#39;entreprise à partir du serveur principal et définissez **Activer les commandes fournisseur** sur _Oui_ lors de l&#39;approbation de l&#39;entreprise.
1. Accédez au serveur frontal et connectez-vous à l’aide du compte administrateur de la société créé à l’étape 2.
1. Créez un « utilisateur par défaut » pour la société. Accédez à **Utilisateur de la société** > **Ajouter un nouvel utilisateur**.
1. Créez une « Règle d’approbation » pour la société. Accédez à **Règles d’approbation** > **Ajouter une nouvelle règle**.

   * Type de règle : Total de la commande
   * Total de la commande : est supérieur ou égal à 1 $
   * Nécessite l&#39;approbation de : Administrateur d&#39;entreprise

1. Déconnectez-vous et connectez-vous à l’aide du compte « Utilisateur par défaut ».
1. Ajoutez au panier le produit virtuel créé à l’étape 1 et passez en caisse.
1. Select PayPal Express comme mode de paiement et cliquez sur **Passer une commande**.
1. Déconnectez-vous et connectez-vous à l’aide du compte administrateur de la société.
1. Accédez à **Mes commandes** et à partir de **Commandes d’achat d’entreprise**, cliquez sur **Afficher** pour la commande créée à l’étape neuf.
1. Validez la commande fournisseur. Le statut de la commande fournisseur doit être « Approuvé : Paiement en attente ».
1. Déconnectez-vous et connectez-vous à l’aide du compte « Utilisateur par défaut » de l’entreprise.
1. Accédez à **Mes commandes** > **Afficher** > **Passer une commande**.
1. Vérifiez le **récapitulatif de la commande**.

<u>Résultats attendus</u> :

La synthèse des commandes affiche des valeurs correctes non nulles.

<u>Résultats réels</u> :

La valeur totale du résumé de la commande est zéro.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur l’outil de correctifs de la qualité, voir :

* Publication de l’outil de correctifs de qualité [Un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant l&#39;outil de correctifs de qualité](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!DNL Quality Patches Tool].

Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
