# 🔧 Stratégie de Debug - Version Minimale

## 🎯 Objectif

Isoler le problème de crash en désactivant temporairement les nouvelles fonctionnalités pour identifier la cause exacte.

## ✅ Changements appliqués

### 1. Providers désactivés temporairement
- `ToastProvider` : Désactivé dans `app/_layout.tsx`
- `NetworkProvider` : Désactivé dans `app/_layout.tsx`

### 2. Modules natifs désactivés
- `expo-haptics` : Tous les appels commentés dans `context/tracker.tsx`
- `@react-native-community/netinfo` : Plus utilisé au démarrage

### 3. Fallbacks ajoutés
- `useToast()` : Retourne des fonctions fallback (Alert.alert) si le provider n'est pas monté
- `useNetwork()` : Retourne `isConnected: true` par défaut dans tracker

## 📋 Architecture actuelle

```
AuthProvider
  └─ TrackerProvider (sans Toast/Network)
      └─ RootLayoutNav
```

## 🧪 Tests à effectuer

1. **Build et test cette version minimale**
   - Si ça fonctionne → Le problème vient de Toast/Network/Haptics
   - Si ça crash encore → Le problème est ailleurs (Supabase, Auth, etc.)

2. **Si ça fonctionne, réactiver progressivement :**
   - Étape 1 : Réactiver ToastProvider seul
   - Étape 2 : Réactiver NetworkProvider seul
   - Étape 3 : Réactiver Haptics
   - Étape 4 : Tout réactiver

## 🔄 Pour réactiver les fonctionnalités

### Réactiver ToastProvider :
```typescript
// Dans app/_layout.tsx
import { ToastProvider } from '../context/toast';

export default function RootLayout() {
  return (
    <ToastProvider>
      <AuthProvider>
        <TrackerProvider>
          <RootLayoutNav />
        </TrackerProvider>
      </AuthProvider>
    </ToastProvider>
  );
}
```

### Réactiver NetworkProvider :
```typescript
// Dans app/_layout.tsx
import { NetworkProvider } from '../context/network';

export default function RootLayout() {
  return (
    <ToastProvider>
      <NetworkProvider>
        <AuthProvider>
          <TrackerProvider>
            <RootLayoutNav />
          </TrackerProvider>
        </AuthProvider>
      </NetworkProvider>
    </ToastProvider>
  );
}
```

### Réactiver Haptics :
```typescript
// Dans context/tracker.tsx
import * as Haptics from 'expo-haptics';

// Décommenter les lignes Haptics.*
```

## 📝 Notes

- Les fonctionnalités sont désactivées mais le code est toujours là (commenté)
- Les fallbacks permettent à l'app de fonctionner sans ces modules
- Une fois le problème identifié, on pourra réactiver progressivement
