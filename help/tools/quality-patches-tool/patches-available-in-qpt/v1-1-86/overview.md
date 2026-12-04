---
title: 'Présentation : [!DNL Quality Patches Tool] (QPT) v1.1.86'
description: Cette sous-section fournit une description détaillée des problèmes résolus par les correctifs disponibles dans [!DNL Quality Patches Tool] (QPT) v1.1.86.
feature: Tools and External Services
role: Admin, Developer
type: Troubleshooting
autotag-review: '2026-11-30T21:53:49.912Z'
TQID: 'https://experienceleague.adobe.com/J8k5iVIqbropMH9MpVMYY8ebn3Qan3Do43GLyxzA0Qo'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 58c984c2-e237-5c50-9718-500e40d1e82c
    internal-label: Merchandising
  - id: 76cfaac4-e563-56dd-8938-708bf8b84956
    internal-label: Attributes
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: 8dc0e58b-adf0-51bb-8db5-bb36e3e656fb
    internal-label: Inventory
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: c4f010fa-1478-4300-a88d-706fbc036a7a
    internal-label: APIs and SDKs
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
source-git-commit: 3d633a3d9e4b54bb03796e3732607abdeaa72304
workflow-type: tm+mt
source-wordcount: '658'
ht-degree: 0%
---
# Présentation : [!DNL Quality Patches Tool] (QPT) v1.1.86

Cette sous-section fournit une description détaillée des problèmes résolus par les correctifs disponibles dans [!DNL Quality Patches Tool] (QPT) v1.1.86.

QPT v1.1.86 comprend les correctifs suivants :

