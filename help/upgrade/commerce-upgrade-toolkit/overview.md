---
title: Présentation de Commerce Upgrade Toolkit
description: Découvrez comment Commerce Upgrade Toolkit aide les développeurs à planifier, évaluer et exécuter des mises à niveau d’Adobe Commerce approuvées avec GitHub Copilot ou Claude Code.
feature: Upgrade
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: ee6180bc29be3220f876ce72a1007833e2fa816f
workflow-type: tm+mt
source-wordcount: '951'
ht-degree: 0%
---
# Commerce Upgrade Toolkit

>[!NOTE]
>
>Le kit de mise à niveau Commerce est actuellement disponible en version bêta. Les fonctionnalités, commandes et comportements peuvent changer avant la disponibilité générale.

Le kit de mise à niveau Commerce fournit des workflows guidés par l’IA et approuvés par le développeur pour la mise à niveau d’Adobe Commerce sur les infrastructures cloud (PaaS). Utilisez le pilote GitHub ou le code Claude pour évaluer la compatibilité, planifier les étapes de mise à niveau, examiner les modifications proposées et préparer un runbook de déploiement.

Le kit de mise à niveau Commerce utilise l’[outil de compatibilité de mise à niveau](../upgrade-compatibility-tool/overview.md) (UCT) pour évaluer votre projet, puis vous guide tout au long de la planification et de l’application de la mise à niveau.

Le kit d’outils fonctionne avec une extraction Commerce locale ou de développement existante. Il prend en charge les mises à niveau de version, et non le développement d’extensions pour Adobe Commerce as a Cloud Service (SaaS).

>[!NOTE]
>
>Avant de commencer une mise à niveau, sauvegardez votre base de données locale et le fichier `app/etc/env.php`. Utilisez le kit d’outils dans un environnement local ou de développement sans accès de production ni informations d’identification. Les plans, rapports et analyses réussis générés par l’IA ne prouvent pas que vous êtes prêt pour la compatibilité ou la production. Examinez et approuvez l’environnement, le plan de mise à niveau et les modifications exactes avant exécution.

## À qui s&#39;adresse ce guide ?

Ce guide est destiné aux développeurs et aux intégrateurs qui gèrent Adobe Commerce sur une infrastructure cloud et qui connaissent Composer, les outils de ligne de commande Commerce et l’environnement de développement de leur projet.

## Ce que fournit la boîte à outils

| Fonctionnalité | Description |
| --- | --- |
| Évaluation de la compatibilité | La première phase de `/upgrade-hop`. Produit une évaluation HTML en lecture seule du cœur, des services, de PHP, des extensions tierces et de la compatibilité des correctifs, avec des évaluations de complexité élevées, Medium ou petites. |
| Planification de la mise à niveau | Transforme l’évaluation en une liste de tâches ordonnée tenant compte des dépendances et en une feuille de route de mise à niveau. La planification n&#39;autorise rien. |
| Analyse de sauts | Collecte les résultats de l’outil de compatibilité de mise à niveau (UCT) pour la cible, les classe et génère un rapport préliminaire avec les risques et les bloqueurs. |
| Exécution validée | Applique les modifications approuvées séparément une tâche à la fois avec `/upgrade-hop-execute`, valide les modifications et enregistre les résultats. |
| Préparation du déploiement | Phase finale de `/upgrade-hop-execute`. Vérifie le niveau de préparation et génère un runbook de déploiement à commande humaine. La boîte à outils ne se déploie pas. |
| Statut et aide | `/upgrade-help` indique où en est votre mise à niveau, la commande suivante exacte et répond aux questions pratiques. Il est en lecture seule. |
| Mises à niveau des exigences de service | `/upgrade-hop --require mariadb=10.6` trouve la version la plus basse qui répond à une exigence de service. |
| Porte de sécurité | Analyse les modifications de code générées par l’IA avant leur application et requiert une approbation humaine typée pour les modifications sensibles. |

## Lien entre la boîte à outils et l’UCT

L’[outil de compatibilité de mise à niveau](../upgrade-compatibility-tool/overview.md) (UCT) analyse les modules installés et le code principal par rapport à une version Commerce cible. Le kit de mise à niveau de Commerce utilise des preuves UCT dans le cadre d’un workflow d’évaluation, d’analyse et de validation plus large. Il ne remplace pas l’UCT.

Le programme d&#39;installation de Toolkit n&#39;installe pas l&#39;UCT. Si l&#39;UCT est manquant lors de l&#39;exécution de l&#39;évaluation, l&#39;agent peut installer une copie autonome dans le répertoire `var/commerce-upgrade/uct-standalone` du projet, mais seulement après avoir approuvé les commandes exactes.

