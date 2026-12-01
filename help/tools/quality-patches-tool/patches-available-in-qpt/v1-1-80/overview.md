---
title: 'Présentation : [!DNL Quality Patches Tool] (QPT) v1.1.80'
description: Cette sous-section fournit une description détaillée des problèmes résolus par les correctifs disponibles dans [!DNL Quality Patches Tool] (QPT) v1.1.80.
feature: Tools and External Services
role: Admin, Developer
type: Troubleshooting
autotag-review: '2026-06-11T01:10:37.916Z'
TQID: 'https://experienceleague.adobe.com/q2sNWUJQCm4eRUP8RusytBAqQoscU4F9qDtDIeNmm6E'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: c4f010fa-1478-4300-a88d-706fbc036a7a
    internal-label: APIs and SDKs
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: 76cfaac4-e563-56dd-8938-708bf8b84956
    internal-label: Attributes
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
  - id: e9004f3c-09ae-5d24-acd2-fa0987fdb66e
    internal-label: Companies
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
  - id: 04d3134c-2afb-5bd7-ac14-e19fa935e848
    internal-label: Shipping/Delivery
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
subfeature_v2:
  - id: e0ca0e7a-9738-48d1-b98b-615468ab4aaf
    internal-label: REST API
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
source-wordcount: '413'
ht-degree: 0%
---
# Présentation : [!DNL Quality Patches Tool] (QPT) v1.1.80

Cette sous-section fournit une description détaillée des problèmes résolus par les correctifs disponibles dans [!DNL Quality Patches Tool] (QPT) v1.1.80.

QPT v1.1.80 comprend les correctifs suivants :

1. **[ACP2E-4493](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4493.md)** : correction du problème en raison duquel la grille d&#39;archivage des commandes client affiche un statut de commande incorrect lorsque l&#39;indexation asynchrone est activée.
1. **[ACP2E-4239](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4239.md)** : correction du problème en raison duquel les filtres de grille d’administration utilisant les attributs de date ne renvoient aucun résultat en raison d’une incohérence du fuseau horaire entre la date sélectionnée, les valeurs [!DNL UTC] stockées et le fuseau horaire du magasin configuré.
1. **[ACP2E-4481](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4481.md)** : correction d’un problème en raison duquel la valeur de vente du lot de produits n’est pas recalculée correctement après l’annulation de la commande.
1. **[ACP2E-4472](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4472.md)** : correction du problème où un enregistrement de guillemet nul est créé dans la table de base de données `quote` pendant le flux **[!UICONTROL Login as Customer]**.
1. **[ACP2E-4488](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4488.md)** : correction d’un problème en raison duquel l’enregistrement ou la modification des produits dans Admin était lent pour les produits dotés de jeux d’attributs volumineux.
1. **[ACP2E-4610](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4610.md)** : corrige le problème en raison duquel la tâche cron `sales_clean_quotes` présente des problèmes de performances.
1. **[ACP2E-4552](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4552.md)** : corrige le problème en raison duquel le statut de la société n’est pas renvoyé dans la réponse GraphQL.
1. **[ACP2E-4496](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4496.md)** : correction du problème en raison duquel la tâche Analytics cron entraîne une dégradation des performances pendant l’exécution, ce qui entraîne une amélioration des performances globales du système.
1. **[ACP2E-4533](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4533.md)** : correction du problème en raison duquel les images d’espace réservé ne se chargent pas sur le storefront lorsqu’un code de magasin est inclus dans l’URL.
1. **[ACP2E-4615](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4615.md)** : correction d’un problème en raison duquel le remboursement d’une commande en ligne échoue avec une erreur PayPal indiquant que la passerelle *PayPal rejette la demande. Erreur Interne.*.
1. **[ACP2E-4626](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4626.md)** : correction d’un problème en raison duquel certains fichiers de JavaScript Storefront étaient demandés et exécutés deux fois, provoquant des chargements en double intermittents et un comportement instable.
1. **[ACP2E-4813](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4813.md)** : correction d’un problème en raison duquel les méthodes d’expédition USPS ne sont pas disponibles lors du passage en caisse et les estimations d’expédition sont incorrectes pour certains produits, y compris les commandes fractionnées en plusieurs packages.
1. **[ACP2E-4653](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4653.md)** : correction d’un problème en raison duquel la portée de l’attribut de condition de règle de prix de panier pour **[!UICONTROL Category (Parent Only)]** et **[!UICONTROL Category (Children Only)]** n’est pas exposée lors de la récupération ou de la mise à jour de règles via l’API [!DNL REST].
1. **[ACP2E-4808](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4808.md)** : correction du problème en raison duquel l’attribut Poids sur la page produit du storefront n’affiche qu’une valeur numérique brute dans la section **[!UICONTROL Additional Information]** ou **[!UICONTROL More Information]** sans l’unité de mesure configurée (lb ou kg).
1. **[ACP2E-4156](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4156.md)** : correction d’un problème en raison duquel la validation de l’adresse d’expédition dans l’API [!DNL REST] n’adhère pas à la configuration d’attribut définie dans Admin.
1. **[ACSD-53502](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acsd-53502.md)** : corrige le problème d’échec intermittent de **[!UICONTROL Add to Cart]** sur le storefront dans iOS [!DNL Safari] en raison d’appels récursifs au script de surveillance New Relic, provoquant des rechargements de page.

Utilisez le menu à gauche pour accéder à une page de correctif spécifique.
