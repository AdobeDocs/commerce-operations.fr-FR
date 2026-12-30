---
title: 'ACSD-61845 : une erreur se produit pour les requêtes avec en-tête d’acceptation text/html'
description: Appliquez le correctif ACSD-61845 pour résoudre le problème d’Adobe Commerce où l’envoi d’une requête HTTP avec uniquement un en-tête Accept *text/html* provoque une erreur 500, avec les modules B2B installés.
feature: B2B
role: Admin, Developer
exl-id: 6fa6c3ff-bb45-4b9e-afd4-95692acb0a90
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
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
source-wordcount: '297'
ht-degree: 0%
---
# ACSD-61845 : une erreur se produit pour les requêtes avec l’en-tête *text/html* accept

Le correctif ACSD-61845 corrige le problème où une requête HTTP avec uniquement un en-tête *text/html* accept provoque une erreur 500 en raison d’incohérences de type de média dans la gestion des réponses. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.54 est installée. L’ID du correctif est ACSD-61845. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.8.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.7-p1

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.7-p1 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Lors de l’envoi d’une requête HTTP avec uniquement *text/html* dans l’en-tête Accept , une erreur 500 se produit en raison d’une incohérence dans la configuration du type de média.

<u>Conditions Préalables</u> :

Les modules B2B sont installés et activés.

<u>Procédure à suivre</u> :

1. Envoyez une requête avec uniquement *text/html* dans l’en-tête accept, comme suit :

   ```shell
   curl -I --header "Accept: text/html, text/plain" http://<hostname>/pub/
   ```

<u>Résultats attendus</u> :

La page est renvoyée avec un code d&#39;état *200*.

<u>Résultats réels</u> :

Une erreur 500 est renvoyée, avec le message d’erreur suivant dans le `exception.log` :

```text
Magento\Framework\Webapi\Exception: Server cannot match any of the given Accept HTTP header media type(s) from the request: "text/html" with media types from the config of response renderer. in vendor/magento/framework/Webapi/Rest/Response/RendererFactory.php:84
```

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

[[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
