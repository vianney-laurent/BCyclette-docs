# B'Cyclette - Documentation Complète 🚲

Bienvenue dans la documentation centralisée du projet **B'Cyclette**, une plateforme complète de gestion de la mobilité durable et du Forfait Mobilités Durables (FMD).

## 📋 Vue d'Ensemble

B'Cyclette est une solution complète qui permet aux entreprises et aux particuliers de gérer leurs trajets à vélo, de suivre leur impact écologique et de bénéficier du Forfait Mobilités Durables.

### Architecture Globale

Le projet est composé de plusieurs applications :

- **Mobile** : Applications React Native (iOS/Android) pour les utilisateurs finaux
- **Dashboard** : Portail web Next.js pour les administrateurs d'entreprise
- **Admin** : Interface super-administration Next.js pour la gestion globale
- **iOS Native** : Application iOS native en Swift/SwiftUI (alternative)
- **Android Native** : Application Android native en Kotlin (alternative)
- **Backend** : Base de données Supabase (PostgreSQL) avec Row Level Security

## 📚 Structure de la Documentation

### 🏗 Architecture
- [Guide de Référence pour les Agents](./architecture/AGENT_REFERENCE.md) - Documentation complète pour les développeurs
- [Résumé B2C vs B2B2C](./architecture/B2C_B2B2C_RESUME.md) - Distinction entre modes B2C et B2B2C
- [Architecture B2B2C / B2C - Plan Détaillé](./architecture/ARCHITECTURE_B2B2C_B2C.md) - Architecture détaillée des modes

### 🗄 Base de Données
- [Documentation Complète de la Base de Données](./database/DOCUMENTATION_DATABASE.md) - Schéma complet, tables, RLS, fonctions
- [Comment Générer la Documentation de la Base de Données](./database/GENERER_DOC_DATABASE.md) - Guide de régénération

### 🔐 Admin (Super-Administration)
- [Guide Agent - Admin](./admin/AGENT_ADMIN.md) - Documentation pour travailler sur `b-cyclette-admin`

### 📊 Dashboard (Administration Entreprise)
- [Guide Agent - Dashboard](./dashboard/AGENT_DASHBOARD.md) - Documentation pour travailler sur `b-cyclette-dashboard`
- [Configuration de l'Export Automatique Mensuel](./dashboard/AUTO_EXPORT_SETUP.md) - Guide d'export automatique

### 📱 Mobile (React Native)
- [Améliorations](./mobile/AMELIORATIONS.md)
- [Build Local](./mobile/BUILD_LOCAL.md)
- [Build TestFlight](./mobile/BUILD_TESTFLIGHT.md)
- [Changelog Priorité Haute](./mobile/CHANGELOG_PRIORITE_HAUTE.md)
- [Quick Start Xcode](./mobile/QUICK_START_XCODE.md)
- [Stratégie de Debug](./mobile/STRATEGIE_DEBUG.md)
- [Tests](./mobile/TESTS.md)

### 🍎 iOS (Native Swift)
- [Guide d'Installation](./ios/SETUP.md)
- [Cahier de Test](./ios/CAHIER_DE_TEST.md)
- [Analyse de Cohérence](./ios/COHERENCE_ANALYSIS.md)
- [Analyse de Qualité de Code](./ios/CODE_QUALITY_ANALYSIS.md)
- [Guide de Développement](./ios/DEVELOPMENT_GUIDELINES.md)
- [Configuration WeatherKit](./ios/WEATHERKIT_SETUP.md)

### 🤖 Android (Native Kotlin)
- [Plan de Développement Android](./android/PLAN_DEVELOPPEMENT_ANDROID.md)
- [Setup](./android/SETUP.md)
- [Corrections Appliquées](./android/CORRECTIONS_APPLIQUEES.md)
- [Phase 1 Complète](./android/PHASE1_COMPLETE.md)
- [Phase 2 HomeScreen](./android/PHASE2_HOMESCREEN.md)
- [Résumé Corrections](./android/RESUME_CORRECTIONS.md)
- [Passe Globale Complète](./android/PASSE_GLOBALE_COMPLETE.md)
- [Debug Compilation](./android/DEBUG_COMPILATION.md)
- [Correction Kotlin Version](./android/CORRECTION_KOTLIN_VERSION.md)
- [Obtenir Erreurs](./android/OBTENIR_ERREURS.md)

## 🚀 Démarrage Rapide

### Pour les Développeurs

1. **Commencer par l'architecture** : Lisez [AGENT_REFERENCE.md](./architecture/AGENT_REFERENCE.md) pour comprendre l'architecture complète
2. **Comprendre les modes** : Consultez [B2C_B2B2C_RESUME.md](./architecture/B2C_B2B2C_RESUME.md) pour la distinction B2C/B2B2C
3. **Explorer la base de données** : Référez-vous à [DOCUMENTATION_DATABASE.md](./database/DOCUMENTATION_DATABASE.md) pour le schéma complet

### Par Composant

- **Admin** : Consultez [AGENT_ADMIN.md](./admin/AGENT_ADMIN.md)
- **Dashboard** : Consultez [AGENT_DASHBOARD.md](./dashboard/AGENT_DASHBOARD.md)
- **Mobile** : Consultez les guides dans [mobile/](./mobile/)
- **iOS** : Consultez [SETUP.md](./ios/SETUP.md) pour commencer
- **Android** : Consultez [SETUP.md](./android/SETUP.md) pour commencer

## 🔄 Maintenance de la Documentation

### Mise à Jour de la Documentation de la Base de Données

La documentation de la base de données peut être régénérée automatiquement. Consultez [GENERER_DOC_DATABASE.md](./database/GENERER_DOC_DATABASE.md) pour les instructions.

### Contribution

Cette documentation est maintenue par l'agent "Documentation". Les agents travaillant sur les différents composants doivent mettre à jour la documentation correspondante dans leur dossier respectif.

## 📝 Conventions

- Tous les fichiers sont en **Markdown** (.md)
- La documentation est organisée par **composant** et par **type** (architecture, guides, etc.)
- Les guides "Agent" sont des références rapides pour les développeurs
- Les guides "Setup" sont pour l'installation et la configuration initiale

## 🔗 Liens Utiles

- **Supabase Dashboard** : [https://supabase.com](https://supabase.com)
- **Documentation Supabase** : [https://supabase.com/docs](https://supabase.com/docs)
- **Next.js Documentation** : [https://nextjs.org/docs](https://nextjs.org/docs)
- **React Native Documentation** : [https://reactnative.dev/docs](https://reactnative.dev/docs)

## 📞 Support

Pour toute question sur la documentation :
1. Consultez d'abord la section correspondante dans cette documentation
2. Vérifiez les guides "Agent" pour des informations spécifiques au composant
3. Consultez la documentation de la base de données pour les questions SQL/RLS

---

**Dernière mise à jour** : Janvier 2026  
**Version de la documentation** : 1.0
