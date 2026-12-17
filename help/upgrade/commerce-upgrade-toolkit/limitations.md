---
title: Limites et considérations du kit d’outils de mise à niveau de Commerce
description: Découvrez la prise en charge de la plateforme, les exigences en matière de preuves UCT, la gestion des données et les opérations contrôlées par l’homme avant d’utiliser Commerce Upgrade Toolkit.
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
source-git-commit: bf09fae20ab7661a43514c4d1a5d2fff1d1715bb
workflow-type: tm+mt
source-wordcount: '1122'
ht-degree: 0%
---
# Limites et considérations connues

Vérifiez ces limites avant de [installer](installation.md) ou [démarrer une mise à niveau](usage.md). La boîte à outils aide les développeurs. Il ne certifie pas la compatibilité, ne remplace pas la révision humaine ou n’automatise pas le déploiement en production.

## Portée prise en charge

- Le kit de mise à niveau Commerce vous permet de mettre à niveau un projet Adobe Commerce on cloud infrastructure (PaaS) existant d’une version d’Adobe Commerce à une autre. Il ne s’agit pas d’un outil pour le développement d’extensions Adobe Commerce as a Cloud Service (SaaS).
- Le programme d’installation nécessite Node.js version 22 ou ultérieure et une extraction Commerce accessible en écriture. Il s’exécute sous Linux, sous macOS ou sous Windows via le sous-système Windows pour Linux (WSL). L’installation native de Windows n’est pas prise en charge. Vous pouvez exécuter la configuration à partir de votre terminal hôte ou dans le conteneur de développement Linux du projet.
- Sous macOS, la configuration repose sur des chemins `/.vol` (volfs) basés sur des inodes. Si votre projet se trouve sur un réseau ou un volume externe où ces chemins ne sont pas résolus, la configuration s’arrête avec une erreur au lieu d’utiliser une solution de secours non sécurisée. Utilisez un volume local ou le conteneur Linux temporaire de secours décrit dans le [guide de configuration de toolkit](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/setup-guide.md#fallback-temporary-linux-container).
- Le chemin d’accès au projet et ses répertoires parents ne doivent pas contenir de liens symboliques. Sur macOS, les chemins d’accès système tels que `/var`, `/tmp` et `/etc` sont des liens symboliques. Utiliser `cd -P` pour résoudre le chemin réel.
- Les versions de plug-in antérieures à la version 1.0.9 refusent les hôtes macOS.
- La publication de preuves nécessite également des fonctionnalités de système de fichiers prises en charge, notamment les opérations relatives aux répertoires et la synchronisation des répertoires. Les fonctionnalités non prises en charge bloquent le workflow plutôt que d’utiliser une solution de secours non sécurisée.
- La prise en charge de macOS n’a pas fait l’objet d’un examen de sécurité indépendant et sa durabilité de synchronisation des fichiers après une coupure de courant est moindre que sous Linux.
- Utilisez uniquement un environnement local ou de développement sans accès ou informations d’identification de production. N’exécutez pas le programme d’installation en tant que root.

## Preuve de compatibilité

Une évaluation complète nécessite un UCT fonctionnel, des captures réussies requises et une normalisation prise en charge. La phase d&#39;évaluation de `/upgrade-hop` exécute une analyse UCT avec `--ignore-current-version-compatibility-issues` ou une paire d&#39;analyses de base et cible si l&#39;analyse UCT installée ne prend pas en charge cette option. Une recherche de version, une installation, une liste de tâches ou un rapport généré n&#39;est pas une analyse terminée.

Les lignes d’extension tierces et de correctif dépendent d’étapes approuvées séparément. Si vous refusez la résolution du compositeur ou l’arborescence d’essai de correctif, les lignes affectées affichent **Non évalué**. La compatibilité PHP utilise PHPStan pour la version PHP cible ; Magento2 PHPCS est un point de correction, pas le scanner de compatibilité PHP.

Les adaptateurs du normaliseur actuels couvrent les diagnostics `MC-43` de suppression de méthode et `W-083` d’obsolescence de classe documentés. D&#39;autres schémas ou diagnostics nécessitent une vérification humaine et la prise en charge de l&#39;adaptateur par un support. Les enregistrements mis en quarantaine restent des bloqueurs comptabilisés, pas un acte de santé sans tache. Vérifiez les [conseils de sécurité actuels](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/security-migration.md) de la boîte à outils lorsque vous utilisez une autre version de la boîte à outils.

Si l&#39;UCT n&#39;a pas été exécuté, le rapport affiche **UCT : non essayé** au lieu d&#39;un échec. Les rapports incomplets doivent identifier les preuves indisponibles comme **Non évalué**, conserver les nombres indisponibles comme `null` plutôt que zéro, et conserver les bloqueurs de quarantaine connus. Les preuves échouées ou non prises en charge ne marquent pas un saut analysé, terminé ou prêt à être exécuté.

## Approbations et opérations sous contrôle humain

- Examinez l’environnement, l’évaluation, la cible suivante et la portée de l’analyse avant l’analyse. La boîte à outils recommande une cible, mais ne la sélectionne jamais pour vous.
- Valider les modifications exactes séparément avant l’exécution. Ni un rapport ni une approbation de planification antérieure n&#39;autorisent l&#39;application de correctifs. Une demande en langage clair n’est pas une approbation. Les modifications sensibles nécessitent une expression `APPROVE` que vous saisissez vous-même.
- Sauvegardez votre base de données locale et le fichier `app/etc/env.php`, y compris la clé de chiffrement, avant chaque saut.
- Les modifications de base et de fournisseur sont marquées, et non appliquées comme résolution automatique. L’analyse Frontend génère une liste de contrôle de révision plutôt que des modifications de thème automatiques.
- Le déploiement en production, les changements d’infrastructure et les opérations de clés de chiffrement restent sous contrôle humain.
- Terminez et validez un saut approuvé avant d’analyser le suivant. La phase de déploiement de `/upgrade-hop-execute` nécessite des sauts terminés et des éléments différés résolus ou signés.

## Analyse du point de contrôle de sécurité et de la source

- Le point de contrôle de sécurité analyse les modifications de code proposées avec [!DNL Semgrep] règles. Ces règles correspondent aux modèles de code, de sorte qu’elles ne détectent pas les éléments suivants :

  - Données qui circulent entre les fichiers.
  - Contrôles de contrôle d’accès manquants sur les déclarations GraphQL ou SOAP uniquement.
  - `ADMIN_RESOURCE` manquant.

  La boîte à outils ne configure pas l&#39;analyse d&#39;altération [!DNL Psalm], qui suit les entrées non approuvées via votre code. Pour l&#39;utiliser, configurez [!DNL Psalm] vous-même. Voir [Analyse de la sécurité dans Psalm](https://psalm.dev/docs/security_analysis/).

- Le point de contrôle analyse les fichiers proposés, et non le projet environnant. Un scanner, un PHPCS ou un PHPUnit manquant n&#39;est jamais comptabilisé comme transmis.
- Les résultats qui existaient déjà sur des lignes identiques avant une modification s’affichent comme préexistants et ne bloquent pas une modification non liée. Le code nouveau ou modifié est toujours vérifié.
- Les enregistrements d’approbation sont stockés dans le projet. Le point de contrôle rejette les enregistrements incomplets, mais ne peut pas prouver qu’un humain les a saisis. Éloignez l&#39;accès en écriture de l&#39;agent des enregistrements du point de contrôle de sécurité.
- La boîte à outils ne met pas en service de serveur MCP. Il lit et recherche directement des fichiers de projet. Vérifiez vos propres paramètres globaux et IDE MCP, car le kit d&#39;outils ne lit jamais ou ne modifie jamais la configuration du répertoire d&#39;accueil.

## Informations d’identification du développeur dans les environnements Docker

Warden, Markshust et DDEV peuvent monter le compositeur hôte `auth.json` et un agent SSH transféré dans le conteneur PHP. Ce sont des informations d’identification de développement. Le code qui s’exécute dans le conteneur, tel que les plug-ins UCT, PHPCS, PHPUnit et Composer, peut techniquement les atteindre. Le kit d’outils ne lit, ne répertorie ou n’imprime jamais ces montages et utilise des requêtes fixes en lecture seule du compositeur.

Utilisez une instance locale ou de développement et conservez les clés compatibles avec la production en dehors de l’agent SSH qui lui est transféré. Si vous ne pouvez pas accepter ce risque, exécutez les étapes vous-même à l&#39;aide du [runbook de mise à niveau](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/upgrade-runbook.md).

## Gestion des données et rapports

Les rapports sont des fichiers locaux dans le projet Commerce et non un service d’évaluation hébergé. Examinez leur contenu avant de le partager ou de l’ajouter au contrôle de code source. Conservez le code client, les informations d’identification, les données personnelles, les captures brutes et la configuration confidentielle hors des problèmes publics et de la documentation.

Le rapport d’évaluation est fourni uniquement avec HTML. La conversion vers PDF ou DOCX est effectuée par un utilisateur. Le kit d’outils enregistre également un journal d’audit des chemins et des hachages, jamais du code source, dans `.commerce-upgrade/audit-log.jsonl`. Les analyses et les rapports réussis n’établissent pas de préparation en matière de sécurité, de compatibilité ou de production.

La publication de fichiers n’est pas une transaction sur tous les artefacts. Un échec peut se produire après l’écriture de certains fichiers. Inspectez l’espace de travail et suivez les [conseils de récupération](troubleshooting.md#interrupted-updates-or-publication) plutôt que d’utiliser des preuves mixtes ou obsolètes.

## Licences et assistance

La boîte à outils est sous licence [Apache-2.0](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/LICENSE). Sa licence ne couvre pas les services d’IA externes ou d’Adobe Commerce et n’établit pas de conditions de service hébergé ni d’engagements de prise en charge.

Consultez le [référentiel toolkit](https://github.com/adobe/commerce-upgrade-toolkit) pour obtenir des conseils sur le comportement actuel et les versions spécifiques.
