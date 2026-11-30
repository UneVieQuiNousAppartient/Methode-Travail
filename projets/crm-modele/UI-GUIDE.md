# UI-GUIDE — CRM modèle (version allégée)

**Date :** 2026-11-30 · **Sources :** `BRIEF.md`, `PRD.md`, `APP-FLOW.md`, `TRD.md` (§ 1, ADR-9) du même dossier ;
jetons relevés dans `src/app/vsw.css` (bloc `:root`, lignes 7-85, et thème sombre, lignes 91-125) et
`src/config/marque.ts` du clone de VSW ; règles d'écran du kit `kits/crm/admin/PATTERNS.md` · **État :** à valider
par Camille

**Principe (décision de Camille) :** le design de Vie Solution Web est repris tel quel. On ne réinvente rien, on
n'ajoute **pas** shadcn/ui (TRD ADR-9 : aucune nouvelle dépendance, aucun second design). Ce guide dit seulement
comment une copie prend les couleurs d'un client, et à quoi ressemblent les écrans neufs.

---

## 1. Habillage par client (thème)

### 1.1 En mots simples

Chaque couleur, police et taille du site et de l'admin est rangée dans une **liste de jetons** (des noms comme
`--accent` ou `--bg-0`) en haut de `vsw.css`. Les composants n'utilisent que ces noms, jamais une couleur écrite à
la main (règle déjà contrôlée par `check-rules`). Pour habiller une copie, on change **la valeur** des jetons dans un
petit fichier de thème propre au client, et le nom, le logo et la signature dans `marque.ts`. Aucun composant n'est
touché : c'est ce qui permet de mettre à jour toutes les copies depuis le modèle sans conflit.

Fichiers propres à chaque copie (jamais écrasés par une mise à jour du modèle, TRD § 2.5) :
- `src/config/marque.ts` : nom, domaine, coordonnées, signataire et accords (`pronom`, `accordE`, `genre`), logo,
  `nomApplicationAuth`, `titresReserves`, `prefixeOutils`, `fuseau`.
- Fichier de thème du client (nom exact `[à vérifier au chantier 1]`, ex. `src/app/theme-client.css`), chargé
  **après** `vsw.css`, qui ne contient qu'un bloc `:root { … }` de jetons.
- Logo : fichiers SVG ou PNG dans `public/marque/` `[à vérifier au chantier 1]`.

### 1.2 Jetons qu'un client peut changer

| Jeton (VSW) | Rôle | Valeur VSW (relevée) |
|---|---|---|
| `--accent` | Boutons principaux, liens, focus | `oklch(0.52 0.13 220)` bleu-sarcelle |
| `--accent-2` | Second accent (pastilles, détails) | `oklch(0.50 0.19 300)` violet assombri |
| `--accent-soft`, `--accent-glow`, `--accent-hover`, `--accent-ink`, `--accent-40` | Dérivés de l'accent | calculés depuis `--accent` (`color-mix`) : suivent seuls |
| `--menu-bg`, `--menu-survol`, `--menu-pastille`, `--menu-ligne` | Barre latérale de l'admin | `#0E2A3A`, `#163B4F`, `#1C4A60`, `#2A5A72` |
| `--menu-actif-bg` / `--menu-actif-fg` | Élément actif du menu | `#2BB3D9` / `#06222E` |
| `--menu-logo-a`, `--menu-logo-b` | Couleurs du logo sur la tuile | = accents |
| `--night`, `--night-2`, `--accent-on-night` | Bandes foncées du site public | `oklch(0.21 0.045 255)`… |
| `--font-display`, `--font-body` | Polices (titres, texte) | Space Grotesk, Inter (via `next/font`) |
| Logo, nom | `marque.ts` + `public/marque/` | — |

### 1.3 Jetons fixes (le client ne les change pas)

- **Fonds et textes** `--bg-0…3`, `--fg-0…3`, `--line`, `--surface`, `--ink` : blanc cassé chaud et encre bleu nuit.
  Leurs contrastes sont déjà mesurés ; les changer remettrait en jeu toute la lisibilité de l'admin.
