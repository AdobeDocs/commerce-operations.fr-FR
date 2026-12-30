---
title: 'ACSD-48570 : correction du problème de lien de réinitialisation du mot de passe de l’administrateur avec le code de magasin dans l’URL'
description: Appliquez le correctif ACSD-48570 pour résoudre le problème Adobe Commerce en raison duquel la page de réinitialisation du mot de passe n’était pas accessible via le lien Admin reset password lorsque la configuration [!UICONTROL Add Store Code to URLs] était activée.
feature: Security, User Account
role: Admin, Developer
exl-id: 049a82ff-80e3-46a1-8472-ac74de0e365f
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: 4560f5f5-d00c-5b5d-b61b-369d85ef7a26
    internal-label: User Account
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
source-wordcount: '383'
ht-degree: 0%
---
# ACSD-48570 : correction du problème de lien de réinitialisation du mot de passe de l’administrateur avec le code de magasin dans l’URL

Correctif ACSD-48570 pour résoudre le problème d’Adobe Commerce en raison duquel la page de réinitialisation du mot de passe n’était pas accessible via le lien de réinitialisation du mot de passe d’administration lorsque la configuration *[!UICONTROL Add Store Code to URLs]* était activée. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.58 est installée. L’ID du correctif est ACSD-48570. Notez que le problème a été résolu dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.5

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.6-p8

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Lorsque le paramètre **[!UICONTROL Add Store Code to URLs]** est activé, la fonctionnalité de réinitialisation du mot de passe de l’administrateur ne fonctionne pas correctement.
Lorsqu’un utilisateur administrateur demande une réinitialisation de mot de passe et clique sur le lien de récupération dans l’e-mail, il est redirigé vers la page de connexion ou reçoit une erreur 404 au lieu d’être redirigé vers le formulaire de réinitialisation de mot de passe. Cela empêche les administrateurs de récupérer leurs comptes sans intervention manuelle.

<u>Procédure à suivre</u> :

1. Activez la configuration **[!UICONTROL Add Store Code to URLs]** sur **[!UICONTROL Store]** > **[!UICONTROL Configuration]** > **[!UICONTROL General]** > **[!UICONTROL Web]** > **[!UICONTROL URL Options]**.
1. Déconnectez-vous du panneau d’administration et cliquez sur le lien **[!UICONTROL Forgot your password?]** sur la page de connexion d’administrateur.
1. Saisissez l’adresse e-mail de l’utilisateur administrateur, transmettez le captcha, puis cliquez sur **[!UICONTROL Retrieve Password]**.
1. Ouvrez l’e-mail de réinitialisation de mot de passe et cliquez sur le lien de récupération du mot de passe.

<u>Résultats attendus</u> :

Le formulaire de réinitialisation du mot de passe doit s’afficher.

<u>Résultats réels</u> :

La page de connexion ou une page d’erreur 404 s’affiche à la place du formulaire de réinitialisation du mot de passe.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
