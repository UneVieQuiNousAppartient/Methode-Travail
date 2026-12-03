# SCHEMA — CRM modèle

**Date :** 2026-11-30 · **Sources :** `BRIEF.md`, `PRD.md` (section 8 décidée : Q1-Q16 acceptées), `APP-FLOW.md` ·
**Rédigé par :** agent `data-architect` (étape 5 de la skill `nouveau-projet`) · **État :** à valider par Camille

> **Avertissement de source.** Ce document décrit ce que **les fichiers SQL des dépôts affirment** au 2026-11-30 :
> les 24 fichiers du CRM de Vie Solution Web (VSW) dans l'ordre de `CREER-UNE-COPIE.md` § 4 (relevé par recherche
> ciblée, pas lus en entier) et les migrations `0101` à `0112` du kit TS (`kits/crm/ts/`). Ce n'est **pas** l'état
> réel d'une base en service. La lecture a été arrêtée avant la fin (consigne de coût) : chaque détail non relu est
> marqué **[à vérifier au chantier 1]**. Aucune migration n'est écrite ici : elles le seront par `data-agent` et
> **appliquées en production par Camille seulement**.

Légende — **Origine** : VSW gardée (telle quelle, semences vidées) · VSW modifiée · Kit TS · Neuve.
**Ch.** = chantier du BRIEF (0 à 5). **Qui lit / écrit** : *Serveur* = routes du serveur avec la clé de service
(`service_role`, qui passe par-dessus les règles d'accès) ; *Membre* = navigateur d'un membre de l'équipe (jeton
`authenticated`) ; *Client* = navigateur d'un client du portail (jeton `authenticated`) ; *Public* = visiteur sans
compte (`anon`).

---

## 1. Principe d'accès, en mots simples

1. **L'équipe ne lit jamais la base depuis son navigateur.** Comme dans VSW aujourd'hui, l'écran `/admin` demande
   tout au serveur (`/api/admin/*`), qui vérifie le compte, le rôle (`admin` > `gestionnaire` > `employe`) et la
   double vérification, puis lit la base avec la clé de service. Les rôles sont donc appliqués **dans le serveur**
   (matrice du kit, refus par défaut), pas par la base.
