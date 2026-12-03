# TRD — CRM modèle (architecture technique)

**Date :** 2026-11-30 · **Sources :** `BRIEF.md`, `PRD.md` (Q1-Q16 décidées), `APP-FLOW.md`, `SCHEMA.md` (D1-D7
décidées) ; code lu en lecture seule dans le clone du CRM de Vie Solution Web (VSW) : `src/lib/admin-auth.ts`,
`src/config/modules.ts`, liste de `src/lib/` et `src/app/api/`, `vercel.json`, `package.json` ; kit TS
(`kits/crm/ts/BRIQUE.md`, `package.json`, `src/lib/auth/team-session.ts`) ; `modele/scripts/comparer-methode.mjs`
et la skill `methode-a-jour`. · **Rédigé par :** agent `solution-architect` (étape 6 de `nouveau-projet`) ·
**État :** à valider par Camille

Comment lire : les explications sont en français simple ; les noms entre `accents graves` sont des noms techniques
(fichiers, tables, variables) pour Claude et les agents. Ce qui n'a pas été vérifié dans le code est marqué
**[à vérifier au chantier N]**. Aucun secret, aucun identifiant de projet, aucune donnée personnelle ici.

---

## 0. Vue d'ensemble en une image

```
 Visiteur ─▶ pages publiques (/contact, /rdv, /soumission/<jeton>) ─▶ routes /api/* (serveur)
 Équipe   ─▶ /admin (navigateur) ──jeton de session──▶ /api/admin/* ─▶ garde (compte, rôle, double vérif.)
 Client   ─▶ /espace (navigateur) ──lecture directe, règles d'accès de la base──▶ Supabase (tables du portail)
 Vercel Cron (chaque heure) ─▶ /api/cron/tick ─▶ moteur des relances, factures, IA, conservation
 GitHub Actions (chaque semaine) ─▶ export chiffré de la base + contrôle de santé
 Claude (connecteur MCP) ─▶ /api/mcp ─▶ une clé par membre, au rôle du membre, aucun envoi
```

**Une copie = un dépôt GitHub privé + une base Supabase à elle + un projet Vercel + un domaine d'envoi Resend.**
Rien n'est partagé entre deux clients, sauf le code du modèle d'où ils viennent.

### 0.1 D'où vient chaque partie du dépôt modèle `CRM-Modele`

| Dossier | Contenu | Origine |
|---|---|---|
| `src/app/(fr)/admin/`, `src/app/api/admin/*` | Admin (une page, vues du menu) et ses routes | **VSW**, garde remplacée (§ 6.1) |
| `src/app/admin/connexion/**`, `/admin/invitation`, `/admin/mot-de-passe` | Écrans d'entrée de l'équipe | **Neuf**, sur les briques du kit |
| `src/app/espace/**`, `src/app/api/espace/*` | Portail client (chantier 5) | **Neuf**, d'après la brique JS « espaces par rôle » traduite |
| `src/app/(fr)/contact`, `/rdv`, `/soumission`, `/api/desabonnement`, `/api/formulaires`, `/api/rdv/*` | Pages et routes publiques gardées | **VSW** |
| `src/lib/crm/`, `src/lib/facturation/`, `src/lib/appels/`, `src/lib/prospection/`, `src/lib/agenda*.ts`, `src/lib/rdv-*.ts`, `src/lib/mcp/` | Moteur, fiches, factures, poste d'appel, agenda, connecteur | **VSW** (texte neutre, marque lue dans `marque.ts`) |
| `src/lib/auth/`, `src/lib/authz/`, `src/lib/audit/`, `src/lib/privacy/`, `src/lib/health/`, `src/lib/api/` (verrou, limites), `src/lib/archivage/`, `src/test-support/` | Comptes, rôles, double vérification, journaux, Loi 25, santé | **Kit TS** (`kits/crm/ts/src/lib/`), copié tel quel puis adapté aux tables `vsw_` (SCHEMA D1) |
| `src/lib/admin-auth.ts`, `src/lib/admin/mfa.ts`, `src/lib/admin/mfa-store.ts` | Code partagé + TOTP maison | **VSW, retiré** au chantier 2 (§ 6.1) |
| `src/config/marque.ts` | Nom, signataire (« il » / « elle »), coordonnées, couleurs, logo, préfixe des outils du connecteur, titres réservés | **VSW** (lots 1, 2, 4, 7) + champs neufs |
| `src/config/modules.ts` | Interrupteurs des modules | **VSW** + interrupteurs neufs (§ 1.2) |
| `src/config/ia.ts` | Registre des tâches IA (§ 3) | **Neuf** (regroupe des constantes dispersées chez VSW) |
| `src/components/vsw/*`, `src/app/vsw.css` | Composants et jetons du thème | **VSW** (noms gardés, Q5) ; thème par copie (lot 6) |
| `supabase/migrations/` | Une seule suite numérotée (`00xx` VSW, `01xx` kit, `02xx` modèle, `05xx` portail) | Voir `SCHEMA.md` § 7 |
| `tests/` (`node --test`), `src/**/*.test.ts` (Vitest), `e2e/` (Playwright) | Tests | VSW + kit + neuf (§ 8) |
| `scripts/` | `check-rules.mjs`, `inventaire-marque.mjs`, `comparer-modele.mjs` (neuf), contrôles de la méthode | VSW + neuf |
| `MODELE-VERSION.json` | Version du modèle d'où vient la copie (§ 2.5) | **Neuf** |
| `.github/workflows/` | Vérification, base de zéro, export hebdomadaire | VSW + neuf |

Retirés du modèle : module **stagiaires** (Q8 : pages, routes `/api/admin/stagiaires`, `/api/convention`,
`src/lib/stagiaires/`, outils du connecteur), contenu de VSW (`src/content/blog/*.md`, `src/lib/metiers.ts` vidé,
`src/lib/facturation/logo-vsw.ts`), ancien design (`src/components/{home,landing,chatbot,forms,layout}`,
`_archive_old_design/`) [à vérifier au chantier 1 : qu'aucune page gardée n'importe l'ancien design].

---

## 1. Interface

### 1.1 Pile et écrans
- **Next.js 16 (App Router, Turbopack), React 19, TypeScript `strict`, Tailwind 4**, comme VSW. Formulaires :
  `react-hook-form` + `zod` (déjà là). Icônes `lucide-react`. PDF : `pdf-lib` (déjà là).
- **Pas de shadcn/ui** (contrairement au gabarit du rôle) : le design de VSW (`vsw.css`, jetons oklch, thème clair par
  défaut, sombre en option) est repris tel quel. Ajouter shadcn serait une dépendance et un second design.
- **Thème par copie** (PRD M5) : couleurs, polices et logo viennent de `marque.ts` et de jetons CSS ; aucun composant
  ne porte une couleur en dur (règle `check-rules` existante, contraste ≥ 4,5:1, leçon 17).
- **Langues** : français québécois par défaut ; anglais = module `anglais` (pages `/en`, admin en français). Pas
  d'espagnol (le gabarit du rôle le mentionne ; rien ne le demande ici).
- Écrans : inventaire complet dans `APP-FLOW.md` § 1. États communs (chargement, vide, erreur, refus, module éteint,
  session expirée) : `APP-FLOW.md` § 2, réalisés par un seul composant d'état réutilisé partout.

### 1.2 `src/config/modules.ts` — interrupteurs
Le fichier de VSW reste la **seule** porte d'un module (pages → 404, routes → `modules-api.ts`, menu, onglets, passage
horaire, outils du connecteur). Changements :

