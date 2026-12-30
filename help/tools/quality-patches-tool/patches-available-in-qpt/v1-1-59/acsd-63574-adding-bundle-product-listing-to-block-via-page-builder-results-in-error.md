---
title: 'ACSD-63574 : l’ajout d’une liste [!UICONTROL Bundle Product] à bloquer via [!DNL Page Builder] génère une erreur'
description: Appliquez le correctif ACSD-63574 pour résoudre le problème d’Adobe Commerce en raison duquel l’ajout de **[!UICONTROL Bundle Product]** avec les options « Case à cocher » ou « Multi Select » à un bloc via [!DNL Page Builder] génère une erreur.
feature: Page Builder, Page Content
role: Admin, Developer
exl-id: bb56c0c2-e094-4173-8260-da154df79748
type: Troubleshooting
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '352'
ht-degree: 0%
---
# ACSD-63574 : l’ajout d’une liste [!UICONTROL Bundle Product] à bloquer via [!DNL Page Builder] génère une erreur

Le correctif ACSD-63574 corrige le problème en raison duquel l’ajout de **[!UICONTROL Bundle Product]** avec des options `Checkbox` ou `Multi Select` à un bloc via [!DNL Page Builder] entraînait une erreur. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.59 est installée. L’ID du correctif est ACSD-63574. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.8.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

Adobe Commerce (toutes les méthodes de déploiement) 2.4.4-p10

**Compatible avec les versions d’Adobe Commerce :**

Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.4-p11

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Lors de l&#39;ajout de **[!UICONTROL Bundle Product]** à un bloc à l&#39;aide de [!DNL Page Builder], l&#39;aperçu du widget de produit se rompt et affiche le message d&#39;erreur *Nous sommes désolés, une erreur s&#39;est produite lors de la génération de ce contenu*. Ce problème se produit spécifiquement lorsque le produit du lot comprend les types d’options `Checkbox` ou `Multi Select` et que `indexer dimension mode` est défini sur `website_and_customer_group`. Le journal des exceptions affiche l’erreur suivante :

```yaml
report.CRITICAL: PDOException: SQLSTATE[42S02]: Base table or view not found: 1146 Table 'db_name.catalog_product_index_price_cg0_ws0' doesn't exist in /home/vendor/magento/framework/DB/Statement/Pdo/Mysql.php:90
```

<u>Procédure à suivre</u> :

1. Accédez à **[!UICONTROL Stores]** > *[!UICONTROL Settings]* > **[!UICONTROL Configuration]**.
1. Dans le panneau de gauche, développez **[!UICONTROL Catalog]** et sélectionnez **[!UICONTROL Catalog]** parmi les options ci-dessous.
1. Faites défiler jusqu’à la section **[!UICONTROL Price]** et définissez **[!UICONTROL Catalog Price Scope]** sur **[!UICONTROL Global]**.
1. Définissez `Indexer dimension mode` sur `website_and_customer_group` à l’aide de la commande ci-dessous :

   `bin/magento indexer:set-dimensions-mode catalog_product_price website_and_customer_group`

1. Créez un **[!UICONTROL Bundle Product]** avec un type d’option de lot `Checkbox` ou `Multi Select` et affectez le produit à une catégorie.
1. Accédez à **[!UICONTROL Content]** > **[!UICONTROL Blocks]** > **[!UICONTROL Edit Content with Page Builder]**.
1. Select la catégorie à laquelle le produit créé est affecté et essayez de **[!UICONTROL Save]**.

<u>Résultats attendus</u> :

Produit ajouté sans erreur.

<u>Résultats réels</u> :

Impossible d’ajouter un produit via [!DNL Page Builder] lorsque le type d’option **[!UICONTROL Bundle Product]** est `Checkbox` ou `Multi Select`, et que `indexer dimension mode` est défini sur `website_and_customer_group`. Elle renvoie l&#39;erreur : *Nous sommes désolés, une erreur s&#39;est produite lors de la génération de ce contenu*.


## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .


## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
