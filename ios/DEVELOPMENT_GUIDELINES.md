# Consignes de Développement - BCyclette iOS

Ce document définit les règles et bonnes pratiques à respecter lors du développement de l'application BCyclette iOS. Il sert de référence pour maintenir une base de code **clean, scalable et fiable**.

---

## 📐 Architecture

### Principe fondamental : MVVM + Services

```
View (SwiftUI) → ViewModel (État + Logique) → Service (Accès Données)
```

- **Jamais d'appels réseau directement dans une View**
- **Jamais de logique métier dans une View**
- Chaque domaine métier (trips, profil, rewards, routes) doit avoir **son propre service dédié** plutôt que de grossir `SupabaseService`

### Structure des Services

- `SupabaseService` : Configuration du client Supabase + Auth uniquement
- `TripService` : Toutes les opérations liées aux trajets (fetch, delete, insert)
- `ProfileService` : Gestion du profil utilisateur
- `RewardsService` : Gestion des offres B'Cycs
- `RouteService` : Calcul d'itinéraires (OpenRouteService + MapKit)
- `LocationService` : Gestion CoreLocation centralisée
- `AppConfigService` : Configuration B2C/B2B2C

**Règle** : Si un endpoint Supabase est utilisé à plusieurs endroits, créer une méthode explicite dans le service dédié.

---

## 📦 Modèles de Données

### Structure des Modèles

- Les modèles doivent être des `struct` conformes à `Codable`
- Utiliser des `CodingKeys` explicites pour mapper les noms de colonnes Supabase (snake_case → camelCase)
- **Toujours utiliser des enums** pour les champs à valeurs finies :
  - `TripStatus` (pending, validated, rejected, flagged)
  - `TripType` (personal, commute)
  - `AccountType` (b2c, b2b2c)

### Séparation des Responsabilités

- **Modèle brut** : Mapping JSON uniquement, sans logique UI
- **Extensions** : Logique d'affichage (textes, couleurs, icônes) dans des extensions du modèle
- **Exemple** : `Trip.statusColor`, `Trip.statusText`, `Trip.typeIcon` sont des computed properties dans une extension

**Interdit** : Utiliser des strings magiques (`"pending"`, `"commute"`) dans le code. Toujours utiliser les enums.

---

## 🎯 ViewModels

### Structure Standard

Tous les ViewModels doivent exposer au minimum :

```swift
@Published var isLoading = false
@Published var errorMessage: String?
@Published var successMessage: String? // Si nécessaire
```

### Règles de Développement

1. **Toute opération réseau** doit être une méthode `async` du ViewModel qui appelle un **Service**
2. **Gestion systématique** :
   - Début/fin de `isLoading`
   - `do/try/catch` avec message user-friendly dans `errorMessage`
   - Gestion des `CancellationError` pour éviter les logs d'erreur inutiles

3. **Propriétés exposées** :
   - Données prêtes à afficher (pas de formattage lourd dans la View)
   - Computed properties pour les calculs simples

### Exemple de Pattern

```swift
func fetchData() async {
    isLoading = true
    errorMessage = nil
    defer { isLoading = false }
    
    do {
        let data = try await service.fetchData()
        self.data = data
    } catch {
        errorMessage = "Impossible de charger les données"
        print("Error: \(error)")
    }
}
```

---

## 🎨 Vues SwiftUI

### Règles de Composition

- **Ne jamais mettre de logique métier ou parsing JSON** dans une View
- Utiliser des **composants réutilisables** (`AppCard`, `StatCard`, `PrimaryButton`, etc.) plutôt que répéter du code
- Garder les vues **déclaratives** :
  - Petite `View` principale
  - Sous-vues privées (`@ViewBuilder private var sectionView: some View`) pour les sections complexes

### Navigation

- Utiliser `NavigationStack` (iOS 16+)
- Utiliser `sheet(item:)` pour les détails de trajets (modal)
- Utiliser `List` pour les listes avec swipe actions (pas `ScrollView + LazyVStack`)

### Gestion d'État

- `@StateObject` pour les ViewModels créés dans la vue
- `@ObservedObject` pour les ViewModels passés en paramètre
- `@State` uniquement pour l'état local de la vue (UI uniquement)

---

## 🌐 Réseau & Supabase

### Gestion des Appels

- **Tout appel Supabase** se fait dans un service dédié
- **Centraliser la gestion d'erreur** :
  - Log technique (console)
  - Message FR clair pour l'utilisateur

### Décodage JSON

- Toujours utiliser un `JSONDecoder` avec `dateDecodingStrategy = .iso8601` pour les dates
- Gérer les cas où les données peuvent être `nil` (optionals)