| Interrupteur | État dans le modèle | Ce qu'il éteint | Décision |
|---|---|---|---|
| `rendezvous` (**neuf**) | allumé | `/rdv`, `/api/rdv/*`, `/api/cron/rdv`, onglet Rendez-vous, Réglages › Agenda, étapes du tick liées | Q9 |
| `appels` (**neuf**) | allumé | Poste d'appel et de prospection, `/api/admin/appels*`, `/api/admin/prospection`, étape `prospection` du tick, outils `*_poste_appel`, `*_noter_appel`, `*_prospection` | T3 |
| `portail` (**neuf**) | **éteint** | `/espace/**`, `/api/espace/*`, bouton « Inviter au portail » | PRD C7, T3 |
| `ia` (**neuf**) | **éteint** | « Rédiger avec l'IA », moteur IA, agent de suivi, résumés, aide aux soumissions, étape `moteur_ia` du tick | PRD S9, T3 |
| `facturation`, `soumissions` | allumés | inchangé ; `soumissions` exige `facturation` (`modulesEffectifs`) | — |
| `anglais`, `blogue`, `avis`, `evenements`, `clavardage` | **éteints** | inchangé | Q8 |
| `stagiaires` | **retiré** du fichier | — | Q8 |

`modulesEffectifs` ajoute : `portail` exige `facturation` **ou** `rendezvous` (sinon le portail serait vide) ;
`ia` sans `ANTHROPIC_API_KEY` = indisponible (bouton grisé « IA non configurée »). Un test par interrupteur prouve que
tout disparaît (`tests/modules.test.mjs`, étendu).

### 1.3 `src/config/marque.ts`
Champs ajoutés aux lots déjà faits : `signataire.genre` (`'il' | 'elle'`, PRD M7), `prefixeOutils` (préfixe des
outils du connecteur, Q5, ex. `cliente_`), `nomApplicationAuth` (nom affiché dans l'application d'authentification ;
alimente `MFA_ISSUER`), `titresReserves` (liste lue par `check-rules`, ex. « CPA »), `fuseau` (`America/Toronto` par
défaut [à vérifier au chantier 1 : nom utilisé par VSW]). Aucun texte inventé : un champ vide affiche « Texte à
recevoir » ou « [à confirmer] ».

---

## 2. Orchestration

### 2.1 Routes de l'application
- **Admin** : les routes `/api/admin/*` de VSW sont gardées (39 fichiers `route.ts` relevés), chacune passe par la
  garde unique du § 6.1. Retirées : `/api/admin/login`, `/api/admin/mfa`, `/api/admin/logout` (remplacées),
  `/api/admin/stagiaires`. Ajoutées : `/api/admin/me`, `/api/admin/session` (connexion avec verrou),
  `/api/admin/mfa/{inscrire,verifier,secours,appareils}`, `/api/admin/equipe`, `/api/admin/vie-privee`,
  `/api/admin/journaux`.
- **Public** : `/api/formulaires`, `/api/rdv/creneaux`, `/api/rdv/reserver`, `/api/soumission`, `/api/desabonnement`,
  `/api/courriels/entrant`, `/api/visite`, `/api/csp-rapport` (VSW). Retirée : `/api/convention`. Gardées mais
  éteintes avec leur module : `/api/chat`, `/api/avis`, `/api/evenements/*`.
- **Portail** (ch. 5) : `/api/espace/me`, `/api/espace/factures/pdf`, `/api/espace/soumissions/accepter`,
  `/api/espace/demande` (accès / effacement → tâche pour l'`admin`).
- **Connecteur** : `/api/mcp` et `/api/mcp/oauth/*` (VSW), adaptés aux clés par membre (§ 6.3).
- **Planifiées** : `/api/cron/tick`, `/api/cron/rdv` (§ 2.2) et `/api/cron/battement` (fin de l'export hebdomadaire,
  § 8.4), toutes avec `Bearer <CRON_SECRET>`.
- **Portail, côté équipe** (ch. 5) : « Inviter au portail » depuis la fiche (PRD C1) et mise à jour des coordonnées
  du client (PRD C6, par le Serveur) ; noms des routes `[à confirmer au chantier 5]`.

### 2.2 Tâches planifiées
| Tâche | Où | Fréquence | Remarque |
|---|---|---|---|
| Passage horaire `/api/cron/tick` | `vercel.json` (VSW : minute 20 de chaque heure) | 1 h | Relances, factures du 1er, rappels, soumissions expirées, IA, prospection, conservation, purge des compteurs (kit `purgeSharedCounters`) ; verrou `vsw_claim_job_lock` ; battement `vsw_cron_heartbeats` (`tick`) |
| Rappels de rendez-vous `/api/cron/rdv` | `vercel.json` (VSW : toutes les 5 min) | 5 min | Module `rendezvous` ; battement `rdv`. **Voir risque RT3** (offre Vercel) |
| Export de la base | GitHub Actions de la copie | 1 semaine | § 8.4 ; battement `export_hebdo` |
| Contrôle de santé | GitHub Actions de la copie | 1 jour | Appelle la route de santé ; un échec envoie le courriel d'échec de GitHub à Camille (§ 8.5) |

Toutes les routes planifiées exigent `Authorization: Bearer <CRON_SECRET>` (kit `authorizeCronRequest`). Pas de file
d'attente ni de fonction Edge : le volume d'une petite entreprise ne le justifie pas.

### 2.3 Courriels sortants et entrants
Resend par `fetch` (kit `email/envoi.ts`, VSW `src/lib/crm/envoi.ts`) : un seul chemin d'envoi qui refuse sans adresse
postale, sans lien de désabonnement, vers une adresse désabonnée ou effacée, ou avec « Texte à recevoir » dans le
corps. En-tête `List-Unsubscribe` + `List-Unsubscribe-Post`. Entrants : `/api/courriels/entrant` (VSW) [à vérifier au
chantier 1 : mécanisme de réception et son secret].

### 2.4 Commande « nouveau client » (chantier 3)
**Constat :** `demarrer-projet.mjs` **n'existe pas encore** dans Methode-Travail : il est à écrire (chantier 3).

Deux pièces, dans Methode-Travail :
1. **Skill `nouveau-client`** (`.claude/skills/nouveau-client/SKILL.md`) : pose les questions de `APP-FLOW.md` § 5.1
   une à la fois, résume, puis déroule les étapes ci-dessous ; avant **chaque** création, affiche *quoi*, *où*, *coût
   mensuel estimé*, et attend « oui ». « Non » → étape sautée et notée.
2. **Script `scripts/demarrer-projet.mjs`** (Node seul, sans dépendance, même style que `comparer-methode.mjs`) : ce
   qui est mécanique et doit rester hors de la conversation — remplir `marque.ts`, `modules.ts`, thème et
   `MODELE-VERSION.json` à partir d'un fichier de réponses ; **générer les secrets** (`crypto.randomBytes`) et les
   poser directement dans Vercel par l'outil en ligne de commande `vercel env add` (valeur par l'entrée standard),
   **jamais affichés ni écrits sur disque** ; tenir l'état d'avancement pour la reprise.

