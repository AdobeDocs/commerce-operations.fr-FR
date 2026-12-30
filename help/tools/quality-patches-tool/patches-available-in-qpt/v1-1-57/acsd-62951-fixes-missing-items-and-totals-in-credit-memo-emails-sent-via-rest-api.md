---
title: 'ACSD-62951 : corrige les éléments et les totaux manquants dans les e-mails [!UICONTROL Credit Memo] envoyés via l’API REST'
description: Appliquez le correctif ACSD-62951 pour résoudre le problème d’Adobe Commerce où l’e-mail [!UICONTROL Credit Memo] est envoyé sans inclure les éléments de commande et les totaux.
feature: REST
role: Admin, Developer
exl-id: e0c6d4c1-ecaf-46e7-af2d-05a148970d71
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c4f010fa-1478-4300-a88d-706fbc036a7a
    internal-label: APIs and SDKs
subfeature_v2:
  - id: e0ca0e7a-9738-48d1-b98b-615468ab4aaf
    internal-label: REST API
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
source-wordcount: '304'
ht-degree: 0%
---
# ACSD-62951 : corrige les éléments et les totaux manquants dans les e-mails *[!UICONTROL Credit Memo]* envoyés via l’API REST

Le correctif ACSD-62951 corrige le problème d’envoi de l’e-mail [!UICONTROL Credit Memo] sans inclure les éléments de commande et les totaux. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.57 est installée. L’ID du correctif est ACSD-62951. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.8.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

Adobe Commerce (toutes les méthodes de déploiement) 2.4.5-p10

**Compatible avec les versions d’Adobe Commerce :**

Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

L&#39;e-mail *[!UICONTROL Credit Memo]* envoyé lorsqu&#39;un avoir est créé via l&#39;API REST `POST V1/order/:orderId/refund` n&#39;inclut pas les éléments de commande et les totaux.

<u>Procédure à suivre</u> :

1. Créez une commande avec n’importe quel produit.
1. Expédiez et facturez la commande. Assurez-vous que l’e-mail de facture est envoyé et qu’il inclut les détails du produit.
1. Générez un jeton d’administration à l’aide du client API.
1. Utilisez le jeton pour créer un avoir via l’API REST.
   1. Point d’entrée : `POST V1/order/:orderId/refund`
   1. Payload de requête :

      ```json
      {  
          "notify": true,  
          "items": [  
              {  
                  "order_item_id": 1,  
                  "qty": 1  
              }  
          ]  
      }  
      ```

<u>Résultats attendus</u> :

L’e-mail *[!UICONTROL Credit Memo]* doit inclure les éléments et totaux remboursés

<u>Résultats réels</u> :

L&#39;e-mail *[!UICONTROL Credit Memo]* ne contient aucun élément ou total, ce qui entraîne des informations incomplètes.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .


## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
