---
title: 'ACSD-61348 : éléments de liste de souhaits visibles via GraphQL mais pas sur storefront'
description: Appliquez le correctif ACSD-61348 pour résoudre le problème d’Adobe Commerce où les éléments de liste de souhaits sont visibles via GraphQL, mais pas sur le storefront dans un environnement multi-sites web.
feature: Customers
role: Admin, Developer
exl-id: fcba2c28-077d-4663-b129-7da436e2791d
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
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
source-wordcount: '309'
ht-degree: 0%
---
# ACSD-61348 : éléments de liste de souhaits visibles via GraphQL mais pas sur storefront

Le correctif ACSD-61348 corrige le problème où les éléments de liste de souhaits sont visibles via GraphQL, mais pas sur le storefront dans un environnement multi-sites web. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.55 est installée. L’ID du correctif est ACSD-61348. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.8.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

Adobe Commerce (toutes les méthodes de déploiement) 2.4.6-p5

**Compatible avec les versions d’Adobe Commerce :**

Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Les éléments de liste de souhaits sont visibles via GraphQL, mais pas sur le storefront dans un environnement multi-site web.

<u>Procédure à suivre</u> :

1. Configurez deux sites web.
1. Accédez à **[!UICONTROL Config Customers]** > **[!UICONTROL Customer Configuration]** > **[!UICONTROL Account Sharing Options]** et définissez **[!UICONTROL Share Customer Accounts]** sur *[!UICONTROL Global]*.
1. Accédez à **[!UICONTROL Config Customers]** > **[!UICONTROL Wishlist]** > **[!UICONTROL General Options]** et définissez **[!UICONTROL Enable Multiple Wish Lists]** sur *Oui*.
1. Accédez à **[!UICONTROL Config General]** > **[!UICONTROL Web]** et définissez **[!UICONTROL Add Store Code to URLs]** sur *Oui*.
1. Créez un produit simple et affectez-le au deuxième site web.
1. Créer un client et se connecter.
1. Ajouter un produit à la liste de souhaits.
1. Attribuez le produit au site web par défaut.
1. Accédez à la page *[!UICONTROL Wishlist]* sur le site web par défaut.

<u>Résultats attendus</u> :

Le produit est sur la liste de souhaits.

<u>Résultats réels</u> :

Aucun produit n&#39;est sur la liste de souhaits.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
