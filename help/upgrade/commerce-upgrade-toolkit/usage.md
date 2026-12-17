---
title: Utilisation de Commerce Upgrade Toolkit
description: Évaluez la compatibilité, planifiez et analysez les sauts de mise à niveau, exécutez les modifications approuvées et préparez un runbook de déploiement avec le Commerce Upgrade Toolkit.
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
source-git-commit: 2acc001f3a65ff45dc083b284e7089ee47344533
workflow-type: tm+mt
source-wordcount: '2134'
ht-degree: 0%
---
# Workflow d’utilisation et de mise à niveau

Une fois l’installation terminée, ouvrez la racine de votre projet Commerce dans votre agent de codage. Il s’agit du répertoire qui contient `composer.json` et `bin/magento`. Exécutez les commandes de barre oblique dans la conversation de l’agent, et non dans un terminal. La session d’agent actuelle coordonne le workflow, de sorte que vous n’avez pas besoin de sélectionner un agent personnalisé.

La boîte à outils propose trois commandes :

- `/upgrade-hop` exécute les phases en lecture seule (Évaluation, Planification et Analyse).
- `/upgrade-hop-execute` applique les modifications approuvées et prépare le déploiement.
- `/upgrade-help` indique où vous êtes.

Un saut est une mise à niveau d’une version de Commerce à la suivante.

Commencer par `/upgrade-hop`. Examinez et approuvez chaque saut séparément au lieu de traiter les commandes comme un script à exécuter sans révision.

## Référence des commandes

Remplacez `<version>` par la version cible que vous avez examinée. Ne saisissez pas littéralement les crochets ou l’espace réservé. Des crochets marquent les arguments facultatifs.

| Commande | Objectif |
| --- | --- |
| `/upgrade-hop [version] [--require component=minimum]` | Exécute une phase en lecture seule par exécution : **Évaluation**, puis **Planification**, puis **Analyse**. Une exécution à nu démarre la phase suivante et s’arrête. Il vous demande de modifier et de cibler votre version ou vous recommande une version. Utilisez `--require mariadb=10.6` pour trouver la version la plus récente qui répond à une exigence de service. |
| `/upgrade-hop-execute [version]` | Applique des modifications approuvées séparément pour un saut, avec des barrières de validation et de sécurité. Utilisez `--task=ID` pour sélectionner une tâche ou `--chunk=N` pour reprendre à un bloc. Une fois chaque saut terminé, sa phase **Déployer** produit des contrôles de préparation et un runbook à commande humaine. Il ne se déploie pas. |
| `/upgrade-help [topic]` | Guide en lecture seule. Indique où en est votre mise à niveau, la commande suivante exacte et répond aux questions pratiques, telles que `/upgrade-help approvals` ou `/upgrade-help uct`. |

Un `/upgrade-hop` nu ne passe jamais d&#39;une phase à l&#39;autre et `/upgrade-hop-execute` ne commence jamais à modifier le code sans votre confirmation. Si vous ne savez pas quoi exécuter, utilisez `/upgrade-help`.

## Workflow de mise à niveau

![Diagramme de workflow de mise à niveau présentant les phases Évaluer, Planifier, Analyser, Approuver, Exécuter et Déployer.](../../assets/upgrade-guide/commerce-upgrade-toolkit-workflow.svg)

1. **Évaluation.** Exécuter `/upgrade-hop`. Confirmez le projet et l’environnement locaux ou de développement, votre édition et la version cible.

   Le kit d’outils génère une évaluation de la compatibilité HTML en lecture seule qui évalue chaque zone de complexité **Élevée**, **Medium** ou **Petite**.

1. **Plan.** Exécutez à nouveau `/upgrade-hop`.

   Le kit d’outils transforme l’évaluation en une liste de tâches ordonnée et écrit l’état de mise à niveau. Planning n&#39;autorise pas les modifications apportées au code ou aux dépendances de l&#39;application.

1. **Analyser.** Exécutez à nouveau `/upgrade-hop`.

   Le kit d&#39;outils rassemble les résultats de l&#39;[outil de compatibilité de mise à niveau (UCT)](../upgrade-compatibility-tool/overview.md) et génère un rapport de pré-saut. Il réutilise l&#39;analyse d&#39;évaluation lorsque les preuves sont encore valables.

