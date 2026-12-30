---
title: 'ACSD-61895 : la requête de catégories [!DNL GraphQL] échoue pour le catalogue partagé privé avec une vue restreinte'
description: Appliquez le correctif ACSD-61895 pour résoudre le problème d’Adobe Commerce où les réponses [!DNL GraphQL] des clients invités (utilisant un catalogue public partagé avec toutes les catégories autorisées) ne renvoyaient aucune catégorie lorsqu’un catalogue privé partagé avec des restrictions était créé pour les mêmes catégories.
feature: Categories, GraphQL, Roles/Permissions
role: Admin, Developer
exl-id: ef986fa6-e8bc-4322-80f2-fa0c5d5e8d40
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: e439352c-5b67-587d-b34e-d2a0aa5a0242
    internal-label: Roles/Permissions
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: c32adafa-ed01-4b31-997e-2413013911b0
    internal-label: Integrations
subfeature_v2:
  - id: e91a50b1-0b31-436e-9033-00e4776e94cb
    internal-label: Categories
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
source-wordcount: '505'
ht-degree: 0%
---
# ACSD-61895 : la requête [!DNL GraphQL] `categories` échoue pour le catalogue partagé privé avec affichage restreint

Le correctif ACSD-61895 corrige le problème où les réponses [!DNL GraphQL] des clients invités (utilisant un catalogue public partagé avec toutes les catégories autorisées) ne renvoyaient aucune catégorie lorsqu’un catalogue privé partagé avec des restrictions était créé pour les mêmes catégories.

Après le correctif, il renvoie toutes les catégories disposant d’autorisations autorisées (catalogue public partagé) pour les utilisateurs invités, même si la catégorie racine ne dispose pas d’autorisations autorisées dans la portée d’un catalogue privé partagé.

Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.57 est installée. L’ID du correctif est ACSD-61895. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.8.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.7-p1

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Les réponses [!DNL GraphQL] pour les clients invités (utilisant un catalogue public partagé avec toutes les catégories autorisées) ne renvoient aucune catégorie lorsqu’un catalogue privé partagé avec des restrictions est créé pour les mêmes catégories.

<u>Procédure à suivre</u> :

1. Installez Adobe Commerce avec le B2B et des exemples de données.
1. Assurez-vous que les fonctionnalités B2B sont activées.
1. Créez deux catalogues partagés : un public et un privé.

   * Catalogue Public Partagé :

     * Affectez toutes les catégories au catalogue public.

   * Catalogue partagé privé :

     * Affectez uniquement la catégorie `Gear` et ses catégories enfants au catalogue privé.
     * Affectez le catalogue privé à une société de test.

1. Créez un utilisateur d’entreprise :

   * Créez un utilisateur associé à la société de test liée au catalogue partagé privé.
   * Assurez-vous que l’utilisateur ou l’utilisatrice ne peut accéder qu’à la catégorie `Gear` et à ses catégories enfants sur le front-end lors de la connexion.

1. Catégories de requête via l’API :

   * Utilisez le client API pour exécuter la requête [!DNL GraphQL] suivante sans jeton client :

   ```graphql
   query Categories { 
       categories { 
           items { 
               children_count 
               children { 
                   uid 
                   name 
                   children_count 
                   children { 
                   uid 
                   name 
                   } 
               } 
           } 
       } 
   }
   ```

1. Observez la réponse et vérifiez si la catégorie `Gear` et les autres catégories sont renvoyées.
1. Interrogez désormais les catégories avec un jeton client :

   * Connectez-vous en tant qu’utilisateur de la société de test.
   * Exécutez la même requête de catégorie [!DNL GraphQL], mais incluez le jeton client pour l’utilisateur connecté.
   * Observez la réponse et vérifiez si seule la catégorie `Gear` et ses catégories enfants sont renvoyées.


<u>Résultats attendus</u> :

Lors de l’interrogation en tant qu’utilisateur d’entreprise invité, toutes les catégories doivent être renvoyées (comme prévu).

<u>Résultats réels</u> :

La réponse de la requête `categories` n’affiche aucune catégorie.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .


## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
