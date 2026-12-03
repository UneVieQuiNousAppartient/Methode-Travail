# BRIEF — CRM modèle (l'atelier de construction de Camille)

**Date :** 2026-11-30 · **Demandé par :** Camille (« me servir de cela pour tous mes nouveaux projets sans
recommencer » ; « un Lovable pour les CRM ? » ; option 1 retenue le 24 nov. 2026) · **Taille :** nouveau projet
(chaîne complète de la skill `nouveau-projet`) · **État :** à valider par Camille

## 1. Problème
Chaque CRM client se refait presque à la main. Le meilleur CRM de Camille, celui de Vie Solution Web (VSW), est en
service tous les jours et sert déjà de gabarit (marque dans `src/config/marque.ts`, modules allumés ou éteints dans
`src/config/modules.ts`, mode d'emploi `CREER-UNE-COPIE.md`). Mais il reste propre à VSW : 185 lignes écrivent
encore la marque en dur, les textes, le contenu et l'habillage sont ceux de VSW, la base est partagée avec CSF, et
l'admin s'ouvre avec **un seul code partagé**. Le kit CRM TypeScript (`kits/crm/ts/`), lui, a les comptes d'équipe et
la Loi 25 côté admin, mais aucun écran. La première cliente attend sa copie.

## 2. Publics
- **Public principal :** Camille (et Claude), qui démarre le CRM d'un nouveau client avec une commande
  « nouveau client » et quelques questions simples, puis l'adapte avec la méthode. Camille vend le service.
- **Utilisateurs finaux :** les petites entreprises et travailleurs autonomes du Québec (métiers déjà visés par VSW :
  comptables, garages, coiffure, ménage, etc.) et leur équipe, chacun avec son compte.
- **Clients de ces clients :** leurs données sont dans le CRM ; avec le portail, ils s'y connectent.

## 3. Objectifs (critères de réussite)
1. Un **dépôt modèle privé** (`CRM-Modele`, nom à confirmer), sorti du CRM de VSW : aucune mention de VSW
   (inventaire de la marque à zéro, règle `check-rules`), aucun texte inventé (« Texte à recevoir » à la place),
   `npm run verify` vert, base neuve installée de zéro sans erreur.
2. **Comptes personnels** dans l'admin : chaque personne a son compte, son rôle (`admin` > `gestionnaire` >
   `employe`) et la double vérification ; journal « qui a fait quoi » et journal d'accès Loi 25.
