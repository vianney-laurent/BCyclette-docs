# Comment Générer la Documentation de la Base de Données

## 🎯 Méthode Recommandée : Fonction SQL

### Étape 1 : Créer la fonction

1. Dans Supabase SQL Editor, exécuter le fichier :
   ```
   supabase/migrations/999_generate_database_doc_function.sql
   ```

2. Cette fonction crée une fonction PL/pgSQL `generate_database_documentation()` qui génère tout le markdown en une seule fois.

### Étape 2 : Exécuter la fonction

Dans Supabase SQL Editor, exécuter :

```sql
SELECT public.generate_database_documentation();
```

### Étape 3 : Récupérer le résultat

1. Le résultat est un **TEXT unique** contenant toute la documentation markdown
2. **Copier le résultat complet**
3. **Coller dans le fichier** `DOCUMENTATION_DATABASE.md` (remplacer tout le contenu)

### Étape 4 : Commiter

```bash
git add DOCUMENTATION_DATABASE.md
git commit -m "docs: mise à jour documentation base de données"
```

---

## 🔄 Régénérer régulièrement

Pour mettre à jour la documentation après des migrations :

1. Exécuter `SELECT public.generate_database_documentation();` dans Supabase SQL Editor
2. Copier/coller le résultat dans `DOCUMENTATION_DATABASE.md`
3. Commiter

---

## ⚡ Alternative : Me donner les résultats

Si vous préférez, vous pouvez :

1. Exécuter `SELECT public.generate_database_documentation();`
2. Me donner le résultat
3. Je génère automatiquement le fichier `DOCUMENTATION_DATABASE.md` pour vous

---

## 📋 Checklist

- [ ] Exécuter `999_generate_database_doc_function.sql` dans Supabase SQL Editor
- [ ] Exécuter `SELECT public.generate_database_documentation();`
- [ ] Copier le résultat complet
- [ ] Coller dans `DOCUMENTATION_DATABASE.md`
- [ ] Commiter dans le repo

---

**Note:** Cette documentation doit être régénérée après chaque migration importante pour refléter l'état réel de la base de données.