- **États** `--ok`, `--warn`, `--danger`, `--menu-danger*` : vert, ambre, rouge doivent garder le même sens dans
  toutes les copies (une équipe qui change d'outil ne doit pas réapprendre ce que veut dire « rouge »).
- **Mesures** : rayons (`--radius-sm` 8, `--radius` 12, `--radius-lg` 16 px, boutons 999 px), tailles de texte
  (`--fs-*`, minimum 12 px), hauteurs `--btn-h` 44 px, `--field-h` 48 px, espacements, ombres.
- **Police mono** `--font-mono` (JetBrains Mono) : sert aux codes et numéros, pas à la marque.
- **Thème sombre** (`data-theme="dark"`) : reste disponible mais **non habillé** par client au départ ; une copie
  qui le veut demande un second jeu de valeurs (voir § 7, V1).

### 1.4 Exemple : palette d'une cliente en tenue de livres (`ONBOARDING.md`)

Données reçues : marine `#1F3A5F`, sarcelle `#2BA39A`, police Inter. Contrastes **calculés à la main avec la
formule WCAG** (luminance relative), à remesurer avec un outil au chantier 4 ; fond `--bg-0` estimé à Y ≈ 0,956.

| Paire texte / fond | Rapport | AA texte (4,5:1) |
|---|---|---|
| Blanc sur marine `#1F3A5F` | 11,1:1 | Oui |
| Marine sur `--bg-0` | 10,6:1 (estimé) | Oui |
| Blanc sur sarcelle `#2BA39A` | 3,1:1 | **Non** |
| Sarcelle `#2BA39A` sur `--bg-0` | 2,9:1 (estimé) | **Non** (même sous 3:1 pour une icône) |
| Marine sur sarcelle | 3,6:1 | **Non** |
| `#06222E` (texte foncé) sur sarcelle | 5,3:1 | Oui |
| Blanc sur sarcelle foncé `#1F7A73` (proposé) | 5,1:1 | Oui |
| Sarcelle foncé `#1F7A73` sur `--bg-0` | 4,9:1 (estimé) | Oui |

Thème qui en découle (proposé, à faire accepter par la cliente) :

```css
:root {
  --accent: #1F3A5F;          /* marine : boutons, liens, focus — blanc dessus 11,1:1 */
  --accent-2: #1F7A73;        /* sarcelle foncé : texte et pastilles — 4,9:1 sur le fond */
  --menu-bg: #1F3A5F;         /* barre latérale marine, texte --menu-fg dessus */
  --menu-actif-bg: #2BA39A;   /* sarcelle d'origine, seulement avec texte foncé */
  --menu-actif-fg: #06222E;   /* 5,3:1 */
  --menu-logo-a: #1F3A5F;
  --menu-logo-b: #2BA39A;
  --font-display: var(--font-inter), "Inter", ui-sans-serif, system-ui, sans-serif;
}
```

La sarcelle d'origine `#2BA39A` reste la couleur de la marque (logo, aplats décoratifs, élément actif du menu avec
texte foncé), jamais sous un texte blanc ni comme texte sur fond clair. `--menu-survol`, `--menu-pastille`,
`--menu-ligne` : nuances du marine `[à calculer au chantier 4]`. Une seule police (Inter) pour les titres et le
texte : c'est un choix du client, pas un défaut.

### 1.5 Règle d'acceptation d'un thème

Un thème client qui fait **échouer AA** sur une seule paire utilisée (texte courant 4,5:1, gros texte et icônes
3:1, focus 3:1 contre le fond) est **refusé** : on propose la nuance foncée la plus proche, comme ci-dessus, et on
l'écrit dans le résumé montré au client. Contrôle : un test de contraste lit le fichier de thème et calcule chaque
paire de la liste du § 5 (outil exact `[à vérifier au chantier 4]`).

---

## 2. Composants repris (rien de neuf sauf § 3)

