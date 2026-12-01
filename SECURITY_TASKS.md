# Matrice des Tâches de Sécurité — NeonPass

**Dernière mise à jour :** 2026-11-26  
**Branche Git :** `security/hardening`  
**Orchestrateur :** Lead AppSec Orchestrator  

---

## Statuts Autorisés
- `À analyser`
- `Confirmée`
- `Planifiée`
- `En cours`
- `Bloquée`
- `Corrigée`
- `En validation`
- `Validée`
- `Non confirmée`
- `Reportée avec justification`

---

## Registre des Tâches d'Audit et de Sécurisation

| ID Tâche | Agent | Priorité | Description | Fichiers Concernés | Statut | Dépendances | Résultat Validation |
|---|---|---|---|---|---|---|---|
| **TASK-SEC-01** | AGENT 03 | **P0** | Élimination mot de passe SMTP en clair | `server.js`, `docker-compose.yml`, `.env.exemple` | **Validée** | Aucune | Mot de passe d'app retiré du code, validé par test suite |
| **TASK-SEC-02** | AGENT 02 | **P0** | Injection SQL import JSON backup | `server.js` | **Validée** | Aucune | Whitelist colonnes + regex, testée avec injection |
| **TASK-SEC-03** | AGENT 01 | **P1** | IDOR / Détournement commandes par téléphone | `server.js` | **Validée** | Aucune | Liaison restreinte à l'email vérifié, testée en suite |
| **TASK-SEC-04** | AGENT 02 | **P1** | Usurpation IP via X-Forwarded-For | `server.js` | **Validée** | Aucune | Express `req.ip` de proxy de confiance Traefik |
| **TASK-SEC-05** | AGENT 04 | **P1** | En-têtes HTTP de sécurité (CSP, HSTS, etc.) | `server.js` | **Validée** | Aucune | Headers testés et validés par `npm test` |
| **TASK-SEC-06** | AGENT 01 | **P2** | Timing attack sur validation OTP | `server.js` | **Validée** | Aucune | `safeEqual` (crypto.timingSafeEqual) |
| **TASK-SEC-07** | AGENT 02 | **P2** | DoS fuite mémoire sur suiviRateLimits | `server.js` | **Validée** | Aucune | Sweep périodique TTL 5min + max size |
| **TASK-SEC-08** | AGENT 08 | **P2** | Permissions dump temporaire /tmp | `server.js` | **Validée** | Aucune | Mode 0600 appliqué |
| **TASK-SEC-09** | AGENT 05 | **P3** | Mot de passe admin par défaut en prod | `server.js` | **Validée** | Aucune | Blocage au démarrage si DEFAULT_PASS en prod |
| **TASK-SEC-10** | AGENT 08 | **P3** | Header injection filename backup | `server.js` | **Validée** | Aucune | Assainissement regex alphanumeric |
