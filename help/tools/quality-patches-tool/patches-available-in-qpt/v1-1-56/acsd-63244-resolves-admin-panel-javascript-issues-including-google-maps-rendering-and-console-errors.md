---
title: 'ACSD-63244 : résolution des problèmes de JavaScript du panneau d’administration, y compris les erreurs de rendu et de console [!DNL Google Maps]'
description: Le correctif ACSD-63244 corrige les nombreux problèmes de JavaScript dans le panneau d’administration, y compris les problèmes de rendu [!DNL Google Maps] et les erreurs « Uncaught TypeError this._each is not a function » récurrentes dans la console du navigateur.
feature: Admin Workspace
role: Admin, Developer
exl-id: 1985c845-219e-4af4-8f70-62dd57722494
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: e7dae43f-215c-4cdf-90d3-c5a461a6e669
    internal-label: Admin tools and workspace
subfeature_v2:
  - id: bb2df8be-afdd-4818-b6b5-95ca1dd3bc3a
    internal-label: Admin workspace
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
source-wordcount: '282'
ht-degree: 0%
---
# ACSD-63244 : résolution des problèmes de JavaScript du panneau d’administration, y compris les erreurs de rendu et de console [!DNL Google Maps]

Le correctif ACSD-63244 corrige les nombreux problèmes de JavaScript dans le panneau d’administration, y compris les problèmes liés aux erreurs [!DNL Google Maps] de rendu et `Uncaught TypeError: this._each is not a function` récurrentes dans la console du navigateur. Ce correctif est disponible avec la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.56. L’ID du correctif est ACSD-63244. Notez que le problème devait être résolu dans Adobe Commerce 2.4.8.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

Adobe Commerce (toutes les méthodes de déploiement) 2.4.4, 2.4.4-p9, 2.4.6-p7, 2.4.7

**Compatible avec les versions d’Adobe Commerce :**

Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

* L’erreur `Uncaught TypeError: this._each is not a function` s’affiche dans la console du navigateur, interrompant la fonctionnalité de l’interface utilisateur d’administration.
* L&#39;erreur JavaScript empêche [!DNL Google Maps] de s&#39;afficher correctement.

<u>Procédure à suivre</u> :

1. Chargez l’interface utilisateur d’administration d’Adobe Commerce.
1. Ouvrez la console du navigateur et exécutez le script suivant :

   ```text
   Object.values([] || {}).forEach((function(e) {  
   e("dd")  
   }));  
   ```

<u>Résultats attendus</u> :

Les fonctions JavaScript disponibles dans la bibliothèque JS par défaut s’exécutent correctement sans erreurs.

<u>Résultats réels</u> :

Les erreurs JavaScript s’affichent dans la console du navigateur :

```text
Uncaught TypeError: this._each is not a function
```

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
