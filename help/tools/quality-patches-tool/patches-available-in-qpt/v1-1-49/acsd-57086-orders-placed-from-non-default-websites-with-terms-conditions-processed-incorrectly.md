---
title: 'ACSD-57086 : les commandes provenant de sites Web autres que ceux par défaut dont les conditions générales sont activées sont traitées de manière incorrecte'
description: Appliquez le correctif ACSD-57086 pour résoudre le problème d’Adobe Commerce en raison duquel les commandes passées à partir de sites web autres que ceux par défaut dont les conditions générales sont activées ne sont pas traitées correctement.
feature: Orders
role: Admin, Developer
exl-id: d9f2ef50-12c4-4a2d-b140-dfd0e8948fd3
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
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
source-wordcount: '493'
ht-degree: 3%
---
# ACSD-57086 : les commandes provenant de sites Web autres que ceux par défaut dont les conditions générales sont activées sont traitées de manière incorrecte

Le correctif ACSD-57086 corrige le problème en raison duquel les commandes passées à partir de sites Web autres que ceux par défaut dont les conditions générales sont activées ne sont pas traitées correctement. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.49 est installée. L’ID du correctif est ACSD-57086. Ce problème a été résolu dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.5-p5

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.3 - 2.4.6-p7

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Lors de l’utilisation d’une configuration multi-magasin avec traitement AsyncOrder, les commandes passées sur des sites web/magasins autres que le site web principal sont rejetées en raison de problèmes de gestion de l’étendue dans le code de client de la file d’attente.

<u>Procédure à suivre</u> :

1. Installez [!DNL RabbitMQ] et exécutez `bin/magento setup:upgrade` pour créer les files d’attente pour [!DNL RabbitMQ].
1. Configurez le traitement AsyncOrder avec :

   ```shell
   bin/magento setup:config:set --checkout-async 1
   ```

1. Créez un site web secondaire, un magasin et une vue de magasin.
1. Créez un produit partagé entre les deux sites web.
1. Activer les termes et conditions :
   1. Accédez à **[!UICONTROL Stores]** > **[!UICONTROL Configuration]** > **[!UICONTROL Sales]** > **[!UICONTROL Checkout]** > **[!UICONTROL Checkout Options]**.
   1. Définir *[!UICONTROL Enable Terms And Conditions]* sur *Oui*.
1. Configurez les conditions générales des deux sites web :
   1. Accédez à **[!UICONTROL Stores]** > **[!UICONTROL Terms And Conditions]** > **[!UICONTROL Add New Condition]**.
   1. Utilisez les paramètres suivants :
      * *[!UICONTROL Condition Name]* : *Tout*
      * *[!UICONTROL Status]*: *[!UICONTROL Enabled]*
      * *[!UICONTROL Applied]*: *[!UICONTROL Manually]*
      * *[!UICONTROL Store View]*: *[!UICONTROL Default Store View]*
   1. Créez une autre condition pour la deuxième vue de site web/magasin.
1. Modifiez le site web par défaut en accédant à **[!UICONTROL Stores]** > **[!UICONTROL All Stores]**. Cliquez sur le deuxième site web, vérifiez *[!UICONTROL Set as Default]* et enregistrez.
1. Effacez le cache avec :

   ```shell
   bin/magento cache:clear
   ```

1. Accédez à la vitrine et ajoutez un produit au panier. Passer en caisse et passer une commande (vous devriez voir une case à cocher à l&#39;étape du mode de paiement pour accepter les conditions générales).
1. Revenez à Admin après avoir passé la commande, puis redéfinissez le site web par défaut sur le site web principal d’origine et enregistrez.
1. Effacez le cache :

   ```shell
   bin/magento cache:clear
   ```

1. Exécutez la commande suivante pour démarrer le client de file d’attente :

   ```shell
   bin/magento queue:cons:start placeOrderProcessor
   ```

<u>Résultats attendus</u> :

La commande est exécutée ; elle n’est pas automatiquement rejetée.

<u>Résultats réels</u> :

Le statut de la commande est *rejeté* avec le commentaire suivant :

*La commande n&#39;a pas été passée. Tout d&#39;abord, acceptez les termes et conditions, puis essayez de passer à nouveau votre commande.*

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
