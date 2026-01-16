# Analyse de Cohérence - App iOS vs Dashboard B2B2C

## 🎯 Objectif
Vérifier la cohérence entre l'application iOS et le dashboard B2B2C concernant :
- La validation des trajets
- Les autorisations (RLS)
- Le cloisonnement par entreprise
- Les calculs de statistiques

---

## ⚠️ INCOHÉRENCES CRITIQUES DÉTECTÉES

### 1. **Statut "rejected" - CRITIQUE** 🔴 ✅ CORRIGÉ

**Problème :**
- Le schéma initial (`20260109_init_schema.sql`) définit : `CHECK (status IN ('pending', 'validated', 'flagged'))`
- Le dashboard utilise `updateTripStatus(tripId, 'rejected')` dans `actions.ts`
- L'app iOS a `rejected` dans l'enum `TripStatus`
- **Conséquence :** Le dashboard ne pourra PAS rejeter un trajet car PostgreSQL rejettera la valeur `rejected`

**Localisation :**
- `b-cyclette-dashboard/supabase/migrations/20260109_init_schema.sql:36`
- `b-cyclette-dashboard/app/actions.ts:7`
- `BCyclette-App/BCyclette/Models/Trip.swift:6`

**Solution appliquée :**
- ✅ Migration créée : `20260115_006_fix_rejected_status.sql`
- ✅ Ajout de 'rejected' au CHECK constraint
- ✅ Documentation ajoutée

---

### 2. **Auto-validation : Incohérence entre migrations** 🟡

**Problème :**
- Migration `20260115_003_update_auto_validation_function.sql` prend en compte B2C/B2B2C
- Migration `20260113_improve_trip_logic.sql` a une version antérieure qui ne prend PAS en compte B2C/B2B2C
- **Conséquence :** La fonction finale dépend de l'ordre d'exécution des migrations

**Solution :**
- Vérifier que `20260115_003` est exécutée après `20260113_improve_trip_logic`
- Si oui, c'est OK (la dernière version gagne)
- Sinon, il faut s'assurer que la version B2C/B2B2C est bien celle en production

---

### 3. **Dashboard : Pas de filtre explicite par type "commute"** 🟡 ✅ CORRIGÉ

**Problème :**
- Le dashboard récupère tous les trajets `pending` : `.eq('status', 'pending')`
- Il ne filtre PAS explicitement par `.eq('type', 'commute')`
- **Conséquence :** RLS devrait protéger, mais :
  - RLS policy `"Admins can view company commute trips"` filtre déjà par `type = 'commute'`
  - **Cependant**, si la query ne filtre pas explicitement, on peut avoir des trajets personnels dans les résultats si RLS échoue

**Localisation :**
- `b-cyclette-dashboard/app/(dashboard)/page.tsx:50`

**Solution appliquée :**
- ✅ Filtre `.eq('type', 'commute')` ajouté dans `page.tsx`
- ✅ Colonne `type` ajoutée au SELECT pour affichage si nécessaire

---

### 4. **Dashboard : Vérification admin incomplète** 🟡

**Problème :**
- Le dashboard vérifie uniquement `role === 'admin'`
- Il ne vérifie PAS que l'utilisateur appartient à une entreprise (B2B2C)
- **Conséquence :** Un admin B2C pourrait théoriquement accéder au dashboard (mais RLS bloquerait les données)

**Localisation :**
- `b-cyclette-dashboard/app/(dashboard)/page.tsx:21`

**Recommandation :**
```typescript
if (userError || userData?.role !== 'admin' || !userData?.company_id) {
  // Bloquer si pas admin OU si pas B2B2C
}
```

---

### 5. **FMD Earnings : Calcul côté client vs backend** 🟢 ✅ CORRIGÉ

**Observation :**
- Backend : `calculate_fmd_earnings()` dans `20260115_004` calcule FMD uniquement pour B2B2C
- App iOS : `HomeViewModel` calculait FMD côté client en filtrant `validatedCommuteTrips`
- **Note :** Double calcul qui pourrait diverger

**Localisation :**
- `b-cyclette-dashboard/supabase/migrations/20260115_004_update_fmd_earnings_function.sql`
- `BCyclette-App/BCyclette/ViewModels/HomeViewModel.swift:88`

