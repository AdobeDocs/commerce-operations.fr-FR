---
title: 'ACSD-63283 : résolution des problèmes d’e-mail et de placement de commande [!UICONTROL Gift Registry] dans Adobe Commerce'
description: Appliquez le correctif ACSD-63283 pour résoudre le problème d’Adobe Commerce où la commande d’éléments à partir de [!UICONTROL Gift Registry] entraîne une exception et garantit que [!UICONTROL Gift Registry Updates] inclut uniquement les éléments corrects.
feature: Gift, Shopping Cart
role: Admin, Developer
exl-id: cff5b9e6-56ee-4df2-961a-6d90ec83c0c2
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4fc0a729-4349-5307-bd06-1b4bfbaf5d0c
    internal-label: Gift
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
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
source-wordcount: '396'
ht-degree: 0%
---
# ACSD-63283 : résolution des problèmes d’e-mail et de placement de commande [!UICONTROL Gift Registry] dans Adobe Commerce

Le correctif ACSD-63283 corrige le problème où la commande d’éléments à partir de [!UICONTROL Gift Registry] provoque une exception et s’assure que [!UICONTROL Gift Registry Updates] inclut uniquement les éléments corrects. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.58 est installée. L’ID du correctif est ACSD-63283. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.8.

>[!NOTE]
>Ce correctif remplace et étend le correctif [ACSD-56280](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-44/acsd-56280-gift-registry-purchases-are-not-completed.md) QPT.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

Adobe Commerce (toutes les méthodes de déploiement) 2.4.6-p3

**Compatible avec les versions d’Adobe Commerce :**

Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

La fonctionnalité [!UICONTROL Gift Registry] d’Adobe Commerce est affectée par deux problèmes importants :

* Lorsqu&#39;un client passe une commande pour des articles de son [!UICONTROL Gift Registry], le processus échoue en raison d&#39;une exception déclenchée.
* En outre, l’e-mail [!UICONTROL Gift Registry Updates] envoyé au propriétaire du registre inclut incorrectement des articles de toutes les caisses cadeaux, au lieu de limiter les mises à jour aux articles du registre spécifique mis à jour.

<u>Procédure à suivre</u> :

1. Créez deux produits : Produit A et Produit B.
1. Créez deux clients : Client A et Client B.
1. Connectez-vous en tant que client A et créez un nouveau [!UICONTROL Gift Registry].
1. Accédez à la page produit du produit A et ajoutez-la à [!UICONTROL Wishlist]. Ouvrez [!UICONTROL Wishlist Page] et déplacez le produit A vers [!UICONTROL Gift Registry] à l’aide de [!UICONTROL Add to Gift Registry].
1. Connectez-vous en tant que client B, créez un nouveau [!UICONTROL Gift Registry] et ajoutez-y le produit B.
1. En tant que client B, partagez le [!UICONTROL Gift Registry] par e-mail : **[!UICONTROL My Account]> [!UICONTROL Gift Registry] >[!UICONTROL Share]**.
1. Déconnectez-vous en tant que client B.
1. Cliquez sur le lien reçu dans l’e-mail. Ajoutez le produit B à [!UICONTROL Cart] et passez une commande.

<u>Résultats attendus</u> :

Le client B reçoit l’e-mail avec les articles mis à jour uniquement de son registre des cadeaux.

<u>Résultats réels</u> :

Le client B reçoit l’e-mail contenant les articles de toutes les caisses cadeaux.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .


## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
