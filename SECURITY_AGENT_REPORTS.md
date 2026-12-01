# Rapports Détaillés des Agents Spécialisés — Audit Multi-Agents NeonPass

**Date :** 2026-11-26  
**Branche d'audit :** `security/hardening`  
**Orchestration :** Antigravity Multi-Agents (`run_workflow` parallel pipelines)  

---

## 1. AGENT 01 — AUTHENTICATION SECURITY

### Synthèse du Périmètre
Audit complet de l'authentification client/admin, gestion des sessions, OTP, TOTP, hachage des mots de passe, timing attacks, rate limiting et attributs de cookies.

### Vulnérabilités Identifiées
1. **[AG1-01 / P0 - Confirmée] Backdoor globale de Rate Limiting via `x-test-suite: true` :**
   - *Fichier :* `server.js:128`
   - *Preuve :* `if (req.headers['x-test-suite'] === 'true') return next();`
   - *Impact :* N'importe quel client en production peut injecter cet en-tête pour désactiver intégralement les limites de requêtes (brute-force sur OTP, formulaires de connexion, avis).
   - *Correction :* Restreindre cette condition à `process.env.NODE_ENV !== 'production'`.

2. **[AG1-02 / P0 - Confirmée] Abus de `purpose` dans `/resend-otp` + absence de limite d'essais sur `/verify-magic-token` (Account Takeover) :**
   - *Fichier :* `server.js:1798-1830`, `server.js:2248-2260`
   - *Preuve :* `/resend-otp` accepte un `purpose` arbitraire non restreint. Un attaquant peut générer un code numérique 6 chiffres avec `purpose: 'magic_login'` sur l'email d'une victime, puis le brute-forcer sur `/verify-magic-token` qui ne possède aucun rate limit ni compteur d'essais `attempts`.
   - *Impact :* Prise de contrôle de compte (ATO) à distance.
   - *Correction :* Liste blanche stricte sur `purpose` (`register`, `suspicious_login`, `reset_password`). Plafonner les tentatives à 5 sur `magic_login` et ajouter un rate-limit.

3. **[AG1-03 / P0 - Confirmée] Contournement d'authentification par mot de passe via `suspicious_login` :**
   - *Fichier :* `server.js:1738-1750`
   - *Preuve :* `/verify-otp` branche `suspicious_login` ne vérifie pas si le mot de passe a été préalablement validé ni si le compte est actif (`status === 'active'`).
   - *Correction :* Lier le challenge `suspicious_login` à l'IP / `deviceHash` d'origine et vérifier `is_verified` et `status = 'active'`.

4. **[AG1-04 / P1 - Confirmée] Race Conditions non atomiques sur `customer_otps` :**
   - *Fichier :* `server.js:1655-1670`
   - *Preuve :* La vérification et l'incrémentation de `attempts` ne sont pas atomiques (SELECT puis UPDATE), permettant un contournement de la limite de 5 essais par requêtes concurrentes.
   - *Correction :* Utiliser une transaction avec verrou ou `UPDATE customer_otps SET attempts = attempts + 1 ... RETURNING attempts`.

5. **[AG1-07 / P1 - Confirmée] Déni de Service CPU via hachage synchrone `crypto.scryptSync` :**
   - *Fichier :* `server.js:223`, `server.js:232`
   - *Preuve :* `crypto.scryptSync(String(password), salt, 64)` bloque la boucle d'événements Node.js pendant ~50-100ms par tentative. Des requêtes concurrentes sur `/login` provoquent un DoS applicatif complet.
   - *Correction :* Migrer vers l'implémentation asynchrone `crypto.scrypt()` avec `promisify`.

---

## 2. AGENT 02 — BACKEND & API SECURITY

### Synthèse du Périmètre
Analyse approfondie de l'intégralité des routes publiques, client et administration dans `server.js`.

### Vulnérabilités Identifiées
1. **[AG2-01 / P0 - Confirmée] Contournement du rate-limiting via en-tête `X-Test-Suite` :**
   - Même cause racine qu'AG1-01.

2. **[AG2-02 / P0 - Confirmée] Account Takeover via `POST /api/client/resend-otp` + `/api/client/verify-magic-token` :**
   - Même cause racine qu'AG1-02.

3. **[AG2-03 / P0 - Confirmée] Risque d'exécution de commandes système via `restoreFromSql` :**
   - *Fichier :* `server.js:2715-2735`
   - *Preuve :* Le restore SQL exécute `psql` avec l'entrée brute du fichier sans le flag `-X` (`--no-psqlrc`), permettant à un administrateur malveillant ou un dump compromis d'exécuter des méta-commandes `psql` (`\!`).
   - *Correction :* Ajouter `-X` / `--no-psqlrc` à l'appel `psql`.

