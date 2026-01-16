# 📐 Architecture B2B2C / B2C - Plan Détaillé

## 🎯 Objectif

Permettre à l'application de fonctionner en deux modes :
- **Mode B2C** : Version grand public (App Store) sans entreprise, sans cagnotte, validation automatique
- **Mode B2B2C** : Version entreprise avec dashboard, cagnotte IKV, validation RH optionnelle

---

## 📊 Architecture Backend (Supabase/PostgreSQL)

### 1. Structure de la Base de Données

#### Table `users` (modifications)
```sql
-- Colonnes existantes conservées
id UUID PRIMARY KEY
email TEXT UNIQUE NOT NULL
first_name TEXT
last_name TEXT
weekly_goal_km DOUBLE PRECISION
bike_type TEXT
home_address TEXT
work_address TEXT

-- Nouvelles colonnes pour la gestion des modes
account_type TEXT NOT NULL DEFAULT 'b2c' CHECK (account_type IN ('b2c', 'b2b2c'))
company_id UUID REFERENCES companies(id) -- NULL pour B2C, obligatoire pour B2B2C
is_company_admin BOOLEAN DEFAULT FALSE -- Admin de l'entreprise (accès dashboard)

-- Colonnes existantes (déjà présentes mais comportement différent)
total_km DOUBLE PRECISION DEFAULT 0 -- Calculé selon le mode
carbon_saved DOUBLE PRECISION DEFAULT 0 -- Calculé selon le mode
total_points INTEGER DEFAULT 0 -- Toujours calculé
```

#### Table `companies` (déjà existante, à vérifier)
```sql
id UUID PRIMARY KEY
name TEXT NOT NULL
created_at TIMESTAMP
updated_at TIMESTAMP

-- Nouvelles colonnes pour configuration entreprise
auto_validate_trips BOOLEAN DEFAULT FALSE -- Si TRUE, trajets travail auto-validés
co2_factor_per_km DOUBLE PRECISION DEFAULT 0.21
fmd_rate_per_km DOUBLE PRECISION DEFAULT 0.25 -- Taux IKV (cagnotte)
is_active BOOLEAN DEFAULT TRUE
```

#### Table `trips` (déjà existante, pas de changement structurel)
```sql
id UUID PRIMARY KEY
user_id UUID REFERENCES users(id)
start_time TIMESTAMP
end_time TIMESTAMP
distance DOUBLE PRECISION
points_earned INTEGER
path TEXT -- WKT LINESTRING
type TEXT CHECK (type IN ('commute', 'personal'))
status TEXT CHECK (status IN ('pending', 'validated', 'flagged', 'rejected'))
created_at TIMESTAMP
updated_at TIMESTAMP
```

#### Table `app_config` (nouvelle table pour configuration globale B2C)
```sql
id UUID PRIMARY KEY
key TEXT UNIQUE NOT NULL
value TEXT NOT NULL
description TEXT
updated_at TIMESTAMP
```

**Configurations B2C par défaut :**
- `auto_validate_all_trips`: `true` (tous les trajets auto-validés)
- `enable_fmd_earnings`: `false` (pas de cagnotte)
- `co2_factor_per_km`: `0.21` (facteur CO2 par défaut)

---

## 🔄 Logique Métier Backend

### 1. Fonction `handle_auto_validation()` (modifiée)

```sql
CREATE OR REPLACE FUNCTION public.handle_auto_validation()
RETURNS TRIGGER AS $$
DECLARE
    v_account_type TEXT;
    v_auto_validate BOOLEAN;
    v_company_id UUID;
BEGIN
    -- Récupérer le type de compte de l'utilisateur
    SELECT account_type, company_id INTO v_account_type, v_company_id
    FROM users WHERE id = NEW.user_id;
    
    -- MODE B2C : Tous les trajets sont auto-validés
    IF v_account_type = 'b2c' THEN
        NEW.status := 'validated';
        RETURN NEW;
    END IF;
    
    -- MODE B2B2C : Logique existante (trajets perso auto-validés)
    IF v_account_type = 'b2b2c' THEN
        -- Trajets personnels toujours auto-validés
        IF NEW.type = 'personal' THEN
            NEW.status := 'validated';
            RETURN NEW;
        END IF;
        
        -- Trajets travail : vérifier config entreprise
        IF NEW.type = 'commute' AND v_company_id IS NOT NULL THEN
            SELECT value = 'true' INTO v_auto_validate
            FROM company_config
            WHERE company_id = v_company_id AND key = 'auto_validate_trips';
            
            IF v_auto_validate THEN
                NEW.status := 'validated';
            END IF;
        END IF;
    END IF;
    
    RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;
```

### 2. Fonction `refresh_user_stats_manual()` (modifiée)