2. **Toutes les tables ont la règle d'accès allumée (RLS) et aucune permission pour `anon` ni `authenticated`**,
   sauf deux exceptions écrites ci-dessous (disponibilités publiques, tables du portail, rien d'autre).
3. **Seul le portail client (chantier 5) ouvre des tables au navigateur.** Chacune reçoit alors :
   (a) une règle « ce client ne voit que ses lignes » ; (b) la règle **restrictive** de double vérification
   (`mfa_session_ok()` du kit, `0105`) — leçon 6 de `LECONS.md` ; (c) des droits de lecture **par colonne**, pour
   que les notes internes ne sortent jamais.
4. Un membre et un client ont tous deux le jeton `authenticated` : la séparation se fait par la liste de l'équipe
   (`vsw_team_allowlist`) et la table de liaison du portail (`vsw_portail_acces`). Une adresse ne peut pas être
   dans les deux (contrainte vérifiée par le serveur et par un déclencheur, § 5.3).

---

## 2. Tables du socle (chantier 1)

Toutes en `public`, RLS allumée, aucune politique : **Serveur seulement** (lecture et écriture), sauf mention.

| Table | Origine | Colonnes principales | Notes |
|---|---|---|---|
| `vsw_leads` | VSW modifiée | `id uuid`, `name`, `email`, `phone`, `company`, `city`, `status` (8 étapes, `check` ; PRD S2 veut des colonnes réglables : libellés et ordre réglables, valeurs stockées fixes, ou `check` retiré `[à confirmer au chantier 1]`), `note`, `source`, `assigned_to text`, `next_action_at`, `last_contact_at`, `consent_at`, `consent_text`, `tags text[]`, `ai_summary jsonb`, `email_opt_out_at`, `email_opt_out_source`, `lang`, `page_arrivee`, `valeur_estimee`, `date_signature_prevue`, raison « perdu » | Index `lower(email)`, `status`, `next_action_at`. **Ajouts :** `owner_id uuid` → `auth.users` (responsable, pour le périmètre `employe`, PRD P6) ; `archived_at timestamptz` + index partiel (kit `0110`, si VSW n'a pas déjà sa colonne d'archivage [à vérifier au chantier 1]) ; `consent_version text` (PRD § 5 : texte versionné) |
| `vsw_lead_activities` | VSW gardée | `lead_id` → `vsw_leads` (cascade), `type`, `content`, `meta jsonb`, `author text` | `author` devient `member:<uuid>` (plus « admin ») |
| `vsw_lead_tasks` | VSW modifiée | `lead_id` (cascade), `title`, `due_at`, `done_at`, `assigned_to text`, `created_by` | **Ajout** `owner_id uuid` → `auth.users` ; `assigned_to` gardé pour l'historique, plus écrit |
| `vsw_outreach_drafts` | VSW gardée | `target_id`, `kind` (`first_reply`…), `subject`, `body`, `status`, `token_hash`, `expires_at`, `approved_by` | Brouillons à approuver |
| `vsw_notifications` | VSW gardée | `recipient`, `type`, `title`, `lead_id`, `read_at` | `recipient` = `member:<uuid>` [à vérifier au chantier 2] |
| `vsw_email_templates` | VSW gardée | clé `(key, lang)`, `subject`, `body` | **Semences vidées** : « Texte à recevoir » (PRD M3) |
| `vsw_email_messages` | VSW gardée | `lead_id`, `direction`, `from_email`, `to_email`, `subject`, `body_text`, `body_html`, `attachments jsonb`, `traite_at`, `ignore_at` | Boîte de réception |
| `vsw_automation_rules` | VSW gardée | `key`, `enabled`, `delay_hours`, `params` | Toutes les règles **éteintes** dans le modèle (PRD S5) |
| `vsw_automation_runs` | VSW gardée | `(rule_key, lead_id, period)` unique | Anti-doublon des relances |
| `vsw_settings` | VSW modifiée | `key`, `value jsonb` | Réglages du client (adresse postale, `notify_email`, jeton Google chiffré…). **Retraits :** clés du code partagé (§ 4) |
| `vsw_saved_views` | VSW modifiée | `name`, `filters`, `sort`, `created_by` | `created_by` = `member:<uuid>` ; vue personnelle ou partagée [à vérifier au chantier 2] |
| `vsw_job_locks` | VSW gardée | `name`, `locked_until` | Verrou du passage horaire (`vsw_claim_job_lock`) |
| `vsw_ai_briefs`, `vsw_ia_propositions` | VSW gardée | sorties de l'IA | Module IA éteint par défaut (Q13) |
| `vsw_projets`, `vsw_jalons_modeles`, `vsw_projet_jalons`, `vsw_projet_attentes`, `vsw_vie_client`, `vsw_resumes_rencontre` | VSW gardée | suivi des projets clients | **Semences de jalons vidées** |
| `vsw_prospection` | VSW gardée | séance de prospection | Module poste d'appel |
| `vsw_mcp_oauth` | VSW modifiée | jetons du connecteur Claude | Une clé **par membre** (Q14, § 4.3) |
| `vsw_page_views` | VSW gardée | chemin, date (aucune donnée personnelle) | Statistiques |
| `vsw_avis`, `vsw_evenements`, `vsw_inscriptions`, `vsw_faq_suggestions`, `vsw_comments` | VSW gardée | — | Modules **éteints** (Q8) ; politiques publiques déjà retirées dans VSW, ne pas les recréer |
| `vsw_rate_limits` | VSW gardée → retirée au ch. 2 | `key`, `window_start`, `count` | Remplacée par `vsw_rate_limit_hits` du kit (§ 3) ; la clé peut contenir une IP en clair [à vérifier au chantier 1] |

**Formulaires du site** (`schema.sql`, tables **sans préfixe**) :

| Table | Origine | Décision |
|---|---|---|
| `contact_requests`, `chatbot_leads`, `estimateur_requests`, `audit_requests` | VSW modifiée | Gardées (le déclencheur `trg_vsw_intake` → `fn_vsw_lead_intake` crée la fiche sans doublon). **⚠ Aucune RLS dans le fichier** : `schema.sql` renvoie à une migration non présente et dit « lecture complète pour authenticated ». Dans le modèle, avec Supabase Auth, cela ouvrirait les formulaires **à tout compte connecté, clients du portail compris**. Migration `0201` : RLS allumée, aucune politique, `revoke all` pour `anon` et `authenticated` ; le site écrit par le serveur |
| `site_testimonials`, `site_page_views` | VSW, **non reprises** | Plus lues par VSW (remplacées par `vsw_avis`, `vsw_page_views`) ; retirées de `0001` |

**Rendez-vous (Q9)** — tables créées dans **toutes** les copies ; l'interrupteur `rendezvous` de `modules.ts` décide
seulement si le code s'en sert (une seule suite de migrations pour tous les clients).

| Table | Origine | Colonnes principales | Accès |
|---|---|---|---|
| `vsw_availability_windows` | VSW gardée | `weekday`, `start_minutes`, `end_minutes` | **Public : lecture** (politique `anon read vsw availability`, aucune donnée personnelle) ; écriture Serveur |
| `vsw_bookings` | VSW modifiée | `name`, `email`, `phone`, `company`, `need`, `start`, `duration_minutes`, `status`, `google_event_id`, `meet_link`, `lead_id` → `vsw_leads` (set null), `lang`, `confirmation_at`, `rappel_24h_at`, `rappel_30m_at` | Serveur ; **Client : lecture de ses rendez-vous** au chantier 5 (§ 6). **Ajout** `sync_status` (« à synchroniser », PRD R2) si absent [à vérifier au chantier 1] |

Le jeton Google de l'agenda **du client** reste chiffré dans `vsw_settings` (jamais celui de VSW).

**Factures et soumissions** (module, `vsw-facturation*.sql`, `vsw-soumissions*.sql`) :

| Table | Origine | Notes |
|---|---|---|
| `vsw_emetteurs` | VSW gardée, **sans** `vsw-facturation-depart.sql` | « Mon entreprise » : nom, NEQ, numéros TPS/TVQ ; remplie dans l'admin |
| `vsw_comptes` | VSW gardée | Compte à facturer ; `lead_id` unique (lien avec la fiche, utile au portail) ; `envoi_auto` |
| `vsw_abonnements`, `vsw_paiements`, `vsw_compteurs_factures` | VSW gardée | `vsw_paiement_controle` (déclencheur) gardé |
| `vsw_factures`, `vsw_facture_lignes` | VSW gardée | Une seule note de crédit par facture (index unique) ; **Client : lecture** au chantier 5 |
| `vsw_catalogue` | VSW gardée | **Vide** dans le modèle (aucun prix semé) |
| `vsw_soumissions`, `vsw_soumission_lignes`, `vsw_compteurs_soumissions` | VSW gardée | Soumission figée après envoi (`vsw_soumission_figee`), expiration (`vsw_soumissions_expirer`, Serveur seul) ; **semences du catalogue retirées** ; **Client : lecture** au chantier 5 |

**Retirées (Q8, stagiaires)** : `vsw_stages`, `vsw_conventions` (fichier `vsw-stagiaires.sql` non repris) et
`vsw_applications` (créée par `setup-crm-vsw.sql`, supprimée par `0204`). Le fichier `vsw-etiquette-stage.sql`
redéfinit `fn_vsw_lead_intake` : reprendre la fonction **sans** la branche « stage » [à vérifier au chantier 1 :
qu'aucun autre fichier ne dépende de `vsw_stages`, car l'ordre de `CREER-UNE-COPIE.md` a été vérifié **avec** lui].

---

## 3. Tables des comptes personnels (chantier 2, kit TS lot 2)

Toutes : RLS allumée, **aucune politique**, `revoke all` pour `anon` et `authenticated` → **Serveur seulement**.
Noms : préfixe `vsw_` sur toutes les tables du kit (§ 9, décision D1 ; même logique que Q5). Les fichiers de
migration du kit gardent leur nom (`0101_rate_limits.sql`…).

| Table | Kit | Colonnes principales | Rôle |
|---|---|---|---|
| `vsw_rate_limit_hits` | `0101` | empreinte HMAC de la clé, fenêtre, compte ; fonctions `hit_rate_limit`, `purge_rate_limit_hits` (`security definer`, `service_role` seul) | Verrou par compte et limites publiques ; remplace `vsw_rate_limits` |
| `vsw_team_allowlist` (kit : `team_allowlist`) | `0103` + Neuve | `email` (normalisé, unique), `role` (`check` admin/gestionnaire/employe), `user_id` → `auth.users` (unique, set null). **Ajouts (Q15, A7) :** `prenom`, `invited_at`, `invited_by`, `invite_expires_at`, `accepted_at`, `removed_at` | Qui fait partie de l'équipe et à quel rang |
| `vsw_mfa_trusted_devices`, `vsw_mfa_trusted_sessions` | `0105` | `token_hash` (SHA-256 seul), `expires_at` (30 jours), `revoked_at` ; session `reason` = `device` ou `backup_code` | Appareils de confiance ; fonction `mfa_session_ok()` (exécutable par `authenticated`, sert aux règles du portail) |
| `vsw_admin_audit_log` | VSW **fusionnée** avec `0106` | `actor` (`member:<uuid>` ou `system:<nom>`, `check`), `actor_role`, `action` (`domaine.verbe`, catalogue fermé), `target_type`, `target_id`, `meta jsonb` (sans courriel ni secret), `ip`, `created_at` ; 3 index du kit | Journal « qui a fait quoi » (A8). La table existe déjà dans VSW : on **ajoute** `actor_role` et les contraintes du kit au lieu d'en créer une 2e |
| `vsw_subject_access_log` | `0107` | `actor_user_id`, `actor_role`, `action` (`view`/`export`/`search`), `subject_type`, `subject_id`, `row_count`, `path` (sans `?#@`) | Journal d'accès Loi 25 (A9) |
| `vsw_privacy_requests` | VSW **fusionnée** avec `0108` | `kind` (`access`/`erase`), `email_hash` (64 hex), `actor` (VSW : colonne `admin`, à renommer), `summary` ; **index unique sur l'empreinte pour `erase`** | Empreinte gardée **avant** l'effacement : la personne n'est jamais recontactée |
| `vsw_mfa_backup_codes` | `0109` | `user_id`, empreinte HMAC, `used_at` [à vérifier au chantier 2] ; fonctions `consume_mfa_backup_code`, `replace_mfa_backup_codes` | 10 codes de secours par membre |
| `vsw_cron_heartbeats` | `0111` | nom de la tâche, dernier battement, résultat | Santé du passage horaire **et** de l'export hebdomadaire (Q12) |

**Non repris du kit :**
- `0102` (désabonnement LCAP) : `vsw_leads` a déjà `email_opt_out_at` et `email_opt_out_source` avec la même liste
  de valeurs → sans objet (numéro laissé libre, noté dans la liste des migrations).
- `0104` (exemple sur `profiles`) : la table `profiles` n'existe pas ici ; les règles restrictives sont écrites
  directement table par table au chantier 5, déjà sous leur forme finale `mfa_session_ok()` (l'ordre « 0104 avant
  0105 » ne se pose donc pas).
- `0112` (`record_call_result`) : VSW a déjà `vsw_resultat_appel` (avec raison « perdu »), branché sur ses
  tables et ses étapes. On **garde celle de VSW** et on lui ajoute le périmètre du kit (`p_actor_id`,
  `p_actor_sees_all` : un `employe` ne touche que ses fiches, même message que « introuvable ») — migration `0203`.

---

## 4. Du code partagé aux comptes personnels

### 4.1 Ce qui est retiré (migration `0209`, sans effet sur une base neuve, utile pour VSW plus tard)
- Clés de `vsw_settings` : `admin_totp_secret`, `admin_totp_last_step`, `admin_backup_codes`.
- Fonctions : `vsw_totp_accept`, `vsw_mfa_enroll`, `vsw_use_backup_code` ; `vsw_rate_limit_hit` et la table
  `vsw_rate_limits` une fois tous les appels passés à `hit_rate_limit`.
- Variables : `ADMIN_ACCESS_CODE` (le mode « mot de passe partagé » du kit reste permis **en local seulement**).

### 4.2 Ce qui est ajouté
Supabase Auth (comptes, facteurs TOTP dans `auth.mfa_factors`), les tables du § 3, `owner_id` sur les fiches et les
tâches. Réglages du tableau de bord Supabase **avant** d'ouvrir l'admin : inscriptions publiques désactivées,
« Confirm email » activé, limites de débit d'Auth réglées.

### 4.3 Clé du connecteur Claude par membre (Q14)
Chaque clé appartient à **un** membre et agit à **son** rôle. Recommandé : ajouter à `vsw_mcp_oauth` les colonnes
`user_id` → `auth.users` (cascade), `label`, `last_used_at`, `revoked_at` ; garder seulement une empreinte de la clé
[à vérifier au chantier 2 : forme actuelle de `vsw_mcp_oauth`, lue nulle part ici]. Retirer un membre (`removed_at`)
révoque ses clés dans la même transaction. Aucun envoi depuis le connecteur (règle VSW gardée).

### 4.4 Invitations avec expiration (Q15 : 7 jours, renvoi possible)
L'expiration vit dans `vsw_team_allowlist.invite_expires_at` (et `vsw_portail_acces.invite_expires_at` pour les
clients). Le lien d'invitation Supabase a sa propre durée, plus courte [à vérifier au chantier 2 : durée maximale du
lien dans le projet] : « Renvoyer » fabrique un lien neuf tant que les 7 jours ne sont pas passés. Aucun mot de passe
n'est jamais stocké ni envoyé par nous.

