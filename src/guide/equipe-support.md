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

Les trois rôles peuvent se combiner sur un même compte : vous avez alors les écrans de chacun. Première connexion (code reçu par e-mail, conditions d'utilisation, document à signer) : voir l'[introduction](./introduction#premiere-connexion). Les sigles (ERA, ELEIS, NEXTBOXX, N1, N2…) sont expliqués dans le [glossaire](./glossaire).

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

Les revendeurs agréés n'écrivent pas dans ces files : leurs demandes techniques passent par leur propre espace (tickets `TKN`). L'agent support et l'administrateur les traitent.

**Tickets des revendeurs (agent support).** **Support et opérations > Revendeurs** : ouvrez un ticket, **Prendre en charge**, répondez, puis choisissez le statut après envoi. Une **note interne** n'est pas montrée au revendeur. Vous êtes alerté d'un nouveau ticket et d'un P1 non pris en charge à son délai. Pour un établissement en marque blanche, ne nommez ni edPage, ni Naia, ni une marque (Naia refuse l'envoi), et ne contactez jamais l'établissement. Le chargé de déploiement et l'équipe NEXTBOXX n'ont pas cette liste.

## Traiter un ticket

Dans **Support et opérations**, la liste montre les **Tickets ouverts**. Des filtres affichent les tickets clos ou tous les tickets, et choisissent la file, la priorité (ou **Priorité à choisir**), le niveau, les seuls tickets **En retard** ou ceux dont le **Compte rendu dû** ; la recherche porte sur le numéro, l’objet et le demandeur. Les tickets en retard viennent en tête, puis les **P1** et les tickets **Critique**, puis les autres par échéance. Le bouton **Nouveau ticket** enregistre une demande reçue par téléphone, WhatsApp, e-mail ou de vive voix : choisissez le **Canal d’entrée**, le **Type** (demande, anomalie, évolution, incident sur des données) et la **Priorité**. Un **incident sur des données** est toujours en P1.

Sur la fiche d’un ticket, le panneau **Suivi** montre la priorité, le type, l’échéance, l’agent, le niveau, la gravité (quand le ticket en a une) et la catégorie. Il est à droite de la conversation sur ordinateur, au-dessus sur téléphone.

1. **Prenez-le en charge** : cliquez sur **Prendre en charge** ; le ticket ouvert passe à **Pris en charge** et, s’il n’avait pas d’agent, vous est attribué. Si le ticket porte **Priorité à choisir** (demande venue du portail ou par e-mail), choisissez-la avec **Modifier le suivi** : son échéance en dépend, comptée depuis la création. **Modifier le suivi** change aussi l’agent, le statut, la priorité, le type et la catégorie (incident, demande, question, bug produit, visite, pédagogique, recours sur un refus de remise). Une priorité choisie se change, mais ne se retire pas. Le niveau (N1 ou N2) ne se change pas ici : voir [Escalade au N2](#escalade-n2).
2. **Vérifiez le droit au support**, affiché sur le ticket. Il suit le paiement du client :
   - **Support complet** : licence et maintenance à jour, ou abonnement à jour ;
   - **En démo : support complet** ;
   - **Communauté seulement** : CRM ELEIS gratuit ;
   - **Traité dans WHMCS** : les clients SEDVER sont servis dans WHMCS, sauf les clients directs ;
   - **Impayé : support suspendu** : une échéance de paiement du client est dépassée. Le support est suspendu tant qu'elle n'est pas réglée ; en cas de doute, demandez à la Direction.
3. **Répondez** au client, ou ajoutez une **note interne** qu'il ne voit pas.
4. **Résolvez** : le demandeur est invité à confirmer. Il le fait dans son espace client (bouton **Confirmer la résolution**, ou une note de 1 à 5) ; il reçoit un e-mail si son adresse n’est pas celle de l’espace client. Sans réponse sous **3 jours ouvrés**, le ticket est clos automatiquement. Une réponse de sa part le rouvre. Sans aucune adresse connue, le ticket reste **Résolu** : clôturez-le vous-même.

### Délais {#delais}

Les tickets de la file **Clients** ont une priorité, qui fixe l’engagement :

| Priorité                               | Engagement                     | Comment il se compte           | Tenu quand le ticket est              |
| -------------------------------------- | ------------------------------ | ------------------------------ | ------------------------------------- |
| P1 · Bloqué, fuite ou perte de données | intervention sous 4 h          | jour et nuit, week-end compris | pris en charge, ou a reçu une réponse |
| P2 · Gêne ou anomalie                  | correction sous 5 jours ouvrés | jours ouvrés                   | résolu                                |
| P3 · Question d’usage                  | réponse sous 1 jour ouvré      | jours ouvrés                   | a reçu une réponse                    |
| P4 · Demande d’évolution               | réponse sous 10 jours ouvrés   | jours ouvrés                   | a reçu une réponse                    |

Les jours ouvrés excluent les jours fériés, et la journée va de 8 h 30 à 17 h 30 (heure de Lomé) : un P3 créé le mardi à 17 h 15 est dû le mercredi à 17 h 15. Un P1 créé à 22 h est dû à 2 h. Ces délais sont des réglages : l'administrateur les prépare, la Direction les valide.

Au statut **En attente du demandeur**, le délai d’un P2, P3 ou P4 est suspendu, et reprend à sa réponse. Celui d’un P1 ne s’arrête jamais. Un ticket traité après son échéance porte **Traité hors délai**, même une fois clos.

Les autres tickets gardent leur délai : 5 jours ouvrés pour une visite d’évaluation, un jour ouvré pour un ticket sans priorité et pour les files du réseau commercial et de NEXTBOXX. Pour une licence ELEIS, la gravité donne la priorité et son délai propre (4 h, 24 h ou 72 h) s’applique s’il est plus court. Vous êtes alerté avant le dépassement, la Direction au dépassement.

### Client sans maintenance ni abonnement {#sans-maintenance}

Quand Naia ne trouve ni maintenance, ni abonnement, ni garantie en cours, la fiche le signale. La demande est enregistrée quand même. Vérifiez, expliquez-le au demandeur, puis cliquez sur **Transmettre au Commercial**, une seule fois par ticket.

## Espace client

Depuis le ticket, **Envoyer au client le lien de son espace** lui adresse un **lien personnel** vers son espace client edPage. Sans compte, il y crée et suit ses demandes, retrouve ses propositions et ses reçus, et donne ou retire son **accord d'intervention à distance** : un accord vaut pour un ticket, pour une durée limitée, et il est tracé.

## Visites d'évaluation

**Planifier une visite**, sur la fiche du ticket, fixe la date ; ensuite rédigez son compte rendu et son chiffrage, frais de déplacement inclus.

## Escalade au N2 {#escalade-n2}

Le **N1** est le Support, le **N2** l’Ingénierie et projets. Sur la fiche, dans **Escalade**, cliquez sur **Escalader au N2** et remplissez le **rapport de traitement** : **Constat**, **Étapes essayées**, **Résultat**, **Hypothèse**, avec au besoin 5 pièces au plus (PDF, JPG ou PNG, 10 Mo chacune). Sans rapport, le ticket ne passe pas au N2. Pour un **P1**, le constat et les étapes suffisent : **Compléter le rapport** ensuite. Seul un ticket ouvert s’escalade.

L’Ingénierie peut **Renvoyer au N1**, avec une note ; une nouvelle escalade demande un nouveau rapport. Le demandeur ne voit jamais le rapport, les notes ni leurs pièces.

- **Escalader en développement** : une fois le ticket au N2, un bug produit devient, avec le bouton **Escalader**, une tâche du projet choisi, avec le badge **Support**.

## Compte rendu d’un P1 {#compte-rendu}

Un **P1** ne se clôt pas sans **compte rendu d’incident**. Cliquez sur **Déposer le compte rendu** : ce qui s’est passé, la cause, ce qui a été fait et, si vous le souhaitez, comment éviter que cela se reproduise. Il est dû **5 jours ouvrés** après la résolution ; passé ce délai, un rappel est envoyé une fois. Il se corrige jusqu’à la clôture.

Si le demandeur confirme avant le dépôt, sa confirmation est enregistrée et le ticket se clôt dès que le compte rendu est déposé.

## Incident sur des données {#incident-donnees}

Dès qu’un ticket reçoit le type **incident sur des données**, Naia alerte la Direction. La fiche montre deux délais, comptés en heures réelles, nuits et week-ends compris : **Informer la Direction** (12 heures) et **Informer les clients concernés** (72 heures). Une fois l’information réellement faite, notez-la avec **Noter que la Direction est informée** ou **Noter que les clients sont informés** : cette note ne s’annule pas.

**Naia n’envoie rien aux clients.** Ouvrez **Message préparé pour les clients concernés**, complétez les zones vides, faites-le valider par la Direction, puis envoyez-le vous-même.

Si la fiche dit que Naia n’a alerté ni la Direction, ni personne, prévenez la Direction vous-même.

## Astreinte {#astreinte}

Le menu **Support et opérations** ouvre l’**Astreinte**, avec deux onglets : **Planning** et **Alertes de nuit**. Les agents support agissent ; la Direction consulte. L’équipe NEXTBOXX et le chargé de déploiement n’y ont pas accès.

### Planning

Une semaine va du **lundi 8 h 30 au lundi suivant 8 h 30**, heure de Lomé.

1. **Planifier** : choisissez la **Personne d’astreinte** et le **Suppléant**, deux personnes différentes.
2. **Publier**, au moins une semaine à l’avance : les deux personnes sont prévenues. Plus tard, la publication reste possible, avec un avertissement.
3. Après publication, **Remplacer** : choisissez la place, la nouvelle personne et le **Motif**. La personne remplacée et la nouvelle sont prévenues ; le remplacement reste affiché sur la semaine. Avant publication, utilisez **Modifier**.

Une semaine sans personne est signalée au responsable et à la Direction dès qu’elle est à moins de 7 jours. Il en va de même d’une personne planifiée en congé, partie ou sans compte actif.

### Alertes d’un P1

Un ticket **P1** (créé, devenu P1 ou rouvert) alerte la personne d’astreinte, **à toute heure**, dans l’application et par e-mail. **WhatsApp n’est pas branché** : gardez vos e-mails accessibles la nuit.

Répondez par l’un de ces trois gestes : **Accuser réception** (onglet **Alertes de nuit**), **Prendre en charge** (fiche du ticket) ou une réponse au demandeur. Une note interne ne compte pas. **Accuser réception** prend le ticket en charge à votre nom.

Sans accusé après **30 minutes** (délai réglable dans les Paramètres), le suppléant est alerté, puis, après le même délai, le responsable Support, à défaut la Direction. Une personne en congé ou sans compte actif est sautée, et l’écran le dit. Les tickets des revendeurs (TKN) ne passent pas par l’astreinte.

## Sauvegardes {#sauvegardes}

**Support et opérations > Sauvegardes** a deux onglets : **Sauvegardes du jour** et **Tests de restauration**. Les agents support saisissent ; la Direction consulte.

Chaque matin, **Saisir les sauvegardes du jour** : **Sauvegarde de la nuit**, **Copie de secours Backblaze**, chacune **Réussie** ou **En échec**, et des **Observations**. Il y a une ligne par date ; **Corriger** la modifie et **Saisir un autre matin** en ajoute une oubliée.

- Un **échec** ouvre un ticket **P2**, une seule fois pour ce matin. Il reste ouvert même si vous corrigez la ligne : fermez-le depuis les tickets.
- Un jour ouvré sans saisie à **10 h** (heure de Lomé, réglable), le Support reçoit une alerte.

Faites au moins un **test de restauration** par mois : **Enregistrer un test** (date, établissement testé, durée en minutes, résultat, notes). La page donne le bilan du trimestre. Après un mois complet sans test, la Direction est alertée.

Ces alertes commencent après votre première saisie.

## Satisfaction des écoles {#satisfaction}

**Support et opérations > Satisfaction** liste les écoles ERA et ELEIS d’edPage, avec leur mise en ligne, l’envoi prévu, la note et le statut : **À envoyer**, **Sans réponse**, **Répondu**, **À venir** ou **Sans date**. Le questionnaire est dû **3 mois** après la mise en ligne, puis chaque année après le dernier envoi.

1. Envoyez le questionnaire vous-même (WhatsApp) : **Naia n’envoie rien à l’école**.
2. **Marquer envoyé**, avec la date d’envoi.
3. À la réponse, **Saisir la réponse** : la note sur 10, la date et un commentaire.

Sous **7**, le responsable Support doit appeler l’école : elle apparaît dans **Appels à passer** et dans ses tâches. Après l’appel, **Noter l’appel**. La page donne la moyenne du trimestre. Cette note n’est pas la note de 1 à 5 d’un ticket.

Une école **Sans date** n’a pas de date de mise en ligne dans Naia : notez-la dans **Échéances et rappels**. La fiche client a un onglet **Questionnaires de satisfaction**.

## Accès {#acces}

**Support et opérations > Accès** dit qui a accès à quoi. **N’y écrivez jamais de mot de passe, de clé ni de jeton** : Naia refuse un texte qui y ressemble. Indiquez seulement où le secret est conservé.

- **Ajouter un accès** : la personne, le système ou outil, le niveau, la date et une note facultative.
- **Retirer** : retirez d’abord l’accès dans le système, puis notez la date dans Naia.
- **Marquer revu** : la revue trimestrielle est faite par l’Ingénierie.

Quand une personne partie garde un accès, le Support et la Direction sont alertés le jour même.

Quand une arrivée est ouverte, vous recevez l'avis **Arrivée à préparer** avec le nom de la personne : préparez ses accès et son matériel, puis inscrivez les accès ici.

## Recours sur un refus de remise

La Direction décide. Accordé, la remise s’applique à la proposition encore en brouillon.

## Installations ERA

L'entrée **Clients et contrats** ouvre le registre de tous les établissements équipés d'ERA, quel que soit le vendeur (edPage, réseau commercial ou revendeur agréé). Elle est ouverte à l'agent support et au chargé de déploiement. Pour les deux, c'est le menu **Clients et contrats**. L'équipe NEXTBOXX n'y a pas accès.

### Lire le registre

Chaque ligne donne l'établissement, son vendeur, la marque et la formule (le nom du revendeur s'affiche en texte simple, sans lien vers sa fiche), l'hébergement et le domaine, la date de dernière vérification de la clé, le **statut** (**Active**, **Lecture seule** ou **Révoquée**), la version, la mise en service et la maintenance. Les filtres en haut de page permettent de chercher par marque, statut, vendeur, maintenance ou serveur.

À repérer :

- **Serveur non déclaré** : l'installation n'a pas encore de serveur enregistré ;
- **Clé sur deux serveurs** : la même clé est vue sur deux serveurs. C'est anormal : l'administrateur et la Direction sont prévenus comme vous ; voyez avec l'administrateur ;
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

À qui s'adresser : l'**administrateur** pour une clé, un serveur à enregistrer ou à changer, une clé sur deux serveurs ; la **Direction** pour un revendeur ou une maintenance impayée.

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
