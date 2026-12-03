# IMPLEMENTATION-PLAN — CRM modèle

**Date :** 2026-11-30 · **Sources :** `BRIEF.md`, `PRD.md`, `APP-FLOW.md`, `SCHEMA.md`, `TRD.md`, `UI-GUIDE.md` (toutes les
questions décidées : Q1-Q16, D1-D7 du SCHEMA, T1-T10, V1-V5 de l'UI-GUIDE, I1-I2) · **Rédigé par :** agent `tech-lead` (étape 9 de `nouveau-projet`) ·
**État :** à valider par Camille

## 1. Résumé

1. On sort du CRM de VSW un **dépôt modèle neutre** `CRM-Modele` (chantier 1, 3 phases), on y branche les **comptes
   personnels** du kit TS (chantier 2, 3 phases), puis on fabrique et met en ligne la **copie de la première cliente** (chantier 4, 3 phases).
2. Avec ce qu'on aura appris sur cette copie, on écrit la **commande « nouveau client »** et la **mise à jour des copies**
   (chantier 3, 2 phases), puis le **portail client** (chantier 5, 3 phases). Chantier 0 (documents) : fait.
3. **14 phases**, chacune = une session, une PR en brouillon, `qa-agent` (Opus) en dernier.
4. **Coût total estimé (chantiers 1 à 5) : ≈ 4,2 M jetons (fourchette 3,3-5,4 M) — palier gros** : accord de Camille
   avant chaque chantier. ⚠ **Au-dessus du BRIEF** (≈ 1,9-3,1 M pour les chantiers 1 à 5) : écart expliqué au § 4,
   **accepté par Camille le 2026-11-30 (I1)** ; la phase 5.3 est reportée jusqu'à ce qu'un client demande le portail.
5. **Lignes estimées (ensemble) : ≈ +16 000 / −8 600**, dont ≈ 5 500 lignes **recopiées** (SQL de VSW, code du kit) et
   non écrites à neuf ; les −8 600 sont surtout le module stagiaires, l'ancien design et le contenu de VSW.

Conventions de ce plan :
- **Dépôts** : *Modèle* = `CRM-Modele` (privé, Q1) · *Méthode* = `Methode-Travail` · *Première cliente* = copie de la première cliente
  (nom du dépôt `[à confirmer]`) · *VSW* = CRM de Vie Solution Web, **lecture seule** dans tout ce plan.
- Chemins : ceux du code de VSW et du kit (`kits/crm/ts/`) relevés par le TRD ; un nom suivi de `[à vérifier]` sera
  confirmé en début de phase.
- **Migrations** : écrites par `data-agent`, testées sur Supabase **local** en CI (`base.yml`, T2) ; **appliquées sur une
  vraie base par Camille seulement**. Le modèle n'a pas de base en ligne : la première application réelle est celle de
  la copie de la première cliente (phase 4.3). Claude prépare les fichiers et vérifie ensuite (`get_advisors`).
- Chaque phase qui code passe, dans l'ordre : `tester-dabord` (si accès, argent, dates) → code → `simplify` → `tech-debt`
  (fichiers touchés) → `securite` (si accès, schéma, intégration) → `qa-agent`. Vérification : `npm run verify` du
  modèle (TRD § 8.2 : `tsc`, `eslint`, `npm test`, `vitest run`, `next build`, `check-rules`, `check-secrets-suivis`,
  `inventaire-marque`), puis `npm run e2e`.
- Agents (inventaire du modèle) : `data-agent` (migrations, RLS, requêtes), `ux-agent` (écrans, maquettes),
  `securite`, `qa-agent`, `revue-integration` — **tous Opus** (code, revues). Le code serveur sans agent dédié (garde,
  routes, scripts) est fait par **l'agent principal, Opus**. Aucune phase n'écrit de contenu pour un client : pas de
  Sonnet ; aucun contrôle confié à un agent Haiku (les contrôles mécaniques sont des scripts).

---

## 2. Phases

### Chantier 1 — Dépôt modèle sorti de VSW

#### Phase 1.1 — Le dépôt modèle existe, sans stagiaires ni contenu de VSW, avec ses interrupteurs
- **But :** créer `CRM-Modele` avec un historique neuf (T5) à partir du code de VSW, retirer ce qui n'y a pas sa place,
  compléter `modules.ts`.
- **Dépôt :** Modèle (créé) ; VSW lu seulement.
- **Fichiers :**
  - créés : `MODELE-VERSION.json` (M8), `CHANGELOG.md` du modèle (section `v0.1.0`), `src/config/ia.ts` (registre IA,
    TRD § 3.1, valeurs reprises des 9 fichiers de VSW), composant d'état unique `src/components/vsw/etat.tsx`
    `[nom à vérifier]` (états « module éteint », vide, erreur — APP-FLOW § 2) ;
  - modifiés : `src/config/modules.ts` (interrupteurs `rendezvous`, `appels`, `portail`, `ia` ; `stagiaires` retiré ;
    `modulesEffectifs` : `portail` exige `facturation` ou `rendezvous`), `src/lib/modules-api.ts` `[à vérifier]`,
    `vercel.json`, menu et onglets de `src/app/(fr)/admin/`, outils de `src/lib/mcp/` (`OUTILS_MODULES`),
    `tests/modules.test.mjs` (étendu) ;
  - supprimés : module stagiaires (pages, `/api/admin/stagiaires`, `/api/convention`, `src/lib/stagiaires/`,
    `admin-stagiaires`), contenu de VSW (`src/content/blog/*.md`, `src/lib/metiers.ts` vidé,
    `src/lib/facturation/logo-vsw.ts`), ancien design (`src/components/{home,landing,chatbot,forms,layout}`,
    `_archive_old_design/`) après vérification qu'aucune page gardée ne l'importe.
- **Migrations :** aucune.
- **Tests d'abord :** `tests/modules.test.mjs` — pour **chaque** interrupteur éteint : pages en 404, routes refusées,
  menu, onglet, étape du passage horaire et outils du connecteur absents ; onglet éteint ouvert par adresse directe →
  « Ce module n'est pas activé ». Test du registre IA : chaque appel à l'API passe par une tâche de `ia.ts`.
- **Critères d'acceptation :**
  - [ ] 1.1-1 Le dépôt est privé et son premier commit ne contient aucun historique de VSW (M1, T5).
  - [ ] 1.1-2 Chaque module éteint disparaît partout ; test par interrupteur (O3, M6, R1 « module éteint »).
  - [ ] 1.1-3 `portail` et `ia` éteints, `rendezvous` et `appels` allumés dans le modèle (T3) ; `soumissions` sans
        `facturation` refusé (F5, règle gardée).
  - [ ] 1.1-4 Restes « module éteint » fermés : liens `/avis` des courriels, `/api/admin/data` (M6).
  - [ ] 1.1-5 `MODELE-VERSION.json` présent (M8) ; `ia: false` → boutons IA grisés « IA non configurée » (S9).
  - [ ] 1.1-6 Offre Vercel de l'équipe relevée (RT3, T7) ; décision sur `/api/cron/rdv` notée.
  - [ ] 1.1-7 `npm run verify` vert ; aucun test existant affaibli (75 fichiers de VSW, moins ceux des stagiaires).
- **Revues :** `qa-agent`.
- **Accords de Camille :** création du dépôt privé `CRM-Modele` (0 $).
- **Agents :** agent principal (Opus) ; skills `tache`, `nouveau-crm`, `simplify`, `tech-debt`.
- **Coût :** ≈ 250 k (200-300 k) · **Lignes :** ≈ +500 / −6 000 (suppressions surtout) · palier moyen.

#### Phase 1.2 — Marque à zéro, textes neutres, thème par copie
- **But :** plus aucune mention de VSW ; tout ce qui nomme l'entreprise vient de `marque.ts` ; chaque texte de VSW devient
  « Texte à recevoir » ; un fichier de thème suffit à habiller une copie.
- **Dépôt :** Modèle.
- **Fichiers :**
  - modifiés : `src/config/marque.ts` (champs `signataire.genre`, `prefixeOutils`, `nomApplicationAuth`,
    `titresReserves`, `fuseau` ; valeurs « [à confirmer] »), admin et connecteur (lot 3 : `src/app/(fr)/admin/`,
    `src/components/vsw/admin-*`, `src/lib/mcp/` — noms d'outils tirés de `prefixeOutils`, Q5), contenu (lot 5 : pages
    publiques gardées, gabarits de courriels, scripts, services), habillage (lot 6 : `src/app/vsw.css` lit le thème,
    `src/lib/facturation/` prend le logo de la marque), phrases genrées (M7) ;
  - créés : fichier de thème `src/app/theme-client.css` `[nom à vérifier]`, `public/marque/` (logo neutre) ;
  - modifiés : `scripts/check-rules.mjs` (règles : nom de VSW, prénom de Camille, coordonnées de VSW, `titresReserves`
    dans les textes visibles ; contraste ≥ 4,5:1 déjà là), `scripts/inventaire-marque.mjs` (ajouté à `verify`).
- **Migrations :** aucune (les semences sont vidées en 1.3).
- **Tests d'abord :** recherche des phrases figées par `tests/marque*.test.mjs` de VSW → 0 résultat ; test qui change
  `prefixeOutils` et vérifie les noms d'outils ; test du thème (un jeton changé → aucun composant touché) ; contraste.
- **Critères d'acceptation :**
  - [ ] 1.2-1 `node scripts/inventaire-marque.mjs` rend **0 ligne** (M2, O1).
  - [ ] 1.2-2 `check-rules` échoue si « Vie Solution Web », le prénom de Camille ou une coordonnée de VSW réapparaît
        (M2) ; un essai volontaire le prouve.
  - [ ] 1.2-3 Aucun texte, prix, témoignage ou promesse de VSW ; « Texte à recevoir » à la place (M3) ; un envoi avec
        « Texte à recevoir » dans le corps est refusé (S5, TRD § 2.3).
  - [ ] 1.2-4 Changer les jetons du thème change couleurs et logo partout sans toucher un composant (M5).
  - [ ] 1.2-5 Le PDF de facture n'a plus le logo de VSW (F2).
  - [ ] 1.2-6 Phrases genrées selon `signataire.genre` ; aucun accord deviné (M7).
  - [ ] 1.2-7 `npm run verify` vert.
- **Revues :** `qa-agent`.
- **Accords :** aucun.
- **Agents :** agent principal (Opus) pour les lots 3 et 5 ; `ux-agent` (Opus) pour le lot 6, skill `frontend-design`
  dans le cadre du UI-GUIDE ; skills `simplify`, `tech-debt`.
- **Coût :** ≈ 300 k (250-400 k) · **Lignes :** ≈ +600 / −900 · palier moyen.

#### Phase 1.3 — Base neuve installée de zéro, en CI
- **But :** une seule suite de migrations numérotées qui s'installe sur une base vide, prouvée à chaque PR.
- **Dépôt :** Modèle.
- **Fichiers :** créés `supabase/migrations/0001_site_formulaires.sql` … `0022_soumissions_2.sql` (SCHEMA § 7, ordre de
  `CREER-UNE-COPIE.md`, semences de courriels, jalons et catalogue **vidées**, branche « stage » retirée de
  `fn_vsw_lead_intake`), `0110_archivage.sql` (ou « sans objet » si VSW a déjà sa colonne), `0201_securite_formulaires.sql`,
  `0204_retrait_stagiaires.sql`, `0206_rendezvous_sync.sql` ; `.github/workflows/base.yml` (Supabase local, T2) ;
  `tests/base-zero.test.mjs` `[nom à vérifier]` ; supprimés : anciens fichiers SQL à la racine de `supabase/` du modèle.
- **Migrations :** `0001`-`0022`, `0110`, `0201`, `0204`, `0206`.
- **Tests d'abord :** base vide → toutes les migrations dans l'ordre sans erreur ; **aucune table sans RLS** ; aucune
  permission `anon`/`authenticated` sauf `vsw_availability_windows` en lecture ; les 4 formulaires sans préfixe fermés
  (`0201`) ; les semences ne contiennent aucun texte de VSW ; rejouer deux fois = aucun changement (idempotence).
- **Critères d'acceptation :**
  - [ ] 1.3-1 Base vide + migrations dans l'ordre = aucune erreur, en CI (M4, O1).
  - [ ] 1.3-2 Aucune table sans règle d'accès (équivalent local de `get_advisors` sécurité) (M4).
  - [ ] 1.3-3 Semences sans texte de VSW ; catalogue vide, aucun prix (M3, F2).
  - [ ] 1.3-4 Toutes les règles de relance **éteintes** à l'installation (S5).
  - [ ] 1.3-5 Formulaire rempli deux fois avec le même courriel = une fiche, deux entrées, une tâche « Rappeler » (S1,
        S3) — test sur base locale.
  - [ ] 1.3-6 Les points « [à vérifier au chantier 1] » de `SCHEMA.md` § 10 sont relevés et notés dans le suivi.
  - [ ] 1.3-7 Archiver une fiche la masque des listes sans l'effacer ; la fiche reste ouverte par son lien (S1, `0110`).
  - [ ] 1.3-8 LCAP : une fiche dont le consentement tacite est échu (6 mois après la demande, 2 ans pour un client)
        ne reçoit aucune relance ; test sur base locale (S6, PRD § 5).
- **Revues :** `securite` (schéma), puis `qa-agent`.
- **Accords :** aucun (aucune base en ligne touchée).
- **Agents :** `data-agent` (Opus) ; skills `tester-dabord` (accès), `nouveau-crm`, `simplify`, `tech-debt`.
- **Coût :** ≈ 280 k (220-350 k) · **Lignes :** ≈ +3 800 (dont ≈ 3 300 recopiées de VSW) / −0 · palier moyen.

**Fin du chantier 1 :** étiquette `v0.1.0` du modèle. Point d'arrêt Camille (§ 6).

### Chantier 2 — Comptes personnels et rôles

#### Phase 2.1 — Tables et briques serveur des comptes, garde unique sur chaque route
- **But :** brancher le lot 2 du kit TS (rôles, double vérification, appareils, codes de secours, verrou, journaux) et
  mettre une **garde unique** en tête des 39 routes `/api/admin/*`.
- **Dépôt :** Modèle.
- **Fichiers :**
  - créés (copiés de `kits/crm/ts/src/lib/`, adaptés aux tables `vsw_`, SCHEMA D1) : `src/lib/auth/`, `src/lib/authz/`,
    `src/lib/audit/`, `src/lib/privacy/`, `src/lib/health/`, `src/lib/api/` (verrou, limites), `src/test-support/` ;
    `src/lib/auth/garde.ts` (`garde(req, cleRoute)`, matrice `defineAccessMatrix`, refus par défaut) ; routes
    `/api/admin/me`, `/api/admin/session`, `/api/admin/mfa/{inscrire,verifier,secours,appareils}` ;
    `vitest.config.ts` ;
  - modifiés : les 39 `src/app/api/admin/**/route.ts` (garde en tête, périmètre `employe` par `owner_id`),
    `src/lib/appels/` (périmètre `AccesAppels`), `scripts/check-rules.mjs` (règle : un `route.ts` d'admin sans `garde`
    échoue), `package.json` (`vitest` en développement seulement, T1 ; `@supabase/supabase-js` aligné, RT6).
- **Migrations :** `0101`, `0103`, `0105`, `0106`, `0107`, `0108`, `0109`, `0111`, `0202`, `0203` (numéros `0102`, `0104`,
  `0112` réservés, jamais réutilisés).
- **Tests d'abord (`tester-dabord`, accès) :** Vitest du kit repris (rôles, matrice, double vérification, appareils,
  codes, verrou, journaux) ; nouveaux : chaque route a une entrée dans la matrice ; `employe` → fiche d'un autre =
  « introuvable » ; `/me` seule route servie avant la double vérification ; 5 codes faux / 15 min → verrou 15 min ;
  10 mots de passe faux / h → 1 h ; `ADMIN_TOKEN_MODE_LOCAL` refusé hors local ; dernier `admin` non retirable.
