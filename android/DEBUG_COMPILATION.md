# 🔍 Guide de Debug - Erreurs de Compilation

## Pour obtenir les erreurs détaillées

### Méthode 1 : Dans Android Studio

1. Ouvrez la fenêtre **Build** en bas de l'écran
2. Cliquez sur l'onglet **Build**
3. Cherchez les erreurs en rouge avec des messages détaillés
4. Cliquez sur une erreur pour voir le fichier et la ligne concernés

### Méthode 2 : Terminal (si gradlew existe)

```bash
cd /Users/19000108/Workspace/Perso/BCyclette/BCyclette-Android
./gradlew :app:assembleDebug --stacktrace 2>&1 | grep -A 20 "error:"
```

### Méthode 3 : Logs de compilation

Les logs de compilation sont dans :
- `build/reports/problems/problems-report.html`
- Ouvrez ce fichier dans un navigateur pour voir les erreurs détaillées

## Erreurs courantes et solutions

### 1. Erreur KSP
- **Cause** : Version KSP incorrecte ou incompatible
- **Solution** : Version corrigée à `1.9.20-1.0.14`

### 2. Erreur Supabase
- **Cause** : Syntaxe Supabase 3.x incorrecte
- **Solution** : Utiliser `buildJsonObject` pour le champ `data`

### 3. Erreur d'import
- **Cause** : Imports manquants ou incorrects
- **Solution** : Vérifier tous les imports dans les fichiers

### 4. Erreur de type
- **Cause** : Types Supabase 3.x différents
- **Solution** : Retirer les imports `UserInfo` et `UserSession` explicites

## Fichiers à vérifier en cas d'erreur

1. `app/build.gradle.kts` - Configuration build
2. `app/src/main/java/.../repositories/SupabaseRepository.kt` - Syntaxe Supabase
3. `app/src/main/java/.../repositories/AuthRepository.kt` - Imports
4. Tous les fichiers dans `presentation/ui/` - Syntaxe Compose

## Prochaines étapes

1. Ouvrir `build/reports/problems/problems-report.html` pour voir les erreurs exactes
2. Partager les erreurs spécifiques pour correction ciblée
