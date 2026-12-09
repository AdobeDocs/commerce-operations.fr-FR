---
title: '[!DNL Dashboard]'
description: Découvrez l’onglet [!DNL Dashboard] dans les [!DNL Site-Wide Analysis Tool], les éléments, le moment d’utilisation, les avantages et les bonnes pratiques.
exl-id: 37d848ff-2cff-48b1-8391-520531300bbc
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
source-git-commit: 10f9c85ddd73e1ddb8e24c709c4587ad41d3712f
workflow-type: tm+mt
source-wordcount: '869'
ht-degree: 0%
---
# [!UICONTROL Dashboard]

La page [!UICONTROL Dashboard] affiche d’un coup d’œil [!DNL widgets] qui fournit un « panneau unique » de l’intégrité et de l’état actuel de votre site web Adobe Commerce. Chaque [!DNL widget] contient un lien d&#39;accès à la page de chaque fonctionnalité, à chaque outil lui-même ou aux rapports (selon le [!DNL widget]).
Il existe également une liste de [!UICONTROL External Resources] liens pour Adobe Commerce, y compris la [base de connaissances de l’assistance du centre d’aide Adobe Commerce (centre d’aide)](https://experienceleague.adobe.com/fr/docs/commerce-knowledge-base/kb/overview), la [documentation pour les développeurs Adobe Commerce (DevDocs)](https://developer.adobe.com/commerce/docs/), [[!DNL Quality Patches Tool] : recherchez des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr){target="_blank"}, le [centre de sécurité](https://helpx.adobe.com/fr/security.html) et l’[observation pour Adobe Commerce (OAC)](https://experienceleague.adobe.com/docs/commerce-operations/tools/observation-for-adobe-commerce/intro.html?lang=fr).

## Éléments

* **[!UICONTROL Recommendations]** : affiche les recommandations de bonnes pratiques pour votre site. Les recommandations (problèmes détectés et recommandations à corriger) sont triées par priorité (P0 (critique) à P4 (notification)).
Les recommandations incluent la description, la recommandation, l’impact sur le site, la cause première, les scénarios/conditions préalables et les outils utilisés.

* **[!UICONTROL Upgrade Compatibility Tool]** : compare une instance personnalisée Adobe Commerce à une version spécifique en analysant tous les modules et le code principal qui y sont installés. Elle renvoie une liste des problèmes, erreurs et avertissements critiques qui doivent être résolus avant la mise à niveau vers la dernière version d’Adobe Commerce. Il identifie également les problèmes potentiels qui doivent être corrigés dans votre code avant d’essayer d’effectuer une mise à niveau vers une version plus récente d’Adobe Commerce.
[!UICONTROL Upgrade Compatibility Tool] vous permet d’identifier quand des modifications de code de base ont été apportées aux fonctionnalités personnalisées.

* **[!UICONTROL Security Center Widget]** : affiche des informations sur la sécurité de votre site.
Les informations de sécurité affichées incluent la conformité de la version [Tech [!DNL Stack] avec [!DNL end of life (EOL)]](https://experienceleague.adobe.com/docs/commerce-operations/installation-guide/system-requirements.html?lang=fr), [Adobe Security Bulletin](https://www.adobe.com/trust/security/bulletins-and-advisories.html), [Recommendations from the [!DNL Security Scan Tool]](https://experienceleague.adobe.com/docs/commerce-admin/systems/security/security-scan.html?lang=fr), and [[!DNL Site-Wide Analysis Tool] les recommandations de sécurité relatives aux bonnes pratiques](https://experienceleague.adobe.com/docs/commerce-operations/tools/site-wide-analysis-tool/recommendations.html?lang=fr).<br>
Le [[!UICONTROL Security Scan Tool]](https://experienceleague.adobe.com/docs/commerce-admin/systems/security/security-scan.html?lang=fr) surveille les sites Adobe Commerce en termes de risques de sécurité. Il peut détecter de manière proactive et efficace les programmes malveillants sur les boutiques marchandes et informer les commerçants de tout risque de sécurité, programme malveillant ou menace, et peut identifier les correctifs et mises à jour d&#39;Adobe Commerce manquants.

* **[!UICONTROL Extensions]** : affiche les extensions actuellement installées sur votre instance Adobe Commerce. [Des informations sur Adobe Commerce Marketplace](https://commercemarketplace.adobe.com//extensions.html) sont fournies, le cas échéant, pour les extensions répertoriées ici.

* **[!UICONTROL Alerts]** : affiche le dernier [!DNL New Relic Managed Alerts] pour l’instance Adobe Commerce. Découvrez les [alertes gérées pour Adobe Commerce](/help/tools/managed-alerts-for-adobe-commerce/managed-alerts-for-magento-commerce.md) et comment [accéder aux services New Relic](https://experienceleague.adobe.com/fr/docs/commerce-knowledge-base/kb/faq/access-new-relic-services) dans la base de connaissances du support Adobe Commerce.

* **[!UICONTROL Non-recommended software in use]** : affiche le logiciel non recommandé actuellement utilisé par votre instance Adobe Commerce, en fonction de votre version d’Adobe Commerce. Les logiciels non recommandés sont répertoriés par [!UICONTROL Name], [!UICONTROL Installed Version] et [!UICONTROL Recommended Version].

* **[!UICONTROL Recommended Patches]** : affiche une courte liste de correctifs recommandés en fonction des correctifs que vous avez peut-être déjà installés et de votre version d’Adobe Commerce. La liste complète des correctifs recommandés se trouve dans l’onglet des fonctionnalités **[!UICONTROL Patches]**, qui se trouve également dans [!DNL Site-Wide Analysis Tool]. Les correctifs sont fournis par le [[!DNL Quality Patches Tool] : recherchez des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr){target="_blank"}. Tous les correctifs répertoriés sont compatibles avec votre instance Adobe Commerce actuelle.
S’il n’existe aucun correctif recommandé à afficher pour votre instance Adobe Commerce, ce [!DNL widget] s’affiche, **[!UICONTROL No Recommended Patches]**.

## Quand l’utiliser

La page **[!UICONTROL Dashboard]** est votre centre de commande d’un coup d’œil dans le [!DNL Site-Wide Analysis Tool]. Elle permet non seulement d’afficher facilement le « tableau d’ensemble » de l’intégrité de votre site dans son ensemble, mais également d’afficher des outils, des recommandations et des rapports spécifiques pour votre site web Adobe Commerce et d’y accéder via chaque [!DNL widget].

## Avantages

* Les [!DNL widgets] de [!UICONTROL Security Center], [!UICONTROL Recommendations], [!UICONTROL Extensions] et [!UICONTROL Security Scan] utilisent tous des graphiques circulaires interactifs faciles à lire avec code couleur, accompagnés de légendes de graphique et de totaux au centre pour indiquer le nombre d’éléments [!UICONTROL Recommendations], [!UICONTROL Extensions] et [!UICONTROL Security Scan Tool] de chaque fonctionnalité. Les graphiques [!UICONTROL Recommendations] et [!UICONTROL Security Scan Tool] sont séparés par gravité. [!UICONTROL Extensions] sont séparées en quatre classifications : version actuelle, ancienne version, désactivée et inconnue.

* [!DNL New Relic Alerts] sont répertoriés avec l’alerte la plus récente en haut, y compris une brève description et la durée de l’alerte.

* [!UICONTROL Recommendations] et [!UICONTROL Extensions] [!DNL widgets] ont accès à la page complète de données pour chaque fonctionnalité en cliquant sur **[!UICONTROL View All]**.

* [!UICONTROL Security Scan Tool] comporte un lien **[!UICONTROL View Report]** dans la fenêtre [!DNL widget] qui vous mène à la page [!UICONTROL Recommendations].

* [!DNL Upgrade Compatibility Tool] comporte un bouton **[!UICONTROL Run Upgrade Scan]** dans la fenêtre [!DNL widget].

## Bonnes pratiques relatives à l’utilisation de [!UICONTROL Dashboard]

* Cliquez sur chaque [!DNL widget] pour accéder aux données détaillées qu’il fournit afin d’insight et de comprendre la sécurité, l’intégrité, les recommandations et les bonnes pratiques de votre site web pour l’améliorer.

* Accédez à [!UICONTROL Security Scan Tool] [!DNL widget] et cliquez sur [!UICONTROL View Report] pour afficher un rapport [!UICONTROL Recommendations] pour votre site.

* Utilisez les liens [!DNL External Resources] pour obtenir plus d’informations, vous tenir au courant des correctifs de sécurité, des mises à jour et des bonnes pratiques ou tirer parti d’insight de la [base de connaissances de l’assistance du centre d’aide d’Adobe Commerce (centre d’aide)](https://experienceleague.adobe.com/fr/docs/commerce-knowledge-base/kb/overview), de la [documentation Adobe Commerce destinée aux développeurs (DevDocs)](https://developer.adobe.com/commerce/docs/), de [[!DNL Quality Patches Tool] : rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr){target="_blank"}, du [centre de sécurité](https://helpx.adobe.com/fr/security.html) et de l’[observation pour Adobe Commerce (OAC)](https://experienceleague.adobe.com/docs/commerce-operations/tools/observation-for-adobe-commerce/intro.html?lang=fr).
