# Journal des Modifications de Sécurité — NeonPass (Changelog)

Ce document répertorie chronologiquement l'ensemble des interventions de sécurité et de durcissement menées sur NeonPass.

---

## [v2.5.1-sec] — 2026-11-26 (Branche `security/hardening`)

### 🛡️ Sécurité & Durcissement (AppSec)
- **[SEC-01 - P0] Secrets Management :** Retrait complet du mot de passe d'application Gmail hardcodé (`[REDACTED_SMTP_PASS]`) dans `server.js`, `docker-compose.yml` et `.env.exemple`.
- **[SEC-02 - P0] SQL Injection :** Sécurisation de l'importation de sauvegarde JSON (`restoreFromJson`) par filtrage strict des colonnes sur liste blanche (`ALLOWED_RESTORE_COLUMNS`) et validation syntaxique (`^[a-z_][a-z0-9_]*$`).
- **[SEC-03 - P1] Broken Object Authorization (IDOR) :** Suppression de la liaison automatique des commandes non associées sur simple concordance de numéro de téléphone non vérifié à l'inscription.
- **[SEC-04 - P1] Anti-Spoofing IP :** Refactorisation de `getClientIp()` pour s'appuyer sur `req.ip` derrière le reverse proxy Traefik (`trust proxy: 1`), empêchant le contournement du rate limiting via `X-Forwarded-For` forgé.
- **[SEC-05 - P1] En-têtes HTTP de Sécurité :** Implémentation de `Content-Security-Policy` stricte, `Strict-Transport-Security` (HSTS max-age 1 an), `Permissions-Policy`, `X-Content-Type-Options: nosniff` et `X-Frame-Options: DENY`.
- **[SEC-06 - P2] Timing Attacks :** Remplacement de l'égalité stricte `===` sur les hashs OTP par une comparaison en temps constant `safeEqual()` via `crypto.timingSafeEqual`.
- **[SEC-07 - P2] Application DoS :** Ajout d'un ramasse-miettes avec TTL et limitation de taille maximale (10 000 entrées) sur `suiviRateLimits` pour éliminer le risque d'épuisement mémoire (OOM).
- **[SEC-08 - P2] Protection des Fichiers Temporaires :** Création des dumps temporaires de pré-restauration avec permissions restrictives `0600` dans `/tmp`.
- **[SEC-09 - P3] Contrôle des Identifiants par Défaut :** Interdiction explicite au démarrage en production de l'utilisation des mots de passe admin par défaut.
- **[SEC-10 - P3] Header Injection :** Assainissement des noms de fichiers de sauvegarde transmis par le client.

### 🧪 Tests & Assurance Qualité
- **Test 11 :** Intégration d'une suite automatisée de 4 tests de sécurité dans `tests/suite.js` (validation des en-têtes CSP/HSTS, tentative d'injection SQL sur restore JSON, test d'usurpation de commande par téléphone non vérifié).
- **Résultat :** 11 tests réussis sur 11 (0 échec).
