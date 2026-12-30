---
title: 'ACSD-65750 : la requête « itinéraire » [!DNL GraphQL] renvoie des produits dans le désordre dans le type de contenu Produits [!DNL Page Builder]'
description: Appliquez le correctif ACSD-65750 pour résoudre le problème d’Adobe Commerce où la requête « itinéraire » de GraphQL renvoie des produits dans le désordre dans le type de contenu Produits [!DNL Page Builder].
feature: GraphQL, Page Builder, Products
role: Admin, Developer
type: Troubleshooting
exl-id: 3aee28e1-1293-42d0-a62c-5021e8f75518
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '357'
ht-degree: 0%
---
# ACSD-65750 : la requête « itinéraire » [!DNL GraphQL] renvoie des produits dans le désordre dans le type de contenu Produits [!DNL Page Builder]

Le correctif ACSD-65750 corrige le problème où la requête « route » [!DNL GraphQL] renvoie des produits dans le désordre dans le type de contenu Produits [!DNL Page Builder]. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.66 est installée. L’ID du correctif est ACSD-65750. Notez que ce problème doit être résolu dans Adobe Commerce 2.4.9.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.7-p4

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.7-p1 - 2.4.8

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

La requête « route » [!DNL GraphQL] ne renvoie pas les produits dans l’ordre de tri correct lors de l’utilisation du type de contenu Produits [!DNL Page Builder].

<u>Procédure à suivre</u> :

1. Créez une nouvelle catégorie et certains produits dans le catalogue, puis liez les produits à cette catégorie.
1. Accédez à **[!UICONTROL Catalog]** > **[!UICONTROL Categories]**, modifiez la catégorie créée et ouvrez l’onglet **[!UICONTROL Products in Category]**.
1. Définissez le **[!UICONTROL Position]** personnalisé pour chaque produit de cette catégorie.
1. Enregistrez la catégorie et exécutez la réindexation.
1. Accédez à **[!UICONTROL Content]** > *[!UICONTROL Elements]* > **[!UICONTROL Pages]** et cliquez sur **[!UICONTROL Add New Page]**.
1. Développez l&#39;onglet **[!UICONTROL Content]**, puis cliquez sur **[!UICONTROL Edit with Page Builder]**.
1. Faites glisser un élément **[!UICONTROL Row]** dans la zone de contenu, puis faites glisser un élément **[!UICONTROL Products]** à l’intérieur de la ligne.
1. Configurez l&#39;élément Products comme suit :
   * **[!UICONTROL Select Products By]** : *Catégorie*
   * **[!UICONTROL Category]** : *Select la nouvelle catégorie*
   * **[!UICONTROL Sort By]** : *Position*
1. Basculez vers l’onglet **[!UICONTROL Search Engine Optimization]** et définissez **[!UICONTROL URL Key]** sur *test-widget*.
1. Enregistrez la page.
1. Effectuez la requête [!DNL GraphQL] suivante :

```graphql
query {
  route(url: "/test-widget") {
    relative_url
    redirect_code
    type
    ... on CmsPage {
      identifier
      content
      __typename
    }
    ... on ProductInterface {
      uid
      __typename
    }
    ... on CategoryInterface {
      uid
      __typename
    }
    __typename
  }
}
```

<u>Résultats attendus</u> :

Le système renvoie les produits dans l’ordre défini par leur position dans la catégorie.

<u>Résultats réels</u> :

Le système renvoie des produits dans un ordre qui ne correspond pas à leur position de catégorie dans la réponse GraphQL.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