```sql
CREATE OR REPLACE FUNCTION public.refresh_user_stats_manual(target_user_id UUID)
RETURNS void AS $$
DECLARE
    v_account_type TEXT;
    v_co2_factor FLOAT;
    v_company_id UUID;
BEGIN
    -- Récupérer le type de compte
    SELECT account_type, company_id INTO v_account_type, v_company_id
    FROM users WHERE id = target_user_id;
    
    -- Récupérer le facteur CO2
    IF v_account_type = 'b2b2c' AND v_company_id IS NOT NULL THEN
        SELECT value::FLOAT INTO v_co2_factor
        FROM company_config
        WHERE company_id = v_company_id AND key = 'co2_factor_per_km';
    END IF;
    
    IF v_co2_factor IS NULL THEN
        SELECT value::FLOAT INTO v_co2_factor
        FROM app_config WHERE key = 'co2_factor_per_km';
        IF v_co2_factor IS NULL THEN v_co2_factor := 0.21; END IF;
    END IF;
    
    -- Calcul des stats (identique pour B2C et B2B2C)
    -- On inclut les trajets 'pending' et 'validated' mais pas 'flagged' ni 'rejected'
    UPDATE public.users
    SET 
        total_km = (
            SELECT COALESCE(SUM(distance), 0)
            FROM public.trips
            WHERE user_id = target_user_id
            AND status IN ('pending', 'validated')
        ),
        carbon_saved = (
            SELECT COALESCE(SUM(distance), 0) * v_co2_factor
            FROM public.trips
            WHERE user_id = target_user_id
            AND status IN ('pending', 'validated')
        ),
        total_points = (
            SELECT COALESCE(SUM(points_earned), 0)
            FROM public.trips
            WHERE user_id = target_user_id
            AND status IN ('pending', 'validated')
        ),
        updated_at = NOW()
    WHERE id = target_user_id;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;
```

### 3. Fonction `calculate_fmd_earnings()` (modifiée)

```sql
CREATE OR REPLACE FUNCTION public.calculate_fmd_earnings(target_user_id UUID)
RETURNS DECIMAL(10, 2) AS $$
DECLARE
    v_account_type TEXT;
    v_fmd_earnings DECIMAL(10, 2);
    v_company_id UUID;
    v_fmd_rate DECIMAL(10, 2);
BEGIN
    -- Récupérer le type de compte
    SELECT account_type, company_id INTO v_account_type, v_company_id
    FROM users WHERE id = target_user_id;
    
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
    END IF;
    
    RETURN COALESCE(v_fmd_earnings, 0);
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;
```

---

## 📱 Architecture Frontend (SwiftUI)

### 1. Service d'Authentification et Configuration

#### `AppConfigService.swift` (nouveau)
```swift
@MainActor
class AppConfigService: ObservableObject {
    static let shared = AppConfigService()
    
    @Published var accountType: AccountType = .b2c
    @Published var companyId: String?
    @Published var companyName: String?
    @Published var isCompanyAdmin: Bool = false
    
    enum AccountType: String, Codable {
        case b2c = "b2c"
        case b2b2c = "b2b2c"
    }
    
    func fetchUserConfig() async throws {
        // Récupérer account_type, company_id depuis le profil utilisateur
        // Déterminer le mode de l'app
    }
    
    var shouldShowFMD: Bool {
        return accountType == .b2b2c
    }
    
    var shouldShowCompanyName: Bool {
        return accountType == .b2b2c && companyName != nil
    }
}
```

### 2. Modifications des ViewModels

#### `HomeViewModel.swift` (modifications)
```swift
@MainActor
class HomeViewModel: ObservableObject {
    // ... propriétés existantes
    
    @Published var fmdEarnings: Double = 0
    private let appConfig = AppConfigService.shared
    
    func fetchStats() async {
        // ... code existant
        
        // Cagnotte : seulement si B2B2C
        if appConfig.shouldShowFMD {
            self.fmdEarnings = validatedCommuteTrips.reduce(0) { $0 + $1.distance } * FMD_RATE
        } else {
            self.fmdEarnings = 0
        }
    }
}
```

#### `ProfileViewModel.swift` (modifications)
```swift
@MainActor
class ProfileViewModel: ObservableObject {
    // ... propriétés existantes
    
    @Published var companyName: String?
    private let appConfig = AppConfigService.shared
    
    var shouldShowCompanyName: Bool {
        return appConfig.shouldShowCompanyName
    }
    
    func fetchProfile() async {
        // ... code existant
        
        // Afficher le nom de l'entreprise seulement si B2B2C
        if appConfig.accountType == .b2b2c {
            self.companyName = profile.companyName
        }
    }
}
```

### 3. Modifications des Views

#### `HomeView.swift` (modifications)
```swift
struct HomeView: View {
    @StateObject private var appConfig = AppConfigService.shared
    
    var body: some View {
        // ... code existant
        
        // Hero Card FMD : conditionnel
        if appConfig.shouldShowFMD {
            // Afficher la carte Cagnotte Mobilité
            HeroCard(...)
        }
        
        // ... reste du code
    }
}
```