### 4.5 Comment le CRM de VSW passera plus tard (Q3, après la copie de la première cliente)
1. Les mêmes migrations `0101`-`0111`, `0201`-`0209` sont rejouables sur la base de VSW (toutes idempotentes,
   noms préfixés `vsw_`). Les contraintes `check` du journal sont posées `not valid` sur les anciennes lignes
   (`actor = 'admin'`).
2. Les anciennes écritures `assigned_to` / `author` en texte restent lisibles ; un script relie les noms connus à
   `owner_id` [à vérifier au moment de Q3].
3. **⚠ Base partagée avec CSF** : Supabase Auth et ses réglages (inscriptions publiques, confirmation) sont **communs
   au projet entier**. Voir § 9, décision D3.

---

## 5. Données personnelles et Loi 25

### 5.1 Où sont les renseignements personnels
| Table | Colonnes |
|---|---|
| `vsw_leads` | `name`, `email`, `phone`, `company`, `city`, `need`, `note`, `ai_summary`, `referrer`, `visitor_id`, `utm_*`, `consent_*` |
| `vsw_lead_activities`, `vsw_lead_tasks`, `vsw_outreach_drafts`, `vsw_notifications` | texte libre (notes, appels, brouillons) |
| `vsw_email_messages` | adresses, corps des courriels, pièces jointes |
| `vsw_bookings` | `name`, `email`, `phone`, `company`, `need`, lien Meet |
| `contact_requests`, `chatbot_leads`, `estimateur_requests`, `audit_requests` | `nom`, `email`, `telephone`, `entreprise`, message |
| `vsw_comptes`, `vsw_factures`, `vsw_soumissions` (+ lignes) | coordonnées de facturation [à vérifier au chantier 1 : colonnes exactes] |
| `vsw_prospection`, `vsw_projets`, `vsw_vie_client`, `vsw_resumes_rencontre` | coordonnées, notes de rencontre |
| `vsw_avis`, `vsw_inscriptions` | nom, courriel (modules éteints) |
| `vsw_team_allowlist`, `auth.users` | courriel, prénom des membres et des clients du portail |
| `vsw_admin_audit_log` | `ip` |
| `vsw_subject_access_log`, `vsw_privacy_requests`, `vsw_rate_limit_hits` | identifiants internes et **empreintes** seulement |

