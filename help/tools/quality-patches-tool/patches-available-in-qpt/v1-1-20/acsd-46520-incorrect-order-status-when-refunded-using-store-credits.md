---
title: 'ACSD-46520 : statut de commande incorrect lors du remboursement à l’aide de crédits de magasin'
description: Cet article fournit une solution au problème où les utilisateurs obtiennent un statut de commande incorrect lorsqu’ils sont remboursés à l’aide de crédits de boutique.
feature: Orders, Returns
role: Admin
exl-id: 67740003-a71e-41bf-afda-ca3e32290115
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: ac07462c-732c-5c1c-947b-4ce533b4fcfb
    internal-label: Returns
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '293'
ht-degree: 0%
---
# ACSD-46520 : statut de commande incorrect lors du remboursement à l’aide de crédits de magasin

Le correctif ACSD-46520 résout le problème où les utilisateurs obtiennent un statut de commande incorrect lorsqu&#39;ils sont remboursés à l&#39;aide de crédits de magasin. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.20 est installée. L’ID du correctif est ACSD-46520. Notez que le problème a été résolu dans Adobe Commerce 2.4.5.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.3 et 2.4.2

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.3 - 2.4.5

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Les utilisateurs obtiennent un statut de commande incorrect lorsqu’ils sont remboursés à l’aide de crédits de magasin.

<u>Procédure à suivre</u> :

1. Créer un compte client sur le storefront et se connecter.
1. Attribuez des crédits de magasin au client à partir de l’administrateur. Les crédits de magasin doivent couvrir l&#39;ensemble de la commande.
1. Passez une commande en utilisant les crédits du magasin.
1. Facture la commande.
1. Créez un avoir pour rembourser le montant total de la commande.
Select la case à cocher **[!UICONTROL Refund to store credit]**.
1. Vérifiez le statut de la commande.

<u>Résultats attendus</u> :

Le statut de la commande est *Fermé*.

<u>Résultats réels</u> :

Le statut de la commande est *Terminé*, ce qui n&#39;est pas le statut correct.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou [!DNL Magento Open Source] On-premise : [Outils de correctifs de qualité > Utilisation](/help/tools/quality-patches-tool/usage.md) dans le guide de l’outil de correctifs de qualité.
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
