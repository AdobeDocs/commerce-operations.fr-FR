---
title: 'Présentation : [!DNL Quality Patches Tool] (QPT) v1.1.85'
description: Cette sous-section fournit une description détaillée des problèmes résolus par les correctifs disponibles dans [!DNL Quality Patches Tool] (QPT) v1.1.85.
feature: Tools and External Services
role: Admin, Developer
type: Troubleshooting
autotag-review: '2026-11-18T22:14:27.542Z'
TQID: 'https://experienceleague.adobe.com/OmF7Ctss9khE5ONHNnfea0dTaN-1-wGTH-EN-gx5jvo'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
  - id: c4f010fa-1478-4300-a88d-706fbc036a7a
    internal-label: APIs and SDKs
  - id: 601e4abe-d9bf-58de-a779-32ed6794dcbe
    internal-label: Data Import/Export
  - id: e9004f3c-09ae-5d24-acd2-fa0987fdb66e
    internal-label: Companies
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
source-git-commit: b5fcab2851e57e0b195514dd987e32b4f1f7a972
workflow-type: tm+mt
source-wordcount: '529'
ht-degree: 0%
---

# Présentation : [!DNL Quality Patches Tool] (QPT) v1.1.85

Cette sous-section fournit une description détaillée des problèmes résolus par les correctifs disponibles dans [!DNL Quality Patches Tool] (QPT) v1.1.85.

QPT v1.1.85 comprend les correctifs suivants :

1. **[ACP2E-5354](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-85/acp2e-5354.md)** : correction d’un problème en raison duquel la mise à jour d’un client par le biais de l’API REST entraîne l’affichage multiple d’un client associé à un compte d’entreprise dans la grille Clients administrateurs .
1. **[ACP2E-5075](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-85/acp2e-5075.md)** : correction d’un problème en raison duquel une règle de prix de panier à montant fixe avec une condition de catégorie appliquait incorrectement une remise à tous les enfants d’un produit groupé à prix dynamique lorsque la règle ne correspondait qu’au produit parent du lot.
1. **[ACP2E-4929](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-85/acp2e-4929.md)** : correction d’un problème en raison duquel les libellés d’attribut de la page **[!UICONTROL Compare Products]** affichaient les traductions à partir d’une vue de magasin différente de la vue de magasin actuelle.
1. **[ACP2E-5077](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-85/acp2e-5077.md)** : correction du problème en raison duquel des requêtes GraphQL `customerCart` ou des requêtes REST `POST /V1/carts/mine` simultanées créent des paniers actifs en double pour les clients qui n’en ont pas déjà un.
1. **ACP2E-5088** : correction d’un problème en raison duquel le panier persistant d’un client est effacé à l’expiration de sa session.
1. **[ACP2E-3991](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-85/acp2e-3991.md)** : correction d’un problème en raison duquel l’adresse IP du client n’est pas déterminée correctement.
1. **ACP2E-5092** : correction d’un problème en raison duquel la page **[!UICONTROL Company Profile]** et la page de modification du client administrateur affichaient une erreur lorsqu’une adresse d’entreprise enregistrée sans région ajoutait ultérieurement une région à son pays.
1. **ACP2E-5124** : correction du problème en raison duquel le bouton **[!UICONTROL Import]** reste disponible dans les résultats de validation après l’échec de la validation lorsque la valeur **[!UICONTROL Validation Strategy]** est définie sur **[!UICONTROL Stop on Error]**.
1. **AC-17456** : corrige le problème en raison duquel la modification de l’étendue **[!UICONTROL Global]** sur la page **[!UICONTROL Design Configuration]** dans le panneau d’administration renvoie une erreur *HTTP 500* sur PHP 8.4 et 8.5.
1. **ACP2E-5212** : correction d’un problème en raison duquel **[!UICONTROL Quick Order]** accepte des fichiers non CSV renommés avec une extension `.csv`.
1. **ACP2E-5300** : correction du problème en raison duquel les mots-clés recherchent plusieurs numéros de commande séparés par des espaces ou des virgules dans la grille du panneau d’administration **[!UICONTROL Orders]** et ne renvoient aucune commande correspondante.
1. **ACP2E-5354** : correction d’un problème en raison duquel la mise à jour d’un client par le biais de l’API REST entraîne l’affichage multiple d’un client associé à un compte d’entreprise dans la grille **[!UICONTROL Customers]** de l’administrateur.
1. **[ACP2E-5208](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-85/acp2e-5208.md)** : correction du problème en raison duquel la section Liste des demandes se recharge sur chaque navigation de page Storefront, même si aucune modification n&#39;a été apportée.
1. **[ACP2E-5088](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-85/acp2e-5088.md)** : correction d’un problème en raison duquel le panier persistant d’un client est effacé à l’expiration de sa session.
1. **[ACP2E-3991](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-85/acp2e-3991.md)** : correction d’un problème en raison duquel l’adresse IP du client n’est pas déterminée correctement.
1. **[ACP2E-5092](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-85/acp2e-5092.md)** : correction d’un problème en raison duquel la page **[!UICONTROL Company Profile]** et la page de modification du client administrateur affichaient une erreur lorsqu’une adresse d’entreprise enregistrée sans région ajoutait ultérieurement une région à son pays.
1. **[ACP2E-5124](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-85/acp2e-5124.md)** : correction du problème en raison duquel le bouton **[!UICONTROL Import]** reste disponible dans les résultats de validation après l’échec de la validation lorsque la valeur **[!UICONTROL Validation Strategy]** est définie sur **[!UICONTROL Stop on Error]**.
1. **[AC-17456](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-85/ac-17456.md)** : corrige le problème en raison duquel la modification de la portée **[!UICONTROL Global]** sur la page **[!UICONTROL Design Configuration]** dans l’administration renvoie une erreur `HTTP 500` sur PHP 8.4 et 8.5.
1. **[ACP2E-5212](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-85/acp2e-5212.md)** : correction d’un problème en raison duquel **[!UICONTROL Quick Order]** accepte des fichiers non CSV renommés avec une extension `.csv`.
1. **[ACP2E-5300](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-85/acp2e-5300.md)** : correction du problème en raison duquel les mots-clés recherchent plusieurs numéros de commande séparés par des espaces ou des virgules dans la grille **[!UICONTROL Orders]** de l’administrateur ne renvoient aucune commande correspondante.

Utilisez le menu à gauche pour accéder à une page de correctif spécifique.
