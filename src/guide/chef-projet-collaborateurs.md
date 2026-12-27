---
layout: doc
---

# Guide — Ingénierie et projets & Collaborateurs

Piloter et exécuter les projets au quotidien.

Ce guide couvre deux profils proches : le rôle **Ingénierie et projets**, tenu par le chef de projet qui pilote un projet de bout en bout, et les **Collaborateurs / Consultants** (7 métiers), qui réalisent les missions techniques qui leur sont confiées.

Première connexion (code reçu par e-mail, conditions générales, document à signer) : voir l'[introduction](./introduction#premiere-connexion). Les sigles (RA, RP, CT-01, NEXTBOXX…) sont dans le [glossaire](./glossaire).

## Chaque jour

Ouvrez **Accueil**, dans **Mes tâches** :

- **Mes tâches en cours** : vos tâches, celles en retard en tête ;
- **Tâches de mes projets à échéance** (chef de projet) : les tâches de vos projets en retard ou à rendre dans les 2 jours, quel que soit leur assigné ;
- **Documents à valider** (chef de projet) : les documents en attente sur vos projets ;
- **Commandes à valider** et **Projets sans chef de projet** : ce qui attend l'Ingénierie et projets.

Surveillez les notifications (la cloche) : jalon atteint, livrable soumis, facture de prestataire à valider, retard signalé, demande de renfort traitée.

Les échéances : la veille d'une échéance de tâche, l'assigné reçoit un rappel ; le lendemain, si la tâche n'est pas terminée, vous et l'assigné êtes prévenus, une seule fois. Rien n'est bloqué automatiquement : c'est à vous de décaler la date ou de relancer. Un projet bloqué pour impayé ne déclenche ni rappel ni alerte.

## Partie A — Ingénierie et projets (chef de projet)

### Commandes {#commandes}

**Projets > Commandes** liste les commandes des clients : devis, montant (prestations et équipements), date, statut (**En attente**, **Validée**, **Annulée**) et projet, avec des filtres par statut, client et période.

- La signature d'un devis par le client crée une commande validée et son projet.
- Un devis marqué accepté sans signature électronique donne une commande en attente, sauf si le devis signé sur papier est joint. **Valider la commande** crée le projet ; le type de projet est demandé s'il manque.
- **Nouvelle commande** enregistre une commande sans devis ; elle reste en attente tant qu'elle n'est pas validée.
- Seule la Direction annule une commande.

### Étapes d'un projet {#etapes}

Un projet passe par **Cadrage**, **Offre**, **En cours**, **Livré** puis **Clôturé**. Il peut être **Annulé** avant la livraison, par la Direction. Un projet né d'une commande commence au Cadrage, sans chef de projet : **Désigner le chef de projet**, sur sa fiche.

Sur la fiche, les boutons **Passer à l'offre**, **Démarrer le projet**, **Marquer livré** et **Clôturer le projet** font avancer le projet. Tant qu'un document manque, le bouton n'apparaît pas et la fiche liste ce qu'il faut, avec un lien :

| Pour passer à | Il faut                                                                                      |
| ------------- | -------------------------------------------------------------------------------------------- |
| Offre         | la note de cadrage (NC-01) validée                                                           |
| En cours      | SP-01, SP-02 et DV-01 validés, et la commande validée                                        |
| Livré         | SP-03, MQ-01 et TR-01 validés                                                                |
| Clôturé       | LV-01 validé, et l'attestation de bonne fin (ou un bon de livraison) signée des deux parties |

Un document n'est demandé que s'il existe dans le projet, sauf l'attestation ou le bon de livraison à la clôture. **Rouvrir le projet** ou **Revenir à « En cours »** corrige une étape.

Pour clôturer un projet livré, il faut aussi que le Support ait accepté son relais (ou que la Direction vous en ait dispensé).

### Relais vers le Support et garantie {#relais}

Quand un projet est **Livré**, sa fiche montre le **Relais vers le Support**. Ouvrez-le avec **Ouvrir le relais**, ou par **Projets > Projets > Relais vers le Support**.

