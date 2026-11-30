# PRD — CRM modèle (l'atelier de construction de Camille)

**Date :** 2026-11-30 · **Source :** `BRIEF.md` (validé par Camille) · **Rédigé par :** agent `product-manager`
(étape 3 de la skill `nouveau-projet`) · **État :** à valider par Camille

Légende de chaque fonction :
- **Origine** : **VSW** = déjà en service dans le CRM de Vie Solution Web ; **Kit TS** = brique de `kits/crm/ts/`
  (code sans écran) ; **Neuf** = rien n'existe, à construire.
- **Ch.** = chantier du BRIEF (§ 7) : 0 documents · 1 dépôt modèle · 2 comptes et rôles · 3 commande « nouveau
  client » et mise à jour des copies · 4 copie de la première cliente · 5 portail client.
- **Priorité** : **Doit** (sans elle, le modèle ne sert pas) · **Devrait** (important, peut attendre une copie) ·
  **Pourrait** (si le temps et les jetons le permettent).

---

## 1. Problème et contexte

Chaque CRM client se refait presque à la main. Le CRM de Vie Solution Web (VSW) est le meilleur de Camille et sert
déjà de gabarit (marque dans un fichier, modules allumés ou éteints dans un autre, mode d'emploi pour créer une
copie). Mais il reste propre à VSW :
- 185 lignes écrivent encore la marque en dur (admin, site public) ;
- les textes, le contenu et l'habillage sont ceux de VSW ;
- sa base est partagée avec CSF ;
- l'admin s'ouvre avec **un seul code partagé** (plus une double vérification commune).

Le kit CRM TypeScript a, lui, les comptes d'équipe, les rôles et la Loi 25 côté admin, mais aucun écran. La première
cliente attend sa copie.

**Le projet :** sortir du CRM de VSW un **modèle neutre**, y brancher les comptes personnels du kit, ajouter une
commande « nouveau client » qui fabrique une copie par questions, un portail pour les clients des clients, et un
moyen de faire descendre les corrections du modèle vers les copies.

## 2. Publics