1. **[ACP2E-5046](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5046.md)** : correction d’un problème en raison duquel l’actualisation de la page lors de la création d’une commande dans l’administrateur ajoute le même SKU plusieurs fois.
1. **[ACP2E-3094](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-3094.md)** : correction d’un problème en raison duquel l’affichage ou la modification de **[!UICONTROL Category Permissions]** pour une catégorie dotée de nombreuses autorisations peut empêcher le navigateur de répondre.
1. **[ACP2E-5050](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5050.md)** : correction d’un problème en raison duquel l’affichage ou l’enregistrement d’une autorisation de retour dans l’administration n’affichait pas le numéro d’autorisation de retour dans le rapport **[!UICONTROL Action Logs]**.
1. **[ACP2E-5057](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5057.md)** : correction du problème en raison duquel les requêtes [!DNL GraphQL] pour les produits groupés renvoient des prix globaux d’option de bundle au lieu de prix spécifiques au site web lorsque **[!UICONTROL Catalog Price Scope]** est défini sur **[!UICONTROL Website]**.
1. **[ACP2E-5094](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5094.md)** : correction d’un problème en raison duquel le chargement des pages est considérablement plus lent lorsqu’une variable d’environnement `MAGENTO_DC_*` est définie.
1. **[ACP2E-5071](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5071.md)** : correction d’un problème en raison duquel le message d’indisponibilité des stocks n’était pas toujours affiché sur la page des produits lorsque le panier de l’acheteur contenait déjà la quantité disponible complète.
1. **[ACP2E-5061](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5061.md)** : correction d’un problème en raison duquel une règle de marchandisage de catégorie ne peut pas combiner les conditions AND avec une condition correspondant à l’une des valeurs.
1. **[ACP2E-5134](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5134.md)** : correction d’un problème en raison duquel la suppression d’un produit inclus dans une offre groupée dans le catalogue partagé d’une entreprise laisse le produit de l’offre groupée dans le panier et provoque une erreur dans le panier et lors du passage en caisse.
1. **[ACP2E-5118](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5118.md)** : correction du problème en raison duquel l’aperçu [!DNL Page Builder] ne s’affiche pas lorsque le cache **[!UICONTROL Translations]** est désactivé.
1. **[ACP2E-5146](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5146.md)** : correction du problème en raison duquel un utilisateur administrateur limité à des sites web spécifiques ne peut pas supprimer des clients lorsqu’un client d’un autre site web possède le même ID que l’utilisateur administrateur.
1. **[ACP2E-5176](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5176.md)** : correction d’un problème en raison duquel les événements d’e-commerce envoyés à Google Analytics 4 via Google Tag Manager utilisaient le format Universal Analytics et omettaient plusieurs événements de passage en caisse.
1. **[ACP2E-5185](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5185.md)** : corrige le problème en raison duquel le déplacement d’une catégorie dans l’arborescence des catégories affiche l’erreur « Une erreur de déplacement de catégorie s’est produite » ou prend plusieurs minutes lorsque le magasin comporte de nombreuses réécritures d’URL.
1. **[ACP2E-4191](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-4191.md)** : correction du problème en raison duquel certaines requêtes de l’API REST entrent en boucle infinie lorsque le cache des types et attributs EAV est désactivé.
1. **[ACP2E-4973](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-4973.md)** : correction du problème en raison duquel le passage de **[!UICONTROL In-Store Delivery]** à une autre méthode de diffusion n’efface pas l’adresse de magasin associée du panier.
1. **[ACP2E-5254](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5254.md)** : correction du problème en raison duquel les produits ajoutés à une liste de demandes d&#39;approvisionnement n&#39;apparaissent pas lorsqu&#39;un client ouvre la liste tant que le cache n&#39;est pas effacé.
1. **[ACP2E-5221](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5221.md)** : correction d’un problème en raison duquel l’indexeur **[!UICONTROL Catalog Product Permissions]** prend beaucoup plus de temps lorsque **[!UICONTROL Quick Order]** est activé dans des installations comportant de nombreux magasins et groupes de clients.
1. **[ACP2E-5248](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5248.md)** : correction du problème en raison duquel les utilisateurs administrateurs sans autorisation **[!UICONTROL Edit Product Status]** voient la valeur *null comme erreur d’obsolescence de décalage de tableau* lors de l’ouverture de la page **[!UICONTROL Add Product]** sur PHP 8.5.
1. **[ACP2E-5245](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5245.md)** : correction du problème en raison duquel un client nouvellement enregistré qui utilise la même adresse pour l’expédition et la facturation lors de sa première commande voit cette adresse répertoriée deux fois lors de sa prochaine commande.
1. **[ACP2E-5268](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5268.md)** : corrige le problème en raison duquel la création d’un produit configurable échoue lorsque **[!UICONTROL Enable Frontend Resize]** est défini sur **[!UICONTROL No]**.
1. **[ACP2E-5280](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5280.md)** : correction d’un problème en raison duquel les clients rencontraient une erreur lors de la connexion lorsque **[!UICONTROL Category Permissions]** était activé.
1. **[ACP2E-3752](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-3752.md)** : correction du problème en raison duquel le traitement de l’importation de produit renvoie l’erreur *Avertissement : clé de tableau non définie « apply_to »* lorsque de nombreuses opérations d’importation de produit sont créées.
1. **[ACP2E-5295](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5295.md)** : correction d’un problème en raison duquel la réindexation parallèle des prix des produits échouait avec l’erreur `Fail in child process` lors de l’exécution après l’indexeur **[!UICONTROL Inventory]** dans le même processus.
1. **[ACP2E-5298](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5298.md)** : correction du problème en raison duquel les utilisateurs administrateurs ayant un accès en lecture seule aux règles de prix des paniers peuvent générer ou supprimer des codes de coupon.
1. **[ACP2E-5333](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5333.md)** : correction d’un problème en raison duquel l’actualisation d’un segment client avec une condition **[!UICONTROL Total Number of Orders]** qui utilise l’opérateur **[!UICONTROL is not]** et une valeur d’un ou de plusieurs échoue avec l’erreur *Opérateur inconnu spécifié*.
1. **[ACP2E-5425](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5425.md)** : correction du problème en raison duquel les clients reçoivent des e-mails de confirmation de commande en double pour la même commande.

Utilisez le menu à gauche pour accéder à une page de correctif spécifique.