- **Critères d'acceptation :**
  - [ ] 2.1-1 Sans double vérification, `/api/admin/me` répond et **toutes** les autres routes refusent (A3).
  - [ ] 2.1-2 Rôles `admin` > `gestionnaire` > `employe` selon Q7, refus par défaut (A2, P6).
  - [ ] 2.1-3 Un `employe` qui appelle Réglages, Équipe, Vie privée ou Facturation reçoit **un seul** refus (A2, leçon 14) ;
        « Mon compte » lui reste ouvert (G6).
  - [ ] 2.1-4 Verrous du kit actifs ; le message ne dit jamais si le courriel existe (A6).
  - [ ] 2.1-5 Codes de secours : 10, montrés une fois, un code usé ne marche plus, session d'une heure (A5).
  - [ ] 2.1-6 Chaque écriture laisse une ligne au journal avec l'auteur `member:<uuid>` ; action hors catalogue = test
        rouge (A8). Chaque ouverture de fiche → journal d'accès (A9).
  - [ ] 2.1-7 `check-rules` échoue sur une route d'admin sans `garde` (essai volontaire) ; CSP vérifiée (RT10).
  - [ ] 2.1-8 Base de zéro + nouvelles migrations vertes en CI ; aucune table sans RLS.
- **Revues :** `securite` (accès + schéma), puis `qa-agent`.
- **Accords :** plan de la phase (authentification : accord avant la première ligne, règle du projet).
- **Agents :** `data-agent` (Opus) pour les migrations, puis agent principal (Opus) pour la garde et les routes ; skills
  `tester-dabord`, `nouveau-crm`, `simplify`, `tech-debt`.
