---
title: 'ACSD-65127 : la minimisation de JavaScript en mode production provoque [!DNL TinyMCE] 6 erreurs dans le navigateur'
description: Appliquez le correctif ACSD-65127 pour résoudre le problème d'Adobe Commerce où l'activation de la minimisation JavaScript en mode production provoquait des erreurs dans la console du navigateur de [!DNL TinyMCE] 6, affectant les fonctionnalités et l'expérience utilisateur.
feature: Page Builder, Page Content
role: Admin, Developer
exl-id: c878d5a4-8059-4bfc-93a8-0a9606e866fc
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 17d326fa-534a-55a5-b46f-8ae1de1e2f75
    internal-label: Page Content
  - id: cc250cf1-34eb-4863-80d0-d170d45ea067
    internal-label: Developer tools
subfeature_v2:
  - id: ed510963-0b8c-4764-86f6-f3c7735bc334
    internal-label: Page Builder
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '304'
ht-degree: 0%
---
# ACSD-65127 : la minimisation de JavaScript en mode production provoque [!DNL TinyMCE] 6 erreurs dans le navigateur

Le correctif ACSD-65127 corrige le problème en raison duquel l&#39;activation de la minimisation JavaScript en mode de production provoquait des erreurs dans la console du navigateur dans [!DNL TinyMCE] 6, ce qui affectait les fonctionnalités et l&#39;expérience utilisateur. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.64 est installée. L’ID du correctif est ACSD-65127. Ce problème a été résolu dans Adobe Commerce 2.4.8.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.7-p4

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.7-p5

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

L&#39;activation de la minimisation JavaScript en mode production a provoqué la génération d&#39;erreurs par [!DNL TinyMCE] 6 dans la console du navigateur, ce qui a eu une incidence sur les fonctionnalités et l&#39;expérience utilisateur.

<u>Procédure à suivre</u> :

1. Définissez la configuration en exécutant les commandes ci-dessous :

   ```shell
   bin/magento config:set --lock-config dev/js/minify_files 1
   bin/magento config:set --lock-config dev/js/enable_js_bundling 1
   bin/magento config:set --lock-config dev/js/merge_files 1
   ```

   >[!NOTE]
   >
   >Adobe déconseille d&#39;activer **[!UICONTROL Merge JavaScript Files]**. Voir [Fusionner des fichiers JS (non recommandé)](/help/implementation-playbook/best-practices/development/optimize-css-js-files.md#merge-js-files).

1. Activez le mode de production.

```shell
bin/magento deploy:mode:set production
```

1. Dans la barre latérale d’administration, accédez à **[!UICONTROL Catalog]** > **[!UICONTROL Products]**. Cliquez sur **[!UICONTROL Edit]** sur un produit répertorié et faites défiler l’écran jusqu’à **[!UICONTROL Content]** et sélectionnez **[!UICONTROL Show Editor]**.

<u>Résultats attendus</u> :

Aucune erreur JS dans la console du navigateur.

<u>Résultats réels</u> :

*404* erreurs dans la console du navigateur pour le js `tiny_mce_6/plugins/help/js/i18n/keynav/en.js`.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool]
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils
