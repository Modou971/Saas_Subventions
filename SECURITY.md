# Security Baseline — SaaS Subventions (local)

## Principes
- **.env local, non versionné** ; `.env.example` comme modèle
- **Moindre privilège** sur MySQL (comptes dédiés par environnement si nécessaire)
- **Données perso** : anonymiser les jeux d’essai ; respecter RGPD/CNIL

## App PHP
- Sessions : cookies `HttpOnly`, `SameSite=Lax` (ou `Strict`), `Secure` si HTTPS local
- Auth : mots de passe via `password_hash()` (bcrypt/argon2id), jamais en clair
- CSRF : token par formulaire/POST
- XSS : échapper l’output (`htmlspecialchars`) + en-têtes (`X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`)
- SQLi : **requêtes préparées** (PDO/MySQLi), jamais de concaténation brute
- Uploads : contrôler type/taille, stocker hors `public/` si possible
- Logs : pas de secrets, rotation, purge

## Dépendances
- Gérer via **Composer** (verrouillage versions)
- Vérifier régulièrement (audit `composer audit` si dispo)

## Environnements
- **DEV/R7/PROD (local)** isolés : 3 bases (`saas_dev`, `saas_r7`, `saas_prod`)
- Variables d’env distinctes (URL, DB)

## Sauvegardes (local)
- Export SQL régulier (HeidiSQL / mysqldump) ; ne pas pousser les dumps en public
- Documenter la procédure dans `docs/DECISIONS.md`

## Conformité (rappels)
- **RGPD/CNIL** : minimisation, base légale, information, droits (accès/rectification/suppression), journal de consentement si collecte réelle.