1. **Examinez et approuvez** le rapport de pré-saut et résolvez les bloqueurs.

   Approuvez ensuite chaque modification que vous souhaitez que la boîte à outils apporte. Les bloqueurs incluent les résultats d’analyse manquants et les résultats mis en quarantaine que le kit d’outils a mis de côté pour examen. Pour obtenir de l&#39;aide, consultez [Dépannage de la boîte à outils de mise à niveau de Commerce](troubleshooting.md). Un rapport ou une liste de tâches n&#39;approuve pas les modifications.

1. **Exécuter et valider.** Exécuter `/upgrade-hop-execute`. Vérifiez que vous disposez des sauvegardes actuelles et approuvez chaque modification avant que le kit d’outils ne l’effectue.

   Réexécutez `/upgrade-hop-execute` après chaque tâche jusqu&#39;à ce que le toolkit indique que le saut est terminé. Le kit d’outils exécute une tâche exécutable par appel dans l’ordre des dépendances et valide chaque groupe de tâches et le tronçon terminé.

1. **Répéter si nécessaire.**

   Si la boîte à outils ne peut pas être mise à niveau directement vers votre version cible, elle recommande une version intermédiaire. Confirmez la version intermédiaire, puis effectuez les phases Évaluer via Exécuter et valider pour ce saut. Une fois le saut terminé, exécutez à nouveau `/upgrade-hop`. Le kit d’outils lance un nouveau saut à la phase d’évaluation et vise votre version cible d’origine. Répétez l’opération jusqu’à ce que la boîte à outils indique que votre projet correspond à la version cible. Continuez ensuite le déploiement.

1. **Déployer.** Après avoir terminé tous les sauts planifiés et résolu ou approuvé tous les éléments différés, exécutez `/upgrade-hop-execute`.

   Le kit d’outils vérifie la préparation au déploiement et crée un runbook de déploiement. Il ne déploie pas votre projet. Vous approuvez et effectuez le déploiement.

>[!NOTE]
>
>Sauvegardez votre base de données locale et le fichier `app/etc/env.php`, y compris la clé de chiffrement, avant chaque saut. Conserver les sauvegardes en dehors des rapports publics et du contrôle de code source. Le déploiement en production, les changements d’infrastructure et les opérations de clés de chiffrement restent sous contrôle humain.

## Ce que couvre l’évaluation

La phase d’évaluation est en lecture seule. Il évalue :

- **Adobe Commerce core and platform**—La version installée est lue à partir du fichier verrouillé du projet. La boîte à outils recommande une cible, mais ne la sélectionne jamais sans vous.
- **Services et PHP** : versions de service requises et version PHP pour la version cible.
- **Extensions tierces**—Chaque extension est résolue avec Composer sur la plateforme PHP cible. Le rapport affiche trois colonnes distinctes : **Résolution du compositeur, compatibilité Adobe Commerce (UCT) et compatibilité PHP (PHPStan)**
- **Correctifs et personnalisations** : les correctifs sont comparés à une arborescence de version cible jetable.

L’évaluation exécute une analyse UCT avec `--ignore-current-version-compatibility-issues`. Si l’UCT installé ne prend pas en charge cette option, le kit d’outils exécute une paire d’analyses de base et cible à la place.

