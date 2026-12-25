---
layout: doc
---

# Guide — Ressources humaines

Tenir les dossiers du personnel, les congés et la paie ; consulter son propre dossier.

Ce guide couvre deux profils : le **gestionnaire RH**, qui tient le module, et l'**employé**, qui consulte son dossier.

Première connexion (code reçu par e-mail, conditions générales, document à signer) : voir l'[introduction](./introduction#premiere-connexion). Les sigles sont dans le [glossaire](./glossaire).

## Chaque jour

Ouvrez **Accueil**. Le gestionnaire RH y voit, dans **Mes tâches** :

- **Congés à décider** : les demandes en attente (hors les vôtres) ;
- **Paies en brouillon** : les lots de paie que vous n'avez pas encore envoyés à la Direction ;
- **Besoins de renfort à pourvoir** : les renforts demandés par les chefs de projet.

Un salarié responsable hiérarchique y voit **Congés de mon équipe**, les demandes de ses subordonnés à décider.

Surveillez aussi les notifications : nouveau besoin de renfort, nouvelle demande de congé, lot de paie renvoyé par la Direction, fin de période d'essai ou de CDD à venir (30 jours avant, par défaut).

Une demande de congé reste en attente tant qu'elle n'est pas décidée. Un lot de paie non envoyé retarde les bulletins et les paiements du mois.

## Partie A — Gestionnaire RH

La double authentification est obligatoire pour vous (voir [Sécurité du compte](./introduction#double-authentification)). Seuls vous et la Direction voyez les salaires ; l'administrateur gère les comptes mais n'a pas accès aux dossiers.

### Dossiers du personnel

Dans **Personnel > Personnel**, onglet **Personnel**, deux chiffres (**Personnes en poste**, **Échéances à suivre**) précèdent la liste des dossiers. Un dossier a les onglets **Dossier** (emploi, rémunération, informations personnelles), **Pièces**, **Congés** et, pour le gestionnaire RH, **Paie** ; les boutons **Modifier** et **Attestation de travail (PDF)** sont en haut. Depuis cette page et ces onglets :

- ouvrez un dossier pour un compte interne (jamais pour un client, un prestataire externe ou un acteur commercial) : poste, Unité, contrat, responsable hiérarchique, salaire, coordonnées de paiement ;
- joignez les pièces dans l'onglet **Pièces** : contrat, identité, diplôme, médical… Elles sont stockées chiffrées et lisibles par vous, la Direction et le salarié concerné ;
- la fin d'une période d'essai ou d'un CDD vous est signalée 30 jours avant (par défaut) ; la liste affiche alors un badge d'échéance ;
- quand un salarié part, renseignez sa **date de départ** : la liste affiche **Parti le** suivi de la date, et **Conservation échue** une fois la durée de conservation passée.

Chaque ouverture de dossier et chaque lecture de pièce sont inscrites au journal d'audit. Une fois la mention **Conservation échue** affichée (5 ans après le départ par défaut), vous pouvez cliquer sur **Purger le dossier**, en haut du dossier : les pièces et les données personnelles sont effacées, l'identité et les dates gardées.

### Congés et absences

Le sous-menu **Personnel > Congés** a trois pages :

- **Types et jours fériés** : définissez les types de congés (jours par an, payé ou non, décompté du solde ou non) et les jours fériés.
- **Demandes et calendrier** : les demandes et le calendrier des absences des deux mois à venir. Une demande est validée par le responsable hiérarchique du salarié ; à défaut, par vous ou la Direction. Vous pouvez annuler un congé déjà validé.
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

Dans **Personnel > Paie**, la liste des lots montre la période, la référence, l'état, le nombre de bulletins et le net. Ouvrez un lot pour voir ses totaux (**Net**, **Brut**, **CNSS salarié**, **IRPP**) ; ses boutons sont en haut de la page. Chaque mois :

1. **Ouvrez le mois** : chaque salarié en poste qui a un salaire de base reçoit un bulletin.
2. **Saisissez les variables** : primes, heures supplémentaires, retenues. Naia calcule le brut, la CNSS, l'IRPP et le net, avec les taux en vigueur.
3. **Envoyez le lot** à la Direction (**Envoyer à la Direction**), qui le valide ou vous le renvoie avec un motif. Vous ne validez jamais un lot que vous avez préparé.

Un lot passe par trois états : **En préparation** (vous le complétez), **À valider par la Direction**, puis **Validé**. Si la Direction le renvoie, il repasse en préparation avec la mention **Renvoyé par la Direction** et son motif : corrigez, puis envoyez-le de nouveau.

À la validation, les bulletins (`BUL-AAAA-XXX`) sont émis sur le papier en-tête, chaque bulletin reçoit son ordre de paiement dans la Caisse, et les charges sociales et l'IRPP deviennent des dépenses à payer le mois suivant.

Naia produit aussi les états à déclarer en Excel (CNSS et IRPP du mois, état annuel) et l'**attestation de travail** (PDF), disponible en haut du dossier du salarié. La télédéclaration se fait hors de Naia. Pour un salarié qui arrive en cours d'année, saisissez ses **cumuls de paie d'ouverture** dans l'onglet **Paie** de son dossier : choisissez l'année, saisissez les cumuls, puis **Enregistrer les cumuls**.

## Partie B — Employé {#partie-b-salarie}

La page **Mon dossier RH** (menu **Personnel**) vous donne accès, et à vous seul :

- à votre dossier et à vos pièces ;
- à vos **bulletins de paie** et à leurs paiements.

La page **Mes congés** (**Personnel > Congés**) montre votre solde et vos demandes, avec un formulaire pour en faire une nouvelle. Vous pouvez annuler une demande tant qu'elle est en attente.

Si vous êtes responsable hiérarchique, les congés de votre équipe à décider apparaissent sur votre page **Accueil** ; vous les décidez sur la page **Mes congés**.