Dossier : `src/components/vsw/` (noms gardés, TRD Q5). Composants de l'admin repris tels quels : `admin-tableau`,
`admin-fiche`, `admin-fiche-jour`, `admin-journal`, `admin-filtres`, `admin-vues`, `admin-colonnes`, `admin-groupe`,
`admin-nouvelle`, `admin-boite`, `admin-brouillon-carte`, `admin-appels`, `admin-prospection`, `admin-facturation`,
`admin-fiche-facturation`, `admin-soumission`, `admin-agenda`, `admin-rdv-semaine`, `admin-prochains-rdv`,
`admin-planifier-rdv`, `admin-reglages`, `admin-consignes-ia`, `admin-connecteur`, `admin-conservation`,
`admin-sante`, `admin-stats`, `admin-rapport`, `admin-cloche`, `admin-essentiel`, `admin-ensuite`,
`admin-ia-propose`, `admin-agent-suivi`, `admin-resume`, `admin-rencontres`, `admin-projet(s)`, `admin-vie-client`,
`admin-opportunite`, `admin-retours`, `admin-modeles`, `admin-silhouette`.
Éteints avec leur module : `admin-avis`, `admin-evenements`. Retiré : `admin-stagiaires` (Q8).
`admin-porte` (porte du code d'accès partagé) est **remplacé** par les écrans de connexion du § 3.1.

Règles d'écran du kit à respecter partout (`PATTERNS.md`) :
- **[1] Confirmation maison** : carte qui nomme l'objet, bouton rouge, mot à taper pour l'irréversible (retirer un
  membre, effacer, régénérer les codes). Jamais `window.confirm`.
- **[2] Un message de réussite et un message d'erreur** par action ; réussite partielle dite (« Enregistré, mais le
  courriel n'est pas parti. »).
- **[3] Un seul message par refus 403** : le texte sert d'identifiant ; l'appelant ne répète rien.
  `mfa_required` n'est pas un refus : l'écran du code prend la place.
- **[4] Retour arrière** si le serveur refuse une modification affichée d'avance (carte du Kanban).
- **[5] Sélection groupée vidée** quand filtre, page ou onglet change.
- **[6] Rafraîchissement silencieux après modification**, une seule fois, vues dérivées comprises (Aujourd'hui).
- **[7] Fiche en page** (`?fiche=<id>`), pas en panneau : lien partageable, bouton « retour » fiable.
- **[9]** Barre latérale et barre du haut de même hauteur. **[10]** Jamais de texte blanc sur une couleur claire.
- **[11]** L'écran masque ce que le rôle ne peut pas faire, le serveur décide (403).

Un **seul composant d'état** (chargement, vide, erreur, refus, module éteint, session expirée) sert à tous les
écrans (TRD § 1.1) ; textes communs : `APP-FLOW.md` § 2.

---

## 3. Écrans neufs

Mise en page commune des écrans d'entrée : carte centrée de 400 px max sur `--bg-0`, logo du client en haut, un
seul bouton principal pleine largeur, lien secondaire en dessous. Sur téléphone (390 px) : carte pleine largeur,
marges de 16 px, clavier numérique pour les codes.

### 3.1 Connexion d'un membre, double vérification, codes de secours (chantier 2)

| Écran | Contenu | États |
|---|---|---|
| Connexion | « Connexion à l'espace de <nom> » ; Courriel ; Mot de passe (bouton Afficher) ; « Se connecter » ; « Mot de passe oublié ? » | Chargement : « Connexion… » désactivé · Erreur : « Courriel ou mot de passe incorrect. » · Verrou : « Trop d'essais. Réessayez dans une heure. » · Hors équipe : « Ce compte n'a pas accès à cet espace. » · Réseau : « Impossible de joindre le serveur. Réessayer » |
| Inscription (1re fois) | 1. Installer une application d'authentification (Google Authenticator, Microsoft Authenticator…) ; 2. Code QR + clé à copier (mono) ; 3. « Entrez le code à 6 chiffres » | Code faux : « Code incorrect. Vérifiez l'heure de votre téléphone. » |
| Codes de secours | 10 codes en grille mono, « Copier », « Télécharger » ; case « Je les ai notés en lieu sûr » obligatoire avant « Continuer » | Affichés **une seule fois** : le dire en gras |
| Code | 6 cases (un seul champ `inputmode="numeric"`, `autocomplete="one-time-code"`) ; case « Se souvenir de cet appareil 30 jours » cochée ; « Utiliser un code de secours » | « Code incorrect. » · 5 échecs : « Compte verrouillé 15 minutes. » |
| Code de secours | Un champ ; avertissement « Vous devrez ensuite réinstaller votre application. » | Code déjà utilisé : « Ce code a déjà servi. » |
| Mot de passe oublié / invitation | Courriel → « Si ce compte existe, un lien vient de partir. » ; choix du mot de passe (règles affichées avant la saisie) | Lien expiré : « Ce lien n'est plus valide. Demandez-en un nouveau. » |

### 3.2 Réglages › Équipe (admin seulement)

- Liste : prénom, courriel, rôle, état (« Actif », « Invité le <date> », « Invitation expirée »), dernière
  connexion. Actions par ligne : Changer le rôle, Renvoyer, Annuler l'invitation, Retirer (mot « retirer » à taper).
- « Inviter un membre » : courriel, prénom, rôle en boutons radio, chacun avec sa phrase :
  Administrateur « Voit tout, gère l'équipe et la vie privée. » · Gestionnaire « Voit tout, gère la facturation et
  les réglages, pas l'équipe. » · Employé « Voit seulement ses fiches et ses tâches. »
- Confirmation : « Inviter <courriel> comme <rôle> ? Un courriel avec un lien lui sera envoyé. »
- Courriel non parti : encadré `--warn` avec le lien, « Copier le lien », « Ne le montrez qu'à cette personne. »
- Dernier administrateur : boutons désactivés + « Il faut au moins un administrateur. »
- États : vide « Vous êtes seul pour l'instant. Invitez un membre. » ; chargement : squelette de 3 lignes.

### 3.3 Mon compte › Sécurité

Hors de Réglages, ouvert à **tous** les rôles (`employe` compris). Trois blocs : **Application d'authentification**
(« Remplacer », exige le code actuel) ; **Appareils de confiance** (nom lisible du navigateur, **pas** de ville, V4 ; date d'expiration,
« Oublier », « Oublier tous les appareils ») ; **Codes de secours** (« Il vous en reste 7. », « Régénérer » avec
confirmation : anciens codes annulés). Plus « Changer le mot de passe ». Vide : « Aucun appareil de confiance. »

### 3.4 Accès refusé selon le rôle

- Menu : un onglet n'apparaît que si le rôle y a droit (`/me`, confort seulement).
- Adresse ouverte directement : composant d'état « Votre rôle ne permet pas d'ouvrir cette page. Demandez à un
  administrateur. » + bouton « Retour à Aujourd'hui ». Action refusée dans une page : **un** message en bas d'écran.
- Fiche d'un autre employé : « Cette fiche n'existe pas ou n'est pas à vous. » (ne confirme pas qu'elle existe).

### 3.5 Module éteint

Composant d'état, icône neutre (pas d'alerte rouge : ce n'est pas une erreur) : « Ce module n'est pas activé pour
votre entreprise. » + « Retour à Aujourd'hui ». Réglages › Modules : liste « Allumé / Éteint » en lecture seule et
« Pour changer, demandez à <nom du fournisseur> » `[texte à recevoir : nom affiché du fournisseur]`.

### 3.6 Portail client (chantier 5, module `portail`)

Mise en page plus simple que l'admin : **pas de barre latérale**, barre du haut avec logo du client et 4 liens
(Accueil, Factures, Soumissions, Rendez-vous), « Mon compte » à droite ; sur téléphone, barre d'onglets en bas
(cibles 48 px). Aucun vocabulaire interne (« fiche », « étape », « lead »).

| Écran | Contenu | États |
|---|---|---|
| Invitation / connexion | Comme § 3.1, avec la phrase « Comme pour votre banque, nous vérifions que c'est bien vous. » `[texte à recevoir]` | Compte d'équipe : « Cet espace est réservé aux clients. » |
| Accueil | « Bonjour <prénom> » ; cartes « À faire » : soumission à accepter, facture à payer (solde, échéance), prochain rendez-vous (date, lien de la visioconférence) | Vide : « Rien en attente pour l'instant. » |
| Factures | Tableau (numéro, date, total, solde, état) ; sur téléphone, une carte par facture ; « Télécharger le PDF » | Vide : « Aucune facture. » · PDF : « Le PDF n'a pas pu être créé. Réessayer » |
| Soumissions | Liste ; ouverture ; « Accepter la soumission » avec confirmation qui rappelle le total et l'acompte | Expirée : « Cette soumission n'est plus active. Contactez <nom>. » |
| Rendez-vous | À venir / passés, lien de visioconférence | Vide : « Aucun rendez-vous. » ; module `rendezvous` éteint : lien absent |
| Mon compte | Coordonnées, Sécurité (§ 3.3 allégé), « Demander mes données », « Demander l'effacement » | Envoyé : « Votre demande est reçue. Nous vous répondrons dans les 30 jours. » `[texte à recevoir : délai]` |

Chargement : squelettes de cartes. Erreur : « Impossible de charger. Réessayer ». Donnée d'un autre client :
« Introuvable ».

---

## 4. Ton et langue

- Français québécois, vouvoiement, phrases courtes, verbes d'action sur les boutons (« Inviter le membre », puis
  message « Membre invité »). Les erreurs disent quoi faire, sans s'excuser.