Certaines étapes d’évaluation n’écrivent que dans le répertoire `var/commerce-upgrade/` et s’arrêtent pour que vous approuviez les commandes exactes. Voir les [approbations qui peuvent vous être demandées](#approvals-you-may-be-asked-for).

## Exemple : évaluer, planifier, analyser et exécuter

Dans le chat de l’agent, commencez par :

```text
/upgrade-hop
```

Répondez aux invites de votre édition et de votre cible, puis examinez le rapport d&#39;évaluation. Supposons que vous choisissiez `2.4.9` comme cible. Exécutez à nouveau `/upgrade-hop` pour créer la liste des tâches, puis une fois de plus pour l’analyser :

```text
/upgrade-hop 2.4.9
```

La version est fournie à titre d’illustration et non comme une recommandation pour chaque projet. Choisissez la version prise en charge par votre version actuelle, votre environnement, vos dépendances et votre évaluation révisée.

Consultez le rapport de pré-saut et résolvez les bloqueurs, puis exécutez la commande suivante. À l’invite, examinez et approuvez chaque modification exacte avant que le kit d’outils ne l’applique :

```text
/upgrade-hop-execute 2.4.9
```

La version est facultative pour les exécutions ultérieures. Si la validation échoue, gardez le saut incomplet, résolvez l’échec et reprenez par les points de contrôle d’exécution. Ne pas sauter.

## Utiliser des invites en langage naturel

Vous pouvez effectuer l’ensemble de la mise à niveau en décrivant ce que vous souhaitez dans le chat de l’agent. Le Copilote GitHub sélectionne la compétence correspondante en langage clair. Dans Claude Code, la commande de barre oblique est le déclencheur le plus fiable. Utilisez-le si une demande en langage clair ne démarre pas le workflow.

Chaque point de contrôle d’approbation s’applique toujours. Une demande en langage clair n&#39;est **pas** une approbation. Les sauvegardes, les modifications exactes, la rotation des clés et le déploiement en production restent des étapes confirmées par l’homme. N’incluez jamais d’informations d’identification, de clés ou de jetons dans une invite.

Donnez à l’agent l’image complète dans votre premier message. Chaque réponse que vous incluez est une question que l&#39;agent n&#39;a pas à s&#39;arrêter et poser :

```text
Assess upgrading this project to Adobe Commerce 2.4.9.
It is Adobe Commerce on cloud infrastructure, a local development checkout with no production access.
Read source only through the toolkit's controlled reader and never open auth.json, .env files,
env.php, or keys. If something cannot be read that way, mark it not assessed and keep going.
Run UCT in the project container if it is available. If it is missing, tell me the exact install
step and I will approve it.
```

Si vous n’êtes pas sûr de la cible, demandez une recommandation : « Je souhaite effectuer la mise à niveau, mais je ne sais pas quelle version. Recommandez-en un. »

### Le parcours en langage clair

Suivez les phases dans l’ordre. Chaque invite en est un exemple. Utilisez votre propre libellé et remplacez `2.4.9` par votre version cible.

| Phase | Exemple d’invite | Fonctionnement de la boîte à outils | Ce que vous faites |
| --- | --- | --- | --- |
| Évaluer | `Assess upgrading to 2.4.9.` | `/upgrade-hop` effectue une évaluation HTML en lecture seule de la compatibilité, des services, des modules tiers et des correctifs. | Confirmez votre modification et la version cible si l’agent vous le demande. |
| Plan | `The assessment looks right. Build the task list.` | `/upgrade-hop` crée une liste de tâches ordonnée à partir de l&#39;évaluation. Il n&#39;autorise rien. | Passez en revue la liste. |
| Analyser | `Continue with the upgrade.` | `/upgrade-hop` exécute l&#39;analyse UCT, puis s&#39;arrête. | Examinez les résultats. |
| Exécuter | `The analysis looks good. Start the next task.` | `/upgrade-hop-execute` effectue les vérifications de pré-exécution, puis une tâche à la fois. | Confirmez votre sauvegarde et approuvez chaque modification exacte. |
| Reprendre | `Continue with the next task.` | `/upgrade-hop-execute` exécute la tâche exécutable suivante. | Validez chaque modification exacte. |
| Déployer | `Everything is fixed. Prepare the deployment runbook.` | `/upgrade-hop-execute` effectue des vérifications de préparation et écrit un runbook. Il ne déploie rien. | Exécutez le runbook vous-même. |

À tout moment, vous pouvez demander des statuts ou des réponses sans rien modifier :

| Exemple d’invite | Ce qui se passe |
| --- | --- |
| `Where do things stand, and what should I do next?` | `/upgrade-help` affiche le statut en lecture seule et l’étape suivante exacte. |
| `Which third-party modules and patches will cause problems?` | L&#39;agent répond à partir du rapport d&#39;évaluation. Rien ne fonctionne. |

### Autres questions à poser

| Exemple d’invite | Ce qui commence |
| --- | --- |
| `Upgrade straight to 2.4.9. Tell me if that is not possible.` | Le chemin direct. L’agent pose la question une seule fois, avec la preuve, uniquement si le chemin est bloqué ou si la cible est dépubliée. |
| `Our MariaDB is too old. What is the smallest upgrade that gets us to 10.6 or later?` | `/upgrade-hop --require mariadb=10.6` |
| `How do I approve a sensitive change?` | `/upgrade-help approvals` |
| `How do I set up UCT?` | `/upgrade-help uct` |

### Lorsque l’agent s’arrête pour demander

Répondez uniquement avec la décision. Par exemple, si l’agent demande comment il peut lire les fichiers sources :

```text
Use the controlled reader for reviewed source paths, no secrets. Mark anything unreadable as not
assessed and continue.
```

Le fait d’indiquer que le projet est une instance locale indique à l’agent qu’il n’y a aucun accès en production, mais il ne remplace pas les exclusions de lecture vérifiées, de sorte que le kit d’outils peut toujours demander. Une étape qui ne peut pas être effectuée apparaît dans le rapport comme **Non évaluée**, **Inconnue** ou **Bloquée**. Il n’est jamais signalé comme transmis.

## Approbations qui pourraient vous être demandées

Le kit d’outils s’arrête pour approbation avant les étapes sensibles. Vous approuvez la commande exacte ou la modifiez à chaque fois.

| Arrêter | Pourquoi | Si vous refusez |
| --- | --- | --- |
| Avis d’exécution de routine | Identifie l’instance locale ou de développement, la paire de versions et les commandes de routine pour l’exécution. Aucune réponse n’est requise. | Sans objet. Si le kit d&#39;outils détecte un signal de production, il s&#39;arrête. Les actions nécessitant une approbation distincte restent bloquées jusqu’à ce qu’elles soient approuvées. |
| Installer l&#39;UCT (uniquement en cas d&#39;absence) | Installe une copie autonome dans `var/commerce-upgrade/uct-standalone`. L’agent vérifie l’installation par la suite. | Mettre en pause ou continuer incomplet avec l’UCT indiqué comme **Non évalué**. |
| Patch d’arbre d’essai | Exécute deux commandes du compositeur qui créent une arborescence de version cible jetable. | Les lignes de correctif restent **Non évaluées**. |
| Résolution par un tiers | Exécute la résolution du compositeur sur la plateforme PHP cible. | Les colonnes du compositeur tiers restent **Non évaluées**. |
| Outil de compatibilité PHP | Installe PHPStan uniquement dans `var/commerce-upgrade/tools/phpstan/`. Les fichiers du compositeur de projet restent inchangés. | La compatibilité PHP reste **Non évaluée**. |
| Modifications exactes | Chaque modification proposée est approuvée individuellement. | La modification n’est pas appliquée. |
| Modifications sensibles | Le code sensible à la sécurité nécessite une approbation typée. Voir le paragraphe suivant. | La modification est bloquée. |

Installez l’UCT une fois avant votre première exécution et cet arrêt disparaît lors des exécutions ultérieures.

Pour une modification sensible, exécutez la commande de validation dans votre propre terminal, comme indiqué dans l’invite, et saisissez l’expression complète `APPROVE` suivie du code de 12 caractères qu’elle affiche, par exemple `APPROVE 3fa9c0b17d2e`. La saisie uniquement de `APPROVE` est rejetée. Exécutez `/upgrade-help approvals` pour connaître les étapes exactes.

Le lecteur contrôlé bloque les chemins d’accès aux informations d’identification connus, y compris `auth.json`, `.env` fichiers et `env.php`. Ses exclusions ne s’appliquent pas aux outils d’agent natifs ou aux commandes shell. Avant d’utiliser des outils de fichiers natifs, utilisez un instantané révisé et libre de tout secret et vérifiez les exclusions de lecture de l’hôte. Consultez les [conseils de sécurité du kit d’outils](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/security-migration.md) dans le référentiel source GitHub du kit d’outils de mise à niveau. Enregistrez les références de sauvegarde en tant que chemin d’accès en dehors du référentiel ou en tant qu’URI, ID `vault:` ou ID `ticket:`. N’incluez jamais d’informations d’identification.

## Planification sans découverte en direct

Si l’environnement local ou de développement, l’accès à la source ou la portée de découverte n’est pas encore approuvé ou disponible, demandez une **Feuille de route provisoire - exécution non autorisée** dans la conversation de l’agent. Indiquez la version Commerce actuelle, l’édition et la cible souhaitée si elle est connue. Vous pouvez marquer les entrées non résolues comme inconnues ou les ignorer pour l’instant.

La réponse provisoire sépare les faits connus des propositions et énumère les inconnues, les actions bloquées, les preuves ou approbations manquantes et les étapes suivantes. Il utilise des faits non secrets fournis et des documents publics autorisés. Il n’inspecte pas un passage en caisse non vérifié, n’exécute pas les commandes de projet ou ne rédige pas l’état et les rapports du projet sans les approbations requises. Les preuves de version manquantes produisent une liste de contrôle non versionnée, et non des sauts de mise à niveau inventés.

Pour poursuivre la découverte en direct, vérifiez que l’instance exacte locale ou de développement ne dispose d’aucune information d’identification ou d’accès de production. Examinez l’avis d’exécution de routine et répondez à toute demande d’approbation distincte avant que les actions concernées ne se poursuivent. Examinez l’évaluation résultante avant de planifier. Les faits fournis précédemment ne remplacent pas les approbations requises.

## Rapports et utilisation

Les phases Évaluer, Planifier et Analyser créent des rapports et des états de boîte à outils dans votre projet sans modifier le code ou les dépendances de l’application.

| Étape | Sortie | Examiner la cible |
| --- | --- | --- |
| Évaluer | Évaluation de la compatibilité avec HTML en lecture seule, enregistrée sous `upgrade-assessment-{date}.html` dans `.claude/reports/` ou `.github/reports/` | Résultats de compatibilité, évaluation de la complexité, statut des tiers et des correctifs, services, limitations et entrée client requise. |
| Plan | État de mise à niveau enregistré sous `upgrade-state.md` dans `.claude/context/` ou `.github/context/` et feuille de route de mise à niveau enregistrée sous `output/upgrade-roadmap-{date}.html` | L’ordre des tâches, les hypothèses relatives à l’environnement et les risques. |
| Analyser | Rapport Pré-bond | Résultats, travail proposé, décisions, risques et obstacles pour une cible. |
| Exécuter | Rapport post-hop et progression mise à jour | Modifications appliquées, résultats de validation et travail restant. L’achèvement nécessite la validation de réussite. |
| Déployer | Verdict de préparation et runbook de déploiement | Bloqueurs de préparation et instructions de déploiement à commande humaine. |

Les rapports sont des fichiers locaux autonomes dans votre projet Commerce. La création ou la révision d’un rapport n’autorise pas les modifications. La session de l&#39;agent en cours exécute les analyses et la normalisation approuvées, et l&#39;agent de documentation compose les rapports. L’évaluation est disponible uniquement dans HTML.

Le kit d’outils enregistre également un journal d’audit à l’adresse `.commerce-upgrade/audit-log.jsonl`. Il contient des chemins et des hachages, jamais le code source. Les fichiers de travail temporaires sont stockés dans `var/commerce-upgrade/`.

La génération du rapport n’efface pas les points de contrôle de numérisation, de quarantaine, de validation ou d’approbation de déploiement. Ne réutilisez pas les rapports obsolètes après l’échec de la capture ou de la publication. Ne pas modifier `upgrade-state.md` manuellement.

## Reprise d’une mise à niveau interrompue

Exécutez `/upgrade-help` pour identifier la phase actuelle et la commande suivante, puis exécutez cette commande pour reprendre. Pour évaluer, planifier ou analyser, utilisez `/upgrade-hop`. Pour Exécuter, utilisez `/upgrade-hop-execute <version>`. Pendant l’exécution, utilisez `--chunk=N` pour reprendre à un bloc spécifique ou `--task=ID` pour sélectionner une tâche. Le kit d’outils ne vous permet pas d’ignorer les dépendances non terminées.

## Préparation du déploiement

Une fois que vous avez terminé et validé tous les sauts approuvés, exécutez :

```text
/upgrade-hop-execute
```

La phase de déploiement vérifie le niveau de préparation au déploiement. Examinez les bloqueurs de préparation et résolvez-les avant de continuer. Le runbook obtenu prend en charge le déploiement par un utilisateur ; cette commande ne déploie pas l’application.

## Directives supplémentaires

- [Limites et considérations connues](limitations.md)
- [Dépannage](troubleshooting.md)
- [Mettre à niveau le runbook](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/upgrade-runbook.md)
- [Diagrammes détaillés du workflow de la boîte à outils et du point de contrôle de preuve](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/upgrade-workflow.md)
