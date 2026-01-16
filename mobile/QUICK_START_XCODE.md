# ⚡ Quick Start - Build Local Xcode

## 🎯 En 5 minutes

### 1. Créer le fichier .env
```bash
# Copier les valeurs depuis Expo.dev
cp .env.example .env
# Puis éditer .env avec vos vraies valeurs
```

### 2. Installer les dépendances
```bash
npm install
cd ios && pod install && cd ..
```

### 3. Générer les fichiers natifs (si nécessaire)
```bash
npx expo prebuild --platform ios
```

### 4. Ouvrir Xcode
```bash
open ios/BCyclette.xcworkspace
```

### 5. Dans Xcode
1. Sélectionner un simulateur (ex: iPhone 15)
2. Cliquer sur ▶️ Run (Cmd+R)
3. Attendre la compilation

### 6. Lancer Metro (dans un autre terminal)
```bash
npm start
```

---

## 🔑 Variables d'environnement

**Important** : Les variables doivent être dans `.env` à la racine :
```
EXPO_PUBLIC_SUPABASE_URL=https://votre-projet.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=votre-clé-anon-supabase
```

Expo les charge automatiquement au runtime.

---

## ⚠️ Si erreur "No such module"

```bash
cd ios
rm -rf Pods Podfile.lock
pod install
cd ..
```

---

## 📱 Pour tester sur iPhone physique

1. Connecter l'iPhone via USB
2. Dans Xcode, sélectionner votre iPhone dans la liste des devices
3. Accepter la confiance sur l'iPhone
4. Cliquer sur ▶️ Run

---

## 🚀 Build de production

```bash
eas build --platform ios --profile production --local
```

Ou via Xcode : Product > Archive > Distribute App