4. **[AG2-04 / P1 - Confirmée] Fuite de confidentialité inter-clients (IDOR) via `POST /api/suivi` :**
   - *Fichier :* `server.js:1400-1415`
   - *Preuve :* La recherche par `client_code` filtre sur `WHERE o.customer_phone = $1 OR o.customer_name = $2`. Si deux clients portent le même prénom/nom (ex: "Alexandre"), l'un peut voir et ouvrir les accès de l'autre !
   - *Correction :* Supprimer le filtre permissif sur `customer_name` et restreindre la recherche aux correspondances exactes de téléphone ou d'identifiant client.

5. **[AG2-05 / P1 - Confirmée] Exposition d'identifiants de comptes pour les commandes expirées ou annulées :**
   - *Fichier :* `server.js:1220-1275` (`/api/acces/:token`) et `server.js:1920-1940` (`/api/client/me`)
   - *Preuve :* Si une commande est `cancelled` ou échue, les identifiants stock (`login`, `password`) continuent d'être renvoyés dans le JSON de réponse.
   - *Correction :* Masquer les identifiants (`login = 'Masqué'`, `password = ''`) si `ord.status !== 'confirmed'` ou si `isExpired === true`.

---

## 3. AGENT 03 — CRYPTOGRAPHY & SECRETS

### Synthèse du Périmètre
Gestion des secrets, cryptographie, stockage des mots de passe des services tiers, génération d'aléas, persistance dans Git et PostgreSQL.

### Vulnérabilités Identifiées
1. **[AG3-01 / P0 - Confirmée] Persistance de `SMTP_PASS` dans l'historique Git public :**
   - Le mot de passe d'application Google `[REDACTED_SMTP_PASS]` a été commité dans le commit `36671b0`. Même si retiré des fichiers de travail, il reste extractible via `git log`.
   - *Action requise :* Révocation impérative sur le compte Google officiel.

2. **[AG3-03 / P0 - Confirmée] Mots de passe des abonnements clients stockés en clair dans PostgreSQL :**
   - *Fichier :* `server.js:3590`, `server.js:4025`, `db/init.sql:152` (table `accounts`, colonnes `login`, `password`).
   - *Preuve :* Les identifiants et mots de passe des comptes streaming/VPN vendus sont stockés en clair dans la table `accounts`.
   - *Correction :* Mettre en place un chiffrement symétrique réversible au repos avec **AES-256-GCM** via une clé d'environnement `ENCRYPTION_KEY`, rétrocompatible avec les données existantes (`enc:iv:authTag:ciphertext`).

3. **[AG3-04 / P1 - Confirmée] Stockage en clair du secret TOTP administrateur :**
   - *Fichier :* `server.js:2460`, `server.js:2475` (table `settings`, clé `admin_totp_secret`).
   - *Preuve :* La clé secrète Base32 TOTP est stockée en clair dans la table `settings`.
   - *Correction :* Chiffrer le secret TOTP en BDD avec la clé AES-256-GCM.

4. **[AG3-07 / P1 - Confirmée] Génération de jetons pseudo-aléatoires faibles via `md5(random())` en SQL :**
   - *Fichier :* `db/init.sql:192, 198, 287` et `server.js:5603`.
   - *Preuve :* Génération de `tracking_code`, `client_code` et `referral_code` avec `md5(random()::text)`, prédictible et non cryptographique.
   - *Correction :* Utiliser exclusivement `crypto.randomBytes()`.

---

## 5. AGENT 05 — INFRASTRUCTURE & DEVOPS SECURITY

### Synthèse du Périmètre
Audit de l'infrastructure Docker (`Dockerfile`, `docker-compose.yml`), PostgreSQL, Traefik et durcissement système.

### Vulnérabilités Identifiées
1. **[AG5-01 / P0 - Confirmée] Secret SMTP présent dans `README.md` et historique Git :**
   - *Fichier :* `README.md:355`
   - *Preuve :* L'ancien mot de passe d'application Google `[REDACTED_SMTP_PASS]` figure dans le tableau de documentation.
   - *Correction :* Remplacer par un placeholder factice.

2. **[AG5-02 / P0 - Confirmée] Exécution de code OS via `psql` sans `-X` dans `restoreFromSql` :**
   - *Fichier :* `server.js:2715-2735`
   - *Preuve :* L'appel `spawn('psql', [DATABASE_URL])` n'empêche pas l'exécution de méta-commandes shell (`\!`).
   - *Correction :* Ajouter `['-X', '--single-transaction', '--set', 'ON_ERROR_STOP=1']`.

3. **[AG5-04 / P1 - Confirmée] Réseau Docker interne non isolé :**
   - *Fichier :* `docker-compose.yml:51`
   - *Preuve :* Le réseau `internal:` n'a pas la directive `internal: true`.
   - *Correction :* Déclarer `internal: { internal: true }` pour interdire tout accès direct vers l'extérieur pour PostgreSQL.

