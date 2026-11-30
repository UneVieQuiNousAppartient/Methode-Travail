# CRM modèle — sommaire du projet

**État au 2026-11-30 :** chaîne de documents terminée (skill `nouveau-projet`, étapes 1 à 11) ; aucun code écrit.
Prochaine action : Camille tranche I1, I2 et la révision des écarts ci-dessous, puis donne (ou non) l'accord pour la
phase 1.1 du plan.

## Documents (tous validés par Camille le 2026-11-30, sauf la section « À trancher » du plan)

| Document | Contenu | Décisions |
|---|---|---|
| `BRIEF.md` | Problème, publics, périmètre, estimation initiale (≈ 2,3-3,8 M) | base VSW, tous les modules, une copie par client, MOBOU en premier |
| `PRD.md` | Fonctions par module, critères d'acceptation, Loi 25 / LCAP | Q1-Q16 (« oui à tout ») |
| `APP-FLOW.md` | Écrans, états, parcours (équipe, portail, « nouveau client ») | — |
| `SCHEMA.md` | Tables, règles d'accès, Loi 25, ordre des migrations | N1-N7 (« oui à tout ») |
| `TRD.md` | Architecture en 5 couches, ADR, commande « nouveau client », mises à jour des copies | T1-T10 (« oui à tout ») |
| `UI-GUIDE.md` | Thème par client, écrans neufs, accessibilité (version allégée) | U1-U5 (« oui à tout ») |
| `IMPLEMENTATION-PLAN.md` | 14 phases, ≈ 4,2 M (3,3-5,4 M), palier gros | **I1, I2 à trancher** |

Étape 8 (Design System et maquettes sur Claude Design) : sautée, maquettes faites au chantier concerné (UI-GUIDE § 6).

## À trancher

1. **I1** — écart de coût (≈ 4,2 M contre 1,9-3,1 M prévus pour les chantiers 1 à 5). Recommandé : accepter, et
   reporter la phase 5.3 jusqu'à ce qu'un client demande le portail.
2. **I2** — skill `nouveau-client` à la racine de Methode-Travail seulement. Recommandé : oui (et retirer du plan 3.1 la
   modification de `modele/.claude/skills/REGISTRE.md`).
3. **Révision unique des documents** (revue croisée `qa-agent`, 2026-11-30 : **aucun bloquant**, `VERDICT QA : OK`) —
   9 écarts « à corriger » et 10 mineurs, listés ci-dessous. Recommandé : une passe de correction (≈ 60-100 k) avant la
   phase 1.1.
4. **Dépôt public** : Methode-Travail est public ; le nom « MOBOU Comptabilité Plus » y apparaît. Recommandé : le
   remplacer par « la première cliente » dans ces documents, ou rendre le dépôt privé.

## Écarts de la revue croisée

**À corriger**
1. Identifiants en double : N1-N6 et U1-U5 désignent des fonctions (PRD) et des décisions (SCHEMA, UI-GUIDE) ; R1-R4
   (PRD) et R0-R14 (TRD). Renommer les décisions (ex. D1-D7, V1-V5, RT0-RT14) et corriger les renvois du plan.
2. Décision N1 (préfixe `vsw_` sur les tables du kit) non appliquée dans SCHEMA § 3, 5, 7, TRD § 5 et le plan
   (`rate_limit_hits`, `mfa_*`, `subject_access_log`, `cron_heartbeats`) ; SCHEMA § 3 renvoie à « § 8 » au lieu de § 9.
3. Décision N6 (PDF fait par le serveur) : retirer `vsw_emetteurs` ouverte au client (SCHEMA § 6.2).
4. TRD § 2.4 étape 5 : migrations par le connecteur → **par Camille seulement** (comme SCHEMA, APP-FLOW, plan 4.3).
5. « Mon compte » (sécurité, codes de secours, clé du connecteur) sous Réglages, interdit à l'`employe` : le sortir de
   Réglages, ouvert à tous les rôles (APP-FLOW § 1.1-1.2, PRD, plan 2.1-3).
6. Adresse de connexion de la base pour l'export (TRD § 2.4 étape 12, § 8.4) : copiée à la main par Camille (T8).
7. Loi 25 : EFVP (transfert hors Québec : Vercel, Resend) à ajouter au PRD § 5 et aux accords de la phase 4.3.
8. Accord avant la première ligne aussi pour les phases 2.2 (invitations) et 5.2 (porte du portail) — plan § 6.2.
9. Phase 4.3 : étape Google Agenda (ou `rendezvous` éteint pour MOBOU) et accord pour les secrets GitHub.

**Mineurs**
- Frais mensuels : BRIEF/PRD ≈ 0-15 $ US, TRD § 4 jusqu'à ≈ 45 $ US ; aligner.
- APP-FLOW § 5.2 (7 étapes) contre TRD § 2.4 (14) ; accords écrits pour l'organisation Supabase et le domaine.
- Restes « [à confirmer] » déjà tranchés : PRD A7 (7 jours, Q15), UI-GUIDE § 3.3 (ville : non, U4).
- APP-FLOW § 3.12 : « demandez à Camille » → « Texte à recevoir ».
- SCHEMA § 1 « trois exceptions » (deux listées) ; trou 0207-0208 ; ordre de la migration kit `0110`.
- SCHEMA : `status` figé à 8 étapes contre colonnes réglables (PRD S2) ; lieu des scripts relus (P2).
- TRD § 2.1 : routes `/api/cron/battement`, « Inviter au portail » (C1), coordonnées du client (C6).
- Plan : critères manquants pour S1, S4, A10 ; 2.2-5 cite G6 à tort.
- LCAP : test de reprise du consentement tacite (6 mois / 2 ans) à prévoir.
- Registre des incidents Loi 25 : dire où il est tenu.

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
