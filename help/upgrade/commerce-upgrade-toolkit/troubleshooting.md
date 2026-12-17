---
title: Résolution des problèmes liés au kit de mise à niveau Commerce
description: Résolvez les problèmes d’installation du kit de mise à niveau Commerce, d’environnement de développement, de capture UCT, de normalisation et de mise à jour interrompue.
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
source-git-commit: 9e9d39d6578dfa0d72f54bbd1d124a283857ddcb
workflow-type: tm+mt
source-wordcount: '1624'
ht-degree: 0%
---
# Dépannage

Résoudre les erreurs signalées avant de redémarrer un workflow. Une configuration, une analyse ou une normalisation ayant échoué ne constitue pas une évaluation réussie et ne doit pas être remplacée par des rapports obsolètes.

## Problèmes d’installation et d’environnement

Les outils installés sur votre ordinateur hôte ne sont pas disponibles dans un conteneur Docker et les outils installés pour un utilisateur ne sont pas disponibles pour un autre. Exécutez chaque vérification dans le même environnement et avec le même utilisateur que celui utilisé pour la configuration :

Si vous avez exécuté le programme d&#39;installation dans un conteneur, exécutez les vérifications dans ce conteneur.

Si vous avez exécuté le programme d&#39;installation sur votre hôte, exécutez les vérifications dans le même terminal hôte, macOS, Linux ou [!DNL Windows Subsystem for Linux] (WSL).

| Symptôme | Récupération |
| --- | --- |
| `aio: command not found` dans Docker | Installez l’interface de ligne de commande Adobe I/O pour l’utilisateur de développement du conteneur et ajoutez `$HOME/.local/bin` à `PATH`. L’installation de l’hôte ne l’installe pas dans le conteneur . |
| L’interface de ligne de commande ou le module externe disparaît après la recréation du conteneur | Conservez la page d’accueil de l’utilisateur ou utilisatrice responsable du développement ou installez les outils dans l’image de développement à l’aide de la configuration prise en charge par l’environnement. Sinon, réinstallez. |
| rapports npm `EACCES` | Utilisez le préfixe d’installation détenu par l’utilisateur décrit dans [installation](installation.md). Demandez au responsable de l’environnement de résoudre un propriétaire de cache ou d’accueil incorrect. N’exécutez pas le programme d’installation en tant que root. |
| Node.js est absent ou antérieur à 22 | Mettez à jour Node.js vers la version 22 ou une version ultérieure dans l’environnement où vous exécutez le programme d’installation. Pour la configuration de l’hôte, mettez à jour Node.js dans votre hôte ou votre shell WSL, puis exécutez `node --version`. Pour la configuration du conteneur, mettez à jour l&#39;image de développement, recréez et saisissez à nouveau le conteneur, puis exécutez `node --version`. Si vous utilisez [!DNL Warden], consultez [Mise à jour de Node.js dans Warden](#update-nodejs-in-warden).<br>Les modifications de l’exécution de l’hôte ne mettent pas à jour le conteneur. |
| La commande Setup n&#39;est pas reconnue | Installez ou mettez à jour `@adobe/commerce-upgrade-toolkit` pour le même utilisateur. Exécutez ensuite `aio commerce upgrade tools-setup --help` pour confirmer que la commande est disponible. Vous n’avez pas besoin d’un plug-in de ligne de commande [!DNL Commerce] distinct. |
| La configuration signale que macOS n’est pas pris en charge | Les versions de plug-in antérieures à la version 1.0.9 ne prennent pas en charge les hôtes macOS. Exécutez `aio plugins:update` pour mettre à jour le plug-in, puis exécutez à nouveau la commande de configuration. |
| `getaddrinfo ENOTFOUND registry.npmjs.org` ou une autre erreur réseau | L’environnement ne peut pas atteindre le registre npm. Si vous configurez dans un conteneur, exécutez plutôt la configuration à partir de votre terminal hôte. |
| le téléchargement npm renvoie `403` ou `404` | Vérifiez la disponibilité du registre et du package. Si l’accès à votre package configuré nécessite une authentification, utilisez les autorisations npm appropriées. Ne validez jamais les informations d’identification. |
| Le programme d&#39;installation signale que le chemin du projet ne peut pas être utilisé pour les écritures de fichier protégées | Le chemin d’accès ou un répertoire parent contient un lien symbolique, ou le système de fichiers ne prend pas en charge les écritures protégées. Utilisez le chemin réel (par exemple, `cd -P /path/to/project`), déplacez le projet vers un volume local ou utilisez le [conteneur Linux temporaire de secours](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/setup-guide.md#fallback-temporary-linux-container) de la boîte à outils. L’installation native de Windows n’est pas prise en charge. Utilisez WSL. |
| `node`, `php` ou un analyseur est signalé comme indisponible, par exemple `scanner-unavailable` ou `php-tokenizer-unavailable` | L&#39;outil n&#39;est pas sur le `PATH` du shell qui exécute les assistants de toolkit. Les outils installés avec Homebrew se trouvent dans `/opt/homebrew/bin` (Apple Silicon) ou `/usr/local/bin` pour les Mac Intel. Ajoutez le répertoire à `PATH` et réexécutez. La boîte à outils signale les `PATH` recherchées, mais n&#39;exécute jamais une copie qu&#39;elle trouve ailleurs. |
| `composer.json` ou `bin/magento` est manquant | Modifiez la racine du projet Commerce. Pour la configuration de l’hôte, utilisez le chemin du projet sur l’hôte. Pour la configuration des conteneurs, utilisez le chemin d’accès où le projet est monté dans le conteneur de développement. |
| Les workflows installés ne sont pas visibles pour l’agent. | Vérifiez que le montage de liaison ou la synchronisation bidirectionnelle expose la même extraction. Patientez pendant la synchronisation, puis redémarrez ou rechargez la session de l’agent. |

