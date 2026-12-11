---
title: Installation et utilisation
description: Découvrez comment utiliser l’outil de correctifs de la qualité pour examiner, appliquer, rétablir et gérer les correctifs de qualité pour Adobe Commerce.
exl-id: f9ad37e9-2d0f-4bc8-a98b-6d60b6f56d42
feature: Configuration, Install
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 6388cf7b-8a81-5248-a1e4-7bb57bbe250f
    internal-label: Install
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 5219b4574e819db7cb72abdbdfbe30a562e9120c
workflow-type: tm+mt
source-wordcount: '1065'
ht-degree: 0%
---
# Installation et utilisation

[[!DNL Quality Patches Tool]](https://github.com/magento/quality-patches) (QPT) fournit une collection organisée de correctifs de qualité développés par Adobe et la communauté Magento Open Source. Utilisez QPT pour examiner, appliquer, rétablir et gérer les correctifs pour votre installation Adobe Commerce ou Magento Open Source.

QPT complète le cycle de publication standard d’Adobe Commerce en distribuant un ensemble ciblé de correctifs sélectionnés pour avoir un large impact sur la base des commerçants en dehors des versions de produits planifiées. Les correctifs individuels peuvent ne pas être disponibles via QPT et la disponibilité des correctifs varie selon la version d’Adobe Commerce. Si un correctif n’est pas disponible, cela n’indique pas nécessairement que le problème n’est pas pris en charge.

Le QPT est destiné à la résolution ciblée de problèmes, et non à la maintenance continue. Pour une stratégie de correctif de qualité à long terme, effectuez la mise à niveau vers la dernière version prise en charge d’Adobe Commerce. Les correctifs QPT résolvent les problèmes de qualité et ne remplacent pas les mises à jour de sécurité requises. Avant d’appliquer un correctif, maintenez votre installation à jour avec la version de correctif de sécurité applicable et suivez la [politique de correctifs de sécurité Adobe Commerce](/help/release/security-patching-policy.md).

QPT ne remplace pas les mises à niveau d’Adobe Commerce, les procédures de mise à jour de sécurité ou le développement personnalisé.

Regardez la [vidéo technique](https://experienceleague.adobe.com/docs/commerce-learn/tutorials/tools/quality-patch-tool.html?lang=fr) pour savoir comment utiliser l’outil de correctifs de qualité.

>[!INFO]
>
>Voir [Application de correctifs individuels](#apply-individual-patches) pour obtenir des instructions sur l’application de correctifs à vos projets Adobe Commerce.
>Voir [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) pour afficher les correctifs publiés et leurs versions Adobe Commerce prises en charge.

>[!WARNING]
>
>L’application d’un grand nombre de correctifs peut compliquer la base de code et rendre les futures mises à niveau plus difficiles. Dans la mesure du possible, effectuez une mise à niveau vers une version d’Adobe Commerce prise en charge au lieu de compter sur de nombreux correctifs individuels.

## Installer

Pour Adobe Commerce sur les infrastructures cloud, le package `magento/quality-patches` est inclus dans le package ECE-Tools. Pour les déploiements sur site et Magento Open Source, ajoutez le package à votre projet.

Avant d’installer le package sur un déploiement sur site ou un projet Magento Open Source, installez le [[!DNL Git]](https://github.com/git-guides/install-git) ou le [correctif](https://man7.org/linux/man-pages/man1/patch.1.html). Ajoutez ensuite le package du compositeur `magento/quality-patches` à `composer.json` :

```shell
composer require magento/quality-patches
```

## Affichage des correctifs individuels

Pour afficher les correctifs disponibles pour votre version d’Adobe Commerce :

```shell
./vendor/bin/magento-patches status
```

Exemple de sortie :

| Id | Titre | Type | Statut | Détails |
|--- |--- |--- |--- |--- |
| MAGECLOUD-5069 | FPC est désactivé pendant les déploiements | Facultatif | Non appliqué | Composants affectés : <br> - magento/module-page-cache |
| MCLOUD-5650 | Conserver la configuration de déploiement après lecture du fichier | Facultatif | Non appliqué | Composants affectés : <br> - magento/framework |
| MCLOUD-5684 | La pagination ne fonctionne pas - product_list_limit=all | Facultatif | Non appliqué | Composants concernés : - Magento/module-elasticsearch |
| MCLOUD-5837 | Correction du problème de répartition de charge | Obsolète | Appliqué | Remplacement recommandé : MC-1 <br> Composants concernés : - magento/framework |
| BUNDLE-2554 | Définir le bug des informations de paiement | Facultatif | Non appliqué | Composants concernés : <br>- amzn/amazon-pay-module |
| MC-1 | Correction du problème 1 | Facultatif | Appliqué | Composants affectés : <br> - magento/module-cms |
| MC-2 | Correction du problème 2 | Facultatif | Non appliqué | Composants affectés : <br> - magento/module-cms |
| MC-3 | Correction du problème 3. | Facultatif | Non appliqué | Correctifs requis : <br> - MC-2 <br>Composants affectés : <br> - magento/module-cms |
| MC-3-V2 | Mise à jour du correctif pour le problème 3, remplace le correctif MC-3 | Facultatif | S.O. | Composants affectés : <br>- magento/module-cms |

Adobe Commerce 2.3.5.

Les correctifs disponibles sont déterminés par :
- Version Adobe Commerce installée.
- Version QPT installée.
- Exigences de compatibilité des correctifs.

### Types de correctifs

| Type | Description |
|--- |--- |
| Facultatif | Tous les correctifs du package [!DNL Quality Patches Tool] et [Guide de Commerce sur les infrastructures cloud > Appliquer des correctifs](https://experienceleague.adobe.com/docs/commerce-cloud-service/user-guide/develop/upgrade/apply-patches.html?lang=fr) sont facultatifs pour les installations Adobe Commerce. |
| Obsolète | Un patch qui n’est plus recommandé et qui a généralement été remplacé par un autre patch. Si vous avez appliqué le correctif, nous vous recommandons de le rétablir. Une fois le correctif rétabli, il est supprimé du tableau d’état. |

### Statut du correctif

| Statut | Description |
|--- |--- |
| Appliqué | Le correctif a été appliqué. |
| Non appliqué | Le correctif n’a pas été appliqué. |
| S.O. | Impossible de déterminer le statut du correctif en raison de conflits. |

### Détails du correctif

| Détail | Description |
|--- |--- |
| Composants concernés | Modules Adobe Commerce concernés par le problème. |
| Correctifs requis | Correctifs qui doivent être appliqués avant que le correctif sélectionné puisse fonctionner correctement. |
| Remplacement recommandé | Correctif qui est un remplacement recommandé d’un correctif obsolète. |

## Application de correctifs individuels {#apply-individual-patches}

>[!WARNING]
>
>Testez les correctifs dans un environnement de développement ou d’évaluation avant de les déployer en production. Créez une sauvegarde avant d’appliquer les correctifs. Voir [Sauvegarder et restaurer le système de fichiers, le média et la base de données](https://experienceleague.adobe.com/docs/commerce-operations/installation-guide/tutorials/backup.html?lang=fr).

Avant d’appliquer un correctif, consultez la description du correctif pour déterminer si le problème affecte votre environnement.

Pour appliquer un seul correctif, exécutez la commande suivante où `ACP2E-XXXX` est l’identifiant de correctif spécifié dans le tableau d’état :

```shell
./vendor/bin/magento-patches apply ACP2E-XXXX
```

Vous pouvez également appliquer plusieurs correctifs en séparant les identifiants de correctif par des espaces :

```shell
./vendor/bin/magento-patches apply ACP2E-XXXX ACP2E-YYYY
```

Après avoir appliqué un correctif, nettoyez le cache avant de valider les modifications :

```shell
./bin/magento cache:clean
```

>[!INFO]
>
>Après la mise à niveau vers une nouvelle version d’Adobe Commerce, réappliquez les correctifs qui ne sont pas inclus dans cette version. Voir [Réappliquer les correctifs après une mise à niveau](#re-apply-patches-after-an-upgrade). Avant la mise à niveau, Adobe recommande de conserver un enregistrement des correctifs appliqués à votre projet. Cet enregistrement peut vous aider à identifier les correctifs qui devront être réappliqués après la mise à niveau.

## Rétablissement de correctifs individuels

>[!WARNING]
>
>Testez la réversion des correctifs dans un environnement de développement ou d’évaluation avant le déploiement en production. Créez une sauvegarde avant de rétablir les correctifs. Voir [Sauvegarder et restaurer le système de fichiers, le média et la base de données](https://experienceleague.adobe.com/docs/commerce-operations/installation-guide/tutorials/backup.html?lang=fr).

Pour rétablir un seul correctif, exécutez la commande suivante où `ACP2E-XXXX` est l’identifiant de correctif spécifié dans le tableau d’état :

```shell
./vendor/bin/magento-patches revert ACP2E-XXXX
```

Pour rétablir plusieurs correctifs :

```shell
./vendor/bin/magento-patches revert ACP2E-XXXX ACP2E-YYYY
```

Pour rétablir tous les correctifs appliqués :

```shell
./vendor/bin/magento-patches revert --all
```

Après avoir rétabli les correctifs, nettoyez le cache avant de valider les modifications :

```shell
./bin/magento cache:clean
```

## Mettre à jour le QPT

Adobe publie régulièrement de nouveaux correctifs individuels. Pour accéder aux correctifs nouvellement publiés, mettez à jour [!DNL Quality Patches Tool] vers la dernière version :

```shell
composer update magento/quality-patches
```

Pour afficher les correctifs nouvellement disponibles, exécutez :

>[!TIP]
>
>Les correctifs ajoutés dans la dernière version sont affichés au bas du tableau.

```shell
./vendor/bin/magento-patches status
```

## Réappliquer les correctifs après une mise à niveau {#re-apply-patches-after-an-upgrade}

Après la mise à niveau d’Adobe Commerce, réappliquez les correctifs qui ne sont pas inclus dans la version mise à niveau.

1. Mettez à jour le [!DNL Quality Patches Tool] :

   ```shell
   composer update magento/quality-patches
   ```

1. Consultez l’enregistrement des correctifs précédemment appliqués que vous avez conservés avant la mise à niveau. Consultez la recommandation dans [Application de correctifs individuels](#apply-individual-patches).

1. Appliquez les correctifs encore nécessaires :

   ```shell
   ./vendor/bin/magento-patches apply ACP2E-XXXX
   ```

   L’application de correctifs individuellement peut faciliter la validation et le dépannage.

1. Nettoyez le cache :

   ```shell
   ./bin/magento cache:clean
   ```

   >[!INFO]
   >
   >Lorsque vous exécutez la commande `status`, les correctifs qui étaient inclus dans la nouvelle version ne s&#39;affichent plus dans le tableau des correctifs disponibles.

## Journalisation

Le [!DNL Quality Patches Tool] enregistre toutes les opérations dans le fichier `<Commerce_root>/var/log/patch.log`.
