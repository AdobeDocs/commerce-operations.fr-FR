---
title: 'ACSD-60326 : la requête GraphQL sur le statut du client [!UICONTROL Returns] renvoie une erreur'
description: Appliquez le correctif ACSD-60326 pour résoudre le problème d'Adobe Commerce où une erreur se produit dans la requête GraphQL pour le statut du client [!UICONTROL Returns].
feature: GraphQL, Returns, Customers
role: Admin, Developer
exl-id: 5cfd7e0d-8703-43a0-86d3-e69612347534
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ac07462c-732c-5c1c-947b-4ce533b4fcfb
    internal-label: Returns
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: c32adafa-ed01-4b31-997e-2413013911b0
    internal-label: Integrations
subfeature_v2:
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
source-wordcount: '435'
ht-degree: 0%
---
# ACSD-60326 : la requête GraphQL sur le statut du client [!UICONTROL Returns] renvoie une erreur

Le correctif ACSD-60326 corrige le problème où une erreur se produit dans la requête GraphQL pour le statut du client [!UICONTROL Returns]. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.51 est installée. L’ID du correctif est ACSD-60326. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.8.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.6-p2

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.7-p2

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

La requête GraphQL sur le statut du client [!UICONTROL Returns] renvoie une erreur.

<u>Procédure à suivre</u> :

1. Initialisez une nouvelle instance avec des exemples de données.
1. Dans la barre latérale *[!UICONTROL Admin]*, accédez à **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Sales]** > **[!UICONTROL RMA Settings]** et définissez **[!UICONTROL Enable RMA on Storefront]** sur *Oui*.
1. Accédez à **[!UICONTROL Sales]** > **[!UICONTROL Shipping Settings]** > **[!UICONTROL Origin]** et renseignez l’adresse.
1. Modifiez le mot de passe pour le client `roni_cost@example.com`.
1. Connectez-vous au panneau d’administration et passez une commande pour le client `roni_cost@example.com` avec les produits suivants :
   * *WSH12-32-Red*
   * *WSH12-32-Purple*
   * *WSH12-32-Green*
1. Créez un *[!UICONTROL Invoice]* et un *[!UICONTROL Shipment]* pour cette commande.
1. Sélectionnez **[!UICONTROL Create Returns]**.
1. Accédez à **[!UICONTROL Return Items]** > **[!UICONTROL Add Items]** et :
   * Select *WSH12-32-Red* et *WSH12-32-Purple*
   * Cliquez sur **[!UICONTROL Add Selected Products to returns]** :
     * Définir **[!UICONTROL Requested]** = *1*
     * Définir **[!UICONTROL Return Reason]** sur *Hors service*
     * Définir **[!UICONTROL Item Condition]** sur *Ouvert*
     * Définir **[!UICONTROL Resolution]** sur *Remboursement*
   * Cliquez sur **[!UICONTROL Submit Returns]**.
1. Ouvrez **[!UICONTROL Returns]** et sélectionnez **[!UICONTROL Return Items]** sur la gauche.
   * Définir **[!UICONTROL Authorized]** = *1* pour les deux produits
   * Définir **[!UICONTROL Status]** comme *Autorisé* pour *WSH12-32-Purple*
   * Définir **[!UICONTROL Status]** comme *Refusé* pour *WSH12-32-Rouge*
   * Cliquez sur **[!UICONTROL Save]**
1. Créez une nouvelle commande avec les mêmes produits.
1. Créez un *[!UICONTROL Invoice]*, un *[!UICONTROL Shipment]* et un *[!UICONTROL Returns]* pour les mêmes produits. Autorisez les deux et continuez jusqu&#39;à la fin du processus [!UICONTROL Returns].
1. Générez un jeton client à l’aide de la requête GraphQL suivante :

   ```GraphQL
    mutation {
     generateCustomerToken(email: "roni_cost@example.com", password: "password") {
       token
      }
   }
   ```

1. Autorisez avec le jeton reçu et effectuez la requête suivante :

   ```graphql
   {
   customer {
       returns(pageSize: 20, currentPage: 1) {
        total_count
           items {
               uid
               number
               status
               created_at
           }
       }
   }
   }
   ```

<u>Résultats attendus</u> :

La requête n’affiche aucune erreur. Le statut du deuxième retour n&#39;est pas *null*.

<u>Résultats réels</u> :

La requête renvoie une erreur de serveur interne :

```json
    {
    "errors": [
        {
            "message": "Internal server error",
            "locations": [
                {
                    "line": 8,
                    "column": 5
                }
            ],
            "path": [
                "customer",
                "returns",
                "items",
                1,
                "status"
            ]
        }
    ],
    "data": {
        "customer": {
            "returns": {
                "total_count": 2,
                "items": [
                    {
                        "uid": "MQ==",
                        "number": "000000001",
                        "status": "PARTIALLY_AUTHORIZED",
                        "created_at": "2024-07-09 10:35:55"
                    },
                    {
                        "uid": "Mg==",
                        "number": "000000002",
                        "status": null,
                        "created_at": "2024-07-09 10:50:02"
                    }
                ]
            }
        }
    }
    } 
```

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].

Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