- **Coût :** ≈ 450 k (350-550 k) · **Lignes :** ≈ +3 200 (dont ≈ 2 200 recopiées du kit) / −300 · palier moyen.

#### Phase 2.2 — Écrans d'entrée, Équipe et Mon compte, simulation de l'admin
- **But :** l'équipe se connecte avec son compte, s'inscrit à la double vérification, gère l'équipe et sa sécurité.
- **Dépôt :** Modèle.
- **Fichiers :**
  - créés : `src/app/admin/connexion/**`, `src/app/admin/invitation/`, `src/app/admin/mot-de-passe/` (UI-GUIDE § 3.1),
    `/api/admin/equipe` (invitation `inviteUserByEmail`, renvoi, annulation, rôle, retrait — Q15 : 7 jours),
    composants `admin-equipe`, `admin-securite` `[noms à vérifier]`, liens à usage unique de 60 s pour les navigations
    sans en-tête (Google, PDF, CSV, autorisation du connecteur : RT2) ; écran « Mon compte » **hors Réglages, ouvert à tous les rôles** (sécurité,
    codes de secours, appareils de confiance, clé du connecteur) ; `e2e/admin-comptes.spec.ts` ;
  - modifiés : `src/app/(fr)/admin/` (session Supabase, `Bearer`), `admin-reglages` (section Équipe),
    `e2e/admin-telephone.spec.ts` ;
  - maquettes : pages `maquette-*` (connexion, inscription, codes, Équipe, Sécurité, composant d'état), **supprimées
    avant la PR**.
- **Migrations :** aucune.
- **Tests d'abord :** Playwright contre Supabase local (`base.yml`) : connexion, inscription TOTP (code calculé dans le
  test depuis la clé affichée), codes de secours, appareil de confiance, invitation et lien non parti, refus par rôle,
  module éteint, version 390 px ; un test par navigation sans en-tête (RT2).
- **Critères d'acceptation :**
  - [ ] 2.2-1 Connexion par courriel et mot de passe ; adresse hors équipe → « Ce compte n'a pas accès à cet espace » (A1).
  - [ ] 2.2-2 Membre sans double vérification → seulement l'écran d'inscription (A3).
  - [ ] 2.2-3 « Se souvenir 30 jours » ; liste des appareils, « Oublier » ; retirer sa dernière application révoque la
        confiance de tous ses appareils (A4).
  - [ ] 2.2-4 Inviter crée le compte et envoie le lien ; expiré après 7 jours, renvoyable ; lien montré une seule fois
        si le courriel ne part pas (A7, Q15).
  - [ ] 2.2-5 Changer un rôle, retirer un membre (mot « retirer » tapé), changer l'adresse d'un membre ; dernier
        `admin` protégé (A10, G4).
  - [ ] 2.2-6 Google Agenda, PDF, CSV et autorisation du connecteur marchent avec les comptes (RT2).
  - [ ] 2.2-7 Ville des appareils **non** affichée (UI-GUIDE V4) ; contraste et clavier conformes (UI-GUIDE § 5).
  - [ ] 2.2-8 Un `employe` ouvre « Mon compte » et y gère sa sécurité et ses codes de secours ; il n'y voit que son
        compte (G6, A4, A5).
  - [ ] 2.2-9 Après la connexion, « Aujourd'hui » s'ouvre ; un `employe` n'y voit que ses fiches et ses tâches (S4, P6).
- **Revues :** `securite`, puis `qa-agent`.
- **Accords :** plan de la phase (invitations = accès : accord avant la première ligne) ; **maquettes validées par
  Camille avant le code** (nouvel écran).
- **Agents :** `ux-agent` (Opus) ; skills `web-design-guidelines`, `vercel-react-best-practices`, `nouveau-crm`,
  `simplify`, `tech-debt`.
- **Coût :** ≈ 400 k (300-500 k) · **Lignes :** ≈ +1 800 / −200 · palier moyen.

