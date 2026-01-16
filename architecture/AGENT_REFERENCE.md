# Guide de Référence pour les Agents B'Cyclette

Ce document fournit toutes les informations nécessaires pour qu'un agent puisse travailler efficacement sur le **Dashboard** (`b-cyclette-dashboard`) ou l'**Admin** (`b-cyclette-admin`) de B'Cyclette.

---

## 📋 Table des Matières

1. [Architecture Globale](#architecture-globale)
2. [Backend - Base de Données Supabase](#backend---base-de-données-supabase)
3. [Dashboard (b-cyclette-dashboard)](#dashboard-b-cyclette-dashboard)
4. [Admin (b-cyclette-admin)](#admin-b-cyclette-admin)
5. [Conventions de Code](#conventions-de-code)
6. [Points d'Attention](#points-dattention)

---

## 🏗 Architecture Globale

### Structure du Projet

```
BCyclette/
├── b-cyclette-dashboard/     # Dashboard entreprise (Next.js)
├── b-cyclette-admin/          # Super-admin (Next.js)
├── BCyclette-App/             # App iOS (Swift/SwiftUI)
└── BCyclette-Android/          # App Android (Kotlin/Jetpack Compose)
```

### Stack Technique

- **Frontend**: Next.js 14+ (App Router), TypeScript, Tailwind CSS
- **Backend**: Supabase (PostgreSQL + Auth + Storage)
- **Base de données**: PostgreSQL avec PostGIS (géolocalisation)
- **Authentification**: Supabase Auth avec Row Level Security (RLS)

---

## 🗄 Backend - Base de Données Supabase

### Schéma de Base de Données

#### Table `companies`
```sql
CREATE TABLE companies (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT NOT NULL,
    fmd_budget_per_year DECIMAL(10, 2) DEFAULT 0.00,
    employee_count INTEGER DEFAULT 0,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);
```

#### Table `users`
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
    email TEXT UNIQUE NOT NULL,
    company_id UUID REFERENCES companies(id) ON DELETE SET NULL,
    total_points INTEGER DEFAULT 0,
    carbon_saved DECIMAL(10, 2) DEFAULT 0.00,
    total_km DECIMAL(10, 2) DEFAULT 0.00,
    first_name TEXT,
    last_name TEXT,
    role TEXT DEFAULT 'employee' CHECK (role IN ('employee', 'admin')),
    super_admin BOOLEAN DEFAULT FALSE,
    account_type TEXT NOT NULL DEFAULT 'b2c' CHECK (account_type IN ('b2c', 'b2b2c')),
    home_address TEXT,
    work_address TEXT,
    matricule TEXT,
    weekly_goal_km INTEGER,
    bike_type TEXT,
    created_at TIMESTAMPTZ DEFAULT NOW(),
    updated_at TIMESTAMPTZ DEFAULT NOW()
);
```

**Colonnes importantes**:
- `role`: 'employee' ou 'admin' (pour le dashboard entreprise)
- `super_admin`: `true` pour accéder à l'admin global
- `account_type`: 'b2c' (grand public) ou 'b2b2c' (entreprise)
- `company_id`: `NULL` pour B2C, `UUID` pour B2B2C

#### Table `trips`
```sql
CREATE TABLE trips (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    start_time TIMESTAMPTZ NOT NULL,
    end_time TIMESTAMPTZ,
    distance FLOAT DEFAULT 0.0,
    points_earned INTEGER DEFAULT 0,
    path GEOGRAPHY(LineString, 4326),
    type TEXT DEFAULT 'personal' CHECK (type IN ('commute', 'personal')),
    status TEXT DEFAULT 'pending' CHECK (status IN ('pending', 'validated', 'rejected', 'flagged')),
    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

**Types de trajets**:
- `commute`: Domicile-Travail (visible par les admins entreprise)
- `personal`: Trajets personnels (privés)

**Statuts**:
- `pending`: En attente de validation
- `validated`: Validé
- `rejected`: Refusé
- `flagged`: Signalé (anomalie)

#### Table `company_config`
```sql
CREATE TABLE company_config (
    company_id UUID REFERENCES companies(id) ON DELETE CASCADE,
    key TEXT NOT NULL,
    value TEXT NOT NULL,
    description TEXT,
    updated_at TIMESTAMPTZ DEFAULT NOW(),
    PRIMARY KEY (company_id, key)
);
```

**Clés de configuration**:
- `auto_validate_trips`: 'true' ou 'false' (validation auto des trajets commute)
- `co2_factor_per_km`: '0.21' (coefficient CO2 en kg/km)
- `fmd_rate_per_km`: '0.25' (taux FMD en €/km)
- `auto_export_enabled`: 'true' ou 'false'
- `auto_export_email`: Email destinataire
- `auto_export_day`: '5' (jour du mois pour l'export)

#### Table `app_config`
```sql
CREATE TABLE app_config (
    key TEXT PRIMARY KEY,
    value TEXT NOT NULL,
    description TEXT,
    updated_at TIMESTAMPTZ DEFAULT NOW()
);
```

**Clés globales**:
- `co2_factor_per_km`: '0.21' (valeur par défaut)

#### Table `rewards`
```sql
CREATE TABLE rewards (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    partner_name TEXT NOT NULL,
    point_cost INTEGER NOT NULL,
    description TEXT,
    stock_quantity INTEGER DEFAULT 0,
    image_url TEXT,
    is_active BOOLEAN DEFAULT TRUE,
    priority INTEGER DEFAULT 0,
    min_points_required INTEGER GENERATED ALWAYS AS (point_cost) STORED,
    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

### Fonctions RPC (Remote Procedure Call)

#### `calculate_fmd_earnings(target_user_id UUID)`
Calcule les gains FMD d'un utilisateur.

**Logique**:
- **B2C**: Retourne `0` (pas de cagnotte)
- **B2B2C**: Calcule `SUM(distance) * fmd_rate_per_km` pour les trajets `commute` validés

**Usage**:
```typescript
const { data, error } = await supabase.rpc('calculate_fmd_earnings', {
  target_user_id: userId
})
// Retourne: DECIMAL(10, 2)
```

#### `refresh_user_stats_manual(target_user_id UUID)`
Recalcule les statistiques d'un utilisateur (total_km, carbon_saved, total_points).

**Usage**:
```typescript
const { error } = await supabase.rpc('refresh_user_stats_manual', {
  target_user_id: userId
})
```

### Fonctions Helper (SECURITY DEFINER)

#### `is_admin()`
Vérifie si l'utilisateur courant est admin (sans récursion RLS).

#### `is_super_admin()`
Vérifie si l'utilisateur courant est super-admin (sans récursion RLS).

#### `get_my_company_id()`
Retourne le `company_id` de l'utilisateur courant (sans récursion RLS).

### Row Level Security (RLS)

#### Principe
Toutes les tables ont RLS activé. Les politiques déterminent qui peut lire/modifier quelles données.

#### Politiques Principales

**Table `users`**:
- `Users can view their own data`: Un utilisateur peut voir son propre profil
- `Users can view colleagues`: Les utilisateurs voient leurs collègues (même `company_id`)
- `Admins can update colleagues`: Les admins peuvent modifier les utilisateurs de leur entreprise
- `Super admins can view all users`: Les super-admins voient tous les utilisateurs
- `Super admins can update all users`: Les super-admins peuvent modifier tous les utilisateurs

**Table `trips`**:
- `Users can view their own trips`: Un utilisateur voit ses propres trajets
- `Admins can view company commute trips`: Les admins voient les trajets `commute` de leur entreprise
- `Admins can update company commute trips`: Les admins peuvent valider/refuser les trajets `commute`
- `Super admins can view all trips`: Les super-admins voient tous les trajets

**Table `companies`**:
- `Super admins can view all companies`: Les super-admins voient toutes les entreprises
- `Super admins can insert/update/delete companies`: Les super-admins gèrent les entreprises

**Table `company_config`**:
- `Users can read their company config`: Les utilisateurs lisent la config de leur entreprise
- `Admins can update their company config`: Les admins modifient la config de leur entreprise
- `Super admins can view/insert/update/delete all company_config`: Les super-admins gèrent toutes les configs

### Triggers

#### `handle_new_user()`
Créé automatiquement un enregistrement dans `users` lors de l'inscription via Supabase Auth.

#### `handle_auto_validation()`
Valide automatiquement les trajets selon la logique:
- **B2C**: Tous les trajets sont auto-validés
- **B2B2C**: 
  - Trajets `personal`: Toujours auto-validés
  - Trajets `commute`: Auto-validés si `auto_validate_trips = 'true'` dans `company_config`

#### `tr_update_user_stats`
Recalcule automatiquement `total_km`, `carbon_saved`, `total_points` lors de l'insertion/modification/suppression d'un trajet.

#### `init_company_config()`
Initialise la configuration par défaut d'une entreprise lors de sa création.

### Migrations Importantes

Les migrations sont dans `b-cyclette-dashboard/supabase/migrations/`:

1. **`20260109_init_schema.sql`**: Schéma initial
2. **`20260109_add_roles.sql`**: Ajout des rôles admin/employee
3. **`20260109_fix_rls_recursion.sql`**: Correction récursion RLS avec `is_admin()`
4. **`20260110_multi_tenant_migration.sql`**: Support multi-tenant (company_config)
5. **`20260110_fix_rls_recursion_multitenant.sql`**: Correction récursion avec `get_my_company_id()`
6. **`20260115_001_add_account_type.sql`**: Ajout B2C/B2B2C
7. **`20260115_003_update_auto_validation_function.sql`**: Logique auto-validation B2C/B2B2C
8. **`20260115_004_update_fmd_earnings_function.sql`**: Calcul FMD selon account_type
9. **`20260116_add_super_admin.sql`**: Ajout super-admin
10. **`20260116_fix_super_admin_rls_recursion.sql`**: Correction récursion avec `is_super_admin()`

---

## 📊 Dashboard (b-cyclette-dashboard)

### Description
Portail d'administration pour les entreprises (RH, Managers) pour gérer leur flotte de vélos et le FMD.

### Rôles
- **Employee**: Accès refusé (redirection)
- **Admin**: Accès complet

### Structure

```
b-cyclette-dashboard/
├── app/
│   ├── (dashboard)/          # Routes protégées
│   │   ├── page.tsx          # Dashboard principal (stats)
│   │   ├── users/            # Gestion utilisateurs
│   │   ├── stats/            # Statistiques détaillées
│   │   ├── settings/         # Paramètres entreprise
│   │   └── export/           # Exports CSV
│   ├── login/                # Connexion
│   └── layout.tsx            # Layout global
├── components/                # Composants réutilisables
├── utils/                    # Utilitaires (config.ts)
└── middleware.ts             # Protection des routes
```

### Routes Protégées

Toutes les routes sous `(dashboard)/` nécessitent:
1. Authentification (session Supabase)
2. Rôle `admin` (vérifié côté serveur)

### Middleware

Le middleware (`middleware.ts`) :
- Rafraîchit la session Supabase
- Redirige vers `/login` si non authentifié
- Redirige vers `/` si authentifié et sur `/login`

**Note**: La vérification du rôle `admin` se fait dans les composants serveur, pas dans le middleware.

### Fonctionnalités Principales

#### 1. Validation des Trajets
- Liste des trajets `commute` en statut `pending`
- Actions: Valider (`validated`) ou Refuser (`rejected`)

#### 2. Statistiques
- KPIs: Total Km, CO2 économisé, Montant FMD, Nombre de collaborateurs
- Graphique mensuel des kilomètres

#### 3. Gestion Utilisateurs
- Liste filtrable/triable des collaborateurs
- Modification des rôles (Employee/Admin)
- Vue détaillée avec historique des trajets
- Export CSV individuel

#### 4. Exports Comptables
- Export mensuel global au format CSV

### Configuration

**`.env.local`**:
```env
NEXT_PUBLIC_SUPABASE_URL=votre_url_supabase
NEXT_PUBLIC_SUPABASE_ANON_KEY=votre_cle_anon_publique
```

### Points Importants

1. **Multi-tenant**: Les admins ne voient que les données de leur `company_id`
2. **RLS**: Les requêtes Supabase respectent automatiquement les politiques RLS
3. **Trajets commute uniquement**: Les admins ne voient que les trajets `type = 'commute'`
4. **Config par entreprise**: Utiliser `company_config` pour les paramètres spécifiques

---

## 🔐 Admin (b-cyclette-admin)

### Description
Interface super-administration pour gérer toutes les entreprises, utilisateurs et configurations globales.

### Rôles
- **Super-admin uniquement**: Accès via `users.super_admin = true`

### Structure

```
b-cyclette-admin/
├── app/
│   ├── (admin)/              # Routes protégées
│   │   ├── companies/        # Gestion entreprises
│   │   ├── users/            # Gestion utilisateurs
│   │   ├── app-config/       # Configuration globale
│   │   └── stats/            # Statistiques globales
│   ├── login/                # Connexion super-admin
│   └── layout.tsx            # Layout global
├── components/               # Composants réutilisables
├── lib/                     # Clients Supabase
│   ├── supabase-server.ts   # Client serveur (avec cookies)
│   └── supabase.ts          # Client admin (service_role)
├── utils/                   # Utilitaires (auth.ts)
└── middleware.ts            # Protection super-admin
```

### Routes Protégées

Toutes les routes sous `(admin)/` nécessitent:
1. Authentification (session Supabase)
2. `super_admin = true` (vérifié dans le middleware)

### Middleware

Le middleware (`middleware.ts`) :
- Rafraîchit la session Supabase avec `@supabase/ssr`
- Vérifie `super_admin` avec `createAdminClient()` (bypass RLS)
- Redirige vers `/login` si non super-admin
- Redirige vers `/companies` si super-admin et sur `/login`

**Important**: Le middleware utilise `createAdminClient()` (service_role) pour vérifier `super_admin` sans être bloqué par RLS.

### Clients Supabase

#### `createServerClient()` (`lib/supabase-server.ts`)
Client serveur avec gestion des cookies (pour les composants serveur).

#### `createAdminClient()` (`lib/supabase.ts`)
Client admin avec `SUPABASE_SERVICE_ROLE_KEY` (bypass RLS) - **UNIQUEMENT pour les vérifications d'autorisation**.

### Fonctionnalités Principales

#### 1. Gestion des Entreprises
- Créer, modifier, supprimer des entreprises
- Voir toutes les entreprises (pas de filtre multi-tenant)

#### 2. Gestion des Utilisateurs
- Voir tous les utilisateurs (toutes entreprises)
- Créer le premier admin d'une entreprise
- Modifier les rôles et `super_admin`

#### 3. Configuration Globale
- Gérer `app_config` (valeurs par défaut)

#### 4. Configuration par Entreprise
- Gérer `company_config` pour chaque entreprise

#### 5. Statistiques
- Vue d'ensemble de toutes les entreprises

### Configuration

**`.env.local`**:
```env
NEXT_PUBLIC_SUPABASE_URL=votre_url_supabase
NEXT_PUBLIC_SUPABASE_ANON_KEY=votre_cle_anon_publique
SUPABASE_SERVICE_ROLE_KEY=votre_cle_service_role  # IMPORTANT pour createAdminClient()
```

### Points Importants

1. **Service Role Key**: Nécessaire pour `createAdminClient()` (bypass RLS)
2. **Vérification super-admin**: Toujours utiliser `createAdminClient()` dans le middleware
3. **RLS**: Les super-admins ont des politiques RLS spéciales pour voir toutes les données
4. **Pas de multi-tenant**: Les super-admins voient toutes les entreprises

---

## 📝 Conventions de Code

### TypeScript

#### Types Principaux

**Dashboard** (`b-cyclette-dashboard`):
- Types définis dans les composants ou via Supabase générés

**Admin** (`b-cyclette-admin/types/index.ts`):
```typescript
export interface Company {
  id: string
  name: string
  fmd_budget_per_year: number
  employee_count: number
  created_at: string
  updated_at: string
}

export interface User {
  id: string
  email: string
  first_name: string | null
  last_name: string | null
  role: 'admin' | 'employee'
  super_admin: boolean
  company_id: string | null
  account_type: 'b2c' | 'b2b2c'
  created_at: string
}

export interface CompanyConfig {
  company_id: string
  key: string
  value: string
  description: string | null
  updated_at: string
}

export interface AppConfig {
  key: string
  value: string
  description: string | null
  updated_at: string
}
```

### Composants Serveur vs Client

- **Server Components** (par défaut): Pour les données, pas de `'use client'`
- **Client Components**: Ajouter `'use client'` en haut du fichier

### Authentification

#### Dashboard
```typescript
import { createServerClient } from '@/utils/supabase/server'

const supabase = await createServerClient()
const { data: { user } } = await supabase.auth.getUser()

// Vérifier le rôle admin
const { data: userData } = await supabase
  .from('users')
  .select('role')
  .eq('id', user.id)
  .single()

if (userData?.role !== 'admin') {
  redirect('/login')
}
```

#### Admin
```typescript
import { createServerClient } from '@/lib/supabase-server'
import { isSuperAdmin } from '@/utils/auth'

const isAdmin = await isSuperAdmin()
if (!isAdmin) {
  redirect('/login')
}
```

### Requêtes Supabase

#### Avec RLS (normal)
```typescript
const { data, error } = await supabase
  .from('users')
  .select('*')
  .eq('company_id', companyId)
```

#### Bypass RLS (admin uniquement)
```typescript
import { createAdminClient } from '@/lib/supabase'

const adminClient = createAdminClient()
const { data, error } = await adminClient
  .from('users')
  .select('*')
```

**⚠️ ATTENTION**: Utiliser `createAdminClient()` uniquement pour les vérifications d'autorisation, pas pour les requêtes normales.

### Gestion des Erreurs

```typescript
const { data, error } = await supabase.from('users').select('*')

if (error) {
  console.error('Error:', error)
  // Gérer l'erreur (redirection, message, etc.)
  return
}

// Utiliser data
```

### Styling

- **Tailwind CSS** pour tous les styles
- Classes utilitaires préférées aux styles inline
- Design responsive (mobile-first)

---

## ⚠️ Points d'Attention

### 1. RLS et Récursion

**Problème**: Les politiques RLS qui font `SELECT FROM users` dans leur clause `USING` peuvent créer une récursion infinie.

**Solution**: Utiliser des fonctions `SECURITY DEFINER`:
- `is_admin()`
- `is_super_admin()`
- `get_my_company_id()`

**Ne JAMAIS faire**:
```sql
-- ❌ MAUVAIS - Récursion infinie
CREATE POLICY "bad" ON users FOR SELECT
USING (
  (SELECT role FROM users WHERE id = auth.uid()) = 'admin'
);
```

**Faire**:
```sql
-- ✅ BON - Utilise une fonction SECURITY DEFINER
CREATE POLICY "good" ON users FOR SELECT
USING (public.is_admin());
```

### 2. Service Role Key

- **Nécessaire** uniquement pour `createAdminClient()` dans l'admin
- **Ne JAMAIS** utiliser pour les requêtes normales
- **Ne JAMAIS** exposer côté client

### 3. Multi-Tenant

- Les admins entreprise ne voient que les données de leur `company_id`
- Toujours filtrer par `company_id` dans les requêtes (ou laisser RLS le faire)
- Les super-admins voient tout (pas de filtre)

### 4. Types de Trajets

- `commute`: Visible par les admins entreprise
- `personal`: Privé, uniquement visible par l'utilisateur

### 5. Account Types

- **B2C**: Pas de `company_id`, tous les trajets auto-validés, pas de FMD
- **B2B2C**: Avec `company_id`, trajets commute selon config, FMD calculé

### 6. Cookies et Sessions

- Utiliser `@supabase/ssr` pour la gestion des cookies dans Next.js
- Le middleware doit rafraîchir la session à chaque requête

### 7. Migrations

- Toujours tester les migrations en local avant de les appliquer en production
- Vérifier les politiques RLS après chaque migration
- Documenter les changements de schéma

---

## 🔗 Ressources

### Documentation Supabase
- [Row Level Security](https://supabase.com/docs/guides/auth/row-level-security)
- [PostgreSQL Functions](https://supabase.com/docs/guides/database/functions)
- [Next.js Auth](https://supabase.com/docs/guides/auth/auth-helpers/nextjs)

### Documentation Next.js
- [App Router](https://nextjs.org/docs/app)
- [Server Components](https://nextjs.org/docs/app/building-your-application/rendering/server-components)
- [Middleware](https://nextjs.org/docs/app/building-your-application/routing/middleware)

---

## 📞 Support

Pour toute question ou problème:
1. Vérifier ce document en premier
2. Consulter les migrations SQL pour comprendre le schéma
3. Vérifier les politiques RLS dans les migrations
4. Examiner le code existant pour les patterns

---

**Dernière mise à jour**: Janvier 2026
