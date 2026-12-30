---
title: 'ACSD-52815 : le champ d’entrée du champ de quantité d’une source autre que celle par défaut ne prend en charge que 6 chiffres au maximum'
description: Appliquez le correctif ACSD-52815 pour résoudre le problème de performances d’Adobe Commerce où le champ d’entrée pour le champ de quantité d’une source non par défaut ne prend en charge que 6 chiffres au maximum, contrairement à 8 pour un stock par défaut.
feature: Inventory, Products
role: Admin
exl-id: d863af1f-8a7f-4a43-893e-54525ab68cd7
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 8dc0e58b-adf0-51bb-8db5-bb36e3e656fb
    internal-label: Inventory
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
source-wordcount: '356'
ht-degree: 0%
---
# ACSD-52815 : le champ d’entrée du champ de quantité d’une source autre que celle par défaut ne prend en charge que 6 chiffres au maximum

Le correctif ACSD-52815 corrige le problème où le champ d’entrée du champ de quantité d’une source non par défaut ne prend en charge que 6 chiffres au maximum, contrairement à 8 pour un stock par défaut. Ce correctif est disponible lorsque la version [!DNL Quality Patches Tool (QPT)] 1.1.35 est installée. L’ID du correctif est ACSD-52815. Notez que le problème est planifié pour être corrigé dans Adobe Commerce 2.4.7.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.5-p1

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.3.7 - 2.4.6-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Le champ de saisie du champ de quantité d’une source autre que celle par défaut ne prend en charge que 6 chiffres au maximum, contrairement à 8 pour un stock par défaut.

<u>Procédure à suivre</u> :

1. Créez un nouveau stock et une nouvelle source.
1. Créez un produit avec le nouveau stock source défini sur 123.
1. Vérifiez la quantité vendable (123).
1. Mettez à jour la quantité source sur 12345678.
1. Revérifier la quantité à vendre.

<u>Résultats attendus</u> :

La quantité commercialisable affiche le montant correct.

<u>Résultats réels</u> :

La quantité commercialisable est de 999999,9999.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] sortie : un nouvel outil permettant de mettre en libre-service des correctifs de qualité](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans la base de connaissances du support.
* [Vérifiez si un correctif est disponible pour votre problème Adobe Commerce en utilisant [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) dans le guide [!UICONTROL Quality Patches Tool].


Pour plus d’informations sur les autres correctifs disponibles dans QPT, consultez la section [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le guide [!DNL Quality Patches Tool].