- **Admin** : textes communs du modèle (ce guide, `APP-FLOW.md`), neutres, sans nom de marque en dur (lu dans
  `marque.ts`).
- **Ce que voient les clients du client** (site, courriels, portail, soumissions) : écrit **pour chaque copie**,
  selon la règle « rien que le client n'a pas dit ». Tant qu'un texte n'est pas reçu, l'écran affiche « Texte à
  recevoir » et la règle d'envoi correspondante reste éteinte.
- **Accords** selon `marque.ts` (`signataire.pronom`, `accordE`, `genre`) : « ravi » / « ravie », « Fondateur » /
  « Fondatrice ». Jamais un accord deviné.
- Titres réservés (`titresReserves`, ex. « CPA ») : jamais écrits pour un client qui n'y a pas droit.

## 5. Accessibilité

- **Contraste AA mesuré pour chaque palette client** (§ 1.5) : paires à tester = texte sur `--bg-0` et
  `--surface`, blanc sur `--accent`, texte du menu sur `--menu-bg`, `--menu-actif-fg` sur `--menu-actif-bg`, focus
  sur fond. Échec = thème refusé.
- **Clavier** : tout se fait sans souris, ordre logique ; `Échap` ferme une carte de confirmation et rend le focus au
  bouton qui l'a ouverte ; le focus va au premier champ en erreur.
