---
title: 'Présentation : [!DNL Quality Patches Tool] (QPT) v1.1.62'
description: Cette sous-section fournit une description détaillée des problèmes résolus par les correctifs disponibles dans [!DNL Quality Patches Tool] (QPT) v1.1.62.
feature: Tools and External Services
role: Admin, Developer
exl-id: be8ffedc-b589-4a30-ba9a-eed705696825
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 125c1f49-aefd-5f34-a252-288937f95f6b
    internal-label: Marketing Tools
subfeature_v2:
  - id: 618ab558-d6ad-5352-99d6-d5702c6fdf80
    internal-label: Tools and External Services
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 0c13885f16ac339066198329f38d5c5e2d4a06d1
workflow-type: tm+mt
source-wordcount: '238'
ht-degree: 0%
---
# Présentation : [!DNL Quality Patches Tool] (QPT) v1.1.62

Cette sous-section fournit une description détaillée des problèmes résolus par les correctifs disponibles dans [!DNL Quality Patches Tool] (QPT) v1.1.62.

QPT v1.1.62 comprend les correctifs suivants :

1. **ACSD-63406** : corrige le problème en raison duquel les guillemets persistants expirés ne sont effacés par aucune tâche cron lors de l’exécution de la tâche cron `persistent_clear_expired`.
1. **ACSD-63520** : correction d’un problème en raison duquel les images ajoutées via **[!UICONTROL Configurations]** dans le panneau d’administration ne respectent pas la limite de taille de chargement maximale.
1. **ACSD-64523** : corrige le problème en raison duquel de nouveaux produits pouvaient être créés sans nom via le processus d’importation (via l’administration ou l’API), ce qui entraînait une interruption de l’interface d’administration et des produits non valides.
1. **ACSD-64532** : corrige le problème en raison duquel une variable ENV définie sur *false* est traitée comme une chaîne *false* au lieu d’une valeur booléenne false.
1. **ACSD-64592** : correction du problème en raison duquel le lien de réclamation figurant dans l’e-mail pour une carte-cadeau dans les magasins non par défaut redirigeait toujours la réclamation de la carte-cadeau vers le site web par défaut.
1. **ACSD-65164** : corrige le problème où le message d&#39;erreur *Certaines des options d&#39;élément sélectionnées ne sont actuellement pas disponibles* lors de la réorganisation d&#39;un produit configurable avec une seule option personnalisée de case à cocher sélectionnée.
1. **ACSD-64732** : corrige le problème en raison duquel les contrôleurs tiers n’étaient pas correctement mis en cache avec les segments des clients.

Utilisez le menu à gauche pour accéder à une page de correctif spécifique.
