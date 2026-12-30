---
title: 'ACSD-58108 : des erreurs SQL se produisent dans l’extension du module personnalisé de la grille de commande en raison d’un nom de table de jointure manquant'
description: Appliquez le correctif ACSD-58108 pour résoudre le problème d’Adobe Commerce où un nom de table de jointure manquant dans l’extension du module personnalisé de grille de commande provoque des erreurs SQL lors du filtrage de certaines colonnes.
feature: Orders, System
role: Admin, Developer
type: Troubleshooting
exl-id: 1195e1c3-575c-48d6-8a10-c300f9bbb84a
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 8d0b446f-5b16-5a10-b272-01143504a11c
    internal-label: System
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
source-wordcount: '329'
ht-degree: 0%
---
# ACSD-58108 : des erreurs SQL se produisent dans l’extension du module personnalisé de la grille de commande en raison d’un nom de table de jointure manquant

Le correctif ACSD-58108 corrige le problème où un nom de table de jointure manquant dans l’extension du module personnalisé de grille de commande provoque des erreurs SQL lors du filtrage de certaines colonnes. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.69 est installée. L’ID du correctif est ACSD-58108. Notez que ce problème doit être résolu dans Adobe Commerce 2.5.0.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.6

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.6 - 2.4.7-p6

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Le nom de la table de jointure manquant dans la table de récupération d&#39;origine entraîne des erreurs SQL dans la grille de commande lors de l&#39;utilisation d&#39;une extension de module personnalisé. Ce problème se produit, car la fonction `addFilterToMap` ne fonctionne pas pour certaines colonnes après la jonction de la table **[!UICONTROL sales_order_item]**, ce qui entraîne des erreurs lors du filtrage.

<u>Procédure à suivre</u> :

&#x200B;01. Installez une instance de développement 2.4.
&#x200B;02. Créez une commande.
&#x200B;03. Installez un module personnalisé avec une extension SQL.
&#x200B;04. Accédez à **[!UICONTROL Admin]** > **[!UICONTROL Sales]** > **[!UICONTROL Orders]**.
&#x200B;05. Appliquez le filtre **[!UICONTROL Purchase Date]** et attendez le résultat.
&#x200B;06. Appliquer le filtre **[!UICONTROL Product SKU]**.

<u>Résultats attendus</u> :

Le filtrage des ordres dans la grille de commandes fonctionne sans erreur.

<u>Résultats réels</u> :

Une erreur se produit lors de l’application de filtres dans la grille de commande.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
