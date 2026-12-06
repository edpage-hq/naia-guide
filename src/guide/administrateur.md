---
layout: doc
---

# Guide — Administrateur

Gérer les comptes, la facturation et les paramètres, et valider les opérations de la Caisse.

En tant qu'Administrateur, vous avez accès à presque toute la plateforme. Deux domaines vous restent fermés : les dossiers RH et la paie, réservés au gestionnaire RH et à la Direction. La double authentification est obligatoire pour vous (voir [Sécurité du compte](./introduction#double-authentification)).

## Comptes et accès

Dans la section **Équipe** du menu :

- **Utilisateurs** : créez et gérez les comptes, attribuez un ou plusieurs rôles internes, ou un rôle externe. Les changements de rôle sont tracés dans le journal d'audit. Pour retirer un accès, suspendez le compte : un compte suspendu ne peut plus se connecter, ni sur le web ni sur l'application mobile.
- Créez aussi depuis **Utilisateurs** les comptes des **contributeurs externes** des pôles, et ceux des experts externes que le pôle RH doit pouvoir affecter à un projet.
- **Demandes de comptes** : traitez les demandes de création ou de retrait envoyées par le gestionnaire RH. Créez le compte (formulaire ou invitation), puis marquez la demande traitée ; un retrait suspend le compte et lui ôte ses rôles.
- Pour un commercial indépendant ou un apporteur, choisissez les **produits confiés** sur sa fiche (avec le pays et les pôles, à la création). Sous l'exclusivité d'un revendeur pour ce pays, cette marque et ces pôles, la création est refusée avec un message. Un produit retiré l'est après un préavis de 15 jours ; le reconfier pendant le préavis l'annule.

## Administration

La rubrique **Administration** regroupe :

- **Organisations** : clients et partenaires ;
- **Types de projet** : phases, jalons et pourcentages de facturation par défaut de chaque type, qui pré-remplissent un nouveau projet ;
- **Devises** ;
- **Paramètres** : les réglages du back-office (délais de paiement, délais surveillés, taux de commission, attribution des pistes, délais du support, mots interdits dans les codes…). Un changement prend effet tout de suite ou à une date future, jamais dans le passé ; l'ancienne valeur reste dans l'historique, avec son auteur et son motif ;
- **Papier en-tête** : le texte du pied de page de tous les documents émis. Chaque modification crée une nouvelle version datée ; un document garde la version en vigueur à son émission ;
- **Modèles juridiques** : contrat du commercial indépendant, convention d'apport, charte du partenaire d'influence, conventions des produits. Une version publiée ne se modifie jamais : publiez-en une nouvelle, avec un motif. Les signataires concernés la signent alors de nouveau ;
- **Soumissions des pôles** : voir ci-dessous ;
- **Échanges avec les produits** : les messages échangés avec ERA, ELEIS, Kura et SEDVER. Un message en échec ou en attente se renvoie d'ici ;
- **Produits WHMCS** : la correspondance entre les produits WHMCS et les offres de la grille. Un produit inconnu attend d'être classé ici ;
- **Séries** : le registre des séries de documents et des préfixes de numéros (CCI, CAA, FAC, ANT…), en lecture seule. Pour chacun : ce qu'il désigne, un exemple, s'il est géré dans Naia ou seulement une fiche de référence, son niveau de confidentialité (public, client, interne ou restreint) et le prochain numéro de l'année, affiché sans être consommé. La Direction y a aussi accès. Les pièces hors 2026 portent une référence antérieure `ANT-AAAA-NNN`.

**Réglages des règles métier (Paramètres).** Ces valeurs étaient fixes ; elles se règlent désormais dans l'onglet indiqué, et les écrans et messages qui les citent affichent la valeur en vigueur. Les valeurs par défaut sont celles d'avant.

