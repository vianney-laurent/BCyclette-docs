# 🏗️ Guide de Build Local avec Xcode

## 📋 Prérequis

- Xcode installé (dernière version)
- CocoaPods installé (`sudo gem install cocoapods`)
- Node.js et npm installés
- Compte Apple Developer (pour signer l'app)

---

## 🚀 Step-by-Step

### 1. Installer les dépendances

```bash
# Installer les dépendances npm
npm install

# Installer les pods iOS
cd ios
pod install
cd ..
```

### 2. Configurer les variables d'environnement

**Option A : Via fichier .env (Recommandé)**

1. Créer/modifier le fichier `.env` à la racine :
```bash
EXPO_PUBLIC_SUPABASE_URL=https://votre-projet.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=votre-clé-anon-supabase
```

2. Vérifier que `.env` est dans `.gitignore` (ne pas committer)

**Option B : Via Xcode Build Settings**

1. Ouvrir `ios/BCyclette.xcworkspace` dans Xcode
2. Sélectionner le projet "BCyclette" dans le navigateur
3. Aller dans "Build Settings"
4. Chercher "Preprocessor Macros" ou "User-Defined Settings"
5. Ajouter :
   - `EXPO_PUBLIC_SUPABASE_URL` = `https://votre-projet.supabase.co`
   - `EXPO_PUBLIC_SUPABASE_ANON_KEY` = `votre-clé-anon-supabase`

### 3. Préparer le build Expo

```bash
# Générer les fichiers natifs iOS
npx expo prebuild --platform ios --clean
```

⚠️ **Note** : Si vous avez déjà un dossier `ios/` avec des modifications, utilisez `--no-install` pour ne pas écraser vos pods.

### 4. Ouvrir dans Xcode

```bash
# Ouvrir le workspace (pas le .xcodeproj)
open ios/BCyclette.xcworkspace
```

### 5. Configurer la signature dans Xcode

1. Dans Xcode, sélectionner le projet "BCyclette"
2. Aller dans l'onglet "Signing & Capabilities"
3. Cocher "Automatically manage signing"
4. Sélectionner votre "Team" (votre compte Apple Developer)
5. Vérifier que le "Bundle Identifier" est `com.bcyclette.app`

### 6. Sélectionner le device/simulateur

- **Pour tester sur simulateur** : Sélectionner un simulateur iOS dans la barre d'outils
- **Pour tester sur appareil physique** : Connecter votre iPhone et le sélectionner

### 7. Builder et lancer

**Méthode 1 : Via Xcode (Recommandé)**
1. Cliquer sur le bouton ▶️ "Run" (ou Cmd+R)
2. Attendre la compilation
3. L'app se lance automatiquement

**Méthode 2 : Via ligne de commande**
```bash
# Build pour simulateur
xcodebuild -workspace ios/BCyclette.xcworkspace \
  -scheme BCyclette \
  -configuration Debug \
  -sdk iphonesimulator \
  -destination 'platform=iOS Simulator,name=iPhone 15' \
  build

# Puis lancer le simulateur et installer
xcrun simctl boot "iPhone 15"
xcrun simctl install booted ios/build/Build/Products/Debug-iphonesimulator/BCyclette.app
xcrun simctl launch booted com.bcyclette.app
```

### 8. Build de production (pour TestFlight)

```bash
# Via EAS (recommandé)
eas build --platform ios --profile production --local

# Ou via Xcode directement :
# 1. Changer le schéma en "Release" dans Xcode
# 2. Product > Archive
# 3. Organizer > Distribute App
```

---

## 🔧 Dépannage

### Erreur "No such module"
```bash
cd ios
pod install
cd ..
```

### Erreur de signature
- Vérifier que votre compte Apple Developer est configuré
- Vérifier le Bundle Identifier
- Essayer de nettoyer le build : Product > Clean Build Folder (Cmd+Shift+K)

### Variables d'environnement non chargées
- Vérifier que le fichier `.env` est à la racine du projet
- Redémarrer Metro bundler : `npm start -- --reset-cache`
- Vérifier dans Xcode que les variables sont bien définies

### Erreur "Command PhaseScriptExecution failed"
```bash
cd ios
rm -rf Pods Podfile.lock
pod install
cd ..
```

---

## 📝 Notes importantes

1. **Fichier .env** : Ne jamais committer ce fichier (déjà dans .gitignore)
2. **Workspace vs Project** : Toujours ouvrir `.xcworkspace`, jamais `.xcodeproj`
3. **Pods** : Toujours faire `pod install` après avoir modifié les dépendances
4. **Variables d'environnement** : Elles sont chargées automatiquement par Expo au runtime

---

## ✅ Checklist avant build

- [ ] `.env` configuré avec les vraies valeurs
- [ ] `npm install` exécuté
- [ ] `pod install` exécuté
- [ ] Signature configurée dans Xcode
- [ ] Device/simulateur sélectionné
- [ ] Metro bundler lancé (`npm start` dans un autre terminal)

---

## 🚀 Commandes rapides

```bash
# Setup complet
npm install && cd ios && pod install && cd ..

# Lancer Metro bundler (dans un terminal séparé)
npm start

# Ouvrir Xcode
open ios/BCyclette.xcworkspace

# Nettoyer et rebuilder
cd ios && rm -rf build && cd .. && xcodebuild clean
```
