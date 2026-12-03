# CRM modèle — sommaire du projet

**État au 2026-11-30 :** chaîne de documents terminée (skill `nouveau-projet`, étapes 1 à 11) ; I1 et I2 décidés ;
révision unique des documents faite ; aucun code écrit. Prochaine action : Camille donne (ou non) l'accord pour la
phase 1.1 du plan.

## Documents (tous validés par Camille le 2026-11-30)

| Document | Contenu | Décisions |
|---|---|---|
| `BRIEF.md` | Problème, publics, périmètre, estimation initiale (≈ 2,3-3,8 M) | base VSW, tous les modules, une copie par client, la première cliente en premier |
| `PRD.md` | Fonctions par module, critères d'acceptation, Loi 25 / LCAP | Q1-Q16 (« oui à tout ») |
| `APP-FLOW.md` | Écrans, états, parcours (équipe, portail, « nouveau client ») | — |
| `SCHEMA.md` | Tables, règles d'accès, Loi 25, ordre des migrations | D1-D7 (« oui à tout ») |
| `TRD.md` | Architecture en 5 couches, ADR, commande « nouveau client », mises à jour des copies | T1-T10 (« oui à tout ») |
| `UI-GUIDE.md` | Thème par client, écrans neufs, accessibilité (version allégée) | V1-V5 (« oui à tout ») |
| `IMPLEMENTATION-PLAN.md` | 14 phases, ≈ 4,2 M (3,3-5,4 M), palier gros ; 5.3 reportée | I1, I2 (décidés le 2026-11-30) |

Étape 8 (Design System et maquettes sur Claude Design) : sautée, maquettes faites au chantier concerné (UI-GUIDE § 6).

## Décidé le 2026-11-30 (Camille : « oui à tout »)

1. **I1** — écart de coût accepté : ≈ 4,2 M (3,3-5,4 M) ; la phase 5.3 est reportée jusqu'à ce qu'un client demande le
   portail (plan § 1, § 2 phase 5.3, § 3, § 4, § 9).
2. **I2** — skill `nouveau-client` à la racine de Methode-Travail seulement ; la phase 3.1 ne modifie plus
   `modele/.claude/skills/REGISTRE.md`.
3. **Révision unique des documents** (revue croisée `qa-agent`, 2026-11-30 : aucun bloquant, `VERDICT QA : OK`) :
   faite le 2026-11-30, une passe, écarts ci-dessous.
4. **Nom de la cliente retiré** (dépôt public) : remplacé par « la première cliente » dans les 8 documents ;
   une recherche du nom (insensible à la casse) dans `projets/crm-modele/` ne renvoie rien.

## Écarts de la revue croisée (état après la révision du 2026-11-30)

**À corriger**
1. Identifiants en double — **corrigé** : décisions renommées D1-D7 (SCHEMA), V1-V5 (UI-GUIDE), risques RT0-RT14
   (TRD) ; renvois mis à jour dans les 8 fichiers (les fonctions N…, U…, R… du PRD gardent leur nom ; un renvoi « R5 »
   du TRD § 4 visait en fait la pause de la base : devenu RT8).
2. Préfixe `vsw_` des tables du kit — **corrigé** : SCHEMA § 3, 5, 7, TRD § 2.2, § 5, § 8.4 et plan 4.1
   (`vsw_rate_limit_hits`, `vsw_mfa_*`, `vsw_subject_access_log`, `vsw_cron_heartbeats`) ; noms de fichiers de
   migration du kit inchangés ; renvoi de SCHEMA § 3 corrigé (§ 9, D1).
3. `vsw_emetteurs` ouverte au client — **corrigé** : retirée du SCHEMA § 6.2, ajoutée aux tables jamais ouvertes (D6).
4. Migrations par le connecteur — **corrigé** : TRD § 2.4 étape 5 et APP-FLOW § 5.2 : par Camille seulement, Claude
   prépare et vérifie.
5. « Mon compte » — **corrigé** : hors Réglages, ouvert à tous les rôles (APP-FLOW § 1.1, 1.2, 3.13 ; PRD G6 et
   critère ; UI-GUIDE § 3.3 ; plan 2.1-3, 2.2, 2.2-8, 2.3).
6. Adresse de connexion de la base — **corrigé** : copiée à la main par Camille (TRD § 2.4 étape 12, § 8.4, plan 4.3).
7. EFVP — **corrigé** : PRD § 5, BRIEF § 5, accords et point d'arrêt de la phase 4.3.
8. Accord avant la première ligne pour 2.2 et 5.2 — **corrigé** : plan § 6.2 et accords des deux phases.
9. Phase 4.3 — **corrigé** : étape Google Agenda (ou `rendezvous` éteint, `[à confirmer avec la cliente]`) et accord
   pour les secrets GitHub.

