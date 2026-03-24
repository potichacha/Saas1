# Gestion Locative AI — Contexte Claude Code

## Vue d'ensemble du projet

SaaS de gestion locative automatisée pour propriétaires particuliers français.
Deux devs en parallèle : Dev Back (⚙️) et Dev Front (🎨).

---

## Stack complète

- **Frontend** : Next.js 14 App Router, shadcn/ui, Tailwind CSS
- **Backend** : Supabase (PostgreSQL + Auth + Storage + Realtime + Cron)
- **PDF** : pdf-lib
- **Emails** : Resend
- **Paiement** : Stripe (webhooks)
- **IA** : Claude Sonnet 4.6 — modèle `claude-sonnet-4-6` (Anthropic)
- **Data immo** : API DVF (data.gouv.fr, gratuite)
- **Validation SIRET** : API SIRENE (insee.fr, gratuite)
- **Déploiement** : Vercel
- **Analytics** : Plausible
- **Error tracking** : Sentry

---

## Structure du repo
```
app/
  (auth)/           → pages publiques : /login, /onboarding
  (dashboard)/      → pages protégées : /dashboard, /biens, /locataires, /paiements, /fiscal, /rentabilite
  api/              → routes API Next.js
    rents/          → gestion des loyers
    fiscal/         → pipeline IA déclaration 2044
    properties/     → CRUD des biens
    webhooks/       → Stripe webhook

components/
  ui/               → composants shadcn/ui (copy-paste, ne pas modifier)
  shared/           → composants métier réutilisables

lib/
  supabase/         → client Supabase (server + client)
  stripe/           → helpers Stripe
  resend/           → templates emails
  pdf/              → génération quittances et récapitulatifs fiscaux
  ai/               → prompts et appels Claude Sonnet 4.6
  utils/            → fonctions utilitaires

jobs/
  generate-receipts.ts   → cron 1er du mois : génération quittances
  send-reminders.ts      → cron quotidien : relances impayés

types/
  supabase.ts       → types auto-générés (ne pas modifier manuellement)
  index.ts          → types métier partagés entre Front et Back
```

---

## Schéma de base de données
```sql
owners (id, email, name, created_at)
properties (id, owner_id, address, type, surface, rent_amount, charges_amount)
tenants (id, property_id, name, email, phone, entry_date)
rents (id, tenant_id, property_id, amount, due_date, paid_at, status, comment)
documents (id, property_id, type, url, sent_at, created_at)
plans (id, owner_id, plan_type, stripe_customer_id, stripe_subscription_id)
rent_reminders (id, rent_id, type, sent_at)
```

**RLS activé sur toutes les tables.**
Un propriétaire ne voit que ses propres données — toujours vérifier côté serveur en plus du RLS.

---

## Règles métier importantes

### Quittances
- Générées le 1er de chaque mois pour tous les loyers marqués "payé"
- Mentions légales obligatoires : nom bailleur, adresse bien, période, montant HC, charges, total
- Numérotation : `YYYY-MM-BIEN_ID` (ex: 2025-01-42)
- Jamais régénérer une quittance déjà envoyée

### Relances
- J+3 : ton doux
- J+10 : ton ferme
- J+20 : mise en demeure amiable (template juridique)
- Stopper immédiatement si loyer marqué "payé"
- Jamais envoyer deux fois la même relance pour le même loyer

### Plans
- Gratuit : 1 bien max, quittances manuelles uniquement
- Premium : 15€/bien/mois, tout automatique
- Vérifier le plan dans le middleware sur chaque route protégée

### TVA
- Ce SaaS ne gère pas la TVA des loyers (loyers résidentiels = exonérés de TVA en France)
- La TVA concerne uniquement l'abonnement Stripe (20% pour les clients français)

---

## Conventions de code

### Nommage
- Composants React : PascalCase (`PropertyCard.tsx`)
- Fonctions et variables : camelCase (`generateReceipt()`)
- Fichiers de routes API : kebab-case (`/api/rents/[id]/route.ts`)
- Variables d'environnement : SCREAMING_SNAKE_CASE

### Commits
```
[BACK-01] Initialiser le schéma Supabase
[FRONT-03] Ajouter le flux onboarding
[FIX] Corriger la numérotation des quittances
[HOTFIX] Patch sécurité RLS
```

### Branches
```
feature/BACK-01-supabase-schema
feature/FRONT-03-onboarding
fix/receipt-numbering
hotfix/rls-security
```

---

## Appels API externes

