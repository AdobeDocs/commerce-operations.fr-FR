---
title: 'ACSD-49480 : ignorer les règles suivantes qui ne fonctionnent pas'
description: Appliquez le correctif ACSD-49480 pour résoudre le problème d’Adobe Commerce en raison duquel [!UICONTROL Cart Price Rule - Discard Subsequent Rules] ne fonctionne pas comme prévu.
feature: Price Rules
role: Admin
exl-id: 1919043b-99a8-46a2-94df-9285c05bec7b
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '355'
ht-degree: 0%
---
# ACSD-49480 : [!UICONTROL Cart Price Rule - Discard Subsequent Rules] ne fonctionne pas comme prévu

Le correctif ACSD-49480 corrige le problème en raison duquel [!UICONTROL Cart Price Rule - Discard Subsequent Rules] ne fonctionne pas comme prévu. Ce correctif est disponible lorsque la version [!DNL Quality Patches Tool (QPT)] 1.1.32 est installée. L’ID du correctif est ACSD-49480. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.5

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

[!UICONTROL Cart Price Rule - Discard Subsequent Rules] ne fonctionne pas comme prévu.

<u>Procédure à suivre</u> :

1. Créez un **[!UICONTROL Cart Price Rule]** avec un code de coupon (nommez-le *TEST*) qui accorde une remise de 10 $ au *ID de produit 1* dans l’onglet **[!UICONTROL Actions]** avec [!UICONTROL Discard Subsequent Rules] défini sur *[!UICONTROL Yes]* et [!UICONTROL Priority] défini sur *1*.
1. Créez un autre **[!UICONTROL Cart Price Rule]** sans code de coupon qui accorde une remise de 5 $ à *Product ID 2* dans l’onglet **[!UICONTROL Actions]** avec [!UICONTROL Priority] défini sur *2*. Ici, nous supposons qu&#39;il s&#39;agit d&#39;une vente globale pour *Product ID 2*.
1. Accédez au site frontal et ajoutez *ID de produit 1* et *ID de produit 2* dans le panier.
1. Appliquez le code de coupon *TEST*.

<u>Résultats attendus</u>

* *La remise 1* est appliquée à *l&#39;ID de produit 1*.
* *La remise 2* est appliquée à *l&#39;ID de produit 2*.

<u>Résultats réels</u>

* Seule la remise *1* est appliquée à *l&#39;ID de produit 1*.
* *La remise 2* n&#39;est pas appliquée à *l&#39;ID de produit 2*.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
