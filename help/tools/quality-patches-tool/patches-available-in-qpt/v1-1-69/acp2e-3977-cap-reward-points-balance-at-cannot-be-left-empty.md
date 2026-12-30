---
title: 'ACP2E-3977 : le champ [!UICONTROL Cap Reward Points Balance At] ne peut pas être laissé vide'
description: Appliquez le correctif ACP2E-3977 pour résoudre le problème d’Adobe Commerce en raison duquel le champ **[!UICONTROL Cap Reward Points Balance At]** n’a pas pu rester vide lorsque ** champ [!UICONTROL Rewards Points Balance Redemption Threshold]** a été défini, ce qui a provoqué une erreur de validation.
feature: Configuration, Rewards
role: Admin, Developer
type: Troubleshooting
exl-id: 5275911f-4f8c-4b37-af11-24ceb69406c9
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 4069cee6-4dc8-5a83-81de-232af6a7c9e9
    internal-label: Rewards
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
source-wordcount: '264'
ht-degree: 0%
---
# ACP2E-3977 : le champ **[!UICONTROL Cap Reward Points Balance At]** ne peut pas être laissé vide

Le correctif ACP2E-3977 corrige le problème en raison duquel le champ **[!UICONTROL Cap Reward Points Balance At]** ne peut pas être laissé vide, même s’il doit être autorisé. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.69 est installée. L’ID du correctif est ACP2E-3977. Notez que ce problème doit être résolu dans Adobe Commerce 2.4.9.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.6-p10

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.8-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Laisser **[!UICONTROL Cap Reward Points Balance At]** vide déclenche une erreur de validation, même si la limite doit être désactivée lorsqu’elle est laissée vide.

<u>Procédure à suivre</u> :

1. Accédez à **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Customers]** > **[!UICONTROL Reward points]**.
1. Définir **[!UICONTROL Rewards Points Balance Redemption Threshold]** = *30*.
1. Laisser **[!UICONTROL Cap Reward Points Balance At]** vide.
1. Enregistrer.

<u>Résultats attendus</u> :

Une valeur vide pour **[!UICONTROL Cap Reward Points Balance At]** est autorisée et désactive la limitation.

<u>Résultats réels</u> :

*Le solde des points de récompense du plafond n&#39;est pas valide. Le solde doit être un nombre positif ou laissé vide. Vérifiez et réessayez.* L’erreur s’affiche.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