### 5.2 Consentement
`vsw_leads.consent_at`, `consent_text` et `consent_version` (ajout) remplis à chaque demande ; case jamais
précochée ; import : attestation notée dans `vsw_lead_activities`. L'accord de vive voix du poste d'appel est une
activité datée avec son auteur ; il ne lève jamais `email_opt_out_at`.

### 5.3 Effacement (droit à l'effacement)
Ordre imposé : (1) empreinte HMAC du courriel écrite dans `vsw_privacy_requests` (`kind = 'erase'`) ; (2) suppression
dans les tables listées au § 5.1 (fiches et tout ce qui en dépend en cascade, formulaires du site, rendez-vous,
courriels, inscriptions, avis, accès au portail et compte Auth du client) ; (3) ligne au journal. **Jamais
effacés :** adresses de l'équipe (refus), factures et paiements (gardés par obligation fiscale, Q11 — la fiche
est effacée, la facture garde les seules mentions exigées [à confirmer : durée fiscale]). Une adresse effacée qui
revient : le déclencheur d'arrivée la reconnaît par son empreinte et ne relance jamais [à vérifier au chantier 1 :
le contrôle est-il dans le moteur ou dans `fn_vsw_lead_intake`].

### 5.4 Conservation (Q11)
| Données | Durée | Comment |
|---|---|---|
| Fiches sans activité (et ce qui en dépend) | `RETENTION_MONTHS`, choisi par client `[à confirmer]` ; purge refusée si absent | Passage horaire ; dernière purge dans `vsw_cron_heartbeats` |
| Factures, paiements, soumissions acceptées | Durée fiscale `[à confirmer]` | Jamais purgés par la conservation |
| `vsw_subject_access_log` | `[à confirmer]` — proposé 12 mois | Purge du kit (L9) |
| `vsw_admin_audit_log` | `[à confirmer]` — proposé 24 mois | Purge à ajouter |
| `vsw_rate_limit_hits`, `vsw_mfa_trusted_sessions` expirées | 24 h / à l'échéance | `purge_rate_limit_hits` |
| `vsw_privacy_requests` (empreintes) | Tant que la copie existe | Sinon la personne pourrait être recontactée |

