# SaaS Subventions — Plateforme locale (Laragon)

## Objet
Environnement **Windows natif** (Laragon) pour développer et tester la plateforme SaaS Subventions, avec **gestion des versions** (DEV / R7 / PROD), **GitHub**, et base **MySQL**.

## Prérequis
- Windows 10/11, **Laragon** (Apache, PHP 8.3.x), **MySQL 8.4.x**
- GitHub Desktop (ou Git CLI)
- Éditeur : VS Code (recommandé)

## Démarrage (en local DEV)
1. URL : `http://saas-dev.test` (Laragon → bouton **h** si nécessaire)
2. Base : créer `saas_dev` (HeidiSQL) et dupliquer ce `.env` à partir de `.env.example`
3. (Option) Activer SSL local : Laragon → Apache → SSL → Enabled → `https://saas-dev.test`

## Environnements
- **DEV** : `C:\laragon\www\saas-dev` → branche `develop` → DB `saas_dev`
- **R7 (Recette)** : `C:\laragon\www\saas-r7` → branche `release/v1.4` → DB `saas_r7`
- **PROD (local)** : `C:\laragon\www\saas-prod` → branche `main` → DB `saas_prod`

## Branching & Releases
- `main` = référence PROD
- `develop` = intégration DEV
- `release/x.y` = stabilisation (R7) avant mise en PROD
- Taggage : `v1.4.0`, `v1.4.1`, … (voir **CHANGELOG.md**)

## Structure
public/ # docroot (entrées web)
api/ # endpoints API
db/ # baseline.sql, migrations, jeux d'essai
docs/ # recette, décisions, captures

## Qualité (CI)
Workflow GitHub Actions `php.yml` : installe les dépendances Composer (si présente), lance PHPCS/PHPStan/PHPUnit **si** disponibles.

## Données & sécurité
- Jamais de secrets en dépôt (`.env` local non versionné)
- Jeux d’essai en `db/seed/` (à anonymiser)
- Voir **SECURITY.md**
