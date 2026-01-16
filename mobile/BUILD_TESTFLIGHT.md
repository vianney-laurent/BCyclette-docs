# 🚀 Build pour TestFlight - Guide Complet

## ⚠️ IMPORTANT : Variables d'environnement

Pour un build de production (Archive Xcode), les variables d'environnement doivent être **incluses dans le bundle JavaScript**. Il y a deux méthodes :

---

## 🎯 Méthode 1 : EAS Build (RECOMMANDÉ) ✅

**Avantages :**
- ✅ Variables d'environnement gérées automatiquement
- ✅ Build optimisé et reproductible
- ✅ Pas de problème de variables manquantes

### Étapes :

1. **Vérifier que les variables sont dans Expo.dev** (déjà fait ✅)

2. **Builder avec EAS :**
```bash
# Build local (plus rapide pour tester)
eas build --platform ios --profile production --local

# Ou build sur les serveurs EAS (recommandé pour TestFlight)
eas build --platform ios --profile production
```

3. **Uploader sur TestFlight :**
```bash
eas submit --platform ios
```

---

## 🔧 Méthode 2 : Archive Xcode Direct

**⚠️ Attention :** Pour que les variables fonctionnent avec Archive Xcode, il faut s'assurer qu'elles sont dans le bundle.

### Option A : Utiliser EAS Build local (Recommandé même pour Xcode)

```bash
# 1. Builder avec EAS (cela crée un .ipa avec les variables incluses)
eas build --platform ios --profile production --local

# 2. Le .ipa sera dans le dossier courant
# 3. Uploader via Xcode Organizer ou Transporter
```

### Option B : Archive Xcode pur (Plus complexe)

Si vous voulez vraiment utiliser Archive Xcode directement :

1. **S'assurer que le .env est présent** (déjà fait ✅)

2. **Builder le bundle JavaScript avec les variables :**
```bash
# Lancer Metro avec les variables
EXPO_PUBLIC_SUPABASE_URL="votre-url" \
EXPO_PUBLIC_SUPABASE_ANON_KEY="votre-clé" \
npx expo export --platform ios --output-dir ./dist
```

3. **Dans Xcode :**
   - Product > Scheme > Edit Scheme
   - Run > Arguments > Environment Variables
   - Ajouter les variables (mais ça ne marche que pour Run, pas Archive)

4. **Pour Archive, utiliser un script de build :**
   - Ajouter un "Run Script Phase" dans Xcode qui charge le .env

**⚠️ Problème :** Archive Xcode ne lance pas Metro bundler, donc les variables du .env ne sont pas automatiquement incluses dans le bundle JavaScript final.

---

## ✅ Solution Recommandée

**Utiliser EAS Build même en local :**

```bash
# 1. Builder avec EAS (les variables depuis Expo.dev seront utilisées)
eas build --platform ios --profile production --local

# 2. Le fichier .ipa sera généré
# 3. Uploader sur TestFlight via :
eas submit --platform ios
# Ou via Xcode Organizer > Distribute App
```

**Avantages :**
- ✅ Variables automatiquement incluses
- ✅ Build optimisé
- ✅ Pas de configuration supplémentaire
- ✅ Même processus que les builds cloud

---

## 📝 Checklist pour TestFlight

- [ ] Variables configurées dans Expo.dev (déjà fait ✅)
- [ ] `.env` présent localement (pour tests locaux)
- [ ] Build avec EAS : `eas build --platform ios --profile production --local`
- [ ] Tester le .ipa généré
- [ ] Uploader sur TestFlight : `eas submit --platform ios`

---

## 🔍 Vérifier que les variables sont incluses

Après le build, vous pouvez vérifier dans les logs :
```bash
# Les variables EXPO_PUBLIC_* sont remplacées dans le code au build time
# Elles apparaissent comme des valeurs littérales dans le bundle JavaScript
```

---

## 💡 Pourquoi EAS Build est mieux ?

1. **Variables automatiques** : EAS charge les variables depuis Expo.dev
2. **Bundle optimisé** : Le JavaScript est optimisé pour la production
3. **Reproductible** : Même résultat à chaque fois
4. **Moins d'erreurs** : Pas de problème de variables manquantes

---

## 🚨 Si vous Archivez quand même avec Xcode

Si vous archivez directement avec Xcode sans EAS, les variables du `.env` **ne seront PAS** automatiquement incluses dans le bundle JavaScript, ce qui causera un crash car Supabase ne sera pas configuré.

**Solution temporaire** : Hardcoder les valeurs dans `lib/supabase.ts` (⚠️ NE PAS COMMITTER) :

```typescript
// TEMPORAIRE - Ne pas committer !
const supabaseUrl = 'https://votre-projet.supabase.co';
const supabaseAnonKey = 'votre-clé';
```

Mais c'est **très mauvais** car les secrets seront dans le code.

---

## ✅ Conclusion

**Pour TestFlight, utilisez EAS Build :**
```bash
eas build --platform ios --profile production --local
eas submit --platform ios
```

C'est la méthode la plus sûre et la plus simple ! 🎯
