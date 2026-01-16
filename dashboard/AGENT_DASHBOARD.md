# Guide Agent - Dashboard B'Cyclette

Document de référence rapide pour travailler sur `b-cyclette-dashboard`.

## 🎯 Contexte

Portail d'administration pour les entreprises (RH, Managers) pour gérer leur flotte de vélos et le FMD.

## 🔑 Rôles

- **Employee**: Accès refusé (redirection)
- **Admin**: Accès complet (vérifié via `users.role = 'admin'`)

## 📁 Structure

```
b-cyclette-dashboard/
├── app/
│   ├── (dashboard)/          # Routes protégées
│   │   ├── page.tsx          # Dashboard (stats)
│   │   ├── users/            # Gestion utilisateurs
│   │   ├── stats/            # Statistiques
│   │   ├── settings/         # Paramètres
│   │   └── export/           # Exports CSV
│   ├── login/                # Connexion
│   └── layout.tsx            # Layout global
├── components/               # Composants réutilisables
├── utils/                    # Utilitaires
└── middleware.ts            # Protection routes
```

## 🔐 Authentification

### Vérifier le rôle admin

```typescript
import { createServerClient } from '@/utils/supabase/server'

const supabase = await createServerClient()
const { data: { user } } = await supabase.auth.getUser()

const { data: userData } = await supabase
  .from('users')
  .select('role, company_id')
  .eq('id', user.id)
  .single()

if (userData?.role !== 'admin') {
  redirect('/login')
}
```

## 📊 Tables Principales

### `users`
- `role`: 'employee' ou 'admin'
- `company_id`: UUID de l'entreprise (multi-tenant)
- `account_type`: 'b2c' ou 'b2b2c'

### `trips`
- `type`: 'commute' (domicile-travail) ou 'personal' (privé)
- `status`: 'pending', 'validated', 'rejected', 'flagged'
- **Les admins ne voient que les trajets `commute`**

### `company_config`
- `auto_validate_trips`: 'true' ou 'false'
- `co2_factor_per_km`: '0.21'
- `fmd_rate_per_km`: '0.25'
- `auto_export_enabled`: 'true' ou 'false'
- `auto_export_email`: Email destinataire
- `auto_export_day`: '5'

## 🔍 Requêtes Typiques

### Récupérer les utilisateurs de l'entreprise

```typescript
const { data: { user } } = await supabase.auth.getUser()
const { data: userData } = await supabase
  .from('users')
  .select('company_id')
  .eq('id', user.id)
  .single()

const { data: colleagues } = await supabase
  .from('users')
  .select('*')
  .eq('company_id', userData.company_id)
```

**Note**: RLS filtre automatiquement par `company_id`.

### Récupérer les trajets commute en attente

```typescript
const { data: pendingTrips } = await supabase
  .from('trips')
  .select(`
    *,
    users:user_id (
      id,
      first_name,
      last_name,
      email
    )
  `)
  .eq('status', 'pending')
  .eq('type', 'commute')
  .order('created_at', { ascending: false })
```

**Note**: RLS filtre automatiquement par `company_id` de l'admin.

### Valider un trajet

```typescript
const { error } = await supabase
  .from('trips')
  .update({ status: 'validated' })
  .eq('id', tripId)
```

**Note**: Le trigger `tr_update_user_stats` recalcule automatiquement les stats.

### Récupérer la config de l'entreprise

```typescript
const { data: { user } } = await supabase.auth.getUser()
const { data: userData } = await supabase
  .from('users')
  .select('company_id')
  .eq('id', user.id)
  .single()

const { data: config } = await supabase
  .from('company_config')
  .select('*')
  .eq('company_id', userData.company_id)
```

### Calculer les gains FMD

```typescript
const { data: earnings, error } = await supabase.rpc('calculate_fmd_earnings', {
  target_user_id: userId
})
```

**Note**: Retourne `0` pour B2C, calcule pour B2B2C.

## ⚠️ Points d'Attention

1. **Multi-tenant**: Les admins ne voient que les données de leur `company_id`
2. **Trajets commute uniquement**: Les admins ne voient que `type = 'commute'`
3. **RLS**: Les requêtes sont automatiquement filtrées par RLS
4. **Pas de service_role**: Utiliser uniquement le client normal (avec RLS)

## 🎨 Styling

- **Tailwind CSS** pour tous les styles
- Design responsive (mobile-first)
- Utiliser les composants existants dans `components/`

## 📚 Référence Complète

Voir `AGENT_REFERENCE.md` pour les détails complets du backend et de l'architecture.
