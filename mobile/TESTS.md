# 🧪 Guide de Tests - Préparation TestFlight

## 🎯 Objectif

Vérifier que l'application ne crashera pas en production avant de l'envoyer sur TestFlight.

---

## ✅ Tests Manuels Essentiels

### 1. **Test de Démarrage (CRITIQUE)**

**Scénario :** L'app doit démarrer sans crash

**Étapes :**
1. Fermer complètement l'app (swipe up dans le multitâche)
2. Relancer l'app depuis l'icône
3. Vérifier que le splash screen apparaît puis disparaît
4. Vérifier que l'écran de login ou l'accueil s'affiche

**✅ Critères de succès :**
- Pas de crash au démarrage
- Pas de freeze/blocage
- L'écran s'affiche dans les 3 secondes

---

### 2. **Test d'Authentification**

**Scénario :** Connexion et déconnexion

**Étapes :**
1. Se connecter avec un compte valide
2. Vérifier la redirection vers l'accueil
3. Se déconnecter depuis le profil
4. Vérifier la redirection vers le login

**✅ Critères de succès :**
- Pas de crash lors de la connexion
- Les toasts s'affichent correctement (pas d'Alert.alert)
- Navigation fluide

---

### 3. **Test de Tracking GPS**

**Scénario :** Démarrer et arrêter un trajet

**Étapes :**
1. Aller sur l'écran d'accueil
2. Choisir le type de trajet (Travail/Personnel)
3. Cliquer sur "Démarrer le trajet"
4. Vérifier :
   - Toast de confirmation apparaît
   - Vibration haptique (si disponible)
   - Le panneau de trajet en cours s'affiche
   - La distance et durée se mettent à jour
5. Attendre 10-15 secondes
6. Cliquer sur "Terminer"
7. Confirmer la fin du trajet
8. Vérifier :
   - Toast de succès avec distance et points
   - Vibration haptique
   - Le trajet apparaît dans la liste

**✅ Critères de succès :**
- Pas de crash lors du démarrage
- Pas de crash lors de l'arrêt
- Les données GPS sont enregistrées
- Les toasts s'affichent correctement

---

### 4. **Test Mode Offline**

**Scénario :** Comportement sans connexion réseau

**Étapes :**
1. Activer le mode avion
2. Attendre 2-3 secondes
3. Essayer de démarrer un trajet
4. Essayer de sauvegarder un trajet (si possible)
5. Désactiver le mode avion
6. Vérifier que l'app détecte la reconnexion

**✅ Critères de succès :**
- L'app ne crash pas en mode offline
- Les messages d'erreur sont adaptés
- L'app détecte la reconnexion

---

### 5. **Test de Navigation**

**Scénario :** Navigation entre tous les écrans

**Étapes :**
1. Accueil → Trajets → Profil
2. Cliquer sur un trajet dans la liste
3. Retour en arrière
4. Tester tous les onglets de la tab bar
5. Tester le pull-to-refresh sur chaque écran

**✅ Critères de succès :**
- Pas de crash lors de la navigation
- Les transitions sont fluides
- Les données se chargent correctement

---

### 6. **Test de Gestion d'Erreur**

**Scénario :** Vérifier que les erreurs sont bien gérées

**Étapes :**
1. Se connecter avec de mauvais identifiants
2. Essayer de sauvegarder un trajet trop court
3. Essayer d'accéder à un trajet qui n'existe pas
4. Tester avec une connexion instable

**✅ Critères de succès :**
- Pas de crash
- Les toasts d'erreur s'affichent
- Pas d'Alert.alert natif (sauf confirmations critiques)

---

## 🔧 Tests Automatisés (Optionnel mais Recommandé)

### Installation des outils de test

```bash
npm install --save-dev @testing-library/react-native @testing-library/jest-native jest-expo
```

### Test basique de non-régression

Créer `__tests__/App.test.tsx` pour vérifier que l'app démarre sans crash.

---

## 🏗️ Test de Build Production

### Build local de production

```bash
# Build iOS en mode production
eas build --platform ios --profile production --local
```

**Vérifications :**
- Le build se termine sans erreur
- L'app démarre sur un simulateur iOS
- Les fonctionnalités de base fonctionnent

---

## 📱 Tests sur Appareil Physique (RECOMMANDÉ)

### Avant TestFlight

1. **Build de développement :**
   ```bash
   eas build --platform ios --profile development
   ```

2. **Installer via TestFlight interne :**
   - Uploader le build sur Expo
   - Installer via TestFlight interne
   - Tester toutes les fonctionnalités

3. **Tests spécifiques sur appareil :**
   - GPS réel (pas simulateur)
   - Feedback haptique
   - Performance réelle
   - Gestion mémoire

---

## 🚨 Points de Vérification Critiques

### ✅ Checklist avant TestFlight

- [ ] L'app démarre sans crash
- [ ] L'authentification fonctionne
- [ ] Le tracking GPS fonctionne
- [ ] Les toasts s'affichent (pas d'Alert.alert sauf confirmations)
- [ ] Le mode offline ne crash pas
- [ ] La navigation est fluide
- [ ] Les erreurs sont bien gérées
- [ ] Les couleurs de la tab bar sont correctes (vert)
- [ ] Le feedback haptique fonctionne (sur appareil physique)
- [ ] Les variables d'environnement sont bien configurées dans EAS

---

## 🐛 Tests de Régression

### Scénarios qui ont causé des crashes avant

1. **Crash au démarrage (variables Supabase)**
   - ✅ Vérifier que les variables sont dans EAS
   - ✅ Tester avec variables manquantes (devrait afficher erreur, pas crash)

2. **Crash lors de l'initialisation (providers)**
   - ✅ Vérifier l'ordre des providers
   - ✅ Tester le démarrage plusieurs fois de suite

3. **Crash lors de la sauvegarde de trajet**
   - ✅ Tester avec connexion instable
   - ✅ Tester en mode offline
   - ✅ Tester avec trajet très court

---

## 📊 Monitoring en Production

### Après déploiement TestFlight

1. **Surveiller les crash reports dans TestFlight**
2. **Collecter les retours utilisateurs**
3. **Vérifier les logs dans Expo**

---

## 🔍 Commandes Utiles

```bash
# Nettoyer le cache et redémarrer
npm start -- --reset-cache

# Vérifier les erreurs TypeScript
npx tsc --noEmit

# Vérifier les erreurs ESLint (si configuré)
npx eslint .

# Build de test
eas build --platform ios --profile preview
```

---

## 💡 Recommandations

1. **Toujours tester sur appareil physique** avant TestFlight
2. **Tester avec différents états réseau** (WiFi, 4G, offline)
3. **Tester avec différents scénarios d'utilisation**
4. **Garder un build de développement** pour tests rapides
5. **Documenter les bugs trouvés** pour itération
