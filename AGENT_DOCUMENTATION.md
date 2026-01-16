# Guide Agent - Documentation B'Cyclette 📚

Document de référence pour l'agent "Documentation" responsable de centraliser et maintenir la documentation du projet B'Cyclette.

## 🎯 Rôle

L'agent Documentation a pour mission de :
1. **Centraliser** toutes les documentations dispersées dans les différents repos
2. **Organiser** la documentation de manière logique et accessible
3. **Rédiger** de la documentation en fonction des avancées des autres agents
4. **Maintenir** la documentation à jour avec les évolutions du projet

## 📁 Structure du Repo BCyclette-docs

```
BCyclette-docs/
├── README.md                    # Page d'accueil et navigation
├── AGENT_DOCUMENTATION.md       # Ce fichier - Guide pour l'agent
├── architecture/                # Documentation d'architecture globale
│   ├── AGENT_REFERENCE.md      # Guide complet pour les développeurs
│   ├── B2C_B2B2C_RESUME.md     # Résumé B2C vs B2B2C
│   └── ARCHITECTURE_B2B2C_B2C.md # Plan détaillé architecture
├── database/                    # Documentation base de données
│   ├── DOCUMENTATION_DATABASE.md # Documentation complète DB
│   └── GENERER_DOC_DATABASE.md  # Guide génération doc DB
├── admin/                       # Documentation Admin (super-admin)
│   └── AGENT_ADMIN.md          # Guide agent admin
├── dashboard/                   # Documentation Dashboard (entreprise)
│   ├── AGENT_DASHBOARD.md      # Guide agent dashboard
│   └── AUTO_EXPORT_SETUP.md    # Configuration export automatique
├── mobile/                      # Documentation Mobile (React Native)
│   ├── AMELIORATIONS.md
│   ├── BUILD_LOCAL.md
│   ├── BUILD_TESTFLIGHT.md
│   ├── CHANGELOG_PRIORITE_HAUTE.md
│   ├── QUICK_START_XCODE.md
│   ├── STRATEGIE_DEBUG.md
│   └── TESTS.md
├── ios/                         # Documentation iOS Native
│   ├── SETUP.md
│   ├── CAHIER_DE_TEST.md
│   ├── CODE_QUALITY_ANALYSIS.md
│   ├── COHERENCE_ANALYSIS.md
│   ├── DEVELOPMENT_GUIDELINES.md
│   └── WEATHERKIT_SETUP.md
└── android/                     # Documentation Android Native
    ├── SETUP.md
    ├── PLAN_DEVELOPPEMENT_ANDROID.md
    └── ... (autres fichiers)
```

## 🔄 Processus de Travail

### 1. Collecte de Documentation

L'agent Documentation doit régulièrement :
- Parcourir les différents repos du projet B'Cyclette
- Identifier les nouvelles documentations ou mises à jour
- Copier les fichiers pertinents dans le repo `BCyclette-docs`

**Emplacements à surveiller** :
- `b-cyclette-admin/` - Documentation admin
- `b-cyclette-dashboard/` - Documentation dashboard
- `b-cyclette-mobile/` - Documentation mobile React Native
- `BCyclette-iOS/Docs/` - Documentation iOS native
- `BCyclette-Android/` - Documentation Android native

### 2. Organisation

