# Cahier de Test - Cohérence App iOS / Dashboard B2B2C

## 🎯 Objectif
Vérifier la cohérence entre l'application iOS et le dashboard B2B2C après les corrections apportées.

**Comptes de test requis :**
- ✅ Compte B2C (utilisateur grand public)
- ✅ Compte B2B2C (utilisateur entreprise avec admin)

---

## 📋 CHECKLIST DE TEST

### **1. STATUT "REJECTED" - Dashboard** ✅

#### Test 1.1 : Rejeter un trajet depuis le dashboard
**Prérequis :**
- Compte B2B2C avec au moins un trajet "commute" en statut "pending"

**Actions :**
1. Se connecter au dashboard avec un compte admin B2B2C
2. Aller sur la page principale (liste des trajets à valider)
3. Trouver un trajet "commute" en statut "pending"
4. Cliquer sur le bouton "Refuser" (X rouge)

**Résultat attendu :**
- ✅ Le trajet passe en statut "rejected"
- ✅ Aucune erreur PostgreSQL
- ✅ Le trajet disparaît de la liste "pending"
- ✅ Les points B'Cycs ne sont PAS comptabilisés pour ce trajet

**Vérification dans l'app iOS :**
- Se connecter avec le compte utilisateur concerné
- Aller dans "Trajets"
- Vérifier que le trajet rejeté apparaît avec le statut "Refusé" (rouge)
- Vérifier que les stats (km, CO2, points) n'ont PAS été mis à jour avec ce trajet

---

### **2. FILTRE "COMMUTE" - Dashboard** ✅

#### Test 2.1 : Vérifier que seuls les trajets "commute" apparaissent
**Prérequis :**
- Compte B2B2C avec des trajets "personal" et "commute" en "pending"

**Actions :**
1. Se connecter au dashboard avec un compte admin B2B2C
2. Aller sur la page principale
3. Observer la liste des trajets

**Résultat attendu :**
- ✅ Seuls les trajets de type "commute" (travail) apparaissent
- ✅ Aucun trajet "personal" n'apparaît dans la liste
- ✅ La colonne "type" (si affichée) montre uniquement "commute"

**Vérification dans l'app iOS :**
- Se connecter avec le compte utilisateur
- Créer un trajet "personal" (perso)
- Créer un trajet "commute" (travail)
- Vérifier que dans le dashboard, seul le trajet "commute" apparaît

---

### **3. CALCUL FMD UNIFIÉ - App iOS** ✅

#### Test 3.1 : Vérifier le calcul FMD en B2C
**Prérequis :**
- Compte B2C avec des trajets "commute" validés

**Actions :**
1. Se connecter à l'app iOS avec un compte B2C
2. Aller sur la page d'accueil (Home)
3. Observer la carte "Cagnotte Mobilité"

**Résultat attendu :**
- ✅ La carte "Cagnotte Mobilité" n'apparaît PAS (B2C n'a pas de cagnotte)
- ✅ Ou si elle apparaît, elle affiche 0,00 €

#### Test 3.2 : Vérifier le calcul FMD en B2B2C
**Prérequis :**
- Compte B2B2C avec des trajets "commute" validés

**Actions :**
1. Se connecter à l'app iOS avec un compte B2B2C
2. Créer un trajet "commute" (travail) de 10 km
3. Attendre la validation (auto ou manuelle selon config)
4. Aller sur la page d'accueil
5. Observer la carte "Cagnotte Mobilité"

**Résultat attendu :**
- ✅ La carte "Cagnotte Mobilité" apparaît
- ✅ Le montant affiché = 10 km × 0,25 € = 2,50 €
- ✅ Le calcul correspond à celui du backend

**Vérification backend :**
- Se connecter au dashboard
- Aller dans les stats utilisateur (si disponible)
- Vérifier que le montant FMD correspond

#### Test 3.3 : Vérifier que les trajets "personal" ne génèrent pas de FMD
**Prérequis :**
- Compte B2B2C

**Actions :**
1. Créer un trajet "personal" de 10 km
2. Vérifier qu'il est auto-validé
3. Aller sur la page d'accueil
4. Observer la carte "Cagnotte Mobilité"

**Résultat attendu :**
- ✅ Le montant FMD ne change PAS (les trajets personnels ne génèrent pas de FMD)
- ✅ Seuls les trajets "commute" validés génèrent de la FMD

---

### **4. CLOISONNEMENT PAR ENTREPRISE - Dashboard** ✅

#### Test 4.1 : Vérifier l'isolation entre entreprises
**Prérequis :**
- Deux comptes admin B2B2C de DEUX entreprises différentes
- Chaque entreprise a des trajets "commute" en pending

