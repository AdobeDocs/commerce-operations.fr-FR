---
title: 'ACSD-65983 : une erreur se produit lors de la reconfiguration du devis de produit groupé dans Admin'
description: Appliquez le correctif ACSD-65983 pour résoudre le problème d’Adobe Commerce où une erreur s’affiche lors de la tentative de configuration d’un produit groupé dans l’écran [!UICONTROL Sales] > [!UICONTROL Quotes] > [!UICONTROL Edit] sur le serveur principal.
feature: B2B, Quotes
role: Admin, Developer
type: Troubleshooting
exl-id: d03d09bc-a444-486f-ad6b-fddbbf795d8a
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 792a7e9b-6519-5e99-a913-56c3dd2408da
    internal-label: Quotes
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
subfeature_v2:
  - id: f56d26ed-050b-4fb7-b29b-8e6e994e80a2
    internal-label: B2B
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
source-wordcount: '402'
ht-degree: 0%
---
# ACSD-65983 : une erreur se produit lors de la reconfiguration du devis de produit groupé dans Admin

Le correctif ACSD-65983 corrige le problème où la reconfiguration d’un devis de produit groupé dans le serveur principal d’administration renvoie une erreur. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.69 est installée. L’ID du correctif est ACSD-65983. Notez que ce problème doit être résolu dans Adobe Commerce 2.4.9.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.8

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.8 - 2.4.8-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

La reconfiguration d’un devis de produit groupé dans le serveur principal d’administration renvoie une erreur.

<u>Procédure à suivre</u> :

1. Accédez au panneau d’administration et activez **[!UICONTROL B2B Feature]** : **[!UICONTROL Stores]** > **[!UICONTROL Configuration]** > **[!UICONTROL General]** > **[!UICONTROL B2B Feature]**.
1. Créez une offre groupée avec un montant fixe (par exemple : *$10*) et ajoutez trois produits simples ou plus avec un montant de *0*, *2* dans **Option 1** et *autre* dans **Option 2**.
1. Créez un compte d’entreprise à partir du serveur frontal.
1. Accédez à **[!UICONTROL Catalog]** > **[!UICONTROL Shared Catalogs]**, affectez la société et les produits créés au nouveau catalogue partagé/personnalisé.
1. Connectez-vous en tant qu’**utilisateur de l’entreprise** sur le serveur frontal et ajoutez un produit simple au panier à partir du lot.
1. Ouvrez la page du panier et envoyez-le en tant que **Demander un devis**.
1. Accédez au serveur principal et modifiez le devis créé.
1. Dans la section **Élément de devis**, cliquez sur le bouton **Configurer**.
1. Select un autre produit simple de l’**Option 2**.
1. Cliquez maintenant sur le bouton **OK** et voyez le message d&#39;erreur.

<u>Résultats attendus</u> :

Normalement, vous pouvez configurer les éléments de devis demandés à partir de l&#39;administrateur, sans message d&#39;erreur affiché.

<u>Résultats réels</u> :

Le message d’erreur suivant s’affiche :

*Un problème technique du serveur a provoqué une erreur. Réessayez pour continuer ce que vous étiez en train de faire. Si le problème persiste, réessayez plus tard.*

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool]
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils
