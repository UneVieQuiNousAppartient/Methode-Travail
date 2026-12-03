# APP-FLOW — CRM modèle

**Date :** 2026-11-30 · **Sources :** `BRIEF.md`, `PRD.md` (même dossier) ; écrans existants vérifiés dans le clone du
CRM de Vie Solution Web (`src/app/`, `src/lib/crm/menu-admin.ts`) · **État :** à valider par Camille

Légende : **Existe** = écran en service dans le CRM de VSW, repris dans le modèle · **Nouveau** = à construire ·
**[IA]** = appel à l'IA (désactivé sans clé) · **[Données]** = saisie de renseignements personnels (Loi 25).
Les identifiants entre parenthèses (S1, A3, C2…) renvoient au PRD.

---

## 1. Inventaire des écrans

### 1.1 Admin (une seule page `/admin`, vues du menu)

Dans VSW, l'admin est une page unique `/admin` dont le menu ouvre des vues (`src/lib/crm/menu-admin.ts`). Le modèle
garde ce principe.

| Partie du menu | Vue | État | PRD | Rôle minimal (recommandé, Q7) |
|---|---|---|---|---|
| Accueil | Aujourd'hui | Existe | S4 | employe |
| Activités | Rendez-vous | Existe (module) | R3 | employe |
| Activités | Boîte de réception | Existe | S7 | gestionnaire |
| Ventes | Demandes (liste + fiche unique) | Existe | S1, S2 | employe (ses fiches) |
| Ventes | Poste de prospection (avec le poste d'appel) | Existe (module) | P1-P4 | employe (ses fiches) |
| Clients | Clients | Existe | S1 | employe |
| Clients | Facturation (factures, soumissions, « Mon entreprise ») | Existe (module) | F1-F5 | gestionnaire |
| Rapports | Santé de l'entreprise, Statistiques | Existe | A11 | admin / gestionnaire |
| Réglages | Réglages (sections) | Existe, sections ajoutées | G1-G5, G7 | gestionnaire (Équipe, Vie privée : admin) |
| hors menu | Tâches (toutes les tâches ouvertes) | Existe | S3 | employe |
| hors menu (lien du nom du membre) | **Mon compte** : sécurité (application, appareils de confiance, codes de secours), clé du connecteur | Nouveau (remplace l'écran de double vérification commune) | G6, A4, A5, Q14 | **tous les rôles** (chacun son compte) |

Vues de VSW gardées **éteintes** dans le modèle : Avis, Événements (et blogue, clavardage côté site). Stagiaires :
retiré (Q8).

### 1.2 Réglages (sections, ancres `#reglages-<id>`)

| Section | État | PRD |
|---|---|---|
| Entreprise et coordonnées (adresse postale, adresse d'alerte) | Existe | G1 |
| Courriels et relances | Existe | S5 |
| IA (consignes, interrupteurs) | Existe | S9 |
| Prospection | Existe (module) | P4 |
| Agenda (connecter Google Agenda) | Existe (module) | R2 |
| Connecteur Claude | Existe, à adapter aux comptes (la clé de chaque membre est dans Mon compte, § 3.13) | S8, Q14 |
| **Marque** (aperçu) | Nouveau | G2 |
| **Modules** (liste, lecture) | Nouveau | G3 |
| **Équipe** (membres, rôles, invitations) | Nouveau | G4, A7, A10 |
| **Vie privée** (accès, effacement, conservation, journaux) | Nouveau (l'effacement existe dans le code, sans écran dédié aux journaux) | G5, A8, A9 |

### 1.3 Entrée de l'équipe (nouveaux écrans)

| Adresse proposée | État | PRD |
|---|---|---|
| `/admin/connexion` (courriel + mot de passe) | Nouveau — remplace le code d'accès partagé (`/api/admin/login`) | A1 |
| `/admin/connexion/code` (code à 6 chiffres) | Nouveau (sur le kit TS) | A3, A4 |
| `/admin/connexion/inscription` (code QR, première fois) | Nouveau | A3 |
| `/admin/connexion/secours` (code de secours) | Nouveau, **avec** le verrou | A5, A6 |
| `/admin/invitation` (lien reçu par courriel, choix du mot de passe) | Nouveau | A7 |
| `/admin/mot-de-passe` (oublié) | Nouveau (Supabase Auth) | A1 |

### 1.4 Pages publiques gardées dans le modèle

| Adresse | État | PRD |
|---|---|---|
| `/contact` et formulaires (création de fiche) | Existe, textes « Texte à recevoir » | S1 |
| `/rdv` | Existe (module) | R1 |
| `/soumission/<jeton>` | Existe (module) | F5 |
| `/api/desabonnement` (lien des courriels) | Existe | S6 |
| `/politique-confidentialite`, `/conditions-utilisation` | Existe, textes à recevoir | — |

### 1.5 Portail client (chantier 5, tout nouveau)

| Adresse proposée | PRD |
|---|---|
| `/espace/invitation` (lien reçu, mot de passe) | C1 |
| `/espace/connexion` (+ code, inscription, secours) | C2 |
| `/espace` (accueil : ce qui attend le client) | C3, C4 |
| `/espace/factures`, `/espace/soumissions`, `/espace/rendez-vous` | C3, C4 |
| `/espace/documents` (2e étape, Q2) | C5 |
| `/espace/compte` (coordonnées, sécurité, mes données) | C6 |

---

## 2. États communs à tous les écrans

| État | Ce que voit la personne |
|---|---|
| **Chargement** (première ouverture) | Squelette gris de la liste ou de la fiche ; jamais de texte « Chargement… » après une modification (relecture silencieuse, leçon 13) |
| **Vide** | Une phrase qui dit pourquoi c'est vide et **une** action (ex. « Aucune tâche aujourd'hui. » + « Voir toutes les tâches ») |
| **Erreur** (500, réseau) | Message court « Impossible de charger. Réessayer » ; l'action ratée n'est pas répétée seule ; détail technique au journal seulement |
| **Refus d'accès** (rôle trop bas, 403) | **Un seul** message : « Votre rôle ne permet pas cette action. Demandez à un administrateur. » ; l'onglet reste visible seulement si le rôle y a droit |
| **Double vérification requise** (403 `mfa_required`) | Bascule vers l'écran du code, puis retour à l'écran demandé |
| **Module éteint** (adresse directe) | « Ce module n'est pas activé pour votre entreprise. » + retour à Aujourd'hui |
| **Session expirée** | Retour à la connexion, puis à l'écran demandé (redirection interne sûre) |
| **Après une écriture** | Confirmation (carte, jamais `window.confirm`) → message de réussite ou d'erreur → listes relues une fois, sans écran de chargement |

---

## 3. Parcours de l'équipe

### 3.1 Connexion et double vérification d'un membre (A1-A6)

1. `/admin` sans session → `/admin/connexion`.
2. Courriel + mot de passe → **[Données]**.
   - Erreur : « Courriel ou mot de passe incorrect. » (ne dit jamais si le courriel existe).
   - Verrou (10 échecs dans l'heure) : « Trop d'essais. Réessayez dans une heure. »
   - Adresse hors de l'équipe : « Ce compte n'a pas accès à cet espace. » → déconnexion.
3. Le serveur lit l'état de la double vérification (`/me` répond toujours) :
   - **Pas encore inscrit** → `/admin/connexion/inscription` : code QR + clé à copier → saisir un premier code →
     **10 codes de secours affichés une seule fois** (« Je les ai notés » obligatoire) → Aujourd'hui.
   - **Inscrit, appareil de confiance valide** → Aujourd'hui directement.
   - **Inscrit** → `/admin/connexion/code` : 6 chiffres + case « Se souvenir de cet appareil 30 jours » (cochée
     par défaut, kit) → Aujourd'hui.
4. Code faux : « Code incorrect. » ; 5 faux en 15 min : « Compte verrouillé 15 minutes. »
5. Téléphone perdu : lien « Utiliser un code de secours » → `/admin/connexion/secours` → session d'une heure →
   **obligé** de réinscrire une application (étape 3, premier cas) avant toute donnée.
6. Mot de passe oublié : `/admin/mot-de-passe` → courriel Supabase → nouveau mot de passe → étape 3.

États : chargement (bouton « Connexion… » désactivé) ; erreur réseau (« Impossible de joindre le serveur.
Réessayer ») ; Supabase en panne (« Service momentanément indisponible »).

### 3.2 Invitation d'un membre (A7, A10, G4)

1. `admin` → Réglages › Équipe → « Inviter un membre ».
2. Formulaire : courriel, prénom, rôle (`admin`, `gestionnaire`, `employe`, avec une phrase sur ce que chacun voit)
   → **[Données]**.
3. Carte de confirmation : « Inviter <courriel> comme <rôle> ? Un courriel avec un lien lui sera envoyé. »
4. Le compte est créé et le courriel part.
   - Le courriel ne part pas (Resend absent ou en erreur) : le lien s'affiche **une seule fois** avec « Copier le
     lien » et l'avertissement « Ne le montrez qu'à cette personne. »
5. Le membre ouvre `/admin/invitation` → choisit son mot de passe → parcours 3.1 étape 3 (inscription obligatoire).
6. La liste de l'équipe montre : actif, invité (date, « Renvoyer », « Annuler »), invitation expirée.

Autres actions de la liste : changer le rôle (confirmation), retirer (mot « retirer » à taper), changer l'adresse
(remet le compte à relier). Le dernier `admin` ne peut être ni retiré ni rétrogradé (bouton désactivé, phrase
explicative). Chaque action → journal.

États : vide (« Vous êtes seul pour l'instant. Invitez un membre. ») ; refus (`gestionnaire`, `employe` : section
absente du menu ; adresse directe → refus d'accès).

### 3.3 Aujourd'hui (S4)

1. Après la connexion → Aujourd'hui.
2. Tuiles : à faire aujourd'hui, en retard, à rappeler, rendez-vous du jour, brouillons à approuver ; « Vos 5
   prochaines actions » avec action suggérée.
3. Clic sur une ligne → fiche (3.5) ; « Fait » sur une tâche → confirmation → la tuile se met à jour sans recharger.
4. `employe` : seulement ses fiches et ses tâches.

États : vide (« Rien d'urgent aujourd'hui. » + « Ajouter un contact ») ; alerte en haut pour l'`admin` si l'adresse
postale manque (« Aucun courriel ne part tant que l'adresse postale est vide ») ou si l'export hebdomadaire a échoué.

### 3.4 Liste des demandes et des clients (S1, S2)

1. Ventes › Demandes : tableau (nom, étape, responsable, dernier contact, prochaine action), filtres, vues
   enregistrées, colonnes (Kanban par étape).
2. Glisser une carte d'une étape à l'autre → enregistré ; refus du serveur → la carte revient à sa place + message.
3. Sélection groupée (≤ 200) : changer d'étape, étiqueter, archiver — sélection vidée dès que le filtre change.
4. « Ajouter un contact » → formulaire **[Données]** avec case de consentement **non cochée**.

États : vide (« Aucune demande. Elles arrivent ici dès qu'un formulaire du site est rempli. ») ; filtre sans
résultat (« Aucun résultat pour ce filtre. Effacer les filtres ») ; `employe` : seulement ses fiches.

### 3.5 Fiche (S1-S3, A9)

1. Ouverture → **journal d'accès Loi 25** noté (qui, quand).
2. Haut : nom, étape, responsable, étiquettes, boutons « Appel fait », « Courriel envoyé », « RDV pris » (arrêtent
   les relances).
3. Carte « Aujourd'hui pour cette fiche » ; ligne du temps (notes, appels, courriels, étapes, relances, rendez-vous,
   factures) ; tâches de la fiche.
4. Actions : note, tâche, courriel (brouillon → relecture → envoi, pied LCAP ajouté), « Rédiger avec l'IA » **[IA]**,
   changer d'étape, archiver, « Inviter au portail » (module portail, C1).
5. `admin` : « Accès / effacement Loi 25 » (renvoie à 3.11).

États : fiche introuvable ou hors périmètre (« Cette fiche n'existe pas ou n'est pas à vous. ») ; personne désabonnée
(bandeau « Désabonné le <date> : aucun courriel ne peut partir ») ; IA sans clé (bouton grisé « IA non configurée »).

### 3.6 Tâches (S3)

Liste de toutes les tâches ouvertes (hors menu, liens depuis Aujourd'hui et les fiches) : filtre par responsable et
échéance ; « Fait », « Reporter », « Supprimer » (journalisé). États : vide (« Aucune tâche ouverte. ») ; erreur.

### 3.7 Relances (S5, S6)

1. Réglages › Courriels et relances : chaque règle (accusé, première réponse, relance 1 et 2, à relancer, reprendre
   contact) avec marche/arrêt, délai et texte.
2. Dans le modèle, chaque texte affiche « Texte à recevoir » et sa règle **ne peut pas** être allumée.
3. Modifier un texte → aperçu avec le pied LCAP → enregistrer → « Rétablir par défaut ».

États : adresse postale vide → bandeau rouge, interrupteurs bloqués ; refus d'accès pour `employe`.

### 3.8 Rendez-vous (R1-R3)

- **Admin** : Activités › Rendez-vous : jour / semaine, lien vers la fiche, statut de synchronisation Google.
  Agenda non connecté → « Connecter Google Agenda » (Réglages › Agenda → écran Google → retour).
- **Public** `/rdv` : choix d'un créneau (fuseau du client) → coordonnées **[Données]** + consentement non coché →
  confirmation → courriel d'accusé ; création de la fiche et de l'événement Google + Meet.

États : aucun créneau (« Aucun créneau libre ces 14 prochains jours. Écrivez-nous. ») ; agenda non connecté
(formulaire de contact proposé) ; Google en panne (rendez-vous gardé « à synchroniser », repris au passage horaire).

### 3.9 Factures et soumissions (F1-F5)

1. Clients › Facturation : onglets Factures, Soumissions, Comptes, Mon entreprise.
2. **Mon entreprise** d'abord : tant qu'elle est incomplète, « Créer une facture » est désactivé avec la raison.
3. Facture : choisir le compte → lignes (catalogue ou saisie) → aperçu PDF avec taxes calculées → « Émettre »
   (confirmation) → « Envoyer » (relecture) ; « Noter un paiement » ; « Note de crédit » ; export CSV.
4. Soumission : lignes → envoyer le lien → le client l'accepte sur `/soumission/<jeton>` → facture d'acompte créée →
   notification dans Aujourd'hui.

États : vide (« Aucune facture. Commencez par remplir Mon entreprise. ») ; catalogue vide (« Ajoutez vos services et
vos prix dans le catalogue. ») ; lien de soumission expiré ou déjà accepté (page publique : « Cette soumission n'est
plus active. Contactez <entreprise>. ») ; refus pour `employe`.

### 3.10 Poste d'appel et prospection (P1-P4)

1. Ventes › Poste de prospection → bloc « Appels du jour » : en retard, du jour, à venir.
2. Choisir une fiche → carte d'appel : coordonnées, historique, script de l'étape (ou « Script à recevoir » / « en
   attente de relecture »).
3. Choisir un résultat (RDV pris, à rappeler, message laissé, pas de réponse, pas intéressé) → **aperçu** (« Voici ce
   qui sera écrit ») → « Confirmer » → fiche suivante.
4. Si la personne a parlé : case « La personne accepte de recevoir un courriel » → « Préparer le courriel » **[IA]**
   → brouillon à relire → envoi par le chemin habituel (pied LCAP).
5. Bilan du jour en bas.
6. Séance de prospection : prospects du jour, gabarits J1-J12 (« Texte à recevoir » dans le modèle).

États : file vide (« Aucun appel prévu aujourd'hui. ») ; fiche archivée ou hors périmètre (« introuvable ») ; case
d'accord grisée après « message laissé » ou « pas de réponse » ; IA sans clé ou plafond atteint (« Écrivez le
courriel vous-même »).

### 3.11 Réglages › Vie privée (G5, A8, A9)

1. Chercher une personne par courriel **[Données]**.
2. « Voir ses données » → tout ce qui la concerne (fiches, activité, courriels, rendez-vous, factures) → « Exporter ».
3. « Effacer » → liste de ce qui sera effacé et de ce qui est **gardé** par obligation (factures `[à confirmer]`) →
   taper « effacer » → confirmation → empreinte gardée (jamais recontactée) → ligne au journal.
4. Journaux : « Qui a fait quoi » et « Qui a ouvert quelle fiche », filtres par membre et date.
5. Conservation : durée affichée (`RETENTION_MONTHS`), dernière purge.

États : personne introuvable (« Aucune donnée pour cette adresse. » — l'effacement reste possible pour bloquer les
envois) ; adresse de l'équipe (« Cette adresse appartient à un membre : retirez-le d'abord dans Équipe. ») ; refus
pour tout rang sous `admin`.

### 3.12 Réglages › Marque et Modules (G2, G3)

Lecture seule : nom, logo, couleurs, signataire ; liste des modules avec « allumé / éteint » et la phrase « Pour
changer : Texte à recevoir. » (le changement passe par la configuration et une PR). États : aucun.

### 3.13 Mon compte › Sécurité (G6, A4, A5)

Hors de Réglages, ouvert à **tous** les rôles (`employe` compris) ; chacun ne voit que son compte. Application d'authentification (remplacer : exige le code), appareils de confiance (« Oublier », « Oublier tous »),
codes de secours (« Régénérer » : anciens codes annulés, nouveaux affichés une seule fois), « Entrer le code
maintenant » pour une session de confiance (avec Annuler). Mot de passe : changer. Clé du connecteur Claude
(Q14) : créer, voir la date du dernier usage, révoquer.

---

## 4. Portail client (chantier 5, selon la recommandation du PRD, Q2)

### 4.1 Invitation (C1)

1. Membre (`gestionnaire` ou plus) → fiche du client → « Inviter au portail ».
2. Contrôles : adresse de la fiche présente ; jamais une adresse de l'équipe ; fiche non désabonnée **n'empêche
   pas** l'invitation (courriel de service), mais une fiche effacée oui.
3. Carte de confirmation → courriel d'invitation (texte « Texte à recevoir » jusqu'à approbation du client) ; s'il
   ne part pas : lien montré une seule fois.
4. La fiche montre « Portail : invité le <date> » → « actif » après la première connexion ; « Retirer l'accès ».

### 4.2 Connexion du client (C2)

1. `/espace/invitation` → mot de passe → inscription de l'application (code QR, explication simple : « Comme pour
   votre banque ») → 10 codes de secours → `/espace`.
2. Ensuite : `/espace/connexion` → mot de passe → code (ou appareil de confiance 30 jours) → `/espace`.
3. Mêmes verrous et messages que l'équipe (3.1). Un compte d'équipe qui ouvre `/espace` : « Cet espace est réservé
   aux clients. » ; un client qui ouvre `/admin` : refus, sans dire que l'admin existe.

### 4.3 Ce que le client voit (C3-C6)

| Écran | Contenu | États |
|---|---|---|
| `/espace` | Ce qui attend : soumission à accepter, facture à payer, prochain rendez-vous | Vide : « Rien en attente pour l'instant. » |
| Factures | Liste (numéro, date, total, solde), PDF | Vide : « Aucune facture. » ; PDF en erreur : « Réessayer » |
| Soumissions | Liste, ouverture, « Accepter » (même règle que `/soumission/<jeton>`) | Expirée : « n'est plus active » |
| Rendez-vous | À venir, passés ; lien Meet | Vide : « Aucun rendez-vous. » ; module éteint : écran absent |
| Documents (2e étape) | Déposer, télécharger | — (non construit au chantier 5, Q2) |
| Mon compte | Coordonnées, sécurité, « Demander mes données / l'effacement » (crée une tâche pour l'`admin`) | Erreur : « Réessayer » |

Le client ne voit jamais : notes internes, étape de vente, tâches, étiquettes, autres clients. Refus d'accès sur une
donnée d'un autre client : « Introuvable » (la base ne renvoie rien).

---

## 5. Parcours de Camille : commande « nouveau client » (N1-N5, chantier 3)

Dans une session de Claude Code, Camille lance la commande `nouveau-client`. Claude pose les questions, une à la
fois, en mots simples ; une réponse manquante devient « [à confirmer] ».

### 5.1 Questions

1. Nom de l'entreprise (graphie exacte) ; métier ; titres réservés à éviter (ex. « CPA »).
2. Personne qui signe : prénom, nom, titre, « il » ou « elle ».
3. Domaine (acheté ? par qui ?) ; courriel ; téléphone ; **adresse postale** (sinon aucun courriel ne part).
4. Modules : rendez-vous, factures, soumissions, poste d'appel, prospection, portail, anglais, IA (oui / non / plus
   tard), avec une phrase sur chacun.
5. Couleurs et logo (fichiers) ou « plus tard ».
6. Base : gratuite (aucune sauvegarde automatique, export hebdomadaire) ou payante `[coût estimé à afficher]`.
7. Comptes de l'équipe : courriels et rôles **[Données]**.
8. Clé IA et plafond mensuel (si IA).

Claude résume tout dans un tableau → « Est-ce exact ? » → corrections → suite.

### 5.2 Créations, chacune avec un accord

Pour chaque étape, Claude affiche **quoi**, **où**, **coût mensuel estimé** (ou « 0 $ »), puis attend un « oui ». Un
« non » saute l'étape, notée dans la liste finale. Ce tableau résume les 14 étapes de `TRD.md` § 2.4, qui fait foi
(ordre, outil, accord de chaque étape).

| # | Étape | Accord demandé |
|---|---|---|
| 1 | Dépôt GitHub privé depuis le modèle ; marque, modules, thème, version remplis ; première PR brouillon | « Je crée le dépôt privé <nom> dans votre organisation GitHub. 0 $. D'accord ? » |
| 2 | Organisation Supabase au nom du client (à la main) ; projet Supabase neuf ; migrations ; `get_advisors` | Organisation : accord écrit (au nom de qui, transférable) ; création du projet (coût selon le plan) ; **migrations appliquées par Camille seulement**, Claude les prépare et vérifie ensuite (`get_advisors`) |
| 3 | Projet Vercel relié au dépôt ; variables **neuves** (secrets générés, jamais affichés) | Création du projet ; ajout d'un domaine, s'il y en a un : accord écrit (qui l'achète, à quel nom) |
| 4 | Domaine d'envoi Resend (SPF, DKIM, DMARC à poser chez le registraire) | Création du compte ou du domaine ; Claude donne les lignes DNS à copier |
| 5 | Google Agenda (si module) : pas-à-pas du client OAuth | Aucune création par Claude : Camille suit le pas-à-pas |
| 6 | Comptes de l'équipe : invitations (3.2) | Une confirmation pour la liste entière |
| 7 | Fiche du client dans le CRM de VSW (facultatif, N6) | Aperçu puis « confirme » (règle du connecteur) |

En cas de coupure : relancer la commande reprend à la première étape non faite (aucun doublon).

### 5.3 Résultat

- Message final à Camille : adresse provisoire du site, adresse de l'admin, PR brouillon à relire.
- **Liste de contrôle** : `npm run verify`, inventaire de la marque à 0, courriel d'essai reçu, agent `securite`,
  `get_advisors`, export hebdomadaire (base gratuite).
- **Liste « à recevoir du client »** : chaque « Texte à recevoir » et « [à confirmer] » (textes du site, courriels,
  scripts, catalogue et prix, entente de sous-traitance Loi 25 signée).
- Coût réel en jetons noté au suivi (cible : ≤ ≈ 300 k).

États : un service refuse (quota, paiement, nom pris) → message simple, étape marquée « à refaire », la suite
continue si elle n'en dépend pas ; Camille dit « arrête » → rien d'autre n'est créé, liste de ce qui existe déjà.

### 5.4 Mise à jour d'une copie (U1-U3)

1. Camille : « Mets à jour la copie de <client> ».
2. Claude compare la version de la copie au modèle → résumé : « 3 corrections, 1 nouvelle migration ».
3. Accord → PR brouillon dans la copie (fichiers du client intacts) ; conflits expliqués en mots simples.
4. Migration : listée dans la PR, appliquée par Camille seulement.
5. « fusionne » de Camille → la version de la copie avance.

---

## 6. Points de capture de données et d'appel IA

| Où | Quoi | Règle |
|---|---|---|
| Formulaires du site, `/rdv` | Nom, courriel, téléphone, message | Consentement non coché, version du texte enregistrée |
| Ajout manuel d'un contact, import | Coordonnées | Attestation de consentement à l'import |
| Poste d'appel | Notes d'appel, accord de vive voix | Accord noté avec date et auteur |
| Équipe, portail | Courriel, prénom, rôle | Comptes créés par l'équipe seulement |
| Vie privée | Recherche par courriel | Journalisée |
| **[IA]** « Rédiger avec l'IA », courriel après l'appel, moteur IA, agent de suivi, préparation de soumission | Contenu de la fiche (coordonnées masquées dans l'invite) | Clé et plafond par copie ; sans clé : fonction grisée, le reste marche ; brouillon toujours relu, jamais envoyé seul |
| Commande « nouveau client » | Coordonnées du client, comptes de l'équipe | Écrites dans la copie privée et la base, jamais dans le dépôt de la méthode |
