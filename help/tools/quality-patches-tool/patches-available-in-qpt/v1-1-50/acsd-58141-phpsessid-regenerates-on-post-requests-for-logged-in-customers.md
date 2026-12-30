---
title: 'ACSD-58141 : PHPSESSID se régénère sur les requêtes POST pour les clients connectés avec le cache L2 Redis activé'
description: Appliquez le correctif ACSD-58141 pour résoudre le problème Adobe Commerce où « PHPSESSID » se régénère sur les requêtes POST sur la zone Storefront pour un client connecté avec le cache L2 Redis activé, et le client est mis à jour à partir de Admin.
feature: Customers, Cache
role: Admin, Developer
exl-id: c188c215-204c-489f-8703-4c81ca8703b7
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: e7dae43f-215c-4cdf-90d3-c5a461a6e669
    internal-label: Admin tools and workspace
subfeature_v2:
  - id: b673188e-f9fa-492a-b470-c8f949bf7827
    internal-label: Cache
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
source-wordcount: '415'
ht-degree: 0%
---
# ACSD-58141 : PHPSESSID se régénère sur [!DNL POST] requêtes pour les clients connectés si le cache L2 Redis est activé

Le correctif ACSD-58141 corrige le problème où `PHPSESSID` se régénère sur [!DNL POST] requêtes pour un client connecté si le cache L2 Redis est activé et que le client est mis à jour depuis Admin. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.50 est installée. L’ID du correctif est ACSD-58141. Notez que le problème a été résolu dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.6

**Compatible avec les versions Adobe Commerce et Magento Open Source :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.6-p7

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

`PHPSESSID` est régénéré sur [!DNL POST] requêtes pour un client connecté avec le cache Redis L2 activé.

<u>Conditions Préalables</u>

L’environnement doit être configuré avec Redis ayant au moins 3 nœuds.

<u>Procédure à suivre</u> :

1. Créez un produit simple.
1. Créez un client et connectez-vous à la vitrine.
1. Vérifiez la valeur de `PHPSESSID`.
1. Envoyez quelques [!DNL POST] requêtes (par exemple, ajout d’un produit au panier) et vérifiez que `PHPSESSID` reste le même).
1. Connectez-vous au panneau **[!UICONTROL Admin]** et modifiez le deuxième prénom du client.
1. Lorsque le deuxième prénom est enregistré, modifiez-le et enregistrez-le à nouveau plusieurs fois.
1. Sur le storefront, envoyez une requête [!DNL POST]. `PHPSESSID` aurait dû être mis à jour.
1. Sur le storefront, envoyez une autre requête [!DNL POST] et vérifiez `PHPSESSID`.
1. Répétez l’étape précédente plusieurs fois.

<u>Résultats attendus</u>

`PHPSESSID` n&#39;est régénéré qu&#39;une seule fois après modification des données client.

<u>Résultats réels</u> :

`PHPSESSID` est régénéré chaque fois que les [!DNL POST] requêtes sont envoyées.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