| Qui | Besoin | Moment d'usage |
|---|---|---|
| **Camille** (avec Claude) | Démarrer le CRM d'un nouveau client sans recommencer ; garder toutes les copies à jour | Une journée par nouveau client ; une PR de mise à jour de temps en temps |
| **Le client de Camille** (propriétaire d'une petite entreprise : comptable, garage, coiffure, ménage…) | Suivre ses demandes, ses tâches, ses rendez-vous, ses factures ; donner un compte à son équipe | Chaque jour, au bureau ou au téléphone |
| **Son équipe** (`gestionnaire`, `employe`) | Voir et faire seulement ce que son rôle permet | Chaque jour |
| **Les clients du client** (portail) | Voir leurs factures, soumissions, rendez-vous (et plus tard leurs documents) sans écrire au bureau | Quelques fois par mois |

## 3. Objectifs et mesures de succès

Repris du BRIEF (§ 3), rendus vérifiables :

| # | Objectif | Mesure |
|---|---|---|
| O1 | Dépôt modèle privé sorti de VSW | Inventaire de la marque = **0 ligne** ; règle `check-rules` « aucune mention de VSW » active ; `npm run verify` vert ; base neuve installée de zéro sans erreur |
| O2 | Comptes personnels | 0 code partagé en ligne ; chaque membre a son compte, son rôle et sa double vérification ; journal « qui a fait quoi » et journal d'accès Loi 25 remplis |
| O3 | Modules allumables | Chaque module éteint : pages, routes, menu, onglets, passage horaire et outils du connecteur disparaissent (test) |
| O4 | Commande « nouveau client » | Une copie créée de bout en bout par questions ; **aucune** création de compte ni de frais sans le « oui » de Camille |
| O5 | Copie de la première cliente en ligne | 2 comptes personnels (la première cliente et Camille), agent `securite` OK, un courriel d'essai reçu |
| O6 | Coût d'une copie suivante | **≤ ≈ 300 k jetons** et **≤ 1 journée** de travail de Camille |
| O7 | Corrections qui descendent | Une correction faite dans le modèle arrive dans une copie par une PR, sans écraser la marque ni les textes du client |

---

## 4. Fonctionnalités

### 4.1 Le dépôt modèle (chantier 1)

| ID | Fonction | Origine | Ch. | Priorité |
|---|---|---|---|---|
| M1 | Dépôt modèle privé, copie (pas « fork » public) du CRM de VSW | VSW | 1 | Doit |
| M2 | Marque à zéro : tout ce qui nomme l'entreprise vient de `src/config/marque.ts` (lot 3 admin et connecteur, lot 5 contenu, lot 6 habillage du gabarit) | VSW (lots 1, 2, 4, 7) + Neuf (lots 3, 5, 6) | 1 | Doit |
| M3 | Textes neutres : « Texte à recevoir » partout où VSW avait son propre texte (courriels, relances, scripts, pages, services) | Neuf | 1 | Doit |
| M4 | Base neuve installée de zéro, migrations numérotées en un seul endroit | VSW (24 fichiers SQL, ordre vérifié) + Kit TS (`0101-0112`) | 1 | Doit |
| M5 | Habillage par jetons (couleurs, polices, logo) : un thème par copie | Neuf (lot 6) | 1 | Doit |
| M6 | Restes « module éteint » fermés (liens `/avis` dans les courriels, onglet éteint ouvert directement, données lues par `/api/admin/data`…) | VSW (liste connue) | 1 | Doit |
| M7 | Phrases genrées réécrites selon la personne qui signe (« il » / « elle ») | VSW (reste du lot 2) | 1 | Devrait |
| M8 | Version du modèle notée dans chaque copie (fichier lisible) | Neuf | 1 | Doit |

**Critères d'acceptation — M1 à M6, M8**
- [ ] `node scripts/inventaire-marque.mjs` rend **0 ligne** dans le modèle ; la règle `check-rules` échoue si
      « Vie Solution Web », le prénom de Camille ou une coordonnée de VSW réapparaît dans un texte visible.
- [ ] Aucun texte, prix, témoignage ou promesse de VSW dans le modèle : une recherche des phrases figées par les tests
      `tests/marque*.test.mjs` de VSW ne trouve rien ; les emplacements affichent « Texte à recevoir ».
- [ ] Étant donné un projet Supabase vide, quand on installe les migrations dans l'ordre écrit, alors aucune erreur, et
      `get_advisors` (sécurité) ne signale aucune table sans règle d'accès.
- [ ] Les semences (`INSERT`) de gabarits de courriels, jalons et catalogue ne contiennent aucun texte de VSW.
- [ ] Changer `MODULES` (un booléen) éteint pages, routes d'API, menu, onglet, passage horaire et outils du
      connecteur du module ; un test le prouve pour chaque module ; un onglet éteint ouvert par adresse directe
      affiche « Ce module n'est pas activé », jamais une page vide.
- [ ] Changer les jetons du thème change couleurs et logo partout sans toucher un composant ; le contraste texte/fond
      reste ≥ 4,5:1 (règle `check-rules`, leçon 17).
- [ ] Le fichier de version du modèle existe dans le modèle et est recopié dans chaque copie.
- [ ] `npm run verify` vert ; aucun test existant affaibli pour passer.

### 4.2 Socle CRM (chantier 1, repris de VSW)

| ID | Fonction | Origine | Ch. | Priorité |
|---|---|---|---|---|
| S1 | **Contacts et fiches** : liste des demandes, fiche unique (coordonnées, étape, étiquettes, responsable, notes, ligne du temps), archivage (masqué, jamais effacé), formulaires du site qui créent la fiche sans doublon | VSW | 1 | Doit |
| S2 | **Étapes de vente** (pipeline) : colonnes réglables, changement d'étape journalisé, raison « perdu » | VSW | 1 | Doit |
| S3 | **Tâches** : échéance, responsable, faite, en retard ; tâche « Rappeler » créée à chaque nouvelle demande | VSW | 1 | Doit |
| S4 | **« Aujourd'hui »** : page d'accueil de l'admin (à faire aujourd'hui, en retard, à rappeler, rendez-vous du jour, 5 prochaines actions) | VSW | 1 | Doit |
| S5 | **Courriels et relances** : accusé de réception, brouillon de première réponse à approuver, relances J2/J5, « À relancer » J7, « Reprendre contact » 30 jours ; marche/arrêt et délai de chaque règle ; tout s'arrête dès un contact humain noté | VSW | 1 | Doit |
| S6 | **Désabonnement LCAP** : pied avec adresse postale et lien de désabonnement en un clic ; sans adresse postale, aucun courriel ne part | VSW + Kit TS (lot 1) | 1 | Doit |
| S7 | **Boîte de réception** : courriels reçus rattachés à la fiche, brouillons à approuver | VSW | 1 | Devrait |
| S8 | **Connecteur Claude** (outils de lecture, aperçu puis « confirme » ; aucun envoi) | VSW | 1 | Devrait |
| S9 | **IA** (« Rédiger avec l'IA », moteur IA horaire, agent de suivi) : éteinte par défaut, clé et plafond mensuel par client | VSW | 1 | Devrait |
| S10 | Anglais en module (pages `/en`, admin en français) | VSW | 1 | Pourrait |
| S11 | Modules VSW hors du premier modèle (avis, blogue, événements, clavardage) gardés **éteints** | VSW | 1 | Pourrait |

**Critères d'acceptation — S1 à S6**
- [ ] Étant donné un formulaire du site rempli deux fois avec le même courriel, alors **une** fiche existe, avec deux
      entrées dans sa ligne du temps, et une tâche « Rappeler » (dans l'heure, ou 9 h le lendemain ouvrable).
- [ ] Une fiche archivée disparaît de toutes les listes, de « Aujourd'hui » et du poste d'appel, et réapparaît si la
      personne écrit de nouveau.
- [ ] Un changement d'étape est écrit dans la ligne du temps avec son auteur (le **membre**, plus « l'admin »).
- [ ] « Aujourd'hui » vide affiche un message d'accueil et un lien « Ajouter un contact », jamais un écran blanc.
- [ ] Étant donné une règle de relance allumée, quand un contact humain est noté (« Appel fait », « Courriel envoyé »,
      « RDV pris »), alors aucune relance automatique ne part ensuite pour cette fiche.
- [ ] Aucun courriel ne part si l'adresse postale est vide : l'écran le dit (« Ajoutez l'adresse postale dans
      Réglages › Entreprise ») ; chaque courriel porte le lien de désabonnement et l'en-tête `List-Unsubscribe`.
- [ ] Un désabonnement s'applique à toutes les fiches de la même adresse ; une personne effacée (Loi 25) n'est
      jamais recontactée (empreinte gardée).
- [ ] Aucun texte de courriel automatique n'est actif tant que le client ne l'a pas approuvé (règle éteinte par
      défaut dans le modèle ; « Texte à recevoir » refusé à l'envoi).

### 4.3 Rendez-vous Google (chantier 1)

| ID | Fonction | Origine | Ch. | Priorité |
|---|---|---|---|---|
| R1 | Page publique `/rdv` : créneaux libres dans le fuseau du client (changements d'heure), réservation, accusé | VSW | 1 | Doit (si module allumé) |
| R2 | Connexion de l'agenda Google du client (OAuth à lui, jamais celui de VSW) ; événement Google Agenda + Meet ; rattrapage si l'agenda a échoué | VSW | 1 | Doit (si module allumé) |
| R3 | Écran « Rendez-vous » de l'admin (jour, semaine, lien vers la fiche) | VSW | 1 | Doit (si module allumé) |
| R4 | Rendez-vous visibles par le client dans son portail | Neuf | 5 | Devrait |

> Note : `modules.ts` de VSW n'a pas encore d'interrupteur « rendez-vous » : à ajouter (voir « À trancher », Q9).

**Critères d'acceptation — R1 à R3**
- [ ] Étant donné l'agenda non connecté, alors `/rdv` dit « Prise de rendez-vous bientôt disponible » et propose le
      formulaire de contact ; l'admin affiche « Connecter Google Agenda ».
- [ ] Un créneau déjà pris dans Google n'est jamais offert ; un rendez-vous pris le jour du changement d'heure tombe
      à la bonne heure (test).
- [ ] Si Google refuse la création de l'événement, le rendez-vous est gardé, marqué « à synchroniser », et repris au
      passage horaire suivant.
- [ ] Le module éteint : `/rdv` en 404, onglet et passage « rendez-vous » absents.

### 4.4 Factures et soumissions (chantier 1)

| ID | Fonction | Origine | Ch. | Priorité |
|---|---|---|---|---|
| F1 | « Mon entreprise » (émetteur) : nom, NEQ, adresse, inscription TPS/TVQ et numéros, consignes de paiement | VSW | 1 | Doit (si module allumé) |
| F2 | Comptes à facturer, abonnements, factures (brouillon → émise), numérotation par client du modèle, PDF, paiement noté à la main, notes de crédit, export CSV | VSW | 1 | Doit (si module allumé) |
| F3 | Taxes : TPS et TVQ calculées seulement si l'émetteur est inscrit ; sinon mention « petit fournisseur » | VSW | 1 | Doit (si module allumé) |
| F4 | Facturation automatique du 1er du mois et rappels d'impayés (client par client, décochés par défaut) | VSW | 1 | Devrait |
| F5 | Soumissions : catalogue, page publique `/soumission/<jeton>`, acceptation en ligne, facture d'acompte créée à l'acceptation | VSW | 1 | Doit (si module allumé) |
| F6 | Factures et soumissions visibles dans le portail client | Neuf | 5 | Doit (chantier 5) |

**Critères d'acceptation — F1 à F3, F5**
- [ ] Aucune facture ne part sans approbation humaine, sauf pour un client coché « envoi automatique ».
- [ ] Émetteur non inscrit : TPS = TVQ = 0 et la mention « petit fournisseur » est sur le PDF ; inscrit : numéros de
      TPS et TVQ au bon format exigés avant d'émettre.
- [ ] Aucun prix n'est semé dans le catalogue du modèle (catalogue vide, « [à confirmer] » par le client).
- [ ] Le logo et l'en-tête du PDF viennent de la marque de la copie (plus de logo VSW dans `src/lib/facturation/`).
- [ ] Une soumission acceptée crée une seule facture d'acompte, même si la personne clique deux fois.
- [ ] Le module « soumissions » ne peut pas être allumé sans « facturation » (règle existante gardée).

### 4.5 Poste d'appel et prospection (chantier 1)

| ID | Fonction | Origine | Ch. | Priorité |
|---|---|---|---|---|
| P1 | File du jour (en retard, du jour, à venir), 5 résultats d'appel écrits en une fois, tâche de suivi au prochain jour ouvrable, bilan du jour | VSW (réglé par le Kit TS 1.6.0) | 1 | Doit (si module allumé) |
| P2 | Scripts d'appel **vides** (« Script à recevoir »), affichés seulement après relecture par le client | Kit TS | 1 | Doit (si module allumé) |
| P3 | Brouillon de courriel après l'appel : seulement si la personne a parlé **et** accepté de vive voix (accord noté sur la fiche) ; rien n'est envoyé seul | VSW + Kit TS | 1 | Devrait |
| P4 | Poste de prospection : séance du jour, gabarits J1-J12 (vides dans le modèle), métiers et région réglables | VSW | 1 | Devrait |
| P5 | Tâche du matin qui ajoute des prospects par le connecteur de la copie | VSW | 4 | Pourrait |
| P6 | Un `employe` ne voit que les fiches dont il est responsable | Kit TS (`AccesAppels`) | 2 | Doit |

**Critères d'acceptation — P1, P2, P6**
- [ ] Le résultat d'un appel montre d'abord un aperçu (rien n'est écrit), puis s'écrit en une seule transaction ; une
      étape protégée (ex. « client ») ne recule jamais.
- [ ] Un script non relu ne s'affiche pas ; le modèle n'en contient aucun.
- [ ] Étant donné un `employe`, la file ne contient que ses fiches ; une fiche d'un autre membre demandée par son
      identifiant répond « introuvable ».
- [ ] Fiche archivée : absente de la file ; aperçu et confirmation répondent « introuvable ».

### 4.6 Comptes personnels, rôles, double vérification, journaux (chantier 2)

| ID | Fonction | Origine | Ch. | Priorité |
|---|---|---|---|---|
| A1 | Connexion par compte personnel (courriel + mot de passe, Supabase Auth) ; **fin du code partagé** en ligne | Kit TS (L2, L3) | 2 | Doit |
| A2 | Rôles `admin` > `gestionnaire` > `employe`, matrice par route, refus par défaut | Kit TS (L1) | 2 | Doit |
| A3 | Double vérification (application d'authentification) obligatoire pour tous les membres | Kit TS (L4) | 2 | Doit |
| A4 | « Se souvenir de cet appareil 30 jours » ; liste des appareils de confiance, « Oublier » | Kit TS (L5) | 2 | Doit |
| A5 | 10 codes de secours (montrés une seule fois), page du code de secours **avec** le verrou | Kit TS (L6, L7) | 2 | Doit |
| A6 | Verrou de compte (10 mots de passe faux / h → 1 h ; 5 codes faux / 15 min → 15 min) | Kit TS (L7) | 2 | Doit |
| A7 | Invitation d'un membre (l'ajout crée le compte et envoie le lien ; inscriptions libres fermées) | Neuf (fiche du kit JS) | 2 | Doit |
| A8 | Journal « qui a fait quoi » (catalogue fermé d'actions) | Kit TS (L8) | 2 | Doit |
| A9 | Journal d'accès Loi 25 (qui a ouvert quelle fiche, quand) | Kit TS (L9) | 2 | Doit |
| A10 | Retirer un membre, changer son rôle ; changer l'adresse d'un membre | Kit TS (règle d) + Neuf (écran) | 2 | Doit |
| A11 | Route de santé (tick, variables, MFA, base) réservée au rang `admin` | Kit TS (L12) | 2 | Devrait |
| A12 | Le CRM de VSW passe lui aussi aux comptes personnels | VSW (PR remontée) | après 4 | Devrait (Q3) |

**Critères d'acceptation — A1 à A10**
- [ ] En ligne, aucun code d'accès commun n'est accepté (`ADMIN_TOKEN_MODE_LOCAL` jamais posé sur Vercel ; test).
- [ ] Une adresse absente de l'équipe est déconnectée et voit « Ce compte n'a pas accès à cet espace ».
- [ ] Étant donné un membre sans double vérification, quand il se connecte, alors il voit **seulement** l'écran
      d'inscription (code QR) ; aucune donnée n'est servie avant (`/me` répond, toutes les autres routes refusent).
- [ ] « Se souvenir 30 jours » ne remplace jamais l'inscription : un membre qui retire sa dernière application perd
      la confiance de tous ses appareils (serveur et base).
- [ ] Les 10 codes de secours s'affichent une seule fois ; un code utilisé ne marche plus ; un code accepté ouvre une
      session d'une heure qui oblige à réinscrire une application.
- [ ] Après 5 codes faux en 15 min, le compte est verrouillé 15 min ; le message ne dit pas si le courriel existe.
- [ ] Un `employe` qui ouvre Réglages, Équipe, Vie privée ou Facturation reçoit **un seul** message « Votre rôle ne
      permet pas cette action » (pas deux, leçon 14).
- [ ] Inviter un membre crée son compte et envoie le lien ; une invitation non acceptée expire après 7 jours (Q15)
      et peut être renvoyée.
- [ ] « Mon compte » (sécurité, codes de secours, appareils de confiance, clé du connecteur) est hors de Réglages et
      ouvert à **tous** les rôles, `employe` compris ; chacun n'y voit que son propre compte.
- [ ] Chaque action d'écriture (fiche, étape, tâche, facture, réglage, membre, effacement) laisse une ligne dans le
      journal avec l'auteur ; une action absente du catalogue fait échouer un test.
- [ ] Chaque ouverture de fiche laisse une ligne dans le journal d'accès Loi 25 ; purge périodique active.
- [ ] Le dernier `admin` ne peut pas être retiré ni rétrogradé.

### 4.7 Portail client (chantier 5, neuf)

Recommandation (Q2) : **après** la mise en ligne de la copie de la première cliente. Première version = factures, soumissions et rendez-vous,
**en lecture** ; documents dans une deuxième étape, car le dépôt de fichiers ouvre le stockage au public (règles
d'accès du stockage non vérifiées à ce jour).

| ID | Fonction | Origine | Ch. | Priorité |
|---|---|---|---|---|
| C1 | Invitation d'un client au portail depuis sa fiche (jamais d'inscription libre) | Neuf (fiche « comptes créés par l'équipe ») | 5 | Doit |
| C2 | Connexion du client + double vérification obligatoire + appareil de confiance 30 jours | Kit JS (`SpaceMfaGate`, espaces par rôle) traduit en TS | 5 | Doit |
| C3 | Le client voit **ses** factures (PDF, solde) et **ses** soumissions (accepter en ligne) | Neuf, sur données VSW | 5 | Doit |
| C4 | Le client voit **ses** rendez-vous (à venir, passés) | Neuf | 5 | Devrait |
| C5 | Documents : le client dépose et télécharge des fichiers (ex. pièces pour la tenue de livres) | Neuf | 5+ | Pourrait (Q2) |
| C6 | Le client modifie ses coordonnées et demande l'accès ou l'effacement de ses données (Loi 25) | Neuf | 5 | Devrait |
| C7 | Module « portail » éteint par défaut | Neuf | 5 | Doit |

**Critères d'acceptation — C1 à C3, C7**
- [ ] Chaque table lue par le navigateur porte la politique **restrictive** de double vérification ; un test parcourt
      le code et échoue si une table lue n'est pas couverte (leçon 6).
- [ ] Étant donné deux clients A et B, quand A demande une facture de B (par son identifiant), alors la base répond
      « rien » ; ce test existe pour **chaque** table du portail.
- [ ] Une adresse de l'équipe ne peut jamais recevoir un compte client.
- [ ] Le lien d'invitation est à usage unique ; s'il ne part pas, il s'affiche une seule fois à la personne qui
      invite ; aucun mot de passe n'est jamais envoyé.
- [ ] Le client ne voit ni notes internes, ni étape de vente, ni tâches, ni étiquettes.
- [ ] Module éteint : `/espace` en 404, bouton « Inviter au portail » absent de la fiche.
- [ ] Revue de l'agent `securite` et `get_advisors` sans alerte avant d'allumer le portail chez un client.

### 4.8 Réglages et vie privée (chantiers 1 et 2)

| ID | Fonction | Origine | Ch. | Priorité |
|---|---|---|---|---|
| G1 | Réglages › Entreprise : coordonnées, adresse postale, adresse d'alerte | VSW | 1 | Doit |
| G2 | Réglages › Marque : aperçu du nom, du logo et des couleurs (lecture ; la marque se change dans la configuration) | Neuf | 1 | Pourrait |
| G3 | Réglages › Modules : liste des modules allumés (lecture ; l'interrupteur est dans `modules.ts`) | Neuf | 1 | Devrait |
| G4 | Réglages › Équipe : membres, rôles, invitations | Neuf (écran) sur Kit TS | 2 | Doit |
| G5 | Réglages › Vie privée : accès et effacement d'une personne, conservation limitée (`RETENTION_MONTHS`), journaux | VSW (effacement, conservation) + Kit TS (L9, L10) | 2 | Doit |
| G6 | Mon compte (hors Réglages, **tous les rôles**) : application, appareils de confiance, codes de secours, clé du connecteur | Kit (écrans JS) traduit en TS | 2 | Doit |
| G7 | Export hebdomadaire de la base (copies sur base gratuite, sans sauvegarde automatique) | Neuf | 4 | Doit (base gratuite) |

**Critères d'acceptation — G1, G4 à G7**
- [ ] L'effacement montre d'abord tout ce qui sera effacé (fiches, activité, courriels, rendez-vous, factures
      **non** effacées si la loi oblige à les garder `[à confirmer : durée de conservation fiscale]`), exige le mot
      « effacer » tapé, garde l'empreinte du courriel **avant** d'effacer, et laisse une ligne au journal.
- [ ] Les adresses de l'équipe ne sont jamais effacées par erreur.
- [ ] La conservation limitée refuse de démarrer si `RETENTION_MONTHS` est absent.
- [ ] Seul le rang `admin` voit Équipe, Vie privée et les journaux.
- [ ] L'export hebdomadaire arrive à un endroit choisi par Camille `[à confirmer]`, sans être envoyé par courriel ;
      un échec apparaît dans « Aujourd'hui » de l'`admin`.

### 4.9 Commande « nouveau client » (chantier 3, neuf)

| ID | Fonction | Origine | Ch. | Priorité |
|---|---|---|---|---|
| N1 | Skill `nouveau-client` + script : pose les questions (nom, signataire et accords, domaine, courriel, téléphone, adresse postale, métier, modules, couleurs, logo) | Neuf | 3 | Doit |
| N2 | Crée le dépôt privé depuis le modèle, remplit `marque.ts`, `modules.ts`, thème, fichier de version | Neuf | 3 | Doit |
| N3 | Prépare la base (projet Supabase neuf, migrations, `get_advisors`), l'hébergement (projet Vercel, variables **neuves**), le courriel (domaine Resend) — **chaque création attend le « oui » de Camille** | Neuf (d'après `CREER-UNE-COPIE.md`) | 3 | Doit |
| N4 | Génère les secrets neufs de la copie, sans jamais les afficher ni les écrire dans le dépôt | Neuf | 3 | Doit |
| N5 | Liste de contrôle finale (inventaire de marque, `verify`, courriel d'essai, `securite`) et liste des « Texte à recevoir » à demander au client | Neuf | 3 | Doit |
| N6 | Crée la fiche du nouveau client dans le CRM de VSW (avec accord) | VSW (connecteur) | 3 | Pourrait |

**Critères d'acceptation — N1 à N5**
- [ ] Une réponse manquante devient « [à confirmer] » ; la commande ne devine jamais une coordonnée, un prix ou un
      texte.
- [ ] Avant chaque création de compte, projet ou abonnement payant, la commande affiche **quoi**, **où**, **coût
      mensuel estimé** et attend un « oui » explicite ; un « non » saute l'étape et la note dans la liste finale.
- [ ] Relancer la commande après une coupure reprend où elle s'était arrêtée, sans créer deux fois la même chose.
- [ ] Aucun secret de VSW ni d'une autre copie n'est réutilisé (vérifié par comparaison d'empreintes).
- [ ] La copie produite passe `npm run verify` et l'inventaire de la marque à zéro avant la première PR.
- [ ] Mesure : la copie suivante après celle de la première cliente coûte ≤ ≈ 300 k jetons et ≤ 1 journée de Camille (noté au suivi).

### 4.10 Mise à jour des copies depuis le modèle (chantier 3, neuf)

| ID | Fonction | Origine | Ch. | Priorité |
|---|---|---|---|---|
| U1 | Commande qui compare une copie au modèle (version notée) et ouvre une **PR brouillon** dans la copie | Neuf (même principe que `methode-a-jour`) | 3 | Doit |
| U2 | Ne touche jamais aux fichiers propres au client (`src/config/`, contenu, thème, textes approuvés, `CLAUDE.md`, suivi) | Neuf | 3 | Doit |
| U3 | Nouvelles migrations de la base listées dans la PR, à appliquer par Camille seulement | Neuf | 3 | Doit |
| U4 | Correction faite dans une copie ou dans VSW remontée au modèle par PR | Neuf (même principe que `remonter-methode`) | 3 | Devrait |
| U5 | Comparaison hebdomadaire automatique de toutes les copies | Neuf | après 5 | Pourrait |

**Critères d'acceptation — U1 à U3**
- [ ] Étant donné une correction fusionnée dans le modèle, quand on lance la mise à jour d'une copie, alors une PR
      brouillon apparaît dans la copie avec la correction, et la marque et les textes du client sont inchangés.
- [ ] Un conflit est montré à Camille en mots simples (fichier, ce qui diffère), jamais résolu en silence.
- [ ] La PR met à jour le fichier de version du modèle de la copie ; rien n'est fusionné sans « fusionne ».

### 4.11 Copie de la première cliente (chantier 4)

| ID | Fonction | Origine | Ch. | Priorité |
|---|---|---|---|---|
| B1 | Copie de la première cliente créée depuis le modèle, base dans une organisation Supabase gratuite au nom de son entreprise | Neuf | 4 | Doit |
| B2 | Deux comptes personnels : la première cliente (`admin`) et Camille (`admin`, ou rôle `[à confirmer]`) | Kit TS | 4 | Doit |
| B3 | Modules de départ selon `ONBOARDING.md` de VSW (allégée) `[à confirmer]` | VSW | 4 | Doit |
| B4 | Textes à son nom, approuvés par elle ; jamais « CPA » ni « comptable professionnelle agréée » | Neuf (contenu) | 4 | Doit |

**Critères d'acceptation — B1 à B4**
- [ ] Les deux comptes se connectent avec leur double vérification ; aucun autre compte n'existe.
- [ ] Agent `securite` OK ; `get_advisors` sans alerte ; un courriel d'essai reçu (signature, pied, lien de
      désabonnement).
- [ ] Une recherche de « CPA » et de « comptable professionnel » dans les textes de la copie ne trouve rien (règle).
- [ ] Export hebdomadaire de la base en place (G7).

---

## 5. Contraintes — Loi 25, LCAP, sécurité

**Loi 25 (protection des renseignements personnels)**
- Chaque client est **responsable** de ses données ; Camille, qui héberge, est son **sous-traitant** : entente écrite
  par client (Q4), registre des incidents (tenu par Camille, hors code, TRD § 7), effacement et conservation
  limitée actifs.
- **EFVP** (évaluation des facteurs relatifs à la vie privée) avant la mise en ligne de chaque copie : les données
  sont transférées hors Québec (Vercel pour l'hébergement, Resend pour les courriels, Anthropic si le module `ia`
  est allumé) ; l'EFVP du client est faite et notée avant la mise en ligne (accord de la phase 4.3 du plan).
- Les données de chaque client vivent dans **sa propre base** (jamais le projet partagé avec CSF ni celui de VSW).
- Journal d'accès (qui a ouvert quelle fiche) et journal des actions dans chaque copie.
- Consentement jamais précoché ; texte de consentement versionné et enregistré avec chaque demande.
- Le portail ouvre la base au public : risque le plus élevé → double vérification obligatoire, règle d'accès testée
  **table par table**, revue `securite` avant de l'allumer.
- Aucune donnée personnelle dans les dépôts (modèle et méthode) : coordonnées et adresse dans la copie privée et dans
  la base.

**LCAP (loi anti-pourriel)**
- Aucun courriel sans adresse postale et lien de désabonnement ; consentement tacite borné (6 mois pour une demande,
  2 ans pour un client ; un test vérifie qu'aucune relance ne part une fois ce délai passé) ; désabonnement appliqué à toutes les fiches de l'adresse ; accord de vive voix noté, qui ne
  lève jamais un désabonnement.

**Titres réservés et secteurs réglementés**
- Chaque copie vérifie les titres réservés du métier (ex. la première cliente : jamais « CPA ») ; si un client est du secteur
  financier : règles de l'AMF dans les textes et scripts, revus par la personne responsable de sa conformité.

**Sécurité**
- Secrets **neufs** par copie ; aucun repris de VSW. Inscriptions publiques Supabase désactivées, « Confirm email »
  activé.
- Agent `securite` avant chaque mise en ligne ; `get_advisors` sur chaque base.
- Base gratuite = aucune sauvegarde automatique → export hebdomadaire (G7) ; mise en pause après ≈ 7 jours de faible
  activité (non vérifié que le passage horaire suffit).

**Contenu**
- « Rien que le client n'a pas dit » : aucun texte, prix, témoignage ou promesse inventé ; « Texte à recevoir » ou
  « [à confirmer] ».
- Français québécois par défaut, vouvoiement ; anglais en module.

**Coût**
- Palier **gros** : accord de Camille avant chaque chantier ; une session et une PR brouillon par chantier.
- Frais d'hébergement inclus dans le forfait du client : ≈ 0 à 15 $ US par mois au départ (plans gratuits, chiffré
  pour la première cliente), et jusqu'à ≈ 45 $ US par mois avec Supabase Pro et Resend Pro (TRD § 4).
- IA : clé et plafond mensuel décidés par client ; sans clé, les fonctions IA sont indisponibles, le reste marche.

## 6. Hors périmètre

- **Option 3** (le client décrit, l'IA fabrique seule).
- Aucun changement dans le CRM de VSW, sauf correction remontée par PR (et Q3, après la copie de la première cliente).
- Contenu des sites publics des clients : fait dans chaque copie, avec leurs textes.
- Facturation par abonnement des clients de Camille dans le modèle, colonne « client » (`tenant_id`).
- Paiement en ligne dans le portail, messagerie entre le client et son entreprise, application mobile.
- Comptabilité, paie, déclarations (le module facturation ne fait que des factures et soumissions).

## 7. Porte ouverte à l'option 2 (sans la construire)

L'option 2 (un seul CRM loué à plusieurs clients) n'est **pas** construite. Ce qu'on fait quand même, parce que ça ne
coûte presque rien maintenant et beaucoup plus tard :
1. Tout ce qui change d'un client à l'autre vit dans la **configuration** (`src/config/`) et dans la **base**
   (réglages), jamais dans le code.
2. Migrations numérotées **en un seul endroit**, rejouables de zéro.
3. Rôles et règles d'accès déjà **par compte** (jamais « tout le monde voit tout »).
4. **Version du modèle** notée dans chaque copie.
5. Aucun nom de client écrit dans le code du modèle (règle `check-rules`).

Ce qu'on ne fait **pas** : colonne `tenant_id`, sous-domaines par client, facturation par abonnement, tableau de
bord multi-clients.

---

## 8. À trancher (Camille)

**Décidé le 2026-11-30 : Camille a dit « oui à tout »** — chaque réponse recommandée ci-dessous est une décision. Les « [à confirmer] » restent à préciser au chantier concerné.

| # | Question | Réponse recommandée |
|---|---|---|
| Q1 | Nom et place du dépôt modèle | `CRM-Modele`, privé, dans l'organisation GitHub de Camille |
| Q2 | Portail client : quoi, et quand pour la première cliente ? | Factures, soumissions et rendez-vous, en lecture, **après** la mise en ligne de sa copie (chantier 5). Documents dans une 2e étape, après vérification des règles d'accès du stockage |
| Q3 | Le CRM de VSW passe-t-il aux comptes personnels ? | Oui, **après** la copie de la première cliente, par une PR remontée du modèle |
| Q4 | Entente de sous-traitance Loi 25 type : qui la relit ? | Un avocat ou une avocate en protection des renseignements personnels `[à confirmer : qui]` ; Claude prépare un brouillon marqué « à faire relire », jamais utilisé tel quel |
| Q5 | Noms techniques `vsw_` (tables, dossier `components/vsw`, fichier `vsw.css`) : on les renomme ? | **Non** pour les tables et dossiers (invisibles pour le client, renommer coûte cher et casse les corrections remontées de VSW) ; **oui** pour ce qui se voit : noms des outils du connecteur Claude (`vsw_…` → préfixe tiré de la marque) et nom affiché dans l'application d'authentification |
| Q6 | Rôle de Camille dans chaque copie | `admin` pendant la mise en place, puis `gestionnaire` `[à confirmer]` une fois la copie remise au client ; chaque accès noté au journal |
| Q7 | Que voit un `employe` ? | Aujourd'hui, ses fiches, ses tâches, rendez-vous, poste d'appel (ses fiches) ; **pas** factures, relances, réglages, équipe, vie privée. `gestionnaire` : tout sauf Équipe, Vie privée, journaux et santé |
| Q8 | Modules de VSW hors du premier modèle (stagiaires, événements, blogue, avis, clavardage) | Retirer **stagiaires** (propre à VSW) ; garder les autres dans le code, **éteints** par défaut, restes fermés |
| Q9 | Rendez-vous Google comme module | Ajouter l'interrupteur `rendezvous` dans `modules.ts` (il n'existe pas aujourd'hui) |
| Q10 | Double vérification des clients du portail | Obligatoire (comme le BRIEF), avec « se souvenir 30 jours » ; un code par courriel n'est pas recommandé (moins sûr, pas dans le kit) |
| Q11 | Durée de conservation : fiches sans activité, et factures | Fiches : `RETENTION_MONTHS` à choisir par client `[à confirmer]` ; factures : gardées au moins le temps exigé par le fisc `[à confirmer]` ; l'effacement ne les supprime pas, il les signale |
| Q12 | Où va l'export hebdomadaire de la base gratuite ? | Dans un stockage choisi par Camille `[à confirmer]`, jamais par courriel ni dans le dépôt |
| Q13 | Clé IA : à qui, et quel plafond ? | Une clé par copie, plafond mensuel décidé avec le client `[à confirmer : montant]` ; IA éteinte par défaut |
| Q14 | Connecteur Claude : avec les comptes personnels, quel rôle a la clé du connecteur ? | Une clé par membre, au rôle du membre ; aucun envoi depuis le connecteur (règle de VSW gardée) |
| Q15 | Invitation d'un membre ou d'un client : délai d'expiration du lien | `[à confirmer]` — proposé : 7 jours, renvoi possible |
| Q16 | `MEILLEURES-BRIQUES.md` et `SOCLE-STANDARD.md` de VieSolution-CSF (non lus) | À relire au chantier 0 si l'accès est donné ; sinon, on s'en passe |
