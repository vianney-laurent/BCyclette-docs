# Configuration WeatherKit

## Prérequis

- iOS 16.0+ (WeatherKit est disponible depuis iOS 16)
- Compte Apple Developer
- Xcode 14.0+

## Étapes de Configuration

### 1. Activer WeatherKit dans le Developer Portal

1. Aller sur [Apple Developer Portal](https://developer.apple.com/account/)
2. Sélectionner "Certificates, Identifiers & Profiles"
3. Aller dans "Identifiers" → Sélectionner votre App ID (ex: `com.bcyclette.app`)
4. Cocher la case "WeatherKit" dans les Capabilities
5. Enregistrer les modifications

### 2. Ajouter la Capability dans Xcode

1. Ouvrir le projet dans Xcode
2. Sélectionner le target "BCyclette"
3. Aller dans l'onglet "Signing & Capabilities"
4. Cliquer sur "+ Capability"
5. Rechercher et ajouter "WeatherKit"

### 3. Vérifier la Configuration

- La capability WeatherKit doit apparaître dans "Signing & Capabilities"
- Le Bundle Identifier doit correspondre **exactement** à celui configuré dans le Developer Portal
- Vérifier que le Bundle Identifier dans Xcode est bien `com.bcyclette.app` (ou celui que vous avez configuré)

### 4. Régénérer les Provisioning Profiles

**IMPORTANT** : Après avoir activé WeatherKit dans le Developer Portal, il faut régénérer les provisioning profiles :

1. Dans Xcode, aller dans "Signing & Capabilities"
2. Décocher puis recocher "Automatically manage signing"
3. Ou supprimer manuellement les profiles et laisser Xcode les régénérer
4. **Alternative** : Aller dans le Developer Portal → "Profiles" → Supprimer les profiles existants → Xcode les recréera automatiquement

### 5. Attendre la Propagation

- Les changements dans le Developer Portal peuvent prendre **5-10 minutes** à se propager
- Si l'erreur persiste, attendre quelques minutes et réessayer

## Dépannage - Erreur JWT

Si vous obtenez l'erreur :
```
Failed to generate jwt token for: com.apple.weatherkit.authservice
Error Domain=WeatherDaemon.WDSJWTAuthenticatorServiceListener.Errors Code=2
```

### Solutions à essayer (dans l'ordre) :

1. **Vérifier le Bundle Identifier**
   - Dans Xcode : Target → General → Bundle Identifier
   - Doit correspondre **exactement** à celui dans le Developer Portal avec WeatherKit activé
   - Exemple : `com.bcyclette.app`

2. **Vérifier la Team et la Signature**
   - Dans Xcode : "Signing & Capabilities"
   - Vérifier que la bonne Team est sélectionnée
   - Vérifier que "Automatically manage signing" est coché
   - Vérifier qu'il n'y a pas d'erreur de signature (icône rouge)

3. **Nettoyer et Rebuild**
   ```bash
   # Dans Xcode
   Product > Clean Build Folder (Cmd+Shift+K)
   # Puis rebuild
   ```

4. **Régénérer les Provisioning Profiles**
   - Dans Xcode : "Signing & Capabilities"
   - Cliquer sur "Download Manual Profiles" si disponible
   - Ou supprimer les profiles dans le Developer Portal et laisser Xcode les recréer

5. **Vérifier dans le Developer Portal**
   - Aller sur [developer.apple.com](https://developer.apple.com/account/)
   - Certificates, Identifiers & Profiles → Identifiers
   - Sélectionner votre App ID
   - Vérifier que WeatherKit est bien coché et enregistré
   - Si ce n'est pas le cas, cocher, enregistrer, attendre 5-10 minutes

6. **Tester sur un Appareil Physique**
   - WeatherKit peut parfois avoir des problèmes sur le simulateur
   - Essayer sur un iPhone réel connecté

7. **Vérifier la Version d'iOS**
   - WeatherKit nécessite iOS 16.0+
   - Vérifier que le simulateur/appareil est sur iOS 16+

## Utilisation

WeatherKit est **gratuit** jusqu'à 500 000 requêtes/mois pour les apps en production.

L'app utilise automatiquement WeatherKit pour :
- Récupérer les conditions météo actuelles
- Obtenir les prévisions horaires
- Détecter la pluie à venir dans l'heure

## Notes

- WeatherKit nécessite une localisation valide pour fonctionner
- Les données sont mises en cache automatiquement par WeatherKit
- Aucune clé API n'est nécessaire (contrairement à OpenWeatherMap, etc.)
- Les changements dans le Developer Portal peuvent prendre quelques minutes à se propager
