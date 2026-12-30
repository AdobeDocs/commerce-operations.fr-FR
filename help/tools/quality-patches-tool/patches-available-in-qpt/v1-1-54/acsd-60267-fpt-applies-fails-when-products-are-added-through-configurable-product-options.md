---
title: 'ACSD-60267 : FPT s’applique incorrectement lorsque des produits sont ajoutés via des options de produit configurables'
description: Appliquez le correctif ACSD-60267 pour résoudre le problème d’Adobe Commerce où la taxe fixe sur les produits (FPT) s’applique correctement lors de l’ajout direct de produits simples au panier, mais échoue lors de la sélection des mêmes produits par le biais d’options de produits configurables.
feature: Taxes
role: Admin, Developer
exl-id: 919b3b96-1995-4faf-aaf1-b5cbb20e46bf
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 42e094d8-211b-5acf-b52f-d8979151ab30
    internal-label: Taxes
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
source-wordcount: '385'
ht-degree: 0%
---
# ACSD-60267 : FPT s’applique incorrectement lorsque des produits sont ajoutés via des options de produit configurables

Le correctif ACSD-60267 corrige le problème en raison duquel la taxe fixe sur les produits (FPT) s’applique correctement lors de l’ajout direct de produits simples au panier, mais échoue lors de la sélection des mêmes produits par le biais d’options de produits configurables. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](https://experienceleague.adobe.com/docs/commerce-operations/tools/quality-patches-tool/usage.html?lang=fr) 1.1.54 est installée. L’ID du correctif est ACSD-60267. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.8.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.6-p5

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

La taxe sur les produits fixe (FPT) fonctionne correctement lorsque des produits simples avec FPT sont ajoutés au panier, mais FPT n’est pas ajouté lorsque des produits sont ajoutés via une sélection de produits configurable.

<u>Procédure à suivre</u> :

1. Définissez *[!UICONTROL Enable FPT]* sur *Oui* en accédant à *Admin* > **[!UICONTROL Configuration]** > **[!UICONTROL Sales]** > **[!UICONTROL Tax]** > **[!UICONTROL Fixed Product Taxes]**.
1. Créez un attribut FPT et affectez-le à un *[!UICONTROL Attribute Set]*.
1. Ouvrez **[!UICONTROL Stores]** > **[!UICONTROL Attributes]** > **[!UICONTROL Product]**.
1. Pour *[!UICONTROL Default Label]*, saisissez un libellé qui identifie l&#39;attribut.
1. Définir *[!UICONTROL Catalog Input for Store Owner]* sur *[!UICONTROL Fixed Product Tax]*.
1. Créez une taxe et une zone et affectez-les à un nouveau *[!UICONTROL Tax Rule]*.
1. Créez un produit configurable avec deux produits simples.
1. Attribuez maintenant deux valeurs FPT différentes à ces produits simples.
1. Réindexez et vérifiez les prix sur le storefront.
1. Ajoutez les produits au panier et vérifiez les sous-totaux.

<u>Résultats attendus</u> :

* La page *[!UICONTROL Catalog]* affiche les prix, FPT compris.
* Les sous-totaux du panier incluent FPT.

<u>Résultats réels</u> :

* La page *[!UICONTROL Catalog]* n’affiche pas les prix, y compris la valeur FPT.
* Les sous-totaux et le résumé ne sont pas valides.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
