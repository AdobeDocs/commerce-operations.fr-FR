---
title: 'ACSD-45424 : compensation de réservation incorrecte créée après un remboursement partiel'
description: Le correctif ACSD-45424 corrige le problème où une compensation de réservation incorrecte est créée après un remboursement partiel. Ce correctif est disponible lorsque l’outil [Outil de correctifs de la qualité (QPT)](https://experienceleague.adobe.com/fr/docs/commerce-operations/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches) 1.1.17 est installé. L’ID du correctif est ACSD-45424. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.6.
feature: Orders
role: Admin
exl-id: 94435816-9f4a-40f9-be80-05836ed7781f
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '544'
ht-degree: 0%
---
# ACSD-45424 : compensation de réservation incorrecte créée après un remboursement partiel

Le correctif ACSD-45424 corrige le problème où une compensation de réservation incorrecte est créée après un remboursement partiel. Ce correctif est disponible lorsque l&#39;outil [Quality Patches Tool (QPT)](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.17 est installé. L’ID du correctif est ACSD-45424. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.6.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.1

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.3.4 - 2.4.4

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Une compensation de réservation incorrecte est créée après un remboursement partiel.

<u>Procédure à suivre</u> :

1. Activez le mode d’expédition de livraison en magasin.
1. Créez trois sources d&#39;inventaire et assurez-vous que le lieu de prélèvement est actif dans chacune d&#39;elles (source1, source2, source3).
1. Créez un nouveau stock et affectez les trois sources au nouveau stock.
   * Ce stock doit être affecté au site web principal.
1. Créez un produit simple, P3, et attribuez-lui toutes les sources.
1. Ajoutez les quantités suivantes pour les origines du produit simple et activez les reliquats :
   * Source par défaut : 100
   * source1 - 0
   * source2 - 10
   * source3 - 0
1. Ajoutez le produit simple au panier à partir du serveur frontal et passez au formulaire d’expédition.
1. Select « source1 » comme emplacement d’expédition.
1. Complétez la commande et exécutez la requête suivante dans la base de données :

   ```sql
   SELECT * FROM inventory_reservation WHERE sku = 'P3';
   ```

   L&#39;enregistrement de commande passée s&#39;affichera dans la table `inventory_reservation`. La quantité est 10, ce qui est correct.
1. Facturez cette commande à partir du serveur principal.
1. Créez maintenant un avoir pour un seul produit. NE cochez PAS la case *Revenir au stock*.
1. Exécutez la même requête à partir de l’étape 8.

<u>Résultats attendus</u> :

Si vous n&#39;avez pas sélectionné *Retour aux stocks* lors de la création de l&#39;avoir, la table `inventory_reservation` n&#39;aura pas d&#39;enregistrement correspondant à l&#39;avoir.

<u>Résultats réels</u> :

Même si vous n&#39;avez pas sélectionné le *Retour aux stocks* lors de la création de l&#39;avoir, il ajoute un enregistrement à la table `inventory_reservation` avec le type d&#39;événement `creditmemo_created`. En outre, l&#39;enregistrement d&#39;avoir ajouté dans la table `inventory_reservation` a une quantité de 10, même si vous n&#39;avez créé l&#39;avoir que pour une seule quantité.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur l’outil de correctifs de la qualité, voir :

* Publication de l’outil de correctifs de qualité [Un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant l&#39;outil de correctifs de qualité](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!DNL Quality Patches Tool].

Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
