# Rapport des Tests de Sécurité & Non-Régression — NeonPass

**Date :** 2026-11-26  
**Environnement :** Docker Compose isolé (`neonpass-app` + `neonpass-db`)  
**Testeur Responsable :** AGENT 10 — QA & AUTOMATED TESTING  

---

## 1. État Initial des Tests

Suite de tests existante : `tests/suite.js` (10 tests initiaux) :
1. Catalogue public (`/api/offers`) - Structure et tarification
2. Codes promo (`/api/promo/check`) - Rejet des faux codes & format
3. Compte Client - Création, referral_code, sessions
4. Tunnel Commande - Liaison automatique au code parrain
5. Parrainage - Déblocage bon -50% après 5 commandes
6. CRM Admin - Assignation historique des commandes
7. Sauvegarde & Restauration - Volumes réels & Export JSON v2
8. Internationalisation i18n - FR, EN, HE & RTL
9. Rendu Catalogue Client - Exécution app.js & multilingue
10. Stock & Attribution - Attribution automatique vs spécifique

**Résultat initial :** 10 réussis, 0 échoué.

---

## 2. Tests de Sécurité Automatisés Ajoutés (Test 11)

### Sous-test 11.A : En-têtes HTTP de Sécurité
- `X-Content-Type-Options: nosniff` : ✅ Confirmé
- `X-Frame-Options: DENY` : ✅ Confirmé
- `Referrer-Policy: strict-origin-when-cross-origin` : ✅ Confirmé
- `Strict-Transport-Security: max-age=31536000; includeSubDomains` : ✅ Confirmé
- `Content-Security-Policy` : ✅ Confirmé (`default-src 'self'`)
- `Permissions-Policy: camera=(), microphone=(), geolocation=()` : ✅ Confirmé

### Sous-test 11.B : Anti-IDOR & Détournement de Commandes
- Scénario : Création d'une commande sans compte avec le numéro de téléphone victime `0699001122`.
- Attaque : Inscription d'un attaquant avec un email distinct et le numéro de téléphone victime.
- Validation OTP par l'attaquant.
- Assertion : La commande victime ne doit PAS être rattachée à l'attaquant (`customer_account_id` reste `NULL`).
- **Résultat :** ✅ Confirmé (Tentative de détournement bloquée).

### Sous-test 11.C : Anti-SQL Injection sur l'Importation de Sauvegarde JSON
- Scénario : Envoi d'un payload JSON à `/api/admin/backup/restore` contenant une clé malveillante :
  `"malicious_col'); DROP TABLE dummy; --": "inject"`.
- Assertion : La table n'est pas altérée, la colonne malveillante est ignorée par la liste blanche, et les données légitimes sont insérées correctement.
- **Résultat :** ✅ Confirmé (Aucune exécution SQL non autorisée).

---

## 3. Synthèse d'Exécution

```
================================================================================
TOTAL TESTS : 11
RÉUSSIS     : 11
ÉCHOUÉS     : 0
RÉGRESSIONS : 0
================================================================================
```
