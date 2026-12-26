---
layout: doc
---

# Guide — Équipe support

Traiter les demandes des clients et mettre en service les produits vendus.

Ce guide concerne trois rôles, qui n'ont pas les mêmes écrans :

| Rôle                      | Ce que vous avez                                                                   | Où lire                                                                  |
| ------------------------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| **Agent support**         | Les tickets, les installations ERA, vos tâches                                     | [Tickets](#traiter-un-ticket) et [Installations ERA](#installations-era) |
| **Chargé de déploiement** | Les projets de mise en service, vos tâches, les installations ERA, pas les tickets | [Chargé de déploiement](#charge-de-deploiement)                          |
| **Équipe NEXTBOXX**       | Uniquement la file des tickets NEXTBOXX                                            | [Tickets](#traiter-un-ticket)                                            |

Les trois rôles peuvent se combiner sur un même compte : vous avez alors les écrans de chacun. Première connexion (code reçu par e-mail, conditions d'utilisation, document à signer) : voir l'[introduction](./introduction#premiere-connexion). Les sigles (ERA, ELEIS, NEXTBOXX, N1 à N3…) sont expliqués dans le [glossaire](./glossaire).

## Chaque jour

Ouvrez **Accueil**. Vous y voyez, dans **Mes tâches** :

- **Tickets sans agent** : les tickets ouverts que personne n'a pris, le plus pressé en premier (agent support et équipe NEXTBOXX) ;
- **Mes tickets en cours** : les tickets qui vous sont attribués et qui n'attendent pas le client ;
- **Mes tâches en cours** : vos tâches de projet, les plus urgentes d'abord.

L'équipe NEXTBOXX ne voit que les tickets de sa file. Le chargé de déploiement, qui n'a pas de tickets, ne voit que ses tâches.

Chaque ticket a une échéance (voir [Délais](#delais)). Vous recevez une alerte avant qu'elle soit dépassée. Si elle est dépassée, la Direction est alertée à son tour : prenez donc les tickets sans agent dès le matin, avant ceux qui ont le temps.

## D'où viennent les tickets

Tout devient un ticket dans **Support et opérations** :

- le formulaire de Naia (**Mes demandes à edPage** pour les acteurs commerciaux) ;
- la boîte <support@edpage.net>. Une réponse à un e-mail du support complète le ticket d'origine ;
- l'espace client des clients des produits.

Les tickets sont rangés en **files** :

- **Clients** ;
- **Réseau commercial** : commerciaux indépendants, apporteurs et partenaires d'influence, avec une réponse sous un jour ouvré ;
- **NEXTBOXX** : questions pédagogiques et décisions d'admission, routées à l'équipe NEXTBOXX.

Les revendeurs agréés n'écrivent pas dans ces files : leurs demandes techniques passent par leur propre espace, et c'est l'administrateur qui les traite.

## Traiter un ticket

Dans **Support et opérations**, la liste montre les **Tickets ouverts**. Un filtre affiche les **Tickets clos** ou **Tous les tickets**, un autre choisit la file. Les tickets en **Délai dépassé** (échéance passée sans réponse) viennent en tête, puis les tickets **Critique**, puis les autres par échéance. Les tickets clos sont rangés par échéance. Le bouton **Nouveau ticket** enregistre une demande reçue par téléphone ou de vive voix.

Sur la fiche d'un ticket, le panneau **Suivi** montre l'échéance, l'agent, le niveau, la gravité (quand le ticket en a une) et la catégorie. Il est à droite de la conversation sur ordinateur, au-dessus sur téléphone.

1. **Prenez-le en charge** : cliquez sur **Modifier le suivi**, puis choisissez l'agent, puis le statut, le niveau (N1 à N3) et la catégorie (incident, demande, question, bug produit, visite, pédagogique, recours sur un refus de remise). Le niveau (N1 à N3) situe le ticket dans le traitement ; l'escalade en développement le passe d'office en N3.
2. **Vérifiez le droit au support**, affiché sur le ticket. Il suit le paiement du client :
   - **Support complet** : licence et maintenance à jour, ou abonnement à jour ;
   - **En démo : support complet** ;
   - **Communauté seulement** : CRM ELEIS gratuit ;
   - **Traité dans WHMCS** : les clients SEDVER sont servis dans WHMCS, sauf les clients directs ;
   - **Impayé : support suspendu** : une échéance de paiement du client est dépassée. Le support est suspendu tant qu'elle n'est pas réglée ; en cas de doute, demandez à la Direction.
3. **Répondez** au client, ou ajoutez une **note interne** qu'il ne voit pas.
4. **Résolvez** : le client peut noter la réponse de 1 à 5 dans son espace client.

### Délais {#delais}

Les délais sont comptés en heures ouvrées : les jours ouvrés, hors jours fériés, de 8 h 30 à 17 h 30 (heure de Lomé). Un délai de 24 h vaut un jour ouvré : un ticket créé le mardi à 17 h 15 est dû le mercredi à 17 h 15, un ticket créé le dimanche, le lundi à 17 h 30. Selon la gravité (**Critique**, **Majeure** ou **Mineure**), 4 h, 24 h ou 72 h pour une licence ELEIS ; 5 jours ouvrés pour une visite d'évaluation ; 24 h pour le reste. Exception : la gravité critique se compte jour et nuit, les jours ouvrés. Vous êtes alerté avant le dépassement, la Direction au dépassement. Un ticket requalifié recalcule son délai.

## Espace client

Depuis le ticket, **Envoyer au client le lien de son espace** lui adresse un **lien personnel** vers son espace client edPage. Sans compte, il y crée et suit ses demandes, retrouve ses propositions et ses reçus, et donne ou retire son **accord d'intervention à distance** : un accord vaut pour un ticket, pour une durée limitée, et il est tracé.

## Visites d'évaluation

**Planifier une visite**, sur la fiche du ticket, fixe la date ; ensuite rédigez son compte rendu et son chiffrage, frais de déplacement inclus.

## Escalade et recours

- **Escalader en développement** : un bug produit qui demande du développement devient, avec le bouton **Escalader**, une tâche du projet choisi, avec le badge **Support**. Le ticket passe en N3.
- **Recours sur un refus de remise** : la Direction décide. Accordé, la remise s'applique à la proposition encore en brouillon.

## Installations ERA

L'entrée **Clients et contrats** ouvre le registre de tous les établissements équipés d'ERA, quel que soit le vendeur (edPage, réseau commercial ou revendeur agréé). Elle est ouverte à l'agent support et au chargé de déploiement. Pour les deux, c'est le menu **Clients et contrats**. L'équipe NEXTBOXX n'y a pas accès.

### Lire le registre

Chaque ligne donne l'établissement, son vendeur, la marque et la formule (le nom du revendeur s'affiche en texte simple, sans lien vers sa fiche), l'hébergement et le domaine, la date de dernière vérification de la clé, le **statut** (**Active**, **Lecture seule** ou **Révoquée**), la version, la mise en service et la maintenance. Les filtres en haut de page permettent de chercher par marque, statut, vendeur, maintenance ou serveur.

À repérer :

- **Serveur non déclaré** : l'installation n'a pas encore de serveur enregistré ;
- **Clé sur deux serveurs** : la même clé est vue sur deux serveurs. C'est anormal : signalez-le à l'administrateur ;
- **Lecture seule** ou **Révoquée** : la licence ne fonctionne plus normalement ; regardez aussi l'état de la maintenance ;
- maintenance **Incluse** (première année), **Facturée** (échéance affichée) ou **Suspendue** (impayée).

Quand une clé permanente a été remise à un établissement, la ligne affiche **Clé permanente remise le…** à la place de la dernière vérification : n'attendez plus de vérification de sa part.

### Noms de domaine

L'onglet **Noms de domaine** (à côté du registre) indique au nom de qui le domaine de chaque établissement ERA est enregistré : l'établissement, le revendeur ou SEDVER. Avec **Renseigner le titulaire**, vous l'enregistrez pour une installation qui a un domaine. **À transférer** liste les domaines gérés par SEDVER, avec le contact de l'établissement ; il signale les établissements dont le titulaire n'est pas encore renseigné. Si le domaine d'une installation change, le titulaire est à renseigner de nouveau.

### Lire les paramètres d'accès d'un serveur

Quand un établissement héberge ERA sur son propre serveur, le revendeur, l'administrateur ou le prestataire concerné a déposé les paramètres pour s'y connecter. Ils sont chiffrés et personne ne les affiche par défaut.

1. Dans la colonne **Hébergement** de la ligne, cliquez sur **Lire les paramètres d'accès**.
2. Notez ce dont vous avez besoin : hôte, protocole, identifiant, secret, notes.
3. Cliquez sur **Masquer** quand vous avez fini.

Chaque lecture est enregistrée au journal, à votre nom. Ne lisez ces paramètres que pour une intervention précise, et ne les recopiez ni dans un ticket, ni dans un e-mail, ni dans une note.

### Ce que vous ne pouvez pas faire

- Voir la **clé de licence signée**, copier une clé, **Enregistrer le serveur** ou **Changer de serveur** : c'est réservé à l'administrateur (la Direction peut voir les clés).
- Déposer ou remplacer les paramètres d'accès : ils sont fournis par le revendeur ou par l'administrateur. S'ils manquent, le message **Aucun paramètre d'accès fourni** s'affiche : demandez-les.
- Modifier un revendeur, ses commandes ou sa maintenance.

À qui s'adresser : l'**administrateur** pour une clé, un serveur à enregistrer ou à changer, une clé sur deux serveurs ; le **responsable commercial** ou la **Direction** pour un revendeur ou une maintenance impayée.

## Chargé de déploiement {#charge-de-deploiement}

Vous n'avez pas accès aux tickets. Votre travail passe par les projets et le registre des installations :

- **Projets > Projets** : la première vente payée d'ERA ou d'ELEIS ouvre un **projet de mise en service** ou de prise en main. Il vous est confié ; vous le pilotez comme un projet ordinaire (voir le [guide Chef de projet](./chef-projet-collaborateurs)). Rien n'y est facturé : c'est compris dans la vente. Les sessions de formation des utilisateurs du client s'y rattachent, et le client y inscrit ses participants depuis son espace client ;
- **Projets > Jalons et tâches** : les tâches de ces projets qui vous sont attribuées ;
- **Clients et contrats** (registre des installations) : le registre et la lecture des paramètres d'accès, comme pour l'agent support (voir [Installations ERA](#installations-era)). Lisez-les pour mettre un serveur en service ou le dépanner, jamais par curiosité.

## Équipe NEXTBOXX

Vous voyez les tickets de la file **NEXTBOXX** : questions pédagogiques et décisions d'admission. Le traitement d'un ticket est le même que pour l'agent support (voir [Traiter un ticket](#traiter-un-ticket)). Vous ne voyez ni les autres files, ni les installations.

## Fiches clients

**Clients et contrats > Clients** : vous consultez la fiche d'un client (contacts, rattachement, projets, échéances sans les montants, installations, tickets et satisfaction). Vous ne la modifiez pas.

## Relais des projets livrés {#relais}

**Projets > Projets > Relais vers le Support** liste les projets livrés. Ceux qui attendent votre réponse sont en tête et sur votre **Accueil**. Répond le responsable de l'unité Support et opérations ; s'il n'y en a pas, un agent support ou un chargé de déploiement.

Ouvrez le relais, vérifiez les étapes, les points connus et le contact, puis **Accepter**, ou **Renvoyer** avec un motif. La page montre aussi les tickets liés au projet. Après l'acceptation, vous êtes prévenu des demandes de renfort envoyées au développement sur ce projet.

Les prestataires externes du projet ne voient ni le relais ni la garantie ; l'accès que leur donnait leur mission cesse à sa livraison.

## Commandes

**Projets > Commandes** : vous consultez les commandes des clients, leur montant, leur statut et leur projet. Vous ne pouvez ni en créer, ni en valider.

## Contrats des clients {#contrats}

**Clients et contrats > Contrats et annexes** : vous voyez les contrats d'un client, leur statut et leurs dates, sans les montants ni le texte.

## Échéances des clients {#echeances}

**Clients et contrats > Échéances et rappels**, filtre **À faire par le Support** : **Passer en lecture seule** (abonnement ELEIS impayé depuis 15 jours), **Rétablir l'accès** (après paiement) et **Fermer l'accès gratuit** (gratuité non renouvelée). Faites-le sur le produit, puis cliquez sur **Noter que c'est fait** : Naia ne coupe ni ne rétablit rien lui-même.

Vous pouvez aussi **Noter la mise en ligne** d'un contrat et **Enregistrer une gratuité**. Les montants ne vous sont pas affichés.

Un abonnement facturé en retard ne passe en lecture seule que 15 jours après la date de paiement de sa facture.
