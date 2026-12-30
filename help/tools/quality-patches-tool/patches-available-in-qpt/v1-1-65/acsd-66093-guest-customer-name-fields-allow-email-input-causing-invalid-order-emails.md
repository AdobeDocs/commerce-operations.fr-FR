---
title: 'ACSD-66093 : les champs de nom du client invité autorisent la saisie d’e-mails, ce qui entraîne des e-mails de commande non valides'
description: Appliquez le correctif ACSD-66093 pour résoudre le problème d’Adobe Commerce en raison duquel il est possible de saisir des adresses e-mail dans les champs Client invité **[!UICONTROL First Name]** et **[!UICONTROL Last Name]** et d’envoyer des e-mails de confirmation de commande non valides.
feature: Checkout
role: Admin, Developer
type: Troubleshooting
exl-id: 30790492-330e-4810-8069-fce87b40ebb2
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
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
source-wordcount: '326'
ht-degree: 0%
---
# ACSD-66093 : les champs de nom du client invité autorisent la saisie d’e-mails, ce qui entraîne des e-mails de commande non valides

Le correctif ACSD-66093 corrige le problème où les adresses e-mail pouvaient être saisies dans les champs **[!UICONTROL First Name]** et **[!UICONTROL Last Name]** du client invité, ce qui entraînait des e-mails de confirmation de commande non valides. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.65 est installée. L’ID du correctif est ACSD-66093. Notez que le problème a été résolu dans Adobe Commerce 2.4.8.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.5-p11

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.7-p5

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Des adresses e-mail ont pu être saisies dans les champs **[!UICONTROL First Name]** et **[!UICONTROL Last Name]** du client invité, ce qui a entraîné la création d’e-mails de confirmation de commande non valides.

<u>Procédure à suivre</u> :

1. Ajoutez des produits au panier en tant que client invité.
2. Accédez au passage en caisse.
3. Renseignez l’adresse e-mail avec « test1@gmail.co ».
4. Remplissez **[!UICONTROL First Name]** avec « <test2@gmail.co> ».
5. Remplissez **[!UICONTROL Last Name]** avec « <test3@gmail.co> ».
6. Renseignez les autres champs obligatoires.
7. Passer une commande.

<u>Résultats attendus</u> :

Des messages de validation devraient s’afficher indiquant que les champs **[!UICONTROL First Name]** et **[!UICONTROL Last Name]** ne sont pas valides, car le prénom *n’est pas valide. et le nom n&#39;est pas valide !* et la commande ne doit pas être passée.

<u>Résultats réels</u> :

La commande est passée.
Les champs **[!UICONTROL First Name]** et **[!UICONTROL Last Name]** sont enregistrés tels qu’ils ont été saisis.
Un e-mail de confirmation de commande est envoyé aux trois adresses e-mail : test1@gmail.co, test2@gmail.co et test3@gmail.co.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
