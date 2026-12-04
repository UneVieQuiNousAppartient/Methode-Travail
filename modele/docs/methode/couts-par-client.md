# Coûts par client — quoi créer, au nom de qui, à quel plan

Demande de Camille (4 déc. 2026) : « mieux utiliser Vercel et Supabase pour limiter les frais » et « un formulaire pour mieux
s'organiser, simplifier les processus ». Se lit avec le formulaire `FORMULAIRE-NOUVEAU-CLIENT.md` (même dossier), rempli pour
chaque client par la skill `client-onboarding`.

**Prix et limites relevés le 2026-12-04, de mémoire et sur les pages des fournisseurs : `[à vérifier]` à chaque nouveau client**
(les offres changent). En dollars américains, par mois, sauf mention.

## 1. Règles qui ne changent pas

1. **Une base par client, jamais partagée** entre deux clients (Loi 25 : chaque client est responsable de ses données ;
   une fuite ne doit toucher qu'un client ; transfert possible s'il part). Même entre deux clients proches (famille, amis).
2. **Le moins cher qui reste sûr** : plan gratuit d'abord ; payant seulement quand une limite est atteinte ou qu'un
   besoin réel l'exige (inscrit au formulaire, partie B).
3. **Aucune création de compte ni de frais sans le « oui » de Camille** ; Claude prépare, Camille clique.
4. **Les frais d'un client sont dans son forfait** (montant donné par écrit après l'appel découverte, jamais sur le
   site public).
5. **Plafond de dépenses allumé** partout où il existe (Supabase « Spend Cap », Vercel « Spend Management »).

## 2. Où créer chaque service

| Service | Où le créer | Plan de départ | Quand payer | Coût si payant `[à vérifier]` |
|---|---|---|---|---|
| **GitHub** (code) | Organisation de Camille, dépôt privé `<NOM-CLIENT>` | Gratuit | Jamais pour un client seul | 0 $ |
| **Vercel** (hébergement) | Équipe `viesolution` de Camille, un projet par client | Inclus dans l'équipe | Jamais par projet ; payé par membre de l'équipe | ≈ 20 $ par membre (pas par client) ; garder **un seul membre payant** |
| **Supabase** (base) | Voir § 3 | Gratuit | Sauvegardes quotidiennes exigées, plus de 500 Mo, ou base qui ne doit jamais se mettre en pause | ≈ 10 $ par base dans l'organisation Pro de Camille (qui coûte ≈ 25 $ et couvre une base) |
| **Resend** (courriels) | **Compte gratuit au nom du client** (son domaine) ; Camille invité | Gratuit (≈ 3 000 courriels par mois, ≈ 100 par jour, 1 domaine) | Plus de 100 courriels par jour | ≈ 20 $ |
| **Domaine** | Au nom du client (il en reste propriétaire) | — | Toujours | ≈ 20-40 $ CA **par an** |
| **Google Agenda** | Compte Google du client | Gratuit | — | 0 $ |
| **Anthropic** (IA, module `ia`) | Clé au nom de Camille ou du client, **budget mensuel fixé** dans la console | Payé à l'usage | Seulement si le module IA est allumé | ≈ 1-10 $ pour un petit client |

Vercel « Hobby » (gratuit) est réservé à un usage **non commercial** : un site de client va dans l'équipe payante.

## 3. Supabase : l'arbre de décision

1. **Le client a-t-il besoin de sauvegardes quotidiennes ou d'une base toujours éveillée** (beaucoup de données,
   activité critique) ? → oui : base dans l'**organisation Pro de Camille** (≈ 10 $ par mois en plus), compris dans son forfait.
2. Sinon → **plan gratuit** :
   - Supabase limite les bases gratuites **par personne** (propriétaire ou administrateur), toutes organisations
     confondues — **≈ 2 bases gratuites** `[à vérifier sur la page des prix]`.
   - Tant que Camille a une place gratuite : **organisation gratuite au nom du client, créée par Camille**.
   - Ensuite : le client crée son compte Supabase et son organisation gratuite, et **invite Camille comme
     « Developer »** (ce rôle ne compte pas dans la limite `[à vérifier]`).
3. Plan gratuit, ce qu'on compense : aucune sauvegarde automatique → **export hebdomadaire chiffré** du CRM modèle
   (`export-hebdo.yml`) ; pause après 7 jours sans activité → le passage horaire de Vercel garde la base active
   `[à vérifier en vrai]` ; pas de durée maximale de session → déconnexion automatique dans le code (CRM modèle,
   chantier à venir).

## 4. Revue des frais (une fois par trimestre, 15 minutes)

- Supabase : chaque base de l'organisation Pro a-t-elle encore besoin du Pro ? Sinon, transférer le projet vers une
  organisation gratuite (Supabase permet le transfert de projet).
- Vercel : nombre de membres payants ; projets inactifs à supprimer ; usage proche des limites ?
- Resend, Anthropic : usage du mois contre le budget.
- Noter le total par client dans sa fiche (formulaire, partie B § B4) et ajuster le forfait au besoin.

## 5. Exemple : un petit client type (CRM modèle, sans IA)

| Poste | Par mois |
|---|---|
| GitHub, Vercel (projet), Google Agenda | 0 $ |
| Supabase gratuit (+ export hebdomadaire) | 0 $ |
| Resend gratuit | 0 $ |
| Domaine | ≈ 2-3 $ CA (≈ 30 $ CA par an) |
| **Total** | **≈ 0-3 $** ; ≈ 45 $ US au plus avec Supabase Pro (10), Resend Pro (20) et l'IA (≈ 10), plus le domaine |