4. **[AG5-05 / P1 - Confirmée] Absence de limites de ressources (CPU, mémoire) sur les conteneurs :**
   - *Fichier :* `docker-compose.yml`
   - *Preuve :* Aucun `deploy.resources.limits` pour `app` et `db`. Risque de DoS hôte en cas d'attaque ou fuite mémoire.
   - *Correction :* Configurer des limites adaptées (ex: 1G RAM / 1 CPU pour app).

---

## 6. AGENT 06 — BUSINESS LOGIC SECURITY

### Synthèse du Périmètre
Logique commerciale : création des commandes, remises par lots, application et consommation des codes promo, système de parrainage, attribution et locks du stock.

### Vulnérabilités Identifiées
1. **[AG6-02 / P1 - Confirmée] Double attribution d'un même compte en stock par condition de course (Race Condition) :**
   - *Fichier :* `server.js:3705-3730`
   - *Preuve :* L'assignation automatique de stock exécute `SELECT ... WHERE offer_id = $1 AND status = 'available' LIMIT 1` sans verrou transactionnel `FOR UPDATE SKIP LOCKED`. Deux commandes assignées au même instant se voient attribuer le même compte tiers !
   - *Correction :* Envelopper l'attribution dans une transaction avec `FOR UPDATE SKIP LOCKED`.

2. **[AG6-04 / P1 - Confirmée] Consommation abusive des codes promo sur commandes non payées/annulées :**
   - *Fichier :* `server.js:1165-1175`
   - *Preuve :* Le compteur `uses` du code promo est incrémenté dès la création de la commande (`status = 'new'`). Un attaquant peut épuiser les usages d'un code promo limité avec des commandes non finalisées.
   - *Correction :* N'incrémenter `uses` que lors du passage en `confirmed`, ou décrémenter lors de l'annulation.

3. **[AG6-01 / P1 - Confirmée] Contournement de l'anti-auto-parrainage :**
   - *Fichier :* `server.js:1150-1165`
   - *Preuve :* Un client peut saisir son propre code parrain sous un email secondaire sans restriction d'adresse IP ou d'empreinte appareil.
   - *Correction :* Refuser l'application du code de parrainage si le compte ou l'empreinte correspond au créateur du code.

---

## 7. AGENT 07 — SUPPLY CHAIN SECURITY

### Synthèse du Périmètre
Dépendances directes et transitives, fichiers `package.json` et `package-lock.json`, intégrité des paquets et images de base Docker.

### Vulnérabilités Identifiées
1. **[AG7-01 / P1 - Confirmée] Absence de Subresource Integrity (SRI) sur les CDN externes :**
   - *Fichier :* `admin/index.html:4274` (`qrcodejs`), HTML templates (Google Fonts).
   - *Preuve :* Scripts chargés sans hash `integrity`.
   - *Correction :* Pinner le hash SRI `sha384-...` et `crossorigin="anonymous"`.

2. **[AG7-02 / P2 - Confirmée] Absence de `.dockerignore` :**
   - *Fichier :* Racine du projet
   - *Preuve :* Le contexte Docker `COPY .` embarque `.git`, `backups/`, `.env` si présents.
   - *Correction :* Créer un fichier `.dockerignore` strict excluant `.git`, `.env*`, `backups/`, `node_modules/`, `SECURITY_*.md`.

---

## 8. AGENT 08 — DATA PROTECTION & BACKUP SECURITY

### Synthèse du Périmètre
Protection des données personnelles, processus d'export/import de sauvegardes, journalisation d'audit, fuite de secrets dans les notifications.

### Vulnérabilités Identifiées
1. **[AG8-02 / P0 - Confirmée] Exposition en clair des codes OTP à 6 chiffres dans la table `email_logs` :**
   - *Fichier :* `server.js:332, 356, 385`
   - *Preuve :* `subject = \`🔐 Code de confirmation NeonPass : ${code}\`` est inséré en clair dans `email_logs (recipient, subject, status)`. Tout dump ou lecture BDD expose les OTP actifs !
   - *Correction :* Masquer le code dans `subject` avant insertion dans `email_logs` (`🔐 Code de confirmation NeonPass : ******`).

2. **[AG8-03 / P0 - Confirmée] DoS mémoire sur l'audit de sauvegarde dans `/backup/restore` :**
   - *Fichier :* `server.js:2880-2895`
   - *Preuve :* La fonction d'audit tente d'auditer des détails du body volumineux sur un upload de 100 Mo.
   - *Correction :* Ne journaliser strictement que les métadonnées (`sizeBytes`, `filename`) sans toucher au buffer.

3. **[AG8-04 / P1 - Confirmée] Fichier temporaire `/tmp/neonpass_pre_restore_backup.sql` non nettoyé :**
   - *Fichier :* `server.js:2850-2865`
   - *Preuve :* Le dump de pré-restauration dans `/tmp` reste indéfiniment sur le disque.
   - *Correction :* Supprimer le fichier temporaire dans un bloc `finally` ou après confirmation de la restauration.