- **Focus visible** sur tout élément actif (`:focus-visible` déjà présent dans `vsw.css`), anneau de couleur
  `--accent`, 2 px, décalé de 2 px.
- **Lecteur d'écran** : chaque champ a un `<label>` lié ; erreurs reliées par `aria-describedby` ; messages dans une
  zone `role="status"` (réussite) ou `role="alert"` (erreur) ; code QR toujours doublé de la clé en texte.
- **Téléphone d'abord (390 px)** ; cibles d'au moins 44 px (`--btn-h`) ; texte jamais sous 12 px ; animations
  coupées si `prefers-reduced-motion`.

## 6. Maquettes à faire (en images, avant le code)

Page `maquette-*` au chantier concerné, supprimée avant la PR. Une version ordinateur et une version 390 px.

| Écran | Chantier |
|---|---|
| Connexion, inscription (QR + codes de secours), code, code de secours | 2 |
| Réglages › Équipe (liste + invitation + lien non parti) | 2 |
| Mon compte › Sécurité | 2 |
| Composant d'état (refus, module éteint, session expirée) | 2 |
| Thème appliqué à la palette d'exemple (admin + une page publique), avec le tableau de contraste | 4 |
| Portail : accueil, factures, soumission à accepter (téléphone surtout) | 5 |

## 7. À trancher (nouveaux points seulement)

**Décidé le 2026-11-30 : Camille a dit « oui à tout »** — chaque réponse recommandée ci-dessous est une décision.

| # | Question | Réponse recommandée |
|---|---|---|
| V1 | Le thème sombre est-il proposé aux clients ? | **Non au départ** : thème clair seulement par copie ; le sombre demanderait un second jeu de couleurs et de mesures de contraste |
| V2 | Quand la couleur du client échoue AA, qui décide de la nuance de remplacement ? | **Claude propose la nuance foncée la plus proche, le client l'accepte par écrit** ; la couleur d'origine reste pour le logo et les aplats |
| V3 | Le client peut-il changer la police du texte courant ? | **Oui, une police de `next/font` (Google Fonts) seulement**, aucune police payante ni fichier fourni sans licence écrite |
| V4 | Afficher la ville approximative des appareils de confiance ? | **Non** : nom du navigateur et date suffisent ; moins de renseignements personnels (Loi 25) |
| V5 | Le portail porte-t-il le logo du client seul, ou aussi « propulsé par » le fournisseur ? | **Logo du client seul** ; mention du fournisseur dans les conditions d'utilisation seulement |