## Mise à jour de Node.js dans Warden

Pour mettre à jour Node.js dans un environnement [!DNL Warden], procédez comme suit :

1. Définissez `NODE_VERSION=22` dans le fichier du projet `.env`.
1. Exécuter `warden env up -d`.
1. Exécutez `warden shell` pour entrer à nouveau dans le conteneur.
1. Exécutez `node --version` pour confirmer la version.

Pour plus d&#39;informations, consultez le [guide de configuration de toolkit](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/setup-guide.md#nodejs-and-user-permissions). Pour les autres images, suivez les instructions de personnalisation des images de l’environnement de développement.

## Mise à niveau de l’outil de compatibilité et des preuves de compatibilité

Distinguer un exécutable de l’outil de compatibilité de mise à niveau (UCT) manquant d’une analyse ayant échoué ou d’un format de rapport non pris en charge. Celles-ci nécessitent différentes actions de récupération.

| Symptôme | Récupération |
| --- | --- |
| UCT manquant | Le kit d’outils de mise à niveau de Commerce vérifie d’abord les exécutables autonomes enregistrés auprès de Magento et Composer, puis les examine. Le programme d&#39;installation de Toolkit n&#39;installe pas l&#39;UCT, mais l&#39;agent peut installer une copie autonome dans `var/commerce-upgrade/uct-standalone` après que vous avez approuvé les commandes exactes. Les modifications apportées au compositeur du projet restent gérées par l’homme. |
| La capture UCT est vide ou le chemin de capture a changé | Le répertoire du projet peut ne pas être partagé entre l&#39;hôte et le conteneur. N’essayez pas de réaliser la même capture. Validez l&#39;exécuteur isolé. Utilisez `--from-container <php container>` uniquement si son image a un PHP et un Node.js compatibles et commence sous les restrictions du runner. Sinon, utilisez une image d’exécution dédiée. |
| Image du runner UCT introuvable | Le coureur n&#39;extrait jamais d&#39;images. Utilisez `--image <local image>` pour sélectionner une image compatible déjà disponible ou créez l’image d’exécution dédiée en suivant les instructions `uct-install`. |
| Le rapport UCT est déclaré inutilisable, non valide ou périmé | Dans le chat de l’agent, exécutez `/upgrade-hop --phase=assess --rescan` pour une évaluation ou `/upgrade-hop --phase=analyze --rescan` pour un rapport de pré-saut. Un rapport ne compte que s’il est bien formé et correspond aux preuves actuelles. |
| L&#39;UCT indique **Aucune tentative** | Aucune sonde UCT exécutée. Validez l&#39;étape d&#39;installation ou de capture de l&#39;UCT ou choisissez l&#39;option **continuer incomplet**. |
| La version du métapaquet cloud est différente de la version du produit installée | Ceci est informatif (`versionDivergence`), pas un bloqueur. Le kit d&#39;outils lit la version installée à partir du fichier verrouillé. |
| Échec de la sonde UCT ou de l&#39;analyse | Résolvez les erreurs PHP, d&#39;environnement, d&#39;accès ou de configuration signalées. Réexécutez les commandes approuvées et vérifiez que la capture de la version prévue a réussi. |
| Une analyse réussit mais la normalisation rejette le schéma ou le diagnostic | Conservez la capture comme preuve d’audit uniquement. Des appareils sanitaires et un support d&#39;adaptateur sont requis. La réinstallation de l&#39;UCT n&#39;est pas la solution. |
| Les résultats sont mis en quarantaine | Gardez-les visibles en tant que bloqueurs d’examen humain. Ne pas traiter la quarantaine comme une analyse propre ou effacer son nombre. |
| Le PHP ou l&#39;UCT est indiqué comme non évalué | Examinez la raison indiquée et le suivi exécuté par des humains. Les rapports explicitement incomplets n&#39;autorisent pas la correction. |
| Les données de référence ou les cibles de l’évaluation sont absentes | Résolvez le problème de capture, puis exécutez `/upgrade-hop --phase=assess --rescan` dans le chat de l&#39;agent. Les captures requises et la normalisation prise en charge sont nécessaires pour être complètes. |
| Affichage des lignes tierces ou de correctif **Non évalué** | Vérifiez le motif et le suivi de la ligne affectée. Exécutez `/upgrade-hop --phase=assess` dans le chat de l&#39;agent et approuvez l&#39;étape manquante, ou suivez l&#39;action exécutée par l&#39;utilisateur. |