| Paramètre                                         | Onglet      | Défaut            | Effet                                                                                                                                                                                                             |
| ------------------------------------------------- | ----------- | ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Validité d'un devis                               | Commercial  | 30 jours          | Durée pendant laquelle un devis envoyé peut être signé                                                                                                                                                            |
| Part de celui qui a mené au paiement              | Commissions | 70 %              | Partage de commission entre deux commerciaux ; l'autre reçoit le reste. S'applique aux partages enregistrés ensuite : un partage déjà décidé garde ses parts                                                      |
| Taux minimum et maximum d'un apporteur de projets | Commissions | 5 % et 15 %       | Bornes du taux du contrat d'apporteur ; le minimum ne peut pas dépasser le maximum                                                                                                                                |
| Préavis d'un contrat                              | Commercial  | 15 jours          | Délai entre la demande de fin d'un contrat commercial et son effet                                                                                                                                                |
| Préavis de retrait d'un produit                   | Commercial  | 15 jours          | Délai avant qu'un produit confié à un commercial lui soit retiré                                                                                                                                                  |
| Rappel de décision sur un contrat                 | Commercial  | 15 jours          | Délai avant le rappel envoyé à la Direction                                                                                                                                                                       |
| Fenêtre de rattrapage                             | Commercial  | 7 jours           | Délai pendant lequel un code client peut être rattrapé                                                                                                                                                            |
| Validité de l'engagement de saisie                | Commercial  | 15 jours          | Durée pour signer l'engagement de l'établissement                                                                                                                                                                 |
| Ancienneté maximale d'une vidéo                   | Commercial  | 62 jours          | Plus ancienne date acceptée pour une vidéo de partenaire                                                                                                                                                          |
| Ancienneté maximale d'un contact de piste         | Commercial  | 30 jours          | Plus ancienne date acceptée pour un contact saisi après coup                                                                                                                                                      |
| Tâches proches dans « Aujourd'hui »               | Projets     | 2 jours           | Les tâches en retard ou dues dans ce délai remontent au chef de projet                                                                                                                                            |
| Durées d'accès à distance                         | Support     | 1,2,4,8,24 heures | Durées proposées au client ; de 1 à 8 valeurs croissantes, de 1 à 168                                                                                                                                             |
| Durée d'un appareil de confiance                  | Sécurité    | 30 jours          | Durée sans code par e-mail sur un navigateur mémorisé. Le code (15 minutes, 5 essais) reste fixe                                                                                                                  |
| Plan d'échéances proposé par défaut               | Paiements   | 50@0, 50@30       | Échéances préremplies par « Fractionner le paiement » d'une proposition, au format pourcentage@jours : de 2 à 6, de plus en plus tardives (0 à 365 jours), somme 100 %. Le commercial peut les modifier           |
| Écart entre deux échéances ajoutées               | Paiements   | 30 jours          | Jours ajoutés à la dernière échéance quand le commercial en ajoute une à la main                                                                                                                                  |
| Durée de l'essai d'un contractant                 | Commercial  | 6 mois            | Essai d'un nouveau contrat de commercial indépendant et de son unique renouvellement (1 à 24). Les contrats ouverts gardent leurs dates                                                                           |
| Fiche terrain ERA : score pour inviter            | Commercial  | 7 sur 10          | À partir de ce score une école est proposée à l'invitation ; doit rester au-dessus du seuil de liste d'attente                                                                                                    |
| Fiche terrain ERA : score pour la liste d'attente | Commercial  | 5 sur 10          | À partir de ce score une école est mise en liste d'attente ; en dessous, non retenue                                                                                                                              |
| Fenêtre de volume d'un revendeur                  | Revendeurs  | 12 mois           | Mois d'activations payées comptés pour le minimum de la marque blanche et les objectifs d'exclusivité, et écart entre deux contrôles annuels. Les dates déjà enregistrées ne bougent pas                          |
| Cycle de maintenance d'une installation           | Revendeurs  | 12 mois           | Mois entre la mise en service et la première maintenance due, puis entre deux échéances. Les échéances déjà enregistrées ne bougent pas ; la grille de prix garde son libellé « dès la 2e année »                 |
| Renouvellement SEDVER : alerte à la Direction     | SEDVER      | 3 mois            | Mois avant le renouvellement où la Direction est alertée et la facture préparée ; doit rester la plus longue étape                                                                                                |
| Renouvellement SEDVER : relance                   | SEDVER      | 1 mois            | Mois avant le renouvellement de la relance du client                                                                                                                                                              |
| Renouvellement SEDVER : e-mail et WhatsApp        | SEDVER      | 14 jours          | Jours avant le renouvellement de la relance par e-mail et WhatsApp                                                                                                                                                |
| Renouvellement SEDVER : avertissement de coupure  | SEDVER      | 3 jours           | Jours avant le renouvellement de l'avertissement de coupure ; la coupure a lieu le jour du renouvellement. L'ordre des quatre étapes est contrôlé à l'enregistrement. Un renouvellement déjà créé garde ses dates |
| Validité du lien de facture SEDVER                | SEDVER      | 1 mois            | Mois après le renouvellement pendant lesquels le lien de la facture envoyé à un contact sans compte reste valable                                                                                                 |
| Restitution des données d'un hébergement suspendu | Caisse      | 3 mois            | Mois cités dans l'avis de blocage envoyé au client                                                                                                                                                                |
| Mois commissionnés d'un service SEDVER            | Commissions | 12 mois           | Mois d'un service SEDVER qui donnent droit à commission ; sans effet tant que le réseau ne vend pas SEDVER                                                                                                        |