**État et reprise :** fichier `DEMARRAGE.json` dans la copie (étapes faites, noms des ressources, aucune valeur
secrète). Relancer la commande lit ce fichier et reprend à la première étape non faite ; chaque étape vérifie d'abord
si la ressource existe déjà (aucun doublon, PRD N3).

| # | Étape | Par qui | Accord de Camille |
|---|---|---|---|
| 1 | Dépôt privé `<client>-crm` créé, historique du modèle poussé (§ 2.5), configuration remplie, première PR brouillon | `gh` (déjà configuré) + script | « oui » avant la création (0 $) |
| 2 | Organisation Supabase **au nom du client** (transférable) | **À la main** (le connecteur Supabase ne crée pas d'organisation) [à vérifier au chantier 3] | — |
| 3 | Projet Supabase (région Canada recommandée, § 7) | Connecteur Supabase (`get_cost` puis `confirm_cost`, `create_project`) | « oui » avec le coût affiché |
| 4 | Réglages d'Auth : inscriptions publiques fermées, « Confirm email » activé, limites de débit, durée des liens d'invitation | **À la main**, liste à cocher | — |
| 5 | Migrations installées dans l'ordre, puis `get_advisors` (sécurité et performance) | **Par Camille seulement** (SQL en production) ; Claude prépare la liste des fichiers dans l'ordre, puis vérifie (`get_advisors`, lecture) | Camille les applique lui-même |
| 6 | Projet Vercel relié au dépôt, équipe de Camille ; variables **neuves** (script) ; domaine s'il y en a un | Connecteur Vercel + script | « oui » (coût marginal affiché) |
| 7 | Clé de service Supabase copiée dans Vercel | **À la main** par Camille (tableau de bord → `vercel env add`) ; jamais dans la conversation | — |
| 8 | Domaine d'envoi Resend ; lignes DNS (SPF, DKIM, DMARC) à poser chez le registraire | **À la main** (aucun connecteur Resend) ; Claude donne les lignes à copier | « oui » si un plan payant est nécessaire |
| 9 | Google Agenda (module) : client OAuth **du client** | **À la main**, pas-à-pas | — |
| 10 | Clé IA (module `ia`) : espace de travail Anthropic du client + limite de dépense (§ 3.3) | **À la main** | « oui » avec le plafond |
| 11 | Comptes de l'équipe : invitations | Admin de la copie | une confirmation pour la liste |
| 12 | Export hebdomadaire et contrôle de santé : secrets GitHub de la copie | Script (`gh secret set`, valeur par l'entrée standard) pour les secrets générés ; **adresse de connexion de la base copiée à la main par Camille** (T8), jamais dans la conversation | « oui » |
| 13 | Fiche du client dans le CRM de VSW (facultatif) | Connecteur de VSW, aperçu puis « confirme » | « confirme » |
| 14 | Liste de contrôle et liste « à recevoir du client » | Skill | — |

Liste de contrôle finale (PRD N5) : `npm run verify`, inventaire de la marque à 0, recherche des titres réservés,
`get_advisors` sans alerte, courriel d'essai reçu (signature, pied LCAP, lien), agent `securite`, premier battement
de l'export. Les secrets générés sont comparés par **empreinte** à ceux des autres copies connues (aucun repris,
PRD N4) ; les empreintes vivent dans `DEMARRAGE.json`, jamais les valeurs.

### 2.5 Mise à jour des copies depuis le modèle (chantier 3)
**Principe retenu (ADR-4) : les copies partagent l'historique Git du modèle.**
- Le modèle `CRM-Modele` démarre avec **un historique neuf** (un premier commit), sans l'historique de VSW (qui
  contient des noms, des textes et des choix propres à VSW).
- Chaque version du modèle est une **étiquette** (`v1.0.0`, …) et une section du `CHANGELOG.md` du modèle, avec
  « Passer de X à Y » (nouvelles migrations, nouvelles variables, gestes à la main) — même forme que la méthode.
- Une copie est créée en poussant l'historique du modèle dans un dépôt privé neuf (pas un « fork » ni un
  « template » GitHub, qui perd l'historique). `MODELE-VERSION.json` note : version, étiquette, date.
- **Mettre à jour une copie** = branche `modele-vX.Y.Z` dans la copie, `git merge` de l'étiquette du modèle, PR
  brouillon. Les fichiers propres au client (`src/config/**`, thème, contenu, textes approuvés, `CLAUDE.md`,
  `docs/`, `DEMARRAGE.json`) sont protégés par `.gitattributes` (`merge=ours`, pilote posé par
  `scripts/session-start.sh`) : une modification du modèle sur ces fichiers est **signalée** dans la PR, jamais
  appliquée en silence.
- **Script `scripts/comparer-modele.mjs`** (adapté de `comparer-methode.mjs`, Node seul, lecture seule) : avant la
  fusion, résume en mots simples « N corrections, M nouvelles migrations, fichiers en conflit » ; liste
  `A_ADAPTER` = chemins propres au client. Sert aussi à PRD U4 (remonter une correction d'une copie vers le modèle, par
  `git cherry-pick` sur une branche du modèle).
