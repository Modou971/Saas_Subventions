# Architecture — SaaS Subventions (local)

## Vue d’ensemble
- **HTTP(S)** : Apache (Laragon) sert `public/`
- **Application** : PHP 8.3.x (procedural/mini-MVC selon évolution)
- **API** : endpoints sous `api/`
- **Données** : MySQL 8.4.x (`saas_dev`, `saas_r7`, `saas_prod`)
- **Mail** : Mailpit (port 1025) pour tests mails locaux

## Vhosts Laragon
- `saas-dev.test`   → `C:\laragon\www\saas-dev`
- `saas-r7.test`    → `C:\laragon\www\saas-r7`
- `saas-prod.test`  → `C:\laragon\www\saas-prod`
> Gestion `hosts` via bouton **h**. SSL local activable (auto-signé).

## Répertoires
- `public/` : point d’entrée web (index, front controllers)
- `api/`    : points d’API (JSON), prévoir authent (token/session)
- `db/`     : `baseline.sql`, scripts, migrations (outil recommandé : **Phinx**)
- `docs/`   : décisions d’architecture, recette, schémas

## Données & schémas
- Conventions MySQL : `utf8mb4`, collation `utf8mb4_general_ci` (ou 0900_ai_ci)
- Noms simples sans tirets : `saas_dev`, `saas_r7`, `saas_prod`

## Intégrations (évolutif)
- Export PDF/CSV (future lib)
- Webhooks (contrôles, dépôts de pièces, etc.) — en HTTPS local si possible
- Journalisation : logs applicatifs (rotation, anonymisation si données perso)

## Déploiement local par branches
- DEV → `develop`
- R7 → `release/v1.4`
- PROD → `main` (tagué)
