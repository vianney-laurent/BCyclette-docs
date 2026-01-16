# 🔧 Guide de Configuration - BCyclette Android

## Configuration Supabase

### Étape 1 : Créer le fichier local.properties

À la racine du projet, créez un fichier `local.properties` (s'il n'existe pas déjà) :

```bash
# Windows
type nul > local.properties

# macOS/Linux
touch local.properties
```

### Étape 2 : Ajouter vos credentials Supabase

Éditez `local.properties` et ajoutez :

```properties
## Configuration Supabase
SUPABASE_URL=https://votre-projet.supabase.co
SUPABASE_ANON_KEY=votre_cle_anon_supabase
```

### Où trouver ces valeurs ?

1. **SUPABASE_URL** :
   - Connectez-vous à votre projet sur [supabase.com](https://supabase.com)
   - Allez dans **Settings** → **API**
   - Copiez l'**URL du projet** (ex: `https://xxxxx.supabase.co`)

2. **SUPABASE_ANON_KEY** :
   - Dans la même page **Settings** → **API**
   - Copiez la **clé anonyme (anon/public)** sous **Project API keys**

### Étape 3 : Vérifier la configuration

1. Synchronisez Gradle dans Android Studio
2. Le fichier `BuildConfig.java` sera généré automatiquement avec vos valeurs
3. L'app utilisera ces valeurs via `SupabaseConfig`

## ⚠️ Sécurité

- **NE COMMITEZ JAMAIS** le fichier `local.properties` (déjà dans `.gitignore`)
- Utilisez `local.properties.example` comme template pour votre équipe
- En production, utilisez des secrets sécurisés (variables d'environnement CI/CD)

## 🧪 Test de la Configuration

Une fois configuré, vous pouvez tester la connexion Supabase en lançant l'app :

1. L'app affiche l'écran de connexion
2. Essayez de vous connecter avec un compte existant
3. Si la configuration est correcte, la connexion fonctionnera

Si vous voyez une erreur `SUPABASE_URL must be set`, vérifiez que :
- Le fichier `local.properties` existe à la racine du projet
- Les valeurs sont correctes (sans guillemets supplémentaires)
- Vous avez synchronisé Gradle après avoir modifié `local.properties`