- **Migrations** : la PR liste les nouveaux fichiers de `supabase/migrations/` ; Camille les applique (jamais la CI).
- Skill **`modele-a-jour`** (sur le patron de `methode-a-jour`) : lire la version, lire le CHANGELOG entre les deux,
  comparer, plan, « oui », fusion, `npm run verify`, PR brouillon ; « fusionne » de Camille → version avancée.

---

## 3. Modèle (IA)

### 3.1 Registre des tâches IA
Chez VSW, chaque tâche IA a son modèle et son plafond quotidien dans son propre fichier (`MODELE_*`, `PAR_JOUR_*`
relevés dans 9 fichiers). Le modèle les regroupe dans **`src/config/ia.ts`** : une ligne par tâche (clé, modèle,
plafond par jour, module requis, sortie = brouillon). Le code de chaque tâche lit ce registre ; un test vérifie que
chaque appel à l'API passe par une tâche du registre.

| Tâche | Fichier VSW | Modèle (VSW) | Plafond/jour (VSW) | Coût estimé par appel* |
|---|---|---|---|---|
| « Rédiger avec l'IA » (courriel depuis la fiche) | `api/admin/courriels/suggestion` | `claude-haiku-5-5` | [à vérifier au ch. 1] | ≈ 0,006 $ US |
| Courriel après l'appel | `lib/appels/courriel-ia.ts` | `claude-haiku-5-5` | kit `APPEL_EMAIL_DAILY_RULE` | ≈ 0,005 $ US |
| Moteur IA horaire (propositions) | `lib/crm/moteur-ia-regles.ts` | `claude-haiku-5-5` | 40 | ≈ 0,008 $ US |
| Agent de suivi | `lib/crm/agent-suivi-ia.ts` | `claude-haiku-5-5` | 40 | ≈ 0,007 $ US |
| Résumé de fiche | `lib/crm/resume-ia.ts` | `claude-haiku-5-5` | [à vérifier au ch. 1] | ≈ 0,005 $ US |
| Aide à la soumission | `lib/facturation/soumissions-ia.ts` | `claude-haiku-5-5` | 30 | ≈ 0,008 $ US |
| Clavardage du site, référence d'avis | `api/chat`, `avis-reference-serveur.ts` | `claude-haiku-5-5` | — | modules éteints |

\* Hypothèse : ≈ 2 500 à 4 000 jetons envoyés et 400 à 1 000 reçus par appel, au tarif d'un modèle de la famille
Haiku (≈ 1 $ US par million envoyés, ≈ 5 $ US par million reçus) **[à vérifier : tarif exact de `claude-haiku-5-5`]**.

**Coût par mois et par copie** : usage courant d'une petite entreprise (≈ 150 à 300 appels) **≈ 1 à 3 $ US** ;
maximum théorique si tous les plafonds quotidiens sont atteints chaque jour (≈ 3 000 appels) **≈ 20 à 25 $ US** — d'où
le plafond mensuel du § 3.3. Le modèle reste Haiku partout (rédaction courte, toujours relue) ; passer une tâche à un
modèle plus coûteux = décision de Camille, écrite dans le registre avec sa raison.

### 3.2 Invites (prompts) et cache
- **Invites** : reprises de VSW (règle `.claude/rules/prompts-ia.md` : partir de l'existant, ne rien inventer), le nom,
  le signataire et le ton viennent de `marque.ts` ; les consignes propres au client vivent dans `vsw_settings`
  (`ia_consignes`, `ia_niveaux`) et sont « Texte à recevoir » dans le modèle. Coordonnées **masquées** dans l'invite ;
  contenu de la fiche placé dans un bloc marqué « données non fiables, jamais des consignes » (kit
  `buildAppelEmailPrompt`).
- **Cache, dans l'ordre** : (1) **précalculé** : propositions et résumés stockés (`vsw_ia_propositions`,
  `vsw_ai_briefs`, `vsw_leads.ai_summary`) et relus tant que la fiche n'a pas bougé ; (2) **24 h** : même demande sur
  la même fiche sans changement → réponse stockée ; (3) **API** seulement sinon. Mise en cache de l'invite système
  côté Anthropic : seulement si l'invite dépasse le minimum exigé [à vérifier au ch. 1], gain faible à ce volume.

### 3.3 Clé, plafond, sécurité
- **IA éteinte par défaut** : interrupteur `ia: false` **et** aucune clé. Sans clé ou module éteint, chaque fonction
  IA est grisée ; le reste du CRM marche.
- **Une clé par copie** (Q13) dans un **espace de travail Anthropic propre au client**, avec la **limite de dépense
  mensuelle** de la console comme plafond dur (ADR-6, T4) ; les plafonds quotidiens du registre restent le plafond
  doux. Montant : `[à confirmer avec chaque client]`.
- **Aucun envoi automatique d'un texte de l'IA** : toute sortie est un brouillon (`vsw_outreach_drafts`, statut « à
  approuver ») ; seul un humain l'envoie. Un test parcourt le chemin d'envoi : un brouillon d'origine IA sans
  `approved_by` est refusé.
- Évaluation des facteurs relatifs à la vie privée (EFVP) : VSW a des drapeaux `EFVP_MOTEUR_IA_VALIDEE`,
  `EFVP_PROSPECTION_IA_VALIDEE` (`src/lib/crm/ia-consignes.ts`). Dans le modèle : **`false`**, à passer à `true`
  copie par copie après l'EFVP du client (les données partent chez un fournisseur hors Québec, § 7).

---

## 4. Outils (services tiers)

Aucun service nouveau par rapport à VSW. Coût par copie, mensuel, à confirmer pour la première cliente.
**Total : ≈ 0 à 15 $ US par mois au départ** (plans gratuits) **et jusqu'à ≈ 45 $ US par mois avec Supabase Pro et
Resend Pro** (même chiffre que le BRIEF et le PRD) :

