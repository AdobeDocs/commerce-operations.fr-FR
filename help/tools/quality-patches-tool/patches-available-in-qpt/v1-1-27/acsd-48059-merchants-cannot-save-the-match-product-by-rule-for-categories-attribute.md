---
title: 'ACSD-48059 : les commerçants ne peuvent pas enregistrer [!UICONTROL Match product by rule] pour l’attribut Catégories.'
description: Appliquez le correctif ACSD-48059 pour résoudre le problème d’Adobe Commerce en raison duquel les commerçants ne peuvent pas enregistrer le [!UICONTROL Match product by rule] pour l’attribut Categories.
feature: Admin Workspace, Attributes, Categories, Products
role: Admin
exl-id: e156a752-81b3-4404-81e2-af7ed29f2b1d
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 76cfaac4-e563-56dd-8938-708bf8b84956
    internal-label: Attributes
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: e7dae43f-215c-4cdf-90d3-c5a461a6e669
    internal-label: Admin tools and workspace
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
subfeature_v2:
  - id: bb2df8be-afdd-4818-b6b5-95ca1dd3bc3a
    internal-label: Admin workspace
  - id: e91a50b1-0b31-436e-9033-00e4776e94cb
    internal-label: Categories
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '298'
ht-degree: 0%
---
# ACSD-48059 : les commerçants ne peuvent pas enregistrer le *[!UICONTROL Match product by rule]* pour l’attribut categories

Le correctif ACSD-48059 corrige le problème en raison duquel les commerçants ne peuvent pas enregistrer le *[!UICONTROL Match product by rule]* pour l’attribut de catégories dans [!DNL Visual Merchandiser]. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.27 est installée. L’ID du correctif est ACSD-48059. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.5

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) >=2.3.7 &lt;2.4.7

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Les commerçants ne peuvent pas enregistrer *[!UICONTROL Match product by rule]* pour l’attribut de catégories dans [!DNL Visual Merchandiser].

<u>Procédure à suivre</u> :

1. Accédez à **[!UICONTROL Stores]** > **[!UICONTROL Configuration]** > **[!UICONTROL Catalog]** > **[!UICONTROL Visual Merchandiser]** > **[!UICONTROL Visible Attributes for Category Rules]**, ajoutez des catégories.
1. Accédez à Admin Adobe Commerce > **[!UICONTROL Catalog]** > **[!UICONTROL Categories]**.
   * Accédez à la section [!UICONTROL Products in Category].
   * Ajoutez une nouvelle condition *[!UICONTROL Match products by rule]* avec l’attribut categories .

<u>Résultats attendus</u> :

La catégorie a été enregistrée.

<u>Résultats réels</u> :

* Vous ne pouvez pas enregistrer la catégorie avec la nouvelle règle et la nouvelle condition.
* *Un problème s&#39;est produit lors de l&#39;enregistrement de la catégorie.* l&#39;erreur s&#39;affiche.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
