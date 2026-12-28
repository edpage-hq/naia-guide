---
layout: doc
---

# Introduction

Naia est l'outil de gestion d'**edPage group**. Il réunit en un seul endroit :

- les **projets** : phases, jalons, tâches, documents, signatures et messagerie ;
- le **commercial** : codes, pistes, propositions, remises et commissions du réseau de vente ;
- la **Caisse** : encaissements, reçus, dépenses, ordres de paiement et états ;
- le **support**, les **ressources humaines**, la **paie** et la **formation** ;
- le pilotage de la **Direction** : décisions à prendre et indicateurs.

Ce guide est organisé par rôle. Chaque compte ne voit que ce qui le concerne : chaque page décrit ce que vous verrez dans votre propre espace.

## Les rôles sur Naia

### Clients et réseau externe

| Rôle                       | Ce qu'il fait sur Naia                                                                    | Guide                                                    |
| -------------------------- | ----------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| **Client**                 | Suit son projet, valide les livrables, signe et règle ses factures                        | [Guide Client](./client)                                 |
| **Prestataire externe**    | Réalise les tâches qu'un chef de projet lui confie, dépose ses factures                   | [Guide Prestataire externe](./partenaire)                |
| **Apporteur d'affaires**   | Recommande des clients avec son code `EDA-`, suit ses commissions                         | [Guide Apporteur d'affaires](./apporteur-affaires)       |
| **Commercial indépendant** | Vend les marques qui lui sont confiées avec son code `ED-`, suit ses pistes               | [Guide Commercial indépendant](./commercial-independant) |
| **Partenaire d'influence** | Publie des vidéos avec son code `EDI-`, suit les clients venus par son code               | [Guide Partenaire d'influence](./partenaire-influence)   |
| **Revendeur agréé**        | Revend les licences ERA à ses établissements, passe ses commandes, suit ses installations | [Guide Revendeur agréé](./revendeur-agree)               |

### Équipe edPage group

| Rôle                                                      | Ce qu'il fait sur Naia                                                                                         | Guide                                                                        |
| --------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| **Ingénierie et projets**                                 | Pilote un ou plusieurs projets de bout en bout                                                                 | [Guide Ingénierie et projets & Collaborateurs](./chef-projet-collaborateurs) |
| **Collaborateur**                                         | Réalise les missions techniques (développement, conseil, cybersécurité…)                                       | [Guide Ingénierie et projets & Collaborateurs](./chef-projet-collaborateurs) |
| **Responsable commercial**                                | Anime le réseau de vente : pistes, remises, candidatures, contrats, commissions                                | [Guide Responsable commercial](./responsable-commercial)                     |
| **Caissier**                                              | Tient la Caisse : encaissements, reçus, paiements, arrêtés                                                     | [Guide Caissier](./caissier)                                                 |
| **Agent support, chargé de déploiement, équipe NEXTBOXX** | Traite les tickets des clients, met en service les produits vendus, répond aux questions pédagogiques NEXTBOXX | [Guide Équipe support](./equipe-support)                                     |
| **Gestionnaire RH, employé**                              | Tient les dossiers du personnel, les congés et la paie ; chaque employé voit son dossier                       | [Guide Ressources humaines](./ressources-humaines)                           |
| **Gestionnaire formation, formateur**                     | Tient le catalogue, les sessions et la validation des formations                                               | [Guide Formation](./formation)                                               |
| **Administrateur**                                        | Gère les comptes, prépare les droits et les réglages, tient les marques, les prix publics et les serveurs      | [Guide Administrateur](./administrateur)                                     |
| **Direction**                                             | Décide de ce qui lui revient (« À décider ») et suit les indicateurs de toute l'activité                       | [Guide Direction](./direction)                                               |

### Plusieurs rôles sur un même compte

Un membre de l'équipe edPage group peut cumuler plusieurs rôles internes, par exemple Ingénierie et projets et collaborateur, ou administrateur et caissier. Ses droits sont alors l'addition de ceux de chaque rôle, et ses menus regroupent tout ce qui correspond à ces rôles.