| Service | Pourquoi | Coût par copie | Note |
|---|---|---|---|
| **GitHub** (dépôt privé, Actions) | Code, PR, CI, export hebdomadaire, contrôle de santé | 0 $ (minutes d'Actions incluses [à vérifier au ch. 4 : quota du compte]) | `gh` déjà configuré |
| **Supabase** (Postgres, Auth, RLS) | Base, comptes, double vérification TOTP | Gratuit (première cliente) ou ≈ 25 $ US (Pro) | Une organisation par client ; base gratuite : pas de sauvegarde, pause après inactivité (RT8) |
| **Vercel** (équipe de Camille) | Hébergement, Cron | ≈ 0 $ de plus par projet si l'équipe est déjà payante [à vérifier au ch. 1 : offre de l'équipe] | Région des fonctions : Montréal si offerte (§ 7) |
| **Resend** | Courriels (accusés, relances, invitations) | Gratuit sous le seuil de l'offre [à vérifier] ; sinon ≈ 20 $ US | Un domaine d'envoi par client ; par `fetch`, sans SDK |
| **Google Agenda** (OAuth du client) | Créneaux libres, événements + Meet | 0 $ | Jeton chiffré dans `vsw_settings` |
| **Anthropic** | Tâches IA (module `ia`) | ≈ 1 à 3 $ US d'usage, plafonné | Clé par copie |
| Cloudflare Turnstile | Anti-robot des formulaires (kit `api/turnstile.ts`) | 0 $ | **Seulement si VSW l'utilise déjà** [à vérifier au ch. 1] ; sinon non branché sans décision |

Dépendances npm : celles de VSW. **Une seule proposée en plus : `vitest`, en développement seulement** (T1). Le kit
n'exige que `next` et `@supabase/supabase-js` (versions à aligner : VSW `^2.98`, kit `2.118`). `uqr` (code QR du TOTP
maison) devient inutile si l'inscription Supabase fournit le code QR [à vérifier au ch. 2] : alors retiré.

---

## 5. Mémoire (données)

- **Base** : tout est décrit dans `SCHEMA.md` (tables, origine, accès, migrations `0001`-`0502`, Loi 25). Rappel :
  toutes les tables ont la RLS allumée et **aucune** permission pour le navigateur, sauf les disponibilités publiques
  et les tables du portail (§ 6.4).
- **Réglages** du client : `vsw_settings` (adresse postale, adresse d'alerte, jeton Google chiffré, consignes IA).
  Configuration du code : `src/config/` (marque, modules, IA). Rien de propre au client dans une migration.
- **Cache** : sorties IA stockées (§ 3.2) ; aucun cache partagé externe (pas de Redis). Compteurs de limites :
  `vsw_rate_limit_hits` (empreintes, kit).
- **Journaux** : `vsw_admin_audit_log` (qui a fait quoi, 24 mois), `vsw_subject_access_log` (qui a ouvert quelle
  fiche, 12 mois), `vsw_cron_heartbeats` (santé), journaux d'exécution de Vercel (détails techniques, jamais de
  courriel ni de secret dans les messages). Durées : SCHEMA D7, `[à confirmer]`.
- Toutes les tables du kit prennent le préfixe `vsw_` (SCHEMA D1) ; les fichiers de migration du kit gardent leur nom.
- **Navigateur** : session Supabase de l'équipe ou du client (§ 6.1) ; témoin `httpOnly` « appareil de confiance »
  (empreinte seule en base). Aucun témoin publicitaire ; statistiques de visite sans témoin (VSW).
- **Sauvegardes** : base gratuite → export hebdomadaire chiffré (§ 8.4).

---

## 6. Sécurité

### 6.1 Du code partagé aux comptes personnels (chantier 2)
**Aujourd'hui chez VSW** (`src/lib/admin-auth.ts`) : un code d'accès commun (`ADMIN_ACCESS_CODE`) + un TOTP commun
(`src/lib/admin/mfa.ts`, secret chiffré dans `vsw_settings`) → témoin signé `vsw_admin` de 8 h ; appareils de
confiance par témoins signés. Personne n'est identifié : le journal écrit « admin ».

**Dans le modèle** (briques L1-L12 du kit) :
1. **Connexion** : `/admin/connexion` envoie courriel + mot de passe à `/api/admin/session`, qui applique le
   **verrou par compte** (kit L7 : 10 mots de passe faux par heure → 1 h) puis ouvre la session Supabase et la rend
   au navigateur. Message unique « Courriel ou mot de passe incorrect » (n'indique jamais si l'adresse existe). Les
   limites d'Auth du tableau de bord Supabase sont la deuxième barrière (Auth est joignable en direct).
2. **Session** : client `@supabase/supabase-js` dans le navigateur (clé publique, stockage `crm-equipe`) ; chaque
   appel à `/api/admin/*` porte `Authorization: Bearer <jeton>` (forme du kit, `team-session.ts`). Pas de nouvelle
   dépendance (ADR-2, T9).
3. **Garde unique** `garde(req, cleRoute)` en tête de **chaque** route `/api/admin/*` : `getTeamMember` (jeton →
   `vsw_team_allowlist` → rôle → état de la double vérification) → matrice d'accès (`defineAccessMatrix`, refus par
   défaut) → `{ membre, role, perimetre }`. Réponses : 401 (pas de session), 403 `mfa_required`, 403 rôle. Seule
   `/api/admin/me` répond avant la double vérification. Une règle `check-rules` échoue si un `route.ts` de
   `src/app/api/admin/` n'appelle pas `garde`.
4. **Rôles** (Q7) : `admin` > `gestionnaire` > `employe`. Un `employe` reçoit un périmètre `owner_id = membre` appliqué
   dans les requêtes du serveur (fiches, tâches, file d'appel : kit `AccesAppels`) ; une fiche hors périmètre répond
   « introuvable ».
5. **Double vérification** obligatoire pour tous (`ADMIN_MFA_REQUIRED=1`) : TOTP de Supabase (aal2), appareils de
   confiance 30 jours (L5), 10 codes de secours HMAC (L6, `MFA_BACKUP_SECRET`) avec session d'une heure qui oblige à
   réinscrire une application, verrou des codes (5 faux / 15 min).
6. **Navigations sans en-tête** (le jeton ne suit pas un lien ni une redirection) : départ vers Google
   (`/api/admin/google/connecter`), PDF et export CSV, page d'autorisation du connecteur. Solution : appel `fetch`
   authentifié qui rend un **lien à usage unique de 60 s** (signé, lié au membre), puis navigation ; ou téléchargement
   en mémoire pour PDF et CSV. Retour de Google : l'`état` OAuth signé porte le membre (RT2).
7. **Retraits** : `src/lib/admin-auth.ts`, `src/lib/admin/mfa.ts`, `mfa-store.ts`, routes `login`/`mfa`/`logout`,
   `ADMIN_ACCESS_CODE`, clés `admin_totp_*` (`0209`). `ADMIN_SECRET` gardé seulement s'il signe encore autre chose
   [à vérifier au ch. 2]. Le mode « mot de passe partagé » du kit (`ADMIN_TOKEN_MODE_LOCAL`) reste permis **en
   local seulement** ; un test et la route de santé vérifient qu'il n'est jamais posé en ligne.
8. **Journal** : la constante `ACTEUR` des routes de VSW (ex. `api/admin/facturation`) devient le membre
   (`member:<uuid>`, kit `audit(...)`, catalogue fermé d'actions).

### 6.2 Invitations et équipe
Ajout d'un membre par l'`admin` seulement : `auth.admin.inviteUserByEmail` (inscriptions libres fermées), ligne dans
`vsw_team_allowlist` avec `invite_expires_at` = 7 jours (Q15) ; « Renvoyer » fabrique un lien neuf tant que le délai
court. Si le courriel ne part pas, le lien est montré **une seule fois**. Le dernier `admin` ne peut être ni retiré ni
rétrogradé. Retirer un membre : `removed_at`, sessions de confiance et clés du connecteur révoquées dans la même
transaction.

### 6.3 Connecteur Claude (MCP) : une clé par membre
VSW : OAuth du connecteur (`src/lib/mcp/oauth.ts`, `/api/mcp/oauth/*`) ouvert par le code partagé. Modèle : la page
d'autorisation exige un membre connecté **en aal2** ; le jeton émis appartient à ce membre (`vsw_mcp_oauth.user_id`,
empreinte seule, `revoked_at`, `last_used_at`, migration `0205`) et chaque outil passe par la même matrice d'accès
que l'admin (un `employe` n'a que ses fiches et aucun outil de facturation). Outils renommés avec
`marque.prefixeOutils` (Q5) ; `OUTILS_MODULES` de `modules.ts` suit. **Aucun envoi** depuis le connecteur (règle de
VSW gardée). Réglages › Connecteur Claude : liste de **mes** clés, « Révoquer ».

