# Healthcare Database — Pipeline ETL Conteneurisé & Sécurisation RBAC sous MongoDB

Ce dépôt implémente un pipeline d'ingestion et de migration de données (ETL) entièrement automatisé : nettoyage, typage, dédoublonnage et chargement d'un référentiel de dossiers médicaux plats (CSV) vers une base **MongoDB** sécurisée par contrôle d'accès (RBAC).

L'architecture est 100 % conteneurisée sous **Docker Compose** : aucune installation locale de Python ni intervention manuelle n'est requise entre le démarrage et l'exécution des tests unitaires.

---

## 1. Guide de Validation Rapide

### 1. Prérequis
- **Docker** et **Docker Compose** actifs sur la machine hôte.

### 2. Configuration des secrets (`.env`)
Les identifiants ne sont jamais stockés en clair dans le code versionné. Créez votre fichier `.env` local à partir du gabarit fourni :

```bash
cp .env.example .env
```

Renseignez ensuite vos deux mots de passe dans `.env` :
- `MONGO_INITDB_ROOT_PASSWORD` : mot de passe du compte d'administration Root MongoDB (utilisé uniquement à l'initialisation).
- `MONGO_PASS` : mot de passe du rôle applicatif restreint (`admin_engineer`).

*(Les paramètres réseau `MONGO_INITDB_ROOT_USERNAME`, `MONGO_USER`, `MONGO_HOST` et `MONGO_PORT` sont déjà préconfigurés dans `.env.example` pour le réseau interne Docker.)*

### 3. Lancement de la chaîne automatisée

```bash
docker compose up --build
```

---

## 2. Déroulement Séquentiel en 4 Portes (Fail-Fast)

Au démarrage, `init-mongo.js` provisionne le rôle applicatif au moindre privilège (`admin_engineer`), puis le conteneur Python exécute séquentiellement quatre étapes où chacune dépend du succès de la précédente :

```text
[1. Migration & Dédoublonnage] -> [2. Indexation Métier] -> [3. Audit Volumétrique] -> [4. Tests Unitaires]
```

1. **Migration (`scripts/migrate.py`) :** Extraction du CSV source, normalisation de la casse et des types numériques/dates, élimination des doublons et insertion contrôlée de **54 966 documents médicaux uniques**.
2. **Indexation (`scripts/create_indexes.py`) :** Création automatique des index B-tree sur les clés de recherche fréquentes (nom du patient, établissement hospitalier, date d'admission).
3. **Audit d'intégrité (`scripts/verify_migration.py`) :** Vérification immédiate du compte exact en base (`54 966` documents) et journalisation d'un document témoin typé.
4. **Tests unitaires (`test_migration.py`) :** Exécution automatique de la suite de tests (`pytest` / `unittest`) validant l'absence de doublons, le typage des montants et les permissions avant arrêt propre du conteneur (`exit code 0`).

---

## 3. Inspection Visuelle (MongoDB Compass) & Nettoyage

Le service MongoDB reste accessible après la fin du job ETL pour inspection avec le compte applicatif restreint :

```text
mongodb://admin_engineer:<VOTRE_MONGO_PASS>@localhost:27017/healthcare_db?authSource=healthcare_db
```

Pour arrêter les conteneurs et libérer les ressources (ajouter `-v` pour réinitialiser le volume de données) :

```bash
docker compose down
```
