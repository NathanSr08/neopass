# Plan de Retour Arrière (Rollback) — NeonPass

En cas d'anomalie critique survenant après un déploiement, appliquez la procédure suivante.

---

## 1. Retour Arrière du Code Applicatif

Pour revenir immédiatement au commit stable antérieur :

```bash
# Revenir sur la branche principale ou le commit de référence
git checkout main

# Reconstruire le conteneur applicatif
docker-compose build app
docker-compose up -d --force-recreate app
```

---

## 2. Restauration de la Base de Données (si nécessaire)

Si la base de données a été altérée par une opération concurrente ou un import corrompu :

```bash
# Identifier le dernier dump valide
ls -lt pre_deploy_backup_*.sql | head -n 1

# Restaurer le dump dans PostgreSQL
cat pre_deploy_backup_XXXX.sql | docker exec -i neonpass-db psql -U neonpass -d neonpass
```

---

## 3. Vérification Immédiate Post-Rollback

1. Vérifier la santé du service :
   ```bash
   curl -s http://127.0.0.1:3000/healthz
   ```
2. Exécuter la suite de tests fonctionnels :
   ```bash
   npm test
   ```
3. Contrôler les logs applicatifs :
   ```bash
   docker logs --tail 50 neonpass-app
   ```