### 6.4 Portail client (chantier 5) : espace séparé
- Pages `/espace/**`, client Supabase distinct (stockage `crm-portail`) ; un compte est **soit** membre, **soit**
  client (déclencheur de `vsw_portail_acces` + contrôle serveur). Un client qui ouvre `/admin` reçoit le refus
  générique ; un membre qui ouvre `/espace` : « Cet espace est réservé aux clients ».
- Lectures **directes par le navigateur**, protégées par la base : politique « mes lignes » via
  `portail_mes_comptes()` + politique **restrictive** `mfa_session_ok()` + droits par colonne (`SCHEMA.md` § 6.2).
  Écritures (accepter une soumission, demande Loi 25) et PDF : routes `/api/espace/*` du serveur, garde
  `getClientPortail` (jeton → accès non révoqué → double vérification).
- Documents (C5) : hors chantier 5 (stockage non ouvert).

### 6.5 Secrets et entrées non fiables
- Secrets serveur seulement, jamais `NEXT_PUBLIC_` : `SUPABASE_SERVICE_ROLE_KEY`, `CRON_SECRET`, `RESEND_API_KEY`,
  `UNSUBSCRIBE_SECRET` (≥ 32 caractères), `RATE_LIMIT_PEPPER`, `MFA_BACKUP_SECRET`, `PRIVACY_HASH_SECRET`,
  `ANTHROPIC_API_KEY`, clés Google OAuth, clé de chiffrement du jeton Google [à vérifier au ch. 1 : nom chez VSW].
  **Neufs pour chaque copie**, générés par le script (§ 2.4). Liste des noms (sans valeur) dans
  `docs/REFERENCE-PROJET.md` de chaque copie ; `.env.exemple` sans valeur ; `check-secrets-suivis.mjs` en CI.
- Entrées : `zod` sur chaque route ; identifiants UUID vérifiés (matrice du kit) ; redirections internes seulement
  (kit `internal-redirect.ts`) ; CSP stricte (VSW `src/lib/csp.ts`, rapport `/api/csp-rapport`) — essentielle puisque
  le jeton de session vit dans le navigateur ; contenu des fiches et des courriels reçus traité comme donnée, jamais
  comme consigne (IA et connecteur).
- **Limites de débit** : formulaires publics, réservation, désabonnement, connexion, codes (kit `abuse-guard`,
  `hit_rate_limit`, IP lue par `clientIp` seulement, derrière Vercel) ; Auth Supabase réglé dans le tableau de bord.

---

## 7. Conformité

- **Loi 25** : chaque client est responsable, Camille est sous-traitant (entente écrite par client, Q4, brouillon
  « à faire relire ») ; une base par client ; journal d'accès et journal des actions ; effacement (empreinte
  **d'abord**, adresses de l'équipe exclues, factures gardées le temps fiscal `[à confirmer]`) ; conservation limitée
  (`RETENTION_MONTHS` obligatoire) ; registre des incidents tenu par Camille (hors code). **Hébergement** : projet
  Supabase en **région Canada** recommandé à la création ; fonctions Vercel dans la région la plus proche (Montréal
  si offerte [à vérifier au ch. 4]). Resend, Anthropic et Vercel traitent des données hors Québec : à inscrire dans
  l'EFVP et l'entente de chaque client (drapeaux EFVP du § 3.3).
- **LCAP** : pied avec adresse postale et lien de désabonnement sur chaque courriel commercial, sinon aucun envoi ;
  consentement jamais précoché, versionné (`consent_version`) ; désabonnement appliqué à toutes les fiches de
  l'adresse ; accord de vive voix noté, qui ne lève jamais un désabonnement. Règles de relance **éteintes** dans le
  modèle tant que le client n'a pas approuvé les textes.
- **Contenu IA destiné à un client** : toujours un brouillon relu par un humain (§ 3.3). Client du **secteur
  financier** : agent `conformite-agent` (AMF) sur les textes, scripts et invites de la copie avant la mise en ligne.
  **Titres réservés** : `marque.titresReserves` lu par `check-rules` (ex. la première cliente : jamais « CPA » ni « comptable
  professionnel agréé »).
- **Aucune donnée personnelle dans les dépôts** (modèle, méthode) : les réponses de la commande « nouveau client »
  vont dans la copie privée et dans la base.

---

## 8. Performance, tests et observabilité

### 8.1 Budgets
| Mesure | Budget |
|---|---|
| Ouverture de l'admin (Aujourd'hui), réseau ordinaire | < 2,5 s jusqu'aux tuiles |
| Route `/api/admin/*` courante | < 800 ms au 95e centile |
| Passage horaire complet | < 60 s (sous la durée maximale d'une fonction de l'offre Vercel [à vérifier au ch. 1]) |
| Page publique `/rdv`, `/contact` | contenu visible < 2 s sur téléphone |
| Requêtes de liste | index existants (`lower(email)`, `status`, `next_action_at`, `owner_id`, archivage partiel) |