Choisissez **installation ou réparation manuelle**, **continuer incomplet** ou **arrêter** lorsque les preuves requises ne sont pas disponibles. Après une réparation exécutée par un humain, l’agent sonde à nouveau le fichier exécutable. La confirmation qu’un outil a été installé ne prouve pas qu’une analyse a réussi.

## Barrière de sécurité et validations

| Symptôme | Récupération |
| --- | --- |
| Le point de contrôle signale `review-missing` | Exécutez `review_change_plan.py review` pour le plan exact en premier. Toute modification apportée au plan ou à la politique de rédaction nécessite un nouvel examen. |
| Un résultat est marqué comme préexistant (`baseline`) et ne se bloque pas | Le résultat existait sur des lignes identiques avant la modification. Corrigez-le dans sa propre modification révisée. Le code nouveau ou modifié et les résultats critiques sont toujours bloqués. |
| PHPCS ou PHPUnit sont signalés comme non installés | Un outil manquant n’est jamais comptabilisé comme transmis. Validez une installation de dépendance de développement ou enregistrez `not-applicable: tool not installed` avec un motif. |
| Une modification sensible est bloquée en attente d’approbation | Exécutez la commande de validation affichée dans l’invite de votre propre terminal et saisissez l’expression complète, telle que `APPROVE 3fa9c0b17d2e`. La saisie uniquement de `APPROVE` est rejetée. Exécutez `/upgrade-help approvals` pour les étapes. |
| `state-validate` signale une référence de sauvegarde dans le projet | Enregistrez la sauvegarde en tant que chemin d’accès absolu en dehors du référentiel ou en tant qu’URI, ID `vault:` ou ID `ticket:`. N’incluez pas d’informations d’identification. |
| Un correctif dans `m2-hotfixes/` doit être supprimé | Aucun rôle d’agent ne peut modifier ce répertoire. Exécutez les commandes répertoriées vous-même. |
| Vous ne savez pas quelle commande exécuter ensuite | Exécuter `/upgrade-help`. Il est en lecture seule et affiche la phase actuelle et la commande suivante exacte. |

