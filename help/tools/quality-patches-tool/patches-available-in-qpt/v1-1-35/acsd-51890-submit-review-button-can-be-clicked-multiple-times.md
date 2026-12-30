---
title: 'ACSD-51890 : vous pouvez cliquer plusieurs fois sur le bouton [!UICONTROL Submit review]'
description: Appliquez le correctif ACSD-51890 pour résoudre le problème Adobe Commerce en raison duquel il est possible de cliquer plusieurs fois sur le bouton [!UICONTROL Submit Review] sans validation [!DNL Google reCAPTCHA v3].
feature: Products
role: Admin
exl-id: db69ccdc-c66e-4bdb-9783-772f2af0d33f
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '309'
ht-degree: 0%
---
# ACSD-51890 : vous pouvez cliquer plusieurs fois sur le bouton **[!UICONTROL Submit Review]** sans validation **[!DNL Google reCAPTCHA v3]**

>[!NOTE]
>
>Ce correctif est remplacé par [ACSD-55112](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-42/acsd-55112-submit-review-button-can-be-clicked-multiple-times.md).

Le correctif ACSD-51890 corrige le problème en raison duquel il est possible de cliquer plusieurs fois sur le bouton **[!UICONTROL Submit Review]** sans validation **[!DNL Google reCAPTCHA v3]**. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.35 est installée. L’ID du correctif est ACSD-51890. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.5-p2

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.0 - 2.4.6-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Vous pouvez cliquer plusieurs fois sur le bouton **[!UICONTROL Submit Review]** sans validation **[!DNL Google reCAPTCHA v3]**.

<u>Procédure à suivre</u> :

1. Activez **[!DNL Google reCAPTCHA v3]** pour la révision du produit.
1. Ouvrez la page du produit et accédez à la section **[!UICONTROL Review]** et assurez-vous que le [!DNL reCAPTCHA] est visible.
1. Remplissez le formulaire de révision et cliquez plusieurs fois sur le bouton **[!UICONTROL Submit Review]** aussi rapidement que possible.
1. Ouvrez la section **[!UICONTROL Review]** dans l’Administration.

<u>Résultats attendus</u>

Les révisions en double ne sont pas créées.

<u>Résultats réels</u>

Les révisions en double sont créées.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
