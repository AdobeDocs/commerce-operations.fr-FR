---
title: 'ACSD-55241 : les attributs **Used** et **Times Used** affichent des valeurs incorrectes pour les coupons générés'
description: Appliquez le correctif ACSD-55241 pour résoudre le problème d’Adobe Commerce où les attributs **Used** et **Times Used** affichent des valeurs incorrectes pour les coupons générés
feature: Price Rules
role: Admin, Developer
exl-id: a156f03c-c939-4ea7-bd34-03c2234edbff
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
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
source-wordcount: '424'
ht-degree: 0%
---
# ACSD-55241 : les attributs **Used** et **Times Used** affichent des valeurs incorrectes pour les coupons générés

Le correctif ACSD-55241 corrige le problème en raison duquel les attributs **Used** et **Times Used** affichent des valeurs incorrectes pour les coupons générés. Ce correctif est disponible lorsque la version [!DNL Quality Patches Tool (QPT)] 1.1.47 est installée. L’ID du correctif est ACSD-55241. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.6-p1

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.2 - 2.4.6-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Les attributs **Used** et **Times Used** affichent des valeurs incorrectes pour les coupons générés.

<u>Procédure à suivre</u> :

1. Créez **[!UICONTROL Cart Price Rules]** depuis **[!UICONTROL Admin]** > **[!UICONTROL Marketing]** > **[!UICONTROL Promotion]** et ajoutez toute condition correspondant lors d’une commande (exemple : sous-total supérieur à *5$*)

   * Appliquez une remise.
   * Sélectionnez **[!UICONTROL Auto Coupon]**.
   * Il générera quelques codes de coupon à partir de **Gérer les codes de coupon**.
   * Réindexez et nettoyez le cache.

1. Créez un **[!UICONTROL customer account]** et connectez-vous au serveur frontal.
1. Ajoutez un produit avec plus de *2* quantités dans le panier et appliquez un coupon.
1. Cliquez sur **[!UICONTROL Check Out with Multiple Addresses]**.
1. Select une adresse séparée pour chaque quantité, passer la commande et terminer le processus de passage en caisse.
1. Observez le total des commandes de l’administrateur et la remise appliquée.
1. Passer une autre commande avec un autre coupon.
1. Exécutez la commande `php81 bin/Magento queue:consumers: start sales.rule.update.coupon.usage &` pour mettre à jour l’utilisation du code de coupon.

<u>Résultats attendus</u> :

Le nombre correct doit être affiché dans les colonnes **Temps utilisé** et **Utilisé** avec une valeur **Oui** pour **[!UICONTROL manage coupon]** dans **[!UICONTROL cart price rule]** dans l’administrateur.

<u>Résultats réels</u> :

Le nombre de codes de coupon utilisés n’est pas mis à jour dans la colonne **Time Used** de la grille de coupons, et la colonne **Used** affiche la valeur *Non* si vous passez une commande avec plusieurs adresses d’expédition.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
