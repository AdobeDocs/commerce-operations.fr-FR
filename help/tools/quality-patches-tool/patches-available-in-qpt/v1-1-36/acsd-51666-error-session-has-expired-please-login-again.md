---
title: 'ACSD-51666 : erreur « La session a expiré, veuillez vous reconnecter ». après vous être connecté'
description: Appliquez le correctif ACSD-51666 pour résoudre le problème Adobe Commerce où l’erreur *La session a expiré, veuillez vous reconnecter.* se produit après votre tentative de connexion.
feature: Customers
role: Admin, Developer
exl-id: 8968b314-6625-45fa-9733-20560cca7089
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-18
source-git-commit: ac422b32b3f7ae6980aef7a4f9f136ef23018701
workflow-type: tm+mt
source-wordcount: '419'
ht-degree: 0%
---
# ACSD-51666 : erreur *La session a expiré, veuillez vous reconnecter.* après vous être connecté

Le correctif ACSD-51666 corrige le problème suivant : *La session a expiré. Veuillez vous reconnecter.* se produit après avoir tenté de vous connecter. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.36 est installée. L’ID du correctif est ACSD-51666. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.5-p1

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.3.7 - 2.4.6-p2

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Vous obtenez l&#39;erreur *La session a expiré, veuillez vous reconnecter.* lorsque vous tentez de vous connecter avec le nouveau mot de passe d’un appareil après avoir réinitialisé le mot de passe sur un autre appareil. Cela ne se produit que s’il existe une requête Ajax supplémentaire sur la page ajoutée par un module personnalisé.

<u>Procédure à suivre</u> :

1. Installez un module personnalisé qui ajoute une requête Ajax sur chaque page du storefront.
1. Créez un compte.
1. Déconnectez-vous et revenez à la page de connexion.
1. Ouvrez le lien *Mot de passe oublié* dans un autre navigateur et envoyez l&#39;e-mail *Réinitialiser le mot de passe*.
1. Ouvrez l’e-mail de réinitialisation de mot de passe dans le premier navigateur et définissez le nouveau mot de passe.
1. Essayez de vous connecter dans le deuxième navigateur.

<u>Résultats attendus</u> :

La première tentative de connexion réussit.

<u>Résultats réels</u> :

* *La session a expiré, veuillez vous reconnecter.* erreur.
* Vous n’êtes pas connecté et redirigé vers la page d’accueil.
* La deuxième tentative de connexion a réussi.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
