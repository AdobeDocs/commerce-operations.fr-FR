---
title: 'ACSD-51528 : différents comportements sur la mise en forme snake_case'
description: Appliquez le correctif ACSD-51528 pour résoudre le problème Adobe Commerce où il existe différents comportements sur le formatage snake_case.
feature: Variables
role: Admin
exl-id: 5f2add4b-8209-47a7-bfbd-cc434a050f0f
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 8d0b446f-5b16-5a10-b272-01143504a11c
    internal-label: System
subfeature_v2:
  - id: 2191e157-828a-5358-ad69-ebcaa8402915
    internal-label: Variables
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '341'
ht-degree: 0%
---
# ACSD-51528 : différents comportements sur la mise en forme snake_case

Le correctif ACSD-51528 corrige différents comportements sur le formatage snake_case. Ce correctif est disponible lorsque la version [!DNL Quality Patches Tool (QPT)] 1.1.32 est installée. L’ID du correctif est ACSD-51528. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.5-p1

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.5 - 2.4.6

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Les différents comportements sur la mise en forme snake_case.

<u>Procédure à suivre</u> :

1. Testez la fonction `\Magento\Framework\Api\DataObjectHelper::populateWithArray` avec différents noms de propriété.
1. Les propriétés portant des noms tels que *NewPName* doivent être transformées en *new_p_name*, au lieu d’être transformées en *new_pname*.
1. En outre, lors de l’utilisation de la fonction *getNewPName* dans l’objet , *null* est renvoyée, car le *modèle abstrait* transforme correctement l’appel en *new_p_name*, ce qui rend les deux fonctions incompatibles entre elles.

<u>Résultats attendus</u>

La fonction **[!UICONTROL populateWithArray]** doit transformer correctement les propriétés de l’objet en snake_case, ce qui le rend compatible avec les propriétés **[!DNL AbstractModel's]** `Getters` et `Setters`.

<u>Résultats réels</u>

Lors de l&#39;utilisation de la fonction **[!UICONTROL populateWithArray]**, toute propriété d&#39;objet dont le nom contient au moins deux majuscules d&#39;affilée provoque la transformation snake_case incorrecte dans le tableau de données final.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
