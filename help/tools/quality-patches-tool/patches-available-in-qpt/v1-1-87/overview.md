---
title: 'Présentation : [!DNL Quality Patches Tool] (QPT) v1.1.87'
description: Cette sous-section fournit une description détaillée des problèmes résolus par les correctifs disponibles dans [!DNL Quality Patches Tool] (QPT) v1.1.87.
feature: Tools and External Services
role: Admin, Developer
type: Troubleshooting
TQID: 'https://experienceleague.adobe.com/5dv9zY4gAxNHypa5Jscb3yYzpRIKQo8gtmIPwSgrcHA'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: 792a7e9b-6519-5e99-a913-56c3dd2408da
    internal-label: Quotes
  - id: 87a7991b-da7e-5440-875b-2c60830b183a
    internal-label: Quality Patches Tool
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: 8dc0e58b-adf0-51bb-8db5-bb36e3e656fb
    internal-label: Inventory
  - id: bcd8874c-7b93-5596-bdaa-22660e84df14
    internal-label: Deploy
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: f42e0a1a-0d79-488d-a83f-f2c30672b137
    internal-label: Reporting
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
  - id: 42e094d8-211b-5acf-b52f-d8979151ab30
    internal-label: Taxes
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: c4f010fa-1478-4300-a88d-706fbc036a7a
    internal-label: APIs and SDKs
subfeature_v2:
  - id: d9ced453-36f4-4eb5-b2f3-1d593e32476b
    internal-label: Account management
  - id: f56d26ed-050b-4fb7-b29b-8e6e994e80a2
    internal-label: B2B
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: fd25b52e440ac2588bf5e7fb56d8bc9f3e236af4
workflow-type: tm+mt
source-wordcount: '762'
ht-degree: 0%
---
# Présentation : [!DNL Quality Patches Tool] (QPT) v1.1.87

Cette sous-section fournit une description détaillée des problèmes résolus par les correctifs disponibles dans [!DNL Quality Patches Tool] (QPT) v1.1.87.

QPT v1.1.87 comprend les correctifs suivants :