### 8.2 Tests
| Niveau | Outil | Ce qui est prouvé |
|---|---|---|
| Règles pures VSW | `node --test` (`tests/*.test.mjs`, 75 fichiers repris) | Relances, factures, taxes, soumissions, poste d'appel, modules, LCAP… ; aucun test affaibli pour passer |
| Briques du kit | **Vitest** (`src/**/*.test.ts`, faux Supabase L0) | Rôles, matrice, double vérification, appareils, codes de secours, verrou, journaux, effacement, santé (T1) |
| Interrupteurs | `tests/modules.test.mjs` étendu | Chaque module éteint fait disparaître pages, routes, menu, onglets, tick, outils |
| Garde | règle `check-rules` + test | Chaque route `api/admin` appelle `garde` ; chaque route a une entrée dans la matrice |
| Base de zéro | Supabase local (`supabase start`, Docker) en CI | Les migrations s'installent dans l'ordre sans erreur ; aucune table sans RLS (T2) |
| **Règles d'accès « client A / client B »** | Tests contre Supabase local, deux comptes réels | Pour **chaque** table du portail : A ne lit rien de B ; session aal1 → 0 ligne ; membre → 0 ligne du portail ; un test parcourt le code et échoue si une table lue par le navigateur n'a pas la politique restrictive (leçon 6) |
| Simulation de l'admin | Playwright (`e2e/`, après `next build`) contre Supabase local | Connexion, inscription TOTP (code calculé dans le test à partir du secret affiché), codes de secours, invitation, refus par rôle (`employe`), Aujourd'hui, fiche, module éteint ; version téléphone (repris de `e2e/admin-telephone.spec.ts`) |
| Marque à zéro | `scripts/inventaire-marque.mjs` (VSW) + `check-rules` | 0 ligne ; nom de VSW, prénom de Camille, coordonnées de VSW, titres réservés interdits dans les textes visibles |

`npm run verify` du modèle : `tsc --noEmit` · `eslint` · `npm test` (node) · `vitest run` · `next build` ·
`check-rules` · `check-secrets-suivis` · `inventaire-marque` (doit rendre 0).

### 8.3 Intégration continue (`.github/workflows/`)
- `verification.yml` (VSW) : `npm run verify` puis `npm run e2e`, sur chaque PR.
- `base.yml` (neuf) : Supabase local, migrations de zéro, tests RLS, Playwright authentifié. Plus lent (Docker) :
  sur chaque PR qui touche `supabase/`, `src/lib/auth/`, `src/app/api/`, `src/app/espace/`, et chaque nuit.
- Aucune étape de CI n'applique une migration en production ni ne lit un secret de production.

### 8.4 Export hebdomadaire (base gratuite)
Action GitHub hebdomadaire dans la copie : `supabase db dump` (outil en ligne de commande dans l'Action, pas une
dépendance du projet) avec l'adresse de connexion en secret GitHub (copiée à la main par Camille, T8 ; jamais par
le script ni par la conversation) → fichier **chiffré par une clé publique** (la clé
privée reste chez Camille, hors ligne) → déposé à la destination choisie (Q12, `[à confirmer]`) — jamais par courriel,
jamais dans le dépôt, jamais comme « artefact » de l'Action. Fin : appel de `/api/cron/battement` (Bearer
`CRON_SECRET`) qui écrit `vsw_cron_heartbeats` (`export_hebdo`, succès ou échec). Échec ou battement de plus de 8 jours :
alerte dans « Aujourd'hui » de l'`admin` et courriel d'échec de GitHub. Restauration essayée une fois par copie dans
un projet jetable [à faire au ch. 4].

### 8.5 Surveillance
- Route de santé (kit L12, VSW `/api/admin/sante`) réservée à l'`admin` : battements `tick`, `rdv`, `export_hebdo`,
  variables présentes (jamais leur valeur), secret cron, mode jeton interdit, double vérification exigée, base
  joignable.
- **Contrôle quotidien** par une Action GitHub (Bearer `CRON_SECRET`, réponse réduite à « OK / pas OK » par
  vérification) : un « pas OK » fait échouer l'Action → courriel de GitHub à Camille. Aucun service de surveillance
  ajouté.
- Journaux d'exécution de Vercel pour le diagnostic ; `get_advisors` après chaque migration ; CSP rapportée.
- Plus tard (PRD U5) : comparaison hebdomadaire de toutes les copies au modèle.

---

## 9. Décisions d'architecture (ADR courts) et alternatives écartées

