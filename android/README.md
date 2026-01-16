# 🚴 BCyclette - Android App

Application Android native pour suivre vos trajets à vélo, comptabiliser vos kilomètres, économiser du CO₂ et générer une cagnotte mobilité (en mode B2B2C).

## 📋 Table des Matières

- [Configuration](#configuration)
- [Installation](#installation)
- [Structure du Projet](#structure-du-projet)
- [Architecture](#architecture)
- [Développement](#développement)

---

## ⚙️ Configuration

### 1. Prérequis

- **Android Studio** : Hedgehog (2023.1.1) ou supérieur
- **JDK** : 17 ou supérieur
- **Android SDK** : API 26 (Android 8.0) minimum, API 34 cible
- **Kotlin** : 1.9.20+

### 2. Configuration Supabase

1. Copiez le fichier `local.properties.example` en `local.properties` à la racine du projet :
   ```bash
   cp local.properties.example local.properties
   ```

2. Éditez `local.properties` et ajoutez vos credentials Supabase :
   ```properties
   SUPABASE_URL=https://votre-projet.supabase.co
   SUPABASE_ANON_KEY=votre_cle_anon_supabase
   ```

⚠️ **Important** : Ne commitez jamais le fichier `local.properties` (déjà dans `.gitignore`).

### 3. Installation des Dépendances

Le projet utilise Gradle avec Kotlin DSL. Les dépendances seront téléchargées automatiquement lors du premier build.

---

## 📦 Installation

### Build Local

1. Clonez le repository :
   ```bash
   git clone https://github.com/votre-username/BCyclette-Android.git
   cd BCyclette-Android
   ```

2. Configurez `local.properties` (voir Configuration)

3. Ouvrez le projet dans Android Studio :
   - **File** → **Open** → Sélectionnez le dossier `BCyclette-Android`

4. Synchronisez Gradle (Android Studio le fera automatiquement)

5. Sélectionnez un émulateur ou un appareil Android (API 26+)

6. Build & Run : `Shift + F10` ou cliquez sur le bouton Run

---

## 📁 Structure du Projet

```
app/
├── src/main/
│   ├── java/com/bcyclette/app/
│   │   ├── config/
│   │   │   └── SupabaseConfig.kt          # Configuration Supabase
│   │   ├── data/
│   │   │   └── repositories/
│   │   │       ├── SupabaseRepository.kt  # Client Supabase + Auth
│   │   │       └── AuthRepository.kt      # Repository Auth
│   │   ├── domain/
│   │   │   └── models/
│   │   │       └── UserProfile.kt          # Modèles de données
│   │   ├── presentation/
│   │   │   ├── ui/
│   │   │   │   ├── theme/                 # Design System
│   │   │   │   │   ├── Color.kt
│   │   │   │   │   ├── Type.kt
│   │   │   │   │   ├── Shape.kt
│   │   │   │   │   ├── Spacing.kt
│   │   │   │   │   └── Theme.kt
│   │   │   │   ├── screens/
│   │   │   │   │   └── auth/
│   │   │   │   │       ├── LoginScreen.kt
│   │   │   │   │       └── RegisterScreen.kt
│   │   │   │   └── components/
│   │   │   │       ├── PrimaryButton.kt
│   │   │   │       ├── SecondaryButton.kt
│   │   │   │       └── CustomTextField.kt
│   │   │   ├── viewmodel/
│   │   │   │   └── AuthViewModel.kt        # ViewModel Auth
│   │   │   └── navigation/
│   │   │       └── NavGraph.kt             # Navigation
│   │   ├── di/
│   │   │   └── AppModule.kt                # Dependency Injection (Hilt)
│   │   ├── utils/
│   │   │   └── ThemeManager.kt             # Gestion du thème
│   │   ├── BCycletteApplication.kt          # Application class
│   │   └── MainActivity.kt                 # Point d'entrée
│   └── res/
│       └── values/
│           ├── strings.xml
│           └── themes.xml
```

---

## 🏗️ Architecture

### Pattern : **MVVM + Clean Architecture**

```
View (Compose) 
  ↓
ViewModel (État + Logique métier)
  ↓
Repository (Accès données / API)
  ↓
Supabase Client
```

### Principes clés

- **Séparation des responsabilités** : Logique métier dans les ViewModels, accès données dans les Repositories
- **Repositories dédiés** : Un repository par domaine (AuthRepository, TripRepository, etc.)
- **Design System centralisé** : Couleurs, typographie, espacements dans `presentation/ui/theme`
- **Modèles sérialisables** : Data classes avec `kotlinx.serialization`
- **Dependency Injection** : Hilt pour l'injection de dépendances

### Stack Technique

- **Langage** : Kotlin 100%
- **Framework UI** : Jetpack Compose
- **Architecture** : MVVM + Clean Architecture
- **Backend** : Supabase Android SDK
- **Navigation** : Navigation Compose
- **DI** : Hilt
- **Gestion d'État** : StateFlow / Flow
- **Sérialisation** : kotlinx.serialization

---

## 🛠️ Développement

### Phase 1 : Fondations ✅

- [x] Configuration projet Android Studio
- [x] Gradle avec Kotlin DSL
- [x] Dépendances principales (Compose, Supabase, Hilt, Navigation)
- [x] Structure de dossiers Clean Architecture
- [x] Design System (couleurs, typographie, espacements)
- [x] Theme Manager (Dark/Light/System)
- [x] Authentification (LoginScreen, RegisterScreen)
- [x] Navigation de base

### Phase 2 : Dashboard & Profil (À venir)

- [ ] HomeScreen avec stats
- [ ] ProfileScreen
- [ ] Intégration ProfileRepository

### Phase 3 : Tracking GPS (À venir)

- [ ] LocationManager
- [ ] Foreground Service
- [ ] UI tracking

---

## 📝 Format de Commit

- `feat:` : Nouvelle fonctionnalité
- `fix:` : Correction de bug
- `refactor:` : Refactoring sans changement fonctionnel
- `docs:` : Documentation uniquement
- `style:` : Formatage, point-virgules manquants, etc.
- `test:` : Ajout de tests
- `chore:` : Maintenance (dépendances, config, etc.)

---

## 🔗 Liens

- **Supabase** : [Documentation Supabase](https://supabase.com/docs)
- **Jetpack Compose** : [Documentation Compose](https://developer.android.com/jetpack/compose)
- **Hilt** : [Documentation Hilt](https://dagger.dev/hilt/)
- **Navigation Compose** : [Documentation Navigation](https://developer.android.com/jetpack/compose/navigation)

---

**Dernière mise à jour** : Janvier 2025  
**Version** : 1.0 (Phase 1 complétée)