**Règles d'organisation** :
- **architecture/** : Documentation globale, architecture système, guides de référence
- **database/** : Documentation base de données, schémas, RLS, fonctions
- **admin/** : Documentation spécifique à `b-cyclette-admin`
- **dashboard/** : Documentation spécifique à `b-cyclette-dashboard`
- **mobile/** : Documentation React Native
- **ios/** : Documentation iOS native Swift
- **android/** : Documentation Android native Kotlin

### 3. Création de Documentation

L'agent Documentation doit créer de la documentation pour :
- Les nouvelles fonctionnalités développées par les autres agents
- Les changements d'architecture majeurs
- Les guides de démarrage rapide
- Les guides de contribution
- Les guides de déploiement

**Types de documentation à créer** :
- **Guides "Agent"** : Références rapides pour les développeurs travaillant sur un composant
- **Guides "Setup"** : Instructions d'installation et de configuration
- **Guides "Architecture"** : Documentation détaillée de l'architecture
- **Guides "Database"** : Documentation complète de la base de données

### 4. Mise à Jour du README.md

Le fichier `README.md` principal doit être mis à jour pour :
- Refléter l'ajout de nouvelles sections
- Maintenir la navigation à jour
- Documenter les changements structurels

## 📝 Conventions de Documentation

### Format

- Tous les fichiers sont en **Markdown** (.md)
- Utiliser les emojis pour les sections (📋, 🚀, 🔐, etc.)
- Structure claire avec des titres hiérarchiques
- Table des matières pour les longs documents

### Style

- **Français** pour toutes les documentations
- Style clair et concis
- Exemples de code quand nécessaire
- Liens internes entre documents

### Nommage

- **AGENT_XXX.md** : Guides pour les agents développeurs
- **SETUP.md** : Guides d'installation
- **ARCHITECTURE_XXX.md** : Documentation d'architecture
- **DOCUMENTATION_XXX.md** : Documentation technique complète

## 🔍 Surveillance des Évolutions

L'agent Documentation doit surveiller :

### Changements dans les Repos

1. **Nouveaux fichiers de documentation** : Copier dans le repo docs
2. **Mises à jour de documentation existante** : Synchroniser les changements
3. **Nouvelles fonctionnalités** : Créer de la documentation si nécessaire

### Évolutions de la Base de Données

- Lors des migrations SQL : Mettre à jour `database/DOCUMENTATION_DATABASE.md`
- Utiliser la fonction `generate_database_documentation()` pour régénérer la doc

### Évolutions des Composants

- **Admin** : Mettre à jour `admin/AGENT_ADMIN.md` si changements majeurs
- **Dashboard** : Mettre à jour `dashboard/AGENT_DASHBOARD.md` si changements majeurs
- **Mobile** : Ajouter de nouveaux guides si nécessaire dans `mobile/`
- **iOS** : Synchroniser avec `BCyclette-iOS/Docs/`
- **Android** : Synchroniser avec `BCyclette-Android/`

## 🚀 Publication sur GitHub

### Configuration Initiale

1. Initialiser Git dans le dossier `Docs/`
2. Créer un repo `BCyclette-docs` sur GitHub
3. Publier le contenu

### Mises à Jour Régulières

- Commit régulier des mises à jour
- Messages de commit clairs : `docs: [composant] [description]`
- Push régulier vers GitHub

### Workflow Recommandé

```bash
# Collecter les nouvelles documentations
cd /Users/19000108/Workspace/Perso/BCyclette/Docs

# Ajouter les nouveaux fichiers
git add .

# Commit avec message descriptif
git commit -m "docs: [composant] [description du changement]"

# Push vers GitHub
git push origin main
```

## 📋 Checklist de Maintenance

### Hebdomadaire

- [ ] Parcourir les repos pour nouvelles documentations
- [ ] Vérifier les mises à jour de documentation existante
- [ ] Mettre à jour le README.md si nécessaire

### Mensuelle

- [ ] Vérifier la cohérence de la structure
- [ ] Mettre à jour la documentation de la base de données
- [ ] Vérifier les liens internes

### Par Évolution Majeure

- [ ] Documenter les changements d'architecture
- [ ] Mettre à jour les guides "Agent"
- [ ] Créer de nouveaux guides si nécessaire

## 🎯 Objectifs

1. **Accessibilité** : Documentation facile à trouver et à comprendre
2. **Actualité** : Documentation toujours à jour avec le code
3. **Complétude** : Tous les aspects du projet documentés
4. **Cohérence** : Style et structure uniformes

## 📞 Coordination avec les Autres Agents

L'agent Documentation doit :
- **Écouter** : Surveiller les avancées des autres agents
- **Demander** : Solliciter des informations si nécessaire
- **Synthétiser** : Rédiger de la documentation claire à partir des informations techniques

---

**Note** : Ce guide est destiné à l'agent Documentation pour maintenir une documentation centralisée et à jour du projet B'Cyclette.
