---
title: 'ACSD-61622 : [!DNL FedEx] taux spécifiques au compte manquants dans la réponse de l’API REST'
description: Appliquez le correctif ACSD-61622 pour résoudre le problème d’Adobe Commerce où les taux spécifiques au compte [!DNL FedEx] sont absents de la réponse de l’API REST.
feature: Shipping/Delivery
role: Admin, Developer
exl-id: 59e33dc4-3f9b-4590-95b6-e98c77e750ee
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 04d3134c-2afb-5bd7-ac14-e19fa935e848
    internal-label: Shipping/Delivery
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
source-wordcount: '343'
ht-degree: 0%
---
# ACSD-61622 : [!DNL FedEx] taux spécifiques au compte manquants dans la réponse de l’API REST

Le correctif ACSD-61622 résout le problème en raison duquel les taux spécifiques au compte [!DNL FedEx's] sont manquants dans la réponse de l’API REST. Il ajoute le type de requête de taux `ACCOUNT` à la requête de l’API REST envoyée par Adobe Commerce à [!DNL FedEx], qui renvoie une réponse similaire à la réponse de l’API SOAP. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.57 est installée. L’ID du correctif est ACSD-61622. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.8.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.6-p5

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.6-p1 - 2.4.6-p8

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

[!DNL FedEx's] taux spécifiques au compte sont absents de la réponse de l’API REST.

<u>Procédure à suivre</u> :

1. Installez une instance Adobe Commerce propre.
1. Créez un produit simple d&#39;un poids de 5 livres.
1. Configurez [!DNL FedEx] pour l’API REST.
1. Activez la méthode d&#39;expédition [!DNL FedEx] et effacez le cache.
1. Commencer à observer le fichier journal : `var/log/shipping.log`
1. Ajoutez un produit simple au panier et accédez à la page d’expédition lors du passage en caisse. Exemple de données client :

   * Code postal : 58601
   * Noms : John Doe
   * Adresse : 196 Eulalia Burg
   * Pays : US
   * État : Dakota du Nord
   * Numéro de téléphone : 187-563-3627

<u>Résultats attendus</u> :

`PAYOR_ACCOUNT_PACKAGE` taux sont disponibles dans la réponse de l’API REST, similaires aux réponses de l’API SOAP.

<u>Résultats réels</u> :

Seuls `PAYOR_LIST_PACKAGE` taux sont disponibles dans la réponse, ce qui signifie qu&#39;il n&#39;y a aucun taux (de compte) négocié de [!DNL FedEx].

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
