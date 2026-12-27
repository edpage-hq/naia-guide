---
layout: doc
---

# Guide — Ressources humaines

Tenir les dossiers du personnel, les congés et la paie ; consulter son propre dossier.

Ce guide couvre deux profils : le **gestionnaire RH**, qui tient le module, et l'**employé**, qui consulte son dossier.

Première connexion (code reçu par e-mail, conditions générales, document à signer) : voir l'[introduction](./introduction#premiere-connexion). Les sigles sont dans le [glossaire](./glossaire).

## Chaque jour

Ouvrez **Accueil**. Le gestionnaire RH y voit, dans **Mes tâches** :

- **Congés à décider** : les demandes faites avant la décision par Unité, que vous pouvez encore décider (hors les vôtres) ;
- **Paies en brouillon** : les lots de paie que vous n'avez pas encore envoyés à la Direction ;
- **Besoins de renfort à pourvoir** : les renforts demandés par les chefs de projet.

**Congés de mon équipe** montre les demandes à décider à la personne qui en est chargée : le [responsable d'Unité](./introduction#conges-unite), la Direction, ou, pour une demande plus ancienne, le responsable hiérarchique.

Surveillez aussi les notifications : nouveau besoin de renfort, nouvelle demande de congé, lot de paie renvoyé par la Direction, fin de période d'essai ou de CDD à venir (30 jours avant, par défaut).

Une demande de congé reste en attente tant qu'elle n'est pas décidée. Un lot de paie non envoyé retarde les bulletins et les paiements du mois.

## Partie A — Gestionnaire RH

La double authentification est obligatoire pour vous (voir [Sécurité du compte](./introduction#double-authentification)). Seuls vous et la Direction voyez les salaires ; l'administrateur gère les comptes mais n'a pas accès aux dossiers.

### Dossiers du personnel

Dans **Personnel > Personnel**, onglet **Personnel**, deux chiffres (**Personnes en poste**, **Échéances à suivre**) précèdent la liste des dossiers. Un dossier a les onglets **Dossier** (emploi, rémunération, informations personnelles), **Pièces**, **Congés** et, pour le gestionnaire RH, **Paie** ; les boutons **Modifier** et **Attestation de travail (PDF)** sont en haut. Depuis cette page et ces onglets :

- ouvrez un dossier pour un compte interne (jamais pour un client, un prestataire externe ou un acteur commercial) : poste, Unité, contrat, responsable hiérarchique, salaire, coordonnées de paiement ;
- joignez les pièces dans l'onglet **Pièces** : contrat, identité, diplôme, médical… Elles sont stockées chiffrées et lisibles par vous, la Direction et le salarié concerné ;
- la fin d'une période d'essai ou d'un CDD vous est signalée 30 jours avant (par défaut) ; la liste affiche alors un badge d'échéance ;
- quand un salarié part, la Direction enregistre son [départ](./direction#arrivees-departs) ; la date de départ du dossier ne se change pas tant que ce départ est en cours. Une date de départ saisie directement au dossier ne suspend aucun compte : la Direction la voit dans **À décider**. La liste affiche **Parti le** suivi de la date, et **Conservation échue** une fois la durée de conservation passée.

Chaque ouverture de dossier et chaque lecture de pièce sont inscrites au journal d'audit. Une fois la mention **Conservation échue** affichée (5 ans après le départ par défaut), vous pouvez cliquer sur **Purger le dossier**, en haut du dossier : les pièces et les données personnelles sont effacées, l'identité et les dates gardées.

### Contrats du personnel {#contrats}

La page **Personnel > Contrats** liste les contrats préparés dans Naia : numéro, personne, type, début, fin et statut, avec des filtres par type, statut et **Fin proche**. Un dossier les montre aussi, dans l'onglet **Dossier**. Seuls la Direction, les finances et vous les lisez, ainsi que la personne pour les siens ; un responsable d'Unité et l'administrateur n'en voient rien.

Avant de préparer un contrat, complétez le dossier. Selon le type de contrat : poste, Unité, dates, salaire ou indemnité, date et lieu de naissance, nationalité, nature et numéro de la pièce d'identité, adresse, téléphone. Un contrat de prestation ne concerne qu'une personne qui a un dossier du personnel ; son dossier ne porte pas de salaire, car elle est payée par bon de mission. Les prestataires externes d'un projet et leurs missions restent gérés dans les projets.

1. **Préparer un contrat**, choisissez la personne puis le type, parmi ceux que permet son dossier (CDI, CDD, prestation, stage-études ou stage de qualification).
2. Vérifiez les informations tirées du dossier, saisissez le reste (lieu, service, catégorie, primes, astreinte, tuteur, missions…), puis **Préparer le document**. Les champs manquants du dossier sont listés ; rien n'est créé tant qu'il en manque.
3. Le document est en **Brouillon**, numéroté (CTR, CPR ou CST), avec l'engagement de confidentialité (ECD) joint. La Direction le **valide**.
4. **Envoyer à signer** : la personne et la Direction signent dans Naia avec un code reçu par e-mail. Une convention de stage-études, ou de stage de qualification avec un organisme de placement, se signe sur papier : **Archiver la copie signée** (PDF et date de signature). Vous pouvez aussi archiver la copie papier d'un autre contrat envoyé, tant que personne ne l'a signé par code.

Lisez les avis affichés sur la page avant de faire signer : la fiche de poste d'un CDI ou d'un CDD se joint à la main, et Naia ne contrôle pas le minimum d'indemnité d'un stage de qualification. Les textes sont à l'état de projet, non validés par le conseil juridique.

Si le dossier change (salaire, dates, poste, Unité, identité…), un document non signé passe à **À refaire** et la validation tombe : **Classer sans suite**, puis préparez-en un nouveau.

Un contrat **Signé** ne change plus. **Préparer un avenant** le complète ; un CDD se renouvelle une fois, avant son terme. Le statut passe à **Terminé** quand la date de fin ou le départ de la personne est passé. La Direction peut aussi **Mettre fin au contrat**.

Les contrats déposés auparavant restent dans l'onglet **Pièces** : ils ne reçoivent ni numéro ni statut. Personne ne prépare son propre contrat.

### Congés et absences

Le sous-menu **Personnel > Congés** a trois pages :

- **Types et jours fériés** : définissez les types de congés (jours par an, payé ou non, décompté du solde ou non) et les jours fériés.
- **Demandes et calendrier** : les demandes et le calendrier des absences des deux mois à venir. Une demande est décidée par le [responsable de l'Unité](./introduction#conges-unite) ; vous la lisez. Vous pouvez encore décider les demandes faites avant la décision par Unité, et annuler un congé validé de cette époque. Un congé validé par la nouvelle voie, seule la Direction l'annule. Filtrez par **Unité**, par **statut** ou par **période** : la page devient une liste avec le solde de chaque personne. **Réinitialiser** rend l'affichage habituel.
- **Mes congés** : vos propres congés (voir la [partie B](#partie-b-salarie)).

À savoir :

- Le décompte se fait en jours ouvrés, sans les week-ends ni les jours fériés.
- Sur le dossier d'un salarié, l'onglet **Congés**, section **Congés et absences**, montre ses soldes. Vous pouvez y **saisir un congé à sa place** (formulaire de demande) et y **fixer son solde d'ouverture** : choisissez le type de congé et l'année, saisissez le **Solde d'ouverture** en jours, puis **Fixer le solde**. Faites-le pour un salarié qui arrive avec des jours déjà acquis.

### Besoins de renfort

Quand un chef de projet demande un renfort, vous êtes prévenu dans l'application et par e-mail. L'onglet **Besoins de renfort** liste les demandes en attente : projet, profil demandé, précisions et date. Choisissez une **Personne** (collaborateur ou prestataire externe qui n'est pas déjà dans l'équipe), puis **Confirmer l'affectation** : elle rejoint l'équipe du projet et le chef de projet est prévenu. La ligne disparaît pour tous les gestionnaires RH. La Direction voit la liste sans pouvoir confirmer.

Si la personne retenue n'a pas encore de compte Naia (un expert externe, par exemple), demandez d'abord à l'administrateur de le créer.

### Demandes de comptes

Pour une arrivée ou un départ, envoyez une **demande de création ou de retrait de compte** à l'administrateur, qui la traite. Le formulaire est en bas de l'onglet **Personnel** : renseignez nom, e-mail et motif, puis **Envoyer à l'administrateur**. La liste des demandes montre si elles sont traitées ou rejetées.

### Paie

Dans **Personnel > Paie**, la liste des lots montre la période, la référence, l'état, le nombre de bulletins et le net. Ouvrez un lot pour voir ses totaux (**Net**, **Brut**, **Retenues**) ; ses boutons sont en haut de la page. Chaque mois :

1. **Ouvrez le mois** : chaque salarié en poste qui a un salaire de base reçoit un bulletin.
2. **Complétez chaque bulletin** : le montant des **Primes et heures supplémentaires**, puis les retenues données par votre comptable. **Ajouter une retenue** demande un organisme ou un motif et un montant. Laissez cochée **À reverser à cet organisme** pour une cotisation ou un impôt ; décochez-la pour une avance sur salaire. Sans saisie, la retenue est de zéro. **Enregistrer** recalcule le net : le brut moins les retenues.
3. **Envoyez le lot** à la Direction (**Envoyer à la Direction**), qui le valide ou vous le renvoie avec un motif. Vous ne validez jamais un lot que vous avez préparé.

Un lot passe par trois états : **En préparation** (vous le complétez), **À valider par la Direction**, puis **Validé**. Si la Direction le renvoie, il repasse en préparation avec la mention **Renvoyé par la Direction** et son motif : corrigez, puis envoyez-le de nouveau.

À la validation, les bulletins (`BUL-AAAA-XXX`) sont émis sur le papier en-tête, chaque bulletin reçoit son ordre de paiement dans la Caisse, et les retenues à reverser deviennent des dépenses à payer le mois suivant, une par organisme. Naia ne contient aucun taux et ne calcule pas la part patronale : demandez-la comme une dépense ordinaire.

Sur un lot validé, **État des salaires et prestataires (PDF)** donne les montants payés, les retenues et les sommes à reverser ; les factures des prestataires du mois y figurent. **État du mois (Excel)** et **État annuel (Excel)** servent à préparer vos déclarations. Naia produit aussi l'**attestation de travail** (PDF), disponible en haut du dossier du salarié. La télédéclaration se fait hors de Naia. Pour un salarié qui arrive en cours d'année, saisissez ses **cumuls de paie d'ouverture** dans l'onglet **Paie** de son dossier : choisissez l'année, saisissez les cumuls, puis **Enregistrer les cumuls**.

## Partie B — Employé {#partie-b-salarie}

La page **Mon dossier RH** (menu **Personnel**) vous donne accès, et à vous seul :

- à votre dossier et à vos pièces ;
- à vos **bulletins de paie** et à leurs paiements.

La page **Mes contrats** (**Personnel > Contrats**) montre les contrats qui vous ont été envoyés depuis Naia. Pour signer, ouvrez le contrat, lisez-le, demandez le code, saisissez-le et signez ; vous pouvez aussi le refuser avec un motif. La copie signée se télécharge sur la même page : elle n'est pas envoyée par e-mail.

La page **Mes congés** (**Personnel > Congés**) montre votre solde et vos demandes, avec un formulaire pour en faire une nouvelle. Vous pouvez annuler une demande tant qu'elle est en attente ; un congé validé, vous ne l'annulez pas. Qui décide, et ce que vos collègues voient : [Les congés de votre Unité](./introduction#conges-unite).

Si une demande plus ancienne vous revient comme responsable hiérarchique, elle apparaît sur votre page **Accueil** ; vous la décidez sur la page **Mes congés**.
