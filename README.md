# SnapNote

**Les notes de frais en un geste** : l'employé photographie son ticket, une IA en lit les informations (enseigne, date, HT, TVA, TTC, catégorie), il vérifie, enregistre, et le comptable reçoit l'email avec la photo dans la minute.

Projet de démonstration « product builder » : une application complète construite avec une IA, du PRD au déploiement.

![Liste des notes et total du mois](docs/screenshots/notes.png)

## Aperçu

| Connexion (comptes créés par l'administrateur) | Lecture automatique d'un ticket par l'IA |
|---|---|
| ![Page de connexion](docs/screenshots/connexion.png) | ![Panneau « Nouvelle note » pré-rempli par l'IA](docs/screenshots/lecture-ia.png) |

<img src="docs/screenshots/mobile.png" alt="SnapNote sur téléphone" width="260" align="right">

**Sur téléphone**, le bouton « Scanner un justificatif » ouvre directement l'appareil photo.

*Les captures utilisent des données fictives (employée « Camille Martin », tickets d'exemple de `public/samples/`).*

<br clear="right">

## Ce que fait l'application

1. **Connexion** de l'employé (Supabase Auth). Pas d'inscription publique : l'administrateur crée les comptes.
2. **Photo** du ticket ou de la facture (appareil photo sur téléphone, fichier sur ordinateur).
3. **Lecture par IA** : les champs sont pré-remplis et restent modifiables ; si la lecture échoue, la saisie manuelle reste possible.
4. **Enregistrement** dans Supabase : chaque note est rattachée à son auteur (identifiant, email, date et heure du scan).
5. **Envoi automatique au comptable** par n8n : email récapitulatif avec la photo en pièce jointe, puis la note passe en « Envoyée ».

## Comment c'est construit

```
Navigateur (React + Vite)
  ├─ Supabase Auth ......... connexion de l'employé
  ├─ Supabase DB ........... table receipts (RLS : chacun ne voit que ses notes)
  ├─ Supabase Storage ...... bucket privé des photos
  └─ POST /api/extract ..... fonction Vercel → IA de vision (la clé reste côté serveur)

Supabase (webhook à chaque nouvelle note) ──> n8n ──> email au comptable + statut « envoyée »
```

| Dossier | Contenu |
|---|---|
| `src/` | application React (`components/` pour l'affichage, `lib/` pour la logique et l'accès aux données) |
| `api/` | fonction serverless Vercel de lecture des tickets par l'IA |
| `supabase/` | scripts SQL à exécuter dans l'ordre (table, catégorie carburant, temps réel) |
| `n8n/` | workflow d'envoi au comptable (`snapnote-workflow.json`, sans secret) et code du nœud de mise en forme |
| `design/` | maquette générée à partir des vrais composants |
| `public/samples/` | tickets fictifs pour tester la lecture IA |

Documents de référence : [prd.md](prd.md) (produit), [design.md](design.md) (charte), [GUIDE_NOTES.md](GUIDE_NOTES.md) (journal de construction, étape par étape).

## Lancer en local

```bash
npm install
cp .env.example .env     # puis renseigner les variables (voir ci-dessous)
npm run dev              # http://localhost:5173
npm run build            # build de production
```

Sans les variables Supabase, l'application affiche un message « Configuration manquante » au lieu d'une page blanche.

## Configuration

| Variable | Où | Rôle |
|---|---|---|
| `VITE_SUPABASE_URL` | navigateur (publique) | URL du projet Supabase |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | navigateur (publique) | clé « publishable » Supabase ; ce sont les règles RLS qui protègent les données |
| `JEDHA_AI_API_KEY` | serveur uniquement (**secrète**) | clé de l'IA de vision (API compatible OpenAI) |
| `JEDHA_AI_BASE_URL` | serveur uniquement | URL de l'API de l'IA |
| `JEDHA_AI_MODEL` | serveur uniquement (optionnel) | modèle utilisé, `openai/gpt-4.1-mini` par défaut |

Les mêmes variables sont à recréer dans Vercel (*Settings → Environment Variables*).

### Mise en place de Supabase

1. Exécuter `supabase/001_receipts.sql`, puis `002_add_fuel_category.sql` et `003_realtime.sql` dans *SQL Editor*.
2. Désactiver les inscriptions (*Authentication → Sign In / Providers*) et créer les comptes des employés à la main.

### Envoi au comptable (n8n)

1. Importer `n8n/snapnote-workflow.json` dans n8n, renseigner l'email du comptable, l'expéditeur et l'URL Supabase, puis les identifiants (secret du webhook, clé `service_role` Supabase, SMTP).
2. Dans Supabase, créer un webhook de base de données sur l'**insertion** dans `receipts`, vers l'URL du webhook n8n, avec le secret dans l'en-tête `x-snapnote-secret`.

Le détail pas à pas est dans [GUIDE_NOTES.md](GUIDE_NOTES.md#étape-5--n8n--envoi-automatique-au-comptable).

## Sécurité

- Aucun secret dans le code du navigateur : la clé de l'IA et les identifiants n8n restent côté serveur.
- RLS activée : un employé ne voit et ne modifie que ses propres notes ; le bucket des photos est privé.
- L'auteur d'une note (`user_id`, email, date) est imposé par la base, jamais envoyé par le navigateur.
- `/api/extract` refuse toute requête sans session valide et vérifie les réponses de l'IA (format, dates, cohérence HT + TVA = TTC).

## Limites

- Une note envoyée ne peut plus être supprimée ni corrigée (l'envoi est immédiat).
- La caméra exige HTTPS (ou `localhost`). Sur iPhone, ouvrir l'application dans Safari.
