---
title: Politique d'application de correctifs de sécurité
description: Découvrez les correctifs de sécurité mensuels d’Adobe Commerce, les correctifs de sécurité critiques isolés et les correctifs de sécurité isolés et comment appliquer chaque mise à jour.
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
feature_v2:
  - id: b5f00040-57a0-4a6d-a39e-383b1936c2c9
    internal-label: Compliance
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: c32adafa-ed01-4b31-997e-2413013911b0
    internal-label: Integrations
  - id: cc250cf1-34eb-4863-80d0-d170d45ea067
    internal-label: Developer tools
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
subfeature_v2:
  - id: f2261633-201d-46c5-8a66-999e70527a83
    internal-label: PCI
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 4ccfba681106c8eae3da2589dd68335293c0771f
workflow-type: tm+mt
source-wordcount: '1173'
ht-degree: 0%
---
# Politique de correctifs de sécurité

À partir de janvier 2027, Adobe Commerce fournira des correctifs de sécurité en fonction du cycle de vie de chaque ligne de version :

- **Prise en charge standard ou étendue :** versions mensuelles cumulatives des correctifs de sécurité (`-pN`), fournies par le biais du compositeur. Lorsqu’il existe une vulnérabilité critique avec un score CVSS (Common Vulnerability Scoring System) élevé, Adobe publie également des correctifs de sécurité critiques isolés et facultatifs.
- **Période de transition de sécurité uniquement :** Correctifs de sécurité isolés limités et non cumulatifs pour Adobe Commerce 2.4.4 et 2.4.5, disponibles uniquement pendant la [période de transition de sécurité uniquement](lifecycle-policy.md#security-only-transitional-period) de chaque ligne de version, après la fin de la prise en charge étendue. Adobe Commerce 2.4.6 reçoit les versions `-pN` de sécurité uniquement au cours de sa période de transition.

## Versions mensuelles des correctifs de sécurité

À compter de janvier 2027, Adobe publiera mensuellement les correctifs de sécurité pour les lignes de version dans la prise en charge standard ou étendue en tant que packages de compositeur avec version, identifiés par le suffixe `-pN`.

Ces versions cumulatives incluent tous les correctifs de sécurité, de conformité et de qualité précédemment publiés pour la ligne de version applicable. Les clients doivent effectuer la mise à niveau vers la dernière version du correctif de sécurité pour maintenir la base de sécurité actuelle.

Les correctifs de sécurité de prise en charge étendue sont disponibles uniquement pour les clients Adobe Commerce, et non pour les installations Magento Open Source.

Adobe Commerce 2.4.6 continue de recevoir des versions `-pN` de sécurité uniquement du 1er septembre 2027 au 31 mai 2028, pendant sa période de transition de sécurité uniquement, plutôt que des correctifs de sécurité isolés. Adobe ne fournit pas de nouveaux correctifs de qualité pour cette ligne de version pendant cette période, y compris les correctifs pour les bogues fonctionnels signalés via le support Adobe Commerce.

## Correctifs de sécurité critiques isolés

À compter de janvier 2027, Adobe publiera [des correctifs de sécurité critiques isolés](versioning-policy.md#isolated-critical-security-fix) tous les mois pour les lignes de publication dans la prise en charge standard ou étendue lorsqu’une vulnérabilité a un score CVSS de 9.0 ou supérieur. Leur application est facultative et la version `-pN` correspondante inclut chaque correctif. Ils ne remplacent pas la mise à niveau vers la dernière version `-pN`. Pendant la période de transition réservée à la sécurité, Adobe Commerce 2.4.4 et 2.4.5 reçoivent des correctifs de sécurité isolés à la place, tandis que la version 2.4.6 reçoit des versions `-pN` uniquement dédiées à la sécurité.

## Correctifs de sécurité isolés pendant la période de transition de sécurité uniquement

À compter de janvier 2027, les correctifs de sécurité isolés ne seront disponibles que pour Adobe Commerce 2.4.4 et 2.4.5 pendant leurs [périodes de transition de sécurité uniquement](lifecycle-policy.md#security-only-transitional-period) respectives, après la fin de la prise en charge étendue.

Un correctif de sécurité isolé contient uniquement le code nécessaire pour résoudre une ou plusieurs vulnérabilités de sécurité spécifiques, fourni sous la forme d’un fichier code-diff spécifique plutôt que d’un package Composer complet.

Pendant cette période, les correctifs de sécurité isolés remplacent les versions mensuelles de `-pN` pour la ligne de version éligible. Ils ne sont pas cumulatifs : chaque fichier contient uniquement les correctifs spécifiés et les clients doivent appliquer tous les fichiers applicables dans la séquence requise.

| Ligne de version d’Adobe Commerce | Fin de la période transitoire réservée à la sécurité |
| --- | --- |
| 2.4.4 | 31 Mai 2027 |
| 2.4.5 | 31 Mai 2027 |

La période de transition réservée à la sécurité est une exception unique et limitée dans le temps qui s’écoule après la fin de la prise en charge étendue de chaque ligne de version éligible. Il fournit des correctifs de sécurité isolés pour Adobe Commerce 2.4.4 et 2.4.5, et des versions `-pN` de sécurité uniquement pour 2.4.6. Aucune des méthodes de diffusion ne comprend de correctifs de qualité pendant cette période.

## Appliquer les mises à jour de sécurité

Les procédures suivantes s’appliquent à compter de janvier 2027, selon le statut d’assistance de votre ligne de version.

### Lignes de version dans la prise en charge standard ou étendue

1. Consultez le [planning de publication](schedule.md), le bulletin de sécurité et les notes de mise à jour de votre ligne de version.

1. Effectuez la mise à niveau vers la dernière version mensuelle de `-pN` avec Composer, en suivant les [instructions de mise à niveau des correctifs de sécurité](../upgrade/implementation/perform-upgrade.md#example---security-patch).

1. Validez la mise à niveau dans l’évaluation avant le déploiement en production.

>[!NOTE]
>
>À compter de janvier 2027, si vous ne pouvez pas déployer immédiatement la version cumulée `-pN`, vous pouvez éventuellement appliquer le correctif de sécurité critique isolé correspondant. Le même correctif est inclus dans cette version de `-pN`.

### Lignes d&#39;appel de commande dans la période transitoire réservée à la sécurité

Pour Adobe Commerce 2.4.6, effectuez la mise à niveau vers la dernière version `-pN` de sécurité uniquement via le compositeur, en suivant les [instructions de mise à niveau des correctifs de sécurité](../upgrade/implementation/perform-upgrade.md#example---security-patch). Validez la mise à niveau dans l’évaluation avant le déploiement en production.

Les instructions de correctif de sécurité isolé suivantes s’appliquent uniquement à Adobe Commerce 2.4.4 et 2.4.5 :

1. **Confirmer l&#39;éligibilité.** Vérifiez que votre ligne de version est comprise dans sa période transitoire de sécurité uniquement.
1. **Consultez le bulletin de sécurité et les instructions d&#39;installation.** Identifiez les vulnérabilités, les composants et les correctifs requis.
1. **Confirmez votre version de référence.** Les correctifs de sécurité isolés sont testés exclusivement par rapport à la dernière version du correctif de sécurité (la dernière version `-p`) pour la ligne de version applicable. Effectuez la mise à niveau vers cette ligne de base avant d’appliquer des correctifs isolés.
1. **Vérifiez les correctifs installés.** Utilisez l&#39;outil [Version de Commerce](../tools/commerce-version-tool/intro.md) pour identifier les correctifs installés et manquants. Les clients Cloud doivent également vérifier les [correctifs cloud pour Commerce version](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/release-notes/cloud-patches#latest) qu’ils ont installés avant d’appliquer manuellement un correctif qui peut déjà être inclus.
1. **Appliquez tous les correctifs manquants applicables dans l&#39;ordre.** Suivez les instructions d’installation et utilisez les fichiers correspondant aux versions de vos composants installés. L’application du correctif isolé le plus récent n’inclut pas les correctifs précédents.
1. **Valider et déployer.** Effectuez des tests lors de l’évaluation, déployez via votre processus de modification normal et vérifiez le statut du correctif qui en résulte.

## Questions fréquentes

Les réponses suivantes expliquent en quoi les versions mensuelles des correctifs de sécurité, les correctifs de sécurité critiques isolés et les correctifs de sécurité isolés diffèrent.

### Les lignes de version prises en charge reçoivent-elles des correctifs de sécurité isolés en 2027 ?

Non. À compter de janvier 2027, les lignes de mise à jour de la prise en charge standard ou étendue recevront chaque mois `-pN` versions cumulatives de correctifs de sécurité, ainsi que des correctifs de sécurité critiques isolés en option. En attendant, la politique de correctif de sécurité isolé existante reste en vigueur, avec des versions suivant le [calendrier 2026](schedule.md).

### En quoi les correctifs de sécurité critiques isolés diffèrent-ils des correctifs de sécurité isolés ?

À compter de janvier 2027, des correctifs de sécurité critiques isolés fourniront des correctifs facultatifs à mise à jour unique pour les lignes de version dans la prise en charge standard ou étendue, et la version `-pN` correspondante les inclura. Elles ne sont publiées que pour les vulnérabilités ayant un score CVSS de 9.0 ou supérieur. En vertu de cette politique, les correctifs de sécurité isolés ne sont disponibles que pour Adobe Commerce 2.4.4 et 2.4.5 pendant leurs périodes de transition de sécurité uniquement. Ces deux lignes de version ne reçoivent aucune nouvelle version de `-pN`. Adobe Commerce 2.4.6 reçoit les versions `-pN` uniquement pour des raisons de sécurité au cours de sa période de transition.

### Chaque ligne de version plus ancienne reçoit-elle des correctifs de sécurité isolés ?

Non. À compter de janvier 2027, l’éligibilité sera limitée à Adobe Commerce 2.4.4 et 2.4.5 pendant leurs périodes transitoires de sécurité uniquement publiées, après la fin de la prise en charge étendue de chaque ligne de version.

### Puis-je attendre une version cumulative au lieu d’appliquer des correctifs de sécurité isolés ?

Pour Adobe Commerce 2.4.4 et 2.4.5, les correctifs sont fournis par le biais de correctifs de sécurité isolés plutôt que de versions mensuelles cumulatives de `-pN` pendant la période de transition de sécurité uniquement. Ne supposez pas qu’une version cumulée ultérieure inclut ces correctifs pour l’une ou l’autre des lignes de version. Appliquez tous les correctifs de sécurité isolés applicables ou effectuez la mise à niveau vers une version prise en charge. Adobe Commerce 2.4.6 reçoit les versions `-pN` uniquement pour des raisons de sécurité au cours de sa période de transition.

### L’application de correctifs de sécurité isolés prolonge-t-elle le cycle de vie de ma ligne de version ?

Non. L’application de correctifs ne modifie pas la date de fin publiée. Les mises à jour isolées des correctifs de sécurité s’arrêtent à la fin de la période de transition réservée à la sécurité.

### Cette modification élimine-t-elle les correctifs d’urgence ?

Non. Les correctifs d’urgence sont un type de correctif distinct régi par la [politique de mise à jour d’Adobe Commerce](versioning-policy.md#hotfix). Cette modification concerne la diffusion des mises à jour de sécurité planifiées.

## Ressources connexes

- [Politique relative au cycle de vie d’Adobe Commerce](lifecycle-policy.md)
- [Politique de mise à jour d’Adobe Commerce](versioning-policy.md)
- [Calendrier de publication des correctifs](schedule.md)
- [Outil de version de Commerce](../tools/commerce-version-tool/intro.md)
- [Bulletins et conseils de sécurité Adobe](https://www.adobe.com/trust/security/bulletins-and-advisories.html)