1. Pour **Accès transmis**, **Documentation**, **Sauvegarde en place** et **Formation du client**, choisissez **Fait** ou **Sans objet**. Pour « Sans objet », écrivez la raison.
2. Remplissez **Points connus** (écrivez « aucun » s'il n'y en a pas) et **Contact**.
3. **Enregistrer**, puis **Transmettre au Support**. Le bouton apparaît quand tout est rempli.

Le Support accepte le relais ou le **renvoie** avec un motif : complétez-le et transmettez-le de nouveau. Si vous rouvrez le projet en « En cours », le relais est à refaire.

**Garantie.** Sur la fiche, **Saisir la garantie** : la date de début et la durée en mois écrite dans le contrat du projet. Naia ne propose aucune durée : tant qu'elle n'est pas saisie, la fiche affiche **Durée de garantie à saisir** et personne n'est prévenu de la fin. Un mois avant la fin, le commercial propose la maintenance au client.

Les projets livrés avant la mise en service du relais n'ont ni relais ni garantie à saisir.

### Créer et piloter un projet

- Créez un projet depuis **Projets > Projets**, avec **Nouveau projet** : client, chef de projet et **type de projet**. Le type choisi pré-remplit les phases et jalons de la méthodologie correspondante (huit types : Site web / présence digitale, Application ou plateforme sur mesure, Conseil en transformation numérique, Architecture des systèmes d'information, Cloud & Infrastructures, Cybersécurité, Intelligence artificielle & données, Formation).
- Un projet peut aussi naître d'une demande du pôle Commercial validée par l'administrateur, ou, pour un **projet de déploiement**, de la première vente payée d'ERA ou d'ELEIS (il est alors confié au chargé de déploiement, et rien n'y est facturé).
- Ajustez les phases et jalons pré-remplis si besoin (renommage, ordre, pourcentage de facturation de chaque jalon facturable) depuis l'onglet **Jalons** de la fiche projet.
- Chaque projet porte une référence unique (par exemple `NAIA-0142`), utilisée par les pôles pour le désigner.
- Constituez l'équipe depuis l'onglet **Équipe** et affectez les tâches, y compris à des prestataires externes. Précisez leur mode de rémunération (forfait, pourcentage de jalon ou taux journalier). Un partenaire ne peut rejoindre son premier projet qu'après avoir validé une formation « Partenaires et experts ».
- Si l'administrateur vous en a donné le droit, la page **Inviter** (menu **Paramétrage et accès**) vous permet d'inviter un prestataire externe ou un collaborateur sur Naia. Vous ne pouvez inviter que ces deux rôles ; sans ce droit, la page n'apparaît pas.
- Besoin d'un renfort ? Dans l'onglet **Équipe**, **Demander un renfort** : décrivez le profil requis (par exemple « Dev Vue senior ») et ajoutez des précisions si besoin. La demande part au gestionnaire RH ; la personne retenue rejoint l'équipe, et vous en êtes notifié.
- Les pôles Support et Commercial peuvent signaler un besoin de développement sur votre projet : il devient une tâche, avec un badge **Support** ou **Commercial** qui en indique l'origine, et vous êtes notifié.
- Suivez l'avancement global avec la vue **Gantt** (par phase et jalon), en bas de l'onglet **Jalons**, ou la vue **Kanban** (par statut de tâche), dans l'onglet **Tâches**.

### Échéances et priorités des tâches

- En ajoutant ou en modifiant une tâche, donnez-lui une **échéance** (facultative) et une **priorité** : basse, normale, haute ou urgente. Elle est normale par défaut. Vous seul, comme chef de projet, et l'administrateur pouvez les changer : l'assigné les voit sans pouvoir les modifier.
- Les badges de chaque tâche montrent sa priorité et son échéance : **En retard**, **Échéance aujourd'hui**, **Échéance demain** ou la date. Dans l'onglet **Tâches**, filtrez par priorité ou par échéance (en retard, sous 2 jours, sans échéance), en liste comme en Kanban.
- Si une tâche est due avant une tâche dont elle dépend, un avertissement s'affiche sous la tâche. Rien n'est bloqué : à vous d'ajuster les dates.
- La veille de l'échéance, l'assigné reçoit un rappel. Le lendemain de l'échéance, si la tâche n'est pas terminée, vous et l'assigné êtes prévenus de son retard, une seule fois. Repousser l'échéance ou terminer la tâche ferme l'alerte. Un projet bloqué pour impayé ne déclenche ni rappel ni alerte.
- Sur votre page **Accueil**, le bloc **Tâches de mes projets à échéance** liste les tâches de vos projets en retard ou à rendre dans les 2 jours.

### Jalons et facturation

- Donnez à un jalon une **Date prévue** (facultative). S'il n'est pas atteint après cette date, il est affiché **En retard** et le chef de projet reçoit un avis dans Naia, une fois.
- À la validation d'un jalon **non facturable**, ajoutez un compte rendu visible par le client et, quand c'est utile, un lien de démo.
- La validation d'un jalon **facturable** prépare sa facture, avec le pourcentage du jalon. Elle part au client quand la Direction l'a validée. Le premier jalon facturable donne l'acompte, le dernier le solde.
- Une facture en retard vous est signalée à titre d'information. Seul un retard de paiement signalé par le caissier peut mener au blocage du projet, sur décision de la Direction ou de l'administrateur : vous ne pouvez ni bloquer ni débloquer un projet.
- Sur un projet **bloqué pour impayé**, les tâches déjà démarrées peuvent se terminer, mais personne ne peut démarrer de nouvelle tâche ni valider de jalon avant le déblocage. Vous pouvez toujours planifier, échanger et déposer des documents.

### Prestataires externes et missions {#prestataires}

**Projets > Prestataires externes** réunit trois pages : **Missions**, **Prestataires** et **À régulariser**.

- **Enregistrer un prestataire** (page **Prestataires**) ouvre l'invitation d'un compte, si vous avez le droit d'inviter. La fiche d'un prestataire montre ses coordonnées, son contrat-cadre, son engagement de confidentialité et ses missions ; **Envoyer les contrats** les lui adresse.
- **Confier une mission** : choisissez le prestataire, le projet (les vôtres), le jalon ou tout le projet, l'intitulé et la rémunération. Il faut son contrat-cadre signé et sa formation d'intégration validée. Ajouter un prestataire depuis l'onglet **Équipe** d'un projet crée aussi une mission.
- Sur la page de la mission : **Envoyer la fiche de mission**, puis, une fois signée, **Démarrer la mission** (vous ou le prestataire) et **Marquer livrée**. La livraison fixe l'échéance de paiement et ferme au prestataire l'accès au projet par cette mission. **Reprendre la mission** annule une livraison tant qu'aucune facture n'est validée. **Annuler la mission** demande un motif.
- **Fixer le montant** corrige le montant total tant qu'aucune facture n'est déposée. Un forfait écrit sur une fiche envoyée ne se change pas.
- Vous ne confiez une tâche à un prestataire que s'il a une mission en cours sur le projet (ou s'il y était affecté auparavant).
- La Direction ou l'administrateur peut **Suspendre**, **Réactiver** ou **Terminer la collaboration**. Un prestataire suspendu ou terminé n'accède plus à aucun projet.
- **À régulariser** liste les prestataires et les missions en cours à qui il manque quelque chose (mission, contrat, fiche signée, montant), avec quoi faire. Rien n'est coupé pour eux.

### Factures des prestataires

Quand un prestataire dépose sa facture (page de la mission, ou onglet **Facturation** du projet, section **Paiements des prestataires**), vérifiez-la puis validez-la. La facture d'une mission ne se valide qu'une fois la mission livrée. La validation crée un ordre de paiement dans la Caisse ; la facture passe « payée » d'elle-même quand le caissier a payé l'ordre. Le partenaire peut retirer sa facture tant qu'elle n'est pas validée ; après, c'est l'ordre de paiement qui s'annule.

### Rapports, signatures et contrats des prestataires

- Dans l'onglet **Documents**, section **Rapports**, créez un rapport à partir de l'un des 12 modèles (RA-01 à RA-04, RP-01 à RP-08) : les sections sont préremplies, vous les complétez, puis vous l'envoyez en signature. Le client et edPage signent avec un code ; chaque document reçoit un numéro (RAI pour un RA, RAP pour un RP).
- Dans l'onglet **Documents**, section **Documents de projet**, rédigez les documents edPage-ICO (les documents types d'edPage group pour les projets) à partir d'un modèle : note de cadrage, cahier des charges, spécifications techniques, proposition de contenus, maquettes, guide du développeur, plan de test et recette, dossier d'exploitation. Le brouillon n'a pas de numéro et l'**aperçu PDF** non plus. **Émettre** donne le numéro (NDC, CDC, STE, PCN, MQE, GDV, CRT, DEX) et fige le texte ; une **nouvelle version** garde le numéro (1.1, 1.2…).
- Le client valide la note de cadrage, le cahier des charges, la proposition de contenus et les maquettes par signature avec un code. Les autres documents se valident dans Naia (bouton **Valider**) par vous ou l'administrateur. Les spécifications techniques et le guide du développeur sont internes par défaut : le client ne les voit pas, sauf si vous les ouvrez à l'émission.
- Sur un plan de test émis, **Créer le rapport de recette depuis ce plan** prépare le rapport RP-02 avec les cas de test.
- Les documents de projet sont numérotés PF (pro forma), AVT (avenant), ATT (attestation, créée à la clôture du projet) ; les nouveaux projets sont PRJ-AAAA-NNN. Les numéros déjà émis sont conservés.
- Un document edPage-ICO émis a aussi sa ligne parmi les **documents du projet** (numéro et modèle, mention « edPage-ICO », sans fichier copié). Un fichier rangé sous ce numéro s'y rattache ; les documents repris de l'archive sont internes jusqu'à ce que la Direction les diffuse.
- Avant d'ajouter un prestataire externe à un projet, il doit avoir signé le **contrat-cadre (CT-01)** et la **convention de confidentialité (CT-02)** : l'onglet **Équipe** propose de les envoyer. Envoyez-lui ensuite la **fiche de mission (CT-03)** (périmètre, dates, frais, conditions) : sa mission ne démarre pas sans sa signature. Le message de refus nomme toujours le document manquant.

