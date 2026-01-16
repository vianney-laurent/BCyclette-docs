# Résumé B2C vs B2B2C - Front vs Backend

## 🔍 Ce qui est géré côté BACKEND (Supabase/PostgreSQL)

### 1. **Stockage du `account_type`**
- **Table `users`** : Colonne `account_type` (`'b2c'` ou `'b2b2c'`)
- **Valeur par défaut** : `'b2c'`
- **Valeur déterminée** : Lors de la création/migration de l'utilisateur

### 2. **Auto-validation des trajets** (Trigger `handle_auto_validation()`)
- **B2C** : Tous les trajets sont auto-validés (status = `'validated'`)
- **B2B2C** :
  - Trajets `personal` : Toujours auto-validés
  - Trajets `commute` : Selon `company_config.auto_validate_trips` (`'true'` ou `'false'`)

### 3. **Calcul FMD Earnings** (Fonction RPC `calculate_fmd_earnings()`)
- **B2C** : Retourne toujours `0` (pas de cagnotte)
- **B2B2C** : Calcule `SUM(distance) * fmd_rate_per_km` pour les trajets `commute` validés

### 4. **RLS (Row Level Security)**
- Les politiques RLS peuvent différencier selon `account_type` si nécessaire (pas actuellement)

---

## 📱 Ce qui est géré côté FRONT (iOS/Android)

### 1. **Affichage conditionnel**
- **FMD Cagnotte** : Affiché uniquement si `account_type = 'b2b2c'`
  - Code iOS : `appConfig.shouldShowFMD` (retourne `accountType == .b2b2c`)
- **Nom entreprise** : Affiché si `account_type = 'b2b2c'` ET `company_id IS NOT NULL`
  - Code iOS : `appConfig.shouldShowCompanyName` (retourne `accountType == .b2b2c && companyName != nil`)

### 2. **Récupération du `account_type`**
- **iOS** : `AppConfigService.fetchUserConfig()` lit `users.account_type, company_id, companies(name)`
- **Android** : Doit faire la même requête Supabase
- **Pas de config partagée** : Chaque app lit directement depuis Supabase

### 3. **Logique d'affichage**
- **FMD Card** : Condition `if appConfig.shouldShowFMD`
- **Company Name** : Condition `if appConfig.shouldShowCompanyName`
- **Auto-validation** : Gérée automatiquement côté backend (pas besoin de logique front)

---

## ✅ Réponse à la question

**Est-ce qu'il suffit de coder la même chose que côté iOS ?**

**OUI**, l'agent Android peut copier exactement la logique iOS :

1. **Service AppConfig** : Créer un `AppConfigService` qui :
   - Lit `account_type, company_id, companies(name)` depuis `users`
   - Expose `shouldShowFMD()` et `shouldShowCompanyName()`

2. **Affichage conditionnel** :
   - Afficher FMD Card uniquement si `shouldShowFMD() == true`
   - Afficher Company Name uniquement si `shouldShowCompanyName() == true`

3. **Pas de config partagée** : Chaque app lit directement depuis Supabase, donc pas besoin de config partagée.

---

## 📋 Checklist pour l'agent Android

- [ ] Créer `AppConfigService` qui lit `account_type, company_id, companies(name)` depuis `users`
- [ ] Exposer `shouldShowFMD()` qui retourne `accountType == 'b2b2c'`
- [ ] Exposer `shouldShowCompanyName()` qui retourne `accountType == 'b2b2c' && companyName != null`
- [ ] Afficher FMD Card uniquement si `shouldShowFMD() == true`
- [ ] Afficher Company Name uniquement si `shouldShowCompanyName() == true`
- [ ] Tester avec un compte B2C (pas de FMD, pas de company name)
- [ ] Tester avec un compte B2B2C (FMD visible, company name visible si présent)

---

## 🔑 Différences principales

| Aspect | Backend | Frontend |
|--------|---------|----------|
| **Storage** | Colonne `users.account_type` | Propriété `AppConfigService.accountType` |
| **Auto-validation** | Trigger `handle_auto_validation()` | ❌ Pas géré (automatique backend) |
| **FMD Calculation** | RPC `calculate_fmd_earnings()` | ❌ Pas géré (backend seulement) |
| **Affichage FMD** | ❌ Pas géré | Condition `shouldShowFMD()` |
| **Affichage Company** | ❌ Pas géré | Condition `shouldShowCompanyName()` |

---

**Conclusion** : Le backend gère la logique métier (auto-validation, calcul FMD), le frontend gère uniquement l'affichage conditionnel selon `account_type`.
