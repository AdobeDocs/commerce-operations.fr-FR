---
title: 'Présentation : [!DNL Quality Patches Tool] (QPT) v1.1.83'
description: Cette sous-section fournit une description détaillée des problèmes résolus par les correctifs disponibles dans [!DNL Quality Patches Tool] (QPT) v1.1.83.
feature: Tools and External Services
role: Admin, Developer
type: Troubleshooting
autotag-review: '2026-12-01T16:48:15.315Z'
TQID: 'https://experienceleague.adobe.com/rTNvQABnES3IvNz49L4CsrKnjOllhByskSekJKHgBkE'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: 42e094d8-211b-5acf-b52f-d8979151ab30
    internal-label: Taxes
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: c4f010fa-1478-4300-a88d-706fbc036a7a
    internal-label: APIs and SDKs
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: e9004f3c-09ae-5d24-acd2-fa0987fdb66e
    internal-label: Companies
subfeature_v2:
  - id: e91a50b1-0b31-436e-9033-00e4776e94cb
    internal-label: Categories
  - id: 199bc8f1-8ab9-53ea-b630-8844fe65e6aa
    internal-label: Requisition lists
  - id: e0ca0e7a-9738-48d1-b98b-615468ab4aaf
    internal-label: REST API
  - id: c133d64f-71ff-5db7-88f2-8e6f12425fac
    internal-label: Shared catalogs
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
source-wordcount: '523'
ht-degree: 0%
---
# Présentation : [!DNL Quality Patches Tool] (QPT) v1.1.83

Cette sous-section fournit une description détaillée des problèmes résolus par les correctifs disponibles dans [!DNL Quality Patches Tool] (QPT) v1.1.83.

QPT v1.1.83 comprend les correctifs suivants :

1. **[ACP2E-4908](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-4908.md)** : correction d’un problème en raison duquel des catalogues volumineux pouvaient entraîner une utilisation excessive de la mémoire dans [!DNL Valkey] (ou [!DNL Redis]), car des entrées de cache de mise en page distinctes étaient créées pour chaque produit dans chaque vue du magasin.
1. **[AC-17975](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/ac-17975.md)** : corrige le problème d’échec des commandes d’interface de ligne de commande, de modification de catégorie, de configuration de conception et de connexion client AJAX dans Adobe Commerce 2.4.9 lorsque PHP 8.5 est utilisé.
1. **[ACP2E-4877](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-4877.md)** : correction du problème en raison duquel les commandes passées à l’aide du paiement sur le compte ne pouvaient pas être modifiées dans l’administration lorsqu’elles avaient le statut *En attente*.
1. **[AC-18096](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/ac-18096.md)** : correction du problème en raison duquel les champs de date de Sales GraphQL renvoient des dates dans un format différent de celui des versions précédentes en rétablissant le format de date de la barre oblique (/) à la barre oblique (-).
1. **[AC-18128](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/ac-18128.md)** : correction du problème en raison duquel les dates de commande et les horodatages des commentaires de commande renvoyés par GraphQL peuvent afficher des dates de calendrier incorrectes dans des paramètres régionaux non anglais.
1. **[ACP2E-4838](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-4838.md)** : correction du problème en raison duquel un utilisateur administrateur disposant d’autorisations limitées ne peut pas supprimer les clients de la grille Clients .
1. **[ACP2E-4639](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-4639.md)** : correction du problème en raison duquel le type d’éléments de la liste de demandes est mal orthographié dans le schéma GraphQL. L’ancien champ `items` et le type `RequistionListItems` restent disponibles, mais sont obsolètes.
1. **[AC-16530](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/ac-16530.md)** : corrige le problème en raison duquel le panier ne reflétait pas de manière cohérente les mises à jour planifiées des règles de prix de catalogue.
1. **[ACP2E-4977](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-4977.md)** : correction du problème en raison duquel les totaux généraux des factures et des avoirs pour les produits configurables n&#39;incluent pas la taxe sur les produits fixes (FPT), ce qui entraîne des totaux inférieurs au total de la commande.
1. **[AC-12854](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/ac-12854.md)** : correction d’un problème en raison duquel la réorganisation d’une commande dans l’administrateur crée un nouveau numéro de commande avec un suffixe `-1` au lieu d’attribuer le numéro de commande séquentiel suivant.
1. **[AC-11389](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/ac-11389.md)** : correction d’un problème en raison duquel les remises, les taxes et les totaux des commandes ne sont pas calculés correctement dans certains scénarios d’arrondi.
1. **[ACP2E-5015](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-5015.md)** : correction d’un problème en raison duquel l’enregistrement d’un catalogue partagé dans l’administration peut involontairement supprimer les produits affectés et le prix lorsque les données de catalogue requises ne sont pas disponibles.
1. **[ACP2E-4998](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-4998.md)** : correction d’un problème en raison duquel la requête de l’API REST `POST /V1/products/tier-prices` avait échoué pour l’ensemble de la requête alors qu’il n’existait pas de SKU dans la payload, empêchant la mise à jour de SKU valides.
1. **[AC-14940](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/ac-14940.md)** : corrige le problème en raison duquel cliquer sur [!UICONTROL Reset Password] pour un compte client dans l’administration n’envoie pas l’e-mail de réinitialisation de mot de passe dans certains cas liés au magasin.
1. **[ACP2E-5101](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-5101.md)** : correction du problème en raison duquel l’installation du module B2B avait échoué lorsque les indexeurs étaient définis sur **[!UICONTROL Update on Schedule]**.
1. **[ACP2E-5205](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-5205.md)** : corrige le problème lorsque le chargement d’une catégorie prend beaucoup de temps ou entraîne un délai d’expiration lorsqu’un grand nombre de catégories et de produits est impliqué. En outre, le nombre de produits s’affiche correctement pour chaque feuille de catégorie.
1. **[ACP2E-3211](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-3211.md)** : correction du problème en raison duquel l’ajout simultané du même produit au panier sur le storefront crée des articles distincts dans le panier pour le même SKU au lieu de les combiner en un seul article.
1. **[ACP2E-5223](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-5223.md)** : correction du problème en raison duquel l’index **[!UICONTROL Catalog Permissions]** inclut des sites web exclus d’un groupe de clients.

Utilisez le menu à gauche pour accéder à une page de correctif spécifique.