Les textes signés des contrats (préavis de 15 jours, partage 70 % / 30 % et période d'essai de six mois du contrat de contractant) gardent leur valeur : changer un de ces réglages demande à la Direction de publier une nouvelle version du modèle.

Les textes des messages de renouvellement SEDVER (modèles MS-01) restent modifiables par la Direction : si l'échelle change, elle ajuste les durées citées dans leur texte.

**Contractor objectives.** The objectives copied to each new independent contractor contract are set in **Administration > Contractor objectives** (administrator and Direction): one line per product, month and indicator, with an optional reason; each change keeps its history. A month with no line has no target, only the monthly review, and months beyond the trial length are not copied. Contracts already opened keep their objectives: edit them contract by contract.

## Facturation

Dans la section **Facturation** :

- **Devis** et **Factures pro forma** : créez-les librement, y compris avant tout projet ;
- **Factures** : les factures des jalons facturables sont émises automatiquement par la Caisse à la validation du jalon. Une facture reçoit son numéro à l'émission ; tant qu'elle est en brouillon, elle peut être supprimée. Une facture émise ne se supprime pas : elle se corrige par un **avoir** ;
- **Bons de livraison** : générez le bon de livraison et l'attestation de bonne fin d'exécution, puis envoyez-les en signature au client ;
- **Commissions projets** : les anciennes commissions d'apporteurs sur les projets, qui restent à payer. Depuis la V3, un apporteur ne touche plus rien sur un projet.

Préparez aussi le document d'**avenant** demandé par un chef de projet, et suivez sa signature par le client.

## Caisse

Vous avez dans la Caisse les mêmes droits que le caissier (voir le [guide Caissier](./caissier)), et en plus :

- vous créez, renommez et désactivez les caisses ;
- vous **validez ou refusez les dépenses** (sauf vos propres demandes, à moins d'être le seul administrateur), les **transferts entre caisses** et les **clôtures journalières** ;
- vous pouvez suspendre, reprendre ou annuler un **ordre de paiement**, avec un motif ;
- vous arrêtez les récurrences d'une proposition, avec un motif ;
- vous fixez le **prix sur devis** d'une offre (GED, modules ERA) depuis **Prix sur devis**.

Celui qui valide une opération ne la paie pas : Naia l'empêche.

## Commercial

Vous voyez et travaillez toutes les **Pistes**, attribuez-les avec un motif, gérez les **Codes** (activation, suspension, réactivation, chaque fois avec un motif), tenez la **Grille de prix** (offres et prix publics) et suivez les **Vidéos des partenaires**, les **Candidatures**, les **Contrats commerciaux** et les **Commissions ventes**. Les **Remises à valider** se lisent, mais ce sont les responsables commerciaux qui décident.

## Revendeurs agréés

Vous tenez **Réseau > Revendeurs** et **Administration > Barèmes revendeurs** comme la Direction (voir [le guide de la Direction](./direction.md#revendeurs-agréés)), dont le **catalogue des licences** et les remises (le prix revendeur est calculé, jamais saisi) : création d'un revendeur (hors Togo), autorisation d'une marque, envoi du contrat RV-02, agrément. Vous validez aussi la **formation technique** du revendeur sur sa fiche. Un bon de commande porte des **lignes de licences** (pôle complet ou licences à l'unité) soumises aux règles de commande ; **Ajouter des licences** sur une installation commande des licences sans nouvelle clé, et le **code partenaire** saisi par le revendeur donne 15 % au partenaire à l'encaissement (voir [le guide de la Direction](./direction.md#revendeurs-agréés)). La **dérogation** au type de licence scolaire reste à la Direction. Vous activez aussi les **commandes d'activation payées** (fiche du revendeur, **Activer et créer la clé**), suivez le registre **Commercial > Installations** et recevez les alertes d'activation en retard et de clé sur deux serveurs. Vous enregistrez aussi les **exclusivités** (avenant RV-03) sur la fiche du revendeur et suivez l'échéancier de maintenance ; **lever** une exclusivité ou **passer en standard** une marque blanche sous son minimum reste à la Direction. À la création d'un commercial ou d'un apporteur, choisissez ses **pôles visés** : la création est refusée si un revendeur exclusif couvre ce pays, cette marque et ces pôles. Le rôle « Revendeur agréé » ne se donne pas depuis **Utilisateurs** : il n'existe que par la création d'un revendeur.

**Registre des installations et paramètres d'accès.** Le registre **Réseau > Revendeurs > Installations** liste **toutes** les installations ERA, quel que soit le vendeur (edPage, réseau ou revendeur), avec le vendeur, l'hébergement, le domaine, la dernière vérification et le statut (filtre par statut). Une vente directe d'ERA activée y crée l'installation du client. Vous pouvez **Renseigner le serveur** (mode d'hébergement, domaine, paramètres d'accès) : les paramètres sont chiffrés et vous **ne pouvez pas les relire**, car seules la Direction et l'équipe Support et Opérations les lisent, avec une ligne au journal à chaque lecture. Le service annexe s'appelle **préparation du serveur de l'établissement**.

**Clés de licence signées.** Sur la fiche d'une installation (**Réseau > Revendeurs > Installations**), seul l'administrateur voit la clé de licence. Quand l'équipe ERA vous donne le **domaine** et l'**empreinte** de son serveur, utilisez **Enregistrer le serveur** : Naia émet la clé signée, vous la copiez (bouton **Copier la clé**, relisible plus tard) et la remettez à l'équipe ERA. Cela vaut pour une vente directe comme pour un revendeur qui n'a pas encore d'empreinte. Si le serveur ou l'adresse change, **Changer de serveur** (motif obligatoire) émet une nouvelle clé et révoque les anciennes. Chaque jour ERA vérifie sa clé auprès de Naia : sans vérification depuis 3 jours, vous et le revendeur recevez l'alerte « Clé non vérifiée » ; à 7 jours, l'installation passe en **Lecture seule**, puis revient à **Active** à la vérification suivante. Ces alertes ne partent qu'une fois **Vérification quotidienne exigée** passée à « Oui » (Administration > Paramètres > Licences, à faire quand ERA confirme que l'appel quotidien est en service).

**Marque blanche et support N2.** Vous tenez le suivi de la marque blanche sur la fiche du revendeur (éléments de marque reçus, version fabriquée et signée, recette ; voir [le guide de la Direction](./direction.md#revendeurs-agréés)) et vous assurez le **support N2** : **Commercial > Support des revendeurs**. Ouvrez un ticket, **Prendre en charge**, répondez, puis choisissez le statut après envoi. Une **note interne** reste entre vous. Pour un établissement en marque blanche, la réponse est transmise telle quelle par le revendeur : n'y nommez ni edPage, ni Naia, ni une marque (Naia refuse l'envoi), et ne contactez jamais l'établissement.

## Soumissions des pôles

La page **Soumissions des pôles** rassemble ce que les contributeurs externes envoient et qui attend votre intervention :

- **Demandes de projet** (pôle Commercial) : choisissez le client (existant, ou à créer s'il est nouveau), désignez le chef de projet, ajustez le nom si besoin, puis cliquez sur **Créer le projet**. Le projet est créé avec sa référence et le chef de projet est notifié.
- **Besoins de développement à trier** (pôles Support et Commercial) : un besoin envoyé sans projet connu attend ici que vous choisissiez le projet. **Créer la tâche** l'ajoute au projet, avec un badge qui indique son origine.
- **Écarter** retire une soumission invalide ; le journal d'audit en garde la trace.

## Hébergements SEDVER

**Plateformes > SEDVER** (administrateur et Direction) liste les hébergements des clients de SEDVER, par échéance : client, domaine, échéance, montant annuel, **source et date de réception** (WHMCS, reprise ou saisie à la main) et état (actif, suspendu, terminé). Filtrez par état ou par source, ou cherchez un domaine ou un client.

- **Fiche d'un hébergement** : domaine, serveur, certificat SSL, sauvegardes, infrastructure physique, dernière facture, et l'origine de l'information. L'historique dessous garde les réceptions et les corrections, avec la valeur avant et après.
- **Corriger** une donnée reçue : la correction est enregistrée au journal (qui, quand, avant, après). La source et la date de réception restent celles du dernier message reçu.
- **Saisir un hébergement** : pour un hébergement que SEDVER n'a pas envoyé (source « Saisie à la main »). Un client ne peut pas avoir deux fois le même domaine ; une ligne peut porter plusieurs domaines, tels que le client est facturé.
- La **fiche du client** (Administration > Organisations) liste ses hébergements et leur échéance. Un client qui a des hébergements ne peut pas être supprimé.
- Les hébergements nouveaux n'arrivent pas encore tout seuls : WHMCS n'envoie ni domaine ni échéance, il faut un flux côté SEDVER (voir l'API). D'ici là, saisissez-les à la main. Le cycle de renouvellement part de l'échéance : voir **Renouvellements SEDVER** ci-dessous.

## Renouvellements SEDVER

**Plateformes > SEDVER > Renouvellements** (lecture pour l'administrateur et la Direction) montre, par échéance, chaque renouvellement : l'hébergement, qui est facturé, l'état (facture à valider, facture envoyée, payé, coupé), la facture et son PDF, et les huit étapes des messages, faites (avec leur date) ou à venir. Chaque jour à 8 h, Naia crée le renouvellement trois mois avant l'échéance, prépare la facture et prévient la Direction ; **elle ne part au client qu'après la validation de la Direction**.

- **Réglages et textes** : **Plateformes > SEDVER > Messages** (modifiés par la Direction seule, lus par vous) donne les textes des messages et le compte responsable des projets « Hébergement SEDVER ». Tant que ce compte n'est pas désigné, aucune facture n'est préparée et la Direction est prévenue.
- **Coupure** : le jour de l'échéance, une facture impayée passe le renouvellement et l'hébergement à « Coupé » et **vous êtes notifié** (ainsi que l'adresse de l'équipe SEDVER, si elle est réglée) : la coupure technique reste à faire à la main dans SEDVER. Au paiement, l'hébergement redevient actif et vous êtes prévenu de rétablir le service.
- Un établissement d'un revendeur est facturé et relancé **via le revendeur seul** ; en marque blanche, les messages sont neutres.
- Ces factures n'ont **pas** les relances génériques des impayés : seules les relances du renouvellement partent.

## Importer des clients

**Direction > Importer des clients** reprend ce qui précède Naia, en cinq étapes : les **clients**, puis les **projets**, les **factures**, les **renouvellements SEDVER** et les **documents**, chacune depuis son fichier CSV (point-virgule, UTF-8, 2 Mo au plus). Une étape reste fermée tant que la précédente n'a pas été importée (les renouvellements ne demandent que les clients).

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

## Déposer et classer un document

Menu **Documents** : **Déposer**, puis **À classer**. Le principe : _Naia propose, une personne valide, puis Naia range._ Rien n'est rangé sans validation, et le fichier d'origine n'est jamais modifié.

1. **Déposer.** Glissez un fichier ou un lot (50 au plus, 25 Mo chacun ; PDF, Word, Excel, PowerPoint, OpenDocument, PNG, JPG). Un fichier déjà reçu (même contenu) est refusé comme doublon, avec un renvoi vers l'existant.
2. **Lire la proposition.** Dans **À classer**, ouvrez le document : l'aperçu (PDF, images), ce que Naia y a lu (référence du modèle, numéro de projet, numéro d'émission, version, date) et sa proposition : série, numéro d'émission, client, projet, dossier, confidentialité. Le numéro proposé est le prochain numéro libre ; il n'est pris qu'à la validation.
3. **Corriger si besoin.** Changez la série, le projet, le client, le dossier ou la confidentialité. Toute correction est enregistrée au journal (qui, quand, avant, après).
4. **Valider** (un clic si la proposition convient) ou **Rejeter** (avec un motif). Le document est rangé chez le client et le projet ; le fichier d'origine reste tel quel.
5. **Diffuser au client.** Un document de niveau **client** ou **public** n'apparaît dans l'espace du client qu'une fois diffusé par la Direction ou l'administrateur : le client reçoit un e-mail avec un lien vers Naia, jamais le fichier en pièce jointe.

Cas particuliers : sans référence, Naia propose une série d'après le nom et le texte (confiance basse) ; une **nouvelle version** (même référence, même projet) remplace la précédente, qui reste en historique ; une version **plus ancienne** est signalée par une alerte, et ne se valide qu'après confirmation explicite (tracée) ; un document sans projet est rangé sur le client seul.

Niveaux : **public** et **client** (visibles du client une fois diffusés), **interne** (le personnel edPage, selon ses droits sur le projet), **restreint** (administrateur, Direction et déposant : pièces d'identité, statuts, commissions, codes). Un document interne n'est jamais diffusé au client.

Avertissements : à la lecture, Naia signale (sans jamais bloquer) un document de la série **COM** qui contient « edPage group », le RCCM ou le NIF, et un document **interne** ou **restreint** qui ne porte pas la mention « Confidentiel ». L'encadré orange s'affiche en haut de la fiche, avant la validation : corrigez le document, ou validez si l'avertissement est sans objet. Rien n'est contrôlé dans une image.

Documents d'avant 2026 : Naia lit la date du document (vous pouvez la corriger dans le champ **Date du document**). Avant 2026, le document reçoit à la validation un numéro **ANT-AAAA-NNN** (un compteur par année, ex. ANT-2024-001) à la place d'un numéro d'émission ; le numéro qu'il portait est gardé (dans la référence si elle est vide, sinon au journal).

### Documents hors Naia

Menu **Documents > Hors Naia** : les fiches de référence des documents que Naia ne stocke pas (guides, formations, références, communication, concours, séances, événements). Une fiche donne le **code** (ex. edPage-ADC-SE-12), le **titre**, la **version**, la **série** (COM, CO, SE, EV, CI, AA, PI, JUR, INT, REF), l'**emplacement** du document et sa **confidentialité** ; elle ne contient aucun fichier. Cherchez par code ou titre, créez une fiche (le code doit être unique et de la série choisie) ou ouvrez-en une pour la modifier : en bas de la fiche, l'**historique** montre qui a changé quoi, et quand.

Vous voyez et validez tous les documents reçus, et vous pouvez diffuser au client comme la Direction.

## Blocage pour impayé et sécurité

- Quand le pôle Facturation signale un paiement **en retard**, vous êtes alerté, comme la Direction. Depuis la fiche du projet, décidez de **Bloquer le projet** ou de **Ne pas bloquer**. Quand le paiement est revenu à jour, **débloquez le projet**.
- Le blocage est un verrou « doux » : les tâches déjà démarrées se terminent, mais personne ne peut démarrer une nouvelle tâche ni valider un jalon. Tout le reste reste possible, y compris payer. Seul le projet concerné est bloqué.
- Le **Journal d'audit** (section Direction du menu) retrace les actions faites sur la plateforme.

## Support de premier niveau

Les demandes des utilisateurs arrivent au support (<support@edpage.net> et formulaire Naia), traité par l'[équipe support](./equipe-support). Vous intervenez quand la résolution relève de vous : accès, compte suspendu à tort, correction de facture, déblocage d'un projet.