1. **[AC-17867](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/ac-17867.md)** : corrige le problème en raison duquel les configurations de cache héritées [!DNL Redis], [!DNL Valkey], de fichier et L1/L2 ne fonctionnent plus après la mise à niveau vers Adobe Commerce 2.4.9.
1. **[ACP2E-5278](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5278.md)** : correction d’un problème en raison duquel l’exportation de jeux de données volumineux pour les rapports avancés échouait.
1. **[ACP2E-5167](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5167.md)** : correction d’un problème en raison duquel l’indexeur [!DNL Customer Grid] est invalidé lors du déploiement même si sa configuration n’a pas été modifiée, ce qui déclenche une réindexation complète inutile.
1. **[ACP2E-5252](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5252.md)** : correction d’un problème en raison duquel l’enregistrement d’un produit pour une vue de magasin spécifique en tant qu’utilisateur administrateur avec des autorisations limitées peut désactiver le produit, même si son statut est configuré au niveau de l’étendue **[!UICONTROL Global]** et n’a pas été modifié.
1. **[ACP2E-5257](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5257.md)** : correction du problème en raison duquel l’ajout d’un produit au panier est lent pour les clients qui utilisent des catalogues partagés, en particulier dans les magasins avec des catalogues de produits volumineux ou de nombreuses affectations de catalogues partagés.
1. **[ACP2E-5375](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5375.md)** : correction d’un problème en raison duquel des mises à jour simultanées d’abonnements pour la même table de base de données peuvent échouer en cas d’interblocage de la base de données ou d’erreur *déclencheur*.
1. **[ACP2E-5305](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5305.md)** : corrige le problème d’affichage d’une erreur d’obsolescence de PHP 8.5 lors de la création ou de la modification d’un taux de taxe.
1. **[ACP2E-5320](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5320.md)** : correction du problème en raison duquel une mise à jour partielle du compte client par le biais de l’API réinitialise les attributs du client avec les valeurs par défaut, même si ces attributs ne sont pas inclus dans la requête.
1. **[ACP2E-5346](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5346.md)** : corrige le problème en raison duquel la mutation GraphQL `updateCustomerV2` prend plus de temps à répondre lorsque le nombre d’adresses enregistrées d’un client augmente, même si la mise à jour ne modifie qu’un champ de compte.
1. **[ACP2E-5367](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5367.md)** : correction d’un problème en raison duquel les visiteurs invités correspondant à un segment client provoquaient une fragmentation **[!UICONTROL Full Page Cache]** inutile.
1. **[ACP2E-5379](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5379.md)** : correction d’un problème en raison duquel la prévisualisation d’un modèle d’e-mail avec des variables génère une erreur.
1. **[ACP2E-5390](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5390.md)** : correction de problèmes liés à la gestion des URL de catégorie, notamment les chemins d’URL de vue de magasin obsolètes après les changements de clé d’URL, les mises à jour de chemin d’URL incorrectes lors de la réinitialisation des clés d’URL à **[!UICONTROL Use Default Value]**, les échecs lors du déplacement de catégories dans des magasins avec un grand nombre de réécritures d’URL et les recalculs de chemin d’URL manquants pour les catégories déplacées et leurs sous-catégories.
1. **[ACP2E-5326](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5326.md)** : correction du problème en raison duquel le rétablissement de la valeur par défaut **[!UICONTROL URL Key]** d’une catégorie parente pour une vue de magasin laisse les chemins d’URL de sous-catégorie remplacés, même lorsqu’ils correspondent aux valeurs utilisées pour toutes les vues de magasin, sauf si une sous-catégorie a son propre remplacement de clé d’URL.
1. **[ACP2E-5411](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5411.md)** : correction d’un problème en raison duquel l’enregistrement des informations de compte d’un client qui n’est pas affecté à une entreprise révoque de manière inattendue les jetons d’accès actifs du client sur un site web B2B.
1. **[ACP2E-5441](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5441.md)** : correction du problème en raison duquel les prix des produits GraphQL sont renvoyés sans taxe lorsque **[!UICONTROL Display Product Prices in Catalog]** et **[!UICONTROL Display Shipping Amount]** sont tous deux définis sur **[!UICONTROL Including Tax]**.
1. **[ACP2E-5477](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5477.md)** : correction d’un problème en raison duquel la mise à jour d’un catalogue partagé peut entraîner un délai d’attente de verrouillage pendant le traitement simultané des autorisations de catégorie.
1. **[ACP2E-5457](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5457.md)** : correction d’un problème en raison duquel les clients ne pouvaient pas terminer la commande de produits lorsque **[!UICONTROL Manage Stock]** était désactivé lors du traitement simultané des commandes.
1. **[ACP2E-5496](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5496.md)** : correction d’un problème en raison duquel le passage en caisse affichait le taux d’expédition d’origine au lieu du montant d’expédition négocié de 0,00 $ dans le **[!UICONTROL Order Summary]** pour un devis négociable.
1. **[ACP2E-5498](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5498.md)** : correction du problème en raison duquel les demandes GraphQL de définition d’adresses de facturation ou d’expédition sur un panier sont rejetées lorsque le numéro de téléphone est omis, même lorsque **[!UICONTROL Show Telephone]** est défini sur *Facultatif*.
1. **[ACP2E-5510](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5510.md)** : correction d’un problème en raison duquel le changement d’indexeur de **[!UICONTROL Update on Save]** à **[!UICONTROL Update by Schedule]** échoue avec une erreur indiquant qu’une table de journaux des modifications requise est manquante.
1. **[ACP2E-5522](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5522.md)** : correction d’un problème en raison duquel la mutation GraphQL `updateCustomerV2` n’enregistre pas les valeurs d’attribut personnalisé des clients sur les sites web autres que ceux par défaut lorsque l’en-tête `X-Adobe-Company` est inclus dans la requête.
1. **[ACP2E-5532](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5532.md)** : corrige le problème en raison duquel les opérations de panier GraphQL réagissent lentement dans les magasins comportant de nombreux segments de clients et des remises sur les règles de prix de panier basées sur les segments de clients, et ne se mettent pas à jour lorsque des produits qualifiés sont ajoutés ou supprimés du panier.
1. **[ACP2E-3493](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-3493.md)** : correction du problème en raison duquel les guillemets persistants expirés ne sont pas effacés lors de l’exécution de la tâche cron `persistent_clear_expired`.
1. **[ACP2E-5547](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5547.md)** : correction du problème où une règle de prix de catalogue réduit le prix d’un produit à zéro lorsqu’un attribut de produit est explicitement vide pour une vue de magasin.
1. **[ACP2E-5550](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5550.md)** : correction du problème en raison duquel les variantes de produits configurables ne reçoivent pas toutes les remises de règle de prix de catalogue correspondantes lorsque les règles ont des priorités égales.
1. **[ACP2E-5240](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5240.md)** : corrige le problème en raison duquel certaines réservations de stock ne sont pas effacées lorsqu’une erreur se produit lors du placement de la commande.
1. **[AC-15054](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/ac-15054.md)** : corrige le problème en raison duquel des produits non affectés au site web actuel peuvent toujours être ajoutés au panier et achetés.

Utilisez le menu à gauche pour accéder à une page de correctif spécifique.
