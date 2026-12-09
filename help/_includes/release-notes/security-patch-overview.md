---
source-git-commit: 0fa8a885d45d7b1565461de3a74aa619f22fa988
workflow-type: tm+mt
source-wordcount: '482'
ht-degree: 0%
---
# À propos des versions des correctifs de sécurité Adobe Commerce

**Correctif de bug de sécurité** : changement de code logiciel qui résout un problème de sécurité identifié et fournit les résultats attendus dans une zone de produit affectée. Ces correctifs sont généralement rétrocompatibles.

**Amélioration de la sécurité** : amélioration logicielle ou modification de configuration visant à améliorer la sécurité de manière proactive au sein de l’application. Ces améliorations de sécurité permettent de gérer les risques de sécurité qui affectent la position de sécurité de l’application Adobe Commerce, mais peuvent être rétrocompatibles.

Grâce aux mises à jour de correctifs de sécurité, vous pouvez renforcer la sécurité de votre site sans appliquer d’autres correctifs de qualité et améliorations qui sont contenus dans une mise à jour complète de correctifs. Les versions des correctifs de sécurité sont ajoutées avec « -pN », où N est la version de correctif incrémentiel commençant par 1 (par exemple, 2.3.5-p1). Les versions de correctifs de sécurité peuvent également inclure des correctifs requis pour résoudre les problèmes critiques affectant l’application Adobe Commerce.

Les versions de correctifs de sécurité peuvent également inclure des modifications liées à la conformité requises pour s’assurer que l’application Adobe Commerce peut répondre aux exigences de conformité. Ces modifications peuvent introduire des modifications non rétrocompatibles et sont nécessaires pour s’assurer que toutes les lignes de version prises en charge restent conformes.

Chaque version de correctif de sécurité est basée sur la version complète antérieure du correctif. Il contient les correctifs de qualité et de sécurité de la version précédente du correctif ainsi que les correctifs de sécurité créés entre la version précédente complète du correctif et la version précédente du correctif de sécurité.

{{$include /help/_includes/release-notes/extended-support-policy-note.md}}

## Correctif de sécurité critique isolé

Un correctif de sécurité critique isolé est un correctif ciblé et non cumulatif qui contient une seule mise à jour de sécurité pour une vulnérabilité critique avec un score CVSS (Common Vulnerability Scoring System) élevé. À compter de janvier 2027, Adobe publiera ces correctifs tous les mois pour les lignes de publication dans la prise en charge standard ou étendue, mais uniquement lorsque de telles vulnérabilités existent. Vous pouvez les utiliser lorsque vous ne pouvez pas déployer immédiatement la version complète de `-pN`. Un correctif corrige uniquement la vulnérabilité spécifiée et ne remplace pas la mise à niveau vers la dernière version cumulative `-pN`. Elle s’applique uniquement à la version `-p` qui précède immédiatement pour la même ligne de version.

Pendant la période de transition de sécurité uniquement, Adobe Commerce 2.4.4 et 2.4.5 reçoivent des correctifs de sécurité isolés à la place. Adobe Commerce 2.4.6 reçoit les versions `-pN` de sécurité uniquement, sans nouveaux correctifs de qualité.

## Correctif de sécurité isolé

Les correctifs de sécurité isolés sont des fichiers de correctifs autonomes non cumulatifs qui incluent des correctifs pour une ou plusieurs vulnérabilités de sécurité uniquement, sans mises à jour de fonctionnalités supplémentaires ni modifications autres que de sécurité.


À compter de janvier 2027, Adobe publiera des correctifs de sécurité isolés uniquement pour Adobe Commerce 2.4.4 et 2.4.5, après que chaque ligne de version aura atteint sa [période de transition de sécurité uniquement](/help/release/lifecycle-policy.md#security-only-transitional-period). Les lignes de version de la prise en charge standard ou étendue recevront à la place des versions mensuelles cumulatives des correctifs de sécurité. Vous trouverez des informations détaillées sur les vulnérabilités dans le bulletin de sécurité associé, qui contient un lien vers un article de la base de connaissances (Base de connaissances) contenant des instructions pour l’application du correctif et des informations supplémentaires.

Pour appliquer un correctif de sécurité isolé, les clients doivent disposer de la dernière version du correctif de sécurité (la dernière version `-p`) pour leur ligne de version, car les correctifs de sécurité isolés sont testés exclusivement par rapport à cette version.

Consultez les [Bulletins et conseils de sécurité d’Adobe](https://www.adobe.com/trust/security/bulletins-and-advisories.html) pour consulter les dernières mises à jour de sécurité disponibles pour Adobe Commerce.