### 5.5 Export hebdomadaire (Q12)
Aucune table : la tâche écrit son battement (`vsw_cron_heartbeats`, nom `export_hebdo`) ; un échec ou un battement de
plus de 8 jours s'affiche dans « Aujourd'hui » de l'`admin`. **Destination `[à confirmer]` par Camille** ; jamais
par courriel ni dans le dépôt. L'export contient des renseignements personnels : chiffré et à accès limité.

---

## 6. Portail client (chantier 5)

### 6.1 Table neuve
`vsw_portail_acces` — `id uuid`, `user_id` → `auth.users` (unique, cascade), `lead_id` → `vsw_leads` (cascade),
`compte_id` → `vsw_comptes` (nullable), `email`, `invited_at`, `invited_by`, `invite_expires_at`, `accepted_at`,
`revoked_at`. Index sur `user_id`, `lead_id`. RLS : **Client : lecture de sa seule ligne** (`user_id = auth.uid()`),
écriture Serveur seulement. Déclencheur : refuse une adresse présente dans `vsw_team_allowlist`.

Fonction `portail_mes_comptes()` (`security definer`, `search_path` vide, `stable`) : rend le `lead_id` et le
`compte_id` de l'appelant si l'accès n'est pas révoqué. Les règles ci-dessous l'utilisent (une seule source).

