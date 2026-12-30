---
title: 'ACSD-65684 : la mise à niveau de Magento_Company dans B2B 1.5.2 est lente avec plus de 100 000 enregistrements dans company_structure'
description: Appliquez le correctif ACSD-65684 pour résoudre le problème d’Adobe Commerce où la mise à niveau du module Magento_Company dans B2B 1.5.2 prend trop de temps en raison du traitement d’un grand nombre d’enregistrements (~100 000+) dans la table company_structure.
feature: B2B
role: Admin, Developer
type: Troubleshooting
exl-id: 1b45ebe4-4fb4-4fb5-b107-a2d44ec784e0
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
source-wordcount: '288'
ht-degree: 0%
---
# ACSD-65684 : la mise à niveau de `Magento_Company` dans [!DNL B2B] version 1.5.2 est lente avec plus de 100 000 enregistrements dans `company_structure`

Le correctif ACSD-65684 corrige un problème de performances en raison duquel la mise à niveau du module `Magento_Company` dans [!DNL B2B] 1.5.2 prend trop de temps lors du traitement de plus de 100 000 enregistrements dans la table `company_structure`. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.64 est installée. L’ID du correctif est ACSD-65684. Notez que ce problème doit être résolu dans Adobe Commerce 2.4.9.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce B2B (toutes les méthodes de déploiement) 1.5.2

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce B2B (toutes les méthodes de déploiement) 1.5.2

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Problème de performance en raison duquel la mise à niveau du module `Magento_Company` dans [!DNL B2B] version 1.5.2 prend trop de temps lors du traitement de plus de 100 000 enregistrements dans la table `company_structure`.

<u>Procédure à suivre</u> :

1. Installez Adobe Commerce 2.4.7-p4 avec [!DNL B2B].
1. Ajoutez 100 000 enregistrements à la table `company_structure`.
1. Effectuez la mise à niveau vers Adobe Commerce 2.4.7-p5 et le dernier module [!DNL B2B] (1.5.2).
1. Appliquez le correctif ACSD-65540.
1. Exécuter :

```shell
bin/magento setup:upgrade
```

<u>Résultats attendus</u> :

`setup:upgrade` se termine dans un délai raisonnable.

<u>Résultats réels</u> :

L&#39;exécution de `setup:upgrade` prend trop de temps.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