Une évaluation complète de la compatibilité nécessite un exécutable UCT fonctionnel, les analyses requises réussies et la normalisation prise en charge des résultats capturés. La liste des tâches produite par la phase de planification n’est pas une évaluation de compatibilité. Voir [limites connues](limitations.md#compatibility-evidence).

## Termes clés {#key-terms}

| Terme | Définition |
|---|---|
| Sauter | Une mise à niveau de votre version [!DNL Commerce] actuelle vers la version suivante appliquée par le kit d&#39;outils. L’étape comprend l’évaluation, la planification, l’analyse, l’approbation, l’exécution et la validation. |
| Version intermédiaire | Une version entre votre version actuelle et votre version cible. Si une mise à niveau directe n’est pas possible, vous pouvez confirmer une version intermédiaire ; le kit d’outils effectue d’abord un saut pour elle. |
| Résultats de l’analyse | Sortie de l’[outil de compatibilité de mise à niveau](../upgrade-compatibility-tool/overview.md) (UCT) que le kit d’outils lit pour évaluer votre projet. |
| Quarantaine du résultat | Analyse indiquant que la boîte à outils est mise de côté, car elle ne peut pas la classer automatiquement. Vous devez le consulter avant de continuer. |
| Morceau | Groupe de tâches associées que le kit d’outils valide ensemble. Utilisez `--chunk=N` pour reprendre à un bloc spécifique. |
| Élément différé | Tâche que vous remettez à une date ultérieure ou à une date ultérieure après le déploiement. Résolvez ou approuvez tous les éléments différés avant le déploiement. |
| Runbook de déploiement | Guide détaillé que votre équipe suit pour déployer le projet mis à niveau. Le kit d’outils crée le runbook mais ne déploie pas votre projet. |

## Prise en main

1. Vérifiez les conditions préalables et [installez la boîte à outils](installation.md) à partir de votre terminal hôte (macOS, Linux ou WSL) ou dans votre conteneur de développement Linux.
1. Ouvrez la même extraction Commerce dans le Copilote GitHub ou le Code Claude.
1. Exécutez `/upgrade-hop` dans le chat de l&#39;agent. La première exécution commence par une évaluation de la compatibilité en lecture seule. Exécutez-le à nouveau pour chaque phase suivante : Planifier, puis Analyser.
1. Consultez les résultats avant d’exécuter `/upgrade-hop-execute` pour appliquer les modifications approuvées.

Voir [workflow d’utilisation et de mise à niveau](usage.md) pour obtenir des commandes, des exemples, des invites en langage naturel et un diagramme de workflow.

Si la découverte en direct n’est pas encore approuvée ou disponible, `/upgrade-hop` peut fournir une feuille de route provisoire dans le chat à partir d’entrées connues et non secrètes. Il n’exécute pas de commandes de projet ni n’écrit l’état du projet sans les approbations requises. Une feuille de route provisoire n’est pas l’autorisation d’exécuter une mise à niveau. Voir [planification sans découverte dynamique](usage.md#planning-without-live-discovery).

## Guides de cette section

| Guide | Description |
| --- | --- |
| [Installation et configuration](installation.md) | Exigences en matière d’environnement de développement, installation de l’interface en ligne de commande, configuration de l’agent, vérification et mises à jour. |
| [Workflow d’utilisation et de mise à niveau](usage.md) | Évaluation, planification, analyse du bond, exécution approuvée, invites en langage naturel, approbations, rapports et préparation du déploiement. |
| [Dépannage](troubleshooting.md) | Installation, environnement, preuves UCT et récupération après interruption de la mise à jour. |
| [Limites et considérations connues](limitations.md) | Limites de la plateforme, évaluations incomplètes, approbations, gestion des données et opérations contrôlées par l’homme. |

## Ressources et commentaires

- [Référentiel Commerce Upgrade Toolkit](https://github.com/adobe/commerce-upgrade-toolkit)
- [Présentation du processus de mise à niveau de Commerce](../overview.md)
- [Mettre à niveau le runbook](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/upgrade-runbook.md)
- [Guide de configuration du kit d’outils](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/setup-guide.md)
- [Signaler un problème de boîte à outils](https://github.com/adobe/commerce-upgrade-toolkit/issues)

N’incluez pas de code client, d’informations d’identification, de données personnelles ou de documents confidentiels dans des événements publics. Signalez les vulnérabilités suspectées via [le canal de création de rapports de sécurité Adobe](https://helpx.adobe.com/fr/security/alertus.html).
