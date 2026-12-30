---
title: 'ACSD-66153 : la page renvoie une erreur 500 en raison d’une structure de disposition incorrecte mise en cache'
description: Appliquez le correctif ACSD-66153 pour résoudre le problème d’Adobe Commerce où une page renvoie un code d’erreur 500 en raison d’une structure de mise en page incorrecte mise en cache.
feature: Catalog Management
role: Admin, Developer
type: Troubleshooting
exl-id: 2d6f47cb-2244-40b6-b1b9-0d03f13adc43
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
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
source-wordcount: '307'
ht-degree: 0%
---
# ACSD-66153 : la page renvoie une erreur 500 en raison d’une structure de disposition incorrecte mise en cache

Le correctif ACSD-66153 corrige le problème où une page renvoie un code d’erreur 500 en raison d’une structure de mise en page incorrecte mise en cache. Ce correctif est disponible lorsque la version [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.69 est installée. L’ID du correctif est ACSD-66153. Notez que ce problème doit être résolu dans Adobe Commerce 2.4.9.

## Produits et versions concernés

**Le correctif est créé pour la version Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.5-p10

**Compatible avec les versions d’Adobe Commerce :**

* Adobe Commerce (toutes les méthodes de déploiement) 2.4.4 - 2.4.8-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problème

Une page renvoie une erreur 500 en raison d’une structure de disposition incorrecte mise en cache.

<u>Procédure à suivre</u> :

1. Installer `2.4-develop`.
1. Créez et installez un module personnalisé :
1.1 Ajoutez un bloc personnalisé à la disposition `catalog_category_view`.
1.1 Injectez `Magento\Framework\View\Result\Layout` dans le bloc personnalisé via son constructeur.
1. Créez la catégorie **[!UICONTROL shop]**.
1. Ouvrir **[!UICONTROL two terminal windows]** :
   1. **Terminal 1** : nettoyez en permanence le cache de disposition :

      ```shell
      for i in {1..200}; do
        bin/magento cache:clean layout
      done
      ```

   1. **Terminal 2** : simulez des requêtes simultanées sur la page de catégorie :

      ```shell
      for i in {1..200}; do
        curl -s -o /dev/null -w "Request $i: HTTP %{http_code}\n""http://your_magento_base_url/shop.html?req=$i"
      done
      ```

1. Certaines requêtes échouent de manière aléatoire avec un code d’état 500 et le `var/log/support_report.log` affiche l’erreur suivante :

   ```yaml
   report.CRITICAL: The element with the "root" ID wasn't found. Verify the ID and try again. [] []
   ```

<u>Résultats attendus</u> :

Toutes les requêtes renvoient 200 OK.

<u>Résultats réels</u> :

Certaines requêtes renvoient par intermittence une erreur de serveur interne 500.

## Application du correctif

Pour appliquer des correctifs individuels, utilisez les liens suivants en fonction de votre méthode de déploiement :

* Adobe Commerce ou Magento Open Source On-premise : [[!DNL Quality Patches Tool] > Utilisation &#x200B;](/help/tools/quality-patches-tool/usage.md) dans le guide [!DNL Quality Patches Tool].
* Adobe Commerce sur les infrastructures cloud : [Mises à niveau et correctifs > Appliquer des correctifs](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) dans le guide Commerce sur les infrastructures cloud .

## Lecture connexe

Pour en savoir plus sur [!DNL Quality Patches Tool], reportez-vous à :

* [[!DNL Quality Patches Tool] : outil en libre-service pour les correctifs de qualité &#x200B;](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) dans le guide des outils.
