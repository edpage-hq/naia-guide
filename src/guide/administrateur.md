---
layout: doc
---

# Guide — Administrateur

Gérer les comptes, la facturation et les paramètres, et valider les opérations de la Caisse.

Les sigles de cette page (ERA, SEDVER, BCA, RV-02, N2…) sont expliqués dans le [glossaire](./glossaire). Votre première connexion est décrite dans l'[introduction](./introduction).

En tant qu'Administrateur, vous avez accès à presque toute la plateforme. Trois choses vous restent fermées : les dossiers RH et la paie (gestionnaire RH et Direction), les réglages que seule la Direction voit (plafond du responsable d'Unité, seuils des ordres de paiement, taux de commission des marques, taux de la remise du code partenaire, coordonnées de paiement SEDVER, compte responsable des projets SEDVER) et la **décision** sur une contestation de paiement de commission (la Direction seule tranche). La double authentification est obligatoire pour vous (voir [Sécurité du compte](./introduction#double-authentification)).

## Chaque jour

Vous avez beaucoup de rôles : Naia vous prévient par la page **Accueil**, par des notifications, et par ce qu'elle fait seule chaque nuit.

**Sur Accueil** (bloc « Mes tâches »). Chaque groupe montre les plus anciens éléments et leur total :

- **Dépenses à approuver** (les charges sociales et impôts préparés par la paie) et **Transferts entre caisses à valider** : les opérations des autres, que vous validez (jamais les vôtres, sauf si vous êtes le seul administrateur) ;
- **Dépenses à ordonner ou à payer**, **Ordres de paiement à régler** et **Virements à confirmer** : ce que la Caisse doit encore faire, comme le caissier ;
- **Demandes de compte** (envoyées par le gestionnaire RH) et **Soumissions à valider** (envoyées par les pôles) ;
- **Prix de devis à fixer** (GED, modules).

**Ce qui n'arrive que par notification.** Ouvrez vos notifications chaque matin :

- un paiement **en retard** sur un projet : à vous de décider de bloquer ou non (voir [Blocage pour impayé](#blocage-pour-impaye-et-securite)) ; <!-- markdownlint-disable-line MD051 -->
- un renouvellement SEDVER passé à « Coupé » (coupure à faire à la main) ou payé après coupure (service à rétablir) ;
- les alertes de licence : « Clé non vérifiée » (seulement quand « Vérification quotidienne exigée » est sur « Oui ») et clé utilisée sur deux serveurs ;
- une activation payée mais **en retard**.

**Ce que Naia fait seule.** Une sauvegarde de la base vers 1 h 30 ; les relances d'impayés, les rappels d'échéances de tâches et la préparation des renouvellements SEDVER vers 8 h ; la libération des ordres de paiement après leur pause toutes les 5 minutes ; la libération des commissions retenues vers 6 h ; le bilan mensuel des pistes le 1er du mois.

**Chaque matin.** Ouvrez **Accueil** et traitez les validations de la Caisse, puis les demandes de compte et les soumissions. Lisez vos notifications. Si un envoi ou un échange avec un produit a échoué, renvoyez-le depuis **Paramétrage et accès > Plateformes > Échanges**.

**Chaque mois.** Passez en revue les comptes actifs et leurs rôles (suspendez ceux qui ne servent plus), les produits WHMCS à classer, les messages en erreur, les hébergements SEDVER dont l'échéance approche et l'historique récent des **Paramètres**. Relisez le journal d'audit (**Paramétrage et accès > Journal d’activité**) si quelque chose vous a surpris.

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
- Pour un commercial indépendant ou un apporteur, choisissez les **marques confiées** sur sa fiche (avec le pays et les pôles, à la création). Sous l'exclusivité d'un revendeur pour ce pays, cette marque et ces pôles, la création est refusée avec un message. Une marque retirée l'est après un préavis de 15 jours ; la reconfier pendant le préavis l'annule.

## Droits d'accès {#droits-acces}

**Paramétrage et accès > Utilisateurs et rôles > Droits** montre qui peut faire quoi : une ligne par écran du back-office, une colonne par profil. Dans chaque case : **V** voir tout, **v** voir les siens, **C** créer, **c** créer pour soi, **M** modifier, **m** modifier le sien, **A** valider, **X** exporter, **—** aucun droit. Une personne qui a plusieurs rôles additionne leurs droits.

- **Préparer un changement** : cliquez sur une case, cochez les droits voulus et envoyez. Le changement n'a **aucun effet** tant que la Direction ne l'a pas validé. Il est visible dans l'onglet **À valider**. Un second changement sur la même case remplace le premier ; recocher les droits en vigueur retire la demande.
- **Ce qui ne change pas** : la ligne des paramètres sensibles (10.4) n'est pas modifiable, et la Direction garde toujours la main sur les utilisateurs et rôles (10.1).
- **Pour l'instant, la grille ne bloque personne** : les accès restent ceux décrits dans ce guide. Naia note seulement les cas où la grille répondrait autrement, pour les corriger avant de la mettre en service.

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

- **Clients et contrats > Clients > Clients** : clients et prestataires externes ;
- **Paramétrage et accès > Paramètres généraux > Types de projet** : phases, jalons et pourcentages de facturation par défaut de chaque type, qui pré-remplissent un nouveau projet ;
- **Paramétrage et accès > Paramètres généraux > Devises** ;
- **Paramétrage et accès > Paramètres généraux > Réglages** : les réglages du back-office, rangés par onglet (voir [Réglages du back-office](#reglages-du-back-office)) ; <!-- markdownlint-disable-line MD051 -->
- **Paramétrage et accès > Paramètres généraux > Papier à en-tête** : le texte du pied de page de tous les documents émis. Chaque modification crée une nouvelle version datée ; un document garde la version en vigueur à son émission ;
- **Documents > Modèles**, page **Bibliothèque juridique** (modèles juridiques) : contrat du commercial indépendant, convention d'apport, charte du partenaire d'influence, conventions des produits. Une version publiée ne se modifie jamais : publiez-en une nouvelle, avec un motif. Les signataires concernés la signent alors de nouveau ;
- **Projets > Projets > Soumissions** (soumissions des pôles) : voir ci-dessous ;
- **Paramétrage et accès > Plateformes > Échanges** : l'état des plateformes et les messages échangés avec elles (voir [Échanges avec les plateformes](#echanges-plateformes)) ;
- **Paramétrage et accès > Plateformes > Produits WHMCS** : la correspondance entre les produits WHMCS et les offres de la grille. Un produit inconnu attend d'être classé ici ;
- **Documents > Registre de codification > Séries** : le registre des séries de documents et des préfixes de numéros (FAC pour une facture, ANT pour un document d'avant 2026, CCI, CAA…), en lecture seule. Pour chacun : ce qu'il désigne, un exemple, s'il est géré dans Naia ou seulement une fiche de référence, son niveau de confidentialité (public, client, interne ou restreint) et le prochain numéro de l'année, affiché sans être consommé. La Direction y a aussi accès. Les pièces hors 2026 portent une référence antérieure `ANT-AAAA-NNN`.

**Objectifs des contractants.** Les objectifs recopiés dans chaque nouveau contrat de commercial indépendant se règlent dans **Paramétrage et accès > Paramètres généraux > Objectifs des contractants** (administrateur et Direction) : une ligne par marque, mois et indicateur, avec un motif facultatif ; chaque modification garde son historique. Un mois sans ligne n'a pas d'objectif, seulement le bilan mensuel, et les mois au-delà de la durée de l'essai ne sont pas recopiés. Les contrats déjà ouverts gardent leurs objectifs : modifiez-les contrat par contrat.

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

L'écran **Paramètres** (**Paramétrage et accès > Paramètres généraux > Réglages**) est réservé à l'administrateur. Les valeurs sont rangées par onglet. Un changement prend effet tout de suite ou à une date future, jamais dans le passé ; vous indiquez un motif, et l'ancienne valeur reste dans l'historique avec son auteur. Les écrans et messages qui citent un réglage affichent la valeur en vigueur.

**Qui décide.** Beaucoup de réglages engagent le réseau et l'argent : c'est la **Direction** qui décide, et **vous les saisissez** quand elle vous le demande. Ne changez pas ces valeurs de votre propre initiative. Deux interrupteurs doivent **rester éteints jusqu'à ce que l'équipe ERA confirme** que son côté est prêt (décision déjà prise par la Direction) :

- **Paiement en deux tranches** (onglet Paiements) : laissez sur « Non ». Tant que c'est « Non », l'option n'est proposée nulle part ;
- **Vérification quotidienne exigée** (onglet Licences) : laissez sur « Non ». Tant que c'est « Non », aucune alerte de clé n'est envoyée et aucune installation n'est marquée.

La **date de bascule** « Paiement des commissions à l'encaissement : date de bascule » (onglet Commissions) se fixe aussi sur décision de la Direction : elle est vide tant que la Direction n'a pas choisi la date.

**Ce que vous ne voyez pas.** Le plafond du responsable d'Unité, les seuils des ordres de paiement et des charges de la paie, le taux de la remise du code partenaire, les coordonnées de paiement SEDVER et le compte responsable des projets SEDVER ne sont pas dans Paramètres : la Direction les règle depuis **Comptes, moyens et listes**, **Tarifs** et **Messages SEDVER**. Les **taux de commission** des marques, avec leurs durées, sont réservés à la Direction : ils ne sont ni dans Paramètres ni dans votre journal d'audit, et vous ne les lisez pas sur les commissions des autres membres ni sur leurs fiches en PDF. Si l'un d'eux doit changer, adressez-vous à la Direction. Quelques réglages ont leur propre écran, comme les objectifs des contractants (voir [Réglages et registres](#reglages-et-registres)).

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
| Taux minimum d'un apporteur de projets                       | 5 %             | Borne basse du taux de commission convenu dans le contrat d'apporteur d'affaires (contrat actuellement inutilisé). Ne peut pas dépasser le taux maximum.                                                                                                            |
| Taux maximum d'un apporteur de projets                       | 15 %            | Borne haute du taux de commission convenu dans le contrat d'apporteur d'affaires (contrat actuellement inutilisé). Ne peut pas être inférieur au taux minimum.                                                                                                      |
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

| Réglage                         | Défaut  | Effet                                                                                                                                                                          |
| ------------------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Alerte « Clé non vérifiée »     | 3 jours | Jours sans vérification de la clé avant l'alerte à l'administrateur et au revendeur (une seule fois).                                                                          |
| Passage en lecture seule        | 7 jours | Jours sans vérification de la clé avant que l'installation passe en « Lecture seule » ; la vérification suivante la rétablit.                                                  |
| Vérification quotidienne exigée | Non     | Laisser sur « Non » tant que l'équipe ERA n'a pas mis l'appel quotidien en service : tant que c'est « Non », aucune alerte n'est envoyée et aucune installation n'est marquée. |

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
| Prise en charge d'un ticket P1                    | 2 heures       | Heures ouvrées (dans la journée de travail, heure de Lomé) pour prendre en charge un ticket N2 bloquant ; au-delà, la Direction et l'administrateur sont alertés.                                                                                                   |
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

| Réglage                                     | Défaut         | Effet                                                                                                         |
| ------------------------------------------- | -------------- | ------------------------------------------------------------------------------------------------------------- |
| CNSS salarié (Togo)                         | 4 %            | Part salariale des cotisations sociales, sur le brut. À faire valider par un expert de la paie.               |
| CNSS employeur (Togo)                       | 17.5 %         | Part patronale des cotisations sociales, sur le brut, planifiée comme dépense. À faire valider par un expert. |
| Abattement pour frais professionnels (Togo) | 28 %           | Part du salaire imposable déduite avant le barème de l'IRPP. À faire valider par un expert.                   |
| Barème annuel de l'IRPP (Togo)              | barème du Togo | Tranches « à partir de : taux », en FCFA par an, séparées par des virgules. À faire valider par un expert.    |
| Majoration des heures supplémentaires       | 25 %           | Majoration appliquée au taux horaire (salaire de base ÷ heures mensuelles).                                   |
| Heures mensuelles                           | 173.33 h       | Base du taux horaire.                                                                                         |
| Échéance des charges sociales et impôts     | 15             | Jour du mois suivant où les cotisations et l'impôt retenu sont dus.                                           |

## Facturation

Dans **Finances > Facturation** :

- **Devis**, **Factures pro forma**, **Factures**, **Bons de livraison** et **Avoirs** : vous les préparez, la **Direction les valide**. Tant qu'une pièce est un brouillon, elle n'a pas de numéro et vous pouvez la modifier ou la supprimer. La validation lui donne son numéro et la fige : elle ne se modifie plus et ne se supprime plus ;
- **Modèle de facture** : à la saisie d'une facture, choisissez **Projet**, **Licence**, **Abonnement**, **SEDVER Web** ou **SEDVER Connect** ; il décide de la présentation du PDF ;
- **Envoyer** : sur une pièce validée, **Marquer comme envoyée** note l'envoi au client. Le client ne voit une facture qu'une fois envoyée. Seule une facture validée reçoit un paiement. Un virement ou un paiement mobile money confirmé demande la référence de la transaction et son justificatif ; **Confirmer** un paiement en attente les réclame s'ils manquent. Ce qu'un paiement confirmé apporte au-delà du reste dû devient un [crédit client](./caissier#encaisser) ;
- **Réponse à un devis** : sur un devis validé, **Marquer accepté** ou **Marquer refusé**. L'acceptation crée la [commande](./chef-projet-collaborateurs.md#commandes) : joignez le **Devis signé sur papier** pour créer aussitôt le projet ; sans lui, l'Ingénierie et projets ou la Direction valide la commande. Pour refuser un devis qui a une commande, la Direction l'annule d'abord ;
- **Pièce suivante**, sans rien ressaisir : depuis un devis rattaché à un projet, **Créer la pro forma** ou **Créer la facture** ; depuis une pro forma, **Convertir en facture** ; depuis une facture validée, **Générer un bon de livraison**. Les lignes sont reprises sur la facture quand son montant est celui de la pièce d'origine ;
- **Factures des jalons** : à la validation du jalon, la Caisse prépare la facture en brouillon. Quand la Direction la valide, elle part au client et le délai de paiement commence ;
- **Corriger** : une facture validée se corrige par un **avoir**, qui ne réduit ce que le client doit qu'une fois validé par la Direction. La Direction peut aussi annuler une pièce avec un motif ; le numéro reste ;
- **Relevés clients et relances** : voyez ce que chaque client doit, générez un relevé et suspendez les relances d'un client (voir le [guide du caissier](./caissier#releves-et-relances)) ;
- **Bons de livraison** : une fois le bon validé, envoyez-le avec l'attestation de bonne fin d'exécution en signature au client ;
- **Commissions projets** (**Finances > Commissions > Projets**) : les anciennes commissions d'apporteurs sur les projets, qui restent à payer. Désormais, un apporteur ne touche plus rien sur un projet.

Préparez aussi le document d'**avenant** demandé par un chef de projet, et suivez sa signature par le client.

## Caisse

Vous avez dans la Caisse les mêmes droits que le caissier (voir le [guide Caissier](./caissier)), et en plus :

- vous validez ou refusez les **charges sociales et impôts** préparés par la paie et les **transferts entre caisses** (jamais les vôtres, sauf si vous êtes le seul administrateur). Les autres dépenses sont décidées par le responsable d'Unité ou la Direction (voir [Demander une dépense](./introduction#demander-une-depense)) ; les [arrêtés](./caissier#transferts-et-arretes) sont validés par la Direction, et vous ne voyez pas les soldes d'ouverture ;
- vous pouvez suspendre, reprendre ou annuler un **ordre de paiement**, avec un motif ;
- quand la Direction a réglé la date de validation des commissions, vous pouvez les préparer comme le caissier : voir [Préparer les commissions](./caissier.md#preparer-commissions) ;
- vous [préparez les ordres de paiement](./caissier#ordres-de-paiement) des dépenses validées ; la Direction les valide ;
- vous arrêtez les récurrences d'une proposition, avec un motif ;
- vous fixez le **prix sur devis** d'une offre (GED, modules ERA) depuis **Paramétrage et accès > Marques > Prix sur devis**.

Celui qui valide une opération ne la paie pas : Naia l'empêche.

Les caisses sont créées et désactivées par la Direction.

## Commercial

Ces écrans sont dans **Ventes et marketing > Pistes, prospects et remises** (**Pistes**, **Remises**, **Tarifs**), dans **Ventes et marketing > Gestion du réseau** (**Codes**, **Candidatures**, **Contrats**, **Publications**) et dans **Finances > Commissions > Ventes**.

Vous voyez et travaillez toutes les **Pistes**, attribuez-les avec un motif (bouton **Attribuer** en haut de la fiche ; le territoire, le partage et le code rattaché sont dans son onglet **Attribution**), gérez les **Codes** (activation, suspension, réactivation, chaque fois avec un motif), tenez les **Tarifs** (offres et prix publics : une table par marque, avec **Nouvelle offre** et, sur chaque offre, **Nouveau prix**, **Modifier** et **Historique**) et suivez les vidéos des partenaires (**Publications**), les **Candidatures**, les **Contrats commerciaux** et les **Commissions ventes**. Les **Remises à valider** se lisent, mais ce sont les responsables commerciaux qui décident.

## Revendeurs agréés

Vous tenez **Ventes et marketing > Gestion des revendeurs** et **Paramétrage et accès > Marques > Offres et prix** (offres, prix, et onglet **Barèmes revendeurs**) comme la Direction (voir [le guide de la Direction](./direction.md#revendeurs-agrees)), dont le **catalogue des licences** et les remises (le prix revendeur est calculé, jamais saisi) : création d'un revendeur (hors Togo), **Modifier la fiche** (identité et contact), autorisation d'une marque, envoi du contrat du revendeur (RV-02), agrément. Vous validez aussi la **formation technique** du revendeur sur sa fiche (onglet **Marques et prix**). Un bon de commande d'activation (**BCA**) porte des **lignes de licences** (pôle complet ou licences à l'unité) soumises aux règles de commande ; **Ajouter des licences** sur une installation commande des licences sans nouvelle clé, et le **code partenaire** saisi par le revendeur donne 15 % au partenaire à l'encaissement (voir [le guide de la Direction](./direction.md#revendeurs-agrees)). La **dérogation** au type de licence scolaire reste à la Direction. Vous activez aussi les **commandes d'activation payées** (fiche du revendeur, onglet **Commandes**, **Activer et créer la clé**), suivez le registre **Clients et contrats > Installations** et recevez les alertes d'activation en retard et de clé sur deux serveurs. Vous enregistrez aussi les **exclusivités** (avenant d'exclusivité RV-03) dans l'onglet **Exclusivités** de la fiche du revendeur et suivez l'échéancier de maintenance (onglet **Installations et maintenance**) ; **lever** une exclusivité ou **passer en standard** une marque blanche sous son minimum reste à la Direction. À la création d'un commercial ou d'un apporteur, choisissez ses **pôles visés** : la création est refusée si un revendeur exclusif couvre ce pays, cette marque et ces pôles. Le rôle « Revendeur agréé » ne se donne pas depuis **Utilisateurs** : il n'existe que par la création d'un revendeur.

**Registre des installations et paramètres d'accès.** Le registre **Clients et contrats > Installations** liste **toutes** les installations ERA, quel que soit le vendeur (edPage, réseau ou revendeur), avec le vendeur, l'hébergement, le domaine, la dernière vérification et le statut (filtre par statut). Une vente directe d'ERA activée y crée l'installation du client. Vous pouvez **Renseigner le serveur** (mode d'hébergement, domaine, paramètres d'accès) : les paramètres sont chiffrés et vous **ne pouvez pas les relire**, car seules la Direction et l'équipe Support et Opérations les lisent, avec une ligne au journal à chaque lecture. Le service annexe s'appelle **préparation du serveur de l'établissement**.

**Clés de licence signées.** Dans le registre (**Clients et contrats > Installations**), colonne **Hébergement et clé**, seuls l'administrateur et la Direction voient la clé de licence ; **Enregistrer le serveur** et **Changer de serveur** sont réservés à l'administrateur. Quand l'équipe ERA vous donne le **domaine** et l'**empreinte** de son serveur, utilisez **Enregistrer le serveur** : Naia émet la clé signée, vous la copiez (bouton **Copier la clé**, relisible plus tard) et la remettez à l'équipe ERA. Cela vaut pour une vente directe comme pour un revendeur qui n'a pas encore d'empreinte. Si le serveur ou l'adresse change, **Changer de serveur** (motif obligatoire) émet une nouvelle clé et révoque les anciennes. Chaque jour ERA vérifie sa clé auprès de Naia : sans vérification depuis 3 jours, vous et le revendeur recevez l'alerte « Clé non vérifiée » ; à 7 jours, l'installation passe en **Lecture seule**, puis revient à **Active** à la vérification suivante. Ces alertes ne partent qu'une fois **Vérification quotidienne exigée** passée à « Oui » (Paramètres > Licences). Laissez « Non » jusqu'à ce que l'équipe ERA confirme que l'appel quotidien est en service.

**Marque blanche et support N2** (le support de niveau 2 reprend ce que le revendeur ne résout pas seul). Vous tenez le suivi de la marque blanche sur la fiche du revendeur (éléments de marque reçus, version fabriquée et signée, recette ; voir [le guide de la Direction](./direction.md#revendeurs-agrees)) et vous assurez le **support N2** : **Support et opérations > Revendeurs**. La liste des tickets ouverts met d'abord ceux en retard de prise en charge, puis suit la priorité. Ouvrez un ticket, **Prendre en charge** (en haut de la fiche), répondez, puis choisissez le statut après envoi. Une **note interne** reste entre vous. Pour un établissement en marque blanche, la réponse est transmise telle quelle par le revendeur : n'y nommez ni edPage, ni Naia, ni une marque (Naia refuse l'envoi), et ne contactez jamais l'établissement.

**Noms de domaine et clés permanentes.** Dans l'onglet **Noms de domaine** du registre des installations, vous pouvez **Renseigner le titulaire** du domaine d'un établissement ERA (établissement, revendeur ou SEDVER) et lire les domaines **À transférer**. Les **clés permanentes** (liste d'émission et registre) sont réservées à la Direction. Une installation dont la clé permanente est au registre n'est plus signalée « Clé non vérifiée » ni mise en lecture seule pour ce motif.

## Soumissions des pôles

La page **Projets > Projets > Soumissions** rassemble les demandes qui attendent votre intervention. Pour chacune, **Traiter** ouvre une fenêtre :

- **Demandes de projet** (pôle Commercial) : choisissez le client (existant, ou à créer s'il est nouveau), désignez le chef de projet, ajustez le nom si besoin, puis cliquez sur **Créer le projet**. Le projet est créé avec sa référence et le chef de projet est notifié.
- **Besoins de développement à trier** (pôles Support et Commercial) : un besoin envoyé sans projet connu attend ici que vous choisissiez le projet. **Créer la tâche** l'ajoute au projet, avec un badge qui indique son origine.
- **Écarter** retire une soumission invalide ; le journal d'audit en garde la trace.

## Hébergements SEDVER

SEDVER est l'activité d'hébergement de sites d'edPage. **Paramétrage et accès > Plateformes > SEDVER** (administrateur et Direction) liste les hébergements des clients de SEDVER, par échéance : client, domaine, échéance, montant annuel, **source et date de réception** (WHMCS, reprise ou saisie à la main) et état (actif, suspendu, terminé). Filtrez par état ou par source, ou cherchez un domaine ou un client.

- **Fiche d'un hébergement** : domaine, serveur, certificat SSL, sauvegardes, infrastructure physique, dernière facture, et l'origine de l'information. L'historique dessous garde les réceptions et les corrections, avec la valeur avant et après.
- **Corriger** une donnée reçue : pour un hébergement venu de SEDVER, un **Motif** est demandé. La correction est enregistrée au journal (qui, quand, avant, après). La source et la date de réception restent celles du dernier message reçu.
- **Saisir un hébergement** : pour un hébergement que SEDVER n'a pas envoyé (source « Saisie à la main »). Un client ne peut pas avoir deux fois le même domaine ; une ligne peut porter plusieurs domaines, tels que le client est facturé.
- La **fiche du client** (**Clients et contrats > Clients > Clients**) liste ses hébergements et leur échéance. Un client qui a des hébergements ne peut pas être supprimé.
- Les hébergements nouveaux n'arrivent pas encore tout seuls : WHMCS n'envoie ni domaine ni échéance, il faut un flux côté SEDVER (voir l'API). D'ici là, saisissez-les à la main. Le cycle de renouvellement part de l'échéance : voir **Renouvellements SEDVER** ci-dessous.

## Renouvellements SEDVER

La **Direction** valide les factures de renouvellement SEDVER ; vous les lisez (**Paramétrage et accès > Plateformes > Renouvellements**) et vous traitez ce qui vous revient : quand une facture impayée passe le renouvellement à « Coupé » le jour de l'échéance, **vous êtes notifié** (ainsi que l'adresse de l'équipe SEDVER, si elle est réglée) et la coupure technique reste à faire à la main dans SEDVER. Au paiement, l'hébergement redevient actif et vous êtes prévenu de rétablir le service.

Les textes des messages et le compte responsable des projets « Hébergement SEDVER » sont modifiés par la Direction seule (**Paramétrage et accès > Plateformes > Messages SEDVER**) ; vous les lisez. Le détail du cycle (alerte à trois mois, validation, rappels, revendeurs) est dans [le guide de la Direction](./direction#renouvellements-sedver).

**Paramétrage et accès > Plateformes > Kura et Sève** est en lecture pour vous comme pour la Direction (voir [Kura et Sève](./direction#kura-et-seve)) ; les messages échangés avec Kura sont listés dans **Paramétrage et accès > Plateformes > Échanges**.

## Inventaire des accès

Sous **Support et opérations > Accès**, vous pouvez **Ajouter un accès** et **Retirer** un accès. La revue trimestrielle revient à l’Ingénierie, et à vous seulement s’il n’y a personne en Ingénierie. N’écrivez aucun mot de passe, clé ni jeton. Voir le [guide Équipe support](./equipe-support#acces).

## Fiches clients {#fiches-clients}

**Clients et contrats > Clients** montre une fiche par client, qu'il ait commandé un projet ou acheté une marque. Chaque client d'une marque a sa fiche dès son enregistrement : celle que désigne son e-mail, sinon une nouvelle. La liste se filtre par type, type de client, statut (Prospect, Client, Sans maintenance, Inactif), pays et marque, et se cherche par nom, numéro (CLI-00001) ou domaine.

L'onglet **Documents** d'une fiche réunit les documents du client et de ses projets, dans leur dernière version. Chacun n'y voit que ceux que son compte peut déjà ouvrir. Les documents à accès restreint (pièces d'identité, statuts) n'y figurent pas.

- **Voir** ouvre la fiche : Identité, Contacts, Rattachement, Projets, Achats par marque, Factures et solde, Échéances, Installations, Tickets et satisfaction, Historique. Un onglet que votre rôle ne permet pas de voir n'apparaît pas.
- **Nouvelle organisation** et **Modifier** : la Direction, l'Administration (finances), Commercial et marketing et vous. Les autres profils consultent.
- **Archiver** et **Réactiver** sont réservés à la Direction, comme **Exporter vers Excel**. Rien n'est supprimé par l'archivage.
- Le premier code de rattachement enregistré pour un client reste le sien.
- **Doublons** et la fusion de deux fiches : la Direction et l'Administration (finances) (voir [le guide de la Direction](./direction#fusion-fiches)).

## Importer des clients

**Clients et contrats > Clients > Reprise** reprend ce qui précède Naia, en cinq étapes : les **clients**, puis les **projets**, les **factures**, les **renouvellements SEDVER** et les **documents**, chacune depuis son fichier CSV (point-virgule, UTF-8, 2 Mo au plus). Une étape reste fermée tant que la précédente n'a pas été importée (les renouvellements ne demandent que les clients).

- **Simuler** fait le même traitement que **Importer**, puis l'annule : le rapport dit, ligne par ligne, ce qui serait créé, mis à jour, laissé inchangé, écarté (avec le motif) ou refusé (avec le motif). Cochez « Erreurs seulement » pour ne voir que les lignes à corriger, et **Télécharger le rapport (CSV)** pour le garder.
- Un fichier peut être relancé : rien n'est créé en double. Une ligne en erreur n'arrête pas les autres. Un fichier auquel il manque une colonne est refusé en entier.
- **Clients** : les noms sont retenus tels quels. Le client supprimé (Renafat) n'est jamais créé. Pour écarter un autre client, écrivez son nom dans « Clients à écarter » (un par ligne) ; faites d'abord une simulation pour voir toutes les lignes.
- **Projets** : choisissez le **chef de projet** (un compte actif autorisé à gérer des projets) qui sera inscrit sur tous les projets repris. Ils gardent leur numéro (`PRJ-2026-001`…), sont **terminés**, sans phase ni jalon ; la liste des projets a un filtre **Origine** (Naia, repris). Le projet repris porte un bandeau « Projet repris (antérieur à Naia) » et la liste de ses factures d'avant Naia.
- **Factures** : conservées telles quelles (`FAC-2026-001`… et `ANT-AAAA-NNN`), jamais modifiées, sans relance ni commission. Seule `FAC-2026-007` est connue comme payée.
- **Renouvellements SEDVER** (quatrième étape, après les clients) : un hébergement par ligne de `04_renouvellements_sedver.csv` (client, domaine, montant, échéance un an après la facture), avec la source « Reprise (import) ». Les cinq dates d'alerte du fichier sont seulement **vérifiées** : un « Écart de date » est signalé dans le rapport, la ligne est importée quand même et rien de l'écart n'est conservé. Un hébergement déjà présent n'est jamais modifié (une correction à la main n'est pas écrasée) ; un client inconnu est une erreur de ligne.
- **Documents** (cinquième étape, après les projets) : les documents de l'archive, depuis `05_documents.csv`, un fichier facultatif `06_documents_emis.csv` et le **dossier des archives sur le serveur** (un chemin : le dossier est déposé sur le serveur, hors du dossier public, avant l'import ; il n'est pas envoyé par le formulaire). Chaque ligne « Retenu » est rangée sur son projet comme document **interne** : rien n'est diffusé au client. Les lignes « Écarté » sont rapportées avec leur motif, un fichier introuvable est une erreur de ligne. Les documents émis reçoivent leur numéro (`CDC-2026-003`…) et le niveau « Client », mais restent à **diffuser** par la Direction. Relancer ne crée rien en double (même contenu, même projet). L'import est enregistré à votre nom : c'est la validation de la Direction.
- La fiche d'un client repris montre ce qui reste « À compléter », sa relation et ses domaines.

Les compteurs repartent après le dernier numéro importé : le projet suivant sera `PRJ-2026-018`, la facture suivante `FAC-2026-008`.

Les documents edPage-ICO émis dans Naia (cahier des charges, note de cadrage…) apparaissent aussi parmi les **documents du projet**, avec leur numéro et leur modèle (mention « edPage-ICO »), sans second fichier : le client les a déjà reçus à l'émission. Un fichier rangé sous le numéro d'un tel document s'y rattache au lieu d'en créer un second.

Le fichier des clients accepte quatre colonnes facultatives : `type_client`, `ville`, `pays` (deux lettres, TG par exemple) et `representant`. Elles ne remplissent que ce qui est vide.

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

## Blocage pour impayé et sécurité

- Quand le caissier signale un paiement **en retard**, vous êtes alerté, comme la Direction. Depuis la fiche du projet, décidez de **Bloquer le projet** ou de **Ne pas bloquer**. Quand le paiement est revenu à jour, **débloquez le projet**.
- Le blocage est un verrou « doux » : les tâches déjà démarrées se terminent, mais personne ne peut démarrer une nouvelle tâche ni valider un jalon. Tout le reste reste possible, y compris payer. Seul le projet concerné est bloqué.
- Le journal d'audit (**Paramétrage et accès > Journal d’activité**) retrace les actions faites sur la plateforme.

## Support de premier niveau

Les demandes des utilisateurs arrivent au support (<support@edpage.net> et formulaire Naia), traité par l'[équipe support](./equipe-support). Vous intervenez quand la résolution relève de vous : accès, compte suspendu à tort, correction de facture, déblocage d'un projet. Le détail des demandes est dans le guide de l'[équipe support](./equipe-support).