3. **Modules** du premier modèle, chacun allumable par client : socle (contacts, étapes de vente, tâches,
   « Aujourd'hui », courriels et relances, désabonnement LCAP), rendez-vous Google, factures et soumissions, poste
   d'appel et prospection, **portail client** (nouveau). Français par défaut, anglais en module.
4. Une **commande « nouveau client »** (skill + script) : crée le dépôt depuis le modèle, remplit marque et modules par
   questions, prépare base, hébergement et courriel (chaque création de compte ou de frais attend le « oui » de Camille).
5. **La première cliente en ligne** sur sa copie : deux comptes personnels (la cliente et Camille), agent `securite` OK, un courriel
   d'essai reçu. Mesure : une copie suivante coûte au plus ≈ 300 k jetons et une journée de travail de Camille.
6. **Une correction faite dans le modèle arrive dans une copie** par une PR (même principe que `methode-a-jour`).

## 4. Ce qui est réutilisé (ordre de la méthode)
1. **Projets et kit d'abord.** Base : le CRM de VSW (écrans, fiche, « Aujourd'hui », relances, moteur, rendez-vous,
   factures, soumissions, poste d'appel, connecteur Claude, effacement et conservation Loi 25, 75 fichiers de tests) et
   son gabarit (lots 1, 2, 4, 7 faits ; restent les lots 3 admin, 5 contenu, 6 habillage). Accès d'équipe : **kit TS,
   lot 2** (migrations `0103` à `0109` : rôles, double vérification, appareils de confiance, codes de secours, verrou,
   journaux), à la place du code partagé. Portail : brique JS « espaces par rôle » + `SpaceMfaGate` + leçon 6 de
   `LECONS.md` (politique restrictive sur chaque table lue par le navigateur), traduites en TypeScript.
2. **Outils reconnus :** Next.js, Supabase (Auth, RLS), Vercel, Resend, Google Agenda : ceux de VSW, sans en ajouter.
3. **Du neuf, seulement :** la commande « nouveau client » (rien n'existe ; étape 1 des « Prochaines étapes » du
   CHANGELOG), le portail client (jamais construit), la mise à jour des copies depuis le modèle.

## 5. Contraintes et risques
- **Loi 25 :** chaque client est responsable de ses données ; Camille, qui héberge, est son **sous-traitant** :
  entente écrite par client, registre des incidents (tenu par Camille, hors code), EFVP avant chaque mise en ligne
  (données transférées hors Québec : Vercel, Resend), effacement et conservation limitée actifs, données de chaque client
  dans **sa propre base** (jamais le projet partagé avec CSF). Le portail ouvre la base au public : risque le plus
  élevé, d'où la double vérification et les règles d'accès testées table par table.
- **Sécurité :** secrets neufs par copie (aucun repris de VSW), agent `securite` avant chaque mise en ligne,
  `get_advisors` sur chaque base. Base gratuite (choix de la première cliente) = aucune sauvegarde automatique : export hebdomadaire.
- **LCAP :** aucun courriel sans adresse postale et lien de désabonnement. **Titres réservés** (ex. « CPA » pour
  la première cliente) et AMF si un client est du secteur financier : vérifiés dans les textes de chaque copie.
- **Copies qui divergent :** sans mise à jour par PR, chaque copie devient un projet à part (objectif 6).
- **Hébergement :** une copie par client, sur les comptes de Camille (équipe Vercel `viesolution`, une organisation
  Supabase par client, transférable), frais inclus dans le forfait du client : ≈ 0 à 15 $ US par mois au départ (plans
  gratuits, chiffré pour la première cliente), et jusqu'à ≈ 45 $ US par mois avec Supabase Pro et Resend Pro.

## 6. Hors périmètre
- **Option 2** (un seul CRM loué à plusieurs clients) : pas construite. Ce qui la faciliterait plus tard, et qu'on
  fait quand même : tout ce qui change d'un client à l'autre vit dans la configuration et la base (jamais dans le code) ;
  migrations numérotées en un seul endroit ; rôles et règles d'accès déjà par compte ; une version du modèle notée dans
  chaque copie. Pas de colonne « client » (`tenant_id`) ni de facturation par abonnement maintenant.
- **Option 3** (le client décrit, l'IA fabrique seule) : non.
- Aucun changement dans le CRM de VSW lui-même, sauf correction remontée par PR ; contenu des sites publics des
  clients (fait dans chaque copie, avec leurs textes).

## 7. Estimation (palier **gros** : accord de Camille avant chaque chantier)
| # | Chantier | Jetons |
|---|---|---|
| 0 | Documents : PRD + APP-FLOW, SCHEMA (écarts), TRD, IMPLEMENTATION-PLAN, revue `qa-agent` (UI-GUIDE léger : design de VSW repris) | 0,4-0,7 M |
| 1 | Dépôt modèle sorti de VSW (lots 3, 5, 6 ; marque à zéro ; base neuve) | 0,4-0,6 M |
| 2 | Comptes personnels et rôles (kit TS lot 2 branché, écrans de connexion), revue `securite` | 0,3-0,5 M |
| 3 | Commande « nouveau client » + mise à jour des copies | 0,3-0,5 M |
| 4 | Copie de la première cliente et mise en ligne | 0,3-0,5 M |
| 5 | Portail client (comptes clients, règles d'accès, double vérification), revue `securite` | 0,6-1 M |
| | **Total : 6 chantiers** | **≈ 2,3-3,8 M** |

Ordre proposé : 0 → 1 → 2 → 4 (première cliente en ligne tôt) → 3 → 5. Chaque chantier : une session, une PR en brouillon.

## 8. Sources
`kits/crm/` (README, CATALOGUE, LECONS, `ts/BRIQUE.md`), CHANGELOG 1.7.x « Prochaines étapes », skills `nouveau-crm`
et `nouveau-projet` ; dépôt VieSolution---WEB : `docs/ETAT-ACTUEL.md`, `docs/projets/gabarit-site-crm/`
(IMPLEMENTATION-PLAN, CREER-UNE-COPIE), `docs/projets/cliente-tenue-de-livres/ONBOARDING.md`, `CLAUDE.md`,
`src/config/modules.ts`, `src/lib/admin-auth.ts`. **Non lus** (accès refusé à cette session) : `MEILLEURES-BRIQUES.md`
et `SOCLE-STANDARD.md` de VieSolution-CSF, à relire au chantier 0.

## 9. Décisions de Camille (2026-11-30) et questions ouvertes
**Décidé :** base = CRM de VSW ; modules = socle + rendez-vous + factures et soumissions + poste d'appel + portail
client ; une copie par client sur ses comptes, frais dans le forfait ; premier essai = la copie de la première cliente, comptes personnels.

**À trancher :**
1. Nom et place du dépôt modèle (proposé : `CRM-Modele`, privé, organisation de Camille).
2. Portail client : ce que les clients y voient (proposé : leurs factures, soumissions, rendez-vous et documents).
   La première cliente en a-t-elle besoin dès le départ, ou après sa mise en ligne (recommandé : après, chantier 5) ?
3. Le CRM de VSW passe-t-il lui aussi aux comptes personnels (recommandé : oui, après la copie de la première cliente) ?
4. Entente de sous-traitance Loi 25 type, à faire relire (par qui ?).
