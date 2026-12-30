---
title: 'ACSD-54472 : les clients d’une société rejetée peuvent toujours s’authentifier'
description: Appliquez le correctif ACSD-54472 pour résoudre le problème d’Adobe Commerce où les clients d’une société refusée peuvent toujours s’authentifier et où les clients d’une société bloquée et refusée peuvent toujours passer des commandes.
feature: B2B
role: Admin, Developer
exl-id: c0bd960f-609b-4253-9fc8-dc47fbbddc93
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
subfeature_v2:
  - id: f56d26ed-050b-4fb7-b29b-8e6e994e80a2
    internal-label: B2B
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
source-wordcount: '414'
ht-degree: 0%
---
# ACSD-54472 : les clients d’une société rejetée peuvent toujours s’authentifier

Le correctif ACSD-54472 corrige le problème en raison duquel les clients d’une société refusée peuvent toujours s’authentifier, et les clients d’une société bloquée et refusée peuvent toujours passer des commandes. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.40 est installée. L’ID du correctif est ACSD-54472. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.6

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.6 - 2.4.6-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Les clients d’une société refusée peuvent toujours s’authentifier, et les clients d’une société bloquée et refusée peuvent toujours passer des commandes.

<u>Procédure à suivre</u> :

1. Créez une entreprise.
1. Ajouter des produits au panier via [!DNL GraphQL].
1. Remplacez le statut de l&#39;entreprise par *Bloqué*.
1. Envoyez une demande [!DNL GraphQL] pour passer la commande et créer un devis négociable.
1. Modifiez le statut de la société en *Rejeté*.
1. Envoyez une requête [!DNL GraphQL] pour obtenir le jeton d’autorisation utilisateur de l’entreprise.
1. Définir le statut du client sur *Inactif*.
1. Envoyez une requête [!DNL GraphQL] pour obtenir le jeton d’autorisation utilisateur de l’entreprise.

<u>Résultats attendus</u> :

* La commande et le devis négociable ne sont pas passés par l&#39;utilisateur de la société *Bloquée*.
* Le jeton d&#39;autorisation n&#39;est pas obtenu pour l&#39;utilisateur de la société *Rejetée*.
* Le jeton d’autorisation n’est pas obtenu pour le client *Inactif*.

<u>Résultats réels</u> :

* La commande et le devis négociable sont passés par l&#39;utilisateur de la société *Bloquée*.
* Le jeton d’autorisation est obtenu pour l’utilisateur de la société *Rejetée*.
* Obtention du jeton d’autorisation pour le client *Inactif*.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
