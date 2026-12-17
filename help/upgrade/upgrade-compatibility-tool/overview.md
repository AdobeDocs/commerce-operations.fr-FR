---
title: Présentation de [!DNL Upgrade Compatibility Tool]
description: Découvrez [!DNL Upgrade Compatibility Tool] et comment il peut vous aider à réaliser votre projet Adobe Commerce.
exl-id: 9493406a-1690-462b-b119-1b685b026c0b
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
source-git-commit: 81004b66138185cccf07fd502a770cd30f33e9ad
workflow-type: tm+mt
source-wordcount: '390'
ht-degree: 0%
---
# Présentation du guide

{{commerce-only}}

Ce guide est destiné aux administrateurs et aux ingénieurs logiciel d’Adobe Commerce. Elle comprend des informations détaillées sur l’installation de [!DNL Upgrade Compatibility Tool], ainsi que sur sa configuration et sa gestion. Il suppose une compréhension de base de la configuration et des fonctionnalités de base de Commerce.

## Présentation de [!DNL Upgrade Compatibility Tool]

[!DNL Upgrade Compatibility Tool] est un outil qui vérifie une instance personnalisée Adobe Commerce par rapport à une version spécifique en analysant tous les modules et le code principal qui y sont installés. Elle renvoie une liste des problèmes, erreurs et avertissements critiques qui doivent être résolus avant la mise à niveau vers une version plus récente d’Adobe Commerce.

## Utiliser [!DNL Upgrade Compatibility Tool]

Vous pouvez utiliser le [!DNL Upgrade Compatibility Tool] via :

- En tant qu&#39;outil autonome d&#39;interface de ligne de commande [1. &#x200B;](../upgrade-compatibility-tool/run.md)Pour obtenir la liste complète des commandes disponibles, consultez la référence [`bin/uct`](../../tools/reference/uct.md).
- Intégration de [!DNL Upgrade Compatibility Tool] à [[!DNL Site-Wide Analysis Tool]](../upgrade-compatibility-tool/integrate-analysis-tool.md).
- Une configuration d’exécution dans le plug-in [Magento PHPStorm](../upgrade-compatibility-tool/run-configuration-phpstorm-plugin.md).

Pour les mises à niveau d’Adobe Commerce sur les infrastructures cloud (PaaS) guidées par l’IA, utilisez la [boîte à outils de mise à niveau de Commerce](../commerce-upgrade-toolkit/overview.md), actuellement disponible en version bêta. Le kit d&#39;outils utilise les résultats [!DNL Upgrade Compatibility Tool] (UCT) pour prendre en charge l&#39;évaluation, la planification et les modifications de mise à niveau approuvées par les développeurs. Elle complète l’UCT plutôt que de la remplacer.

## Workflow

Le diagramme suivant montre les workflows possibles lors de l&#39;exécution de [!DNL Upgrade Compatibility Tool] :

Diagramme ![[!DNL Upgrade Compatibility Tool]](../../assets/upgrade-guide/uct-diagram-v5.png)

## démo [!DNL Upgrade Compatibility Tool]

Regardez cette vidéo pour en savoir plus sur le [!DNL Upgrade Compatibility Tool] :

>[!VIDEO](https://video.tv.adobe.com/v/344383?captions=fre_fr&quality=12)

## Aider à améliorer [!DNL Upgrade Compatibility Tool]

Si vous avez besoin d’informations ou si vous avez des questions qui ne sont pas abordées dans ce guide, utilisez les ressources suivantes :

Pour communiquer avec l&#39;équipe [!DNL Upgrade Compatibility Tool], contactez-nous sur le canal Engineering Slack [#upgrade-compatibility-tool](https://magentocommeng.slack.com/archives/C019Y143U9F). Nous voulons connaître vos commentaires, problèmes et suggestions pour nous aider à améliorer l’outil.

Le [!DNL Upgrade Compatibility Tool] utilise des règles définies dans nos [normes de codage](https://developer.adobe.com/commerce/php/coding-standards/) pour vous assurer que votre projet respecte les bonnes pratiques d’Adobe Commerce et pour vous aider à améliorer et à étendre le [!DNL Upgrade Compatibility Tool].

Reportez-vous à la rubrique [Contribute](https://developer.adobe.com/commerce/php/coding-standards/contributing) pour plus d&#39;informations sur les normes de codage contributives.

## Ressources

Consultez les ressources suivantes pour mieux comprendre les mises à niveau d’Adobe Commerce :

- Le [guide de mise à niveau](../overview.md) fournit un aperçu du parcours de mise à niveau d’Adobe Commerce type et des bonnes pratiques à suivre le long de ce parcours.
- La page [versions à venir](/help/release/schedule.md) indique les dates des versions planifiées et à venir.
- La page des [ressources de la communauté](https://developer.adobe.com/commerce/contributor/community/) est un endroit où commencer les discussions ou trouver des informations supplémentaires.
- Consultez la page des [outils associés](../upgrade-compatibility-tool/related-tools.md) pour découvrir des outils utiles dans votre parcours de mise à niveau standard.
