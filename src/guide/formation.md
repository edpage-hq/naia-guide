---
layout: doc
---

# Guide — Formation

Tenir le catalogue, les sessions et la validation des formations.

Ce guide concerne le **gestionnaire formation** et le **formateur**, internes ou externes. Tous n'ont pas les mêmes droits dans **Formation** (**Ventes et marketing > Gestion du réseau**) :

- **catalogue, sessions, inscriptions, présence et validation** : le gestionnaire formation, l'administrateur, la Direction et le responsable commercial ;
- **mise en situation** d'un commercial indépendant : le gestionnaire formation, le responsable commercial et la Direction (pas l'administrateur) ;
- **import du quiz** et rattachement d'une banque de questions : l'administrateur et le gestionnaire formation ;
- **formation technique des revendeurs** (CI-07) : l'administrateur et le gestionnaire formation.

Les sigles (CI-07…) sont expliqués dans le [glossaire](./glossaire).

## Chaque jour

**Sur Accueil**, le groupe **Formations à valider** n'apparaît que pour le **gestionnaire formation** : les présences à valider, les plus anciennes d'abord. Les autres rôles n'ont pas ce groupe et ouvrent **Formation** directement.

**Ce qui n'arrive que par une alerte** : un commercial indépendant dont la formation n'est pas validée 10 jours après la création de son compte. C'est une alerte seulement : rien n'est bloqué.

**Chaque matin.** Ouvrez **Accueil**, puis, dans **Formation**, onglet **À valider**, émargez les sessions de la veille et validez les participants. Regardez les mises en situation en attente.

**Chaque mois.** Contrôlez les sessions à venir (places, formateur), les banques de questions rattachées, les formations techniques de revendeurs à valider et les formations à passer en nouvelle version.

## Catalogue et sessions

La page **Formation** a trois onglets : **À valider**, **Sessions** et **Catalogue**. Elle s'ouvre sur **À valider** quand des inscriptions attendent, sinon sur **Sessions**. En haut de la page, **Nouvelle formation** et, pour l'administrateur et le gestionnaire formation, **Quiz**.

- Chaque formation a un intitulé, un public (acteurs commerciaux, prestataires externes et experts, clients, employés…), une marque éventuelle, une durée et un mode.
- Dans **Catalogue**, **Planifier une session** crée ses sessions : dates, lieu ou lien visio, formateur et nombre de places.
- **Ajouter un support** dépose les supports de la formation. Ils sont versionnés et lisibles par les participants.
- **Désactiver** retire une formation du catalogue actif.
- L'onglet **Sessions** liste les sessions de toutes les formations : celles à venir d'abord, puis les passées.
- Sur une session à venir, **Modifier** change ses dates, son lieu ou son lien visio, et **Annuler la session** l'annule avec un motif (mêmes personnes que pour la planification). Les inscrits dont l'inscription est encore ouverte sont prévenus. Une session annulée reste listée et ne reçoit plus d'inscription ; inscrivez à nouveau les participants dans une autre session.

## Inscriptions

- Dans **Catalogue**, **Inscrire** ajoute à la formation un compte, ou un participant sans compte, dans une session ou individuellement.
- Les acteurs commerciaux sont inscrits automatiquement aux formations de leur rôle et de leurs marques.
- Pour une session de mise en service d'un client ERA ou ELEIS, rattachée à son projet de déploiement, le client inscrit lui-même ses participants depuis son espace client, dans la limite des places.

## Messages aux inscrits

À chaque inscription, la personne est prévenue dans Naia et par e-mail : formation, dates, lieu ou lien visio et supports à lire. Sans session, le message le dit. Un participant sans compte reçoit seulement l'e-mail, sans lien vers Naia ; sans adresse e-mail, il ne reçoit rien. Inscrire deux fois la même personne ne crée pas de seconde inscription et n'envoie rien de plus.

## Présence et validation

Dans l'onglet **À valider** :

1. **Émarger** enregistre la présence du participant.
2. **Valider** (avec la note du quiz) ou **Non validée** clôt son inscription. Pour les commerciaux indépendants, les apporteurs et les partenaires d'influence, le quiz est obligatoire, avec 80 % de bonnes réponses.
3. Une **attestation** de participation ou de validation est émise sur le papier en-tête.

La validation a des effets ailleurs dans Naia :

- un acteur commercial qui a validé toutes ses formations voit son **code activé** et ses marques ouvertes. Le commercial indépendant doit le faire dans les 10 jours qui suivent la création de son compte (au-delà, seule une alerte est levée) ;
- un commercial indépendant hors Togo ne peut déclarer une préparation du serveur qu'après avoir validé un cours marqué **Habilitation : préparation du serveur** (réglage du cours) ;
- un prestataire externe ne peut rejoindre un premier projet qu'après avoir validé une formation « Prestataires externes et experts ».

## Quiz en ligne

Le quiz des commerciaux indépendants (20 questions), des apporteurs (10) et des partenaires d'influence (10) se passe en ligne, dans **Ma formation**. Vous le préparez dans **Paramétrage et accès > Marques > Questionnaires** (administrateur ; pour le gestionnaire formation, menu **Paramétrage et accès**) :

1. **Importez** le fichier JSON de la Direction. Une banque est créée par public ; réimporter la même version ne change rien, et une nouvelle version s'ajoute sans effacer les tentatives passées.
2. Vérifiez que chaque formation est **rattachée à sa banque** (c'est automatique pour les formations des apporteurs, partenaires d'influence et commerciaux ERA). Une formation sans banque importée se valide à la main, comme la formation technique CI-07 tant qu'aucune banque technique n'existe.
3. Déposez comme **supports** de la formation le parcours de formation, la grille de mise en situation et la formation technique (PDF).

Pour une formation avec quiz en ligne, le bouton **Valider** disparaît : la réussite du quiz (80 %) valide la formation et active le code. Le participant lance le quiz depuis **Ma formation** : **Passer le quiz**, puis **Commencer le quiz**, puis **Envoyer mes réponses**. Si la Direction lève le quiz pour un participant (« Lever le quiz et activer »), son inscription affiche « Quiz levé par la Direction ». Pour un commercial indépendant, il reste à valider la **mise en situation** (bouton **Valider la mise en situation** sur l'inscription), par le formateur, le responsable commercial ou la Direction ; le code s'active quand le quiz et la mise en situation sont validés, dans l'ordre que vous voulez.

Les tentatives sont illimitées, avec un délai après un échec : réglage « Délai entre deux tentatives au quiz » (30 minutes).

## Formation technique des revendeurs

Sur la fiche d'un revendeur agréé (**Ventes et marketing > Gestion des revendeurs**), onglet **Marques et prix**, l'administrateur ou le gestionnaire formation valide, pour chaque marque, la **formation technique** (préparation du serveur et paramétrage, appelée CI-07) : un bouton **Valider la formation** la date et la met au journal d'audit. C'est la troisième étape de l'agrément, avec le contrat signé et le droit d'entrée encaissé. Le revendeur n'a pas de page « Ma formation ».

## Nouvelle version d'une formation

Quand une marque change beaucoup, passez la formation à une nouvelle version avec **Demander une revalidation** (onglet **Catalogue**) : ceux qui l'avaient validée sont réinscrits.

## Côté participant

Chaque participant retrouve ses formations, ses sessions, ses supports et ses attestations dans **Ma formation** (menu **Réseau commercial**) ; les prestataires externes et experts les retrouvent dans le menu **Personnel**.
