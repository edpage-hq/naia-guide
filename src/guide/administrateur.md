---
layout: doc
---

# Guide — Administrateur

Gérer les comptes, préparer les droits et les réglages, tenir les marques, les prix publics et les serveurs.

Les sigles de cette page (ERA, SEDVER, BCA, RV-02, N2…) sont expliqués dans le [glossaire](./glossaire). Votre première connexion est décrite dans l'[introduction](./introduction).

En tant qu'Administrateur, vous tenez les comptes et le paramétrage de Naia. Vous n'ouvrez pas les projets, les clients, la Caisse, les factures ni le commercial : voir [Ce que vous n'ouvrez pas](#a-qui-s-adresser). La double authentification est obligatoire pour vous (voir [Sécurité du compte](./introduction#double-authentification)).

## Chaque jour

Naia vous prévient par la page **Accueil**, par des notifications, et par ce qu'elle fait seule chaque nuit.

**Sur Accueil** (bloc « Mes tâches »), deux groupes, avec les plus anciens éléments et leur total :

- **Demandes de compte** (envoyées par le gestionnaire RH) ;
- **Prix de devis à fixer** (GED, modules).

**Ce qui n'arrive que par notification.** Ouvrez vos notifications chaque matin :

- un renouvellement SEDVER passé à « Coupé » (coupure à faire à la main) ou payé après coupure (service à rétablir) ;
- « Clé non vérifiée » (seulement quand « Vérification quotidienne exigée » est sur « Oui ») ;
- un produit WHMCS à classer, un message d'une plateforme en erreur ou un envoi WhatsApp en échec ;
- un écart de rapprochement ;
- un ticket N2 d'un revendeur.

**Ce que Naia fait seule.** Une sauvegarde de la base vers 1 h 30 et la préparation des renouvellements SEDVER vers 8 h.

**Chaque matin.** Ouvrez **Accueil** et traitez les demandes de compte et les prix à fixer. Lisez vos notifications. Si un envoi ou un échange avec un produit a échoué, renvoyez-le depuis **Paramétrage et accès > Plateformes > Échanges**.

**Chaque mois.** Passez en revue les comptes actifs et leurs rôles (suspendez ceux qui ne servent plus), les produits WHMCS à classer, les messages en erreur, les hébergements SEDVER dont l'échéance approche et l'historique récent des **Paramètres**. Relisez le journal d'audit (**Paramétrage et accès > Journal d’activité**) si quelque chose vous a surpris.

## Ce que vous n'ouvrez pas {#a-qui-s-adresser}

| Pour                                                                           | Adressez-vous à                                                                                                                                                                                |
| ------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Les projets, les demandes de projet, les avenants, le blocage d'un projet      | La [Direction](./direction#projets-et-clients)                                                                                                                                                 |
| Les fiches clients, la reprise, les contrats des clients, les échéances        | La [Direction](./direction#fusion-fiches)                                                                                                                                                      |
| Les devis, les factures, les avoirs, les encaissements, les ordres de paiement | Le [caissier](./caissier) prépare, la [Direction](./direction#pieces-de-vente) valide                                                                                                          |
| Les transferts entre caisses, les dépenses, les charges de la paie             | La Direction                                                                                                                                                                                   |
| Les pistes, les codes, les remises, les candidatures, les contrats commerciaux | Le [responsable commercial](./responsable-commercial) et la Direction                                                                                                                          |
| La fiche d'un revendeur, son agrément, ses commandes, ses exclusivités         | La [Direction](./direction#revendeurs-agrees) et, pour la préparation, le [responsable commercial](./responsable-commercial#revendeurs) ; la formation technique : le responsable de formation |
| Les tickets des clients                                                        | L'[équipe support](./equipe-support)                                                                                                                                                           |

Les dossiers RH et la paie relèvent du gestionnaire RH et de la Direction. Vos propres demandes de dépense se font dans **Accueil > Mes demandes de dépense**.

## Comptes et accès

Dans **Paramétrage et accès > Utilisateurs et rôles** :

- **Utilisateurs** : créez et gérez les comptes, demandez un ou plusieurs rôles internes, ou un rôle externe, et choisissez l'**Unité** (Ingénierie & Conseil, Administration & Développement commercial, Support & Opérations). Sous chaque rôle, le formulaire indique la colonne de la grille des droits qu'il suivra. La liste montre la famille, les rôles, ceux **à valider**, l'Unité, le statut et le dernier accès, avec des filtres par rôle, statut et Unité. En tête, choisissez **Tous**, **Équipe interne**, **Réseau commercial**, **Revendeurs**, **Clients** ou **Prestataires** ; chaque bouton indique son nombre de comptes. L'**Équipe interne** est rangée par Unité (**Aucune Unité** à la fin). Sur une ligne, **Voir** ouvre la fiche ; le menu d'actions (⋯) contient **Modifier**, le changement de statut et **Supprimer**. Quand le gestionnaire RH a envoyé des demandes à traiter, le bouton **Demandes de compte**, avec leur nombre, apparaît en haut de la page.
- **Validation des rôles** : un rôle que vous ajoutez depuis le formulaire **n'ouvre aucun accès tant que la Direction ne l'a pas validé**. Il en va de même d'un prestataire externe ou d'un collaborateur invité depuis un compte **Ingénierie et projets**. Ce qui dépend du rôle (code commercial, marques confiées, taux, métier, organisation, pôles, droit d'inviter) ne s'applique qu'à la validation. Un rôle que vous **retirez** l'est aussitôt. Prennent effet sans validation : le client invité par un apporteur, la création d'un revendeur, l'accueil d'un membre accepté, le passage en apporteur et le rôle Employé à la création d'un dossier RH.
- **Responsable d'Unité** : ce rôle se demande comme les autres et exige une **Unité** (celle choisie dans le même enregistrement compte). Sans Unité, la demande et la validation sont refusées. Tant qu'une personne le détient ou l'attend, vous ne pouvez pas lui retirer son Unité, ni ici ni sur son dossier RH : retirez d'abord le rôle. Une fois le rôle actif, vous ne pouvez pas non plus changer son Unité (le champ est grisé) : la Direction le fait, ou vous retirez le rôle, puis le redemandez avec la nouvelle Unité. Tant que le rôle attend, l'Unité reste modifiable. Voir [Responsable d'Unité et titres](./introduction#responsable-unite).
- **Statut** : **Suspendre** bloque la connexion (web et mobile) et garde les rôles ; **Clôturer** bloque et retire les rôles (un compte réactivé redemande une validation) ; **Réactiver** rouvre le compte. Jamais sur votre propre compte. Le dernier compte Direction actif et le dernier administrateur ne peuvent être ni retirés, ni suspendus, ni clôturés, ni supprimés.
- **Comptes Direction** : pour un compte qui détient ou attend le rôle Direction, seul un membre de la Direction peut changer l'adresse e-mail ou le mot de passe, ou copier le lien d'invitation ; vous pouvez renvoyer l'invitation à son adresse, et la personne change le reste depuis son profil. Un compte demandé avec ce rôle est créé **par invitation** uniquement, et la demande du rôle sur un compte existant ne s'accompagne pas d'un changement d'adresse ou de mot de passe.
- **Aucun compte Direction** : un bandeau vous le signale sur **Utilisateurs**, et personne ne peut alors valider. Sur le serveur, lancez `php artisan roles:appoint-direction adresse@du.compte` (compte existant, actif et interne) ; la commande demande confirmation et n'agit que s'il n'y a aucune Direction.
- Créez aussi depuis **Utilisateurs** les comptes des experts externes que le gestionnaire RH doit pouvoir affecter à un projet.
- **Inviter** : un utilisateur ne voit la page **Inviter** (menu **Paramétrage et accès**) que si vous cochez, sur son compte, « Peut inviter des utilisateurs (délègue la création de comptes pour son équipe) ». C'est facultatif : sans cette case, il demande un compte par une demande de compte. Une invitation ne peut donner que les rôles prévus pour son rôle (par exemple un compte Ingénierie et projets invite des prestataires externes et des collaborateurs).
- **Demandes de compte** : traitez les demandes de création ou de retrait envoyées par le gestionnaire RH. Créez le compte (formulaire ou invitation), puis marquez la demande traitée ; un retrait **clôture** le compte et lui ôte ses rôles.
- **Nouveau revendeur** (menu **Utilisateurs**) : créez le compte d'un revendeur agréé, hors du Togo. La Direction ou le responsable commercial tient ensuite sa fiche.
- Pour un commercial indépendant ou un apporteur, choisissez les **marques confiées** sur sa fiche (avec le pays et les pôles, à la création). Sous l'exclusivité d'un revendeur pour ce pays, cette marque et ces pôles, la création est refusée avec un message. Une marque retirée l'est après un préavis de 15 jours ; la reconfier pendant le préavis l'annule.

## Droits d'accès {#droits-acces}

**Paramétrage et accès > Utilisateurs et rôles > Droits** montre qui peut faire quoi : une ligne par écran du back-office, une colonne par profil. Dans chaque case : **V** voir tout, **v** voir les siens, **C** créer, **c** créer pour soi, **M** modifier, **m** modifier le sien, **A** valider, **X** exporter, **—** aucun droit. Une personne qui a plusieurs rôles additionne leurs droits.

- **Préparer un changement** : dans l'onglet **Grille**, ouvrez **Modifier un droit** en cliquant sur une case, cochez les droits voulus et cliquez sur **Envoyer à la Direction**. Le changement n'a **aucun effet** tant que la Direction ne l'a pas validé. Il est visible dans l'onglet **À valider**. Un second changement sur la même case remplace le premier ; recocher les droits en vigueur retire la demande.
- **Ce qui ne change pas** : la ligne des paramètres sensibles (10.4) n'est pas modifiable, et la Direction garde toujours la main sur les utilisateurs et rôles (10.1).
- **La grille décide** de ce que chacun voit et fait : un changement validé s'applique aussitôt.
- **Cases marquées** : une case **limité** donne à au moins un rôle moins que ses lettres ; une case **complété** donne à au moins un rôle des droits en plus, qui ne se modifient pas ici. Choisissez la case pour voir ce que chaque rôle obtient, et pourquoi.

Un départ enregistré dans [Arrivées et départs](./direction#arrivees-departs) suspend le compte et retire ses rôles. Si la Direction annule un départ déjà exécuté, réactivez le compte puis redemandez les rôles listés sur la fiche du départ.

## Liste des marques {#liste-des-marques}

**Paramétrage et accès > Marques > Liste des marques** montre les marques du groupe : ordre, nom, code, type, gestion (Naia ou Kura), nombre d'offres, activation et validation.

- **Ajouter** : **Nouvelle marque**, puis code, nom, type, gestion et ordre, et **Envoyer à la Direction**. Le code (lettres minuscules, chiffres, tiret) ne peut plus être modifié ensuite. La marque n'apparaît nulle part ailleurs tant que la Direction ne l'a pas validée.
- **Modifier** : **Modifier** sur la ligne. Les valeurs en vigueur restent jusqu'à la validation. Renvoyer les valeurs en vigueur retire la demande.
- **Désactiver** : **Modifier**, puis **Activation** sur **Inactive**. La marque n'est plus proposée pour les nouveaux dossiers ; l'historique reste lisible et les dossiers existants restent modifiables. Une marque ne se supprime pas.
- **Offres** : le nombre d'offres d'une marque ouvre son onglet dans **Offres et prix** (voir [Offres et prix](./direction.md#offres-et-prix)). Vous y créez les offres et les prix publics ; les promotions restent à la Direction.
- **Ce qu'une marque nouvelle permet** : des pistes, des offres, des propositions, des formations et des tickets. Elle ne donne ni remise, ni revendeur, ni séance de présentation, et aucune commission tant que la Direction n'a validé aucun taux pour elle. Seule une **Marque du réseau** se confie à un commercial.

## Réglages et registres {#reglages-et-registres}

Ces écrans sont répartis dans les menus :

- **Paramétrage et accès > Paramètres généraux > Types de projet** : phases, jalons et pourcentages de facturation par défaut de chaque type, qui pré-remplissent un nouveau projet ;
- **Paramétrage et accès > Paramètres généraux > Devises** ;
- **Paramétrage et accès > Paramètres généraux > Réglages** : les réglages du back-office, rangés par onglet (voir [Réglages du back-office](#reglages-du-back-office)) ; <!-- markdownlint-disable-line MD051 -->
- **Paramétrage et accès > Paramètres généraux > Papier à en-tête** : le texte du pied de page de tous les documents émis. Chaque modification crée une nouvelle version datée ; un document garde la version en vigueur à son émission ;
- **Documents > Modèles**, page **Bibliothèque juridique** (modèles juridiques) : contrat du commercial indépendant, convention d'apport, charte du partenaire d'influence, conventions des produits. Une version publiée ne se modifie jamais : publiez-en une nouvelle, avec un motif. Les signataires concernés la signent alors de nouveau ;
- **Paramétrage et accès > Plateformes > Échanges** : l'état des plateformes et les messages échangés avec elles (voir [Échanges avec les plateformes](#echanges-plateformes)) ;
- **Paramétrage et accès > Plateformes > Produits WHMCS** : la correspondance entre les produits WHMCS et les offres de la grille. Un produit inconnu attend d'être classé ici ;
- **Documents > Registre de codification > Séries** : le registre des séries de documents et des préfixes de numéros (FAC pour une facture, ANT pour un document d'avant 2026, CCI, CAA…), en lecture seule. Pour chacun : ce qu'il désigne, un exemple, s'il est géré dans Naia ou seulement une fiche de référence, son niveau de confidentialité (public, client, interne ou restreint) et le prochain numéro de l'année, affiché sans être consommé. La Direction y a aussi accès. Les pièces hors 2026 portent une référence antérieure `ANT-AAAA-NNN`.

**Objectifs des contractants.** Les objectifs recopiés dans chaque nouveau contrat de commercial indépendant se règlent dans **Paramétrage et accès > Paramètres généraux > Objectifs des contractants** (administrateur et Direction) : une ligne par marque, mois et indicateur, avec un motif facultatif ; chaque modification garde son historique. Un mois sans ligne n'a pas d'objectif, seulement le bilan mensuel, et les mois au-delà de la durée de l'essai ne sont pas recopiés. Les contrats déjà ouverts gardent leurs objectifs : modifiez-les contrat par contrat. Un changement que vous saisissez attend la validation de la Direction.

## Notifications : textes et envois {#notifications-textes}

- **Paramétrage et accès > Paramètres généraux > Textes des notifications** : choisissez la langue, puis **Modifier**. Écrivez seulement les champs proposés, entre accolades ; un champ inconnu est refusé. Le texte enregistré est **En attente de validation** : il sert une fois que la Direction a cliqué sur **Valider**. **Revenir au texte de Naia** retire votre texte. Les codes de connexion, les mots de passe et les messages de sécurité ne se modifient pas.
- **Paramétrage et accès > Paramètres généraux > Envois** : les **Envois en échec**, à suivre, et la **Preuve des envois contractuels** (date, destinataire, canal). Le contenu des messages n'y figure pas.
- Dans **Réglages**, onglet **Notifications** : « Délai avant le canal suivant » (6 heures ; 0 pour ne rien renvoyer). Dans l'onglet **Commercial** : le nombre de jours d'avertissement avant la libération d'une piste (0 : pas d'avertissement).

## Échanges avec les plateformes {#echanges-plateformes}

**Paramétrage et accès > Plateformes > Échanges** (administrateur ; la Direction consulte).

- **État des plateformes** : pour chacune, ce qui est configuré (sans jamais montrer une clé), le dernier message reçu et la dernière erreur. **Aucun message pour l'instant** ne veut pas dire que la plateforme est en panne. **Non branchée** : rien n'est configuré.
- **Messages** : une ligne par message, avec son statut : **Reçu**, **Erreur**, **Corrigé** ou **Ignoré** pour ceux qu'une plateforme envoie ; **Remis**, **En attente de connexion**, **En cours** ou **Erreur** pour ceux que Naia envoie. Filtrez par plateforme, statut ou période, puis **Ouvrir**.
- **Contenu** : les noms des champs sont ceux de la plateforme. Les secrets et les champs que Naia ne connaît pas ne sont jamais affichés. Les données personnelles sont masquées ; **Afficher les données personnelles** les montre une fois, et l'affichage est inscrit au journal.
- **Rejouer** un message en erreur, avec un motif, quand la cause est réglée (par exemple après avoir relié le client). Naia refait les mêmes contrôles. Un message déjà traité, remplacé par un plus récent ou dont la donnée a été corrigée depuis est classé **Ignoré** : rien n'est compté deux fois.
- **Ne se rejouent pas** : un message à la signature invalide, une vérification de clé, un e-mail au support, une lecture de Kura (Naia relit Kura toutes les heures), un contenu incomplet ou non conservé, et les messages en erreur reçus avant cet écran. La page dit pourquoi.
- **Renvoyer** un message de Naia qui n'est pas parti, avec un motif.
- **Corriger**, avec un motif : le serveur, l'infrastructure physique, la date d'échéance ou la dernière facture d'un hébergement ; le nom, l'organisation ou le téléphone d'une piste (affichez d'abord les données personnelles). Le contenu reçu reste tel qu'il est arrivé. Le montant et l'adresse e-mail se corrigent sur leur fiche.
- **Valeur changée par la plateforme** : si un message suivant change une valeur corrigée à la main, un encadré le signale en haut de la page. Vérifiez la fiche, puis cliquez sur **Changement vu**.

Un avis vous prévient, au plus une fois par jour et par plateforme, quand un message est en erreur.

## Réglages du back-office

L'écran **Paramètres** (**Paramétrage et accès > Paramètres généraux > Réglages**) est ouvert à vous et à la Direction. Les valeurs sont rangées par onglet. Pour un changement, vous indiquez une date d'effet et un motif. La date n'est jamais dans le passé. L'ancienne valeur reste dans l'historique, avec son auteur. Les écrans et messages qui citent un réglage affichent la valeur en vigueur.

**Qui valide.** Vous préparez un changement. Il attend la validation de la **Direction**.

- Il figure sous **Changements en attente de la Direction**, avec la mention **En attente de validation**.
- La valeur en vigueur s'applique tant que la demande n'est pas validée.
- La Direction peut **Valider** ou **Refuser**, avec un motif. Une demande refusée reste dans l'historique.
- Une nouvelle demande sur le même réglage remplace celle qui attend.
- Le changement s'applique à sa date d'effet, jamais avant sa validation.

Ces réglages, vous les changez **seul**, sans validation : **Retenue sur commissions**, **Part de celui qui a mené au paiement (partage de commission)**, **Prime de nouveau pays**, **Taux par défaut d'un apporteur**, **Taux minimum d'un apporteur de projets** et **Taux maximum d'un apporteur de projets**.

Le **taux de la remise du code partenaire** (onglet Commercial, 0 à 20 %) se change aussi sans validation, par vous ou par la Direction, avec un motif obligatoire et une date d'effet.

Deux interrupteurs doivent **rester éteints jusqu'à ce que l'équipe ERA confirme** que son côté est prêt (décision déjà prise par la Direction) :

- **Paiement en deux tranches** (onglet Paiements) : laissez sur « Non ». Tant que c'est « Non », l'option n'est proposée nulle part ;
- **Vérification quotidienne exigée** (onglet Licences) : laissez sur « Non ». Tant que c'est « Non », aucune alerte de clé n'est envoyée et aucune installation n'est marquée.

La **date de bascule** « Paiement des commissions à l'encaissement : date de bascule » (onglet Commissions) reste vide tant que la Direction n'a pas choisi la date.

**Ce que vous ne voyez pas.** Le plafond du responsable d'Unité, les seuils des ordres de paiement et des charges de la paie, les coordonnées de paiement SEDVER et le compte responsable des projets SEDVER ne sont pas dans Paramètres : la Direction les règle depuis **Comptes, moyens et listes** et **Messages SEDVER**. Les **taux de commission** des marques, avec leurs durées, sont réservés à la Direction : ils ne sont ni dans Paramètres ni dans votre journal d'audit. Si l'un d'eux doit changer, adressez-vous à la Direction. Quelques réglages ont leur propre écran, comme les objectifs des contractants (voir [Réglages et registres](#reglages-et-registres)).

Les défauts ci-dessous sont les valeurs d'avant. Les textes signés des contrats (préavis de 15 jours, partage 70 % / 30 % et période d'essai de six mois du contrat de contractant) gardent leur valeur : changer un de ces réglages demande à la Direction de publier une nouvelle version du modèle. Les textes des messages de renouvellement SEDVER restent modifiables par la Direction : si l'échelle change, elle ajuste les durées citées dans leur texte.

Les codes cités dans les libellés (EDI-, CI-08, BCA…) sont expliqués dans le [glossaire](./glossaire).

### Commercial

| Réglage                                           | Défaut            | Effet                                                                                                                                                                                                                             |
| ------------------------------------------------- | ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Mots interdits dans les codes partenaire (EDI-)   | liste prédéfinie  | Séparés par des virgules. Un nom de code qui en contient un est refusé.                                                                                                                                                           |
| Attribution des pistes sans code                  | balanced          | « balanced » : répartition équilibrée entre les commerciaux indépendants actifs de la marque. « manual » : le responsable commercial attribue.                                                                                    |
| Délai de premier contact (ERA, ELEIS)             | 48 heures         | Passé ce délai sans contact enregistré, la piste passe à un autre commercial indépendant.                                                                                                                                         |
| Libération d'une piste inactive                   | 60 jours          | Sans contact enregistré pendant ce délai, la piste revient au responsable commercial.                                                                                                                                             |
| Protection maximale d'une piste                   | 365 jours         | À compter de la déclaration, la piste protège son établissement pour son titulaire au plus ce délai ; au-delà, une nouvelle déclaration est acceptée.                                                                             |
| Conservation des prospects non convertis          | 3 ans             | Un prospect sans aucune vente ni proposition envoyée, sans activité depuis ce délai, est supprimé avec ses pistes, ses contacts et ses empreintes.                                                                                |
| Fraudes avant suspension d'un code partenaire     | 2 fraudes         | Au nombre de fraudes constatées par la Direction sur des clients d'un même code partenaire (EDI-), le code est suspendu automatiquement.                                                                                          |
| Validité d'une proposition                        | 30 jours          | Une proposition envoyée est valable ce nombre de jours ; passé ce délai, il faut en établir une nouvelle.                                                                                                                         |
| Plafond de remise                                 | 5 %               | Remise maximale qu'un commercial indépendant peut demander sur une licence ERA ou une offre ELEIS. Le contrat la limite à 5 %.                                                                                                    |
| Jours ouvrés                                      | 1,2,3,4,5         | Jours de la semaine comptés dans les délais en heures ouvrées : 1 = lundi … 7 = dimanche, séparés par des virgules.                                                                                                               |
| Réponse à un candidat NEXTBOXX                    | 24 heures ouvrées | Délai pour le premier contact avec un candidat, en heures ouvrées.                                                                                                                                                                |
| Envoi d'une proposition                           | 48 heures         | Délai entre la demande du client et l'envoi de la proposition.                                                                                                                                                                    |
| Relance d'une démo ERA active                     | 7 jours           | Contact attendu au moins à ce rythme pendant une démo active.                                                                                                                                                                     |
| Relance d'une démo ERA inactive                   | 15 jours          | Contact attendu au moins à ce rythme pendant une démo sans activité.                                                                                                                                                              |
| Durée d'une démo                                  | 60 jours          | Durée de la démo d'ERA ou d'ELEIS, à partir du passage de la piste à « Démo faite » ; sa fin s'affiche sur la piste.                                                                                                              |
| Alerte avant la fin d'une démo                    | 7 jours           | Le commercial est prévenu ce nombre de jours avant la fin de la démo.                                                                                                                                                             |
| Relance d'une entreprise ELEIS active             | 15 jours          | Contact attendu au moins à ce rythme avec une entreprise active.                                                                                                                                                                  |
| Fenêtre d'activité                                | 15 jours          | Une démo ERA ou une entreprise ELEIS est active si elle a envoyé un signal d'activité depuis ce nombre de jours.                                                                                                                  |
| Rappel d’une demande de remise                    | 24 heures         | Après ce délai, un rappel est envoyé à la personne qui doit décider.                                                                                                                                                              |
| Alerte à la Direction sur une remise              | 2 jours ouvrés    | La Direction est alertée d’une demande de remise restée sans décision.                                                                                                                                                            |
| Délai avant « Sans réponse »                      | 3 jours ouvrés    | Sans décision, la demande passe « Sans réponse » : rien n’est accordé ni refusé.                                                                                                                                                  |
| Vidéos mensuelles d'un partenaire d'influence     | 3 vidéos          | Le minimum de vidéos qu'un partenaire publie chaque mois. En dessous, le responsable commercial est alerté au début du mois suivant. 0 désactive le contrôle.                                                                     |
| Délai de preuve d'une vidéo                       | 3 jours ouvrés    | Le partenaire enregistre le lien de sa vidéo dans ce délai après la publication ; au-delà, la preuve est marquée en retard.                                                                                                       |
| Canaux mensuels d'un partenaire d'influence       | 2 canaux          | Le nombre minimum de canaux différents (YouTube, TikTok, Instagram…) sur lesquels le partenaire publie dans le mois. En dessous, la même alerte que pour les vidéos. 0 désactive le contrôle.                                     |
| Pause d'un partenaire d'influence                 | 60 jours          | Après ce nombre de jours sans vidéo, le code du partenaire est mis en pause : il n'est plus diffusable. Il redevient actif dès qu'une nouvelle vidéo est enregistrée. 0 désactive la pause.                                       |
| Validité d'un devis                               | 30 jours          | Nombre de jours pendant lesquels un devis envoyé reste valable (date de validité du devis, et expiration automatique des devis non signés).                                                                                       |
| Préavis de fin de contrat d'un commercial         | 15 jours          | Durée du préavis écrit quand le contrat d'un commercial indépendant prend fin avant son terme (hors manquement grave). Le texte du contrat signé continue d'indiquer sa propre durée.                                             |
| Préavis de retrait d'une marque                   | 15 jours          | Délai entre le retrait d'une marque à un commercial indépendant et la reprise de ses pistes. Le texte du contrat signé continue d'indiquer sa propre durée.                                                                       |
| Rappel de décision sur un contrat                 | 15 jours          | Nombre de jours avant le terme d'un contrat de commercial où la Direction est rappelée de décider (renouveler ou non), et où il apparaît dans sa boîte de décisions.                                                              |
| Délai de rattrapage d'un code                     | 7 jours           | Jours après l'inscription d'un client pendant lesquels la Direction peut encore lui rattacher un code, sur preuve d'un contact enregistré.                                                                                        |
| Validité d'un engagement de saisie (CI-08)        | 15 jours          | Jours pendant lesquels l'engagement de saisie de données reste à signer avant d'expirer.                                                                                                                                          |
| Antidatage d'une vidéo du partenaire              | 62 jours          | Ancienneté maximale de la date de publication qu'un partenaire d'influence peut enregistrer pour une vidéo.                                                                                                                       |
| Antidatage d'un contact de piste                  | 30 jours          | Ancienneté maximale de la date d'un contact saisi après coup dans le journal d'une piste.                                                                                                                                         |
| Durée de l'essai d'un contractant                 | 6 mois            | Durée, en mois, de la période d'essai d'un nouveau contrat de commercial indépendant, et de son unique renouvellement. Les contrats déjà ouverts gardent leurs dates. Le texte du contrat signé garde sa propre durée (six mois). |
| Fiche terrain ERA : score pour inviter            | 7 / 10            | Score (sur 10) à partir duquel une école est proposée à l'invitation, si les quatre critères obligatoires sont remplis. Doit rester au-dessus du seuil de liste d'attente.                                                        |
| Fiche terrain ERA : score pour la liste d'attente | 5 / 10            | Score (sur 10) à partir duquel une école est mise en liste d'attente ; en dessous, elle n'est pas retenue. Doit rester sous le seuil d'invitation.                                                                                |

### Commissions

| Réglage                                                      | Défaut          | Effet                                                                                                                                                                                                                                                               |
| ------------------------------------------------------------ | --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Taux par défaut d'un apporteur                               | 10 %            | Proposé à la création d'un compte apporteur d'affaires.                                                                                                                                                                                                             |
| Retenue sur commissions                                      | 0 %             | Retenue à la source déduite des commissions payées aux commerciaux indépendants, apporteurs d'affaires et partenaires d'influence. À fixer après validation par un fiscaliste.                                                                                      |
| Délai de rétractation NEXTBOXX                               | 15 jours        | Jours après l'admission de l'apprenant avant que la commission de la première tranche soit due ; en cas de rétractation dans ce délai, elle est reprise.                                                                                                            |
| Prime de nouveau pays                                        | 50000 FCFA      | Versée une seule fois par pays au commercial indépendant lié par un contrat hors du Togo, à sa première vente encaissée dans le pays.                                                                                                                               |
| Maintenance hors Togo — durée                                | 24 mois         | Nombre de mois après le rattachement du client pendant lesquels la part de maintenance est due.                                                                                                                                                                     |
| Jour de génération des fiches                                | 1               | Jour du mois où Naia établit les fiches de commissions du mois précédent.                                                                                                                                                                                           |
| Délai de réponse à une fiche                                 | 5 jours ouvrés  | Jours ouvrés laissés au bénéficiaire pour valider ou contester sa fiche ; sans réponse, elle est réputée validée.                                                                                                                                                   |
| Délai de paiement d'une fiche                                | 5 jours ouvrés  | Jours ouvrés après la validation d'une fiche de commissions pour la payer ; passé ce délai, la caisse est alertée.                                                                                                                                                  |
| Paiement des commissions à l'encaissement : date de bascule  | vide            | À partir de cette date (AAAA-MM-JJ), chaque commission est payée ligne par ligne, 3 jours ouvrés après l'encaissement ; avant, et tant que le réglage est vide, les fiches mensuelles de l'ancien régime s'appliquent. Les fiches déjà émises finissent leur cours. |
| Délai de paiement d'une commission à l'encaissement          | 3 jours ouvrés  | Jours ouvrés entre l'encaissement et la libération de l'ordre de paiement de la commission (nouveau régime).                                                                                                                                                        |
| Délai de contestation d'un paiement par le membre            | 5 jours ouvrés  | Jours ouvrés après la date du reçu pendant lesquels le membre peut contester le paiement d'une commission.                                                                                                                                                          |
| Délai de décision sur une contestation                       | 10 jours ouvrés | Jours ouvrés dont la Direction dispose pour trancher la contestation d'un membre ; au-delà, une alerte de retard est envoyée.                                                                                                                                       |
| Part de celui qui a mené au paiement (partage de commission) | 70 %            | Part du commercial qui a conduit l'établissement jusqu'au paiement de la licence ; l'autre participant reçoit le reste. S'applique aux partages enregistrés ensuite : un partage déjà décidé garde ses parts.                                                       |
| Taux minimum d'un apporteur de projets                       | 5 %             | Borne basse du taux de commission convenu dans le contrat d'apporteur d'affaires. Ne peut pas dépasser le taux maximum.                                                                                                                                             |
| Taux maximum d'un apporteur de projets                       | 15 %            | Borne haute du taux de commission convenu dans le contrat d'apporteur d'affaires. Ne peut pas être inférieur au taux minimum.                                                                                                                                       |
| Mois commissionnés d'un service SEDVER                       | 12 mois         | Nombre de mois d'un service SEDVER qui donnent droit à commission (annexe C.6). Sans effet tant que le réseau ne vend pas SEDVER.                                                                                                                                   |

### Paiements

| Réglage                             | Défaut      | Effet                                                                                                                                                                                                                                                                                                                          |
| ----------------------------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Paiement en deux tranches           | Non         | Laisser sur « Non » tant que l'équipe ERA n'a pas confirmé qu'ERA lit la date d'expiration de la clé : tant que c'est « Non », l'option « Deux tranches » n'est proposée nulle part.                                                                                                                                           |
| Première tranche                    | 60 %        | Part de la licence payée à la commande pour un établissement qui paie en deux tranches.                                                                                                                                                                                                                                        |
| Solde : délai minimal               | 3 mois      | Le solde est fixé au plus tôt à ce nombre de mois après l'envoi de la proposition.                                                                                                                                                                                                                                             |
| Solde : délai maximal               | 6 mois      | Le solde est fixé au plus tard à ce nombre de mois après l'envoi de la proposition.                                                                                                                                                                                                                                            |
| Solde : rappel avant l'échéance     | 7 jours     | Jours avant l'échéance du solde où le client et le membre rattaché reçoivent un rappel (une seule fois).                                                                                                                                                                                                                       |
| Solde : jours de grâce              | 15 jours    | Jours après l'échéance du solde impayé avant que la clé provisoire expire ; c'est aussi la durée ajoutée à l'échéance dans la clé provisoire.                                                                                                                                                                                  |
| Plan d'échéances proposé par défaut | 50@0, 50@30 | Échéances préremplies par le bouton « Fractionner le paiement » d'une proposition, au format pourcentage@jours : « 50@0, 50@30 » = 50 % à l'envoi puis 50 % 30 jours plus tard. De 2 à 6 échéances, de plus en plus tardives (0 à 365 jours après l'envoi), dont la somme fait 100 %. Le commercial peut ensuite les modifier. |
| Écart entre deux échéances ajoutées | 30 jours    | Nombre de jours ajouté à la dernière échéance quand le commercial ajoute une échéance à la main dans une proposition.                                                                                                                                                                                                          |

### Licences

| Réglage                                   | Défaut         | Effet                                                                                                                                                                                              |
| ----------------------------------------- | -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Alerte « Clé non vérifiée »               | 3 jours        | Jours sans vérification de la clé avant l'alerte à l'administrateur et au revendeur (une seule fois).                                                                                              |
| Passage en lecture seule                  | 7 jours        | Jours sans vérification de la clé avant que l'installation passe en « Lecture seule » ; la vérification suivante la rétablit.                                                                      |
| Vérification quotidienne exigée           | Non            | Laisser sur « Non » tant que l'équipe ERA n'a pas mis l'appel quotidien en service : tant que c'est « Non », aucune alerte n'est envoyée et aucune installation n'est marquée.                     |
| Version d'ERA pour la clé liée au domaine | Non renseignée | Première version d'ERA qui lit la nouvelle clé, liée au seul domaine. Laisser vide tant que l'équipe ERA ne l'a pas donnée : tant que c'est vide, les clés restent liées au domaine et au serveur. |

### Revendeurs

| Réglage                                           | Défaut         | Effet                                                                                                                                                                                                                                                               |
| ------------------------------------------------- | -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Délai d'activation d'une commande                 | 5 jours        | Jours ouvrés après le paiement complet d'un bon de commande d'activation ; au-delà, la Direction et l'administrateur sont alertés.                                                                                                                                  |
| Première relance de maintenance                   | 30 jours       | Jours avant l'échéance annuelle de maintenance où le revendeur reçoit sa première relance.                                                                                                                                                                          |
| Seconde relance de maintenance                    | 7 jours        | Jours avant l'échéance où le revendeur reçoit sa seconde relance.                                                                                                                                                                                                   |
| Délai avant coupure de la maintenance             | 15 jours       | Jours après l'échéance impayée où la maintenance de l'établissement est coupée (mises à jour, alertes, support N2).                                                                                                                                                 |
| Volume annuel minimal en marque blanche           | 5 activations  | Activations payées sur la fenêtre de volume (12 mois par défaut), tous pôles ; en dessous, la Direction est alertée à la date anniversaire de l'agrément.                                                                                                           |
| Objectif d'exclusivité, standard                  | 7 activations  | Activations payées sur la fenêtre de volume (12 mois par défaut) pour obtenir et renouveler l'exclusivité (voie « objectif »).                                                                                                                                      |
| Objectif d'exclusivité, marque blanche            | 10 activations | Activations payées sur la fenêtre de volume (12 mois par défaut) pour obtenir et renouveler l'exclusivité (voie « objectif »).                                                                                                                                      |
| Achat d'avance pour l'exclusivité, standard       | 3 activations  | Activations payées à la signature de l'avenant (voie « achat d'avance »).                                                                                                                                                                                           |
| Achat d'avance pour l'exclusivité, marque blanche | 5 activations  | Activations payées à la signature de l'avenant (voie « achat d'avance »).                                                                                                                                                                                           |
| Inactivité d'un membre en place (exclusivité)     | 12 mois        | Mois sans vente ni piste après lesquels un membre de la liste d'une exclusivité est signalé à la Direction, qui peut le retirer.                                                                                                                                    |
| Liste des établissements d'un revendeur résilié   | 15 jours       | Jours laissés à un revendeur dont le contrat prend fin pour remettre la liste de ses établissements et de leurs contacts.                                                                                                                                           |
| Prise en charge d'un ticket P1                    | 2 heures       | Heures ouvrées (dans la journée de travail, heure de Lomé) pour prendre en charge un ticket N2 bloquant ; au-delà, la Direction, l'administrateur et le Support sont alertés.                                                                                       |
| Prise en charge d'un ticket P2                    | 4 heures       | Heures ouvrées (dans la journée de travail, heure de Lomé) pour prendre en charge un ticket N2 majeur.                                                                                                                                                              |
| Prise en charge d'un ticket P3                    | 9 heures       | Heures ouvrées (dans la journée de travail, heure de Lomé) pour prendre en charge un ticket N2 mineur. Avec la journée de 8 h 30 à 17 h 30, 9 h = 1 jour ouvré et 18 h = 2 jours ouvrés.                                                                            |
| Prise en charge d'un ticket P4                    | 18 heures      | Heures ouvrées (dans la journée de travail, heure de Lomé) pour prendre en charge une demande N2. Avec la journée de 8 h 30 à 17 h 30, 9 h = 1 jour ouvré et 18 h = 2 jours ouvrés.                                                                                 |
| Solution d'un ticket P1                           | 9 heures       | Heures ouvrées (dans la journée de travail, heure de Lomé) pour apporter la solution ou un contournement à un ticket N2 bloquant. Avec la journée de 8 h 30 à 17 h 30, 9 h = 1 jour ouvré et 18 h = 2 jours ouvrés.                                                 |
| Solution d'un ticket P2                           | 18 heures      | Heures ouvrées (dans la journée de travail, heure de Lomé) pour apporter la solution ou un contournement à un ticket N2 majeur. Avec la journée de 8 h 30 à 17 h 30, 9 h = 1 jour ouvré et 18 h = 2 jours ouvrés.                                                   |
| Fenêtre de volume d'un revendeur                  | 12 mois        | Mois pris en compte pour compter les activations payées (minimum de la marque blanche, objectifs d'exclusivité), et écart entre deux contrôles annuels : prochain contrôle de volume, renouvellement d'une exclusivité. Les dates déjà enregistrées ne bougent pas. |
| Cycle de maintenance d'une installation           | 12 mois        | Mois entre la mise en service d'une installation et sa première maintenance due, puis entre deux maintenances. Les échéances déjà enregistrées ne bougent pas ; la grille de prix reste libellée « dès la 2e année ».                                               |

### SEDVER

| Réglage                                          | Défaut   | Effet                                                                                                                                                                                                                                                            |
| ------------------------------------------------ | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Renouvellement SEDVER : alerte à la Direction    | 3 mois   | Mois avant la date de renouvellement où la Direction est alertée et où la facture est préparée. Doit rester la plus longue des étapes. Un renouvellement déjà créé garde ses dates ; les textes des messages, modifiables par la Direction, ne sont pas changés. |
| Renouvellement SEDVER : relance                  | 1 mois   | Mois avant la date de renouvellement de la relance du client. Doit rester entre l'alerte et l'e-mail avec WhatsApp.                                                                                                                                              |
| Renouvellement SEDVER : e-mail et WhatsApp       | 14 jours | Jours avant la date de renouvellement de la relance par e-mail et par WhatsApp. Doit rester entre la relance et l'avertissement de coupure.                                                                                                                      |
| Renouvellement SEDVER : avertissement de coupure | 3 jours  | Jours avant la date de renouvellement de l'avertissement de coupure. La coupure a lieu le jour du renouvellement.                                                                                                                                                |
| Validité du lien de facture SEDVER               | 1 mois   | Mois après la date de renouvellement pendant lesquels le lien de la facture, envoyé à un contact sans compte (le revendeur d'un établissement), reste valable.                                                                                                   |

### Caisse

Les jours des rappels et des relances sont réglés par la Direction, dans **Finances > Paramètres**.

| Réglage                                           | Défaut    | Effet                                                                                                                                                                      |
| ------------------------------------------------- | --------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Pause avant paiement                              | 48 heures | Délai pendant lequel un ordre de paiement automatique reste en pause : l'Administrateur ou la Direction peut le suspendre ou l'annuler.                                    |
| Délai de grâce                                    | 30 jours  | Après ce délai, un impayé est signalé à la Direction, qui décide du blocage (section 7).                                                                                   |
| Préavis avant blocage d'un produit                | 7 jours   | Après le délai de grâce, le client d'ERA ou d'ELEIS est prévenu ; son produit est bloqué à la fin de ce préavis s'il n'a pas payé.                                         |
| Adresse de l'équipe SEDVER                        | vide      | Un impayé d'un serveur SEDVER (VPS, cloud, dédié) encaissé par la Caisse lui est signalé après le délai de grâce : elle décide de la suspension (section 7).               |
| Restitution des données d'un hébergement suspendu | 3 mois    | Mois pendant lesquels les données d'un client dont l'hébergement est suspendu pour impayé sont conservées et restituables ; cités dans l'avis de blocage envoyé au client. |

### Facturation

| Réglage                | Défaut   | Effet                                                             |
| ---------------------- | -------- | ----------------------------------------------------------------- |
| Échéance d'une facture | 15 jours | Délai de paiement proposé par défaut à la création d'une facture. |

### Support

| Réglage                                       | Défaut                   | Effet                                                                                                                                                                                                                                                                                                       |
| --------------------------------------------- | ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Publication du planning d’astreinte           | 1                        | Nombre de semaines avant son début auquel une semaine d’astreinte doit être publiée (de 1 à 4).                                                                                                                                                                                                             |
| Intervention sur un P1                        | 4 heures                 | Délai d'intervention sur un ticket P1, compté 24 h sur 24, week-ends et jours fériés compris.                                                                                                                                                                                                               |
| Correction d'un P2                            | 5 jours ouvrés           | Délai de correction ou de contournement d'un ticket P2.                                                                                                                                                                                                                                                     |
| Réponse à un P3                               | 1 jour ouvré             | Délai de première réponse à un ticket P3.                                                                                                                                                                                                                                                                   |
| Réponse à un P4                               | 10 jours ouvrés          | Délai de première réponse à un ticket P4.                                                                                                                                                                                                                                                                   |
| Clôture sans réponse                          | 3 jours ouvrés           | Un ticket client résolu et laissé sans réponse se clôt après ce délai.                                                                                                                                                                                                                                      |
| Compte rendu d'un P1                          | 5 jours ouvrés           | Délai de dépôt du compte rendu après la résolution d'un P1.                                                                                                                                                                                                                                                 |
| Incident sur des données : Direction          | 12 heures                | Heures réelles pour informer la Direction.                                                                                                                                                                                                                                                                  |
| Incident sur des données : clients            | 72 heures                | Heures réelles pour informer les clients concernés.                                                                                                                                                                                                                                                         |
| Délai de réponse                              | 24 h (24 = 1 jour ouvré) | Délai pour répondre à un ticket sans priorité (dont les demandes du réseau commercial et de NEXTBOXX), où 24 vaut un jour ouvré, compté dans la journée ouvrée (heure de Lomé).                                                                                                                             |
| Délai d'une visite d'évaluation               | 5 jours ouvrés           | Jours ouvrés, après la demande, pour réaliser une visite d'évaluation (GED, module ERA).                                                                                                                                                                                                                    |
| Délais de la licence ELEIS                    | 4,24,72 heures           | Délais d'un ticket ELEIS avec gravité d'un client sous licence : l'échéance retenue est la plus proche entre celle-ci et celle de la priorité. Critique, majeure, mineure, séparés par des virgules. Majeure et mineure : 24 vaut un jour ouvré. Critique : heures comptées jour et nuit, les jours ouvrés. |
| Début de la journée ouvrée                    | 08:30                    | Heure de Lomé (HH:MM) à laquelle les délais des tickets commencent à courir, les jours ouvrés hors jours fériés.                                                                                                                                                                                            |
| Fin de la journée ouvrée                      | 17:30                    | Heure de Lomé (HH:MM) à laquelle ils s'arrêtent ; elle doit suivre le début.                                                                                                                                                                                                                                |
| Alerte avant dépassement                      | 75 %                     | Part du délai écoulée à laquelle l'agent est alerté ; au dépassement, le ticket est escaladé à la Direction.                                                                                                                                                                                                |
| Durées d'accès à distance proposées au client | 1,2,4,8,24 heures        | Durées, en heures, proposées au client qui autorise une intervention à distance. De 1 à 8 valeurs séparées par des virgules, de 1 à 168, par ordre croissant (par exemple 1,2,4,8,24).                                                                                                                      |
| Heure limite de saisie des sauvegardes        | 10:00                    | Heure de Lomé à partir de laquelle une sauvegarde non saisie un jour ouvré est alertée.                                                                                                                                                                                                                     |
| Premier questionnaire de satisfaction         | 3 mois                   | Délai après la mise en ligne d'une école.                                                                                                                                                                                                                                                                   |
| Note qui demande un appel                     | 7 sur 10                 | Sous cette note, le responsable Support appelle l'école.                                                                                                                                                                                                                                                    |

### Formation

| Réglage                                      | Défaut     | Effet                                                                                                                                     |
| -------------------------------------------- | ---------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Seuil du quiz                                | 80 %       | Score minimal au quiz pour valider une formation de commercial indépendant, d'apporteur d'affaires ou de partenaire d'influence.          |
| Délai de formation du commercial indépendant | 10 jours   | La formation du commercial indépendant doit être validée dans ce délai après la création de son compte ; au-delà, une alerte est levée.   |
| Délai entre deux tentatives au quiz          | 30 minutes | Temps d'attente avant de repasser le quiz en ligne après un échec. 0 permet de recommencer tout de suite. Les tentatives sont illimitées. |

### Parcours d’arrivée

| Réglage                       | Défaut                      | Effet                                                                                                                                                                     |
| ----------------------------- | --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Validité du lien d'invitation | 7 jours                     | Durée de validité du lien personnel envoyé au candidat ; un lien expiré se renvoie en un clic.                                                                            |
| Contre-signature              | automatic                   | « automatic » : signature préenregistrée de la Direction dès la signature du candidat ; « manual » : la Direction contre-signe elle-même. À faire valider par un juriste. |
| Représentant d'edPage group   | La Direction d’edPage group | Nom et qualité imprimés dans les contrats, conventions et chartes.                                                                                                        |

### Sécurité

| Réglage                             | Défaut   | Effet                                                                                                                                                                           |
| ----------------------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Durée de mémorisation d'un appareil | 30 jours | Jours pendant lesquels un navigateur mémorisé après un code de connexion envoyé par e-mail n'a plus à le ressaisir. Le code lui-même (15 minutes, 5 essais) n'est pas réglable. |

### Projets

| Réglage                                | Défaut  | Effet                                                                                                                                                                            |
| -------------------------------------- | ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Tâches à échéance dans « Aujourd'hui » | 2 jours | Les tâches des projets d'un chef de projet qui arrivent à échéance dans ce nombre de jours (ou déjà en retard) apparaissent sur sa page d'accueil. 0 : seulement celles du jour. |

### RH

| Réglage                                | Défaut   | Effet                                                                                                     |
| -------------------------------------- | -------- | --------------------------------------------------------------------------------------------------------- |
| Alerte d'échéance du personnel         | 30 jours | Jours avant une fin de période d'essai ou de contrat à durée déterminée où le gestionnaire RH est alerté. |
| Conservation des dossiers du personnel | 5 ans    | Durée de conservation après le départ, à faire valider par un juriste.                                    |
| Étapes d'une arrivée                   | vide     | Libellés séparés par « ; ». Vide : les étapes prévues. Pour y revenir, saisir « ; ».                      |
| Étapes d'un départ                     | vide     | Même règle. Une procédure déjà ouverte garde ses étapes.                                                  |

### Paie

| Réglage                                 | Défaut | Effet                                                               |
| --------------------------------------- | ------ | ------------------------------------------------------------------- |
| Échéance des charges sociales et impôts | 15     | Jour du mois suivant où les cotisations et l'impôt retenu sont dus. |

## Revendeurs et serveurs

La Direction tient la fiche des revendeurs : voir [le guide de la Direction](./direction#revendeurs-agrees). Voici votre part.

- **Créer le compte** d'un revendeur : **Nouveau revendeur**, dans le menu **Utilisateurs**.
- **Offres et prix** : **Paramétrage et accès > Marques > Offres et prix**, dont l'onglet **Barèmes revendeurs** et le catalogue des licences. Le prix revendeur est calculé, jamais saisi.
- **Prix sur devis** (GED, modules ERA) : **Paramétrage et accès > Marques > Prix sur devis**.

**Registre des installations et paramètres d'accès.** Le registre **Clients et contrats > Installations** liste **toutes** les installations ERA, quel que soit le vendeur (edPage, réseau ou revendeur), avec le vendeur, l'hébergement, le domaine, la dernière vérification et le statut (filtre par statut). Vous pouvez **Renseigner le serveur** (mode d'hébergement, domaine, paramètres d'accès) : les paramètres sont chiffrés et vous **ne pouvez pas les relire**, car seules la Direction et l'équipe Support et Opérations les lisent, avec une ligne au journal à chaque lecture. Le service annexe s'appelle **préparation du serveur de l'établissement**.

**Clés de licence signées.** Dans le registre (**Clients et contrats > Installations**), colonne **Hébergement et clé**, seuls l'administrateur et la Direction voient la clé de licence ; **Enregistrer le serveur** et **Changer de serveur** vous sont réservés. Quand l'équipe ERA vous donne le **domaine** et l'**empreinte** de son serveur, utilisez **Enregistrer le serveur** : Naia émet la clé signée, vous la copiez (bouton **Copier la clé**, relisible plus tard) et la remettez à l'équipe ERA. Cela vaut pour une vente directe comme pour un revendeur qui n'a pas encore d'empreinte. Si le serveur ou l'adresse change, **Changer de serveur** (motif obligatoire) émet une nouvelle clé et révoque les anciennes. Chaque jour ERA vérifie sa clé auprès de Naia : sans vérification depuis 3 jours, vous et le revendeur recevez l'alerte « Clé non vérifiée » ; à 7 jours, l'installation passe en **Lecture seule**, puis revient à **Active** à la vérification suivante. Ces alertes ne partent qu'une fois **Vérification quotidienne exigée** passée à « Oui » (Paramètres > Licences). Laissez « Non » jusqu'à ce que l'équipe ERA confirme que l'appel quotidien est en service. L'alerte « Clé sur deux serveurs » vous arrive aussi, comme à la Direction et au Support.

**Support N2** (le support de niveau 2 reprend ce que le revendeur ne résout pas seul) : **Support et opérations > Revendeurs**. L'agent support traite ces tickets avec vous. La liste des tickets ouverts met d'abord ceux en retard de prise en charge, puis suit la priorité. Ouvrez un ticket, **Prendre en charge** (en haut de la fiche), répondez, puis choisissez le statut après envoi. Une **note interne** reste entre vous. Pour un établissement en marque blanche, la réponse est transmise telle quelle par le revendeur : n'y nommez ni edPage, ni Naia, ni une marque (Naia refuse l'envoi), et ne contactez jamais l'établissement.

**Noms de domaine.** Dans l'onglet **Noms de domaine** du registre des installations, vous pouvez **Renseigner le titulaire** du domaine d'un établissement ERA (établissement, revendeur ou SEDVER) et lire les domaines **À transférer**. Les **clés permanentes** sont réservées à la Direction. Une installation dont la clé permanente est au registre n'est plus signalée « Clé non vérifiée » ni mise en lecture seule pour ce motif.

## Hébergements SEDVER

SEDVER est l'activité d'hébergement de sites d'edPage. **Paramétrage et accès > Plateformes > SEDVER** (administrateur et Direction) liste les hébergements des clients de SEDVER, par échéance : client, domaine, échéance, montant annuel, **source et date de réception** (WHMCS, reprise ou saisie à la main) et état (actif, suspendu, terminé). Filtrez par état ou par source, ou cherchez un domaine ou un client.

- **Fiche d'un hébergement** : domaine, serveur, certificat SSL, sauvegardes, infrastructure physique, dernière facture, et l'origine de l'information. L'historique dessous garde les réceptions et les corrections, avec la valeur avant et après.
- **Corriger** une donnée reçue : pour un hébergement venu de SEDVER, un **Motif** est demandé. La correction est enregistrée au journal (qui, quand, avant, après). La source et la date de réception restent celles du dernier message reçu.
- **Saisir un hébergement** : pour un hébergement que SEDVER n'a pas envoyé (source « Saisie à la main »). Un client ne peut pas avoir deux fois le même domaine ; une ligne peut porter plusieurs domaines, tels que le client est facturé.
- La **fiche du client**, tenue par la Direction, liste ses hébergements et leur échéance. Un client qui a des hébergements ne peut pas être supprimé.
- Les hébergements nouveaux n'arrivent pas encore tout seuls : WHMCS n'envoie ni domaine ni échéance, il faut un flux côté SEDVER (voir l'API). D'ici là, saisissez-les à la main. Le cycle de renouvellement part de l'échéance : voir **Renouvellements SEDVER** ci-dessous.

## Renouvellements SEDVER

La **Direction** valide les factures de renouvellement SEDVER ; vous les lisez (**Paramétrage et accès > Plateformes > Renouvellements**) et vous traitez ce qui vous revient : quand une facture impayée passe le renouvellement à « Coupé » le jour de l'échéance, **vous êtes notifié** (ainsi que l'adresse de l'équipe SEDVER, si elle est réglée) et la coupure technique reste à faire à la main dans SEDVER. Au paiement, l'hébergement redevient actif et vous êtes prévenu de rétablir le service.

Les textes des messages et le compte responsable des projets « Hébergement SEDVER » sont modifiés par la Direction seule (**Paramétrage et accès > Plateformes > Messages SEDVER**) ; vous les lisez. Le détail du cycle (alerte à trois mois, validation, rappels, revendeurs) est dans [le guide de la Direction](./direction#renouvellements-sedver).

**Paramétrage et accès > Plateformes > Kura et Sève** est en lecture pour vous comme pour la Direction (voir [Kura et Sève](./direction#kura-et-seve)) ; les messages échangés avec Kura sont listés dans **Paramétrage et accès > Plateformes > Échanges**.

## Inventaire des accès

Sous **Support et opérations > Accès**, vous pouvez **Ajouter un accès** et **Retirer** un accès. La revue trimestrielle revient à l’Ingénierie, et à vous seulement s’il n’y a personne en Ingénierie. N’écrivez aucun mot de passe, clé ni jeton. Voir le [guide Équipe support](./equipe-support#acces).

## Déposer et classer un document

**Documents > Archives** : **Déposer**, puis **Documents reçus**. Le principe : _Naia propose, une personne valide, puis Naia range._ Rien n'est rangé sans validation, et le fichier d'origine n'est jamais modifié.

1. **Déposer.** Glissez un fichier ou un lot (50 au plus, 25 Mo chacun ; PDF, Word, Excel, PowerPoint, OpenDocument, PNG, JPG). Un fichier déjà reçu (même contenu) est refusé comme doublon, avec un renvoi vers l'existant.
2. **Lire la proposition.** Dans **Documents reçus**, ouvrez le document. L'aperçu (PDF, images) est affiché, avec les boutons **Ouvrir** (nouvel onglet) et **Télécharger le fichier**. L'onglet **Classement** contient la proposition : série, numéro d'émission, client, projet, dossier, confidentialité. L'onglet **Lu par Naia** montre ce que Naia a lu (référence du modèle, numéro de projet, numéro d'émission, version, date) et l'onglet **Le fichier**, qui l'a déposé, quand et comment. Le numéro proposé est le prochain numéro libre ; il n'est pris qu'à la validation.
3. **Corriger si besoin.** Changez la série, le projet, le client, le dossier ou la confidentialité. Toute correction est enregistrée au journal (qui, quand, avant, après).
4. **Valider** (un clic si la proposition convient) ou **Rejeter** (avec un motif). Le document est rangé chez le client et le projet ; le fichier d'origine reste tel quel.
5. **Diffuser au client.** Un document de niveau **client** ou **public** n'apparaît dans l'espace du client qu'une fois diffusé par la Direction ou l'administrateur : le client reçoit un e-mail avec un lien vers Naia, jamais le fichier en pièce jointe.

Cas particuliers : sans référence, Naia propose une série d'après le nom et le texte (confiance basse) ; une **nouvelle version** (même référence, même projet) remplace la précédente, qui reste en historique ; une version **plus ancienne** est signalée par une alerte, et ne se valide qu'après confirmation explicite (tracée) ; un document sans projet est rangé sur le client seul.

Niveaux : **public** et **client** (visibles du client une fois diffusés), **interne** (le personnel edPage, selon ses droits sur le projet), **restreint** (administrateur, Direction et déposant : pièces d'identité, statuts, commissions, codes). Un document interne n'est jamais diffusé au client.

Avertissements : à la lecture, Naia signale (sans jamais bloquer) un document de la série **COM** qui contient « edPage group », le RCCM ou le NIF, et un document **interne** ou **restreint** qui ne porte pas la mention « Confidentiel ». L'encadré orange s'affiche en haut de la fiche, avant la validation : corrigez le document, ou validez si l'avertissement est sans objet. Rien n'est contrôlé dans une image.

Documents d'avant 2026 : Naia lit la date du document (vous pouvez la corriger dans le champ **Date du document**). Avant 2026, le document reçoit à la validation un numéro **ANT-AAAA-NNN** (un compteur par année, ex. ANT-2024-001) à la place d'un numéro d'émission ; le numéro qu'il portait est gardé (dans la référence si elle est vide, sinon au journal).

### Documents hors Naia

**Documents > Registre de codification > Fiches de référence** (documents hors Naia) : les fiches de référence des documents que Naia ne stocke pas (guides, formations, références, communication, concours, séances, événements). Une fiche donne le **code** (ex. edPage-ADC-SE-12), le **titre**, la **version**, la **série** (COM, CO, SE, EV, CI, AA, PI, JUR, INT, REF), l'**emplacement** du document et sa **confidentialité** ; elle ne contient aucun fichier. Cherchez par code ou titre, créez une fiche (le code doit être unique et de la série choisie) ou ouvrez-en une pour la modifier : en bas de la fiche, l'**historique** montre qui a changé quoi, et quand.

Vous voyez et validez tous les documents reçus, et vous pouvez diffuser au client comme la Direction.

## Rechercher un document, consulter les modèles et les procédures {#documents-recherche}

Ces trois écrans du menu **Documents** sont ouverts aux comptes internes d'edPage. Les clients, les prestataires, le réseau et les revendeurs ne les voient pas : leurs documents restent dans leur propre espace.

### Recherche

**Documents > Archives > Recherche** réunit les documents que vous pouvez déjà ouvrir ailleurs dans Naia, et rien de plus : un document qui vous est fermé n'apparaît pas, titre compris. Cherchez par numéro, titre, client ou projet, et filtrez par type, objet, étape, confidentialité, statut ou année. Un filtre qui n'aurait qu'un seul choix n'est pas affiché. Cliquez sur le titre pour ouvrir le document. La Direction a en plus **Exporter (Excel)**, qui reprend la liste filtrée ; l'export est noté au journal.

Ne sont pas dans la recherche : les justificatifs et les pièces jointes, les bulletins de paie, les pièces du dossier d'une personne, les attestations et supports de formation, les certificats de travail, les exports et les fichiers reçus qui ne sont pas encore classés (ils restent dans **Documents reçus**).

### Tous les modèles

**Documents > Modèles > Tous les modèles** liste les modèles à partir desquels Naia produit des documents, avec leur domaine, leur version et leur état :

- **En vigueur** : Naia produit avec ce modèle ;
- **Non publié** : aucune version n'est publiée, rien ne peut être produit ;
- **Désactivé** : un modèle Word ou un type de projet désactivé. Un type désactivé ne peut plus être choisi ; un projet issu d'une commande déjà convenue garde ses phases et ses jalons ;
- **Remplacé** : une version plus ancienne, affichée seulement si vous choisissez cet état.

La page ne modifie rien : quand vous en avez le droit, le titre mène à la page qui gère le modèle. Les modèles du personnel ne sont montrés qu'à la Direction, à la Finance et à l'administrateur, les modèles Word qu'à la Direction.

### Procédures

**Documents > Manuel de procédures** affiche le manuel de procédures (REF-23), en lecture : code, titre, responsable, déclencheur, recherche par mot, puis une fiche avec les étapes, la preuve et le délai, et la version du manuel. Tant que le fichier du manuel n'a pas été importé, la page est vide.

La Direction seule importe une version : sous **Importer une version du manuel**, **Télécharger la première ligne à remplir** donne les colonnes. Choisissez le fichier (CSV ou Excel, 1 Mo au plus), saisissez la **Version du manuel**, cliquez **Voir l'aperçu**, puis **Enregistrer cette version**. Une seule ligne en erreur refuse tout le fichier, et chaque erreur indique sa ligne. Les anciennes versions restent lisibles (**Lire cette version**). Le texte est affiché tel quel : un lien ou une image écrits dans le fichier ne sont pas suivis.

Quand une procédure cite un sous-menu (par son numéro, par exemple 7.3), son code s'affiche en haut des pages de ce sous-menu, et sa fiche propose **Ouvrir** l'écran. Ces liens n'apparaissent qu'à qui a accès à l'écran.

## Sécurité

Le journal d'audit (**Paramétrage et accès > Journal d’activité**) retrace les actions faites sur la plateforme.

## Support de premier niveau

Les demandes des utilisateurs arrivent au support (<support@edpage.net> et formulaire Naia), traité par l'[équipe support](./equipe-support). Vous intervenez quand la résolution relève de vous : accès ou compte suspendu à tort. Une facture à corriger ou un projet à débloquer relèvent de la Direction. Le détail des demandes est dans le guide de l'[équipe support](./equipe-support).