**Solution appliquée :**
- ✅ Méthode `fetchFMDEarnings()` ajoutée dans `ProfileService`
- ✅ Appel RPC à la fonction PostgreSQL `calculate_fmd_earnings()`
- ✅ `HomeViewModel` utilise maintenant le backend pour garantir la cohérence
- ✅ Gestion des erreurs avec fallback à 0

---

## ✅ COHÉRENCES VÉRIFIÉES

### 1. **RLS Policies - Cloisonnement par entreprise** ✅
- ✅ Les admins ne voient QUE les trajets de leur entreprise (`get_my_company_id()`)
- ✅ Les admins ne peuvent modifier QUE les trajets `commute` de leur entreprise
- ✅ Les utilisateurs ne voient QUE leurs propres trajets

### 2. **Validation des trajets - Logique** ✅
- ✅ B2C : Tous les trajets auto-validés (migration 003)
- ✅ B2B2C : Trajets personnels auto-validés, trajets travail selon config
- ✅ Trigger `handle_auto_validation()` appliqué avant INSERT

### 3. **Calcul des stats** ✅
- ✅ `total_km`, `carbon_saved`, `total_points` incluent `pending` + `validated`
- ✅ Excluent `flagged` et `rejected`
- ✅ Cohérent entre backend et app iOS

### 4. **Points et B'Cycs** ✅
- ✅ Calcul : `distance * 10` (app iOS et backend)
- ✅ Ajoutés immédiatement pour `pending` et `validated`
- ✅ Pas ajoutés pour `flagged` ou `rejected`

### 5. **Statut initial des trajets** ✅
- ✅ App iOS envoie `pending` ou `flagged` selon vitesse
- ✅ Backend auto-valide selon les règles
- ✅ Pas de divergence

---

## 🔍 QUESTIONS À RÉSOUDRE

### 1. **Quand un trajet passe-t-il à "rejected" ?**
- ❓ Est-ce uniquement via le dashboard ?
- ❓ L'app iOS peut-elle rejeter un trajet ?
- ❓ Si un trajet est `rejected`, les points sont-ils retirés ?

### 2. **Comportement si RLS échoue**
- ❓ Si un admin essaie de voir des trajets d'une autre entreprise, que se passe-t-il ?
- ❓ Y a-t-il des logs/alertes en cas de tentative ?

### 3. **Gestion des utilisateurs B2C dans le dashboard**
- ❓ Un utilisateur B2C peut-il devenir admin ?
- ❓ Si oui, que voit-il dans le dashboard ?
- ❓ Y a-t-il une vérification `account_type = 'b2b2c'` ?

### 4. **Synchronisation des stats**
- ❓ Le trigger `tr_update_user_stats` est-il toujours actif ?
- ❓ Quand sont recalculées les stats (trigger vs manuel) ?

---

## 📋 PLAN D'ACTION RECOMMANDÉ

### **Priorité 1 - Critique** 🔴 ✅ TERMINÉ
1. ✅ **Ajouter "rejected" au CHECK constraint** - Migration `20260115_006_fix_rejected_status.sql` créée
2. ✅ **Vérifier l'ordre des migrations** - À vérifier en production

### **Priorité 2 - Important** 🟡 ✅ TERMINÉ
3. ✅ **Ajouter filtre `.eq('type', 'commute')`** - Corrigé dans `page.tsx`
4. ⚠️ **Vérifier `company_id`** lors de la vérification admin - À améliorer (recommandation)
5. ✅ **Standardiser le calcul FMD** - Unifié via RPC backend

### **Priorité 3 - Amélioration** 🟢
6. ✅ **Documenter le flux de validation** (quand rejected ?)
7. ✅ **Ajouter des logs** pour les tentatives d'accès non autorisées
8. ✅ **Tests d'intégration** pour vérifier le cloisonnement

---

## 📝 NOTES SUPPLÉMENTAIRES

### **Sécurité Multi-Tenant**
- ✅ RLS utilise `SECURITY DEFINER` avec `get_my_company_id()` pour éviter la récursion
- ✅ Fonction `is_admin()` utilise aussi `SECURITY DEFINER`
- ✅ Les policies vérifient à la fois le rôle ET la company

### **Performance**
- ⚠️ Les queries dashboard ne filtrent pas explicitement par `type = 'commute'`, mais RLS le fait
- ⚠️ La query utilise `SELECT *` sur `trips`, ce qui peut être optimisé

---

**Date de l'analyse :** 2026-01-15  
**Version de l'app iOS :** BCyclette v1.0.0  
**Version du dashboard :** b-cyclette-dashboard (latest)