**Actions :**
1. Se connecter au dashboard avec Admin Entreprise A
2. Observer la liste des trajets
3. Noter les utilisateurs visibles
4. Se déconnecter
5. Se connecter avec Admin Entreprise B
6. Observer la liste des trajets

**Résultat attendu :**
- ✅ Admin Entreprise A ne voit QUE les trajets de son entreprise
- ✅ Admin Entreprise B ne voit QUE les trajets de son entreprise
- ✅ Aucun trajet de l'autre entreprise n'est visible
- ✅ Aucun utilisateur de l'autre entreprise n'est visible

#### Test 4.2 : Tentative de validation d'un trajet d'une autre entreprise
**Prérequis :**
- Admin Entreprise A
- Trajet d'un utilisateur Entreprise B (ID connu)

**Actions :**
1. Se connecter au dashboard avec Admin Entreprise A
2. Essayer de valider un trajet d'un utilisateur Entreprise B (via URL directe si possible)

**Résultat attendu :**
- ✅ Erreur d'autorisation (RLS bloque)
- ✅ Impossible de modifier le trajet

---

### **5. VALIDATION DES TRAJETS - B2C vs B2B2C** ✅

#### Test 5.1 : Auto-validation en B2C
**Prérequis :**
- Compte B2C

**Actions :**
1. Se connecter à l'app iOS avec un compte B2C
2. Créer un trajet "personal" de 5 km
3. Créer un trajet "commute" de 5 km
4. Aller dans "Trajets"
5. Observer les statuts

**Résultat attendu :**
- ✅ Les deux trajets sont IMMÉDIATEMENT en statut "validated"
- ✅ Les points B'Cycs sont comptabilisés immédiatement
- ✅ Les stats (km, CO2) sont mises à jour immédiatement

#### Test 5.2 : Auto-validation en B2B2C - Trajets personnels
**Prérequis :**
- Compte B2B2C

**Actions :**
1. Se connecter à l'app iOS avec un compte B2B2C
2. Créer un trajet "personal" de 5 km
3. Aller dans "Trajets"
4. Observer le statut

**Résultat attendu :**
- ✅ Le trajet est IMMÉDIATEMENT en statut "validated"
- ✅ Les points B'Cycs sont comptabilisés immédiatement

#### Test 5.3 : Validation en B2B2C - Trajets travail (selon config)
**Prérequis :**
- Compte B2B2C
- Config entreprise : `auto_validate_trips = false` (par défaut)

**Actions :**
1. Se connecter à l'app iOS avec un compte B2B2C
2. Créer un trajet "commute" de 5 km
3. Aller dans "Trajets"
4. Observer le statut

**Résultat attendu :**
- ✅ Le trajet est en statut "pending"
- ✅ Les points B'Cycs sont comptabilisés (pending inclus dans stats)
- ✅ Le trajet apparaît dans le dashboard pour validation

**Actions suite :**
5. Se connecter au dashboard avec un admin
6. Valider le trajet

**Résultat attendu :**
- ✅ Le trajet passe en statut "validated"
- ✅ Le FMD est maintenant comptabilisé (seulement validated commute)

---

### **6. STATISTIQUES - Cohérence App vs Backend** ✅

#### Test 6.1 : Vérifier les stats après création de trajets
**Prérequis :**
- Compte B2B2C

**Actions :**
1. Noter les stats actuelles (km, CO2, points)
2. Créer un trajet "personal" de 10 km
3. Créer un trajet "commute" de 10 km (pending)
4. Rafraîchir la page d'accueil
5. Observer les nouvelles stats

**Résultat attendu :**
- ✅ Total km = ancien + 20 km
- ✅ CO2 évité = ancien + (20 × 0,21) kg
- ✅ Points = ancien + 200 B'Cycs (20 km × 10)
- ✅ Les stats incluent "pending" et "validated"

#### Test 6.2 : Vérifier que "flagged" n'est pas comptabilisé
**Prérequis :**
- Compte B2B2C

**Actions :**
1. Noter les stats actuelles
2. Créer un trajet avec vitesse suspecte (>45 km/h) pour le flagger
3. Rafraîchir la page d'accueil
4. Observer les stats

**Résultat attendu :**
- ✅ Les stats ne changent PAS (flagged exclu)
- ✅ Le trajet apparaît dans la liste avec statut "Signalé"

#### Test 6.3 : Vérifier que "rejected" n'est pas comptabilisé
**Prérequis :**
- Compte B2B2C avec un trajet "commute" pending

**Actions :**
1. Noter les stats actuelles
2. Se connecter au dashboard
3. Rejeter le trajet
4. Retourner dans l'app iOS
5. Rafraîchir la page d'accueil
6. Observer les stats