### 6.2 Règles par table lue par le navigateur du client
Pour **chacune** : une politique permissive `select` « mes lignes » **et** la politique **restrictive**
`for all to authenticated using (mfa_session_ok()) with check (mfa_session_ok())`. Aucune politique d'écriture :
accepter une soumission passe par une route du Serveur (même règle que `/soumission/<jeton>`).

| Table | Ligne visible si | Colonnes ouvertes (droits par colonne) |
|---|---|---|
| `vsw_portail_acces` | `user_id = auth.uid()` | toutes sauf `invited_by` |
| `vsw_factures` | compte de l'appelant **et** facture émise (jamais un brouillon) | numéro, dates, totaux, taxes, solde, statut [à vérifier au chantier 5 : noms exacts] |
| `vsw_facture_lignes` | facture visible | description, quantité, prix, montant |
| `vsw_paiements` | facture visible | date, montant (pour le solde) |
| `vsw_soumissions`, `vsw_soumission_lignes` | compte ou fiche de l'appelant, soumission envoyée | numéro, dates, lignes, total, statut ; **jamais** le jeton public ni les notes internes |
| `vsw_bookings` | `lead_id` de l'appelant | `start`, `duration_minutes`, `status`, `meet_link` |

**Jamais ouvertes au client :** `vsw_emetteurs` (le PDF de facture, en-tête compris, est fabriqué par le Serveur,
décision D6), `vsw_leads`, activités, tâches, étiquettes, brouillons, courriels, réglages,
journaux. « Mes coordonnées » et « Demander mes données / l'effacement » passent par le Serveur (une tâche pour
l'`admin`, PRD C6).

### 6.3 Tests exigés (PRD C1-C3)
- Un test parcourt le code : toute table lue par le navigateur doit avoir la politique restrictive.
- Pour **chaque** table du tableau : le client A qui demande une ligne de B par son identifiant reçoit **rien**.
- Session sans double vérification (aal1, sans appareil de confiance) : **0 ligne** partout.
- Un membre de l'équipe connecté ne voit **aucune** ligne du portail.
- Documents (C5) : **pas** dans ce chantier ; le stockage (`storage`) aura ses propres règles, testées à part.

---

## 7. Migrations prévues (un seul dossier : `supabase/migrations/`)

Toutes idempotentes, chacune avec ses vérifications et son retour arrière en tête (format du kit). Écrites par
`data-agent` ; installées sur chaque base **par Camille seulement**. Les VSW sont reprises avec le **moins de
changements possible** (semences vidées), pour que les corrections remontées de VSW s'appliquent encore ; les
retraits se font dans des migrations à part.