| # | Décision | Pourquoi | Écarté |
|---|---|---|---|
| ADR-1 | Une copie par client, base à lui (option 1) | Loi 25 (base par responsable), transfert possible, BRIEF | Un seul CRM partagé (`tenant_id`, option 2) : plus tard, porte gardée ouverte (`SCHEMA.md` § 8) |
| ADR-2 | Session Supabase dans le navigateur + `Bearer` vers le serveur (forme du kit) | Kit déjà testé, aucune dépendance | Témoin `httpOnly` par `@supabase/ssr` : plus robuste contre le vol par script, mais dépendance neuve et kit à réécrire ; compensé par la CSP (T9) |
| ADR-3 | Rôles appliqués **au serveur** (clé de service), tables fermées au navigateur ; portail seule exception, sous RLS testée | Comme VSW ; une seule porte à vérifier | RLS par rôle pour l'équipe : doublerait les règles, plus de risques d'oubli |
| ADR-4 | Copies avec l'historique Git du modèle ; modèle à historique neuf ; mise à jour par `git merge` d'une étiquette + PR | Git fait la fusion à trois et montre les conflits ; outil reconnu | « Template » GitHub (perd l'historique, comparaison fichier par fichier seulement) ; paquet npm privé du code commun (trop lourd à maintenir pour une personne) |
| ADR-5 | Noms techniques `vsw_` gardés partout (Q5, SCHEMA D1) ; seuls les noms visibles suivent la marque | Corrections de VSW applicables sans renommer | Renommer tables et dossiers |
| ADR-6 | Plafond IA dur = limite de dépense d'un espace de travail Anthropic par client ; plafonds quotidiens dans le code | Aucune table ni code de facturation à écrire | Compteur mensuel maison (nouvelle table, `SCHEMA.md` à rouvrir) |
| ADR-7 | Export et contrôle de santé par GitHub Actions | Vercel Cron ne peut pas lancer `pg_dump` ; rien à ajouter | Service de sauvegarde tiers ; base payante pour tous (choix du client) |
| ADR-8 | Commande « nouveau client » = skill + script Node sans dépendance ; secrets posés par le script, hors conversation | Reprise sans doublon ; secrets jamais vus par l'IA | Tout par connecteurs (les valeurs passeraient par la conversation) ; outil d'infrastructure (Terraform) : trop lourd |
| ADR-9 | Design de VSW gardé, pas de shadcn/ui ; FR + EN en module, pas d'ES | Aucun second design, aucune dépendance | shadcn/ui, i18n FR/EN/ES du gabarit du rôle |
| ADR-10 | Pas de file d'attente ni de fonctions Edge ; passage horaire unique | Volume d'une petite entreprise | Files (Inngest, QStash) : service neuf sans besoin |

---

## 10. Risques et questions ouvertes

### 10.1 Écarts entre le code et les documents (en tête, constatés)
| # | Constat | Conséquence | Proposition |
|---|---|---|---|
| RT0 | `scripts/demarrer-projet.mjs` **n'existe pas** dans Methode-Travail | À écrire au chantier 3 (rien à reprendre) | § 2.4 |
| RT1 | `modules.ts` de VSW n'a ni `rendezvous`, ni poste d'appel / prospection, ni portail, ni IA ; il a `stagiaires` | Le PRD présente ces modules comme allumables | Compléter le fichier existant (§ 1.2, T3), pas en créer un autre |
| RT2 | Auth du kit en `Bearer` ; admin de VSW par témoin. Les navigations (Google OAuth, PDF, CSV, autorisation du connecteur) ne portent pas d'en-tête | Ces écrans casseraient au chantier 2 | Liens à usage unique de 60 s (§ 6.1, point 6) ; test Playwright de chacun |
| RT3 | `vercel.json` de VSW lance `/api/cron/rdv` toutes les 5 min | Une offre Vercel gratuite limite les tâches planifiées (une par jour) [à vérifier au ch. 1 : offre de l'équipe] | T7 |
| RT4 | Tests du kit en Vitest, ceux de VSW en `node --test` | Deux outils de test | T1 (Vitest en développement seulement) |
| RT5 | Pas de registre central des tâches IA chez VSW (constantes dans 9 fichiers) | Plafonds et modèles difficiles à régler par client | `src/config/ia.ts` (§ 3.1) |
| RT6 | `@supabase/supabase-js` : VSW `^2.98`, kit `2.118` ; `next` 16.4.2 / 16.4.3 | Écarts mineurs d'API possibles | Aligner sur la plus récente au chantier 1, `verify` vert |

### 10.2 Risques techniques
| # | Risque | Parade |
|---|---|---|
| RT7 | Portail : une table lue par le navigateur sans politique restrictive, ou une colonne interne ouverte | Test statique (leçon 6) + tests A/B réels + `securite` + `get_advisors` avant d'allumer |
| RT8 | Base gratuite mise en pause après ≈ 7 jours de faible activité ; le passage horaire suffit-il ? [à vérifier au ch. 4] | Contrôle quotidien (§ 8.5) détecte la pause ; sinon base payante pour ce client |
| RT9 | Fusions du modèle qui touchent des fichiers modifiés par le client (hors `src/config/`) | `merge=ours` sur les chemins du client, conflits expliqués dans la PR, `comparer-modele.mjs` avant |
| RT10 | Jeton de session dans le navigateur volé par un script injecté | CSP stricte sans `unsafe-inline` pour les scripts [à vérifier au ch. 2 : CSP actuelle de VSW], aucun HTML non nettoyé |
| RT11 | Supabase Auth joignable en direct : le verrou du kit ne voit pas ces essais | Limites d'Auth réglées dans le tableau de bord (étape 4 du § 2.4, liste à cocher) |
| RT12 | Migrations VSW reprises sans relecture complète (`SCHEMA.md` § 10) | Base de zéro en CI dès le chantier 1 |
| RT13 | Coût de la copie suivante > 300 k jetons | Script et liste de contrôle ; coût réel noté au suivi de chaque copie |
| RT14 | Le passage de VSW aux comptes (Q3) dans la base partagée avec CSF | SCHEMA D3 décidé : vérifier les réglages d'Auth de CSF avant |

### 10.3 À trancher (nouveaux points seulement)

**Décidé le 2026-11-30 : Camille a dit « oui à tout »** — chaque réponse recommandée ci-dessous est une décision.

| # | Question | Réponse recommandée |
|---|---|---|
| T1 | Ajouter `vitest` (développement seulement) pour faire tourner les tests du kit tels quels ? | **Oui.** Réécrire ≈ 40 fichiers de tests du kit pour `node --test` coûte plus cher ; rien ne part en ligne |
| T2 | Supabase local (Docker) dans la CI pour la base de zéro, les tests « client A / client B » et Playwright avec de vrais comptes ? | **Oui**, sur les PR qui touchent la base, l'accès ou le portail, et chaque nuit (+ 3 à 5 min par passage). C'est la seule façon de prouver les règles d'accès avant la mise en ligne |
| T3 | Interrupteurs neufs `appels`, `portail`, `ia` (en plus de `rendezvous`), et retrait de `stagiaires` du fichier ? | **Oui** ; `portail` et `ia` éteints dans le modèle, `appels` et `rendezvous` allumés |
| T4 | Plafond mensuel de l'IA par la limite de dépense d'un espace de travail Anthropic par client ? | **Oui** [à vérifier au ch. 1 : disponible sur le compte de Camille] ; sinon, le compteur maison passera par une modification de `SCHEMA.md` |
| T5 | Le modèle démarre avec un historique Git neuf, et chaque copie garde l'historique du modèle ? | **Oui** (ADR-4) : aucun reste de VSW dans l'historique, mises à jour par fusion |
| T6 | Export hebdomadaire par GitHub Actions, chiffré par une clé publique dont Camille garde la clé privée hors ligne ? | **Oui** ; la destination reste Q12 `[à confirmer]` |
| T7 | Rappels de rendez-vous toutes les 5 min (`/api/cron/rdv`) | **Garder** si l'offre Vercel de l'équipe le permet ; sinon les fondre dans le passage horaire (rappel « 30 min avant » remplacé par « 1 h avant ») |
| T8 | Secrets générés et posés par le script dans Vercel et GitHub, jamais montrés ; la clé de service Supabase copiée à la main par Camille ? | **Oui** : aucune valeur secrète ne passe par la conversation |
| T9 | Session de l'équipe dans le navigateur (forme du kit) plutôt qu'un témoin `httpOnly` (dépendance `@supabase/ssr`) ? | **Oui pour le chantier 2**, avec CSP stricte ; à revoir à la revue `securite` du portail (chantier 5) |
| T10 | Projet Supabase de chaque copie en région Canada ? | **Oui** par défaut (Loi 25) ; une autre région = décision écrite avec le client |