### Supabase
```typescript
// Côté serveur (Server Components, API routes)
import { createServerClient } from '@/lib/supabase/server'
const supabase = createServerClient()

// Côté client (Client Components)
import { createBrowserClient } from '@/lib/supabase/client'
const supabase = createBrowserClient()
```

### Claude Sonnet 4.6 — Prompt fiscal
```typescript
const response = await fetch("https://api.anthropic.com/v1/messages", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    "x-api-key": process.env.ANTHROPIC_API_KEY!,
    "anthropic-version": "2023-06-01"
  },
  body: JSON.stringify({
    model: "claude-sonnet-4-6",
    max_tokens: 1000,
    messages: [{
      role: "user",
      content: `Tu es un assistant fiscal spécialisé en immobilier locatif français.
Voici les données de l'année ${year} pour le propriétaire :
- Loyers perçus : ${loyers}€
- Charges déductibles : travaux ${travaux}€, assurance PNO ${assurance}€, frais divers ${frais}€

Génère un récapitulatif structuré pour la déclaration 2044.
Réponds UNIQUEMENT en JSON avec les champs :
{
  "revenus_bruts": number,
  "charges_deductibles": {
    "travaux": number,
    "assurance": number,
    "frais_divers": number,
    "total": number
  },
  "revenu_net_foncier": number,
  "cases_2044": {
    "ligne_110": number,
    "ligne_230": number,
    "ligne_250": number
  }
}`
    }]
  })
})

const data = await response.json()
const result = JSON.parse(data.content[0].text)
```

### API DVF (prix immobilier)
```
GET https://api.dvf.etalab.gouv.fr/geoapi/communes/{code_insee}/dvf
```

### API SIRENE (validation SIRET)
```
GET https://api.insee.fr/entreprises/sirene/V3/siret/{siret}
Headers: Authorization: Bearer {token}
```

---

## Sécurité — règles non négociables

1. Toujours vérifier la session côté serveur (ne jamais faire confiance au client)
2. Vérifier que l'owner_id correspond à l'utilisateur connecté sur chaque requête
3. Ne jamais exposer la `SUPABASE_SERVICE_ROLE_KEY` côté client
4. Ne jamais exposer l'`ANTHROPIC_API_KEY` côté client
5. Valider tous les inputs avec Zod avant de les insérer en DB
6. Ne jamais logger des données personnelles (noms, emails, montants) dans Sentry

---

## Erreurs récurrentes à éviter

*(Cette section est mise à jour au fil du développement)*

- Ne pas oublier `await` sur les appels Supabase — ils retournent des Promises
- Toujours gérer le cas `null` sur les données Supabase (`data?.property ?? []`)
- Le cron Supabase (pg_cron) utilise le fuseau UTC — les dates doivent être converties
- pdf-lib encode en UTF-8 mais certains caractères spéciaux français nécessitent une police custom
- Les webhooks Stripe peuvent arriver en doublon — toujours vérifier si l'event a déjà été traité
- L'API Claude retourne `data.content[0].text` — toujours parser le JSON avec try/catch

---

## Commandes utiles
```bash
# Développement
npm run dev

# Générer les types Supabase
npx supabase gen types typescript --project-id [ID] > types/supabase.ts

# Tester les webhooks Stripe en local
stripe listen --forward-to localhost:3000/api/webhooks/stripe

# Lancer Claude Code
claude

# Plan Mode (planifier avant de coder)
# Shift + Tab x2 dans Claude Code
```

---

## Variables d'environnement requises
```
NEXT_PUBLIC_SUPABASE_URL
NEXT_PUBLIC_SUPABASE_ANON_KEY
SUPABASE_SERVICE_ROLE_KEY
ANTHROPIC_API_KEY
STRIPE_SECRET_KEY
STRIPE_WEBHOOK_SECRET
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY
RESEND_API_KEY
NEXT_PUBLIC_APP_URL
```

---

## Ressources

- [Documentation Supabase](https://supabase.com/docs)
- [Documentation Next.js 14](https://nextjs.org/docs)
- [Documentation shadcn/ui](https://ui.shadcn.com)
- [Documentation Stripe](https://stripe.com/docs)
- [Documentation pdf-lib](https://pdf-lib.js.org)
- [Documentation Resend](https://resend.com/docs)
- [Documentation Claude Code](https://docs.claude.ai)
- [API Anthropic](https://docs.anthropic.com)
- [API DVF](https://api.gouv.fr/les-api/api_dvf)
- [API SIRENE](https://api.gouv.fr/les-api/sirene_v3)