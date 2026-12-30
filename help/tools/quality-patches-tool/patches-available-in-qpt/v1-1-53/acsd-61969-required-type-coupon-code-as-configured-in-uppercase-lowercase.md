---
title: 'ACSD-61969 : requis pour saisir le code de coupon tel que configuré en majuscules ou en minuscules'
description: Appliquez le correctif ACSD-61969 pour résoudre le problème d’Adobe Commerce où un utilisateur doit saisir le code de coupon exactement tel qu’il est configuré en majuscules ou en minuscules.
feature: Price Rules
role: Admin, Developer
exl-id: 4bdf797b-2570-49f8-8e03-952b49ed1d18
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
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
source-wordcount: '342'
ht-degree: 0%
---
# ACSD-61969 : requis pour saisir le code de coupon tel que configuré en majuscules ou en minuscules

Le correctif ACSD-61969 corrige le problème en raison duquel un utilisateur doit saisir le code de coupon exactement tel qu’il est configuré en majuscules ou en minuscules. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.53 est installée. L’ID du correctif est ACSD-61969. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.8.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.7-p1

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.7 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Vous devez saisir le code de coupon exactement comme configuré en majuscules ou en minuscules lors de son application à partir du serveur principal. Ils sont sensibles à la casse lors de la création de la commande d’administration, mais pas au storefront.

<u>Procédure à suivre</u> :

1. Créez un *[!UICONTROL Cart Price Rule]* avec un coupon *TEST* spécifique. Assurez-vous que le code du coupon est en majuscules.
1. Créez une commande dans l’Admin.
1. Ajoutez *test* au champ *[!UICONTROL Apply Coupon Code]* et cliquez sur la flèche près du champ pour appliquer le coupon.
1. Observez le résultat.

<u>Résultats attendus</u> :

Le coupon a été appliqué. Le champ de coupon n’est pas sensible à la casse.

<u>Résultats réels</u> :

Le coupon n’est pas appliqué. L’erreur suivante s’affiche :

*Le code de coupon « test » n&#39;est pas valide. Vérifiez le code et réessayez.*

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

[[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