#### Phase 2.3 — Connecteur par membre, Vie privée, retrait du code partagé
- **But :** plus aucun code commun en ligne ; une clé du connecteur Claude par membre ; Réglages › Vie privée complet.
- **Dépôt :** Modèle.
- **Fichiers :**
  - modifiés : `src/lib/mcp/oauth.ts`, `/api/mcp/oauth/*`, `/api/mcp` (autorisation en aal2, clé du membre, même matrice
    que l'admin, Q14), `admin-connecteur` (« mes clés », « Révoquer », dans « Mon compte »), `src/lib/crm/effacement.ts` (empreinte d'abord,
    adresses de l'équipe refusées, factures gardées), `admin-conservation`, routes `/api/admin/vie-privee`,
    `/api/admin/journaux`, constantes `ACTEUR` des routes → membre, `docs/REFERENCE-PROJET.md` (noms des variables) ;
  - supprimés : `src/lib/admin-auth.ts`, `src/lib/admin/mfa.ts`, `src/lib/admin/mfa-store.ts`, routes
    `/api/admin/{login,mfa,logout}`, `admin-porte`, dépendance `uqr` si inutile, `ADMIN_SECRET` s'il ne signe plus rien.
- **Migrations :** `0205` (connecteur par membre), `0209` (retrait du code partagé).
- **Tests d'abord (`tester-dabord`) :** clé d'un `employe` → aucun outil de facturation ; membre retiré → clés révoquées
  dans la même transaction ; effacement : empreinte écrite **avant**, adresse de l'équipe refusée, facture gardée ;
  `RETENTION_MONTHS` absent → purge refusée ; purge des journaux (12 et 24 mois, SCHEMA D7) ; aucun code commun accepté.
- **Critères d'acceptation :**
  - [ ] 2.3-1 En ligne, aucun code d'accès commun accepté ; la route de santé le vérifie (A1, A11).
  - [ ] 2.3-2 Une clé du connecteur = un membre, à son rôle ; aucun envoi depuis le connecteur (S8, Q14).
  - [ ] 2.3-3 Effacement : aperçu de tout ce qui sera effacé, mot « effacer », empreinte d'abord, ligne au journal ;
        personne effacée jamais recontactée (G5, S6).
  - [ ] 2.3-4 Seul `admin` voit Équipe, Vie privée, journaux et santé (G5).
  - [ ] 2.3-5 Le journal ne contient plus « admin » comme auteur (A8).
  - [ ] 2.3-6 `inventaire-marque` à 0, `verify` et `e2e` verts.
- **Revues :** `securite` (lot d'accès complet du chantier 2), puis `qa-agent`.
- **Accords :** plan (authentification).
- **Agents :** agent principal (Opus) ; `data-agent` (Opus) pour `0205` et `0209` ; skills `tester-dabord`, `simplify`,
  `tech-debt`.
- **Coût :** ≈ 300 k (250-400 k) · **Lignes :** ≈ +900 / −1 100 · palier moyen.

**Fin du chantier 2 :** étiquette `v0.2.0`. Point d'arrêt Camille.

### Chantier 4 — Copie de la première cliente et mise en ligne

#### Phase 4.1 — Export hebdomadaire et contrôle quotidien, dans le modèle
- **But :** une base gratuite ne se perd pas : export chiffré chaque semaine, santé vérifiée chaque jour (G7, RT8).
- **Dépôt :** Modèle.
- **Fichiers :** créés `.github/workflows/export-hebdo.yml` (`supabase db dump` → chiffré par clé publique → destination
  Q12), `.github/workflows/sante-quotidienne.yml`, route `/api/cron/battement` (Bearer `CRON_SECRET`) ; modifiés
  `src/lib/crm/aujourdhui.ts` (alerte « export en échec ou plus de 8 jours » pour l'`admin`), route de santé (battements
  `tick`, `rdv`, `export_hebdo`), `CREER-UNE-COPIE.md` du modèle (gestes à la main).
- **Migrations :** aucune (`vsw_cron_heartbeats` vient de `0111`).
- **Tests d'abord (`tester-dabord`, dates) :** battement de plus de 8 jours → alerte ; échec → alerte ; route sans
  Bearer → 401 ; le fichier n'est jamais un « artefact » de l'Action (test du workflow par lecture).
- **Critères d'acceptation :**
  - [ ] 4.1-1 L'export n'est ni envoyé par courriel, ni dans le dépôt, ni en artefact (G7, Q12).
  - [ ] 4.1-2 Un échec apparaît dans « Aujourd'hui » de l'`admin` seulement (G7).
  - [ ] 4.1-3 Le contrôle quotidien échoue si une vérification est « pas OK » (TRD § 8.5).
- **Revues :** `securite` (intégration, secrets), `qa-agent`.
- **Accords :** aucun ici (destination choisie en 4.3).
- **Agents :** agent principal (Opus) ; skills `tester-dabord`, `simplify`, `tech-debt`.
- **Coût :** ≈ 180 k (150-250 k) · **Lignes :** ≈ +350 / −0 · palier petit.

#### Phase 4.2 — Copie de la première cliente préparée (marque, modules, thème, textes)
- **But :** une copie prête à installer, à son nom, sans rien d'inventé. Chaque geste est noté : il deviendra une étape de
  la commande « nouveau client » (chantier 3).
- **Dépôts :** Première cliente (créé en poussant l'historique du modèle, ADR-4) ; Modèle lu.
- **Fichiers (Première cliente) :** `src/config/marque.ts`, `src/config/modules.ts` (B3, d'après `ONBOARDING.md` de VSW
  `[à confirmer]`), fichier de thème (palette du UI-GUIDE § 1.4, nuance foncée acceptée par écrit, UI-GUIDE V2), logo dans
  `public/marque/`, `MODELE-VERSION.json`, `CLAUDE.md` (Fiche projet), `docs/REFERENCE-PROJET.md`, `.env.exemple` ;
  textes reçus de la cliente seulement, sinon « Texte à recevoir » ; `DEMARRAGE-NOTES.md` `[nom à vérifier]` (gestes
  et durées, pour la phase 3.1).
- **Migrations :** aucune nouvelle.
- **Tests :** test de contraste du thème (paires du UI-GUIDE § 5) ; `check-rules` avec `titresReserves` = « CPA »,
  « comptable professionnel agréé » ; `inventaire-marque` à 0 (aucun reste de modèle ni de VSW).
- **Critères d'acceptation :**
  - [ ] 4.2-1 Recherche de « CPA » et « comptable professionnel » : rien (B4).
  - [ ] 4.2-2 Thème : toutes les paires ≥ AA, ou thème refusé et nuance proposée (UI-GUIDE § 1.5).
  - [ ] 4.2-3 Textes : seulement ceux reçus et approuvés par la cliente ; règles de relance éteintes tant qu'ils
        manquent (B4, S5).
  - [ ] 4.2-4 `npm run verify` vert dans la copie.
- **Revues :** `qa-agent`.
- **Accords :** création du dépôt privé de la copie de la première cliente (0 $) ; **maquette du thème** (admin + une page publique, tableau de
  contraste) validée par Camille et la cliente.
- **Agents :** agent principal (Opus) ; `ux-agent` (Opus) pour le thème et la maquette ; skills `client-onboarding`,
  `nouveau-crm`, `qa-feature`.
- **Coût :** ≈ 200 k (150-250 k) · **Lignes :** ≈ +300 / −50 · palier moyen.

#### Phase 4.3 — Base, hébergement, courriel : la première cliente en ligne
- **But :** la première cliente utilise son CRM avec deux comptes personnels (O5).
- **Dépôts :** Première cliente ; services : Supabase, Vercel, Resend, GitHub (et Google si `rendezvous` est allumé).
- **Étapes (TRD § 2.4, faites à la main et notées) :** organisation Supabase au nom de l'entreprise (à la main) →
  projet en région Canada (T10, coût affiché) → réglages d'Auth (inscriptions fermées, « Confirm email », limites,
  durée des liens) → migrations `0001`-`0209` **par Camille** → `get_advisors` → projet Vercel dans l'équipe
  `viesolution`, secrets **neufs** → clé de service copiée à la main par Camille → domaine Resend et DNS → Google Agenda :
  client OAuth **de la cliente**, pas-à-pas à la main (TRD § 2.4, étape 9), **ou** module `rendezvous` éteint dans sa
  copie si elle n'en veut pas `[à confirmer avec la cliente]` → secrets GitHub de l'export (script, « oui ») et
  adresse de connexion de la base copiée à la main par Camille (T8) → invitations des 2 comptes → courriel d'essai → essai de restauration dans un projet jetable.
- **Migrations :** toutes celles du modèle à `v0.2.0`, **appliquées par Camille seulement**.
- **Tests :** Playwright de contrôle après déploiement (connexion, Aujourd'hui, fiche, `/contact`) ; premier battement
  de l'export ; pause de la base gratuite surveillée (RT8).
- **Critères d'acceptation :**
  - [ ] 4.3-1 Deux comptes (la cliente et Camille, `admin`, Q6) se connectent avec leur double vérification ; aucun autre
        compte (B1, B2).
  - [ ] 4.3-2 `get_advisors` sans alerte ; agent `securite` OK (O5).
  - [ ] 4.3-3 Courriel d'essai reçu avec signature, adresse postale, lien de désabonnement, `List-Unsubscribe` (S6).
  - [ ] 4.3-4 Export hebdomadaire en place, premier battement vu, restauration essayée une fois (G7).
  - [ ] 4.3-5 Aucun secret de VSW réutilisé (comparaison d'empreintes).
- **Revues :** `securite` (mise en ligne), `qa-agent`.
- **Accords de Camille :** organisation Supabase et domaine (accord écrit : au nom de qui), projet Supabase (coût),
  migrations en production (appliquées par Camille), projet Vercel, plan Resend si payant, Google Agenda ou module
  `rendezvous` éteint, **secrets GitHub de l'export** (« oui »), destination de l'export (Q12), **mise en ligne**.
  Entente de sous-traitance Loi 25 signée avec la première cliente (brouillon « à faire relire », Q4) et **EFVP** faite
  et notée (transfert hors Québec : Vercel, Resend ; PRD § 5) **avant** l'entrée de vraies données.
- **Agents :** agent principal (Opus) ; skills `deploiement`, `livrer`, `client-onboarding`.
- **Coût :** ≈ 250 k (200-350 k) · **Lignes :** ≈ +100 / −0 · palier moyen.

**Fin du chantier 4 :** copie de la première cliente en ligne. Point d'arrêt Camille.

### Chantier 3 — Commande « nouveau client » et mise à jour des copies

#### Phase 3.1 — Skill `nouveau-client` et script `demarrer-projet.mjs`
- **But :** refaire en une commande, avec un « oui » à chaque création, ce qui a été fait à la main pour la première cliente.
- **Dépôt :** Méthode.
- **Fichiers :** créés `.claude/skills/nouveau-client/SKILL.md` (questions d'APP-FLOW § 5.1, une à la fois ; 14 étapes
  du TRD § 2.4), `scripts/demarrer-projet.mjs` (Node seul ; remplit `marque.ts`, `modules.ts`, thème,
  `MODELE-VERSION.json` depuis un fichier de réponses ; secrets par `crypto.randomBytes` posés par `vercel env add` et
  `gh secret set` via l'entrée standard ; état `DEMARRAGE.json` sans valeur secrète), `scripts/tests/demarrer-projet.test.mjs` ;
  modifié `CHANGELOG.md` de la Méthode. La skill vit **à la racine de Methode-Travail seulement** (I2) : rien dans
  `modele/`.
- **Migrations :** aucune.
- **Tests d'abord :** réponse manquante → « [à confirmer] » ; relance après coupure → reprise sans doublon ; aucune
  valeur secrète écrite sur disque ni affichée (recherche dans la sortie et les fichiers) ; empreintes différentes de
  celles des copies connues ; un « non » saute l'étape et la note.
- **Critères d'acceptation :**
  - [ ] 3.1-1 La commande pose les questions et ne devine jamais une coordonnée, un prix ou un texte (N1).
  - [ ] 3.1-2 Avant chaque création : quoi, où, coût mensuel estimé, puis « oui » (N3, O4).
  - [ ] 3.1-3 Reprise sans doublon (N3) ; secrets neufs jamais affichés (N4).
  - [ ] 3.1-4 Liste de contrôle finale et liste « à recevoir du client » produites (N5).
  - [ ] 3.1-5 Essai à blanc sur un client fictif : copie créée jusqu'à l'étape 1, `verify` et inventaire à 0 (N2, N5) ;
        dépôt d'essai supprimé ensuite avec accord.
- **Revues :** `securite` (secrets), `qa-agent`.
- **Accords :** création du dépôt d'essai (0 $) et sa suppression.
- **Agents :** agent principal (Opus) ; skills `tache`, `nouveau-crm`, `client-onboarding`, `simplify`, `tech-debt`.
- **Coût :** ≈ 330 k (250-400 k) · **Lignes :** ≈ +900 / −0 · palier moyen.

#### Phase 3.2 — Mise à jour des copies depuis le modèle
- **But :** une correction du modèle arrive dans une copie par une PR brouillon, sans toucher sa marque ni ses textes (O7).
- **Dépôts :** Modèle et Méthode ; essai réel sur la copie de la première cliente.
- **Fichiers :** Modèle : `scripts/comparer-modele.mjs` (adapté de `comparer-methode.mjs`, liste `A_ADAPTER`),
  `.gitattributes` (`merge=ours` sur `src/config/**`, thème, contenu, `CLAUDE.md`, `docs/`, `DEMARRAGE.json`),
  `scripts/session-start.sh` (pose le pilote), `CHANGELOG.md` (« Passer de X à Y ») ; Méthode :
  `.claude/skills/modele-a-jour/SKILL.md` (patron de `methode-a-jour`), `REGISTRE.md` ; U4 : section « remonter
  une correction » (`git cherry-pick` vers une branche du modèle).
- **Migrations :** aucune ; la PR liste les nouveaux fichiers de `supabase/migrations/` (U3).
- **Tests d'abord :** `node --test` de `comparer-modele.mjs` (fichier du client modifié des deux côtés → signalé, pas
  appliqué ; nouvelle migration listée) ; essai réel : petite correction dans le modèle → étiquette `v1.0.1` → PR
  brouillon dans la copie de la première cliente.
- **Critères d'acceptation :**
  - [ ] 3.2-1 La PR brouillon apparaît dans la copie de la première cliente avec la correction ; marque et textes inchangés (U1, U2).
  - [ ] 3.2-2 Un conflit est expliqué en mots simples, jamais résolu en silence (U1).
  - [ ] 3.2-3 Nouvelles migrations listées, à appliquer par Camille (U3).
  - [ ] 3.2-4 `MODELE-VERSION.json` avancé ; rien fusionné sans « fusionne » (U1).
- **Revues :** `revue-integration` (PR dans la copie), `qa-agent`.
- **Accords :** fusion de la PR d'essai dans la copie de la première cliente.
- **Agents :** agent principal (Opus) ; skills `methode-a-jour` (patron), `simplify`, `tech-debt`.
- **Coût :** ≈ 280 k (200-350 k) · **Lignes :** ≈ +600 / −0 · palier moyen.

**Fin du chantier 3 :** étiquette `v1.0.0` du modèle (première version « vendable »). Point d'arrêt Camille.

### Chantier 5 — Portail client (module `portail`, éteint par défaut)

#### Phase 5.1 — Règles d'accès du portail, prouvées table par table
- **But :** ouvrir au navigateur du client **ses** lignes seulement, et rien sans double vérification.
- **Dépôt :** Modèle.
- **Fichiers :** `supabase/migrations/0501_portail_acces.sql`, `0502_portail_regles.sql` (SCHEMA § 6) ;
  `tests/rls-portail/*.test.ts` (Vitest contre Supabase local, deux comptes réels) ; test statique « leçon 6 »
  `tests/portail-restrictive.test.mjs` `[nom à vérifier]`.
- **Migrations :** `0501`, `0502`.
- **Tests d'abord (`tester-dabord`, accès) :** pour **chaque** table du SCHEMA § 6.2 : client A demande une ligne de B →
  rien ; session aal1 sans appareil de confiance → 0 ligne ; membre de l'équipe → 0 ligne ; brouillon de facture
  invisible ; colonnes internes (notes, jeton public, `invited_by`) refusées ; adresse d'équipe refusée par le
  déclencheur ; le test statique échoue si une table lue par le navigateur n'a pas la politique restrictive.
- **Critères d'acceptation :**
  - [ ] 5.1-1 Test « client A / client B » présent et vert pour chaque table du portail (C3).
  - [ ] 5.1-2 Politique restrictive `mfa_session_ok()` sur chaque table lue ; test statique rouge sinon (C2, leçon 6).
  - [ ] 5.1-3 Une adresse de l'équipe ne peut pas recevoir un accès client (C1).
  - [ ] 5.1-4 Ni notes internes, ni étape, ni tâches, ni étiquettes lisibles (C3).
- **Revues :** `securite` (schéma, RLS), `qa-agent`.
- **Accords :** plan (accès et schéma).
- **Agents :** `data-agent` (Opus) ; skills `tester-dabord`, `nouveau-crm`, `simplify`, `tech-debt`.
- **Coût :** ≈ 350 k (280-450 k) · **Lignes :** ≈ +1 100 / −0 · palier moyen.

#### Phase 5.2 — Écrans et routes du portail
- **But :** le client se connecte, voit ses factures, soumissions et rendez-vous, accepte une soumission, fait une
  demande Loi 25.
- **Dépôt :** Modèle.
- **Fichiers :** créés `src/app/espace/**` (accueil, factures, soumissions, rendez-vous, mon compte, connexion,
  invitation), `src/app/api/espace/{me,factures/pdf,soumissions/accepter,demande}/route.ts`, garde `getClientPortail`,
  porte de double vérification (traduction TS de `SpaceMfaGate`), client Supabase `crm-portail` ; modifiés
  `admin-fiche` (bouton « Inviter au portail »), `src/config/modules.ts` (pages et routes du module) ;
  `e2e/portail.spec.ts` ; maquettes `maquette-*` supprimées avant la PR.
- **Migrations :** aucune nouvelle.
- **Tests d'abord :** Playwright (téléphone surtout) : invitation à usage unique, connexion + TOTP, listes, PDF fait par
  le serveur (SCHEMA D6), acceptation = **une seule** facture d'acompte même en double clic (F5), demande d'effacement → tâche
  pour l'`admin` (C6) ; module éteint → `/espace` en 404 et bouton absent (C7) ; membre sur `/espace` → « Cet espace
  est réservé aux clients ».
- **Critères d'acceptation :**
  - [ ] 5.2-1 Invitation depuis la fiche seulement, lien à usage unique, jamais de mot de passe envoyé (C1).
  - [ ] 5.2-2 Double vérification obligatoire, appareil de confiance 30 jours (C2, Q10).
  - [ ] 5.2-3 Factures (PDF, solde) et soumissions (accepter) du client seulement (C3, F6) ; rendez-vous (C4, R4).
  - [ ] 5.2-4 Coordonnées et demandes d'accès ou d'effacement passent par le serveur (C6).
  - [ ] 5.2-5 Module éteint : `/espace` en 404, bouton absent (C7) ; logo du client seul (UI-GUIDE V5).
- **Revues :** `securite` (portail complet), `qa-agent`.
- **Accords :** plan de la phase (porte de double vérification du portail = accès : accord avant la première ligne) ;
  **maquettes validées par Camille** avant le code.
- **Agents :** `ux-agent` (Opus) pour les écrans ; agent principal (Opus) pour les routes ; skills
  `web-design-guidelines`, `vercel-react-best-practices`, `nouveau-crm`, `simplify`, `tech-debt`.
- **Coût :** ≈ 480 k (380-600 k) · **Lignes :** ≈ +2 000 / −50 · palier moyen.

#### Phase 5.3 — Revue finale et (sur décision) allumage chez un client — **reportée**
- **Reportée (décision I1, 2026-11-30)** jusqu'à ce qu'un client demande le portail ; elle se fera alors chez ce
  client (la copie de la première cliente, ou une autre).
- **But :** prouver le portail sur une vraie base avant de l'allumer chez un client.
- **Dépôts :** Modèle (étiquette `v1.1.0`) ; copie du client qui le demande (PR de mise à jour par `modele-a-jour`).
- **Étapes :** revue `securite` ciblée (T9 : session dans le navigateur à revoir), `get_advisors`, tests A/B rejoués
  contre la base de ce client ; si Camille et le client le veulent : `portail: true` dans sa copie.
- **Migrations :** `0501`, `0502` sur la base de ce client, **par Camille**.
- **Critères d'acceptation :**
  - [ ] 5.3-1 `securite` et `get_advisors` sans alerte avant d'allumer (PRD § 4.7, dernier critère).
  - [ ] 5.3-2 Mise à jour arrivée dans la copie du client par PR brouillon (PRD U1).
- **Revues :** `securite`, `revue-integration`, `qa-agent`.
- **Accords :** migrations en production ; allumage du portail chez ce client (décision distincte).
- **Agents :** agent principal (Opus) ; skills `modele-a-jour`, `deploiement`.
- **Coût :** ≈ 150 k (100-200 k) · **Lignes :** ≈ +50 / −0 · palier petit.

---

## 3. Tableau récapitulatif

| Phase | Dépôt | Coût central | Palier | Dépend de | Migrations |
|---|---|---|---|---|---|
| 1.1 Dépôt et interrupteurs | Modèle | 250 k | moyen | — | — |
| 1.2 Marque à zéro, thème | Modèle | 300 k | moyen | 1.1 | — |
| 1.3 Base de zéro en CI | Modèle | 280 k | moyen | 1.1 | 0001-0022, 0110, 0201, 0204, 0206 |
| 2.1 Briques et garde | Modèle | 450 k | moyen | 1.2, 1.3 | 0101, 0103, 0105-0109, 0111, 0202, 0203 |
| 2.2 Écrans d'entrée, Équipe | Modèle | 400 k | moyen | 2.1 | — |
| 2.3 Connecteur, Vie privée, retraits | Modèle | 300 k | moyen | 2.2 | 0205, 0209 |
| 4.1 Export et santé | Modèle | 180 k | petit | 2.1 | — |
| 4.2 Copie de la première cliente préparée | Première cliente | 200 k | moyen | 2.3, 4.1 | — |
| 4.3 Première cliente en ligne | Première cliente | 250 k | moyen | 4.2 | toutes (Camille) |
| 3.1 Commande « nouveau client » | Méthode | 330 k | moyen | 4.3 | — |
| 3.2 Mise à jour des copies | Modèle, Méthode | 280 k | moyen | 4.3 | — |
| 5.1 Règles d'accès du portail | Modèle | 350 k | moyen | 2.3 | 0501, 0502 |
| 5.2 Écrans du portail | Modèle | 480 k | moyen | 5.1 | — |
| 5.3 Revue et allumage (**reportée**, I1) | Modèle, copie du client | 150 k | petit | 5.2, 3.2 | 0501, 0502 (Camille) |
| **Total chantiers 1-5** | | **≈ 4,2 M** (3,3-5,4 M), accepté (I1), dont 150 k de 5.3 reportés | **gros** | | |

Graphe : `1.1 → {1.2 ∥ 1.3} → 2.1 → {2.2 ∥ 4.1} → 2.3 → 4.2 → 4.3 → {3.1 ∥ 3.2} → 5.1 → 5.2 → 5.3`
(5.1 pourrait démarrer dès 2.3 ; on le garde après le chantier 3 pour suivre l'ordre du BRIEF).

## 4. Total comparé au BRIEF — ⚠ écart au-delà de 50 %

| | BRIEF | Ce plan |
|---|---|---|
| Chantier 1 | 0,4-0,6 M | 0,83 M |
| Chantier 2 | 0,3-0,5 M | 1,15 M |
| Chantier 4 | 0,3-0,5 M | 0,63 M |
| Chantier 3 | 0,3-0,5 M | 0,61 M |
| Chantier 5 | 0,6-1 M | 0,98 M |
| **Chantiers 1-5** | **1,9-3,1 M** | **≈ 4,2 M (3,3-5,4 M)** |
| Chantier 0 (fait) | 0,4-0,7 M | coût réel à noter au suivi |

**Pourquoi plus cher (≈ +35 % sur le haut de la fourchette du BRIEF, ≈ +70 % sur son milieu) :**
1. **14 sessions au lieu de 5.** Le BRIEF comptait « une session par chantier » ; les chantiers 1, 2 et 5 ne tiennent pas
   dans une session sûre (et chaque phase doit rester sous 1 M). Chaque session a un coût fixe (lecture du contexte,
   `simplify`, `tech-debt`, `qa-agent`, livraison) d'environ 80 à 120 k : ≈ 1,3 M au total.
2. **Travail découvert par le TRD et le SCHEMA, absent du BRIEF :** garde sur 39 routes, navigations sans en-tête (RT2),
   connecteur par membre (Q14), base de zéro et tests « client A / client B » sur Supabase local (T2), registre IA (RT5),
   export et contrôle quotidien (G7, phase 4.1), quatre interrupteurs neufs (T3).
3. Le chantier 2 porte presque tout le risque de sécurité : trois revues `securite` au lieu d'une.

**Leviers pour réduire, au choix de Camille :** (a) fondre 4.1 dans 2.3 (−≈ 80 k, mais une PR plus lourde) ; (b) reporter
la phase 5.3 à la demande réelle d'un client (−150 k maintenant) — **appliqué (I1, 2026-11-30)** ; (c) reporter U4 (remonter une correction) de la 3.2
(−≈ 40 k). Ne **pas** réduire les tests d'accès ni les revues `securite`.

## 5. Ce qui peut tourner en parallèle (au plus 2 agents)

| Paire | Pourquoi c'est sans risque |
|---|---|
| 1.2 (`ux-agent` + principal, `src/`) ∥ 1.3 (`data-agent`, `supabase/`) | Fichiers disjoints ; 1.3 vide les semences, 1.2 les textes du code |
| 2.2 (`ux-agent`, écrans) ∥ 4.1 (principal, workflows et cron) | Seul point commun possible : `aujourdhui.ts` (4.1), que 2.2 ne touche pas ; listes de fichiers comparées avant de lancer |
| 3.1 (Méthode) ∥ 3.2 (Modèle) | Fichiers disjoints : depuis I2, 3.1 ne touche plus aucun `REGISTRE.md` ; listes de fichiers comparées avant de lancer |

Tout le reste est en série. Deux branches parallèles = `revue-integration` avant la fusion de la seconde.

## 6. Points d'arrêt où Camille valide

1. **Avant chaque chantier** (palier gros) : accord sur le coût du chantier.
2. **Avant la première ligne** des phases 2.1, 2.2, 2.3, 5.1, 5.2 (authentification, accès, schéma ; 2.2 :
   invitations ; 5.2 : porte du portail).
3. **Maquettes** : 2.2 (entrée, Équipe, Mon compte, états), 4.2 (thème de la première cliente, avec elle), 5.2 (portail).
4. **Créations de comptes et frais** : dépôt `CRM-Modele` (1.1), dépôt de la copie de la première cliente (4.2),
   organisation et projet Supabase, domaine, projet Vercel, plan Resend s'il est payant, secrets GitHub de l'export
   (4.3), dépôt d'essai (3.1).
5. **Migrations en production** : 4.3 (toutes) et 5.3 (`0501`, `0502`) — **appliquées par Camille seulement**.
6. **Mise en ligne de la copie de la première cliente** (4.3), après l'entente de sous-traitance Loi 25, l'EFVP et
   `securite` OK.
7. **Fusion** de chaque PR (« fusionne ») ; **allumage du portail** chez un client (5.3).

## 7. Risques et parades (retour arrière)

| Risque | Parade | Retour arrière |
|---|---|---|
| Migrations VSW reprises sans relecture complète (RT12) | Base de zéro en CI dès 1.3 ; `SCHEMA.md` § 10 relevé en 1.3 | Aucune base en ligne avant 4.3 : on corrige le fichier |
| Navigations sans en-tête cassées par les comptes (RT2) | Liens de 60 s + un test Playwright chacun (2.2) | Branche non fusionnée tant que les tests sont rouges |
| Table du portail ouverte par erreur (RT7) | Test statique + tests A/B + `securite` + `get_advisors` ; portail éteint par défaut | `portail: false` ; retour arrière écrit en tête de `0502` |
| Jeton de session volé par script (RT10, T9) | CSP stricte vérifiée en 2.1 ; réexaminée en 5.3 | Passage à `@supabase/ssr` = nouvelle décision |
| Base gratuite mise en pause, aucune sauvegarde (RT8) | Contrôle quotidien, export hebdomadaire, restauration essayée (4.3) | Base payante pour ce client (accord) |
| Offre Vercel : rappels toutes les 5 min refusés (RT3, T7) | Vérifié en 1.1 ; sinon fondus dans le passage horaire | `vercel.json` |
| Fusion du modèle qui écrase un fichier du client (RT9) | `merge=ours`, `comparer-modele.mjs`, PR brouillon | Fermer la PR, rien n'est fusionné seul |
| Coût qui dérape | Coût réel noté à la fin de chaque phase ; ⚠ dit dès 50 % d'écart | Arrêt net, état écrit (règle de limite d'usage) |
| Copie suivante > 300 k (RT13, O6) | Commande + liste de contrôle ; coût réel noté | Ajuster la commande à la copie suivante |

## 8. Non fait / hors plan

- **A12 / Q3** : passage du CRM de VSW aux comptes personnels — après la copie de la première cliente, chantier à
  part ; d'abord vérifier les réglages d'Auth de CSF (SCHEMA D3, TRD RT14).
- **C5** : documents dans le portail (stockage ouvert au public) — 2e étape, règles du stockage testées à part.
- **U5** (comparaison hebdomadaire de toutes les copies), **N6** (fiche du client dans le CRM de VSW, étape facultative
  non testée ici), **P5** (prospects ajoutés chaque matin par le connecteur).
- **S10 / S11** : anglais et modules éteints (avis, blogue, événements, clavardage) gardés éteints, vérifiés seulement
  par le test des interrupteurs.
- **G2** (Réglages › Marque) : non planifié ; **G3** (Réglages › Modules, lecture) : à glisser en 1.1 s'il reste du budget.
- **Mesure O6** (≤ 300 k et ≤ 1 journée) : se fera sur la **copie suivante** après celle de la première cliente, pas dans ce plan.
- Entente de sous-traitance Loi 25 (Q4) : brouillon par Claude, relecture par un avocat `[à confirmer : qui]` — hors code,
  mais bloquante pour 4.3. Registre des incidents : tenu par Camille, hors code.
- Option 2 (`tenant_id`) et option 3 : non construites (BRIEF § 6).

## 9. À trancher (court)

**Décidé le 2026-11-30 : Camille a dit « oui à tout »** — I1 et I2 sont des décisions.

| # | Question | Décision (2026-11-30) |
|---|---|---|
| I1 | L'écart de coût (≈ 4,2 M contre 1,9-3,1 M au BRIEF) est-il accepté, ou un levier du § 4 est-il appliqué ? | **Décidé le 2026-11-30 :** coût accepté, ≈ 4,2 M (3,3-5,4 M) ; levier (b) appliqué : la phase 5.3 est reportée jusqu'à ce qu'un client demande le portail |
| I2 | Où vit la skill `nouveau-client` : à la racine de Methode-Travail ou dans `modele/` (recopiée dans chaque projet) ? | **Décidé le 2026-11-30 :** racine de Methode-Travail seulement (elle ne sert qu'à Camille, jamais dans une copie) ; la phase 3.1 ne modifie plus `modele/.claude/skills/REGISTRE.md` |
