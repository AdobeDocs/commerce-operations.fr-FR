---
title: 'ACSD-59514 : Forms dans l’administration avec une erreur de renvoi [!DNL Page Builder] dans la console du navigateur'
description: Appliquez le correctif ACSD-59514 pour résoudre le problème d’Adobe Commerce en raison duquel les formulaires dans l’administration avec [!DNL Page Builder] renvoient l’erreur « [!DNL Page Builder] a été générée pendant 5 secondes sans libérer les verrous ». dans la console du navigateur après l’envoi du formulaire, les modifications ne peuvent pas être enregistrées.
feature: Page Builder
role: Admin, Developer
exl-id: 3d1167d2-0a75-48ac-bc31-5bbd3c4a409e
type: Troubleshooting
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '383'
ht-degree: 0%
---
# ACSD-59514 : Forms dans l’administration avec une erreur de renvoi [!DNL Page Builder] dans la console du navigateur

Le correctif ACSD-59514 corrige le problème où les formulaires dans Admin avec [!DNL Page Builder] renvoient l’erreur *[!DNL Page Builder]pendant 5 secondes sans libérer les verrous.* dans la console du navigateur après l’envoi du formulaire, les modifications ne peuvent pas être enregistrées. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.50 est installée. L’ID du correctif est ACSD-59514. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.8.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4-p8

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.6-p7

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Forms dans Admin avec [!DNL Page Builder] renvoie l’erreur *[!DNL Page Builder]pendant 5 secondes sans libérer les verrous.* dans la console du navigateur après l’envoi du formulaire, les modifications ne peuvent pas être enregistrées.

<u>Conditions Préalables</u> :

Les modules Adobe Commerce [!DNL Page Builder] sont installés et activés.

<u>Procédure à suivre</u> :

1. Ouvrez le panneau d’administration et cliquez sur le bouton [!UICONTROL Content].
1. Select du bloc et modification du bloc.
1. Modifiez le contenu et cliquez sur [!UICONTROL Save].
1. Ouvrez la console et affichez le message d’erreur.

<u>Résultats attendus</u> :

Le bloc est enregistré avec succès.

<u>Résultats réels</u> :

Le chargeur ne cesse de tourner et le bloc n’est pas enregistré. L’erreur suivante s’affiche dans la console du navigateur :
*[!DNL Page Builder]a effectué le rendu pendant 5 secondes sans libérer les verrous.*

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