| N° | Fichier proposé | Source | Ch. |
|---|---|---|---|
| 0001 | `0001_site_formulaires.sql` | `schema.sql` sans `site_testimonials` ni `site_page_views` | 1 |
| 0002 | `0002_crm_socle.sql` | `setup-crm-vsw.sql`, semences de courriels vidées | 1 |
| 0003 | `0003_appels.sql` | `vsw-appels.sql` | 1 |
| 0004 | `0004_intake.sql` | `vsw-etiquette-stage.sql` sans la branche « stage » | 1 |
| 0005 | `0005_facturation.sql` | `vsw-facturation.sql` | 1 |
| 0006-0014 | `0006_langue_fiches` … `0014_prospection` | `vsw-langue-fiches`, `vsw-mcp-oauth`, `vsw-mesure`, `vsw-moteur-ia`, `vsw-opportunite`, `vsw-pipeline-client` (jalons vidés), `vsw-pipeline-gabarits` (vidés), `vsw-pipeline-perdu-raison`, `vsw-prospection`, dans cet ordre | 1 |
| 0015-0019 | `0015_facturation_2` … `0019_facturation_7` | `vsw-facturation-2, -3, -4, -6, -7` (catalogue vide) | 1 |
| 0020 | `0020_pipeline_reprise.sql` | `vsw-pipeline-reprise.sql` (semences vidées) | 1 |
| 0021-0022 | `0021_soumissions`, `0022_soumissions_2` | `vsw-soumissions` (semences vidées), `-2` | 1 |
| — | non repris | `securite-retrait-anon-insert.sql` (sans objet sur base neuve, remplacé par 0201), `vsw-stagiaires.sql`, `vsw-facturation-depart.sql`, les 3 anciens fichiers « ne pas exécuter » | 1 |
| 0101 | `0101_rate_limits.sql` | kit | 2 |
| 0102 | — (numéro réservé) | kit, sans objet (§ 3) | — |
| 0103 | `0103_equipe_acces.sql` | kit, table renommée + colonnes d'invitation | 2 |
| 0104 | — (numéro réservé) | kit, remplacé par 0502 | — |
| 0105 | `0105_mfa_trusted_devices.sql` | kit (sans le `alter policy` sur `profiles`) | 2 |
| 0106 | `0106_admin_audit_log.sql` | kit adapté : `alter` de `vsw_admin_audit_log` | 2 |
| 0107 | `0107_subject_access_log.sql` | kit | 2 |
| 0108 | `0108_privacy_requests.sql` | kit adapté : `alter` de `vsw_privacy_requests` | 2 |
| 0109 | `0109_mfa_backup_codes.sql` | kit | 2 |
| 0110 | `0110_archivage.sql` | kit adapté à `vsw_leads` (ou sans objet) ; appliquée au chantier 1, donc **avant** 0101-0109 malgré son numéro `[à vérifier au chantier 1 : l'outil de migration accepte-t-il cet ordre, sinon l'appliquer au chantier 2]` | 1 |
| 0111 | `0111_cron_heartbeats.sql` | kit | 2 |
| 0112 | — (numéro réservé) | kit, remplacé par 0203 | — |
| 0201 | `0201_securite_formulaires.sql` | neuf : RLS + `revoke` sur les 4 formulaires | 1 |
| 0202 | `0202_responsables.sql` | neuf : `owner_id` (fiches, tâches), `consent_version`, index | 2 |
| 0203 | `0203_appels_perimetre.sql` | `vsw_resultat_appel` + périmètre du kit 0112 | 2 |
| 0204 | `0204_retrait_stagiaires.sql` | neuf : `drop table if exists vsw_applications` | 1 |
| 0205 | `0205_connecteur_par_membre.sql` | neuf : colonnes de `vsw_mcp_oauth` (§ 4.3) | 2 |
| 0206 | `0206_rendezvous_sync.sql` | neuf : `sync_status` si absent | 1 |
| 0207-0208 | — (numéros libres, aucune migration prévue) | — | — |
| 0209 | `0209_retrait_code_partage.sql` | neuf (§ 4.1) | 2 |
| 0501 | `0501_portail_acces.sql` | neuf (§ 6.1) | 5 |
| 0502 | `0502_portail_regles.sql` | neuf (§ 6.2) : politiques, restrictives, droits par colonne | 5 |

### 7.1 Conflits entre VSW et le kit, et leur solution
| Conflit | Solution |
|---|---|
| Kit `leads` / `tasks` / `activities` ; VSW `vsw_leads` / `vsw_lead_tasks` / `vsw_lead_activities` | Garder les noms VSW (Q5) ; adapter le SQL du kit et poser `LCAP_LEADS_TABLE` |
| Kit `admin_audit_log`, `privacy_requests` ; VSW `vsw_admin_audit_log`, `vsw_privacy_requests` (colonnes proches, `admin` ≠ `actor`) | **Fusion** : une seule table, forme du kit, nom VSW |
| Kit `vsw_rate_limit_hits` (empreintes) ; VSW `vsw_rate_limits` (clé lisible) | Kit seul à la fin du chantier 2 |
| Kit `record_call_result` ; VSW `vsw_resultat_appel` | VSW gardée + périmètre (0203) |
| Kit `owner_id uuid` ; VSW `assigned_to text` | Ajout de `owner_id`, `assigned_to` gardé en lecture |
| Kit `0102`, `0104`, `0112` | Numéros réservés, jamais réutilisés |
| Numérotation : VSW n'a pas de numéros ; kit en `01xx` | VSW en `00xx`, kit en `01xx`, neuf du modèle en `02xx`, portail en `05xx` |

