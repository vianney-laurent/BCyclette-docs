# Configuration de l'Export Automatique Mensuel 🚲

Cette fonctionnalité permet d'envoyer automatiquement un rapport CSV des trajets validés aux entreprises chaque mois via l'API Brevo.

## 1. Déploiement de la Edge Function

Déployez la fonction vers votre projet Supabase :

```bash
supabase functions deploy send-monthly-exports
```

## 2. Configuration des Variables d'Environnement

Vous devez configurer les secrets sur Supabase pour que la fonction puisse envoyer des emails :

```bash
# Votre clé API Brevo (v3)
supabase secrets set BREVO_API_KEY=votre_cle_api

# Email de l'expéditeur (doit être validé sur Brevo)
supabase secrets set BREVO_SENDER_EMAIL=noreply@votre-domaine.com

# Nom de l'expéditeur
supabase secrets set BREVO_SENDER_NAME="B'Cyclette Admin"
```

## 3. Planification du Cron Job (Automatisation)

Pour que la fonction s'exécute chaque jour à minuit (pour vérifier si une entreprise doit recevoir son export aujourd'hui), exécutez ce SQL dans le **SQL Editor** de Supabase :

```sql
-- Active l'extension pg_cron si pas déjà fait
CREATE EXTENSION IF NOT EXISTS pg_cron;

-- Planifie l'exécution de la fonction tous les jours à 00:05
-- Remplacez <PROJECT_ID> par l'ID de votre projet Supabase
SELECT cron.schedule(
  'send-monthly-exports-daily',
  '5 0 * * *',
  $$
  SELECT
    net.http_get(
      url:='https://<PROJECT_ID>.supabase.co/functions/v1/send-monthly-exports',
      headers:=jsonb_build_object('Authorization', 'Bearer ' || CURRENT_SETTING('app.settings.service_role_key'))
    );
  $$
);
```

*Note: Vous pouvez trouver votre PROJECT_ID dans l'URL de votre dashboard Supabase.*

## 4. Fonctionnement

1.  L'admin active l'option dans l'onglet **Réglages** du Dashboard.
2.  Il choisit le destinataire et le jour (ex: le 5 du mois).
3.  Le 5 du mois à minuit, la fonction récupère tous les trajets **validés** de type **travail** du mois civil précédent.
4.  Un CSV est généré et envoyé par email via Brevo.
