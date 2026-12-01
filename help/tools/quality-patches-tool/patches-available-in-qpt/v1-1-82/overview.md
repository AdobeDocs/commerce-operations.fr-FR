---
title: 'Présentation : [!DNL Quality Patches Tool] (QPT) v1.1.82'
description: Cette sous-section fournit une description détaillée des problèmes résolus par les correctifs disponibles dans [!DNL Quality Patches Tool] (QPT) v1.1.82.
feature: Tools and External Services
role: Admin, Developer
type: Troubleshooting
autotag-review: '2026-07-24T20:44:59.025Z'
TQID: 'https://experienceleague.adobe.com/Qoz-3w1ddXeHyDsyfsM0gD1kwi-Z6dc-C6P9Q-nYrUo'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c4f010fa-1478-4300-a88d-706fbc036a7a
    internal-label: APIs and SDKs
  - id: 4069cee6-4dc8-5a83-81de-232af6a7c9e9
    internal-label: Rewards
  - id: ddbd0f6e-b569-5a04-8a70-55058777c373
    internal-label: CMS
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: e9004f3c-09ae-5d24-acd2-fa0987fdb66e
    internal-label: Companies
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
subfeature_v2:
  - id: d67c483c-f169-4aa5-94a8-4f326c254e16
    internal-label: Catalog rules
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 6b09a8b5a2eef10561a73804371faf8bf2aa1c56
workflow-type: tm+mt
source-wordcount: '489'
ht-degree: 0%
---
# Présentation : [!DNL Quality Patches Tool] (QPT) v1.1.82

Cette sous-section fournit une description détaillée des problèmes résolus par les correctifs disponibles dans [!DNL Quality Patches Tool] (QPT) v1.1.82.

QPT v1.1.82 comprend les correctifs suivants :

1. **ACP2E-4815** : correction de plusieurs problèmes GraphQL qui provoquaient des exceptions PHP dans les journaux, une association correcte des commandes avec les comptes clients créés après la commande via GraphQL et l’alignement des réponses avec GraphQL sur les spécifications HTTP.
1. **[ACP2E-4695](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-82/acp2e-4695.md)** : correction d’un problème en raison duquel l’indexeur de règles de catalogue consomme trop de mémoire et ne parvient pas à se terminer, provoquant une instabilité et des erreurs de mémoire insuffisante.
1. **[ACP2E-4194](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-82/acp2e-4194.md)** : correction d’un problème en raison duquel les réponses de GraphQL renvoyaient des codes d’état HTTP incorrects pour les requêtes non valides, non autorisées ou malformées.
1. **[ACP2E-4547](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-82/acp2e-4547.md)** : correction du problème en raison duquel un utilisateur administrateur ne peut pas utiliser **[!UICONTROL Add Products By SKU]** dans l’administrateur pour ajouter des produits du catalogue par défaut à une commande pour une société affectée à un groupe de clients qui n’est pas lié à un catalogue partagé.
1. **[ACP2E-4682](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-82/acp2e-4682.md)** : correction du problème en raison duquel la visite d’une page de storefront qui vérifie le statut du devis `isActive` crée des enregistrements de devis vides chaque fois que la page est chargée.
1. **[ACP2E-4593](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-82/acp2e-4593.md)** : correction d’un problème en raison duquel la page CMS affichée pour les restrictions de site web pouvait être incorrecte sur les sites web secondaires dans les déploiements multi-sites web.
1. **[ACP2E-4698](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-82/acp2e-4698.md)** : correction d’un problème en raison duquel la modification d’une image dans le contenu texte de Page Builder permet d’enregistrer une URL de média absolue au lieu de conserver une directive de média portable.
1. **[ACP2E-4797](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-82/acp2e-4797.md)** : correction d’un problème en raison duquel la saisie de caractères Unicode de 4 octets dans l’éditeur WYSIWYG ou le contenu du Créateur de page dans l’administrateur était incorrectement bloquée, même si la base de données était configurée pour prendre en charge utf8mb4.
1. **[ACP2E-4748](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-82/acp2e-4748.md)** : correction du problème en raison duquel l’expiration des points de récompense s’exécute lentement sur les magasins ayant un historique de points de récompense important, ce qui entraîne des retards dans l’expiration des points de récompense.
1. **[ACP2E-4840](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-82/acp2e-4840.md)** : corrige le problème en raison duquel la valeur de quantité demandée dans la requête GraphQL `products` renvoie la valeur null.
1. **[ACP2E-4799](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-82/acp2e-4799.md)** : correction du problème en raison duquel la requête GraphQL `requisition_lists` renvoie une valeur `total_count` qui reflète uniquement le nombre d’éléments sur la page active au lieu du nombre total de listes de demandes d’approvisionnement correspondant aux critères de requête.
1. **[ACP2E-4805](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-82/acp2e-4805.md)** : correction d’un problème en raison duquel les requêtes d’API de passage en caisse étaient considérablement plus lentes pour les produits configurables comportant de nombreux produits enfants lorsque le premier produit enfant vendable apparaissait en fin de liste.
1. **[ACP2E-4870](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-82/acp2e-4870.md)** : correction du problème en raison duquel les notifications par e-mail des alertes de produit ignoraient les paramètres d’e-mail de vue du magasin.
1. **[ACP2E-4875](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-82/acp2e-4875.md)** : correction d’un problème en raison duquel l’affichage de comptes clients avec des carnets d’adresses volumineux dans l’administration déconnectait de manière inattendue les utilisateurs administrateurs.
1. **[ACP2E-4894](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-82/acp2e-4894.md)** : correction du problème en raison duquel l’affichage des nouvelles commandes dans les grilles de gestion des commandes d’administration est retardé lorsque **[!UICONTROL Asynchronous Indexing]** est activé sur les magasins à volume élevé.
1. **ACP2E-4981** : correction du problème en raison duquel les carrousels de produits Page Builder affichent les produits dans un ordre qui ne reflète pas la position définie dans l’administration et incluent des produits configurables lorsque les produits enfants correspondants sont individuellement visibles.

Utilisez le menu à gauche pour accéder à une page de correctif spécifique.