Les rôles externes (client, prestataire externe, apporteur, commercial indépendant, partenaire d'influence, revendeur agréé) restent seuls sur leur compte.

### Responsable d'Unité et titres {#responsable-unite}

**Responsable d'Unité** est un rôle : il désigne la personne qui dirige une des trois Unités. Il se cumule avec les autres rôles internes, demande une Unité sur le compte et exige la double authentification. L'administrateur le demande, la Direction le valide. Une fois le rôle actif, seul un membre permanent de la Direction change l'Unité de la personne (jamais la sienne) ; sinon, on retire le rôle puis on le redemande avec la nouvelle Unité. Il ouvre les dépenses de son Unité (voir [Si vous êtes responsable d'Unité](#depenses-responsable-unite)) et ses budgets (voir [Les budgets de votre Unité](#budgets-unite)).

Selon le rôle de métier et l'Unité, Naia affiche un **titre** dans la liste des utilisateurs et sur le dossier du personnel. Un titre n'est pas un rôle et n'ouvre aucun droit :

| Rôles de la personne                          | Unité                                          | Titre affiché                      |
| --------------------------------------------- | ---------------------------------------------- | ---------------------------------- |
| Responsable d'Unité et Ingénierie et projets  | Ingénierie & Conseil (U1)                      | Responsable Ingénierie & projets   |
| Responsable d'Unité et Responsable commercial | Administration & Développement commercial (U2) | Responsable commercial & marketing |
| Responsable d'Unité et Agent support          | Support & Opérations (U3)                      | Responsable support & opérations   |
| Responsable d'Unité, toute autre combinaison  | U1, U2 ou U3                                   | Responsable d'Unité (avec le code) |

Le responsable d'Unité ouvre aussi **Accueil > Tableau de bord Direction > Onze indicateurs** : il y voit les indicateurs confiés à son Unité et reçoit une alerte quand l'un passe sous son seuil (voir [Onze indicateurs](./direction#onze-indicateurs)). Il marque l'alerte comme traitée avec l'action menée. La trésorerie et les encaissements ne lui sont montrés que s'il est aussi caissier.

Le responsable d'Unité lit aussi l'annuaire de tous les clients (**Clients et contrats > Clients**) : la liste et la fiche, sans rien modifier ni exporter. Les contrats, échéances, projets, factures et tickets d'un client n'y figurent que si un autre de ses rôles les lui ouvre. La recherche par domaine d'hébergement ne lui répond pas.

**Chef de projet** n'est pas un rôle : c'est la fonction d'une personne sur un projet donné. Le rôle qui permet de la tenir s'appelle **Ingénierie et projets**.

Certains rôles ne peuvent pas être tenus par la même personne pour une même opération : par exemple, celui qui valide une dépense ne la paie pas. Naia vous l'indique quand une action vous est refusée pour cette raison.

## Se connecter

Il n'y a pas d'inscription libre sur Naia. Votre compte est ouvert de l'une de ces trois façons :

- **par invitation** : vous recevez un e-mail avec un lien pour activer votre compte et choisir votre mot de passe ;
- **par l'administrateur**, qui crée votre compte et vous communique vos identifiants ;
- **par candidature**, pour rejoindre le réseau commercial (commercial indépendant, apporteur d'affaires ou partenaire d'influence) : ouvrez la page « Rejoindre le réseau edPage » (l'adresse de Naia suivie de `/rejoindre`) ou le formulaire du site d'une marque, puis remplissez-le. La page de connexion ne propose pas ce lien. Si votre candidature est acceptée, vous recevez un lien pour signer votre document et créer votre compte.

### Accepter une invitation

1. Ouvrez le lien reçu par e-mail. La page **Activer votre compte** s'affiche.
2. Choisissez votre mot de passe, puis cliquez sur **Activer mon compte**.
3. Au premier écran qui suit, acceptez les conditions générales (voir plus bas).

Un lien d'invitation expire, ou est remplacé si une nouvelle invitation vous est envoyée : le message **Lien d'invitation expiré** s'affiche alors. Demandez une nouvelle invitation à la personne qui vous a invité.

### Des accès en attente de validation

Certains rôles doivent être validés par la Direction. Tant qu'aucun rôle n'est actif, vous pouvez vous connecter et accepter les conditions, mais vous ne voyez que **Mon tableau**, avec un message, votre profil et la sécurité du compte. Vous êtes prévenu à la décision.

### Se connecter ensuite

Depuis la page de connexion, utilisez votre adresse e-mail et votre mot de passe, ou **Se connecter avec une clé d'accès** si vous en avez enregistré une, ou Google si votre compte y est lié.

Si vous pensez devoir accéder à Naia sans avoir reçu d'invitation, contactez la personne qui aurait dû vous inviter, ou consultez la page [Besoin d'aide ?](./support).

## Première connexion {#premiere-connexion}

Chaque page de rôle renvoie ici pour votre premier jour. Dans l'ordre :

1. **Activez votre compte** (invitation) ou connectez-vous avec les identifiants reçus ;
2. **Saisissez le code reçu par e-mail** si votre rôle l'exige (voir [Double authentification](#double-authentification)) ;
3. **Acceptez les conditions générales** ;
4. **Signez votre document** si on vous en adresse un (contrat, convention). Il se trouve dans **Mes documents**, dans le menu de votre compte : cliquez sur votre nom, en bas du menu de gauche, puis sur **Mes documents**. Le revendeur agréé les trouve aussi dans **Réseau commercial > Mes contrats et marques confiées** ;
5. **Plus tard**, quand edPage group publie une nouvelle version d'un document que vous avez signé, Naia vous demande de le signer de nouveau à la connexion suivante, avant d'aller plus loin.

Votre mode de paiement et vos coordonnées se renseignent dans votre profil (voir [Coordonnées de paiement](#coordonnees-de-paiement)).

## Votre page d'accueil

Après connexion, vous arrivez sur votre page d'accueil. Vous y revenez par le menu **Accueil** (pour la Direction : **Accueil > Mon tableau**). Elle rassemble :

- **Ce mois-ci** (Direction seulement) : les encaissements, les impayés, les commissions à payer et les tickets ouverts ;
- **Mes tâches** : ce qui attend une action de votre part, par exemple vos tâches en cours, des dépenses à approuver, des congés à décider ou des tickets sans agent. Une tâche dont l'échéance est passée porte la mention **En retard**. Chaque ligne ouvre l'écran où l'action se fait, et disparaît d'elle-même une fois l'action faite, par vous ou par quelqu'un d'autre ;
- **Raccourcis** : jusqu'à six pages ou créations utiles à votre rôle, par exemple **Nouveau projet** ou **Déposer un document**. Certains rôles n'en ont pas ;
- **Mes alertes** : vos cinq dernières notifications non lues. Un clic ouvre la page concernée et marque la notification comme lue ;
- selon votre rôle, vos projets récents, vos échéances de facturation, votre code et vos commissions.

Les commerciaux indépendants, les partenaires d'influence et les revendeurs agréés arrivent dans leur propre espace, sans cette page.

## Se repérer dans Naia

- Les **menus** sont à gauche. Un clic sur un menu ouvre sa première page. Vous ne voyez que ce qui vous est ouvert.
- Les **onglets**, en haut, sont les sous-menus du menu ouvert.
- Une **deuxième rangée**, sous les onglets, montre les pages du sous-menu.
- S'il n'y a qu'un sous-menu, il n'y a pas d'onglets. S'il n'y a qu'une page, il n'y a pas de deuxième rangée.
- La **recherche**, en haut de l'écran, trouve une page : touches **Ctrl K** (**⌘K** sur Mac).
- Les **compteurs** sur les menus, les onglets et les pages montrent ce qui vous attend.

Dans ce guide, **Menu > Sous-menu > Page** indique le chemin. Le sous-menu ou la page est omis quand vous n'en avez qu'un seul.

## Demander une dépense {#demander-une-depense}

Toute personne qui travaille pour edPage group peut demander une dépense. Les comptes externes (client, partenaire, revendeur agréé, commercial) et le responsable formation ne le peuvent pas.

**Où.** **Accueil > Mes demandes de dépense**. Le responsable d'Unité, le caissier et la Direction passent par **Finances > Dépenses et paiements > Dépenses**.

**La demande.** Cliquez sur **Demander une dépense**, puis saisissez le bénéficiaire, le montant, l'objet et l'**Unité concernée** (la vôtre par défaut). Ajoutez si vous les avez la justification (**Précisions**), le **Poste du budget**, le **Jalon** et le justificatif. Elle reçoit un numéro `DDE-AAAA-XXX`. Si la dépense sert une activité de vente validée ou terminée, nommez-la dans **Activité de vente** : son paiement compte dans le coût réel de l’activité.

**Qui décide.**

- Votre demande va d'abord à votre **responsable d'Unité** : la ligne indique **Chez le responsable d'Unité**.
- Il la transmet à la Direction ou la refuse avec un motif.
- Il la décide seul seulement si la dépense est prévue au budget, concerne son Unité et ne dépasse pas le plafond (25 000 FCFA au départ). Les demandes au même bénéficiaire le même jour comptent ensemble.
- Une dépense est prévue au budget quand son poste figure au budget annuel de votre Unité, validé au moment de la demande. Sinon elle est **Hors budget** : la Direction décide. Valider ou réviser un budget ensuite ne change pas les demandes déjà faites.
- La mention **Poste dépassé** signale un poste dont les dépenses dépassent le prévu ; elle ne bloque rien.
- Sans Unité, ou sans responsable dans votre Unité, la demande va à la Direction.

Vous suivez vos demandes dans la même page et recevez une notification à la décision. Une demande validée reste **À payer** ; elle passe **Ordonnée** quand son ordre de paiement est préparé, puis **Payée**. **Demande (PDF)** donne la demande à signer ; **Fiche de dépense** apparaît après le paiement. Tant qu'elle n'est ni payée ni ordonnée, vous pouvez **Annuler la demande**. Vous ajoutez des justificatifs jusqu'à la validation ; aucun ne se retire ensuite.

### Si vous êtes responsable d'Unité {#depenses-responsable-unite}

Les demandes de votre Unité sont dans **Mes tâches** et dans **Dépenses**. Sur chaque ligne : **Transmettre à la Direction**, **Refuser** (motif obligatoire), et **Valider** quand vous pouvez décider seul. Naia demande de confirmer. Vos propres demandes vont à la Direction. Vous ne payez pas une dépense que vous avez décidée.

### Une dépense déjà payée {#depense-deja-payee}

Réservé au responsable d'Unité, au caissier et à la Direction. Dans la demande, cochez **Dépense déjà payée (régularisation)**, puis saisissez la **Date du paiement** et **Payée par**. Joignez le justificatif, ou cochez la déclaration de perte avec **Votre fonction** et les **Circonstances de la perte**. Sans l'un des deux, Naia refuse.

Saisissez-la sous 3 jours ouvrés. Au-delà, elle reste possible, avec la mention **Saisie hors délai**. La Direction décide. Si vous avez payé avec des **Fonds personnels**, la somme est remboursée à la personne qui a avancé. Une dépense payée avec l'argent d'edPage ne s'annule pas tant qu'elle attend la Direction ; une fois validée, seule la Direction peut l'annuler, par exemple un doublon.

**Si la Direction refuse** une dépense payée avec l'argent d'edPage, la somme doit revenir à la caisse. La personne désignée reçoit une notification et retrouve le montant sur sa page **Dépenses** : dû, déjà rendu et reste. Vous rendez l'argent au caissier, en une ou plusieurs fois ; il enregistre chaque versement. Rien n'est retenu sur votre salaire par Naia.

## Les budgets de votre Unité {#budgets-unite}

Le responsable d'Unité les prépare dans **Finances > Budgets** et ne voit que ceux de son Unité. La Direction les valide.

- **Nouveau budget** : choisissez le **Type** (**Budget annuel**, **Budget mensuel** ou **Budget d’activité**), puis **Ajouter une ligne** pour chaque poste et montant, pour toute l'année ou pour un mois. **Enregistrer le projet**.
- **Importer un fichier CSV** : colonnes `poste;mois;prevu`, séparées par des points-virgules, montants en FCFA sans décimales. **Voir l’aperçu**, puis **Reprendre ces N ligne(s)**. Rien n'est enregistré avant **Enregistrer le projet**.
- **Soumettre à validation** prévient la Direction. **Modifier le projet** après la soumission la retire : soumettez à nouveau.
- Un budget **Validé** ne change plus. **Réviser** ouvre la version suivante ; l'ancienne reste en vigueur jusqu'à la validation de la nouvelle. L'onglet **Versions** les garde toutes. La liste et l'export montrent les montants de la version en vigueur et signalent en petit le projet en cours (**Version 2 en projet**).
- Le **Réalisé** vient de la Caisse : les dépenses payées de votre Unité, par poste. Un poste dépensé sans ligne est marqué **Hors budget**, une dépense sans poste est sur la ligne **Non affecté**.
- À 80 % d'une ligne de dépense, puis au dépassement, vous et la Direction recevez une alerte. Les dépenses restent possibles.
- **Budget d’activité** : choisissez la **Ligne du budget annuel** (il faut un budget annuel validé), les dates et le **Responsable**. Avec les autres activités validées, il ne peut pas dépasser cette ligne. Après une révision du budget annuel, il reprend la même ligne (poste et mois) de la version en vigueur ; si elle n'existe plus, choisissez-en une autre avant la validation. Son réalisé n'est pas suivi.
- **PDF** imprime le budget avec la place des signatures.

## Les congés de votre Unité {#conges-unite}

Vous demandez un congé sur **Personnel > Congés**, page **Mes congés**. La demande est décidée par le responsable de votre Unité. La Direction décide à sa place pour le congé d'un responsable d'Unité, ou quand l'Unité n'a pas de responsable actif. Si le responsable est lui-même en congé validé ce jour-là, la Direction est prévenue aussi et peut décider. Personne ne décide de son propre congé, sauf le seul membre permanent de la Direction. Une demande faite avant la décision par Unité garde son décideur (responsable hiérarchique, Ressources humaines ou Direction).

Un refus demande un motif. Vous pouvez annuler votre demande tant qu'elle est en attente ; un congé validé, seule la Direction l'annule.

**Absences de mon Unité**, sur la même page, montre le nom et les dates des absences validées des deux prochains mois, sans le type, le motif ni le solde. Le responsable de l'Unité y voit aussi les demandes en attente.

**Si vous êtes responsable d'Unité**, les demandes à décider sont sur votre page **Accueil** et sur **Mes congés**. Vous suivez aussi les [arrivées et les départs](./direction#arrivees-departs) des personnes de votre Unité, sur **Personnel > Arrivées et départs** : vous ouvrez une arrivée, marquez les étapes faites et cliquez sur **Clore**. La Direction enregistre les départs.

Sur **Mes congés**, vous pouvez aussi :

- **Saisir un congé pour mon équipe** : choisissez la personne, le type et les dates, puis **Enregistrer la demande**. Elle est enregistrée « En attente » : validez-la ou refusez-la ensuite. Vous ne pouvez pas saisir ainsi votre propre congé, ni celui d'un autre responsable d'Unité ;
- lire les **Congés de mon Unité** : choisissez un statut ou une période. La liste montre le solde de chaque personne.

## Conditions générales et vos documents

À votre première connexion, et chaque fois qu'une nouvelle version est publiée, Naia vous demande d'accepter les **conditions générales** : lisez-les, cochez la case puis validez. Vous les retrouvez à tout moment dans le menu de votre compte.

Le menu de votre compte contient aussi **Mes documents** : les documents que edPage group vous adresse (contrat, avenant, notification), leur état, et les PDF signés. Pour signer un document, ouvrez-le, lisez-le jusqu'au bout, demandez le code reçu par e-mail et saisissez-le. Vous pouvez aussi le refuser, avec un motif. Un document non signé à temps expire : demandez-en un nouveau.

## Sécurité du compte

### Double authentification

Si votre rôle l'exige (administrateur, Direction, responsable commercial, caissier, gestionnaire RH, responsable d'Unité), Naia vous demande un second code à chaque connexion, après votre mot de passe :

- **par défaut, un code à 6 chiffres vous est envoyé par e-mail.** Saisissez-le sur l'écran qui s'affiche. Il est valable 15 minutes et ne sert qu'une fois. Après 5 saisies erronées, il est annulé : demandez-en un nouveau ; si vous ne le recevez pas, cliquez sur **Renvoyer un code** (au plus une fois par minute) et vérifiez vos courriers indésirables ;
- cochez **Se souvenir de cet appareil** pour ne plus recevoir de code sur ce navigateur pendant 30 jours. Ne le faites pas sur un ordinateur partagé ;
- si vous préférez, activez une application d'authentification (Google Authenticator, Microsoft Authenticator…) depuis **Paramètres > Sécurité** : c'est elle qui vous donnera le code, et vous ne recevrez plus d'e-mail.

Pour les autres comptes, la double authentification est facultative mais recommandée : un rappel s'affiche sur votre page d'accueil tant qu'elle n'est pas activée.

### Paramètres de sécurité

Depuis **Paramètres > Sécurité**, vous pouvez :

- changer votre mot de passe. Les appareils mémorisés sont alors oubliés, et un code vous sera de nouveau demandé ;
- activer l'authentification à deux facteurs par application, ou ajouter une clé d'accès (passkey) ;
- consulter vos **appareils mémorisés** et en oublier un, par exemple après avoir utilisé un ordinateur qui n'est pas le vôtre ;
- voir vos sessions actives et déconnecter les autres appareils.

Depuis **Paramètres > Mon historique**, vous retrouvez les actions que vous avez faites sur Naia et vos connexions.

### Coordonnées de paiement {#coordonnees-de-paiement}

Si edPage group vous paie (prestataire externe, apporteur, commercial indépendant, partenaire d'influence), enregistrez dans votre profil votre mode de paiement préféré (mobile money ou virement) et votre numéro ou compte. Ces informations sont chiffrées ; le caissier les lit au moment de vous payer.

## Notifications et messagerie

Vous êtes notifié (icône cloche en haut de l'écran, et souvent par e-mail) aux étapes qui vous concernent : jalon atteint, document à valider, facture due, demande à décider, délai dépassé.

La cloche montre vos dix dernières notifications. **Voir toutes les notifications** ouvre la liste complète, de la plus récente à la plus ancienne. Vous pouvez :

- la filtrer : non lues, sujet (projets, finances, support…), période (7, 30 ou 90 jours) ;
- cliquer sur une notification pour ouvrir la page concernée. Si l'élément a été supprimé depuis, Naia vous le dit et vous laisse sur la liste ;
- **Tout marquer comme lu**.

**Une notification non ouverte est renvoyée.** Si vous n'ouvrez pas une notification affichée seulement dans Naia, elle vous arrive aussi par e-mail après 6 heures (ce délai se règle). L'alerte d'astreinte et les incidents sur des données n'attendent pas. Les codes de connexion et les messages de sécurité ne changent pas. Naia n'envoie aujourd'hui aucun message par WhatsApp.

Chaque projet a aussi une messagerie intégrée pour échanger avec les autres intervenants sans quitter Naia.

## Langue

Naia est disponible en français et en anglais. Une fois connecté, choisissez la langue dans le menu de votre compte (**Langue**) ; sur la page de connexion, le sélecteur est en haut de l'écran.

## Pour aller plus loin

- [Glossaire](./glossaire) : les sigles et les mots du métier (CT-04, BCA, ERA, J+15…) ;
- [Besoin d'aide ?](./support) : où poser votre question.
