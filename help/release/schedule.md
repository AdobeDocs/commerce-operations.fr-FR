---
title: Calendrier de publication des correctifs
description: Découvrez quand Adobe prévoit de publier des correctifs de sécurité mensuels, des correctifs de sécurité critiques isolés et d’autres correctifs pour chaque ligne de version d’Adobe Commerce prise en charge.
exl-id: ae1e09cd-966f-44a3-9e4d-b90bb838429d
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 9fc4df3f46ed65affd2994085f784a795bd3b35d
workflow-type: tm+mt
source-wordcount: '1027'
ht-degree: 4%
---

# Calendrier de publication des correctifs

Adobe s’efforce en permanence de trouver le bon équilibre entre la simplification et la prévisibilité des mises à niveau de produits et l’accélération des améliorations pour les utilisateurs précoces (voir [politique de création de versions](versioning-policy.md)).

L’objectif de cette planification est de fournir des dates pour lesquelles Adobe prévoit d’annoncer la publication de [correctifs](versioning-policy.md#patch-release) pour chaque ligne de version prise en charge de l’application principale Adobe Commerce PHP. Les versions de correctifs sont l’occasion de mettre à niveau la base de code principale pour garantir la sécurité, la fiabilité et les performances de votre plateforme.

>[!NOTE]
>
>Pour en savoir plus sur les nouvelles fonctionnalités, l’infrastructure cloud et les versions d’extensibilité, consultez la documentation de la version [Adobe Commerce Services](https://experienceleague.adobe.com/fr/docs/commerce/user-guides/release-information/release-notes-all).

Outre les correctifs de qualité, de sécurité et bêta planifiés répertoriés sur cette page, Adobe permet d’accéder à [correctifs individuels](versioning-policy.md#individual-patch) par le biais de l’[outil de correctifs de qualité](../tools/quality-patches-tool/usage.md). Cet outil vous permet d’appliquer, d’annuler et d’afficher des informations générales sur tous les correctifs individuels disponibles pour la version installée d’Adobe Commerce.

Les versions des correctifs Adobe Commerce sont publiées conformément aux directives suivantes :

- **Correctifs de sécurité critiques isolés**— À compter de janvier 2027, Adobe publiera [correctifs de sécurité critiques isolés](versioning-policy.md#isolated-critical-security-fix) tous les mois pour les lignes de version dans la prise en charge standard ou étendue. Adobe n’émettra ces correctifs **que dans les mois qui suivent lorsque des vulnérabilités critiques avec un score CVSS (Common Vulnerability Scoring System) élevé devront être corrigées**. Aucun correctif de sécurité critique isolé ne sera publié dans les mois qui suivent sans de telles vulnérabilités. Pour que les vulnérabilités critiques puissent être corrigées aussi rapidement que possible, Adobe publie ces correctifs isolés en plus des versions « -p » de sécurité cumulatives. Les clients peuvent les appliquer rapidement pour obtenir une protection temporaire tout en préparant l&#39;installation de la version de sécurité cumulative complète.

- **Correctif de sécurité isolé**— À compter de janvier 2027, les [correctifs de sécurité individuels non cumulatifs](versioning-policy.md#isolated-security-patch) seront publiés uniquement pour Adobe Commerce 2.4.4 et 2.4.5 pendant leurs [périodes de transition de sécurité uniquement](lifecycle-policy.md#security-only-transitional-period) respectives, après la fin de la prise en charge étendue. Ces correctifs fournissent des correctifs de sécurité limités et n’incluent pas de correctifs de qualité. Les clients doivent disposer de la dernière version du correctif de sécurité (la dernière version `-p`) pour leur ligne de version, car les correctifs de sécurité isolés sont testés exclusivement par rapport à cette version.

- **Correctifs de sécurité**—À compter de janvier 2027, [les correctifs de sécurité](versioning-policy.md#security-patch-release) (`-p` versions) sont publiés mensuellement pour toutes les lignes de version d’Adobe Commerce dans la [prise en charge standard ou étendue](lifecycle-policy.md). Ces correctifs cumulatifs incluent tous les correctifs de sécurité, de conformité et de qualité précédemment publiés pour la ligne de version applicable. Pour garantir la correction rapide des vulnérabilités critiques, Adobe publie des correctifs de sécurité critiques isolés en plus des correctifs de sécurité cumulatifs, le cas échéant.

- **Correctif**—Un [correctif](versioning-policy.md#patch-release) complet pour la ligne de version Adobe Commerce 2.4.x LTS (période de prise en charge de 3 ans) est publié chaque année.


- **Correctifs Beta**—Un [correctif bêta](versioning-policy.md#beta-patch-release) pour la ligne de version Adobe Commerce 2.4.x LTS est publié chaque année.

Voir les calendriers suivants pour plus de détails. Les versions au titre de la politique existante suivent le calendrier 2026. Aucun correctif de sécurité isolé n’a été publié en novembre ou décembre 2026. Le calendrier 2027 affiche la cadence mensuelle `-pN` qui commence en janvier 2027.

>[!BEGINTABS]

>[!TAB 2026]

<!-- The draw.io source for the following image is located here: /help/assets/release/release-calendar.drawio -->

![Calendrier des versions d&#39;Adobe Commerce 2026 affichant les correctifs de sécurité et les correctifs de sécurité isolés par mois, sans correctifs de sécurité isolés publiés en novembre ou décembre. Un tableau contenant les mêmes informations suit.](../assets/release/release-calendar.png)

+++Afficher le calendrier 2026 sous forme de tableau

| Date de publication | Libération | Correctifs de sécurité | Correctifs de sécurité isolés |
| --- | --- | --- | --- |
| janvier | Aucune | Aucune | Aucune version publiée |
| février | Aucune | Aucune | Aucune version publiée |
| 10 mars | 2.4.9-bêta1 | 2.4.8-p4, 2.4.7-p9, 2.4.6-p14, 2.4.5-p16, 2.4.4-p17 | Aucune |
| 14 avril | Aucune | Aucune | Aucune version publiée |
| 12 mai | 2.4.9 | 2.4.8-p5, 2.4.7-p10, 2.4.6-p15, 2.4.5-p17, 2.4.4-p18 | Aucune |
| 9 juin | Aucune | Aucune | Aucun planifié |
| 14 juillet | Aucune | Aucune | 2.4.9, 2.4.8, 2.4.7, 2.4.6, 2.4.5, 2.4.4 |
| 11 août | Aucune | Aucune | 2.4.9, 2.4.8, 2.4.7, 2.4.6, 2.4.5, 2.4.4 |
| 8 septembre | Aucune | Aucune | 2.4.9, 2.4.8, 2.4.7, 2.4.6, 2.4.5, 2.4.4 |
| 13 octobre | 2.4.10-alpha | Aucune | 2.4.9, 2.4.8, 2.4.7, 2.4.6, 2.4.5, 2.4.4 |
| 10 novembre | Aucune | Aucune | Aucun correctif de sécurité isolé n&#39;a été publié. |
| 8 décembre | Aucune | Aucune | Aucun correctif de sécurité isolé n&#39;a été publié. |

+++

>[!TAB 2027]

<!-- The draw.io source for the following image is located here: /help/assets/release/release-calendar-2027.drawio -->

![Calendrier des versions d’Adobe Commerce 2027 présentant les correctifs de sécurité mensuels, les correctifs de sécurité critiques isolés facultatifs et les correctifs de sécurité isolés pour les versions 2.4.4 et 2.4.5. Un tableau contenant les mêmes informations suit.](../assets/release/release-calendar-2027.png)

>[!NOTE]
>
>Adobe Commerce `2.4.6-p24` en septembre et `2.4.6-p25` en octobre sont des versions de sécurité uniquement et ne fournissent pas de nouveaux correctifs de qualité. La période de transition concernant uniquement la sécurité dans la version 2.4.6 s’étend du 1er septembre 2027 au 31 mai 2028.

+++Afficher le calendrier 2027 sous forme de tableau

Des correctifs de sécurité critiques isolés peuvent être publiés le cas échéant pour les lignes de version dans la prise en charge standard ou étendue.

| Date de publication | Libération | Correctifs de sécurité | Correctifs de sécurité isolés | Correctifs de sécurité critiques isolés |
| --- | --- | --- | --- | --- |
| 12 janvier | Aucune | 2.4.9-p1, 2.4.8-p6, 2.4.7-p11, 2.4.6-p16 | 2.4.5, 2.4.4 | Le cas échéant |
| 8 février | Aucune | 2.4.9-p2, 2.4.8-p7, 2.4.7-p12, 2.4.6-p17 | 2.4.5, 2.4.4 | Le cas échéant |
| 9 mars | Aucune | 2.4.9-p3, 2.4.8-p8, 2.4.7-p13, 2.4.6-p18 | 2.4.5, 2.4.4 | Le cas échéant |
| 13 avril | 2.4.10-beta1 | 2.4.9-p4, 2.4.8-p9, 2.4.7-p14, 2.4.6-p19 | 2.4.5, 2.4.4 | Le cas échéant |
| 11 mai | Aucune | 2.4.9-p5, 2.4.8-p10, 2.4.7-p15, 2.4.6-p20 | 2.4.5, 2.4.4 | Le cas échéant |
| 8 juin | 2.4.10 | 2.4.9-p6, 2.4.8-p11, 2.4.7-p16, 2.4.6-p21 | Aucune | Le cas échéant |
| 13 juillet | Aucune | 2.4.10-p1, 2.4.9-p7, 2.4.8-p12, 2.4.7-p17, 2.4.6-p22 | Aucune | Le cas échéant |
| 10 août | Aucune | 2.4.10-p2, 2.4.9-p8, 2.4.8-p13, 2.4.7-p18, 2.4.6-p23 | Aucune | Le cas échéant |
| 14 septembre | Aucune | 2.4.10-p3, 2.4.9-p9, 2.4.8-p14, 2.4.7-p19, 2.4.6-p24 | Aucune | Le cas échéant |
| 12 octobre | Aucune | 2.4.10-p4, 2.4.9-p10, 2.4.8-p15, 2.4.7-p20, 2.4.6-p25 | Aucune | Le cas échéant |
| 9 novembre | Aucune | Aucune | Aucune | Le cas échéant |
| 14 décembre | Aucune | Aucune | Aucune | Le cas échéant |

+++

>[!ENDTABS]

>[!NOTE]
>
>Les correctifs de prise en charge étendue sont disponibles uniquement pour les clients Adobe Commerce sur les lignes de version de la prise en charge étendue. À compter de janvier 2027, les correctifs de sécurité isolés ne seront disponibles que pour les clients Adobe Commerce sur les lignes de version au cours de la [période de transition de sécurité uniquement](lifecycle-policy.md#security-only-transitional-period).

## Canaux de notification de publication

Adobe informe ses clients des nouvelles versions de correctifs par le biais des canaux suivants :

- [Bulletins et conseils de sécurité Adobe](https://www.adobe.com/trust/security/bulletins-and-advisories.html)
- E-mail
- Alertes intégrées au produit

>[!NOTE]
>
> Pour connaître les dates de publication de chaque version mineure, correctif ou de sécurité, ainsi que les dates de fin de la prise en charge standard, consultez [Versions publiées](/help/release/versions.md).
