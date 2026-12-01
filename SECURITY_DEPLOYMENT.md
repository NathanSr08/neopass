# Procédure de Déploiement Sécurisé — NeonPass

Ce guide détaille les exigences et étapes préalables avant tout déploiement en production.

---

## 1. Pré-requis Impératifs

1. **Variables d'environnement (.env de production) :**
   - `ADMIN_PASSWORD` : Ne jamais utiliser le mot de passe par défaut. Longueur minimale : 16 caractères aléatoires (majuscules, minuscules, chiffres, symboles).
   - `DB_PASSWORD` : Mot de passe PostgreSQL fort et distinct des autres services.
   - `SMTP_PASS` : Mot de passe d'application Google 16 caractères généré depuis le compte Google officiel.
   - `DOMAIN` : Nom de domaine pleinement qualifié (ex: `neonpass.uned.live`).
   - `WA_NUMBER` : Numéro de téléphone WhatsApp officiel au format international sans espace.

2. **Rotation des Secrets :**
   - Révoquer immédiatement l'ancien mot de passe d'application Google sur https://myaccount.google.com/apppasswords.
   - Générer un nouveau mot de passe d'application et l'inscrire dans le fichier `.env` du serveur.

---

## 2. Étapes de Déploiement

1. **Sauvegarde de précaution préalable :**
   ```bash
   docker exec -t neonpass-db pg_dump -U neonpass -d neonpass --clean --if-exists > pre_deploy_backup_$(date +%Y%m%d_%H%M%S).sql
   ```

2. **Revue des modifications :**
   ```bash
   git status
   git diff main..security/hardening
   ```

3. **Rebuild des conteneurs :**
   ```bash
   docker-compose build --no-cache app
   docker-compose up -d --force-recreate app
   ```

4. **Validation post-déploiement :**
   ```bash
   npm test
   curl -I https://neonpass.uned.live/healthz
   ```
   Vérifier la présence des en-têtes `Strict-Transport-Security` et `Content-Security-Policy`.
