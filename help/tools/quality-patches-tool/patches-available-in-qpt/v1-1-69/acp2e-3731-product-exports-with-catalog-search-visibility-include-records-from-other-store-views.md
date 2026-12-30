---
title: 'ACP2E-3731 : les exportations de produits avec une visibilité [!UICONTROL Catalog, Search] incluent des enregistrements d’autres vues de magasin'
description: Appliquez le correctif ACP2E-3731 pour corriger l’Adobe Commerce où les exportations de produits avec le filtre de visibilité défini sur [!UICONTROL Catalog, Search] incluent des lignes incorrectes dans les configurations multi-magasin en raison de variations d’attributs de la portée du magasin.
feature: Data Import/Export
role: Admin, Developer
type: Troubleshooting
exl-id: e363e63c-26fb-43eb-86f7-30057f7d9897
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 601e4abe-d9bf-58de-a779-32ed6794dcbe
    internal-label: Data Import/Export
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
source-wordcount: '393'
ht-degree: 0%
---
# ACP2E-3731 : les exportations de produits avec une visibilité [!UICONTROL Catalog, Search] incluent des enregistrements d’autres vues de magasin

Le correctif ACP2E-3731 corrige le problème en raison duquel les exportations de produits avec une visibilité *[!UICONTROL Catalog, Search]* incluent incorrectement des enregistrements d’autres vues de magasin dans des environnements multi-magasin. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.69 est installée. L’ID du correctif est ACP2E-3731. Notez que ce problème doit être résolu dans Adobe Commerce 2.4.9.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.6-p9

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.8-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Les exportations de produits incluent des lignes incorrectes lorsque le filtre de visibilité est défini sur *[!UICONTROL Catalog, Search]* dans les configurations multi-magasin en raison de variations d’attributs de la portée du magasin.

<u>Procédure à suivre</u> :

1. Dans le panneau d’administration, accédez à **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL All Stores]** pour créer un site web, un magasin et une vue de magasin supplémentaires.
1. Accédez à **[!UICONTROL Stores]** > *[!UICONTROL Attributes]* **[!UICONTROL Attribute Set]**. Cliquez sur **[!UICONTROL Add Attribute Set]** pour créer un attribut. Définir **[!UICONTROL Based On]** sur *Par défaut*.
1. Créez un produit et affectez-le à la fois au site web principal et au site web secondaire.
1. Définissez une valeur de texte pour l’attribut nouvellement créé avec **[!UICONTROL Scope]** défini sur *Toutes les vues de la boutique*.
1. Modifiez la portée en vue de magasin secondaire et mettez à jour l’attribut avec une valeur différente.
1. Modifiez l&#39;étendue en affichant le magasin par défaut et le magasin secondaire, puis définissez la visibilité du produit sur *Non visible individuellement*.
1. Accédez à **[!UICONTROL System]** > **[!UICONTROL Export]**, puis sélectionnez *Produits* dans le menu déroulant.
1. Définissez un filtre où **[!UICONTROL Visibility]** = *[!UICONTROL Catalog, Search]*, puis cliquez sur **[!UICONTROL Continue]**.
1. Exécutez la commande suivante pour traiter l’exportation :

   ```shell
   php bin/magento queue:consumers:start exportProcessor
   ```

1. Vérifiez le fichier exporté.

<u>Résultats attendus</u> :

Seuls les enregistrements filtrés sont exportés.

<u>Résultats réels</u> :

Le fichier exporté inclut une ligne pour la vue de magasin secondaire, qui ne correspond pas aux critères de filtre définis lors de l’exportation.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
