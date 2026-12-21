---
title: Politique relative au cycle de vie des logiciels
description: Découvrez la prise en charge standard d’Adobe Commerce, la prise en charge étendue et la période de transition de sécurité uniquement, avec des dates de fin de prise en charge pour chaque ligne de version.
exl-id: 9ee4ecc8-d893-412a-a605-5a8606a1b9a9
nudge: true
last-update: 2026-12-15
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: d22c483644bb746412e7b05d2589dee4d48f2ce9
workflow-type: tm+mt
source-wordcount: '1589'
ht-degree: 0%
---

# Politique relative au cycle de vie d’Adobe Commerce

Afin de rationaliser la politique de cycle de vie d’Adobe Commerce et de répondre aux besoins critiques des clients, Adobe propose une période de prise en charge standard de trois ans à compter de la date de disponibilité générale (DG) pour chaque version. Elle publie également les correctifs de qualité au cours de cette période. Pour les dates et les détails sur la fin de la prise en charge logicielle pour chaque version, consultez le tableau [Dates de fin de prise en charge](#end-of-support-dates).

Adobe ne fournit pas de correctifs de sécurité et de qualité pour les services tiers et les dépendances logicielles (telles que PHP et MySQL) qui peuvent arriver en fin de vie lorsque les clients sont dans la période de prise en charge de trois ans ou prolongée d’Adobe Commerce. Consultez la [configuration requise](../installation/system-requirements.md) pour obtenir une liste complète des technologies tierces testées et prises en charge.

## Prise en charge standard

Période d’assistance standard de trois ans à compter de la date de disponibilité générale (GA). La prise en charge standard inclut des correctifs de qualité, des correctifs de sécurité et une prise en charge complète d’Adobe Commerce sur appel.

- **Correctifs de qualité** - Les clients peuvent accéder aux correctifs de qualité en contactant [l’assistance Adobe Commerce](https://experienceleague.adobe.com/fr/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide) ou par le biais du libre-service [[!DNL Quality Patches Tool]](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr).

- **Correctifs de sécurité** - Adobe fournit des correctifs de sécurité par le biais de [correctifs de sécurité](versioning-policy.md#security-patch-release) cumulés pour la période de prise en charge de trois ans. Pour les vulnérabilités critiques ayant un score CVSS (Common Vulnerability Scoring System) élevé, Adobe propose également [des correctifs de sécurité critiques isolés](versioning-policy.md#isolated-critical-security-fix) en option.

- **Correctifs** - Pour les problèmes de sécurité critiques, tels que les vulnérabilités de type « jour zéro », Adobe fournit [correctifs](https://support.magento.com/hc/en-us/sections/360003869892-Known-issues-patches-attached-) à tous les clients disposant d’une version prise en charge, même s’ils ne disposent pas du dernier correctif ou de la dernière version du correctif de sécurité. Notez qu’un correctif n’est pas exhaustif et ne résout pas tous les problèmes de sécurité qui seraient résolus par une mise à niveau vers la version la plus récente.

## Prise en charge étendue

- Adobe incite les clients à effectuer la mise à niveau dès que possible. Toutefois, pour offrir une plus grande flexibilité afin de s’aligner sur les plans de mise à niveau et les besoins de l’entreprise, Adobe offre une année de prise en charge supplémentaire sans frais supplémentaires pour les clients Adobe Commerce dans les versions 2.4.6 et 2.4.7. L’extension de prise en charge comprend des correctifs de qualité et de sécurité pour l’application principale. Adobe ne fournit pas de correctifs de sécurité et de qualité pour les services tiers et les dépendances logicielles au cours de cette période. La prise en charge étendue des versions 2.4.4 et 2.4.5 d’Adobe Commerce prend fin en avril et août 2026 comme prévu.

>[!NOTE]
>
>Adobe introduit une politique de mise à niveau de version forcée pour Adobe Commerce on Cloud afin d’aider chaque client à rester sur une plateforme sécurisée et prise en charge. À compter du **1er juin 2027**, Adobe ne gérera plus les environnements cloud exécutant des versions de Commerce non prises en charge et sera forcé de prendre les mesures appropriées pour garantir la sécurité de la plateforme Adobe Commerce et de ses clients. Cela comprend la suspension du trafic vers les infrastructures touchées. Par conséquent, votre storefront d’e-commerce se déconnectera. Si vous exécutez sur Cloud, vous devez passer à une version d’Adobe Commerce prise en charge ou migrer vers [!DNL Adobe Commerce as a Cloud Service] avant la date [&#x200B; publiée de fin de prise en charge étendue](lifecycle-policy.md#end-of-support-dates) pour votre ligne de version. Si vous utilisez les versions 2.4.4 à 2.4.9, consultez l’[Avis de sécurité et de conformité](security-enforcement-policy.md) pour connaître les actions et les délais spécifiques qui s’appliquent à votre environnement.

## Période transitoire réservée à la sécurité

Une période transitoire unique et limitée dans le temps disponible uniquement pour les versions 2.4.4, 2.4.5 dont la prise en charge étendue a pris fin en 2025 ou 2026, et 2.4.6 dont la prise en charge étendue se termine le 31 août 2027. La période de transition de sécurité uniquement fournit des correctifs de sécurité isolés limités uniquement (aucun correctif de qualité) pour les versions 2.4.4 et 2.4.5, et des correctifs de sécurité uniquement -p pour la version 2.4.6.

Pour Adobe Commerce 2.4.6, cette période s’étend du 1er septembre 2027 au 31 mai 2028. Adobe continue à publier des correctifs `-p` de sécurité uniquement, tels que `2.4.6-p24`, `2.4.6-p25` et `2.4.6-p26`, sans nouveaux correctifs de qualité. La prise en charge d’Adobe Commerce ne fournit pas de correctifs pour les bugs fonctionnels signalés pendant cette période.
Au cours de cette période :

- Adobe publie des correctifs de sécurité isolés pour les versions 2.4.4 et 2.4.5, et des correctifs de sécurité uniquement `-p` pour la version 2.4.6.
- Adobe ne fournit pas de correctifs de qualité, de correctifs [!DNL Quality Patches Tool] ni d’assistance technique via la prise en charge d’Adobe Commerce.
- Adobe ne fournit pas de correctifs de sécurité pour les services tiers et les dépendances logicielles au cours de cette période.
- La conformité PCI n&#39;est pas garantie. Voir [Fin de vie de PHP et conformité PCI](#php-end-of-life-and-pci-compliance).
- Les correctifs de sécurité isolés sont disponibles uniquement pour les clients Adobe Commerce, et non pour Magento Open Source.

>[!IMPORTANT]
>
>La période transitoire réservée à la sécurité est une exception ponctuelle. Il ne sera pas prolongé au-delà des dates publiées. Traitez la période de sécurité uniquement comme une période de migration et non comme un niveau d’assistance à long terme. Contactez votre équipe de compte si vous souhaitez obtenir de l’aide pour créer un plan de migration.

## Dates de fin de prise en charge

Le tableau suivant présente le cycle de vie complet de chaque version d’Adobe Commerce, y compris les nouvelles dates d’application de la mise à niveau des versions d’Adobe Commerce dans les environnements cloud.

{{$include /help/_includes/templated/release/end-of-support-dates.md}}

## Chronologie de la prise en charge

La chronologie de prise en charge mappe les périodes de prise en charge trimestre par trimestre pour chaque ligne de version d’Adobe Commerce. Utilisez les tableaux fournis précédemment dans cette rubrique pour connaître les dates de fin exactes.

Pour Adobe Commerce 2.4.6, le 3e trimestre 2027 comprend une prise en charge étendue jusqu’au 31 août et le début de la période transitoire réservée à la sécurité le 1er septembre. Les correctifs `-p` de sécurité uniquement se poursuivent jusqu’au 31 mai 2028, sans nouveaux correctifs de qualité.

<table style="table-layout:auto">
<thead>
  <tr>
    <th colspan="1"></th>
    <th colspan="4">2022</th>
    <th colspan="4">2023</th>
    <th colspan="4">2024</th>
    <th colspan="4">2025</th>
    <th colspan="4">2026</th>
    <th colspan="4">2027</th>
    <th colspan="4">2028</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Commerce</td>
    <td>T1</td>
    <td>T2</td>
    <td>T3</td>
    <td>T4</td>
    <td>T1</td>
    <td>T2</td>
    <td>T3</td>
    <td>T4</td>
    <td>T1</td>
    <td>T2</td>
    <td>T3</td>
    <td>T4</td>
    <td>T1</td>
    <td>T2</td>
    <td>T3</td>
    <td>T4</td>
    <td>T1</td>
    <td>T2</td>
    <td>T3</td>
    <td>T4</td>
    <td>T1</td>
    <td>T2</td>
    <td>T3</td>
    <td>T4</td>
    <td>T1</td>
    <td>T2</td>
    <td>T3</td>
    <td>T4</td>
  </tr>
  <tr>
    <td>2.4.4</td>
    <td></td>
    <td colspan="13" style="background-color:#67ac68;"></td>
    <td colspan="4" style="background-color:#ffd700;"></td>
    <td colspan="5" style="background-color:#FFBF00"></td>
    <td colspan="10"></td>
  </tr>
  <tr>
    <td>2.4.5</td>
    <td colspan="2"></td>
    <td colspan="13" style="background-color:#67ac68;"></td>
    <td colspan="4" style="background-color:#ffd700;"></td>
    <td colspan="4" style="background-color:#FFBF00"></td>
    <td colspan="9"></td>
  </tr>
  <tr>
    <td>2.4.6</td>
    <td colspan="4"></td>
    <td colspan="15" style="background-color:#67ac68;"></td>
    <td colspan="3" style="background-color:#ffd700;"></td>
    <td style="background-color:#ffd700;">Prise en charge étendue jusqu’au 31 août ; sécurité uniquement à partir du 1er septembre.</td>
    <td colspan="3" style="background-color:#FFBF00;">Correctifs de sécurité uniquement -p jusqu’au 31 mai 2028 ; aucun nouveau correctif de qualité</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>2.4.7</td>
    <td colspan="9"></td>
    <td colspan="13" style="background-color:#67ac68;"></td>
    <td colspan="4" style="background-color:#ffd700;"></td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>2.4.8</td>
    <td colspan="13"></td>
    <td colspan="13" style="background-color:#67ac68;"></td>
    <td colspan="2"></td>
  </tr>
</tbody>
</table>

**Clé**

<table style="table-layout:auto">
 <tbody>
  <tr>
   <td style="background-color:#67ac68;"></td>
   <td>Prise en charge standard</td>
  </tr>
  <tr>
   <td style="background-color:#ffd700;"></td>
   <td>Prise en charge étendue</td>
  </tr>
    <tr>
   <td style="background-color:#FFBF00;"> </td>
   <td>Correctifs de sécurité étendus</td>
  </tr>
 </tbody>
</table>

## Dépendances de la plateforme

La conservation d’une version de Commerce prise en charge nécessite également des dépendances de plateforme prises en charge. Adobe ne fournit pas de correctifs de sécurité et de qualité pour les services tiers et les dépendances logicielles, telles que MariaDB, OpenSearch, Redis, Valkey, RabbitMQ, etc., qui peuvent atteindre la fin de vie pendant que vous bénéficiez de la période de prise en charge de trois ans ou prolongée d’Adobe Commerce. Voir [Modèle opérationnel et de sécurité de responsabilité partagée](../security-and-compliance/shared-responsibility.md) pour plus de détails.

Il vous incombe de gérer toutes les dépendances tierces et tous les services Platform sur les versions qui sont activement prises en charge. Consultez [Configuration requise](../installation/system-requirements.md) pour obtenir la liste complète des technologies tierces testées et prises en charge.

>[!IMPORTANT]
>
>L’exécution de versions de dépendance non prises en charge peut entraîner une vulnérabilité de sécurité sur votre instance cloud qu’Adobe ne peut pas résoudre. Dans ce cas, Adobe sera forcée de prendre les mesures appropriées pour assurer la sécurité de la plateforme Adobe Commerce et de ses clients. Cela comprend la suspension du trafic vers les infrastructures touchées. Par conséquent, votre storefront d’e-commerce se déconnectera.
>
>Si un environnement reste non conforme à la suite de la suspension du trafic, Adobe peut mettre fin aux services cloud et lancer le processus de désaffectation. À la suite de la mise hors service, toutes les données et ressources de l’environnement d’e-commerce hébergé, y compris toutes les instances, tous les environnements et toutes les branches, seront définitivement supprimées et ne pourront pas être restaurées. Consultez les [actions et délais requis pour sécuriser les environnements Commerce](security-enforcement-policy.md) pour connaître la planification de ces mises à niveau et la prise en charge disponible tout au long du processus.

## Fin de vie de PHP et conformité PCI

Vous êtes responsable de la surveillance de l&#39;état de prise en charge des versions PHP utilisées dans vos environnements.

Les versions PHP suivantes utilisées par les anciennes lignes de versions de Commerce ont atteint ou atteindront leur fin de vie, ce qui a des implications directes sur la conformité PCI.

| Version PHP | Date de fin de vie | Versions de Commerce affectées | Impact sur la conformité PCI |
| ------------- | ------------------ | ---------------------------- | ------------------------ |
| PHP 8.1 | 31 Décembre 2025 | 2.4.4, 2.4.5 et 2.4.6 (où PHP 8.1 est utilisé) | Conformité PCI en danger : l&#39;exécution de PHP 8.1 au-delà de sa date de fin de vie signifie que les vulnérabilités de sécurité de PHP peuvent ne pas recevoir de correctifs, ce qui met la conformité PCI en danger. Évaluez le statut de conformité et hiérarchisez les mises à niveau. |
| PHP 8.2 | 31 Décembre 2026 | 2.4.6 (où PHP 8.2 est utilisé) | Conformité PCI menacée à partir de la fin de 2026 : planifiez la mise à niveau ou la migration avant la fin de 2026 pour maintenir la conformité PCI. |

{style="table-layout:auto"}

>[!IMPORTANT]
>
>**Avis de conformité PCI :** La conformité PCI est la responsabilité du commerçant d&#39;évaluer. Adobe recommande vivement aux commerçants des versions concernées de consulter leur évaluateur de sécurité qualifié et de passer en priorité à une version Commerce prise en charge et à une version PHP prise en charge dès que possible. Pour les délais de prise en charge de PHP, voir [Versions prises en charge par PHP](https://www.php.net/supported-versions.php) et [Fin de vie de PHP](https://www.php.net/eol.php).

## Options de mise à niveau et de migration

Si vous utilisez une version dont les dates de fin de prise en charge sont approchées ou dépassées, prenez des mesures dès maintenant. Si vous conservez une version non prise en charge, votre boutique risque de présenter des vulnérabilités en matière de sécurité, des problèmes de conformité et une perte de prise en charge. Adobe fournit les chemins d’accès suivants pour migrer vers une version prise en charge.

### Chemin recommandé : migrer vers Adobe Commerce as a Cloud Service

[!DNL Adobe Commerce as a Cloud Service] Adobe la plateforme commerciale hébergée de nouvelle génération d’et la destination à long terme recommandée par Adobe pour tous les clients Adobe Commerce on Cloud.

- Adobe gère automatiquement l’ensemble de l’infrastructure, des correctifs et des mises à niveau.
- Vous disposez toujours d’une infrastructure compatible et prise en charge. La situation de fin de vie ne se reproduit pas.
- Vous avez accès aux dernières fonctionnalités d’Adobe : marchandisage optimisé par l’IA, architecture de storefront composable et intégrations natives d’Adobe Experience Cloud.
- Vous éliminez les cycles de mise à niveau récurrents.

Contactez l’équipe de votre compte Adobe pour commencer une évaluation de la migration. Voir [Adobe Commerce as a Cloud Service](https://experienceleague.adobe.com/fr/docs/commerce/cloud-service/overview) pour la présentation du produit.

### Chemin alternatif : effectuer une mise à niveau vers une version prise en charge d’Adobe Commerce on cloud ou on-premise

Si vous ne pouvez pas migrer vers [!DNL Adobe Commerce as a Cloud Service] immédiatement, vous pouvez effectuer une mise à niveau vers la dernière version d’Adobe Commerce on Cloud actuellement prise en charge. Vous passez ainsi à une pile d’infrastructure moderne entièrement prise en charge, tout en préservant votre modèle de déploiement Commerce on Cloud existant.

Notez que ce chemin d’accès n’élimine pas les futures obligations de mise à niveau. Les clients disposant d’Adobe Commerce sur des déploiements cloud doivent continuer la mise à niveau lorsque les lignes de version atteignent leurs dates d’application de mise à niveau.

<!-- Last updated from includes: 2026-09-17 14:58:18 -->
