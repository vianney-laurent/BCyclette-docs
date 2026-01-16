# Guide d'installation - B'Cyclette iOS

## Prérequis

- Xcode 16.0 ou supérieur
- iOS 18.6+ (simulateur ou appareil)
- Compte Supabase avec les mêmes credentials que l'app React Native

## Étapes d'installation

### 1. Ouvrir le projet dans Xcode

```bash
cd Bcyclette
open BCyclette.xcodeproj
```

### 2. Ajouter la dépendance Supabase

1. Dans Xcode, allez dans **File → Add Package Dependencies**
2. Entrez l'URL : `https://github.com/supabase/supabase-swift`
3. Sélectionnez la version `2.0.0` ou supérieure
4. Cliquez sur **Add Package**

### 3. Configurer les credentials Supabase

Ouvrez `BCyclette/Info.plist` et ajoutez/modifiez ces clés avec vos valeurs :

```xml
<key>SUPABASE_URL</key>
<string>https://votre-projet.supabase.co</string>
<key>SUPABASE_ANON_KEY</key>
<string>votre-cle-anon-ici</string>
```

**⚠️ Important :** Ne commitez JAMAIS le fichier `Info.plist` avec les vraies credentials dans un dépôt public. Utilisez des variables d'environnement ou un fichier de configuration séparé pour la production.

### 4. Build et Run

1. Sélectionnez un simulateur iOS 18.6+ ou connectez un appareil
2. Appuyez sur **Cmd+R** pour build et lancer l'app

## Structure du projet

```
BCyclette/
├── BCyclette/
│   ├── Config/
│   │   └── SupabaseConfig.swift      # Configuration Supabase
│   ├── Services/
│   │   └── SupabaseService.swift     # Service Supabase (singleton)
│   ├── ViewModels/
│   │   ├── AuthViewModel.swift       # Gestion de l'authentification
│   │   └── HomeViewModel.swift       # Logique du dashboard
│   ├── Views/
│   │   ├── Auth/
│   │   │   ├── LoginView.swift       # Écran de connexion
│   │   │   └── RegisterView.swift    # Écran d'inscription
│   │   └── Main/
│   │       ├── MainTabView.swift     # Navigation principale (TabBar)
│   │       ├── HomeView.swift        # Dashboard
│   │       ├── TripsView.swift       # Liste des trajets
│   │       └── ProfileView.swift     # Profil utilisateur
│   ├── BCycletteApp.swift            # Point d'entrée de l'app
│   └── Info.plist                    # Configuration (credentials Supabase)
└── README.md
```

## Fonctionnalités implémentées

- ✅ Authentification (Login/Register)
- ✅ Navigation avec TabBar
- ✅ Dashboard avec statistiques (km, CO2, points, cagnotte)
- ⏳ Liste des trajets (à venir)
- ⏳ Profil utilisateur complet (à venir)
- ⏳ Tracking GPS (à venir)

## Architecture

- **SwiftUI** pour l'interface utilisateur
- **MVVM** (Model-View-ViewModel) pour l'architecture
- **Swift Package Manager** pour les dépendances
- **Supabase Swift SDK** pour le backend

## Dépannage

### Erreur : "Supabase is not configured"
- Vérifiez que `SUPABASE_URL` et `SUPABASE_ANON_KEY` sont bien définis dans `Info.plist`
- Assurez-vous que les valeurs ne contiennent pas "placeholder"

### Erreur de build : Package not found
- Vérifiez votre connexion internet
- Réessayez d'ajouter le package Supabase via Xcode

### L'app crash au démarrage
- Vérifiez que les credentials Supabase sont corrects
- Vérifiez les logs dans la console Xcode pour plus de détails
