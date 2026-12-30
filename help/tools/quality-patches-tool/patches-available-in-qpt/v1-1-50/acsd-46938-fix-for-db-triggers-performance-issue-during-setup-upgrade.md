---
title: 'ACSD-46938 : problèmes de performances avec les déclencheurs de base de données pendant « setup:upgrade »'
description: Appliquez le correctif ACSD-46938 pour résoudre le problème d’Adobe Commerce où la commande « setup:upgrade » modifie le mode de l’indexeur, le faisant passer de « schedule » à « save », ce qui entraîne des ralentissements importants des performances.
feature: Upgrade
role: Admin, Developer
exl-id: a4e88329-c5bb-4666-8738-b78b86056b71
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: a8ae7a5a-6cdc-5922-bd0d-6feb44b04984
    internal-label: Upgrade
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
source-wordcount: '315'
ht-degree: 0%
---
# ACSD-46938 : problèmes de performances avec les déclencheurs de base de données pendant `setup:upgrade`

Le correctif ACSD-46938 corrige le problème en raison duquel la commande `setup:upgrade` modifie le mode de l’indexeur, qui passe de « schedule » à « save », ce qui entraîne des ralentissements importants des performances. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.50 est installée. L’ID du correctif est ACSD-46938. Notez que le problème a été résolu dans Adobe Commerce 2.4.6.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.5-p9

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Dégradation des performances lors de la recréation du déclencheur de base de données dans `setup:upgrade`.

<u>Procédure à suivre</u> :

1. Créez un catalogue volumineux avec de nombreux produits et catégories.
1. Connectez-vous à [!UICONTROL Admin].
1. Définissez tous les indexeurs sur le mode [!UICONTROL Update By Schedule].
1. Ouvrez n’importe quel produit.
1. Mettez-le à jour. Par exemple, attribuez-lui une nouvelle catégorie.
1. Cliquez sur [!UICONTROL Save].
1. Exécutez `bin/magento setup:upgrade` et `bin/magento cron:run` commandes en parallèle.

<u>Résultats attendus</u> :

Le temps d&#39;exécution de la commande `bin/magento setup:upgrade` augmente considérablement lorsque la commande `bin/magento cron:run` est exécutée simultanément.

<u>Résultats réels</u> :

Le temps d&#39;exécution de la commande n&#39;augmente pas.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
