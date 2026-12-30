---
title: 'MDVA-39713 : l’utilisateur peut modifier l’heure de début de la mise à jour planifiée active.'
description: Le correctif MDVA-39713 corrige le problème en raison duquel un utilisateur peut modifier l’heure de début d’une mise à jour planifiée active. Ce correctif est disponible lorsque l’outil [Outil de correctifs de la qualité (QPT)](https://experienceleague.adobe.com/fr/docs/commerce-operations/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches) 1.1.12 est installé. L’ID du correctif est MDVA-39713. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.5.
feature: CMS
role: Admin
exl-id: 450a968f-a5ed-478f-a857-579fea1eb3b7
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ddbd0f6e-b569-5a04-8a70-55058777c373
    internal-label: CMS
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '448'
ht-degree: 0%
---
# MDVA-39713 : l’utilisateur peut modifier l’heure de début de la mise à jour planifiée active.

Le correctif MDVA-39713 corrige le problème en raison duquel un utilisateur peut modifier l’heure de début d’une mise à jour planifiée active. Ce correctif est disponible lorsque l&#39;outil [Quality Patches Tool (QPT)](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.12 est installé. L’ID du correctif est MDVA-39713. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.5.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.3.3

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.3.0 - 2.3.6

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

L’utilisateur peut modifier l’heure de début d’une mise à jour planifiée active.

<u>Procédure à suivre</u> :

1. Création de pages CMS.
1. Select **Planifier une nouvelle mise à jour** et définir la **date de début** sur la valeur actuelle de +1 minute.
1. Activez la mise à jour planifiée en exécutant la commande `bin/magento cron:run --group=staging` dans l’environnement local. Patientez quelques minutes et vérifiez si le planning est actif.
1. Une fois le planning actif, actualisez la page.
1. Cliquez sur **Afficher/Modifier** dans la section Modifications planifiées.
1. Modifiez l’heure en ajoutant +2 minutes et enregistrez la modification.
1. Enregistrez la page CMS.
1. Exécutez à nouveau la commande suivante : `bin/magento cron:run --group=staging`.
1. Cliquez sur **Afficher/Modifier** de la mise à jour planifiée.

<u>Résultats attendus</u> :

L’utilisateur ne peut pas modifier l’heure de début d’une mise à jour planifiée active.

<u>Résultats réels</u> :

L&#39;utilisateur reçoit une erreur comme *Élément (Magento\Cms\Model\Page) avec le même ID « 11 » existe déjà.*

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur l’outil de correctifs de la qualité, voir :

* Publication de l’outil de correctifs de qualité [Un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant l&#39;outil de correctifs de qualité](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!DNL Quality Patches Tool].

Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
