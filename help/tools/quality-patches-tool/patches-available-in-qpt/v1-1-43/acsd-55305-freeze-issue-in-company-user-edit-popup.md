---
title: 'ACSD-55305 : blocage des fenêtres contextuelles lors de la modification par l’utilisateur de l’entreprise dans [!UICONTROL My Account]'
description: Appliquez le correctif ACSD-55305 pour résoudre le problème d’Adobe Commerce où la fenêtre contextuelle [!UICONTROL Edit Company User] de la page [!UICONTROL My Account] > [!UICONTROL Company Structure] se fige avec un chargeur à l’écran.
feature: Companies, B2B
role: Admin, Developer
exl-id: eeb2b136-022f-42d5-85e2-85537f4677d6
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: e9004f3c-09ae-5d24-acd2-fa0987fdb66e
    internal-label: Companies
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
subfeature_v2:
  - id: f56d26ed-050b-4fb7-b29b-8e6e994e80a2
    internal-label: B2B
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-18
source-git-commit: ac422b32b3f7ae6980aef7a4f9f136ef23018701
workflow-type: tm+mt
source-wordcount: '330'
ht-degree: 0%
---
# ACSD-55305 : blocage des fenêtres contextuelles lors de la modification par l’utilisateur de l’entreprise dans [!UICONTROL My Account]

Le correctif ACSD-55305 corrige le problème en raison duquel la fenêtre contextuelle [!UICONTROL Edit Company User] sur la page [!UICONTROL My Account]> [!UICONTROL Company Structure] se fige avec un chargeur à l’écran. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.43 est installée. L’ID du correctif est ACSD-55305. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.6-p2

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.6-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Une erreur se produit lors de la tentative d’utilisation de la fenêtre contextuelle *[!UICONTROL Edit Company User]* sur la page *[!UICONTROL My Account]* > *[!UICONTROL Company Structure]*, car elle se fige avec un chargeur affiché à l’écran.

<u>Procédure à suivre</u> :

1. Créez une société B2B.
1. Créez un attribut à sélection multiple pour les clients.
1. Attribuez une valeur à l’attribut nouvellement créé pour l’administrateur de la société.
1. Connectez-vous en tant qu’administrateur d’entreprise.
1. Accédez à [!UICONTROL account dashboard] et à **[!UICONTROL Company Structure]**.
1. Select de l’utilisateur.
1. Cliquez sur **[!UICONTROL Edit Selected]**.

<u>Résultats attendus</u> :

La fenêtre contextuelle du formulaire s’affiche avec précision, ce qui permet de modifier les informations de la société.

<u>Résultats réels</u> :

La fenêtre contextuelle du formulaire s’affiche sans possibilité de modification.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
