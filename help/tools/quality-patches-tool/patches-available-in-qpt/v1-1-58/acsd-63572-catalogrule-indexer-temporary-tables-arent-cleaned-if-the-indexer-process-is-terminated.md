---
title: 'ACSD-63572 : les tables temporaires de l’indexeur « catalogrule » ne sont pas nettoyées si le processus de l’indexeur est terminé'
description: Appliquez le correctif ACSD-63572 pour résoudre le problème Adobe Commerce où les tables de l'indexeur ne sont pas nettoyées lorsque le processus a été arrêté en raison d'une mise à niveau du système ou d'un arrêt dans [!UICONTROL CLI].
feature: System
Role: Admin, Developers
exl-id: 1cab7058-ca20-4d43-bfca-9b0e3ad35f42
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 8d0b446f-5b16-5a10-b272-01143504a11c
    internal-label: System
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
source-wordcount: '301'
ht-degree: 0%
---
# ACSD-63572 : les tables temporaires de l&#39;indexeur `catalogrule` ne sont pas nettoyées si le processus de l&#39;indexeur est terminé

Le correctif ACSD-63572 corrige le problème en raison duquel les tables temporaires de l&#39;indexeur ne sont pas nettoyées lorsque le processus a été arrêté en raison d&#39;une mise à niveau du système ou d&#39;un arrêt dans [!UICONTROL CLI]. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.58 est installée. L’ID du correctif est ACSD-63572. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.8.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.6-p8

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.5 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Les tables temporaires de l&#39;indexeur ne sont pas nettoyées lorsque le processus a été arrêté en raison d&#39;une mise à niveau du système ou d&#39;un arrêt dans [!UICONTROL CLI].

<u>Procédure à suivre</u> :

1. Ouvrez [!UICONTROL CLI].
1. Exécutez la commande : `bin/magento indexer:reindex catalogrule_rule`.
1. Annulez le processus avant la fin de l&#39;utilisation de : `^C`.
1. Réinitialiser les indexeurs en utilisant : `bin/magento indexer:reset catalogrule_rule catalogrule_product`.
1. Répétez plusieurs fois les étapes précédentes.
1. Recherchez les tables temporaires suivantes qui ont été créées dans la base de données :

   ```text
   catalogrule_product__temp*
   catalogrule_product_price__temp*
   ```

<u>Résultats attendus</u> :

Les anciennes tables temporaires sont supprimées lorsqu&#39;elles ne sont pas nécessaires.

<u>Résultats réels</u> :

Les anciennes tables temporaires ne sont pas supprimées.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