#### `ProfileView.swift` (modifications)
```swift
struct ProfileView: View {
    @StateObject private var appConfig = AppConfigService.shared
    
    var body: some View {
        // ... code existant
        
        // Nom de l'entreprise : conditionnel
        if appConfig.shouldShowCompanyName {
            InfoRow(
                label: "Entreprise",
                value: viewModel.companyName ?? ""
            )
        }
        
        // ... reste du code
    }
}
```

---

## 🔐 Gestion des Utilisateurs

### 1. Création de Compte

#### Mode B2C
- Inscription standard (email/password)
- `account_type` = `'b2c'` par défaut
- `company_id` = `NULL`
- Pas de validation nécessaire

#### Mode B2B2C
- Inscription avec code d'invitation entreprise (optionnel)
- `account_type` = `'b2b2c'`
- `company_id` = ID de l'entreprise
- Peut nécessiter validation par admin entreprise

### 2. Migration des Utilisateurs Existants

```sql
-- Script de migration pour les utilisateurs existants
UPDATE users
SET account_type = CASE
    WHEN company_id IS NOT NULL THEN 'b2b2c'
    ELSE 'b2c'
END
WHERE account_type IS NULL;
```

---

## 📋 Plan d'Implémentation

### Phase 1 : Backend (Base de données)
1. ✅ Créer table `app_config` si elle n'existe pas
2. ✅ Ajouter colonnes `account_type` à `users`
3. ✅ Migrer utilisateurs existants vers B2C ou B2B2C selon `company_id`
4. ✅ Modifier fonction `handle_auto_validation()` pour gérer B2C
5. ✅ Modifier fonction `refresh_user_stats_manual()` (déjà OK)
6. ✅ Modifier fonction `calculate_fmd_earnings()` pour retourner 0 en B2C

### Phase 2 : Backend (Configuration)
1. ✅ Initialiser `app_config` avec valeurs par défaut B2C
2. ✅ Vérifier/créer table `companies` avec colonnes nécessaires
3. ✅ Vérifier table `company_config` pour configuration entreprise

### Phase 3 : Frontend (Services)
1. ✅ Créer `AppConfigService.swift`
2. ✅ Intégrer dans `SupabaseService` pour récupérer config user
3. ✅ Initialiser au démarrage de l'app

### Phase 4 : Frontend (ViewModels)
1. ✅ Modifier `HomeViewModel` pour gérer FMD conditionnel
2. ✅ Modifier `ProfileViewModel` pour afficher nom entreprise
3. ✅ Tester logique conditionnelle

### Phase 5 : Frontend (Views)
1. ✅ Modifier `HomeView` pour masquer/afficher carte FMD
2. ✅ Modifier `ProfileView` pour afficher nom entreprise
3. ✅ Tester UI conditionnelle

### Phase 6 : Tests
1. ✅ Tester mode B2C (pas de cagnotte, validation auto)
2. ✅ Tester mode B2B2C (cagnotte, validation conditionnelle)
3. ✅ Tester migration des utilisateurs existants
4. ✅ Tester création de nouveaux comptes

---

## 🎨 Détails d'Implémentation Frontend

### Composants Conditionnels

#### Carte Cagnotte (HomeView)
```swift
if appConfig.shouldShowFMD {
    HeroCard(...) // Carte Cagnotte Mobilité
}
```

#### Nom Entreprise (ProfileView)
```swift
if appConfig.shouldShowCompanyName {
    InfoRow(label: "Entreprise", value: companyName)
}
```

#### Validation des Trajets
- **B2C** : Tous les trajets sont automatiquement `validated` (backend)
- **B2B2C** : Logique existante (perso auto-validé, travail selon config)

---

## ✅ Checklist de Validation

### Backend
- [ ] Migration `account_type` créée et testée
- [ ] Fonction `handle_auto_validation()` modifiée
- [ ] Fonction `calculate_fmd_earnings()` retourne 0 en B2C
- [ ] Table `app_config` créée avec valeurs par défaut
- [ ] Utilisateurs existants migrés

### Frontend
- [ ] `AppConfigService` créé et intégré
- [ ] `HomeViewModel` adapté pour FMD conditionnel
- [ ] `ProfileViewModel` adapté pour nom entreprise
- [ ] `HomeView` masque/affiche carte FMD
- [ ] `ProfileView` affiche nom entreprise conditionnellement
- [ ] Tests B2C et B2B2C réussis

---

## 🚀 Avantages de cette Architecture

1. **Unification** : Un seul codebase, une seule base de données
2. **Flexibilité** : Changement de mode via configuration
3. **Évolutivité** : Facile d'ajouter de nouveaux modes
4. **Maintenance** : Logique centralisée dans le backend
5. **Migration** : Compatibilité avec l'existant

---

## 📝 Notes Importantes

- Les utilisateurs existants avec `company_id` seront automatiquement en mode B2B2C
- Les utilisateurs sans `company_id` seront en mode B2C
- La cagnotte n'est calculée que pour les utilisateurs B2B2C
- Les trajets B2C sont toujours validés automatiquement
- Les trajets B2B2C suivent la logique existante (perso auto-validé, travail selon config)
