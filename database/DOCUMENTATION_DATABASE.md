# Documentation Complète de la Base de Données Supabase

**Date de génération:** 16/01/2026 à 20:44

> **Note:** Cette documentation est générée automatiquement via la fonction `generate_database_documentation()`

---

## 📋 Table des Matières

1. [Tables](#tables)
2. [Clés primaires et étrangères](#clés-primaires-et-étrangères)
3. [Index](#index)
4. [Row Level Security (RLS)](#row-level-security-rls)
5. [Fonctions](#fonctions)
6. [Triggers](#triggers)
7. [Extensions](#extensions)
8. [Résumé statistiques](#résumé-statistiques)

---

## 🗄 Tables

### Table: `app_config`

**Schema:** public

**Description:** Aucune description

#### Colonnes:

| Colonne | Type | Nullable | Défaut | Description |
|---------|------|----------|--------|-------------|
| key | text | NO |  |  |
| value | text | NO |  |  |
| description | text | YES |  |  |
| updated_at | timestamp with time zone | YES | now() |  |

---

### Table: `companies`

**Schema:** public

**Description:** Aucune description

#### Colonnes:

| Colonne | Type | Nullable | Défaut | Description |
|---------|------|----------|--------|-------------|
| id | uuid | NO | gen_random_uuid() |  |
| name | text | NO |  |  |
| fmd_budget_per_year | numeric(10,2) | YES | 0.00 |  |
| employee_count | integer(32) | YES | 0 |  |
| created_at | timestamp with time zone | YES | now() |  |
| updated_at | timestamp with time zone | YES | now() |  |

---

### Table: `company_config`

**Schema:** public

**Description:** Aucune description

#### Colonnes:

| Colonne | Type | Nullable | Défaut | Description |
|---------|------|----------|--------|-------------|
| company_id | uuid | NO |  |  |
| key | text | NO |  |  |
| value | text | NO |  |  |
| description | text | YES |  |  |
| updated_at | timestamp with time zone | YES | now() |  |

---

### Table: `rewards`

**Schema:** public

**Description:** Aucune description

#### Colonnes:

| Colonne | Type | Nullable | Défaut | Description |
|---------|------|----------|--------|-------------|
| id | uuid | NO | gen_random_uuid() |  |
| partner_name | text | NO |  |  |
| point_cost | integer(32) | NO |  |  |
| description | text | YES |  |  |
| stock_quantity | integer(32) | YES | 0 |  |
| created_at | timestamp with time zone | YES | now() |  |
| image_url | text | YES |  | URL publique de l'image ou du logo du partenaire |
| is_active | boolean | YES | true | Indique si l'offre est visible dans l'app B'Cyclette |
| priority | integer(32) | YES | 0 | Ordre d'affichage (plus grand = plus haut dans la liste) |
| min_points_required | integer(32) | YES |  | Nombre de B'Cycs nécessaires pour débloquer l'offre (par défaut = point_cost) |

---

### Table: `spatial_ref_sys`

**Schema:** public

**Description:** Aucune description

#### Colonnes:

| Colonne | Type | Nullable | Défaut | Description |
|---------|------|----------|--------|-------------|
| srid | integer(32) | NO |  |  |
| auth_name | character varying(256) | YES |  |  |
| auth_srid | integer(32) | YES |  |  |
| srtext | character varying(2048) | YES |  |  |
| proj4text | character varying(2048) | YES |  |  |

---

### Table: `trips`

**Schema:** public

**Description:** Aucune description

#### Colonnes:

| Colonne | Type | Nullable | Défaut | Description |
|---------|------|----------|--------|-------------|
| id | uuid | NO | gen_random_uuid() |  |
| user_id | uuid | NO |  |  |
| start_time | timestamp with time zone | NO |  |  |
| end_time | timestamp with time zone | YES |  |  |
| distance | double precision(53) | YES | 0.0 |  |
| points_earned | integer(32) | YES | 0 |  |
| path | USER-DEFINED | YES |  |  |
| status | text | YES | 'pending'::text | Statut du trajet: pending (en attente), validated (validé), flagged (signalé pour vérification), rejected (refusé par la RH) |
| created_at | timestamp with time zone | YES | now() |  |
| type | text | YES | 'personal'::text | Type de trajet : commute (domicile-travail) ou personal (privé) |

---

### Table: `users`

**Schema:** public

**Description:** Auth: Stores user login data within a secure schema.

#### Colonnes:

| Colonne | Type | Nullable | Défaut | Description |
|---------|------|----------|--------|-------------|
| id | uuid | NO |  |  |
| email | text | NO |  |  |
| company_id | uuid | YES |  |  |
| total_points | integer(32) | YES | 0 |  |
| carbon_saved | numeric(10,2) | YES | 0.00 |  |
| first_name | text | YES |  |  |
| last_name | text | YES |  |  |
| created_at | timestamp with time zone | YES | now() |  |
| updated_at | timestamp with time zone | YES | now() |  |
| role | text | YES | 'employee'::text |  |
| weekly_goal_km | double precision(53) | YES | 50.0 | Objectif de distance hebdomadaire en kilomètres choisi par l utilisateur |
| bike_type | text | YES | 'mechanical'::text | Type de vélo utilisé (mechanical ou electric) |
| home_address | text | YES |  | Adresse postale du domicile de l'utilisateur |
| work_address | text | YES |  | Adresse postale du lieu de travail de l'utilisateur |
| total_km | double precision(53) | YES | 0.0 |  |
| matricule | text | YES |  | Identifiant RH / Matricule de paie du collaborateur |
| account_type | text | NO | 'b2c'::text | Type de compte: b2c (grand public) ou b2b2c (entreprise) |
| super_admin | boolean | YES | false | Indique si l'utilisateur est un super-administrateur avec accès à toutes les entreprises |

---

## 🔗 Clés primaires et étrangères

### Clé primaire: `app_config`

**Colonnes:** key

---

### Clé primaire: `companies`

**Colonnes:** id

---

### Clé primaire: `company_config`

**Colonnes:** company_id, key

---

### Clé primaire: `rewards`

**Colonnes:** id

---

### Clé primaire: `spatial_ref_sys`

**Colonnes:** srid

---

### Clé primaire: `trips`

**Colonnes:** id

---

### Clé primaire: `users`

**Colonnes:** id, id

---

### Clé étrangère: `company_config.company_id`

**Référence:** `public.companies(id)`

---

### Clé étrangère: `trips.user_id`

**Référence:** `public.users(id)`

---

### Clé étrangère: `users.company_id`

**Référence:** `public.companies(id)`

---

## 📊 Index

### Index: `app_config_pkey`

**Table:** `public.app_config`

**Définition:** `CREATE UNIQUE INDEX app_config_pkey ON public.app_config USING btree (key)`

---

### Index: `companies_pkey`

**Table:** `public.companies`

**Définition:** `CREATE UNIQUE INDEX companies_pkey ON public.companies USING btree (id)`

---

### Index: `company_config_pkey`

**Table:** `public.company_config`

**Définition:** `CREATE UNIQUE INDEX company_config_pkey ON public.company_config USING btree (company_id, key)`

---

### Index: `rewards_pkey`

**Table:** `public.rewards`

**Définition:** `CREATE UNIQUE INDEX rewards_pkey ON public.rewards USING btree (id)`

---

### Index: `spatial_ref_sys_pkey`

**Table:** `public.spatial_ref_sys`

**Définition:** `CREATE UNIQUE INDEX spatial_ref_sys_pkey ON public.spatial_ref_sys USING btree (srid)`

---

### Index: `trips_pkey`

**Table:** `public.trips`

**Définition:** `CREATE UNIQUE INDEX trips_pkey ON public.trips USING btree (id)`

---

### Index: `idx_users_account_type`

**Table:** `public.users`

**Définition:** `CREATE INDEX idx_users_account_type ON public.users USING btree (account_type)`

---

### Index: `idx_users_company_account_type`

**Table:** `public.users`

**Définition:** `CREATE INDEX idx_users_company_account_type ON public.users USING btree (company_id, account_type) WHERE (company_id IS NOT NULL)`

---

### Index: `idx_users_super_admin`

**Table:** `public.users`

**Définition:** `CREATE INDEX idx_users_super_admin ON public.users USING btree (super_admin) WHERE (super_admin = true)`

---

### Index: `users_email_key`

**Table:** `public.users`

**Définition:** `CREATE UNIQUE INDEX users_email_key ON public.users USING btree (email)`

---

### Index: `users_pkey`

**Table:** `public.users`

**Définition:** `CREATE UNIQUE INDEX users_pkey ON public.users USING btree (id)`

---

## 🔒 Row Level Security (RLS)

### Table: `app_config`

**RLS activé:** Oui

#### Politique: `Enable read access for authenticated users`

- **Opération:** SELECT
- **Rôles:** {authenticated}
- **USING:** `true`

#### Politique: `Enable update for admins only`

- **Opération:** UPDATE
- **Rôles:** {public}
- **USING:** `is_admin()`
- **WITH CHECK:** `is_admin()`

---

### Table: `companies`

**RLS activé:** Oui

#### Politique: `Super admins can delete companies`

- **Opération:** DELETE
- **Rôles:** {public}
- **USING:** `is_super_admin()`

#### Politique: `Super admins can insert companies`

- **Opération:** INSERT
- **Rôles:** {public}
- **WITH CHECK:** `is_super_admin()`

#### Politique: `Super admins can update companies`

- **Opération:** UPDATE
- **Rôles:** {public}
- **USING:** `is_super_admin()`

#### Politique: `Super admins can view all companies`

- **Opération:** SELECT
- **Rôles:** {public}
- **USING:** `is_super_admin()`

---

### Table: `company_config`

**RLS activé:** Oui

#### Politique: `Admins can insert their company config`

- **Opération:** INSERT
- **Rôles:** {public}
- **WITH CHECK:** `((company_id = get_my_company_id()) AND is_admin())`

#### Politique: `Admins can update their company config`

- **Opération:** UPDATE
- **Rôles:** {public}
- **USING:** `((company_id = get_my_company_id()) AND is_admin())`

#### Politique: `Super admins can delete company_config`

- **Opération:** DELETE
- **Rôles:** {public}
- **USING:** `is_super_admin()`

#### Politique: `Super admins can insert company_config`

- **Opération:** INSERT
- **Rôles:** {public}
- **WITH CHECK:** `is_super_admin()`

#### Politique: `Super admins can update company_config`

- **Opération:** UPDATE
- **Rôles:** {public}
- **USING:** `is_super_admin()`

#### Politique: `Super admins can view all company_config`

- **Opération:** SELECT
- **Rôles:** {public}
- **USING:** `is_super_admin()`

#### Politique: `Users can read their company config`

- **Opération:** SELECT
- **Rôles:** {public}
- **USING:** `(company_id = get_my_company_id())`

---

### Table: `rewards`

**RLS activé:** Oui

#### Politique: `Authenticated users can view rewards`

- **Opération:** SELECT
- **Rôles:** {public}
- **USING:** `(auth.role() = 'authenticated'::text)`

---

### Table: `spatial_ref_sys`

**RLS activé:** Non

---

### Table: `trips`

**RLS activé:** Oui

#### Politique: `Admins can update company commute trips`

- **Opération:** UPDATE
- **Rôles:** {public}
- **USING:** `(is_admin() AND (type = 'commute'::text) AND (EXISTS ( SELECT 1
   FROM users u
  WHERE ((u.id = trips.user_id) AND (u.company_id = get_my_company_id())))))`

#### Politique: `Admins can view company commute trips`

- **Opération:** SELECT
- **Rôles:** {public}
- **USING:** `(is_admin() AND (type = 'commute'::text) AND (EXISTS ( SELECT 1
   FROM users u
  WHERE ((u.id = trips.user_id) AND (u.company_id = get_my_company_id())))))`

#### Politique: `Super admins can view all trips`

- **Opération:** SELECT
- **Rôles:** {public}
- **USING:** `is_super_admin()`

#### Politique: `Users can delete their own trips`

- **Opération:** DELETE
- **Rôles:** {public}
- **USING:** `(auth.uid() = user_id)`

#### Politique: `Users can insert their own trips`

- **Opération:** INSERT
- **Rôles:** {public}
- **WITH CHECK:** `(auth.uid() = user_id)`

#### Politique: `Users can view their own trips`

- **Opération:** SELECT
- **Rôles:** {public}
- **USING:** `(auth.uid() = user_id)`

---

### Table: `users`

**RLS activé:** Oui

#### Politique: `Admins can update colleagues`

- **Opération:** UPDATE
- **Rôles:** {public}
- **USING:** `((company_id = get_my_company_id()) AND is_admin())`

#### Politique: `Super admins can update all users`

- **Opération:** UPDATE
- **Rôles:** {public}
- **USING:** `is_super_admin()`

#### Politique: `Super admins can view all users`

- **Opération:** SELECT
- **Rôles:** {public}
- **USING:** `is_super_admin()`

#### Politique: `Users can update their own data`

- **Opération:** UPDATE
- **Rôles:** {public}
- **USING:** `(auth.uid() = id)`

#### Politique: `Users can view colleagues`

- **Opération:** SELECT
- **Rôles:** {public}
- **USING:** `(company_id = get_my_company_id())`

#### Politique: `Users can view their own data`

- **Opération:** SELECT
- **Rôles:** {public}
- **USING:** `(auth.uid() = id)`

---

## ⚙️ Fonctions

> **Note:** La documentation complète des fonctions (y compris toutes les fonctions PostGIS) est très volumineuse. Seules les fonctions métier principales sont documentées ci-dessous. Pour la liste complète, exécuter `SELECT generate_database_documentation()` dans Supabase SQL Editor.

### Fonction: `calculate_fmd_earnings`

**Schema:** public

**Description:** Aucune description

**Retourne:** numeric

**Arguments:** target_user_id uuid

**Security:** SECURITY DEFINER

**Définition:**

```sql
CREATE OR REPLACE FUNCTION public.calculate_fmd_earnings(target_user_id uuid)
 RETURNS numeric
 LANGUAGE plpgsql
 SECURITY DEFINER
AS $function$
DECLARE
    v_account_type TEXT;
    v_fmd_earnings DECIMAL(10, 2);
    v_company_id UUID;
    v_fmd_rate DECIMAL(10, 2);
BEGIN
    -- Récupérer le type de compte
    SELECT account_type, company_id INTO v_account_type, v_company_id
    FROM public.users WHERE id = target_user_id;
    
    -- MODE B2C : Pas de cagnotte
    IF v_account_type = 'b2c' THEN
        RETURN 0;
    END IF;
    
    -- MODE B2B2C : Calculer la cagnotte
    IF v_account_type = 'b2b2c' AND v_company_id IS NOT NULL THEN
        -- Récupérer le taux IKV de l'entreprise
        SELECT value::DECIMAL INTO v_fmd_rate
        FROM company_config
        WHERE company_id = v_company_id AND key = 'fmd_rate_per_km';
        
        IF v_fmd_rate IS NULL THEN v_fmd_rate := 0.25; END IF;
        
        -- Calculer uniquement sur les trajets travail validés
        SELECT COALESCE(SUM(distance) * v_fmd_rate, 0) INTO v_fmd_earnings
        FROM public.trips
        WHERE user_id = target_user_id
        AND type = 'commute'
        AND status = 'validated';
        
        RETURN COALESCE(v_fmd_earnings, 0);
    END IF;
    
    RETURN 0;
END;
$function$

```

---

### Fonction: `generate_database_documentation`

**Schema:** public

**Description:** Génère automatiquement une documentation markdown complète de la base de données (tables, RLS, fonctions, triggers, etc.)

**Retourne:** text

**Arguments:** Aucun

**Security:** SECURITY DEFINER

> **Note:** Cette fonction génère la documentation complète. Pour voir sa définition complète et toutes les autres fonctions (PostGIS, etc.), exécuter `SELECT pg_get_functiondef(oid) FROM pg_proc WHERE proname = 'generate_database_documentation'` dans Supabase SQL Editor.

---

### Fonction: `get_my_company_id`

**Schema:** public

**Description:** Retourne le company_id de l'utilisateur courant (sans récursion RLS)

**Retourne:** uuid

**Arguments:** Aucun

**Security:** SECURITY DEFINER

---

### Fonction: `is_admin`

**Schema:** public

**Description:** Vérifie si l'utilisateur courant est admin (sans récursion RLS)

**Retourne:** boolean

**Arguments:** Aucun

**Security:** SECURITY DEFINER

---

### Fonction: `is_super_admin`

**Schema:** public

**Description:** Vérifie si l'utilisateur courant est super-admin (sans récursion RLS)

**Retourne:** boolean

**Arguments:** Aucun

**Security:** SECURITY DEFINER

---

### Fonction: `refresh_user_stats`

**Schema:** public

**Description:** Fonction trigger pour mettre à jour les statistiques utilisateur

**Retourne:** trigger

**Arguments:** Aucun

**Security:** SECURITY DEFINER

---

### Fonction: `refresh_user_stats_manual`

**Schema:** public

**Description:** Recalcule les statistiques d'un utilisateur

**Retourne:** void

**Arguments:** target_user_id uuid

**Security:** SECURITY DEFINER

---

> **Note:** Il existe de nombreuses autres fonctions PostGIS (plus de 700) qui sont automatiquement créées avec l'extension PostGIS. Pour la liste complète, exécuter `SELECT generate_database_documentation()` dans Supabase SQL Editor.

---

## 🔄 Triggers

> **Note:** Pour obtenir la liste complète des triggers, exécuter `SELECT generate_database_documentation()` dans Supabase SQL Editor.

---

## 📦 Extensions

- `postgis` - Extension PostGIS pour les données géospatiales (version: 3.3.7)
- Autres extensions système PostgreSQL

> **Note:** Pour la liste complète des extensions, exécuter `SELECT generate_database_documentation()` dans Supabase SQL Editor.

---

## 📈 Résumé statistiques

**Nombre de tables:** 7

**Nombre de fonctions:** 730

**Nombre de triggers:** 3

**Nombre de politiques RLS:** 26

**Nombre d'extensions:** 8

**Nombre d'index:** 11

---

## 🔄 Comment mettre à jour cette documentation

1. Ouvrir Supabase SQL Editor
2. Exécuter la fonction: `SELECT generate_database_documentation();`
3. Copier le résultat complet
4. Remplacer le contenu de ce fichier `DOCUMENTATION_DATABASE.md` avec le résultat
5. Commit les changements

---

**⚠️ Important:** Cette documentation doit être mise à jour après chaque migration importante pour refléter l'état réel de la base de données.
