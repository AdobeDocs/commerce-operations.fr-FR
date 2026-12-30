---
title: 'ACSD-65787 : SchemaBuilder se bloque lors de la création ou de la mise à jour du schéma en raison d’une « colonne » de clé de tableau non définie dans les données du tableau'
description: Appliquez le correctif ACSD-65787 pour résoudre le problème d’Adobe Commerce où la classe SchemaBuilder se bloque lors de la création ou des mises à jour de schémas en raison d’une « colonne » de clé de tableau non définie lors du traitement des données de table.
feature: Backend Development, Deploy
role: Admin, Developer
exl-id: c01d1799-13fe-4657-a480-698efbe45a30
type: Troubleshooting
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '262'
ht-degree: 0%
---
# ACSD-65787 : `SchemaBuilder` se bloque lors de la création ou de la mise à jour du schéma en raison d’une « colonne » de clé de tableau non définie dans les données du tableau

Le correctif ACSD-65787 corrige le problème en raison duquel la classe `SchemaBuilder` se bloque lors de la création ou des mises à jour de schémas en raison d’une « colonne » de clé de tableau non définie lors du traitement des données de table. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.64 est installée. L’ID du correctif est ACSD-65787. Notez que ce problème doit être résolu dans Adobe Commerce 2.4.9.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.7-p5

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.7-p5

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

La classe `SchemaBuilder` se bloque lors de la création ou des mises à jour du schéma en raison d’une « colonne » de clé de tableau non définie lors du traitement des données de la table.

<u>Procédure à suivre</u> :

1. Exécutez la commande suivante :

```shell
bin/magento setup:upgrade
```

<u>Résultats attendus</u> :

Aucune erreur.

<u>Résultats réels</u> :

```text
Error "Warning: Undefined array key "column" in SchemaBuilder.php on line 90
```

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