### Exemple de Service

```swift
@MainActor
final class TripService {
    static let shared = TripService()
    private let client: SupabaseClient
    
    private init() {
        self.client = SupabaseService.shared.client
    }
    
    func fetchTrips(for userId: String) async throws -> [Trip] {
        let response = try await client
            .from("trips")
            .select("*")
            .eq("user_id", value: userId)
            .order("start_time", ascending: false)
            .execute()
        
        let decoder = JSONDecoder()
        decoder.dateDecodingStrategy = .iso8601
        return try decoder.decode([Trip].self, from: response.data)
    }
}
```

---

## 📍 Tracking & Localisation

### Centralisation

- **Toute la gestion CoreLocation** reste confinée dans `LocationService` + `TripTrackingViewModel`
- Les autres vues interagissent uniquement via des méthodes propres :
  - `startTracking()`
  - `stopTracking()`
  - `requestPermission()`
  - `hasPermission()`

### Gestion des Permissions

- Centraliser les messages utilisateur (refus, restreint, pas encore demandé) dans `LocationService`
- Ne pas recréer des messages dans chaque vue

### Robustesse

- Gérer les trajets très courts (simulateur) avec un seuil en distance (ex: 100-200m) plutôt que "2 points bruts"
- Enregistrer quand même un trajet très court mais marqué comme "test" ou ignorer proprement côté UI

---

## 🎨 Design System

### Utilisation Obligatoire

- **Toujours utiliser `AppDesign`** pour :
  - Couleurs : `AppDesign.Colors.primary`, `.textPrimary`, etc.
  - Espacements : `AppDesign.Spacing.xl`, `.md`, etc.
  - Typographie : `AppDesign.Typography.headline()`, `.body()`, etc.
  - Rayons : `AppDesign.Radius.xl`, `.md`, etc.
  - Ombres : `AppDesign.Shadow.small`, `.medium`, etc.

### Composants Réutilisables

- `AppCard` : Carte de base avec padding et ombre
- `PrimaryButton` / `SecondaryButton` : Boutons standards
- `StatCard` : Carte de statistique avec icône
- `HeroCard` : Carte hero avec dégradé
- `EmptyStateView` : État vide avec icône et message
- `LoadingView` : Indicateur de chargement
- `FilterChip` : Chip de filtre
- `InfoButton` / `InfoButtonLight` : Bouton d'information pédagogique

**Règle** : Si un composant est utilisé 2+ fois, le créer dans `DesignSystem.swift` ou un fichier dédié.

---

## 🧪 Tests & Qualité

### Tests Unitaires (Objectif Moyen Terme)

- Tester les ViewModels : calculs de stats, formatage, logique métier
- Tester les parsers : `WKTParser` avec différents formats (WKT, GeoJSON, mal formé)
- Tester les services : mocks pour isoler la logique

### Linting

- Activer SwiftLint ou un formatage uniforme
- Vérifier les erreurs de linter avant de commit

### Logs

- Utiliser `print()` uniquement pour le debug
- À terme : créer un `Logger` structuré (niveau, contexte, désactivable en prod)

---

## 🚫 Interdictions Strictes

1. ❌ **Pas de strings magiques** pour les statuts/types → Utiliser des enums
2. ❌ **Pas d'appels réseau dans les Views** → Toujours passer par un ViewModel → Service
3. ❌ **Pas de logique métier dans les Views** → Tout dans les ViewModels
4. ❌ **Pas de duplication de code** → Créer des composants réutilisables
5. ❌ **Pas de gestion d'erreur silencieuse** → Toujours afficher un message user-friendly
6. ❌ **Pas de hardcoding de couleurs/espacements** → Toujours utiliser `AppDesign`

---

## 📝 Checklist Avant de Commit

- [ ] Le code respecte l'architecture MVVM + Services
- [ ] Les enums sont utilisés pour les valeurs finies (pas de strings magiques)
- [ ] Les appels réseau passent par un Service dédié
- [ ] Les ViewModels gèrent `isLoading` et `errorMessage`
- [ ] Les Views utilisent `AppDesign` pour tous les styles
- [ ] Les composants réutilisables sont utilisés (pas de duplication)
- [ ] Aucune erreur de linter
- [ ] Les erreurs réseau affichent un message user-friendly
- [ ] Le code est commenté si nécessaire (logique complexe)

---

## 🔄 Évolution Continue

Ce document doit être mis à jour au fur et à mesure que l'application évolue. Si une nouvelle règle ou pattern émerge, l'ajouter ici pour maintenir la cohérence.

**Dernière mise à jour** : Janvier 2025 (après refactoring court terme : enums + TripService)
