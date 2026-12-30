---
title: 'ACSD-66434 : [!UICONTROL Customer ID] manquant dans les requêtes de la société [!DNL GraphQL]'
description: Appliquez le correctif ACSD-66434 pour résoudre le problème Adobe Commerce où [!UICONTROL Customer ID] est absent des requêtes de la société [!DNL GraphQL].
feature: B2B, GraphQL
role: Admin, Developer
type: Troubleshooting
exl-id: cd83c868-29d8-4d7c-9067-af7597056d35
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
  - id: c32adafa-ed01-4b31-997e-2413013911b0
    internal-label: Integrations
subfeature_v2:
  - id: f56d26ed-050b-4fb7-b29b-8e6e994e80a2
    internal-label: B2B
  - id: e396cff5-f586-484c-89f0-7f1da3308f92
    internal-label: GraphQL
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
source-wordcount: '265'
ht-degree: 0%
---
# ACSD-66434 : [!UICONTROL Customer ID] manquant dans les requêtes de la société [!DNL GraphQL]

Le correctif ACSD-66434 corrige le problème en raison duquel **[!UICONTROL Customer ID]** est absent des requêtes de l’entreprise [!DNL GraphQL]. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.67 est installée. L’ID du correctif est ACSD-66434. Notez que ce problème doit être résolu dans Adobe Commerce 2.4.9.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.7-p5

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.6-p10 - 2.4.6-p11, 2.4.7-p3 - 2.4.8-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

La requête de société [!DNL GraphQL] renvoie `null` pour **[!UICONTROL Customer ID]** dans la structure de l’entreprise.

<u>Procédure à suivre</u> :

1. Installez Adobe Commerce 2.4-develop avec les modules B2B et Inventory.
1. Dans l’administration Commerce, activez les fonctionnalités B2B et créez une société de test.
1. Générez un jeton porteur pour l’administrateur de la société à l’aide de la mutation [!DNL GraphQL] suivante :

```graphql
mutation {
  generateCustomerToken(email: "admin_email@example.com", password: "admin_password") {
    token
  }
}
```

1. Utilisez le jeton généré pour récupérer la structure d’entreprise du client avec la requête [!DNL GraphQL] suivante :

```graphql
query {
  company {
    id
    name
    legal_name
    structure {
      items {
        entity {
          __typename
          ... on Customer {
            firstname
            lastname
            email
            job_title
            id
          }
        }
      }
    }
  }
}
```

<u>Résultats attendus</u> :

**[!UICONTROL Customer ID]** doit être renvoyé dans la requête d’entreprise [!DNL GraphQL].

<u>Résultats réels</u> :

**[!UICONTROL Customer ID]** renvoie en tant que `null` dans la requête d’entreprise [!DNL GraphQL].

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