**Résultat attendu :**
- ✅ Les stats sont DIMINUÉES (rejected exclu)
- ✅ Les points B'Cycs sont retirés
- ✅ Le trajet apparaît avec statut "Refusé"

---

### **7. POINTS ET B'CYCS** ✅

#### Test 7.1 : Vérifier l'ajout immédiat des points
**Prérequis :**
- Compte B2C ou B2B2C

**Actions :**
1. Noter le nombre de B'Cycs actuels
2. Créer un trajet de 5 km
3. Rafraîchir la page d'accueil
4. Observer les B'Cycs

**Résultat attendu :**
- ✅ B'Cycs = ancien + 50 (5 km × 10)
- ✅ Ajout immédiat pour "pending" et "validated"

#### Test 7.2 : Vérifier que "flagged" ne génère pas de points
**Prérequis :**
- Compte B2C ou B2B2C

**Actions :**
1. Noter le nombre de B'Cycs actuels
2. Créer un trajet flaggé (vitesse suspecte)
3. Rafraîchir la page d'accueil
4. Observer les B'Cycs

**Résultat attendu :**
- ✅ B'Cycs ne changent PAS (flagged exclu)

---

### **8. INTERFACE UTILISATEUR - App iOS** ✅

#### Test 8.1 : Vérifier l'affichage des statuts
**Actions :**
1. Aller dans "Trajets"
2. Observer les différents statuts

**Résultat attendu :**
- ✅ "Validé" = vert
- ✅ "En attente" = jaune
- ✅ "Signalé" = orange
- ✅ "Refusé" = rouge (nouveau)

#### Test 8.2 : Vérifier l'affichage des types
**Actions :**
1. Aller dans "Trajets"
2. Observer les tags "Perso" / "Travail"

**Résultat attendu :**
- ✅ Tags correctement affichés
- ✅ Pas de saut de ligne

---

## 🐛 CAS LIMITES À TESTER

### **Cas 1 : Utilisateur B2C essaie d'accéder au dashboard**
**Actions :**
1. Se connecter au dashboard avec un compte B2C (sans company_id)

**Résultat attendu :**
- ✅ Accès refusé (pas admin ou pas B2B2C)

### **Cas 2 : Trajet avec distance = 0**
**Actions :**
1. Créer un trajet très court (< 5 mètres)

**Résultat attendu :**
- ✅ Trajet non enregistré ou erreur "Trajet trop court"

### **Cas 3 : Trajet avec vitesse > 100 km/h**
**Actions :**
1. Créer un trajet avec vitesse impossible (> 100 km/h)

**Résultat attendu :**
- ✅ Distance non comptabilisée pour ce segment
- ✅ Trajet peut être flaggé

---

## 📊 TABLEAU DE BORD DE TEST

| Test | Compte | Statut | Notes |
|------|--------|--------|-------|
| 1.1 Rejeter trajet | B2B2C Admin | ⬜ | |
| 2.1 Filtre commute | B2B2C Admin | ⬜ | |
| 3.1 FMD B2C | B2C | ⬜ | |
| 3.2 FMD B2B2C | B2B2C | ⬜ | |
| 3.3 FMD personal | B2B2C | ⬜ | |
| 4.1 Isolation entreprise | B2B2C Admin | ⬜ | |
| 4.2 Validation autre entreprise | B2B2C Admin | ⬜ | |
| 5.1 Auto-validation B2C | B2C | ⬜ | |
| 5.2 Auto-validation B2B2C personal | B2B2C | ⬜ | |
| 5.3 Validation B2B2C commute | B2B2C | ⬜ | |
| 6.1 Stats après création | B2B2C | ⬜ | |
| 6.2 Stats flagged | B2B2C | ⬜ | |
| 6.3 Stats rejected | B2B2C | ⬜ | |
| 7.1 Points immédiats | B2C/B2B2C | ⬜ | |
| 7.2 Points flagged | B2C/B2B2C | ⬜ | |
| 8.1 Affichage statuts | B2C/B2B2C | ⬜ | |
| 8.2 Affichage types | B2C/B2B2C | ⬜ | |

**Légende :**
- ⬜ Non testé
- ✅ Testé et OK
- ❌ Testé et KO
- ⚠️ Testé avec remarques

---

## 🔍 POINTS D'ATTENTION

1. **Timing** : Les stats peuvent prendre quelques secondes à se mettre à jour (trigger PostgreSQL)
2. **Cache** : Rafraîchir la page si les stats ne sont pas à jour
3. **RLS** : Les erreurs RLS peuvent être silencieuses côté client
4. **Logs** : Vérifier les logs Supabase pour les erreurs de contrainte

---

**Date de création :** 2026-01-15  
**Version app iOS :** BCyclette v1.0.0  
**Version dashboard :** b-cyclette-dashboard (latest)
