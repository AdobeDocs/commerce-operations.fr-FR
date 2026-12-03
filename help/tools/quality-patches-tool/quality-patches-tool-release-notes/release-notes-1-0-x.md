---
title: Notes de mise à jour de l’outil de correctifs de qualité version 1.0.3-1.0.26
description: Découvrez les correctifs disponibles pour Adobe Commerce et les problèmes qu’ils résolvent.
type: Troubleshooting
autotag-review: '2026-05-29T17:40:45.034Z'
TQID: 'https://experienceleague.adobe.com/HHiR-UPHRK-dZCKE9L6H1bfm4hykrOgYsBm-XJv8zyE'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 869b216eb9aa41d61dccc2c4cfa2cb65e24212dc
workflow-type: tm+mt
source-wordcount: '5402'
ht-degree: 0%
---
# Notes de mise à jour de l’outil de correctifs de qualité version 1.0.3-1.0.26

Le [[!DNL Quality Patches Tool]](https://github.com/magento/quality-patches) fournit des correctifs individuels développés par Adobe et la communauté Magento Open Source. Il vous permet d’appliquer, d’annuler et d’afficher des informations générales sur tous les correctifs individuels disponibles pour la version installée d’Adobe Commerce. Vous pouvez appliquer des correctifs à des projets Adobe Commerce et Magento Open Source, quelle que soit la personne qui les a développés. Par exemple, vous pouvez appliquer un correctif développé par la communauté aux projets Adobe Commerce.

>[!INFO]
>
>Voir [Application de correctifs](https://experienceleague.adobe.com/docs/commerce-operations/tools/quality-patches-tool/usage.html?lang=fr#apply-individual-patches) pour obtenir des instructions sur l’application de correctifs à vos projets Adobe Commerce. Voir [[!DNL Quality Patches Tool] : Rechercher des correctifs](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=fr) dans le Guide de mise à jour logicielle pour consulter une liste complète des correctifs publiés.

>[!INFO]
>
>Pour plus d’informations sur [!DNL quality patches] créé par la communauté pour Magento Open Source, consultez les [notes de mise à jour](https://github.com/magento/quality-patches/blob/master/community-release-notes.md).

## v1.0.26 {#v1-0-26}

* **MDVA-38468** (*pour Adobe Commerce >=2.3.2 &lt;=2.3.5-p2*) - Corrige l’erreur lors de l’enregistrement des pages CMS : *Un élément avec le même ID PAGE_ID existe déjà*.
* **MDVA-34680** (*pour Adobe Commerce >=2.3.6 &lt;=2.3.7 || >=2.4.1 &lt;2.4.3*) - Correction du problème en raison duquel l’heure de création du compte client n’est pas filtrée correctement dans la grille des clients.
* **MDVA-37068** (*pour Adobe Commerce >=2.3.1 &lt;2.4.4*) - Corrige le problème où le taux de taxe incorrect s’affiche lorsque le panier comporte uniquement des produits virtuels.
* **MDVA-38608** (*pour Adobe Commerce >=2.3.0 &lt;2.4.3*) - Corrige le problème où les tables temporaires ne sont pas supprimées lorsque la réindexation n’est pas terminée avec succès.
* **MDVA-38308** (*pour Adobe Commerce >=2.3.5 &lt;=2.3.6-p1 || >=2.4.0 &lt;=2.4.1-p1 || >=2.4.2 &lt;2.4.4*) - Corrige les problèmes liés à l’ajout de vidéos [!DNL Vimeo] aux produits.

## v1.0.25 {#v1-0-25}

* **MDVA-37916** (*pour Adobe Commerce >=2.3.6 &lt;2.4.3*) - Résout le problème où le client n’est pas redirigé vers la page de confirmation de paiement lors de l’utilisation de la méthode [!DNL Paypal Payment Advanced].
* **MDVA-37082** (*pour Adobe Commerce >=2.3.0 &lt;2.4.3*) - Corrige le problème lors de l’enregistrement du stock personnalisé de produits groupés, ce qui entraîne la rupture de stock du produit dans le serveur frontal.
* **MDVA-36572** (*pour Adobe Commerce >=2.3.5 &lt;2.4.3*) - Corrige le problème lorsque les mises à jour des avoirs ne provoquent plus de mises à jour en double des réservations de produits dans la base de données.
* **MDVA-38132** (*pour Adobe Commerce >=2.3.3 &lt;2.4.3*) - Corrige le problème lorsque le panneau d’administration est inatteignable en raison d’une erreur *trop de redirections*.
* **MDVA-38270** (*pour Adobe Commerce >=2.4.1 &lt;2.4.3*) - Corrige le problème en raison d’informations de carte cadeau manquantes dans le total de la commande dans GraphQL.

## v1.0.24 {#v1-0-24}

* **MDVA-37779** (*pour Adobe Commerce >=2.4.2 &lt;=2.4.4*) - Corrige le problème lié à l’ajout d’un produit configurable au panier via GraphQL lorsque l’ID du site web ne correspond pas à l’ID du magasin.
* **MDVA-36832** (*pour Adobe Commerce >=2.3.4 &lt;=2.4.2-p1*) - Correction du problème de duplication des images sur les pages lorsque la largeur d’affichage est de 768 px.
* **MDVA-37874** (*pour Adobe Commerce >=2.3.6 &lt;=2.3.7 || >=2.4.1 &lt;=2.4.2-p1*) - Corrige le problème où *Le montant de remise fixe pour l’ensemble du panier* est appliqué de manière incorrecte à un produit groupé contenant plusieurs options.
* **MDVA-37913** (*pour Adobe Commerce >=2.3.0 &lt;=2.4.0-p1*) - Corrige le problème où les liens téléchargeables disparaissent si le produit téléchargeable est mis à jour via l’API.
* **MDVA-34330** (*pour Adobe Commerce >=2.3.1 &lt;=2.4.2-p1*) - Corrige le problème en raison duquel les commandes de la grille Commandes ne sont pas filtrées selon le fuseau horaire de l’administrateur.

## v1.0.23 {#v1-0-23}

* **MDVA-37478** (*pour Adobe Commerce >=2.3.0 &lt;=2.3.7*) - Corrige le problème où Adobe Commerce renvoie une erreur lors de la création d’une facture partielle pour les commandes passées avec le mode de paiement *Paiement sur le compte* via l’API REST.
* **MDVA-37362** (*pour Adobe Commerce >=2.3.4 &lt;=2.4.2-p1*) - Corrige le problème où les valeurs d’option de produit configurables et les valeurs d’attribut de variante étaient vides dans la réponse GraphQL.
* **MDVA-37288** (*pour Adobe Commerce 2.4.2*) - Correction du problème en raison duquel des prix de niveau incorrects étaient renvoyés après une demande de GraphQL.
* **MDVA-37225** (*pour Adobe Commerce >=2.4.1 &lt;=2.4.2-p1*) - Corrige le problème en raison duquel le processus de chargement est bloqué lors de la création rapide d’une commande lorsqu’il existe une valeur entière dans les SKU importés.
* **MDVA-37224** (*pour Adobe Commerce >=2.3.3 &lt;=2.4.2-p1*) - Corrige le problème en raison duquel les clients ne peuvent pas payer de devis négociable avec [!DNL PayFlow Pro] avec un autre produit du panier.
* **MDVA-36286** (*pour Adobe Commerce >=2.3.6 &lt;=2.4.2-p1*) - Corrige le problème en raison duquel l’aperçu du widget Produits de Page Builder se rompt si le même SKU occupe une position différente dans les sous-catégories.
* **MDVA-30186** (*pour Adobe Commerce >=2.3.4 &lt;=2.3.5-p2, >=2.4.0 &lt;=2.4.0-p1, >=2.4.2 &lt;=2.4.2-p1*) - Corrige le problème où les options d’attribut sont triées par valeur d’option au lieu du nombre d’éléments d’attribut dans la réponse GraphQL.

## v1.0.22 {#v1-0-22}

* **MDVA-36718** (*pour Adobe Commerce >=2.3.0 &lt;=2.4.2*) - Corrige le problème où les anciennes options personnalisées restent après avoir été modifiées via l’API.
* **MDVA-35773** (*pour Adobe Commerce >=2.3.6 &lt;=2.3.6-p1 || >=2.4.1 &lt;=2.4.2*) - Corrige le problème en raison duquel le total général n’est pas indiqué comme zéro sur la facture pour les commandes avec une remise de 100 %.
* **MDVA-36833** (*pour Adobe Commerce 2.4.2*) - Correction du problème en raison duquel les résultats de recherche affichaient un nombre aléatoire de produits par page après l’exclusion de certains produits du catalogue partagé.
* **MDVA-37182** (*pour Adobe Commerce >=2.4.1 &lt;=2.4.2*) - Corrige le problème d’obtention de résultats de recherche incorrects dans [!DNL Elasticsearch] version 6 et version 7.
* **MDVA-36253** (*pour Adobe Commerce >=2.4.0 &lt;=2.4.1-p1*) - Corrige le problème d’affichage d’un sous-total incorrect dans le mini panier après la suppression d’un élément.
* **MDVA-36853** (*pour Adobe Commerce 2.4.2*) - Correction du problème en raison duquel aucune image n’apparaît lors du chargement de galeries de médias volumineuses.

## v1.0.21 {#v1-0-21}

* **MDVA-34665** (*pour Adobe Commerce >=2.3.4 &lt;=2.3.4-p2*) - Corrige le problème lié aux produits groupés manquants sur les pages de catégorie.
* **MDVA-36615** (*pour Adobe Commerce 2.4.2*) - Correction d’un problème lié à un nombre de produits incorrect dans la grille de produits de l’administrateur.
* **MDVA-36464** (*pour Adobe Commerce >=2.4.0 &lt;=2.4.2*) - Corrige le problème en raison duquel la configuration de notification par e-mail ne fonctionne pas au niveau de la vue du magasin.
* **MDVA-36138** (*pour Adobe Commerce ^2.3.2*) - Correction d’un problème en raison duquel le prix d’expédition n’est pas ajusté et le prix d’expédition complet est affiché aux clients si tous les articles du panier ne sont pas éligibles à la règle de panier d’expédition gratuit.
* **MDVA-36424** (*pour Adobe Commerce >=2.3.0 &lt;=2.3.3-p1 || >=2.0.0 &lt;2.2.0*) - Correction du problème en raison duquel les images multimédia jointes aux éléments du générateur de page disparaissent lorsque le contenu est modifié à plusieurs reprises si l’URL de base du serveur principal est différente de l’URL de base du storefront.
* **MDVA-35984** (*pour Adobe Commerce ^2.4.0*) - Correction d’un problème lié à une quantité de produit et à une quantité vendables incorrectes après la création de plusieurs expéditions simultanées pour le même produit.

## v1.0.20 {#v1-0-20}

* **MDVA-36170** (*pour Adobe Commerce >=2.3.4 &lt;2.4.2*) - Correction du problème en raison duquel la requête GraphQL n’est pas mise en cache à l’aide de la balise de cache de catégorie.
* **MDVA-33168** (*pour Adobe Commerce >=2.3.3 &lt;2.4.2*) - Corrige le problème lors de la mise à jour d’un attribut de produit via l’API tous les autres attributs passent à une valeur vide.
* **MDVA-19640** (*pour Adobe Commerce >=2.3.0*) - Corrige le problème en raison duquel [!DNL Advanced Reporting] n’affiche aucune donnée.
* **MDVA-11189** (*pour Adobe Commerce >=2.3.0 &lt;2.3.5*) - Corrige le problème lorsque, après avoir importé un fichier CSV pour mettre à jour le stock de produits, les lignes du tableau `cataloginventory_stock` sont supprimées.
* **MDVA-26639** (*pour Adobe Commerce >=2.3.3-p1 &lt;2.3.6*) - Corrige le problème en raison duquel, si un nouveau modèle d’e-mail de confirmation de commande est créé, les éléments de commande sont manquants dans l’e-mail de commande.
* **MDVA-15546** (*pour Adobe Commerce >=2.3.0*) - Correction du problème où, après la création d’une commande, un *entity_id de colonne où la clause est ambiguë* s’affiche dans le journal des exceptions.
* **MDVA-21095** (*pour Adobe Commerce >=2.3.0 &lt;2.3.5*) - Corrige le problème lorsqu’une requête `INSERT INTO search_tmp` ne se termine pas après la mise à jour en masse de la valeur d’attribut.
* **MDVA-23845** (*pour Adobe Commerce >=2.3.2-p2 &lt;2.3.5*) - Corrige le problème en raison duquel les modèles d’e-mail ne peuvent pas être prévisualisés une fois que la minimisation de JavaScript est activée.
* **MDVA-22026** (*pour Adobe Commerce >=2.3.2 &lt;2.3.4*) - Corrige le problème d’échec de l’importation de produits à partir d’un fichier CSV, y compris des images provenant d’URL externes.
* **MDVA-22383** (*pour Adobe Commerce >=2.3.0 &lt;2.3.4*) - Corrige le problème où l’enregistrement d’un produit prend beaucoup de temps et les sauts de page.
* **MC-41359** (*pour Adobe Commerce >=2.3.6-p1 &lt;2.3.7, >=2.4.2 &lt;2.4.3*) - Corrige le problème de paramètres de cookie SameSite incorrects.

## v1.0.19 {#v1-0-19}

* **MDVA-33614** (*pour Adobe Commerce 2.4.1*) - Correction du problème en raison duquel Page Builder renvoie l’erreur suivante : *Une erreur s’est produite lors du démarrage de Page Builder. Veuillez consulter votre contact d&#39;assistance technique.*
* **MDVA-35356** (*pour Adobe Commerce >=2.3.0 &lt;2.4.3*) - Corrige le problème de retour de crédit de magasin incorrect après l’annulation de la commande partiellement facturée.
* **MDVA-33289** (*pour Adobe Commerce >=2.4.0 &lt;2.4.3*) - Corrige le problème d’affichage du code JavaScript brut dans l’interface utilisateur de l’adresse de facturation lors du passage en caisse si [!DNL Google Tag Manager] est activé.
* **MDVA-35982** (*pour Adobe Commerce >=2.3.0 &lt;2.4.3*) - Corrige le problème en raison duquel les utilisateurs administrateurs limités à un site web spécifique ne peuvent pas créer d’expédition pour la commande passée sur le même site web.
* **MDVA-35155** (*pour Adobe Commerce >=2.3.0 &lt;2.3.6*) - Corrige le problème en raison duquel il est impossible d’acheter un produit groupé si le titre de l’option a été modifié.
* **MDVA-35910** (*pour Adobe Commerce >=2.4.1 &lt;2.4.3*) - Corrige le problème en raison duquel il est impossible de créer un compte client après la désactivation de la fonctionnalité Connexion en tant que client.
* **MDVA-34474** (*pour Adobe Commerce >=2.3.0 &lt;2.4.3*) - Corrige le problème lié à l’ajout d’un produit à la liste de demandes à l’aide de l’API.
* **MDVA-34591** (*pour Adobe Commerce >=2.3.0 &lt;2.4.3*) - Corrige le problème en calculant une remise de règle de panier incorrecte pour *La remise Qté maximale est appliquée à* et *l’étape Qté de remise (Acheter X)*.
* **MDVA-33704** (*pour Adobe Commerce >=2.4.0 &lt;2.4.3*) - Corrige le problème en raison duquel l’option d’expédition *En magasin retrait* n’apparaît pas, bien qu’elle soit configurée pour être disponible.
* **MDVA-34928** (*pour Adobe Commerce >=2.3.5 &lt;2.3.5-p2*) - Corrige le problème d’affichage indéfini du chargeur de page après la suppression du crédit de la boutique du paiement.
* **MDVA-35254** (*pour Adobe Commerce >=2.3.1 &lt;2.4.3*) - Corrige les problèmes liés à CAPTCHA lors de l’extraction.
* **MDVA-35569** (*pour Adobe Commerce >=2.3.4 &lt;2.4.2*) - Corrige le problème où le champ *taxes sur les produits fixes* n’est pas renseigné dans la réponse GraphQL lorsque l’état est spécifié.
* **MDVA-35847** (*pour Adobe Commerce >=2.4.1 &lt;2.4.3*) - Corrige le problème B2B en raison duquel le formulaire Utilisateurs de l’entreprise est rompu si un attribut client personnalisé est utilisé.
* **MDVA-31307** (*pour Adobe Commerce >=2.4.0 &lt;2.4.2*) - Correction du problème de *mémoire insuffisante* sur certaines catégories en raison de problèmes de whitelistage dynamique de CSP pour les blocs mis en cache.

## v1.0.18 {#v1-0-18}

* **MDVA-32655** (*pour Adobe Commerce >=2.3.0 &lt;2.4.3*) - Corrige le statut incorrect du message *en cours* vers le message *complet* correct pour le client `quoteItemCleaner` après la suppression de plusieurs produits.
* **MDVA-34102** (*pour Adobe Commerce >=2.3.0 &lt;2.4.3*) - Corrige la quantité de Stock par défaut égale à zéro pour les produits désactivés sur les pages Grille de produits et Modifier le produit dans la zone d’administration.
* **MDVA-35286** (*pour Adobe Commerce >=2.4.0 &lt;2.4.2*) - Corrige le problème en raison duquel un client rencontre une erreur s’il a groupé des produits dans le panier et passe de la caisse à adresses multiples à la caisse à une page.
* **MDVA-35312** (*pour Adobe Commerce >=2.4.1-p1 &lt;2.4.2*) - Corrige le code de réponse 500 lorsqu’une requête GraphQL vide.
* **MDVA-34189** (*pour Adobe Commerce >=2.3.4 &lt;2.4.3*) - Corrige le délai d’expiration de 503 premiers octets sur les requêtes [!DNL Visual Merchandiser] lors du chargement de la page de catégorie d’administration.
* **MDVA-34695** (*pour Adobe Commerce >=2.3.0 &lt;2.4.1*) - Corrige les `children_count` négatifs après la suppression des catégories.

## v1.0.17 {#v1-0-17}

* **MDVA-34012** (*pour Adobe Commerce >=2.3.1 &lt;2.4.3*) - Corrige le problème en raison duquel la case *Utiliser la valeur par défaut* est décochée une fois les modifications planifiées appliquées. Le problème apparaît une fois que les modifications planifiées ne sont plus en vigueur.
* **MDVA-35064** (*pour Adobe Commerce >=2.3.3 &lt;2.4.3*) - Corrige le problème en raison duquel les réécritures d’URL ne sont pas générées pour les produits configurables créés via l’API.
* **MDVA-34943** (*pour Adobe Commerce >=2.3.0 &lt;2.4.2*) - Corrige le problème en raison duquel la commande rapide met en cache les SKU saisies précédemment.
* **MDVA-35197** (*pour Adobe Commerce >=2.3.5 &lt;2.4.0*) - Corrige le problème d’erreur lors de l’ajout au panier à l’aide de GraphQL si des produits ajoutés précédemment sont en rupture de stock.
* **MDVA-34850** (*pour Adobe Commerce >=2.3.1 &lt;2.4.0*) - Corrige le problème où les options en rupture de stock d’un produit configurable ne s’affichent pas au lieu d’être affichées comme barrées.
* **MDVA-34867** (*pour Adobe Commerce >=2.3.0 &lt;2.4.3*) - Corrige le problème en raison duquel les valeurs d’un champ de condition défini pour une mise à jour planifiée ne sont pas enregistrées.
* **MDVA-35092** (*pour Adobe Commerce >=2.3.5 &lt;2.4.3*) - Corrige le problème en raison duquel les utilisateurs ne peuvent pas ajouter de vidéos [!DNL Vimeo] en raison d’une API [!DNL Vimeo] obsolète.

## v1.0.16 {#v1-0-16}

* **MDVA-33453** (*pour Adobe Commerce >=2.3.6 &lt;2.4.3*) - Corrige le problème en raison duquel l’aperçu du type de contenu des produits Page Builder se rompt si les produits correspondants ont des prix différents pour chaque site web.
* **MDVA-32634** (*pour Adobe Commerce ^2.3.1*) - Correction du problème en raison duquel le `url_path` de la catégorie affecté à tous les magasins reste inchangé après le déplacement de la catégorie dans la hiérarchie.
* **MDVA-33344** (*pour Adobe Commerce ^2.3.0*) - Correction du problème en raison duquel l’ID d’ensemble d’attributs par défaut de l’entité `rma_item` codée en dur était utilisé au lieu de la valeur de la base de données.
* **MDVA-34192** (*pour Adobe Commerce >=2.3.4 &lt;2.4.3*) - Corrige le problème en raison duquel il est impossible de modifier/spécifier la date de naissance du client au format jj/mm/aaaa.
* **MDVA-34847** (*pour Adobe Commerce ^2.3.0*) - Corrige la conversion du type d’ID de magasin en entier pour la condition SQL dans les collections d’administrateurs pour les utilisateurs administrateurs disposant d’autorisations personnalisées.
* **MDVA-34886** (*pour Adobe Commerce ^2.3.2*) - Correction du problème en raison duquel la recherche ne renvoie pas de résultats si l’attribut de produit *weight* est configuré comme pouvant faire l’objet d’une recherche.

## v1.0.15 {#v1-0-15}

* **MDVA-33559** (*pour Adobe Commerce >=2.3.0 &lt;2.4.3*) - Corrige le problème d’échec de paiement [!DNL PayPal Payflow Pro] avec l’erreur de format de liste de paramètres de redirection.
* **MDVA-34023** (*pour Adobe Commerce >=2.3.0 &lt;2.4.3*) - Corrige le problème en raison duquel l’erreur *Aucune entité de ce type avec addressId* s’affiche de manière aléatoire sur les navigateurs des visiteurs.
* **MDVA-32759** (*pour Adobe Commerce >=2.3.1 &lt;2.4.3 avec extension B2B*) - Résout le problème où les catalogues partagés suppriment la tarification de niveau existant.
* **MDVA-33482** (*pour Adobe Commerce ^2.3.5*) - Correction du problème en raison duquel la génération d&#39;un avoir sur une facture partielle entraînait la taxe sur la commande totale au lieu de la taxe sur cette facture partielle.
* **MDVA-33393** (*pour Adobe Commerce >=2.3.0 &lt;2.4.2*) - Corrige l’erreur *L’ID de pays fourni n’existe pas*.
* **MDVA-33632** (*pour Adobe Commerce >=2.3.0 &lt;2.3.7*) - Fournit un correctif où le message d’exception *Ce produit est en rupture de stock* s’affiche désormais pour un utilisateur administrateur lors de la tentative de réorganisation d’un produit en rupture de stock.
* **MDVA-34469** (*pour Adobe Commerce >=2.4.1 &lt;2.4.2*) - Corrige le problème d’échec des mutations GraphQL sur le panier d’un client lors de l’utilisation de plusieurs vues de magasin.
* **MDVA-33976** (*pour Adobe Commerce >=2.3.0 &lt;2.3.7*) - Corrige le problème d’affichage du produit groupé En rupture de stock sur le storefront après la suppression de la deuxième option du produit groupé.
* **MDVA-33894** (*pour Adobe Commerce >=2.4.0 &lt;2.4.1 avec extension B2B*) - Corrige plusieurs problèmes liés à la fonctionnalité de commande rapide, y compris l’ajout et la suppression de plusieurs produits et le respect de la casse des SKU.
* **MDVA-27664** (*pour Adobe Commerce >=2.3.4 &lt;2.3.6*) - Corrige le problème dans le formulaire d’enregistrement du client, en provoquant l’affichage d’une erreur : *ERREUR - La date de naissance ne doit pas être postérieure à aujourd’hui.*
* **MDVA-33970** (*pour Adobe Commerce >=2.3.4 &lt;2.4.2*) - Corrige le problème en raison duquel un signe de devise incorrect se trouve dans l&#39;avoir lorsque la portée de l&#39;attribut de prix est définie sur le site web.
* **MDVA-33992** (*pour Adobe Commerce >=2.3.0 &lt;2.4.2*) - Corrige le problème d’affichage incorrect des prix spéciaux B2B lors du passage en caisse.
* **MDVA-34100** (*pour Adobe Commerce >=2.3.4 &lt;2.4.2 avec extension B2B*) - Corrige le problème en raison duquel un compte d’entreprise ne peut pas être créé à partir de la page de structure de l’entreprise.

## v1.0.14 {#v1-0-14}

* **MDVA-31969** (*pour Adobe Commerce >=2.3.3 &lt;2.3.5, >=2.4.0 &lt;2.4.2*) - Corrige le problème lié aux images dupliquées après l’importation du produit à partir d’un fichier CSV.
* **MDVA-33382** (*pour Adobe Commerce >=2.3.0 &lt;2.4.2*) - Corrige les problèmes d’invalidation des indexeurs après la suppression de produits d’une catégorie.
* **MDVA-28511** (*pour Adobe Commerce >=2.3.5 &lt;2.3.6*) - Corrige le problème en raison duquel il n’est pas possible de terminer l’extraction de [!DNL PayPal] si le champ Nom contient certains caractères (comme des majuscules accentuées).
* **MDVA-31519** (*pour Adobe Commerce >=2.3.5 &lt;2.3.6*) - Corrige le problème des délais d’attente dans la passage en caisse des invités lorsqu’une règle de vente à l’échelle du site est en cours d’utilisation.
* **MDVA-33281** (*pour Adobe Commerce >=2.3.4 &lt;2.3.6*) - Corrige le problème d’erreur fatale dans `inventory:reservation:list-inconsistencies` en raison d’un type de paramètre de SKU incorrect.
* **MDVA-24201** (*pour Adobe Commerce >=2.3.0 &lt;2.3.5*) - Corrige le problème en raison duquel les prix ne reflètent pas la règle de prix de panier planifiée avant d’être réindexés manuellement.
* **MDVA-32694** (*pour Adobe Commerce >=2.3.0 &lt;2.3.6 || >= 2.4.0 &lt;2.4.2*) - Résout le problème où un utilisateur administrateur ne peut pas ajouter un produit à un devis négociable s’il est lié à un magasin non par défaut.
* **MDVA-33516** (*pour Adobe Commerce >=2.3.0 &lt;2.3.6*) - Corrige le problème en raison duquel la modification d’un produit groupé dans une liste de demandes d’approvisionnement entraîne une erreur.
* **MDVA-33975** (*pour Adobe Commerce >=2.3.4 &lt;2.4.2*) - Corrige plusieurs problèmes liés au calcul du prix dans les requêtes GraphQL.

## v1.0.13 {#v1-0-13}

* **MDVA-30858** (*pour Adobe Commerce >=2.3.0 &lt;2.4.2*) - Corrige le problème en raison duquel les rapports de règlement [!DNL PayPal] ne sont pas disponibles sous **Rapports** > **Ventes** > Règlement **[!DNL PayPal]** comme prévu.
* **MCP-87** (*pour Adobe Commerce >=2.3.1 &lt;2.4.2*) - Amélioration du temps d’indexation des indexeurs de produits et de stocks de catégorie pour les profils volumineux.
* **MDVA-33106** (*pour Adobe Commerce >=2.3.0 &lt;2.4.2*) - Corrige le problème où les modifications de produit replanifiées sont effacées après l’exécution de la commande cron `run`.
* **MDVA-19391** (*pour Adobe Commerce >=2.3.0 &lt;2.3.5*) - Corrige le problème où `analytics_collect_data` renvoie une erreur en raison d’enregistrements de description NULS dans la table `catalog_category_entity_text`.
* **MDVA-20376** (*pour Adobe Commerce >=2.3.2 &lt;2.3.4*) - Corrige le problème avec *Aucune entité de ce type avec l’erreur customerId = 1* dans le `exception.log` pour les clients connectés après le placement de la commande.
* **MDVA-23764** (*pour Adobe Commerce >=2.3.2 &lt;2.3.5*) - Corrige le bug dans `JsFooterPlugin.php` qui affecte l’affichage des blocs dynamiques.
* **MDVA-13203** (*pour Adobe Commerce >=2.3.0 &lt;2.4.2*) - Corrige le problème en raison duquel l’erreur *table search_tmp_ de violation de la contrainte d’intégrité* s’affiche après une réindexation complète.
* **MDVA-23426** (*pour Adobe Commerce >=2.3.3 &lt;2.3.5*) - Corrige le problème en raison duquel les e-mails de notification envoyés par Adobe Commerce contiennent un corps vide avec du contenu ajouté en tant que pièce jointe.
* **MDVA-22150** (*pour Adobe Commerce >=2.3.1 &lt;2.3.4*) - Correction du problème en raison duquel les clients disposant d’un produit configurable dans le panier et d’un coupon appliqué ne peuvent pas se connecter si ce produit configurable est désactivé dans l’administration.
* **MDVA-32545** (*pour Adobe Commerce >=2.3.0 &lt;2.4.2*) - Corrige le problème en raison duquel les factures ne sont pas envoyées automatiquement lors de la création de commandes à partir de l’administrateur.
* **MDVA-32714** (*pour Adobe Commerce >=2.3.4 &lt;2.4.1*) - Corrige le problème en raison duquel le prix du groupe client ne fonctionne pas dans la requête de produit GraphQL.

## v1.0.12 {#v1-0-12}

* **MDVA-31399** (*pour Adobe Commerce >=2.3.2 &lt;2.4.2*) - Ajoute le *sous-total (incl. Taxe)* option pour les conditions de règle de prix.
* **MDVA-31236** (*pour Adobe Commerce >=2.4.0 &lt;2.4.2*) - Corrige le problème en raison duquel les administrateurs disposant d’un accès aux ressources personnalisées ne peuvent pas configurer 2FA ni se connecter.
* **MDVA-30845** (*pour Adobe Commerce >=2.3.5 &lt;2.3.7*) - Corrige le problème suivant : *Désolé, aucun devis n&#39;est disponible pour cette commande à ce stade*. L&#39;erreur s&#39;affiche lorsque vous ne parvenez pas à vous connecter à UPS XML/USPS/DHL et aucune autre méthode d&#39;expédition n&#39;est disponible.
* **MDVA-32133** (*pour Adobe Commerce >=2.4.0 &lt;2.4.1*) - Corrige le problème en raison duquel la galerie multimédia ne se charge pas à partir de Page Builder dans certains cas.
* **MDVA-12304** (*pour Adobe Commerce >=2.3.0*) - Augmente le nombre maximal de cookies de 50 à 200.
* **MDVA-32632** (*pour Adobe Commerce >=2.3.2 &lt;2.3.5*) - Corrige le problème d’affichage des ordres dans le système de paiement, mais pas dans Adobe Commerce.
* **MDVA-32449** (*pour Adobe Commerce >=2.3.0 &lt;2.3.6 || 2.4.0 || >=2.4.1 &lt;2.4.2 avec extension B2B*) - Corrige le problème en raison duquel l’historique des commandes se charge très lentement ou ne se charge pas du tout.
* **MDVA-32739** (*pour Adobe Commerce >=2.3.0 &lt;2.4.2*) - Corrige le problème en raison duquel l’activation des notifications par e-mail asynchrones envoie d’anciens e-mails de vente.

## v1.0.11 {#v1-0-11}

* **MC-38509** (*pour Adobe Commerce 2.3.6, 2.4.1*) - Correction du problème en raison duquel le bouton *Créer un compte* reste désactivé après correction des données non valides dans le formulaire *Créer un compte client*.
* **MDVA-31006** (*pour Adobe Commerce 2.3.0, 2.3.1*) - Correction du problème d’apparition de commandes en double après le passage d’une commande à l’aide du paiement [!DNL Paypal Express].
* **MDVA-25602** (*pour Adobe Commerce 2.3.0*) - Correction d’un problème lié au mode de paiement [!DNL PayPal Payflow Pro] et au traitement des cookies comme `SameSite=Lax` par défaut dans la redirection du navigateur Chrome 80 et de la réponse de l’API vers la page de connexion du client.

## v1.0.10 {#v1-0-10}

Correctifs mineurs pour les versions de correctifs

## v1.0.9 {#v1-0-9}

* **MDVA-31363** (*pour Adobe Commerce >=2.3.2 &lt;2.4.2*) - Corrige le problème en raison duquel la règle de prix du panier avec coupon ne s’applique pas via GraphQL lorsque l’action *Remise de montant fixe pour l’ensemble du panier* est utilisée.
* **MDVA-30889** (*pour Adobe Commerce >=2.3.0 &lt;2.4.2*) - Corrige le problème où une erreur se produit après la facturation d’un lot avec des produits virtuels et simples comme options.
* **MDVA-31791** (*pour Adobe Commerce >=2.3.4 &lt;2.3.5*) - Améliore les performances de la page produit dans les cas où des règles cible ou des produits liés sont utilisés.
* **MDVA-31168** (*pour Adobe Commerce >=2.3.0 &lt;2.4.2*) - Correction du problème en raison duquel le fichier CSV d’exportation du produit n’apparaît pas et d’une erreur d’allocation de mémoire.
* **MDVA-32313** (*pour Adobe Commerce >=2.3.0 &lt;2.3.4*) - Corrige le problème en raison duquel des produits configurables pouvaient être ajoutés à la liste de souhaits avec les mauvaises options de configuration.
* **MDVA-31759** (*pour Adobe Commerce >=2.3.0 &lt;2.4.2*) - Corrige le problème en raison duquel les produits ne sont pas mis à jour avec les valeurs d’attribut *dropdown* et *textarea* lors de l’importation du fichier CSV.
* **MDVA-32012** (*pour Adobe Commerce >=2.3.0 &lt;2.4.2*) - Corrige le problème en raison duquel les codes postaux en Corée et en Argentine ne peuvent pas être validés.
* **MDVA-31640** (*pour Adobe Commerce >=2.3.1 &lt;2.3.6 || >=2.4.0 &lt;2.4.1*) - Corrige le problème où un prix spécial ne peut pas être mis à jour via l’API REST.
* **MDVA-28651** (*pour Adobe Commerce >=2.3.0 &lt;2.3.6 || >2.4.0 avec extension B2B*) - Corrige le problème de performances du chargement de devis négociables via l’API REST.

## v1.0.8 {#v1-0-8}

* **MDVA-31242** (*pour Adobe Commerce >=2.3.0 &lt;2.4.1 avec extension B2B*) - Corrige le problème d&#39;affichage d&#39;un signe de devise incorrect dans la grille des avoirs.
* **MDVA-31295** (*pour Adobe Commerce >=2.3.0 &lt;2.4.2*) - Corrige le problème où les points de récompense ne sont pas calculés lorsqu’une commande partielle est effectuée et que les articles sont taxés.
* **MDVA-30112** (*pour Adobe Commerce >=2.3.4 &lt;2.4.2*) - Correction du problème en raison duquel, si le nombre de commandes dépasse la valeur *bunch-size*, Adobe Commerce considère les commandes avec le statut *en attente* comme des incohérences.
* **MDVA-31150** (*pour Adobe Commerce >=2.3.0 &lt;2.4.2*) - Correction du problème en raison duquel les soldes des cartes de crédit et de cadeau du magasin ne sont pas renvoyés par l’appel API REST GET Invoice, lorsque la facture a été validée par l’appel API Rest et que la commande a été partiellement payée par les comptes de carte de crédit et de cadeau du magasin.
* **MDVA-30963** (*pour Adobe Commerce >=2.3.2 &lt;2.4.2*) - Correction du problème en raison duquel les résultats de filtrage des produits définis sur contiennent uniquement les valeurs spécifiées pour la portée *Toutes les vues de magasin* dans l’administration, incluent des produits dont les valeurs sont remplacées au niveau de la vue de magasin.
* **MDVA-29954** (*pour Adobe Commerce >=2.3.0 &lt;2.3.6 || 2.4.0 || 2.4.2 avec extension B2B*) - Corrige le problème en raison duquel les *nouvelles demandes d’enregistrement de société* et *vous avez été lié à une société* e-mails sont envoyés à partir d’une adresse incorrecte.
* **MDVA-28357** (*pour Adobe Commerce >=2.3.2 &lt;2.3.6 || >=2.4.0 &lt;2.4.1*) - Remplace l’analyseur standard par un analyseur personnalisé avec un jeton de mot-clé pour le champ SKU dans l’index [!DNL ElasticSearch] afin que les requêtes de recherche par caractères génériques fonctionnent avec les SKU contenant un trait d’union (« - »).

## v1.0.7 {#v1-0-7}

* **MDVA-30972** (*pour Adobe Commerce >=2.3.0 &lt;2.4.2*) - Corrige le problème en raison duquel le statut de la commande personnalisée a été modifié en *Traitement* après la création partielle d’une expédition à l’aide de WebApi.
* **MDVA-30428** (*pour Adobe Commerce >=2.3.4 &lt;2.3.5*) - Corrige le problème en raison duquel les clients ne peuvent pas ajouter un produit à une liste de souhaits si ce produit est affecté à une source d’inventaire personnalisée.
* **MDVA-30594** (*pour Adobe Commerce >=2.3.0 &lt;2.4.2*) - Corrige le problème en raison duquel une commande comportant plusieurs adresses n’a pas pu être enregistrée lors de la récupération lorsque le protocole FPT est configuré.
* **MDVA-29148** (*pour Adobe Commerce >=2.3.0 &lt;2.4.2*) - Corrige le problème lors de la création d’un produit via un appel API, l’attribut personnalisé de produit de type `\Magento\Eav\Model\Entity\Attribute\Backend\ArrayBackend` (comme Multiselect) n’utilise pas sa valeur par défaut si aucune valeur n’a été fournie dans la payload.
* **MDVA-30837** (*pour Adobe Commerce >=2.3.1 &lt;2.3.5*) - Ajout d’un paramètre de configuration *Inclure la taxe dans le montant : Oui/Non* dans la configuration de la méthode d’expédition gratuite. Lorsque *Inclure la taxe au montant* est défini sur *Oui*, le montant minimum de la commande est calculé comme suit : Sous-total + taxe. Lorsque *Inclure la taxe au montant* est défini sur *Non*, le montant minimal de la commande est calculé comme un sous-total
* **MDVA-25028** (*pour Adobe Commerce >=2.3.2 &lt;2.3.3 || >=2.3.5 &lt;2.3.6*) - Correction du problème lorsque les commandes passées à l’aide de [!DNL PayPal Payflow Pro] ne sont pas définies sur Statut de fraude suspectée lorsque les filtres de fraude sont déclenchés.
* **MDVA-31224** (*pour Adobe Commerce >=2.3.3 &lt;2.3.5*) - Améliore les performances de l’opération de réindexation `catalog_product_price` pour les produits groupés.
* **MDVA-31321** (*pour Adobe Commerce >=2.3.2 &lt;2.3.5*) - Corrige une page vierge (erreur) lorsque *Tout afficher* est sélectionné. [!DNL Elasticsearch] renvoie une liste volumineuse d’identifiants de produit. Dans ce scénario, la clause order by est convertie dans un format SQL incorrect.
* **MDVA-30815** (*pour Adobe Commerce >=2.3.2 &lt;2.3.4*) - Corrige le problème en raison duquel, lorsque vous modifiez le nombre de résultats de recherche à afficher sur la page des résultats de recherche, Adobe Commerce affiche une page vierge. [!DNL Elasticsearch] affiche désormais correctement les résultats des pages de catégorie lorsque vous modifiez le nombre de résultats de recherche affichés par page.
* **MDVA-30782** (*pour Adobe Commerce >=2.3.5 &lt;2.4.2*) - Corrige le problème d’affichage du bloc dynamique quelle que soit la règle du panier.
* **MDVA-31021** (*pour Adobe Commerce >=2.3.0 &lt;2.4.2*) - Corrige le problème lié aux problèmes de performances dans `module-catalog-import-export/Model/Import/Product/Option.php`. S’il y a plus de ~100 000 enregistrements dans le tableau `catalog_product_option`, la validation d’un nouveau fichier CSV avec un seul produit prend moins de 10 secondes.
* **MDVA-31007** (*pour Adobe Commerce >=2.4.0 &lt;2.4.1*) - Corrige le problème d’affichage incorrect des attributs d’adresse personnalisée dans la page des détails de commande dans la zone Mon compte et sur le serveur principal.
* **MDVA-29389** (*pour Adobe Commerce >=2.3.0 &lt;2.4.2*) - Corrige le problème lié aux rapports avancés où la tâche cron `analytics_collect_data` indique : *Le port doit être configuré dans le paramètre de l’hôte (comme localhost:3306)*.
* **MDVA-31343** (*pour Adobe Commerce >=2.3.4 &lt;2.3.6*) - Corrige le problème avec la classe de corps supprimée `page-layout-category-full-width` lorsqu’une catégorie est planifiée.
* **MDVA-30945** (*pour Adobe Commerce >=2.3.0 &lt;2.4.2*) - Corrige le problème en raison duquel vous recevez un message d’erreur fatal lors de la mise à jour des paniers `Call to a member function getValue() on null in module-configurable-product CartItemProcessor.php`.

## v1.0.6 {#v1-0-6}

* **MDVA-28993** (*pour Adobe Commerce >=2.3.4 &lt;2.4.0*) - Implémente la fonctionnalité *Minimum devrait correspondre* et la recherche partielle du moteur [!DNL Elasticsearch]. Résout les problèmes liés aux tirets dans les requêtes de recherche.
* **MDVA-30102** (*pour Adobe Commerce >=2.3.2 &lt;=2.4.0*) - Corrige le problème en raison duquel le cache Redis augmente rapidement, car les caches de disposition n’ont pas de TTL.
* **MDVA-30599** (*pour Adobe Commerce >=2.3.4 &lt;=2.4.0*) - Corrige le problème en raison duquel les devis d’invités créés à l’aide de l’API sont incorrectement marqués comme devis pour les clients connectés.
* **MDVA-29446** (*pour Adobe Commerce >=2.3.3 &lt;=2.4.0*) - Corrige le problème en raison duquel le prix d’une méthode d’expédition non applicable est indiqué comme zéro lors du passage en caisse.
* **MDVA-30357** (*pour Adobe Commerce >=2.3.2 &lt;=2.4.0*) - Corrige le problème en raison duquel des URL d’image incorrectes sont créées lors de la génération d’un plan de site par cron.
* **MDVA-30565** (*pour Adobe Commerce >=2.3.2 &lt;=2.3.3-p1*) - Corrige le problème suivant : *Aucune entité de ce type avec l’erreur cartid = 0* ne s’affiche pour le client invité lors du passage en caisse du storefront si le panier persistant est activé.
* **MDVA-29787** (*pour Adobe Commerce >=2.3.0 &lt;=2.4.0*) - Corrige le problème en raison duquel la règle cible pour les produits associés ne fonctionne pas lorsque *est l’une des* conditions utilisées pour définir les produits à afficher.
* **MDVA-30977** (*pour Adobe Commerce >=2.3.4 &lt;=2.3.5-p2*) - Corrige le problème avec les produits aléatoires manquants dans les catégories après la réindexation.
* **MDVA-28202** (*pour Adobe Commerce >=2.3.4 &lt;=2.4.2*) - Corrige le problème en raison duquel la navigation par couches ne filtre pas correctement les produits configurables lorsque MSI est utilisé.
* **MDVA-28300** (*pour Adobe Commerce >=2.3.0 &lt;2.3.6*) - Corrige le problème en raison duquel la requête GQL ne reflète pas les modifications de prix des règles de prix de catalogue.
* **MDVA-31006** (*pour Adobe Commerce >=2.3.2 &lt;=2.4.2*) - Corrige le problème d’apparition de commandes dupliquées après avoir passé une commande à l’aide du paiement [!DNL Paypal Express].

## v1.0.5 {#v1-0-5}

* **MDVA-30841** (*pour Adobe Commerce >=2.3.4 &lt;2.3.6 || 2.4.0*) - Corrige le problème de navigation par couches, où la valeur *Non* pour les attributs de produit de type booléen n’était pas incluse dans la navigation par couches si [!DNL Elasticsearch] était utilisée comme moteur de recherche.
* **MDVA-28191** (*pour Adobe Commerce >=2.3.3 &lt;2.4.2*) - Corrige le problème en raison duquel aucun mode de paiement n’est chargé lors de la création de la commande via l’administrateur.
* **MDVA-29959** (*pour Adobe Commerce >=2.3.0 &lt;=2.3.3-p1 avec extension B2B*) - Corrige le problème en raison duquel un utilisateur administrateur restreint disposant des autorisations *Entreprises* n’est pas autorisé à supprimer le compte d’entreprise.
* **MDVA-30265** (*pour Adobe Commerce >=2.3.3 &lt;2.4.2*) - Corrige le problème en raison duquel le lien de suivi des expéditions cesse de fonctionner après la création de la facture.
* **MDVA-28409** (*pour Adobe Commerce >=2.3.4 &lt;2.3.6 || 2.4.0*) - Corrige le problème d’échec de la tâche cron `sales_clean_quotes` avec l’erreur *mémoire insuffisante* lorsque le nombre de guillemets expirés dans la base de données est énorme.
* **MDVA-30593** (*pour Adobe Commerce >=2.3.0 &lt;2.3.4*) - Corrige le problème en raison duquel les devis ayant expiré selon le paramètre Durée de vie du devis ne sont pas nettoyés.
* **MDVA-30107** (*pour Adobe Commerce >=2.3.0 &lt;2.3.6*) - Corrige le problème en raison duquel le sélecteur de magasin ne fonctionne pas comme prévu si différentes URL de base sont utilisées pour les vues de magasin.
* **MDVA-28763** (*pour Adobe Commerce >=2.3.2 &lt;2.3.4*) - Corrige le problème de duplication de l’image du produit après plusieurs mises à jour des informations du produit à l’aide de l’API REST.
* **MDVA-30284** (*pour Adobe Commerce >=2.3.0 &lt;2.4.2*) - Corrige le problème d’échec de l’indexeur de la recherche catalogue en raison de l’erreur *[!DNL Elasticsearch]suivante : la limite du nombre total de champs dans l’index a été dépassée.*
* **MDVA-29042** (*pour Adobe Commerce >=2.3.3 &lt;=2.3.4-p2 avec extension B2B*) - Corrige le problème où les autorisations du catalogue étaient modifiées en *Autoriser* automatiquement après l’ajout d’un nouveau produit au catalogue partagé.
* **MDVA-30428** (*pour Adobe Commerce >=2.3.3 &lt;2.4.2*) - Corrige le problème en raison duquel les clients ne peuvent pas ajouter un produit à une liste de souhaits si ce produit est affecté à une source d’inventaire personnalisée.
* **MDVA-28661** (*pour Adobe Commerce >=2.3.0 &lt;2.4.2 avec extension B2B*) - Corrige le problème où une erreur est générée dans la section Compte d’entreprise des utilisateurs de l’entreprise après la modification de l’administrateur de l’entreprise.

## v1.0.4 {#v1-0-4}

* **MDVA-30195** (*pour Adobe Commerce 2.3.1 - 2.3.4-p2*) - Correction du problème en raison duquel les tâches cron échouent si le nom de la base de données est trop long, ce qui entraîne la non-mise à jour des catégories sur le front-end.
* **MDVA-30106** (*pour Adobe Commerce ^2.3.0*) - Correction d’un problème en raison duquel les paiements ne sont pas chargés avec l’erreur *Impossible de lire la propriété &#39;length&#39; de valeur null* dans la console JS.
* **MDVA-28656** (*pour Adobe Commerce >=2.3.1 &lt;2.3.6 || >=2.4.0 &lt;2.4.2*) - Correction du problème en raison duquel, si une commande a été passée sans informations de paiement requises (avec une remise de 100 %, par exemple) et qu’une facture a été créée pour cette commande, le statut de la commande passe à *Fermée* au lieu de Terminé.
* **MDVA-30209** (*pour Adobe Commerce 2.3.0 - 2.3.3-p1*) - Correction du problème en raison duquel le groupe de clients était remplacé par défaut si le client mettait à jour ses informations de compte.
* **MDVA-30123** (*pour Adobe Commerce >=2.3.4 &lt;2.4.2*) - Corrige le problème en raison duquel les libellés d’option d’attribut ne sont pas traduits correctement pour les requêtes GraphQL.
* **MDVA-29996** (*pour Adobe Commerce >=2.3.3 &lt;2.4.2*) - Corrige le problème en raison duquel, après l’activation de l’autorisation de catégorie, la page de catégorie n’est pas mise en cache par le cache de page complète.
* **MDVA-30164** (*pour Adobe Commerce >=2.3.1 &lt;2.4.2*) - Corrige le problème en raison duquel les enregistrements des clients ne peuvent pas être exportés à partir de la grille des clients s’il existe des attributs de client personnalisés.
* **MDVA-30444** (*pour Adobe Commerce >=2.3.0 &lt;2.4.1*) - Corrige le problème en raison duquel aucun e-mail de confirmation n’est envoyé pour les commandes passées à l’aide de GraphQL.
* **MDVA-30490** (*pour Adobe Commerce 2.3.4 - 2.3.5-p2*) - Correction du problème en raison duquel la comparaison de produits renvoie la page d’erreur 500 si l’un des produits comporte une description courte vide.
* **MDVA-30232** (*pour Adobe Commerce >=2.3.1 &lt;2.4.1*) - Corrige le problème en raison duquel il n’est pas possible de commander à nouveau si la commande d’origine contient une carte cadeau.
* **MDVA-29965** (*pour Adobe Commerce >=2.3.3 &lt;2.4.0*) - Corrige le problème où les clients obtiennent l’erreur de clé de formulaire non valide lors de l’ajout d’un produit au panier.
* **MDVA-30008** (*pour Adobe Commerce >=2.3.0 &lt;2.4.2*) - Corrige le problème B2B en raison duquel il n’est pas possible de passer des commandes via l’API d’administration pour un produit qui se trouve dans un catalogue public.
* **MDVA-22469** (*pour Adobe Commerce 2.3.2-p2 - 2.3.3-p1*) - Correction du problème en raison duquel, après la mise à niveau vers Adobe Commerce 2.3.3, Page Builder ne fonctionne pas dans le panneau d’administration et certains fichiers JS et CSS ne se chargent pas.
* **MC-35984** (*pour Adobe Commerce >=2.4.0 &lt;2.4.1*) - Correction du problème en raison duquel les commerçants ne pouvaient pas interagir avec les éléments de page sur la page Retours après la création d’une étiquette d’expédition pour une autorisation de retour de marchandise (RMA).

## v1.0.3 {#v1-0-3}

* **MDVA-25602** (*pour Adobe Commerce 2.3.0 - 2.3.4*) - Correction du problème lié au mode de paiement [!DNL PayPal Payflow Pro] et au traitement des cookies comme `SameSite=Lax` par défaut dans la redirection du navigateur Chrome 80 et de la réponse de l’API vers la page de connexion du client.
* **MDVA-26694** (*pour Adobe Commerce >=2.3.0 &lt;2.3.6 || 2.4.0*) - Corrige le problème en raison duquel les caches de produits et de catalogues expirent tous les jours, bien que leur expiration soit planifiée différemment.
* **MDVA-27825** (*pour Adobe Commerce >=2.3.0 &lt;2.4.1*) - Corrige le problème d’échec de l’exportation de grandes quantités de données en raison d’une fuite de mémoire.
* **MDVA-29085** (*pour Adobe Commerce >=2.3.0 &lt;=2.3.5-p1*) - Corrige le problème B2B en raison duquel aucun nouvel e-mail de société obligatoire n’est envoyé si une société est créée par API.
* **MDVA-29344** (*pour Adobe Commerce >=2.3.5 &lt;=2.4.0-p1*) - Corrige le problème de blocage de Page Builder après la copie de texte d’un élément d’en-tête vers un élément de texte.
* **MDVA-29835** (*pour Adobe Commerce >2.3.1 &lt;2.4.2*) - Correction du problème en raison duquel les commandes de cartes-cadeaux contenaient deux codes au lieu d’un.
* **MDVA-30052** (*pour Adobe Commerce >=2.3.2-p2 &lt;2.3.5*) - Corrige le problème en raison d’un remplissage incorrect du contenu privé (stockage local), ce qui entraînait des problèmes de performances.
* **MDVA-30131** (*pour Adobe Commerce >=2.3.4 &lt;2.3.6 || 2.4.0*) - Corrige le problème de navigation par couches, où la valeur *Non* pour les attributs de produit de type booléen n’était pas incluse dans la navigation par couches si [!DNL Elasticsearch] était utilisée comme moteur de recherche.
* **MDVA-35514** (*pour Adobe Commerce >=2.4.0 &lt;2.4.1*) - Corrige le problème lié à la création d’une étiquette d’expédition et à l’ajout de produits commandés à un emballage dans la fenêtre modale Créer des emballages.
