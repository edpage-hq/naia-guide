---
layout: doc
---

# Guide — Caissier

Tenir la Caisse : encaisser, émettre les reçus, payer, arrêter les comptes.

La Caisse est le journal de trésorerie d'edPage group, en FCFA, réparti sur plusieurs caisses : espèces siège, mobile money, banque, NEXTBOXX (compte Kura) et SEDVER. Le caissier enregistre, la Direction valide et lit tout. La double authentification est obligatoire pour vous (voir [Sécurité du compte](./introduction#double-authentification)). Les sigles de cette page (BCA, Kura, WHMCS, SYSCOHADA…) sont expliqués dans le [glossaire](./glossaire).

## Chaque jour

**Sur Accueil** (bloc « Mes tâches »), quatre groupes : **Dépenses à ordonner ou à payer** (demandes validées dont l'ordre reste à préparer, et charges de la paie à payer), **Ordres de paiement à régler** (validés et arrivés à leur date) et **Virements à confirmer** (virements déclarés par des clients) et **Jalons en attente d'un statut de paiement** (voir [Statut de paiement des jalons](#statut-jalons)).

**Ce que Naia fait seule.** Un ordre de paiement sort de sa pause et devient prêt, vérifié toutes les 5 minutes ; les commissions retenues sont libérées chaque matin vers 6 h ; les rappels avant échéance et les relances après échéance partent chaque jour à 8 h. **Ce qui n'arrive que par notification** : l'alerte d'un ordre de commission libéré mais toujours impayé en fin de jour d'échéance, l'alerte de solde de licence impayé 15 jours après la date, et le rappel et l'alerte d'un revendeur payant en deux tranches.

**Chaque matin.** Ouvrez **Accueil** : confirmez les virements après vérification du relevé, préparez les ordres des dépenses validées, payez les ordres validés, puis regardez le **Compte d'attente**. **Chaque soir** : comptez la caisse et enregistrez son **arrêté**.

**Chaque mois.** Tirez l'**état de caisse** du mois (PDF et Excel) et le journal ; contrôlez les **impayés et échéances** ; vérifiez les tranches NEXTBOXX et leurs rapprochements quotidiens ; remettez à la comptabilité l'export **Comptable SYSCOHADA** (CSV ou Excel).

## Principes

- Le solde d'une caisse est la somme de son journal : entrées moins sorties. Son point de départ est le **solde d'ouverture**, saisi et validé par la Direction.
- **Aucune ligne ne se modifie ni ne se supprime.** Une erreur se corrige par une **écriture inverse**, avec son motif, une seule fois par ligne. La ligne corrigée reste visible, barrée.
- **Celui qui valide ne paie pas** : vous ne pouvez pas payer une dépense ou un ordre que vous avez validé.

## Encaisser

Depuis la fiche d'une caisse (**Finances > Caisse > Caisse**), **Encaisser** un paiement : montant, mode, date, référence (transaction, reçu Kura…), et ce qu'il paie. La liste **mode** présente les moyens de paiement actifs que la Direction a définis :

- une facture de projet ouverte : elle passe « payée » une fois soldée ;
- une proposition envoyée ;
- le **droit d'entrée d'un revendeur** (objet « Droit d'entrée revendeur », puis la marque du revendeur) : il se paie en une fois et en entier, au montant du barème en vigueur pour sa formule, et coche l'étape correspondante de son agrément ;
- l'**échéance de maintenance d'un revendeur** (objet « Maintenance du revendeur », puis l'établissement et sa date) : elle se paie en une fois et pour le **montant exact** ; l'encaissement rétablit la maintenance si elle était coupée ;
- la **commande d'activation d'un revendeur** (objet « Commande d'activation », puis le bon d'activation `BCA-…` envoyé pour paiement) : elle se paie en une fois et **pour le montant exact** du bon ; le reçu passe la commande à « payée » et lance le délai d'activation de 5 jours ouvrés ;
- une autre recette (licence, abonnement, maintenance, hébergement, services, tranche NEXTBOXX, commande SEDVER…), avec le nom du payeur.

**Référence et justificatif.** Pour un virement ou un paiement mobile money, la référence de la transaction et le **Justificatif** sont obligatoires (PDF, JPG ou PNG, 10 Mo au plus). Pour des espèces, le justificatif est facultatif. Un paiement en ligne confirmé par PayGate n'en demande pas. Un justificatif ne se supprime pas une fois l'encaissement validé ; il se consulte depuis le journal, par le lien **Justificatif**.

**Doublon.** Si le même fichier, la même référence, ou le même client avec le même montant le même jour existe déjà, Naia vous le signale. **Voir l'encaissement qui y ressemble**, puis, si ce n'est pas un doublon, cochez **Ce n'est pas un doublon : enregistrer quand même** et validez à nouveau.

**Paiement partiel et trop-perçu.** Après un paiement partiel, le reçu indique le reste à payer. Si le client paie plus que ce qui reste dû sur une facture ou une proposition, le surplus devient un **crédit client**. Dans **Crédits clients**, **Utiliser le crédit** paie une autre facture ou proposition du même client, dans la même devise : aucun argent nouveau n'entre en caisse. Le droit d'entrée, la commande d'activation et la maintenance d'un revendeur se paient toujours au montant demandé.

Chaque paiement identifié reçoit son **reçu** (`REC-AAAA-XXX`), envoyé en PDF au payeur dont l'adresse est connue. Il se renvoie depuis le journal, sauf s'il est annulé. La même série sert aux clients et au réseau. Chaque encaissement a aussi sa **fiche de recette** (`RCT-AAAA-XXX`), que vous téléchargez depuis le journal.

**Annuler un encaissement.** Sur la ligne du journal, **Annuler l'encaissement**, avec le motif. Naia passe l'écriture inverse, le paiement devient « Annulé », la facture est à nouveau due, les commissions et les crédits SEDVER Connect liés sont repris et la Direction est alertée. Rien n'est supprimé : le reçu garde son numéro et s'imprime « annulé ». Si l'encaissement avait créé un crédit client, ce crédit est annulé, ainsi que les paiements faits avec lui. L'annulation est refusée si un remboursement est demandé ou effectué sur ce paiement. Pour un revendeur, elle ne défait pas les effets du paiement (commande payée ou activée, droit d'entrée, maintenance) : signalez-le à la Direction.

**Compte d'attente** : un paiement que personne ne sait encore identifier entre dans le journal sans reçu. Affectez-le dès que vous savez ce qu'il paie ; le reçu est alors émis.

**Virements des clients** : un client qui déclare un virement joint sa preuve. Vérifiez-la sur le relevé ; si un virement en attente n'a pas de référence ou de justificatif, saisissez-les avant de valider. Puis validez (le reçu est émis dans la caisse Banque, ou celle que vous choisissez) ou refusez avec un motif, que le client voit.

## Devis, factures et avoirs {#facturation}

Dans **Finances > Facturation** :

- **Devis**, **Factures pro forma**, **Factures**, **Bons de livraison** et **Avoirs** : vous les préparez, la **Direction les valide**. Un brouillon n'a pas de numéro et se modifie ou se supprime. La validation donne le numéro et fige la pièce. **Nouveau devis** et **Nouvelle facture** sont aussi dans les raccourcis.
- **Envoyer** : sur une pièce validée, **Marquer comme envoyée** note l'envoi au client. Le client ne voit une facture qu'une fois envoyée. Seule une facture validée reçoit un paiement.
- **Réponse à un devis** : sur un devis validé, **Marquer accepté** ou **Marquer refusé**.
- **Pièce suivante**, sans rien ressaisir : **Créer la pro forma**, **Créer la facture**, **Convertir en facture** ou **Générer un bon de livraison**.
- **Factures des jalons** : à la validation d'un jalon, Naia prépare la facture en brouillon.
- **Corriger** : une facture validée se corrige par un **avoir**, validé par la Direction.

Vous n'ouvrez pas les fiches des projets qui ne sont pas les vôtres. Pour un projet, adressez-vous à la Direction.

## Budgets {#budgets}

Dans **Finances > Budgets**, vous consultez tous les budgets, leur réalisé et leur PDF, sans les modifier. Le réalisé vient de vos écritures : une dépense sans poste apparaît sur la ligne **Non affecté**.

## Dépenses

Dans **Finances > Dépenses et paiements > Dépenses**, vous voyez toutes les demandes. Les filtres **Toutes les Unités**, dates et montants réduisent la liste.

- Vous pouvez demander une dépense comme tout le monde (voir [Demander une dépense](./introduction#demander-une-depense)) ou saisir une [dépense déjà payée](./introduction#depense-deja-payee).
- La demande suit le responsable d'Unité puis la Direction. Les charges sociales et impôts préparés par la paie sont décidés par la Direction.
- Une fois validée (onglet **À payer**), cliquez sur **Préparer l’ordre de paiement** : choisissez le **Mode** (espèces, virement ou mobile money ; Naia propose le moyen préféré du fournisseur ou de la personne à rembourser, et vous prévient si vous en choisissez un autre) et la date **Payable le**, puis **Préparer l’ordre**. La demande passe à **Ordonnée** ; la Direction valide l'ordre, que vous payez ensuite dans **Ordres de paiement**.
- Les charges sociales et impôts préparés par la paie se paient directement avec **Payer**.
- Une fois payée, la **Fiche de dépense** (`DEP-AAAA-XXX`) est disponible en PDF.
- Pour une dépense déjà payée depuis la caisse, la banque ou le mobile money, la **Date** proposée au paiement de l'ordre est celle du paiement réel. Si la caisse est arrêtée après cette date, Naia le dit : datez après l'arrêté.
- Une avance payée avec des fonds personnels se paie à la personne qui a avancé : préparer l'ordre crée sa pièce de remboursement (`RMB`).
- Vous ne payez pas une dépense que vous avez décidée, ni le remboursement de votre propre avance.

### Une dépense refusée à rembourser {#depense-refusee-a-rembourser}

Quand la Direction refuse une dépense déjà payée avec l'argent d'edPage, elle désigne la personne qui rembourse. L'onglet **À rembourser** réunit ces sommes (`RGR-AAAA-XXX`).

1. Quand la personne vous rend de l'argent, cliquez sur **Enregistrer un versement** : montant, compte qui le reçoit, moyen et date.
2. Au premier versement, répondez à **La sortie de cet argent figure-t-elle déjà au journal ?** Répondez **Oui, elle y figure déjà** si un arrêté l'a constatée comme écart. Sinon, choisissez **Non : l'écrire maintenant** et le **Compte d'où l'argent est sorti** : Naia écrit la sortie et l'entrée.
3. Plusieurs versements sont possibles, jamais au-delà du reste dû. Une fois tout rendu, la somme passe à **Remboursée**.

Vous n'enregistrez pas vos propres versements. Une erreur se corrige par l'écriture inverse, depuis le journal : le reste dû est rétabli. Ces lignes ne comptent ni comme recette ni comme dépense dans les états.

**Joindre un justificatif** ajoute un fichier, à la demande, au paiement ou après. Aucun ne se remplace. Un fichier déjà joint ailleurs est signalé : confirmez pour l'enregistrer. Une dépense payée sans justificatif est signalée.

## Ordres de paiement

Les **Ordres de paiement** (`OPA-AAAA-XXX`, **Finances > Dépenses et paiements > Ordres de paiement**) réunissent tout ce qui est à payer : dépenses, commissions, salaires, prestataires et remboursements. Les anciens ordres gardent leur numéro `OP`. Filtrez par **Statut**, **Objet** et date « payable ».

- Les ordres de commission, de prestataire et de salaire sont créés seuls et restent en pause pendant le délai de contrôle. L'ordre d'une dépense, que vous préparez, attend la validation de la Direction. Celui d'un remboursement suit son approbation, puis la pause.
- Le jour de l'échéance d'une mission de prestataire livrée et pas encore payée, vous recevez l'avis **Paiement prestataire à faire**. **Projets > Prestataires externes** liste les missions et leurs échéances. La mission passe « Payée » quand son ordre est payé ; tant que la facture n'est pas déposée et validée, il n'y a pas d'ordre.
- Un ordre **Validé, à payer** se paie avec **Payer**, à partir de sa date « payable le », une seule fois. Quand l'ordre porte un mode, c'est ce mode. Le mode préféré du bénéficiaire et ses coordonnées s'affichent.
- Pour une dépense ou un remboursement par virement ou mobile money, saisissez la **Référence du paiement** et joignez la **Pièce du paiement** : les deux sont obligatoires.
- **Ordre de paiement (PDF)** donne l'ordre à signer.
- Si le compte ne contient pas assez, l'ordre attend et la Direction est alertée.
- Une écriture inverse sur le paiement rend l'ordre à nouveau à payer.

### Commissions payées à l'encaissement

Après la date de bascule, chaque encaissement client crée **un ordre de paiement par ligne de commission** (échéance : 3 jours ouvrés). Pour ces ordres, seuls le **Mobile Money** et le **virement** sont proposés, jamais les espèces. Les ordres d'une ligne _retenue_ ou _suspendue_ n'apparaissent pas comme prêts.

- Depuis la fiche d'un encaissement (lien « Fiche de l'encaissement » dans la caisse), enregistrez la **contestation écrite du client** : date de réception, motif et pièce jointe facultative. Les lignes et ordres non payés sont suspendus. **Lever** la contestation (avec la décision) les rétablit.
- Une contestation reçue après le paiement n'a aucun effet sur les commissions.
- Le reçu de décaissement du bénéficiaire détaille commission brute, retenue, reprises déduites et encaissement d'origine.
- Un ordre de commission **libéré** (échéance J+3 ouvrés) et **toujours impayé** à la fin de son jour d'échéance déclenche une **alerte** pour la Caisse et la Direction, une seule fois par ordre ; elle se referme quand l'ordre est payé.
- Quand un **membre** conteste un paiement de commission, la **Direction** décide ; vous n'avez rien à trancher. Un **complément** décidé arrive comme un nouvel ordre, à payer comme les autres ; le paiement déjà fait n'est jamais modifié.

### Préparer les commissions {#preparer-commissions}

Quand la Direction a réglé la date de validation des commissions, les lignes créées à partir de cette date n'ont plus d'ordre automatique : c'est à vous de les préparer. Elles apparaissent dans vos tâches (**Commissions à préparer**) le jour de leur création.

1. Ouvrez **Finances > Commissions > Ventes**, filtre d'état **En attente**.
2. Cochez une ou plusieurs lignes, puis **Préparer** : la fenêtre montre chaque bénéficiaire, chaque montant et le total.
3. La ligne passe à **Préparée** et la Direction est prévenue. Après sa validation (**Validée**), payez l'ordre à partir de sa date « payable le ».

- Naia refuse tout le lot si une ligne ne peut pas être préparée (code en pause ou non actif, aucun contrat signé, contestation écrite) ou si c'est votre propre commission.
- Un ordre refusé par la Direction, ou annulé, renvoie la ligne **En attente**.
- Vous recevez une alerte si une ligne n'est pas validée la veille de son échéance, et une autre si elle n'est pas payée à l'échéance.

**Commissions des projets.** Même geste dans **Finances > Commissions > Projets**, sans date à régler : cochez, **Préparer**, puis payez après la validation de la Direction. Une ligne est bloquée, avec sa raison, sans contrat d'apporteur signé, si le client conteste son paiement par écrit, ou si le projet n'est pas en FCFA.

## Statut de paiement des jalons {#statut-jalons}

Quand un jalon facturable est validé sur un projet, vous êtes prévenu dans l'application et par e-mail. La page **Finances > Facturation > Impayés** liste, sous **Jalons facturables signalés**, les jalons à suivre avec le montant signalé. Pour chacun, choisissez le **Statut de paiement** (**À jour** ou **En retard**), puis **Enregistrer le statut**.

- Un jalon reste dans la liste tant qu'il n'est pas **à jour** : vous pouvez signaler un retard, puis le retour à jour.
- **En retard** prévient la Direction, qui décide de bloquer ou non le projet. Rien n'est bloqué automatiquement.
- Encaisser en entier la facture du jalon le passe à jour tout seul.
- La Direction voit la liste sans pouvoir la modifier.

## Licence payée en deux tranches

Pour une licence ERA payée en deux tranches (60 % puis 40 %), encaissez chaque tranche comme un paiement de la proposition. Le solde n'est pas relancé par les relances habituelles : Naia s'en charge.

- **7 jours avant** la date du solde, le client reçoit un rappel.
- **Le jour du paiement du solde**, Naia émet la clé définitive, révoque la clé provisoire et remet l'installation en service si elle avait été mise en lecture seule.
- **15 jours après la date du solde sans paiement**, la clé provisoire expire et l'installation passe en lecture seule. Vous (et la Direction) recevez **une alerte** ; encaisser le solde lève tout.
- Chaque tranche encaissée donne sa propre commission, payée selon la règle habituelle ; si l'établissement conteste une tranche par écrit, enregistrez la contestation sur le paiement : la commission est suspendue puis payée au règlement.

## Revendeur payant en deux tranches

Quand la Direction a accepté les deux tranches d'un revendeur (BCA ou droit d'entrée), la Caisse attend **la première tranche** (60 %), puis **le solde** (40 %) : le montant doit être exact. Tant que la Direction n'a pas accepté, ou si elle a refusé, seul le prix complet est accepté. Le rappel 7 jours avant l'échéance (J-7) et l'alerte 15 jours après (J+15) arrivent chez vous (comme chez le revendeur, le responsable commercial et la Direction) ; encaisser le solde rétablit ce que l'impayé avait suspendu.

## Transferts et arrêtés {#transferts-et-arretes}

- **Transfert entre caisses** : demandez-le (caisses de départ et d'arrivée, montant, motif et, si vous l'avez, **Référence bancaire ou mobile money**) ; la Direction le valide. Vous pouvez annuler votre demande tant qu'elle n'est pas validée. Une fois validé, il reçoit son numéro : **APP** pour un approvisionnement vers une caisse en espèces, **VRB** pour un versement vers un autre compte. Cliquez sur le numéro pour le PDF. Un transfert n'est ni une recette ni une dépense.
- **Arrêter la caisse** : pour une caisse en espèces, saisissez le **nombre de chaque coupure et pièce** (billetage) ; pour les autres comptes, le **Solde du relevé**. Naia compare au solde du journal ; un écart doit être expliqué. La Direction **valide l'arrêté** ou vous le renvoie avec un motif. Après validation, plus aucune ligne datée avant le comptage ne peut être écrite dans ce compte : une erreur se corrige par une écriture inverse, datée après. Le numéro **ARC** ouvre le PDF à signer.

## Journal d'un compte {#journal}

Sur la fiche d'un compte, chaque ligne montre sa pièce, sa **Source** (Naia, Kura, Kura saisie dans Naia, Commande de revendeur (BCA) ou SEDVER) et le **solde** après elle. Filtrez par dates et par type ; **Journal (PDF)** imprime la période affichée par les dates (le jour même sans date), numérotée **JC**. Le filtre par type ne change pas le PDF.

## Sorties à enregistrer {#sorties}

La page **Caisse** liste les **Sorties à enregistrer** : les ordres validés et les charges de la paie validées. **Payer** ouvre la page où vous les réglez. Aucune sortie ne se saisit librement.

## Fournisseurs {#fournisseurs}

**Finances > Dépenses et paiements > Fournisseurs** liste les factures reçues (`EFF-AAAA-XXX`) et les fiches des fournisseurs, tenues par la Direction (onglets **Factures** et **Fiches**). La pièce d'une facture se consulte aussi depuis sa demande de dépense et son ordre de paiement. Vous y voyez les numéros de compte ou de mobile money.

- Sur une facture **À payer**, **Demander le paiement** crée la demande de dépense en FCFA. Elle suit la décision habituelle, puis son ordre. La facture devient **Payée** quand la dépense l'est.
- **État des factures à payer (PDF)** donne la liste à payer et son total.

**Finances > Dépenses et paiements > Prestataires** montre, par mission, le montant convenu, ce qui est **payé** et ce qui **reste dû**, avec un total par prestataire. Filtrez par prestataire, par projet ou sur **Reste dû**. Seule une facture payée compte comme payée ; un paiement annulé revient dans le reste dû. Un montant non fixé s'affiche **À fixer** et n'entre pas dans les totaux. Le paiement passe toujours par les **Ordres de paiement**. La Direction peut retenir une somme sur une facture validée : l'ordre ne porte plus que le reste. Si le montant change pendant que votre page est ouverte, Naia refuse le paiement et vous donne le nouveau montant.

## Déclaration de perte {#declaration-de-perte}

Un justificatif est perdu ? **Caisse > Déclarations de perte**, puis **Déclarer une perte** : qui déclare et sa fonction, l'objet, la date du paiement, les circonstances et, si vous les avez, le bénéficiaire, le montant, le moyen, une autre preuve et la fiche de dépense payée. La déclaration (**DPJ**) est envoyée à la Direction ; imprimez son PDF pour les signatures. Elle ne se modifie pas, ne déplace aucun argent, et une dépense n'en a qu'une.

## Crédits SEDVER Connect {#credits-sedver-connect}

**Finances > Facturation > Crédits SEDVER Connect** suit, client par client, les **Codes WhatsApp** et les **SMS**. Les deux soldes ne s'additionnent pas.

- **Créditer** : choisissez la **Ligne de facture**, le **Type** et le **Nombre de crédits**. Seules les factures **SEDVER Connect** entièrement encaissées sont proposées, et une ligne n'est créditée qu'une fois. Naia n'envoie rien à SEDVER : faites aussi le crédit sur SEDVER.
- **Annulation d'un encaissement** : si la facture n'est plus soldée, les crédits sont repris. Un solde peut alors devenir négatif ; il est signalé à vous et à la Direction.
- **Saisir un solde relevé** : Naia ne reçoit pas la consommation. Saisissez le solde lu sur SEDVER ; il remplace le solde calculé.
- **Seuil d'alerte** : par client et par type. Le client est marqué **Stock bas** quand son solde atteint le seuil. Sans seuil, pas d'alerte.
- **Suivi mensuel** : choisissez le **Mois** et le **Type**, puis **Exporter le suivi** (PDF numéroté **SCR**). La consommation n'y figure que si un solde a été relevé dans le mois.

## Remboursements

Dans **Finances > Caisse > Remboursements**, cliquez sur **Demander un remboursement** et choisissez la **Nature** : **Paiement d’un client** (tout ou partie d'un paiement confirmé) ou **Crédit client** (en FCFA), avec le montant, le motif et le bénéficiaire. La Direction approuve ou refuse ; l'approbation crée un ordre de paiement. Pour un paiement, l'avoir est émis au paiement de l'ordre et la commission calculée sur ce paiement est reprise. Pour un crédit, le montant sort du crédit à l'approbation et y revient si l'ordre est annulé.

Le remboursement d'une **Avance d’un membre** apparaît de lui-même quand vous préparez l'ordre de la dépense. Chaque pièce porte un numéro `RMB` et une **Fiche de remboursement (PDF)**.

NEXTBOXX et SEDVER (WHMCS) remboursent dans Kura et dans WHMCS, et Naia l'enregistre.

## Relevés clients et relances {#releves-et-relances}

La page **Finances > Facturation > Relevés clients et relances** a trois onglets.

- **Clients** : ce que chaque client doit, avec **Factures échues**, **Montant dû** et **Dernière relance**. Le filtre **Ancienneté** garde les retards à partir de 30, 60 ou 90 jours.
- **Relevés** : les relevés établis. **PDF** le télécharge, **Envoyer** l'envoie par e-mail au client.
- **Relances** : les relances parties, avec la facture, le niveau, le canal et, s'il y en a une, la lettre.

**Générer le relevé** : choisissez le **Client** et les dates **Du** et **Au**. Le relevé reçoit un numéro RLV et ne change plus.

**Suspendre les relances** : un **Motif** est obligatoire. Le client ne reçoit plus de relance jusqu'à **Reprendre les relances**. Les renouvellements SEDVER, la maintenance des revendeurs et l'expiration d'une clé ne sont pas suspendus.

Naia ne relance pas une facture payée, annulée, couverte par un avoir, ou dont un paiement est contesté. Un établissement équipé par un revendeur ne reçoit rien d'edPage : la relance va au revendeur.

## Rapprochement bancaire et mobile money {#rapprochement}

Chaque mois, dans **Finances > États > Rapprochement**, vous comparez le relevé de la banque et du mobile money à la Caisse. Importer un relevé n'écrit rien dans la Caisse.

1. **Rapprocher un mois** : choisissez le compte et le mois. Les mois d'un compte se suivent.
2. Indiquez le **Solde du relevé à la fin du mois** et son numéro, puis **Enregistrer**.
3. Ajoutez les lignes du relevé. Choisissez le fichier (CSV ou Excel `.xlsx`, 2 Mo et 2 000 lignes au plus), dites ce que contient chaque colonne, puis **Importer**. Vous pouvez aussi **Ajouter une ligne** à la main. Réimporter le même relevé n'ajoute rien. Si une ligne est illisible, rien n'est importé et Naia la nomme.
4. Naia propose des rapprochements (même référence, ou même montant à 3 jours près). Décochez ce qui ne correspond pas, puis **Confirmer**. Sinon, **Associer** permet de cocher vous-même les écritures qui font le montant de la ligne ; **Dissocier** annule.
5. Pour des frais de banque ou de mobile money, **Saisir les frais** : joignez le justificatif et **Demander la dépense**. La dépense suit la validation habituelle et n'entre dans la Caisse qu'au paiement de l'ordre.
6. Un encaissement du relevé qui manque dans Naia s'enregistre dans la Caisse, comme tout encaissement.
7. **Marquer comme rapproché** quand vous avez fini. Naia vous signale les rapprochements proposés que vous n'avez pas confirmés, sans vous bloquer. Si l'écart n'est pas nul, expliquez-le.

La Direction valide ensuite, une fois le mois terminé. Jusque-là, tout changement remet le rapprochement à « Ouvert ». Validé, il ne change plus. **PDF** donne l'imprimé à signer. Ce qui n'est pas rapproché est reporté au mois suivant.

## Suivi

- **Finances > Facturation > Impayés** : tout ce qui est dû, avec les rappels envoyés. Naia envoie lui-même les rappels avant échéance et les relances après échéance, chaque jour à 8 h.
- **Finances > États > États de caisse** : pour une période et une caisse (ou toutes), les soldes d'ouverture et de clôture, les entrées et sorties par nature et par mode, les recettes par marque et par client, les dépenses par type, les commissions à payer et les impayés. L'état s'exporte en PDF et en Excel, le journal en PDF, Excel et CSV, et, dans **Rapports**, les exports **Comptable SYSCOHADA (CSV)** et **Comptable SYSCOHADA (Excel)** servent au comptable.
- **Finances > Caisse > NEXTBOXX** (Kura) : les tranches payées dans Kura, avec leur source : « Lue dans Kura » ou « Saisie manuelle ». Tant que la lecture de Kura n'est pas branchée (l'en-tête de la page le dit), saisissez chaque tranche à la main, avec la référence du reçu Kura ; une fois branchée, Naia lit Kura toutes les heures. Une tranche saisie à la main ne se contrepasse pas depuis le journal : elle se corrige ici, avec **Corriger** : « Remboursée dans Kura » (avec le montant remboursé) ou « Annulée dans Kura ». Une tranche lue dans Kura ne se corrige pas dans Naia, ni depuis le journal : Kura la corrige lui-même. Si Kura envoie une tranche déjà saisie à la main, avec la même référence de reçu, elle n'est comptée qu'une fois, au montant de Kura.
- **Finances > Commissions** (commissions ventes) : en lecture.

## Fiches clients {#fiches-clients}

**Clients et contrats > Clients** : une fiche par client. Vous créez et modifiez les fiches, avec leurs onglets **Achats par marque**, **Factures et solde** et **Échéances**. Avec la Direction, vous fusionnez les doublons depuis l'onglet **Doublons** : suivez [la marche à suivre](./direction#fusion-fiches), et lisez la liste des comptes qui auront accès avant de confirmer.

## Contrats des clients {#contrats}

**Clients et contrats > Contrats et annexes** liste les contrats : numéro, type, client, dates (dont « Établi le », la date d'établissement) et statut.

1. **Établir un contrat** (ou le même bouton dans l'onglet **Contrats** d'une fiche) : choisissez le client et le type (contrat de licence ERA ou contrat ELEIS). La fiche doit être complète : Naia nomme les champs qui manquent. Saisissez ce que le modèle demande, puis cochez les lignes du bon de commande, ou reprenez une proposition envoyée. Cliquez sur **Établir le contrat**.
2. La Direction doit d'abord [autoriser le texte « projet »](./direction#contrats).
3. **Envoyer à signer** : les comptes du client sont prévenus. Sans compte, remettez-lui le PDF.
4. Signé sur papier : **Archiver le contrat signé** (PDF et date de signature).

Un contrat signé ne change plus : **Générer l’avenant** (votre texte et sa date d'effet), que la Direction autorise avant l'envoi. **Noter un courrier** garde un non-renouvellement ou une mise en demeure. Avant signature : **Noter un refus** ou **Classer sans suite**. Quand un client refuse, la Direction et l'Administration (finances) sont prévenues, avec le motif. Après la fin d'un contrat, ses avenants non signés ne peuvent plus qu'être classés sans suite. Si la fiche change ou est fusionnée après l'établissement, classez le contrat et établissez-en un nouveau.

La génération est refusée si la grille n'a pas tous les prix du bon de commande, si une ligne n'est pas à son prix catalogue (promotion), ou si un prix ou un taux diffère de ce que le modèle écrit. Le paiement en deux fois n'existe que pour ERA, quand il est ouvert.

## Contrats du personnel {#contrats-personnel}

Les finances préparent, envoient et archivent les contrats du personnel sur **Personnel > Contrats**, et lisent la rémunération qu'ils portent. La Direction les valide avant l'envoi. Voir le [guide Ressources humaines](./ressources-humaines#contrats).

## Échéances des clients {#echeances}

**Clients et contrats > Échéances et rappels** liste la maintenance, les abonnements ELEIS cloud, les gratuités, les renouvellements SEDVER et les tranches. Filtrez par type, période, statut, marque, ou **À facturer**. Chaque montant est celui de la seule échéance.

- **Facturer** : sur une échéance, puis **Préparer la facture**. La facture reste en brouillon jusqu'à la validation de la Direction. Pour une maintenance, les années passées non facturées sont réunies sur la même facture.
- **Noter le non-renouvellement** : quand le client ne renouvelle pas la maintenance, avec le motif. La fiche passe « Sans maintenance » ; elle redevient « Client » au paiement.
- **Noter la mise en ligne** : un contrat signé sans date apparaît sous **Contrats sans date de mise en ligne**. Rien n'est calculé avant.
- **Enregistrer une gratuité** : ERA Admissions ou ELEIS CRM, avec sa date d'ouverture. **Enregistrer une demande de renouvellement** la prolonge d'un an, jusqu'à trois mois après sa fin.

Les montants d'un contrat signé sont ceux du bon de commande. Sans contrat, ils viennent du prix catalogue ; « Prix absent de la grille » empêche la facturation.

Une date passée affiche **À facturer**, **Facture à valider**, puis **Facture à envoyer** une fois la facture validée : vous l'envoyez, comme les autres factures. **Échue** désigne ce que Naia ne facture pas lui-même (tranche, maintenance d'un revendeur, gratuité). Les retards se comptent depuis la date de paiement de la facture si elle est plus tardive que l'échéance.