### 7.2 Vérifiable seulement dans un vrai Supabase
Les règles d'accès telles que Supabase les applique ; `auth.jwt()` (`aal`, `session_id`) et `auth.mfa_factors`
(utilisés par `mfa_session_ok()`) ; durée maximale des liens d'invitation ; réglages d'Auth (inscriptions, confirmation,
limites) ; le stockage ; les extensions (`pgcrypto`, `uuid-ossp`) ; `get_advisors` (sécurité et performance) ;
l'essai « client A / client B » du § 6.3. L'essai local de VSW (PostgreSQL 16 vide) ne couvre que la création.

---

## 8. Porte ouverte à l'option 2 (sans `tenant_id`)

Ce qu'on fait maintenant : toutes les clés primaires en `uuid` (sauf journaux en `bigint`) ; tout ce qui change d'un
client à l'autre dans `vsw_settings` et la configuration, jamais dans une migration (semences vidées) ; une seule
suite de migrations, les mêmes pour toutes les copies, modules compris ; accès par compte et par rôle.

Ce qui coûterait le plus le jour où l'on ajouterait une colonne « client » (à garder en tête, rien à faire
aujourd'hui) : les **clés uniques sans client** — `vsw_settings.key`, `vsw_email_templates (key, lang)`,
`vsw_automation_rules.key`, `vsw_job_locks.name`, compteurs de factures et de soumissions, `vsw_team_allowlist.email`,
index unique des empreintes d'effacement — et la fonction `portail_mes_comptes()`, qui deviendrait le point unique
où ajouter le client. Toute nouvelle table du modèle évite d'en ajouter de nouvelles.

---

## 9. À trancher (nouveaux points seulement)

**Décidé le 2026-11-30 : Camille a dit « oui à tout »** — chaque réponse recommandée ci-dessous est une décision.

| # | Question | Réponse recommandée |
|---|---|---|
| D1 | Les tables du kit gardent-elles leurs noms (`team_allowlist`, `subject_access_log`…) ou prennent-elles `vsw_` ? | **Préfixe `vsw_`** pour toutes (même logique que Q5) : aucune collision possible le jour où VSW, dans la base partagée avec CSF, passera aux comptes (Q3). Coût : quelques noms à changer dans le code du kit |
| D2 | `vsw_admin_audit_log` et `vsw_privacy_requests` existent déjà dans VSW : deux tables par rôle, ou fusion ? | **Fusion** sur la forme du kit (§ 7.1) |
| D3 | VSW passera aux comptes personnels dans une base **partagée avec CSF** : Auth et ses réglages y sont communs (CSF peut avoir besoin des inscriptions publiques) | Vérifier les réglages d'Auth de CSF **avant** Q3 ; si un conflit existe, sortir le CRM de VSW dans sa propre base d'abord (même règle Loi 25 que pour les clients) |
| D4 | Les 4 formulaires sans préfixe n'ont **aucune** règle d'accès dans les fichiers | `0201` dans le modèle dès le chantier 1 ; vérifier aussi la base de VSW (`get_advisors`) et ouvrir une issue si l'écart est confirmé |
| D5 | Tables des modules éteints (avis, événements, rendez-vous, facturation) : créées partout ou seulement si le module est allumé ? | **Créées partout** (une seule suite de migrations, mises à jour simples) ; vides si le module est éteint |
| D6 | Portail : le PDF et l'en-tête de facture lus par le navigateur ou fabriqués par le serveur ? | **Serveur** pour le PDF (aucune ouverture de `vsw_emetteurs`) ; navigateur pour les listes seulement |
| D7 | Durées de conservation des deux journaux | `vsw_subject_access_log` 12 mois, `vsw_admin_audit_log` 24 mois `[à confirmer]` |

---

## 10. Ce qui n'a pas été relu (à faire au chantier 1, sans changer le plan)
Colonnes exactes de `vsw_comptes`, `vsw_factures`, `vsw_soumissions`, `vsw_mcp_oauth`, `vsw_avis`, `vsw_evenements`,
`vsw_inscriptions`, `vsw_prospection` ; liste des déclencheurs (13 selon `CREER-UNE-COPIE.md`) ; présence d'une
colonne d'archivage dans VSW ; dépendances de `vsw-stagiaires.sql` ; politiques éventuelles de `vsw_avis` et
`vsw_inscriptions` (la recherche n'en a trouvé qu'une : disponibilités publiques) ; lieu des scripts d'appel relus
par le client (PRD P2 : table ou `vsw_settings`).
