---
title: Installation et configuration du kit de mise à niveau Commerce
description: Découvrez comment installer Commerce Upgrade Toolkit et configurer votre projet Adobe Commerce pour les mises à niveau assistées par l’IA avec GitHub Copilot ou Claude Code.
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
source-wordcount: '1960'
ht-degree: 0%
---

# Installation et configuration

Configurez Commerce Upgrade Toolkit pour évaluer, planifier et effectuer des mises à niveau d’Adobe Commerce avec GitHub Copilot ou Claude Code. Choisissez votre terminal hôte ou un conteneur de développement Linux existant pour installer le plug-in toolkit et configurer le projet Commerce utilisé par votre agent de codage.

>[!NOTE]
>
>Le kit de mise à niveau Commerce est actuellement disponible en version bêta. Les fonctionnalités, commandes et comportements peuvent changer avant la disponibilité générale.

Le kit de mise à niveau Commerce utilise l’[outil de compatibilité de mise à niveau](../upgrade-compatibility-tool/overview.md) (UCT) pour évaluer votre projet, puis vous guide tout au long de la planification et de l’application de la mise à niveau.

## Conditions préalables

Les exigences suivantes s’appliquent à l’installation. Les conditions requises supplémentaires pour votre première évaluation sont répertoriées sous [Ouvrez le projet dans votre agent de codage](#open-the-project-in-your-coding-agent).

| Exigence | Détails |
| --- | --- |
| Environnement de développement | Node.js 22 ou version ultérieure et npm, installé sur votre hôte (macOS, Linux ou Windows via WSL) ou dans le conteneur de développement Linux du projet. L’installation native de Windows n’est pas prise en charge. |
| projet Commerce | Un passage en caisse de développement ou local existant avec `composer.json` et `bin/magento`, modifiable par l’utilisateur de développement normal. Pour la configuration de l’hôte, le chemin du projet et ses répertoires parents ne doivent pas contenir de liens symboliques. |
| Agent de codage | Copilote GitHub ou code Claude, installé et authentifié. |

>[!NOTE]
>
>Utilisez un environnement de développement sans accès en production ni informations d’identification. N&#39;exécutez pas le programme d&#39;installation en tant que root ou n&#39;utilisez pas `sudo` pour installer le kit d&#39;outils. Avant de commencer une mise à niveau, sauvegardez votre base de données locale et le fichier `app/etc/env.php`.

## Fonctionnement de la configuration

La commande `aio commerce upgrade tools-setup` télécharge la boîte à outils à partir de npm et installe les fichiers de workflow de l’agent de codage sélectionné dans votre projet Commerce. Il vérifie la version installée et l&#39;intégrité du fichier géré, puis copie `upgrade-workflow.md` et `upgrade-runbook.md` dans le dossier `docs/` du projet. Le programme d&#39;installation écrit les fichiers de la boîte à outils mais n&#39;installe pas l&#39;UCT ni ne modifie le code de l&#39;application, les dépendances npm du projet ou le fichier de verrouillage npm du projet.

Lorsque vous êtes invité à sélectionner une boîte à outils d&#39;agent pour votre projet, choisissez Copilote GitHub ou Code Claude. Le plug-in `@adobe/commerce-upgrade-toolkit` fournit la commande de configuration et est le seul plug-in requis. Ne remplacez pas `aio commerce extensibility tools-setup`, qui configure différents outils pour l’extensibilité de Commerce.

| Agent | Fichiers installés | Marqueur de version |
| --- | --- | --- |
| Copilote GitHub | `.github/` instructions, agents, compétences et assistants | `.github/context/.commerce-upgrade-version` |
| Claude Code | `.claude/` workflows et assistants, plus `CLAUDE.md` | `.claude/context/.commerce-upgrade-version` |

Continuer uniquement une fois la configuration des rapports terminée. Un package téléchargé ou un marqueur de version seul ne prouve pas que l’installation a réussi. Résolvez les erreurs signalées avant de démarrer un workflow.

## Choisir où exécuter le programme d’installation

Choisissez un environnement de configuration ci-dessous. Dans l’un ou l’autre des environnements, installez l’interface de ligne de commande Adobe I/O et le plug-in toolkit, puis exécutez le programme d’installation et sélectionnez [!UICONTROL GitHub Copilot] ou [!UICONTROL Claude Code]. Les deux options copient les fichiers de workflow dans le même projet Commerce. Il n’est pas nécessaire d’installer le kit d’outils aux deux endroits.

Pour l’option A, Node.js, l’interface de ligne de commande d’Adobe I/O et le plug-in toolkit s’exécutent sur votre hôte. Il n’est pas nécessaire de les installer dans votre conteneur Commerce.

- **Option A : Terminal hôte** — Utilisez macOS, Linux ou Windows via WSL. Choisissez cette option si vous travaillez sur macOS ou si le conteneur de développement ne peut pas accéder au registre npm.
- **Option B : Conteneur de développement Linux** — Utilisez cette option si vous préférez installer l’interface de ligne de commande et le plug-in dans le conteneur. Le conteneur doit disposer de Node.js version 22 ou ultérieure et d’un accès au registre npm.

| Composant | Emplacement où il s’exécute |
| --- | --- |
| Interface de ligne de commande, module externe toolkit et configuration d’Adobe I/O | Sur l’hôte pour l’option A ou à l’intérieur du conteneur de développement pour l’option B. |
| Agent de codage | Sur l’hôte, avec accès aux mêmes fichiers de workflow et d’extraction Commerce. |
| Commandes Magento, Composer et UCT | Dans l’environnement de développement existant du projet, via le wrapper de commande détecté par les workflows ou directement dans un shell Linux simple. |

Après avoir terminé l’option choisie, continuez à [Ouvrir le projet dans votre agent de codage](#open-the-project-in-your-coding-agent).

## Option A : Configuration à partir du terminal hôte

Exécutez les étapes suivantes dans votre terminal hôte. Sous Windows, utilisez WSL plutôt qu’un shell Windows natif. Votre conteneur Commerce reste tel quel.

1. Vérifiez Node.js et npm :

   ```bash
   node --version
   npm --version
   ```

   Vérifiez que Node.js est de la version 22 ou ultérieure avant de continuer. Si Node.js est absent ou antérieur à la version 22, installez-le ou mettez-le à jour.

1. Installez l’interface de ligne de commande Adobe I/O et vérifiez-la :

   ```bash
   npm install --global @adobe/aio-cli
   aio --version
   ```

   Si `aio` est déjà installé, ignorez l’installation et exécutez `aio --version`. Si npm signale `EACCES`, utilisez les [étapes d’installation de la page d’accueil de l’utilisateur](#install-adobe-io-cli) au lieu de `sudo`. Ces étapes fonctionnent également sur l’hôte.

1. Installez le plug-in toolkit et vérifiez que l’installation est disponible :

   ```bash
   aio plugins:install @adobe/commerce-upgrade-toolkit
   ```

   Si le plug-in est déjà installé, mettez-le à jour avec `aio plugins:update`, puis vérifiez l’aide du programme d’installation. Les versions de plug-in antérieures à la version 1.0.9 refusent les hôtes macOS.

1. Accédez à la racine du projet Commerce sur l’hôte et exécutez le programme d’installation :

   ```bash
   cd /path/to/commerce/project
   ls composer.json bin/magento
   aio commerce upgrade tools-setup
   ```

   Utilisez le chemin d’accès hôte du projet sans liens symboliques dans celui-ci ou ses répertoires parents. Utilisez `cd -P /path/to/commerce/project` pour résoudre un chemin lié avant d&#39;exécuter le programme d&#39;installation. Choisissez **[!UICONTROL GitHub Copilot]** ou **[!UICONTROL Claude Code]** lorsque vous y êtes invité. Voir [exemple de sortie de configuration](#example-setup-output).

Si le système de fichiers du projet ne peut pas fournir les écritures protégées requises par le programme d&#39;installation, utilisez un volume local ou le [conteneur Linux temporaire de secours](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/setup-guide.md#fallback-temporary-linux-container) du kit d&#39;outils. Sous macOS, certains volumes réseau ou externes ne prennent pas en charge les chemins d’accès `/.vol` inode requis.

Confirmez que la configuration signale la fin, puis continuez à [Ouvrir le projet dans votre agent de codage](#open-the-project-in-your-coding-agent). Vous n’avez pas besoin de remplir l’option B.

## Option B : configuration dans le conteneur de développement Linux

Exécutez les étapes suivantes dans le shell de développement Linux du projet. L’installation ou la mise à jour des outils sur l’hôte ne modifie pas l’exécution du conteneur.

### Accéder au shell de développement Linux

Démarrez l’environnement de développement existant de votre projet. À partir du **terminal hôte**, saisissez son shell Linux à l’aide de la commande documentée pour cet environnement.

| Environnement | Exemple de commande shell |
| --- | --- |
| Gardien | `warden shell` |
| Cloud Docker pour Commerce | `./bin/magento-docker bash` si fourni par le projet ; sinon `docker compose run --rm deploy bash`. |
| Markshust Docker Magento | `bin/bash` |
| Autres environnements Docker Compose | Identifiez le service de développement avec `docker compose ps`, puis exécutez `docker compose exec <service> bash`. |
| Autres environnements Docker | Identifiez le conteneur de développement avec `docker ps`, puis exécutez `docker exec -it <container> bash`. |
| Linux sans Docker | Utilisez le terminal classique à la racine du projet Commerce. |

Remplacez les espaces réservés par le nom réel du service ou du conteneur. Choisissez un service qui monte la source Commerce, et non une base de données ou un service de cache. Utilisez `sh` si Bash n’est pas disponible et consultez la documentation de votre environnement lorsque ses assistants shell diffèrent.

Dans le shell de développement, vérifiez le système d’exploitation et l’exécution :

```bash
uname -s
node --version
npm --version
```

Continuer uniquement si `uname -s` signale `Linux` et si Node.js est la version 22 ou ultérieure. L’installation ou la mise à jour de Node.js sur l’hôte ne modifie pas l’exécution du conteneur.

>[!NOTE]
>
>`docker compose run --rm deploy bash` lance un conteneur temporaire. Gardez cette coque ouverte grâce à la configuration. Conservez la page d’accueil de l’utilisateur de développement à l’aide de la configuration prise en charge par votre environnement ou attendez-vous à réinstaller l’interface de ligne de commande et le plug-in après la recréation du conteneur.

### Installation de l’interface de ligne de commande Adobe I/O

Exécutez ces commandes séparément dans le shell de développement Linux.

1. Ajoutez le répertoire d’installation détenu par l’utilisateur à `PATH` :

   ```bash
   export PATH="$HOME/.local/bin:$PATH"
   ```

   Conservez cette ligne dans le fichier de démarrage du shell de l’utilisateur du développement, par exemple `~/.bashrc` ou `~/.zshrc`.

1. Installez l’interface de ligne de commande Adobe I/O :

   ```bash
   npm install --global --prefix "$HOME/.local" @adobe/aio-cli
   ```

   Si l’interface de ligne de commande est déjà installée pour cet utilisateur de développement, ignorez l’installation.

1. Vérifiez l’interface de ligne de commande :

   ```bash
   aio --version
   ```

### Installation du plug-in toolkit

Dans le même shell Linux, installez le plug-in et vérifiez que sa commande de configuration est disponible :

```bash
aio plugins:install @adobe/commerce-upgrade-toolkit
aio commerce upgrade tools-setup --help
```

Si le plug-in est déjà installé, mettez-le à jour avec `aio plugins:update`, puis vérifiez l’aide du programme d’installation.

### Configuration du projet Commerce

Exécutez le programme d’installation à partir de la racine de votre projet Commerce pour installer les workflows pour l’agent de codage sélectionné.

1. Accédez à la racine du projet Commerce **sous Linux** :

   ```bash
   cd /path/to/commerce/project/in/container
   ls composer.json bin/magento
   ```

   Utilisez le chemin du projet du conteneur, et non un chemin d’accès hôte tel que `/Users/...`. Ignorer `cd` si vous êtes déjà à la racine du projet.

1. Exécuter le programme d&#39;installation :

   ```bash
   aio commerce upgrade tools-setup
   ```

1. Select **[!UICONTROL GitHub Copilot]** ou **[!UICONTROL Claude Code]** lorsque vous y êtes invité. Pour sélectionner explicitement un agent :

   ```bash
   aio commerce upgrade tools-setup --agent "GitHub Copilot"
   ```

   Pour Claude Code, utilisez `--agent "Claude Code"`. Voir [exemple de sortie de configuration](#example-setup-output).

L’interface de ligne de commande et le plug-in sont installés chez l’utilisateur du conteneur, séparément de la source Commerce. Si cette page d’accueil n’est pas conservée, réinstallez l’interface de ligne de commande et le plug-in après avoir recréé le conteneur.

Confirmez que la configuration signale la fin, puis continuez à [Ouvrir le projet dans votre agent de codage](#open-the-project-in-your-coding-agent). Vous n’avez pas besoin de remplir l’option A.

## Ouvrez le projet dans votre agent de codage

Ouvrez la même extraction Commerce dans le Copilote GitHub ou le Code Claude, puis redémarrez ou rechargez la session de l’agent.

Avant de commencer votre première évaluation, passez en revue ces exigences. Ils ne sont pas nécessaires pour installer la boîte à outils.

| Exigence | Détails |
| --- | --- |
| Sauvegardes | Une sauvegarde de votre base de données locale et de `app/etc/env.php`, y compris la clé de chiffrement, effectuée avant chaque saut de mise à niveau. Stockez les sauvegardes en dehors du référentiel du projet. |
| Recherche de documentation | Python 3 avec un magasin CA de confiance et curl, disponible là où l&#39;agent de codage effectue la recherche. |
| Évaluation de la compatibilité | Une évaluation complète nécessite un UCT fonctionnel, des analyses réussies requises et une normalisation prise en charge. S’il manque l’UCT, l’agent peut installer une copie autonome dans le projet après avoir approuvé les commandes exactes. |

Pour l’une ou l’autre des options de configuration, l’agent peut s’exécuter sur l’hôte si les fichiers installés sont visibles dans le même passage en caisse via le montage de liaison du projet ou la synchronisation bidirectionnelle. Attendez la synchronisation avant de recharger.

Les workflows détectent Warden, Cloud Docker, Markshust et d’autres configurations de Docker, ou un shell Linux simple, et exécutent les commandes Magento, Composer et UCT dans cet environnement de développement via le wrapper approprié, tel que `warden shell --`. L’installation des fichiers de workflow sur l’hôte n’autorise pas l’exécution d’opérations de projet en dehors de l’environnement de développement approuvé.

Dans le chat de l&#39;agent **, et non dans le terminal**, exécutez :

```text
/upgrade-hop
```

La première exécution démarre la phase d’évaluation , une évaluation de la compatibilité en lecture seule. L’agent vous demande votre édition et la version cible, ou vous recommande une cible. Exécutez `/upgrade-hop` de nouveau pour chaque phase suivante. Continuez avec [le workflow d’utilisation et de mise à niveau](usage.md) pour le workflow complet ou exécutez `/upgrade-help` à tout moment pour voir l’étape suivante.

Vous pouvez également décrire vos besoins en langage simple, par exemple : « Évaluation de la mise à niveau de ce projet vers Adobe Commerce 2.4.9 ». Voir [invites en langage naturel](usage.md#use-natural-language-prompts).

## Réduire les invites d&#39;approbation de l&#39;éditeur (facultatif)

Votre agent de codage ou votre éditeur peut demander séparément l’autorisation d’exécuter des commandes de terminal. Pour réduire le nombre d&#39;invites, configurez les approbations des commandes exactes en lecture seule en utilisant les paramètres d&#39;autorisation de votre agent ou de votre éditeur.

Les exemples suivants utilisent l’installation du code Claude :

- `node .claude/scripts/assess_tools.mjs next-steps`
- `php -v`

Pour le Copilote GitHub, utilisez `.github/` au lieu de `.claude/` dans le chemin d’accès de l’assistant.

Gardez `bin/magento --version` soumis à une approbation par exécution, car il exécute PHP à partir de l&#39;extraction et de ses dépendances.

Si une commande s’exécute dans un wrapper d’environnement, incluez le wrapper dans son modèle configuré. Par exemple, remplacez `"/^php -v$/"` par `"/^warden shell -c 'php -v'$/"` pour correspondre à `warden shell -c 'php -v'`. Laissez non encapsulées les commandes qui s’exécutent directement sur l’hôte.

>[!NOTE]
>
>N’approuvez pas les commandes de manière générale ou activez une option Tout autoriser. Limitez l’approbation aux commandes exactes en lecture seule. Ces autorisations ne remplacent pas les approbations de workflow de la boîte à outils.

## Mise à jour de la boîte à outils

Mettez à jour le plug-in de ligne de commande à l’endroit où vous l’avez installé (l’hôte pour l’option A ou le conteneur pour l’option B) et avec le même utilisateur :

```bash
aio plugins:update
```

Les versions de plug-in antérieures à la version 1.0.9 refusent les hôtes macOS. Mettez donc à jour le plug-in avant de réexécuter le programme d’installation.

À partir de la racine du projet Commerce dans ce même environnement, exécutez à nouveau le programme d’installation et sélectionnez le même agent :

```bash
aio commerce upgrade tools-setup
```

Le programme d&#39;installation conserve les instructions et l&#39;état propres au projet, signale les modifications apportées aux fichiers gérés et rejette les rétrogradations. Les mises à jour des plug-ins sont distinctes des mises à jour des workflows installés dans le projet. Réexécutez la configuration du projet après avoir mis à jour le plug-in, puis redémarrez ou rechargez l’agent de codage.

Avant de reprendre une installation conservée, arrêtez les sessions d&#39;agent existantes et consultez les [conseils de réparation d&#39;installation existante](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/security-migration.md) du kit d&#39;outils. La mise à jour des ressources gérées ne révoque pas les autorisations d’hôte précédemment accordées et ne supprime pas tous les hooks hérités.

Voir [dépannage](troubleshooting.md) en cas d’échec de l’installation ou de la mise à jour.

## Options de la commande Setup {#setup-options}

Utilisez ces options avec `aio commerce upgrade tools-setup` pour sélectionner l&#39;agent de codage, le répertoire du projet ou la version de la boîte à outils.

| Option | Objectif |
| --- | --- |
| `--agent`, `-a` | Sélectionnez `GitHub Copilot` ou `Claude Code`. Invites si omises. |
| `--project`, `-p` | Select un projet Commerce existant. La valeur par défaut est le répertoire actif. |
| `--tools-version`, `-v` | Select : version exacte de la boîte à outils ou balise npm. La valeur par défaut est `latest`. |

## Exemple de sortie de configuration

Les exemples suivants montrent la sortie de configuration pour le copilote GitHub et le code Claude une fois le plug-in installé. Les chemins d’accès au projet sont des espaces réservés ; les numéros de version, le nombre de packages et la durée varient selon l’installation.

### Copilote GitHub

Cet exemple illustre une installation de GitHub Copilot terminée, y compris les fichiers de workflow copiés et les étapes suivantes.

```shell-session
aio commerce upgrade tools-setup

Adobe Commerce Upgrade Tools Setup

Working directory: /path/to/commerce/project
Which agent toolkit would you like to install into this project?
  1. Claude Code
  2. GitHub Copilot
Enter 1 or 2 (or a name) [1]: 2
Downloading @adobe/commerce-upgrade-toolkit@latest from npm...

added 45 packages in 1s
Downloaded toolkit v1.0.15 for GitHub Copilot
Installing toolkit in /path/to/commerce/project...

✅ Adobe Commerce Upgrade Toolkit (GitHub Copilot) setup complete

   Project:  /path/to/commerce/project

   Copied assets:
     - .github/commerce-upgrade-legal/LICENSE
     - .github/commerce-upgrade-legal/COPYRIGHT
     - .github/agents/
     - .github/skills/
     - .github/instructions/
     - .github/hooks/
     - .github/scripts/
     - .github/context/
     - .github/copilot-settings-notes.md
     - .github/copilot-instructions.md
     - docs/upgrade-workflow.md
     - docs/upgrade-runbook.md
     - .gitignore (updated)

   Next steps:
     1. Open the project in VS Code with GitHub Copilot Chat enabled.
     2. Run the upgrade-hop skill. It assesses your upgrade first (read-only), then plans, then analyses; run it again for each next phase.
     3. Run upgrade-hop-execute to implement fixes for the analysed hop; once all hops are complete it prepares the deploy runbook.
     4. Not sure what to do next? Run the upgrade-help skill anytime; see docs/upgrade-runbook.md and docs/upgrade-workflow.md.
     5. See .github/copilot-settings-notes.md for the Bash-permissions/hooks gaps Copilot cannot mechanically enforce.
   Security boundaries/repair: docs/security-migration.md (review before upgrades)
✅ Agent instruction files match toolkit v1.0.15 (github-copilot)

Commerce Upgrade Tools setup complete (v1.0.15)!
Project: /path/to/commerce/project
Agent: GitHub Copilot
Restart your coding agent, then run /upgrade-hop to begin.
```

### Claude Code

Cet exemple utilise un projet qui contient déjà `CLAUDE.md`. Le programme d’installation conserve le fichier existant.

```shell-session
aio commerce upgrade tools-setup

Adobe Commerce Upgrade Tools Setup

Working directory: /path/to/commerce/project
Which agent toolkit would you like to install into this project?
  1. Claude Code
  2. GitHub Copilot
Enter 1 or 2 (or a name) [1]: 1
Downloading @adobe/commerce-upgrade-toolkit@latest from npm...

added 45 packages in 3s
Downloaded toolkit v1.0.15 for Claude Code
Installing toolkit in /path/to/commerce/project...
  ℹ️  CLAUDE.md already exists — skipped (keeping existing).

✅ Adobe Commerce Upgrade Toolkit (Claude Code) setup complete

   Project:  /path/to/commerce/project

   Copied assets:
     - .claude/commerce-upgrade-legal/LICENSE
     - .claude/commerce-upgrade-legal/COPYRIGHT
     - .claude/commands/
     - .claude/agents/
     - .claude/skills/
     - .claude/guardrails/
     - .claude/hooks/
     - .claude/scripts/
     - .claude/context/
     - .claude/settings.json
     - .claude/settings.json
     - CLAUDE.md
     - docs/upgrade-workflow.md
     - docs/upgrade-runbook.md
     - .gitignore (updated)

   Next steps:
     1. Open the project in your terminal and run: claude
     2. Type /upgrade-hop. It assesses your upgrade first (read-only), then plans, then analyses; run it again for each next phase.
     3. Type /upgrade-hop-execute to implement fixes for the analysed hop; once all hops are complete it prepares the deploy runbook.
     4. Not sure what to do next? Type /upgrade-help anytime; see docs/upgrade-runbook.md and docs/upgrade-workflow.md.
   Security boundaries/repair: docs/security-migration.md (review before upgrades)
✅ Agent instruction files match toolkit v1.0.15 (claude-code)

Commerce Upgrade Tools setup complete (v1.0.15)!
Project: /path/to/commerce/project
Agent: Claude Code
Restart your coding agent, then run /upgrade-hop to begin.
```
