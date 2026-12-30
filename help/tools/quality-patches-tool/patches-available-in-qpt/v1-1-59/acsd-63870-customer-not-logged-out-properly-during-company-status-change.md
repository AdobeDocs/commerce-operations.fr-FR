---
title: 'ACSD-63870 : le client ne s''est pas déconnecté correctement lors du changement de statut de la société'
description: Appliquez le correctif ACSD-63870 pour résoudre le problème d’Adobe Commerce en raison duquel un client d’une société n’est pas correctement déconnecté lorsque le statut de la société change au cours d’une session client active.
feature: Customers, B2B, Companies
role: Admin, Developer
exl-id: 4488f3cb-bb34-491e-8821-c2e98ff69429
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: e9004f3c-09ae-5d24-acd2-fa0987fdb66e
    internal-label: Companies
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
source-wordcount: '336'
ht-degree: 0%
---
# ACSD-63870 : le client ne s&#39;est pas déconnecté correctement lors du changement de statut de la société

Le correctif ACSD-63870 résout le problème où un client d&#39;une entreprise n&#39;est pas correctement déconnecté lorsque le statut de l&#39;entreprise change pendant une session client active. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.59 est installée. L’ID du correctif est ACSD-63870. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.8.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4-p6

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.4-p10

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Échec de déconnexion du client lorsque le statut de l’entreprise est modifié au cours d’une session client active.

<u>Procédure à suivre</u> :

1. Activez la fonctionnalité B2B.
1. Créez un produit simple.
1. Créez une nouvelle entreprise et marquez-la comme *Active*.
1. Connectez-vous en tant qu’utilisateur de l’entreprise et ajoutez un produit au panier.
1. Passez en caisse jusqu’à l’étape [!UICONTROL Shipping Address]. Ne saisissez pas l’adresse.
1. Accédez à Admin et modifiez le statut de la société en *Approbation en attente*.
1. Revenez au serveur frontal et renseignez l’adresse de livraison.

<u>Résultats attendus</u> :

Le client a été déconnecté.

<u>Résultats réels</u> :

* Les utilisateurs reçoivent l&#39;erreur *Un problème est survenu*.
* `var/log/exception.log` contient :

  ```yaml
  report.CRITICAL: InvalidArgumentException: Incorrect theme identification key in /home/lib/internal/Magento/Framework/View/Design/Theme/FlyweightFactory.php:60
  ```


## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Étapes supplémentaires requises après l’installation du correctif

(Cette section est facultative ; certaines étapes peuvent être nécessaires après l’application du correctif pour résoudre le problème.) 

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
