---
title: 'ACSD-64209 : le planificateur Cron récupère les devis négociables sans exclure les devis [!UICONTROL Ordered]'
description: Appliquez le correctif ACSD-64209 pour résoudre le problème d'Adobe Commerce où le planificateur cron récupère tous les devis négociables sans exclure ceux avec le statut [!UICONTROL Ordered], provoquant le déclenchement d'un ou de plusieurs e-mails.
feature: B2B, Communications
role: Admin, Developer
exl-id: 51ba0edc-ad0c-4e32-acd7-2337a62bff53
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: bb03f6c4-cab9-560e-9d02-5816e1808d17
    internal-label: Communications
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
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '375'
ht-degree: 0%
---
# ACSD-64209 : le planificateur Cron récupère les devis négociables sans exclure les devis [!UICONTROL Ordered]

Le correctif ACSD-64209 corrige le problème en raison duquel le planificateur cron récupère tous les devis négociables sans exclure ceux dont le statut est **[!UICONTROL Ordered]**, ce qui entraîne le déclenchement d’un ou de plusieurs e-mails. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.61 est installée. L’ID du correctif est ACSD-64209. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.8.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.7-p3

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.7-p4

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Le planificateur cron récupère tous les devis négociables sans exclure ceux avec le statut **[!UICONTROL Ordered]**, ce qui déclenche l’envoi d’un e-mail ou d’e-mails.

<u>Procédure à suivre</u> :


1. Dans la barre latérale *Admin*, accédez à **[!UICONTROL Stores]** > *[!UICONTROL Settings]* > **[!UICONTROL Configuration]** > **[!UICONTROL B2B Features]** et activez Entreprise et devis B2B.
1. Définir **[!UICONTROL Default Expiration Period]** sur *1* dans *Admin* > **[!UICONTROL Stores]** > *[!UICONTROL Settings]* > **[!UICONTROL Configuration]** > **[!UICONTROL Sales]** > **[!UICONTROL Quotes]** > **[!UICONTROL General]**.
1. Créez une société, activez-la et connectez-vous en tant qu’administrateur de société.
1. Ajoutez un produit au panier.
1. Demandez un devis.
1. Dans la barre latérale *Admin*, accédez à **[!UICONTROL Sales]** > **[!UICONTROL Quotes]**.
1. Select le devis créé, puis cliquez sur **[!UICONTROL Send]** pour le renvoyer à l&#39;acheteur.
1. Connectez-vous en tant qu’administrateur d’entreprise sur le storefront.
1. Select le devis et cliquez sur **[!UICONTROL Proceed to checkout]** pour terminer l&#39;achat.
1. Vérifiez que le statut du devis est **[!UICONTROL Ordered]** et qu&#39;aucune autre action n&#39;est possible sur le storefront.
1. Déclenchez la tâche cron `negotiable_quote_send_emails`.


<u>Résultats attendus</u> :

Étant donné que le devis a été commandé et qu’aucune autre action ne peut être entreprise, aucun e-mail concernant l’expiration du devis ne doit être envoyé.

<u>Résultats réels</u> :

Un e-mail *Le devis arrive bientôt à expiration*.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