## Échec de la recherche de documentation

Si une récupération de documentation officielle renvoie le HTTP `404`, la boîte à outils enregistre `http-not-found`. Ceci est différent des erreurs d&#39;accès `401` ou `403`. Un mauvais chemin `404` n’est traité comme tel qu’après vérification d’une page de remplacement liée. Un écart de récupération de documentation ne bloque pas le travail UCT approuvé indépendamment.

Si une récupération de documentation officielle renvoie le HTTP `403`, le secours de curl contrôlé vérifie le protocole TLS et redirige. S’il échoue également, utilisez le navigateur révisé installé ou la version de secours du document manuel. Ne désactivez pas la vérification TLS et ne traitez pas une récupération infructueuse comme une preuve vérifiée.

## L’évaluation ou la planification est bloquée par des entrées ou des approbations manquantes

Demandez une [feuille de route provisoire](usage.md#planning-without-live-discovery) et fournissez les détails connus et non secrets de la version et de l’édition. Laissez les valeurs incertaines inconnues au lieu de les deviner. La réponse identifie les actions bloquées et les preuves ou approbations requises sans exécuter de commandes de projet ni effectuer d’écritures non autorisées.

Avant d’effectuer des analyses ou des découvertes en direct, confirmez l’environnement local ou de développement exact, consultez l’avis d’exécution de routine et répondez à toute demande d’approbation distincte. Ne retirez pas les consignes de sécurité et n&#39;accordez pas l&#39;accès à une enveloppe pour contourner un bloqueur. Si la preuve requise de l’ECU n’est pas disponible, choisir explicitement de poursuivre ou non une évaluation incomplète. Ce choix n’autorise pas l’exécution.

## Mise à jour ou publication interrompues

Une erreur après publication ne signifie pas qu’aucun fichier n’a été modifié. Arrêtez les sessions de configuration et d&#39;agent affectées. Inspectez l’espace de travail révisé avant de réessayer. N’annulez pas automatiquement les modifications de l’utilisateur, ne recréez pas les marqueurs manquants ou n’utilisez pas des rapports variés ou obsolètes.

Pour les installations conservées et le nettoyage interrompu de l’héritage, suivez les [conseils de réparation d’installation existante](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/security-migration.md#repair-an-existing-installation-before-resuming-upgrades) de la boîte à outils. Le rétablissement nécessite l&#39;examen exact du projet, de l&#39;environnement et des effets. Ne supprimez pas un verrou uniquement parce qu’il est ancien ou qu’il contient un identifiant de processus inconnu.

## Obtenir de l’aide

Signalez les problèmes de boîte à outils non sensibles et reproductibles dans le [référentiel de boîte à outils](https://github.com/adobe/commerce-upgrade-toolkit/issues). Incluez la version du kit d’outils, l’agent de codage, le système d’exploitation dans le shell de développement, les versions d’exécution et une description assainie de l’étape en échec.

Ne joignez pas de source client, de captures brutes, de secrets ou de configuration confidentielle. Utilisez [le canal de création de rapports de sécurité d’Adobe](https://helpx.adobe.com/fr/security/alertus.html) pour détecter les vulnérabilités suspectées.
