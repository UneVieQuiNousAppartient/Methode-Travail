# Formulaire — nouveau client

Un seul formulaire par client, rempli au démarrage (skill `client-onboarding`), puis copié dans
`docs/projets/<slug-client>/ONBOARDING.md` du dépôt du client. **Aucun mot de passe, clé ni jeton ici** : on note
**où** est un accès, jamais sa valeur. Coûts et choix de plan : `couts-par-client.md` (même dossier).

- **Partie A** : à envoyer au client (courriel ou appel découverte). Tout ce qu'il ne fournit pas reste
  « Texte à recevoir » sur le site : rien n'est inventé.
- **Partie B** : interne (Camille et Claude). Chaque ligne cochée a une date.

---

## Partie A — à remplir par le client

### A1. Votre entreprise
| Question | Réponse |
|---|---|
| Nom de l'entreprise (tel qu'il doit paraître) | |
| Secteur, métier | |
| Titre réservé, ordre ou inscription (ex. ordre des CPA, inscription à l'AMF) ? Lequel | |
| Adresse postale (obligatoire dans chaque courriel, loi anti-pourriel) | |
| Courriel et téléphone à afficher sur le site | |
| Domaine actuel (ex. `monentreprise.ca`) ou à acheter | |
| Personne qui approuve les textes et les décisions | |

### A2. Votre image
| Question | Réponse |
|---|---|
| Logo (fichier SVG ou PNG haute qualité) | joint ☐ |
| Couleurs (code ou exemple) | |
| Sites que vous aimez (2 ou 3 adresses) | |
| Photos à utiliser (droits : les vôtres ?) | jointes ☐ |

### A3. Vos textes
| Page | Fourni ? |
|---|---|
| Accueil : en une phrase, ce que vous faites et pour qui | ☐ |
| Vos services (nom + 2-3 lignes chacun) | ☐ |
| À propos (votre parcours) | ☐ |
| Questions fréquentes | ☐ |
| Témoignages (seulement de vrais clients, avec leur accord) | ☐ |

### A4. Ce que vous voulez dans votre CRM
Cocher ce qui vous sert. Tout est déjà construit ; ce qui n'est pas coché reste éteint (et rallumable plus tard).

| Fonction | Oui | Remarque |
|---|---|---|
| Contacts, étapes de vente, tâches, « Aujourd'hui » | ✔ inclus | |
| Courriels automatiques : accusé de réception, relances | ☐ | Textes à approuver par vous |
| Rendez-vous en ligne avec Google Agenda | ☐ | Compte Google : ________ |
| Factures et rappels de paiement | ☐ | Taxes : TPS / TVQ, numéros : ________ |
| Soumissions signées en ligne | ☐ | Exige les factures |
| Poste d'appel et prospection | ☐ | |
| IA (« Rédiger avec l'IA », résumés) | ☐ | Petit coût mensuel en plus |
| Blogue, avis, événements, anglais, bulle de clavardage | ☐ | Lesquels : ________ |

### A5. Votre équipe
| Prénom | Rôle (admin / gestionnaire / employé) | Courriel de connexion |
|---|---|---|
| | | |
| | | |

Chaque personne a son compte et un code à 6 chiffres sur son téléphone (application d'authentification).

### A6. Vos données (Loi 25)
| Question | Réponse |
|---|---|
| Responsable de la protection des renseignements personnels chez vous | |
| Données à reprendre d'un ancien outil ? Lequel, combien de fiches | |
| Combien de temps garder les fiches de prospects sans suite (à décider avec vous) | |
| Entente de sous-traitance signée | ☐ |

---

## Partie B — interne (Camille et Claude)

### B1. Décisions
| Décision | Choix | Date |
|---|---|---|
| Forfait vendu (montant écrit, jamais sur le site public) | | |
| Plan Supabase (gratuit / Pro) et pourquoi (`couts-par-client.md` § 3) | | |
| Courriels : Resend gratuit au nom du client / payant | | |
| Module IA : clé de qui, budget mensuel | | |
| Mise en ligne visée | | |

### B2. Comptes créés (où, au nom de qui — jamais de valeur)
| Service | Au nom de | Plan | Fait le | Accès de Camille |
|---|---|---|---|---|
| GitHub (dépôt privé) | Camille | Gratuit | | propriétaire |
| Vercel (projet) | équipe `viesolution` | Inclus | | propriétaire |
| Supabase (base à lui seul) | | | | |
| Resend (domaine vérifié SPF, DKIM, DMARC) | | | | |
| Domaine | client | | | DNS : ☐ |
| Google Agenda (si rendez-vous) | client | | | |
| Anthropic (si IA) | | | | budget fixé ☐ |
| Plafond de dépenses allumé (Supabase, Vercel) | — | — | | ☐ |

### B3. Mise en ligne — liste à cocher
| Étape | Fait le |
|---|---|
| Marque et modules remplis (CRM modèle : `src/config/marque.ts`, `src/config/modules.ts`) | |
| Maquette du thème validée par le client | |
| Migrations appliquées par Camille | |
| Secrets entrés dans Vercel et GitHub (dont l'export hebdomadaire) | |
| Comptes de l'équipe invités, double vérification activée | |
| Revue `securite` OK | |
| EFVP faite (données hors Québec : Vercel, Resend) | |
| Courriel d'essai reçu | |
| Premier export hebdomadaire réussi | |

### B4. Coûts réels (revue trimestrielle)
| Trimestre | Supabase | Vercel | Resend | Domaine | IA | Total par mois | Forfait à ajuster ? |
|---|---|---|---|---|---|---|---|
| | | | | | | | |
