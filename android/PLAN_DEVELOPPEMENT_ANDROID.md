# 📱 Plan de Développement Android - BCyclette

## 🎯 Objectif

Créer une application Android native identique à l'application iOS, avec toutes les fonctionnalités existantes et la même expérience utilisateur.

---

## 📊 Vue d'Ensemble

### Stack Technique Proposée

- **Langage** : Kotlin 100%
- **Framework UI** : Jetpack Compose (moderne, déclaratif comme SwiftUI)
- **Architecture** : MVVM (Model-View-ViewModel) avec Clean Architecture
- **Backend** : Supabase Android SDK (même backend que iOS)
- **Localisation** : Google Location ServicesTu a
- **Cartes** : Google Maps SDK for Android
- **Météo** : OpenWeatherMap API (alternative à WeatherKit)
- **Itinéraires** : Google Directions API (alternative à OpenRouteService/MapKit)
- **Navigation** : Jetpack Navigation Compose
- **Gestion d'État** : StateFlow / Flow (équivalent de @Published)
- **Gestion des dépendances** : Gradle avec Kotlin DSL

### Pourquoi Cette Stack ?

1. **Jetpack Compose** : Équivalent moderne de SwiftUI, déclaratif, performant
2. **Supabase Android SDK** : Même backend, API similaire à iOS
3. **MVVM** : Architecture identique pour faciliter la maintenance cross-platform
4. **Google Maps** : Standard Android, équivalent fonctionnel de MapKit
5. **OpenWeatherMap** : Alternative accessible à WeatherKit (gratuit jusqu'à un certain seuil)

---

## 🗺️ Mapping iOS → Android

### Architecture

| iOS | Android |
|-----|---------|
| SwiftUI View | `@Composable` function |
| `@StateObject` / `@ObservedObject` | `viewModel()` / `hiltViewModel()` |
| `@Published var` | `StateFlow<T>` / `MutableStateFlow<T>` |
| `async/await` | `suspend fun` / `Flow<T>` |
| `Task` / `Task.cancel()` | `CoroutineScope` / `job.cancel()` |
| `Codable` | Kotlin Data Class + `kotlinx.serialization` |
| `NavigationStack` | `NavHost` / `NavGraph` |
| `.sheet()` | `ModalBottomSheet` / `Dialog` |
| `.alert()` | `AlertDialog` |
| `.preferredColorScheme()` | `MaterialTheme.colorScheme` |

### Services

| iOS Service | Android Equivalent |
|-------------|-------------------|
| `SupabaseService` | `SupabaseRepository` ou `SupabaseClient` (singleton) |
| `TripService` | `TripRepository` |
| `ProfileService` | `ProfileRepository` |
| `WeatherService` | `WeatherRepository` (OpenWeatherMap) |
| `RouteService` | `RouteRepository` (Google Directions) |
| `LocationService` | `LocationManager` (Android Location Services) |
| `AppConfigService` | `AppConfigRepository` |

### ViewModels

| iOS ViewModel | Android ViewModel |
|---------------|-------------------|
| `AuthViewModel` | `AuthViewModel` |
| `HomeViewModel` | `HomeViewModel` |
| `TripTrackingViewModel` | `TripTrackingViewModel` |
| `TripsViewModel` | `TripsViewModel` |
| `TripDetailViewModel` | `TripDetailViewModel` |
| `ProfileViewModel` | `ProfileViewModel` |
| `WeatherViewModel` | `WeatherViewModel` |
| `RewardsViewModel` | `RewardsViewModel` |
| `AppLoadingViewModel` | `SplashViewModel` |
| `ChangePasswordViewModel` | `ChangePasswordViewModel` |

### Views (Composables)

| iOS View | Android Composable |
|----------|-------------------|
| `LoginView` | `LoginScreen()` |
| `RegisterView` | `RegisterScreen()` |
| `HomeView` | `HomeScreen()` |
| `TripsView` | `TripsScreen()` |
| `TripDetailView` | `TripDetailScreen()` |
| `ProfileView` | `ProfileScreen()` |
| `SettingsView` | `SettingsScreen()` |
| `ThemeSelectionView` | `ThemeSelectionDialog()` |
| `ChangePasswordView` | `ChangePasswordScreen()` |
| `ActiveTripMapView` | `ActiveTripMapScreen()` |
| `RoutePreviewView` | `RoutePreviewDialog()` |
| `WeatherCard` | `WeatherCard()` composable |

---

## 📋 Fonctionnalités à Implémenter

### ✅ Phase 1 : Fondations (Semaine 1-2)

#### 1.1 Configuration Projet
- [ ] Créer projet Android Studio avec Kotlin
- [ ] Configurer Gradle (Kotlin DSL)
- [ ] Ajouter dépendances principales :
  - Jetpack Compose
  - Supabase Android SDK
  - Google Maps SDK
  - Hilt (Dependency Injection)
  - Navigation Compose
  - Coroutines & Flow
  - kotlinx.serialization
- [ ] Configuration Supabase (clés dans `local.properties` ou `BuildConfig`)

#### 1.2 Architecture de Base
- [ ] Structure de dossiers :
  ```
  app/
  ├── data/
  │   ├── local/
  │   ├── remote/
  │   └── repositories/
  ├── domain/
  │   ├── models/
  │   └── usecases/
  ├── presentation/
  │   ├── ui/
  │   │   ├── theme/
  │   │   ├── screens/
  │   │   └── components/
  │   └── viewmodel/
  └── di/ (Dependency Injection)
  ```
- [ ] Configuration Hilt (modules, Application class)
- [ ] Design System (couleurs, typographie, espacements)
- [ ] Theme Manager (Dark/Light/System)

#### 1.3 Authentification
- [ ] `AuthViewModel` avec StateFlow
- [ ] `LoginScreen` Composable
- [ ] `RegisterScreen` Composable
- [ ] Intégration Supabase Auth
- [ ] Navigation Auth → Main

**Complexité** : ⭐⭐ (Moyenne) - Supabase SDK similaire à iOS

---

### ✅ Phase 2 : Dashboard & Profil (Semaine 3-4)

#### 2.1 Dashboard (Home)
- [ ] `HomeViewModel` (stats, FMD earnings)
- [ ] `HomeScreen` avec :
  - Carte Cagnotte Mobilité (conditionnelle B2B2C)
  - StatCards (km, CO₂, points)
  - Carte Météo
  - Barre de tracking GPS
- [ ] Design System appliqué (équivalent `AppDesign`)
- [ ] Pull-to-refresh
- [ ] Gestion d'erreur (Snackbar)

**Complexité** : ⭐⭐⭐ (Élevée) - Beaucoup de composants UI

#### 2.2 Profil
- [ ] `ProfileViewModel` (fetch profile, stats)
- [ ] `ProfileScreen` avec :
  - Informations utilisateur
  - Statistiques détaillées
  - Objectifs
- [ ] Intégration `ProfileRepository` (Supabase)

**Complexité** : ⭐⭐ (Moyenne) - UI simple, logique backend identique

---

### ✅ Phase 3 : Tracking GPS (Semaine 5-6)

#### 3.1 Localisation
- [ ] `LocationManager` (singleton)
- [ ] Permissions (runtime, foreground)
- [ ] Service de tracking (Foreground Service pour la batterie)
- [ ] Enregistrement positions (List<Location>)
- [ ] Calcul distance (Haversine ou Google Maps API)

**Complexité** : ⭐⭐⭐⭐ (Très élevée) - Android a des spécificités :
- Foreground Service obligatoire pour tracker en arrière-plan
- Gestion batterie optimisée (location updates batching)
- Permissions runtime complexes

#### 3.2 Tracking UI
- [ ] `TripTrackingViewModel` (start/stop/pause)
- [ ] `TripTrackingBar` (banner en bas)
- [ ] `ActiveTripMapScreen` (Google Maps avec tracé en temps réel)
- [ ] État : Recording / Paused / Stopped
- [ ] Sauvegarde trajet (Supabase)

**Complexité** : ⭐⭐⭐ (Élevée) - Intégration Google Maps + tracking

---

### ✅ Phase 4 : Liste & Détails Trajets (Semaine 7-8)

#### 4.1 Liste des Trajets
- [ ] `TripsViewModel` (fetch, filter)
- [ ] `TripsScreen` avec :
  - LazyColumn (équivalent List iOS)
  - Filtres (Tous / Travail / Personnel)
  - Swipe to delete (modifier/annuler)
  - Pull-to-refresh
- [ ] État vide (`EmptyStateView`)
- [ ] Loading states

**Complexité** : ⭐⭐ (Moyenne) - LazyColumn similaire à List iOS

#### 4.2 Détails d'un Trajet
- [ ] `TripDetailViewModel` (fetch trip details)
- [ ] `TripDetailScreen` avec :
  - Carte Google Maps (tracé du trajet)
  - Statistiques (distance, durée, CO₂, points)
  - Métadonnées (date, type, statut)
- [ ] Parser WKT → Polyline (même logique qu'iOS)

**Complexité** : ⭐⭐ (Moyenne) - Google Maps + UI simple

---

### ✅ Phase 5 : Météo & Itinéraires (Semaine 9-10)

#### 5.1 Météo
- [ ] `WeatherRepository` (OpenWeatherMap API)
- [ ] `WeatherViewModel` (fetch weather)
- [ ] `WeatherCard` Composable
- [ ] Intégration API OpenWeatherMap (clé API requise)
- [ ] Formatage données (température, conditions)

**Complexité** : ⭐⭐ (Moyenne) - API simple, différent de WeatherKit mais équivalent fonctionnel

#### 5.2 Itinéraires
- [ ] `RouteRepository` (Google Directions API)
- [ ] `RoutePreviewDialog` (bottom sheet)
- [ ] Calcul itinéraire (départ → arrivée)
- [ ] Affichage sur Google Maps (Polyline)
- [ ] Estimation distance/durée

**Complexité** : ⭐⭐⭐ (Élevée) - Intégration Google Directions + Google Maps

---

### ✅ Phase 6 : Réglages & Thème (Semaine 11)

#### 6.1 Thème
- [ ] `ThemeManager` (singleton, SharedPreferences)
- [ ] Dark Mode / Light Mode / System
- [ ] `ThemeSelectionDialog`
- [ ] Material Design 3 (Dynamic Colors si Android 12+)
- [ ] Application thème global

**Complexité** : ⭐⭐ (Moyenne) - Material Design 3 bien intégré

#### 6.2 Réglages
- [ ] `SettingsScreen`
- [ ] `ChangePasswordScreen` / `ChangePasswordViewModel`
- [ ] Navigation Settings → Sous-pages
- [ ] Intégration Supabase Auth (update password)

**Complexité** : ⭐ (Faible) - UI simple, backend identique

---

### ✅ Phase 7 : Récompenses & Bonus (Semaine 12)

#### 7.1 Récompenses
- [ ] `RewardsViewModel` (fetch offers)
- [ ] `RewardsScreen` ou Dialog
- [ ] Liste des offres (RecyclerView ou LazyColumn)
- [ ] Échange points → récompense

**Complexité** : ⭐⭐ (Moyenne) - UI simple, backend identique

#### 7.2 Features Bonus
- [ ] Notifications (Firebase Cloud Messaging)
- [ ] Widgets (statistiques sur l'écran d'accueil)
- [ ] Partage de trajet (Intent)
- [ ] Export GPX (optionnel)

**Complexité** : ⭐⭐⭐ (Élevée) - Spécifique Android

---

## 🔧 Dépendances Clés

### build.gradle.kts (Module App)

```kotlin
dependencies {
    // Compose
    implementation("androidx.compose.ui:ui:$compose_version")
    implementation("androidx.compose.material3:material3:$material3_version")
    implementation("androidx.compose.ui:ui-tooling-preview:$compose_version")
    
    // Navigation
    implementation("androidx.navigation:navigation-compose:$nav_version")
    
    // ViewModel
    implementation("androidx.lifecycle:lifecycle-viewmodel-compose:$lifecycle_version")
    
    // Hilt (DI)
    implementation("com.google.dagger:hilt-android:$hilt_version")
    kapt("com.google.dagger:hilt-compiler:$hilt_version")
    implementation("androidx.hilt:hilt-navigation-compose:$hilt_nav_version")
    
    // Supabase
    implementation("io.github.jan-tennert.supabase:postgrest-kt:$supabase_version")
    implementation("io.github.jan-tennert.supabase:storage-kt:$supabase_version")
    implementation("io.github.jan-tennert.supabase:auth-kt:$supabase_version")
    
    // Coroutines & Flow
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:$coroutines_version")
    implementation("org.jetbrains.kotlinx:kotlinx-serialization-json:$serialization_version")
    
    // Google Maps
    implementation("com.google.maps.android:maps-compose:$maps_compose_version")
    implementation("com.google.android.gms:play-services-maps:$maps_version")
    implementation("com.google.android.gms:play-services-location:$location_version")
    
    // Retrofit (pour OpenWeatherMap / Google Directions)
    implementation("com.squareup.retrofit2:retrofit:$retrofit_version")
    implementation("com.squareup.retrofit2:converter-gson:$retrofit_version")
    
    // Permissions
    implementation("com.google.accompanist:accompanist-permissions:$accompanist_version")
}
```

---

## 🎨 Design System Android

### Structure

```
ui/theme/
├── Color.kt          # Palette de couleurs (équivalent AppDesign.Colors)
├── Type.kt           # Typographie (équivalent AppDesign.Typography)
├── Shape.kt          # Formes/corners (équivalent AppDesign.Radius)
├── Theme.kt          # Material Theme configuration
└── Spacing.kt        # Espacements (équivalent AppDesign.Spacing)
```

### Exemple d'Implémentation

```kotlin
// Color.kt
object BCycletteColors {
    val Primary = Color(0xFF4A90E2)
    val PrimaryDark = Color(0xFF357ABD)
    val TextPrimary = Color(0xFF1A1A1A)
    val TextSecondary = Color(0xFF6C6C6C)
    // ... (mêmes couleurs qu'iOS)
}

// Theme.kt
private val LightColorScheme = lightColorScheme(
    primary = BCycletteColors.Primary,
    onPrimary = Color.White,
    // ...
)

@Composable
fun BCycletteTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    content: @Composable () -> Unit
) {
    val colorScheme = when {
        darkTheme -> DarkColorScheme
        else -> LightColorScheme
    }
    
    MaterialTheme(
        colorScheme = colorScheme,
        typography = Typography,
        content = content
    )
}
```

---

## 📱 Spécificités Android

### 1. Permissions Runtime

Android nécessite des permissions explicites en runtime :

```kotlin
// LocationPermissionHandler
@Composable
fun RequestLocationPermission(
    onPermissionGranted: () -> Unit,
    onPermissionDenied: () -> Unit
) {
    val permissionState = rememberPermissionState(
        android.Manifest.permission.ACCESS_FINE_LOCATION
    )
    
    LaunchedEffect(Unit) {
        when {
            permissionState.hasPermission -> onPermissionGranted()
            permissionState.shouldShowRationale -> {
                // Afficher explication
            }
            else -> permissionState.launchPermissionRequest()
        }
    }
}
```

**Impact** : ⭐⭐ (Moyen) - Gestion plus explicite qu'iOS

---

### 2. Foreground Service pour Tracking

Android nécessite un Foreground Service pour tracker en arrière-plan :

```kotlin
// TrackingService.kt
class TripTrackingService : Service() {
    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        // Notification persistante requise
        startForeground(NOTIFICATION_ID, createNotification())
        // Logique de tracking
        return START_STICKY
    }
}
```

**Impact** : ⭐⭐⭐ (Élevé) - Plus complexe qu'iOS, nécessite une notification persistante

---

### 3. Google Maps vs MapKit

- **Avantages** : Google Maps est plus flexible, meilleure couverture mondiale
- **Inconvénients** : Nécessite une clé API, quota de requêtes
- **Complexité** : Similaire à MapKit

**Impact** : ⭐⭐ (Moyen) - Configuration initiale, mais usage similaire

---

### 4. OpenWeatherMap vs WeatherKit

- **Avantages** : API REST simple, pas de configuration Apple Developer
- **Inconvénients** : Nécessite une clé API, limite de requêtes gratuites
- **Alternative** : Android Weather API (nouvelle API Google, si disponible)

**Impact** : ⭐ (Faible) - API simple à intégrer

---

### 5. Material Design 3

- **Dynamic Colors** (Android 12+) : Adaptation automatique des couleurs
- **Theming** : Plus flexible que iOS (pas de limitation "Light/Dark/System")
- **Composants** : Riche bibliothèque de composants Material

**Impact** : ⭐⭐ (Moyen) - Avantage, mais nécessite adaptation du design iOS

---

## ⏱️ Estimation de Temps

### Par Phase

| Phase | Fonctionnalités | Complexité | Temps Estimé |
|-------|----------------|------------|--------------|
| Phase 1 | Fondations | ⭐⭐ | 2 semaines |
| Phase 2 | Dashboard & Profil | ⭐⭐⭐ | 2 semaines |
| Phase 3 | Tracking GPS | ⭐⭐⭐⭐ | 2 semaines |
| Phase 4 | Liste & Détails | ⭐⭐ | 2 semaines |
| Phase 5 | Météo & Itinéraires | ⭐⭐⭐ | 2 semaines |
| Phase 6 | Réglages & Thème | ⭐⭐ | 1 semaine |
| Phase 7 | Récompenses & Bonus | ⭐⭐ | 1 semaine |
| **TOTAL** | | | **12 semaines (3 mois)** |

### Par Développeur

- **1 développeur Android expérimenté** : 12 semaines
- **1 développeur Android junior** : 16-20 semaines
- **2 développeurs Android** : 6-8 semaines (avec coordination)

---

## 🚧 Risques & Défis

### Risques Techniques

1. **Foreground Service pour Tracking** (⭐⭐⭐)
   - Complexité de gestion de la batterie
   - **Solution** : Utiliser WorkManager + LocationRequest optimisé

2. **Permissions Android** (⭐⭐)
   - Gestion différente d'iOS
   - **Solution** : Utiliser Accompanist Permissions

3. **Google Maps Quota** (⭐)
   - Limite de requêtes gratuites
   - **Solution** : Mise en cache, monitoring usage

4. **OpenWeatherMap API** (⭐)
   - Limite gratuite (1000 req/jour)
   - **Solution** : Cache local, alternative Android Weather API

### Risques Fonctionnels

1. **Parité avec iOS** (⭐⭐)
   - Design Material vs Apple HIG
   - **Solution** : Design System adaptatif, garder même logique métier

2. **Performance Tracking** (⭐⭐⭐)
   - Android plus sensible à la batterie
   - **Solution** : Optimisation LocationRequest, Foreground Service efficace

---

## ✅ Checklist de Parité iOS

### Fonctionnalités Core

- [ ] Authentification (Login/Register)
- [ ] Dashboard avec stats
- [ ] Cagnotte Mobilité (B2B2C)
- [ ] Tracking GPS (start/stop/pause)
- [ ] Liste des trajets (filtres)
- [ ] Détails d'un trajet (carte + stats)
- [ ] Profil utilisateur
- [ ] Thème (Dark/Light/System)
- [ ] Changement de mot de passe
- [ ] Météo
- [ ] Itinéraires (calcul + affichage)
- [ ] Récompenses

### Spécificités Backend

- [ ] Même backend Supabase (parité garantie)
- [ ] Mode B2C / B2B2C (même logique)
- [ ] Validation automatique (même triggers)
- [ ] Calcul FMD (même fonction SQL)
- [ ] RLS Policies (même sécurité)

### Design & UX

- [ ] Design System équivalent
- [ ] Navigation similaire (tabs, sheets, navigation)
- [ ] Animations fluides
- [ ] Gestion d'erreur (messages FR)
- [ ] États de chargement
- [ ] États vides

---

## 🎯 Plan d'Action Recommandé

### Sprint 1-2 (2 semaines) : Fondations
- Setup projet, architecture, Design System
- Authentification complète

### Sprint 3-4 (2 semaines) : Dashboard & Profil
- HomeScreen avec stats
- ProfileScreen

### Sprint 5-6 (2 semaines) : Tracking GPS
- LocationManager
- Foreground Service
- UI tracking

### Sprint 7-8 (2 semaines) : Trajets
- Liste trajets
- Détails trajet
- Google Maps

### Sprint 9-10 (2 semaines) : Météo & Itinéraires
- Intégration OpenWeatherMap
- Google Directions API
- UI itinéraires

### Sprint 11 (1 semaine) : Réglages
- Thème
- Settings
- Change password

### Sprint 12 (1 semaine) : Finition
- Récompenses
- Tests
- Polish

---

## 💰 Coûts Estimés (APIs Externes)

- **Google Maps SDK** : Gratuit jusqu'à 28 000 requêtes/mois, puis payant
- **Google Directions API** : Gratuit jusqu'à 40 000 requêtes/mois, puis payant
- **OpenWeatherMap** : Gratuit jusqu'à 1000 req/jour, puis $40/mois
- **Supabase** : Même plan qu'iOS (gratuit jusqu'à 500MB base de données)

**Estimation mensuelle** : $0-50 selon usage (gratuit pour MVP/test)

---

## 📝 Conclusion

### Capacité à Créer l'App Android

**OUI, je peux créer une application Android identique à l'iOS.**

### Garanties

✅ **Même fonctionnalités** : Toutes les features iOS seront présentes  
✅ **Même backend** : Supabase garantit la parité  
✅ **Architecture similaire** : MVVM identique pour faciliter maintenance  
✅ **Design équivalent** : Design System adapté Material Design  
✅ **Performance** : Optimisations Android natives (Foreground Service, WorkManager)

### Différences Acceptables

- **Design** : Material Design vs Apple HIG (mais même UX)
- **APIs** : Google Maps vs MapKit (fonctionnellement équivalent)
- **Météo** : OpenWeatherMap vs WeatherKit (même données)

### Estimation Réaliste

**3 mois** de développement avec un développeur Android expérimenté, ou **2 mois** avec 2 développeurs.

---

**Document créé le** : Janvier 2025  
**Version** : 1.0  
**Status** : Prêt pour développement
