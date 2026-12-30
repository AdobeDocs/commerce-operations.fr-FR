---
title: 'ACSD-63974 : corrige le temps de chargement lent de [!UICONTROL Requisition List] avec la pagination'
description: Appliquez le correctif ACSD-63974 pour résoudre le problème en raison duquel le chargement de la page [!UICONTROL Requisition List] prend du temps lorsqu’il y a trop d’éléments.
feature: B2B
role: Admin, Developer
exl-id: 1798baa3-da2f-44eb-8312-1f1b3f75b24d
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
source-wordcount: '287'
ht-degree: 0%
---
# ACSD-63974 : corrige le temps de chargement lent de [!UICONTROL Requisition List] avec la pagination

Le correctif ACSD-63974 corrige le problème en raison duquel le chargement de la page **[!UICONTROL Requisition List]** prend du temps lorsqu’il y a trop d’éléments. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.61 est installée. L’ID du correctif est ACSD-63974. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.8.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.7-p4

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.7-p4

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Le chargement de la page **[!UICONTROL Requisition List]** est long lorsqu’il y a de nombreux éléments (2 000+). Cela est dû à l’absence de pagination, ce qui entraîne le chargement simultané de tous les éléments.

<u>Procédure à suivre</u> :

1. Accédez à **[!UICONTROL Admin]** > **[!UICONTROL Stores]** > *[!UICONTROL Settings]* > **[!UICONTROL Configuration]** > *[!UICONTROL General]* > **[!UICONTROL B2B features]**.
1. Définir **[!UICONTROL Enable Requisition List]** sur *Oui*.
1. Générez plus de 2 000 produits en modifiant le nœud `simple_products` dans `setup/performance-toolkit/profiles/ce/small.xml`.
1. Exécutez la commande :

   ```shell
   bin/magento setup:perf:generate-fixtures ./setup/performance-toolkit/profiles/ce/small.xml
   ```

1. Créer un client et se connecter.
1. Ajouter tous les produits à **[!UICONTROL Requisition List]**.
1. Afficher **[!UICONTROL Requisition List]** sur le storefront.


<u>Résultats attendus</u> :

La page doit se charger dans un délai raisonnable.


<u>Résultats réels</u> :

Le temps de chargement de la page augmente avec le nombre d’éléments, car tous les éléments sont chargés en même temps en raison de l’absence de pagination.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : mises à niveau et correctifs > Appliquer des correctifs dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