### Déposer et classer un document

**Documents > Archives > Recherche** retrouve les documents que vous pouvez déjà ouvrir, **Documents > Modèles** liste les modèles et **Documents > Manuel de procédures** affiche le manuel ([détail](./administrateur#documents-recherche)).

**Documents > Archives** (**Déposer**, **Documents reçus**) sert à ranger les fichiers reçus : Naia lit le fichier, propose le projet, la série, le numéro d'émission, le dossier et la confidentialité ; vous corrigez et **validez**. Vous voyez ce que vous avez déposé et ce qui est proposé ou rangé sur vos projets, et vous ne rangez que sur vos projets. Une version plus ancienne que celle déjà rangée demande une confirmation explicite. La **diffusion au client** est faite par la Direction ou l'administrateur : tant qu'un document n'est pas diffusé, le client ne le voit pas (la page **Documents** de votre projet indique « Pas encore diffusé »). Les documents déposés depuis la page du projet restent à votre main : un livrable ou un rapport est visible du client pour qu'il le valide, les autres types sont internes.

**Documents > Registre de codification** contient les documents hors Naia : la liste des fiches de référence des documents que Naia ne stocke pas (communication, concours, séances, événements) : recherche par code, création et modification (tracées). À la lecture, Naia vous **avertit** (sans bloquer) si un document de communication contient « edPage group », le RCCM ou le NIF, ou si un document interne ne porte pas la mention « Confidentiel ». Un document daté d'avant 2026 reçoit un numéro **ANT-AAAA-NNN** à la validation ; vérifiez la **Date du document** que Naia a lue.

### Avenants et clôture

- Demandez un avenant depuis l'onglet **Facturation**, section **Avenants**, si le périmètre, le délai ou le budget du projet doit changer. L'administrateur prépare le document, que le client signe ; l'impact budgétaire ne s'applique qu'une fois l'avenant signé.
- Au passage à **Livré**, l'attestation de bonne fin est préparée.
- À la clôture du projet, cochez l'éventuelle éligibilité **NextBoxx** et ajoutez une note libre si le projet peut servir de cas réel pour les formations.

## Tickets au N2 {#tickets-n2}

Le menu **Support et opérations** vous montre les tickets que le Support a escaladés au **N2**, et seulement ceux-là. Vous en êtes prévenu dans Naia et par e-mail. Lisez le **Rapport de traitement**, prenez le ticket en charge et répondez au demandeur ou ajoutez une note interne. S’il ne relève pas de l’Ingénierie, **Renvoyer au N1** avec une note.

Un **P1** ne se clôt pas sans **compte rendu d’incident**, dû 5 jours ouvrés après la résolution : **Déposer le compte rendu**.

## Inventaire des accès {#acces}

**Support et opérations > Accès** liste qui a accès à quoi. Vous pouvez **Ajouter un accès** et **Retirer** un accès. Chaque trimestre, l’Ingénierie vérifie que chaque accès reste justifié : **Marquer revu**. Un rappel arrive dans Naia au début du trimestre. **N’écrivez aucun mot de passe, clé ni jeton** : Naia refuse un texte qui y ressemble. Voir le [guide Équipe support](./equipe-support#acces).

## Partie B — Collaborateurs / Consultants

Le parcours est le même quel que soit votre métier (Consultant en transformation numérique, Développeur, Architecte SI, Expert Cloud & Infrastructures, Expert Cybersécurité, Expert IA & Données, Formateur) : seul le livrable attendu change.

### Vos missions

- Consultez les tâches qui vous sont assignées, tous projets confondus, depuis **Projets > Jalons et tâches** ou l'onglet **Tâches** d'un projet.
- Mettez à jour leur avancement depuis **Mes tâches** : **Commencer** une tâche à faire, **Terminer** une tâche en cours, **Rouvrir** une tâche terminée. Une tâche ne peut commencer qu'après celles dont elle dépend, et pas sur un projet bloqué pour impayé.
- Avec **Temps passé**, indiquez le total des heures passées sur la tâche depuis son début, par quarts d'heure (1,25 pour 1 h 15). Déposez vos livrables depuis la fiche de la tâche.
- **Mes tâches** place en tête les tâches en retard, puis les classe par échéance et par priorité. L'échéance et la priorité sont fixées par le chef de projet. Vous recevez un rappel la veille de chaque échéance, et une alerte si elle est dépassée.
- Échangez avec le chef de projet et, selon le contexte, avec le client, par la messagerie du projet.

### Votre dossier

Si vous êtes salarié d'edPage group, le menu **Personnel** (pages **Mon dossier RH** et **Mes congés**) vous donne accès à votre dossier, vos congés et vos bulletins de paie (voir le [guide Ressources humaines](./ressources-humaines#partie-b-salarie)).

## Fiches clients (Ingénierie et projets)

**Clients et contrats > Clients** : vous consultez la fiche d'un client et ses projets que vous pouvez ouvrir. Vous ne la modifiez pas.

L'onglet **Documents** d'une fiche réunit les documents du client et de ses projets, dans leur dernière version. Chacun n'y voit que ceux que son compte peut déjà ouvrir. Les documents à accès restreint (pièces d'identité, statuts) n'y figurent pas.

## Contrats des clients {#contrats}

**Clients et contrats > Contrats et annexes** : vous voyez les contrats d'un client, leur statut et leurs dates, sans les montants ni le texte.