**Mineurs**
- Frais mensuels — **corrigé** : ≈ 0-15 $ US au départ, jusqu'à ≈ 45 $ US avec Supabase Pro et Resend Pro (BRIEF, PRD,
  TRD § 4).
- APP-FLOW § 5.2 contre TRD § 2.4 — **corrigé** : le tableau est présenté comme résumé, le TRD fait foi ; accords
  écrits pour l'organisation Supabase et le domaine ajoutés.
- Restes « [à confirmer] » tranchés — **corrigé** : PRD A7 (7 jours, Q15), UI-GUIDE § 3.3 (pas de ville, V4).
- APP-FLOW § 3.12 — **corrigé** (« Texte à recevoir »).
- SCHEMA § 1, 0207-0208, `0110` — **corrigé** : « deux exceptions » ; 0207-0208 notés « numéros libres » ; ordre de
  `0110` signalé `[à vérifier au chantier 1]` (renuméroter n'est pas tranché ici).
- SCHEMA `status` et scripts relus — **non corrigé sur le fond : choix non tranché**, marqué `[à confirmer au
  chantier 1]` (status) et ajouté au § 10 (lieu des scripts relus, P2).
- TRD § 2.1 — **corrigé** : `/api/cron/battement` listée ; « Inviter au portail » (C1) et coordonnées (C6) ajoutées,
  noms des routes `[à confirmer au chantier 5]`.
- Plan — **corrigé** : critères 1.3-7 (S1), 2.2-9 (S4), 2.2-5 (A10 : adresse d'un membre) ; G6 retiré de 2.2-5.
- LCAP — **corrigé** : test de reprise du consentement tacite (critère 1.3-8, PRD § 5).
- Registre des incidents — **corrigé** : tenu par Camille, hors code (repris du TRD § 7 dans BRIEF et PRD).

## Coût réel de la chaîne (2026-11-30)

| Étape | Estimé | Réel (agents + session) |
|---|---|---|
| BRIEF | 30-80 k | ≈ 150 k (lectures de VSW et du kit comprises) |
| PRD + APP-FLOW | 80-200 k | ≈ 205 k |
| SCHEMA | 60-150 k | ≈ 145 k |
| TRD | 100-250 k | ≈ 157 k |
| UI-GUIDE (allégé) | 60-120 k | ≈ 81 k |
| IMPLEMENTATION-PLAN | 100-250 k | ≈ 163 k |
| Revue croisée | 60-150 k | ≈ 171 k |
| **Total** | **≈ 0,5-1,2 M** | **≈ 1,07 M** |

## Budget revu après le chantier 1 (2026-12-03, demandé par Camille)

**Réel du chantier 1** (phases 1.1 à 1.3, avec reprises, revues et corrections) : ≈ 2,0 M, pour 0,83 M au plan
(**≈ × 2,4**). Causes : arrêts à la limite d'usage et de tours (reprises), vérifications complètes relancées, revues
qui trouvent des correctifs, travail découvert (pages vitrines, droits par défaut, CI invalide), session principale
devenue très longue (chaque message relit tout).

**Reste au plan** (2.1 à 5.2, sans 5.3 reportée) : ≈ 3,2 M estimés. Au même rythme : ≈ 7,5 M. Avec les parades
ci-dessous : ≈ 4,5-5 M.

**Parades** : une nouvelle session par phase (la principale reste courte) ; un agent par phase avec assez de tours et
des commits fréquents ; une seule revue `qa-agent` par phase, `securite` seulement aux phases d'accès (2.1, 2.3, 5.1) ;
un seul passage de vérification, le reste au suivi ; Sonnet pour l'exécution d'écrans déjà approuvés (accord de Camille
requis, règle `budget-jetons.md`).

| Option | Contenu | Estimation réaliste |
|---|---|---|
| **A** | Tout le plan (chantiers 2, 4, 3, 5) | ≈ 4,5-7,5 M |
| **B (recommandée)** | Première cliente d'abord : 2.1-2.3 (comptes personnels) puis 4.1-4.3 (mise en ligne) ; chantiers 3 et 5 seulement sur demande d'un client | ≈ 2,7-4 M |
| **C** | Première cliente avec le code d'accès partagé actuel (4.1-4.3 seulement) ; comptes personnels plus tard | ≈ 1-1,5 M — revient sur la décision « comptes personnels » |

**Décidé le 2026-12-03 : option B** (Camille). Ordre : 2.1 → 2.2 → 2.3 (comptes personnels), puis 4.1 → 4.2 → 4.3 (la
première cliente en ligne) ; chantiers 3 (commande « nouveau client », mises à jour des copies) et 5 (portail) seulement
sur demande d'un client. Une nouvelle session par phase. Chantier 1 terminé (PR #1, #2, #3 de CRM-Modele fusionnées ;
Next 16.4.6 : PR #4) ; étiquette `v0.1.0` à poser par Camille dans GitHub (refusée depuis la session).
