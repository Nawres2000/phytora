# PHYTORA : guide de démo pour la validation MLOps

Ce guide sert à lancer tout le projet sur un PC Windows propre et à ouvrir les 6 onglets à montrer au jury.

**À commencer au moins 1 h 30 avant la validation** : le premier build Docker prend de 15 à 30 minutes.

---

## 0. Prérequis (5 min)

| Élément | Vérification |
|---|---|
| Docker Desktop (WSL2) lancé, icône **verte** | `docker version` |
| Git | `git --version` |
| Python 3.11 ou plus (facultatif, pour DVC) | `python --version` |
| **15 Go libres** sur le disque de Docker (C:) | `dir C:\` (dernière ligne : octets libres) |
| 8 Go de RAM minimum, autres applications lourdes fermées | Gestionnaire des tâches |

> Si Docker a peu d'espace disque ou de mémoire, son moteur plante avec l'erreur `500 Internal Server Error`. Voir la section Dépannage.

---

## 1. Récupérer le projet (2 min)

```bash
git clone https://github.com/Nawres2000/phytora.git
```
```bash
cd phytora
```

## 2. Récupérer le modèle (dossier `models\legacy`, 17 Mo)

Les poids du modèle sont versionnés avec **DVC**, pas avec Git. Deux options :

**Option A (la plus simple)** : Nawres envoie le dossier `C:\Users\asus\phytora\models\legacy` en zip par WhatsApp ou Drive. Dézippe-le pour obtenir `phytora\models\legacy\`.

**Option B (DVC + DagsHub)** : avec un token DagsHub reçu **en privé**, ne jamais l'écrire dans un fichier commité :
```bash
python -m venv .venv
```
```bash
.venv\Scripts\activate
```
```bash
pip install "dvc[s3]"
```
```bash
dvc remote modify origin --local access_key_id TOKEN_DAGSHUB
```
```bash
dvc remote modify origin --local secret_access_key TOKEN_DAGSHUB
```
```bash
dvc pull models/legacy.dvc
```

**Vérification** : la commande doit lister `model.onnx`, `model.int8.onnx`, `classes.json` et `metadata.json`.
```bash
dir models\legacy
```

## 3. Fichier `.env` (3 min)

```bash
copy .env.example .env
```
```bash
notepad .env
```

Modifie ces lignes, puis enregistre avec **Ctrl+S** :

| Variable | Valeur |
|---|---|
| `JWT_SECRET` | au moins **32 caractères** aléatoires (voir la commande ci-dessous) |
| `GROQ_API_KEY` | ta propre clé gratuite sur console.groq.com (API Keys), ou celle de Nawres reçue **en privé** |
| `GROQ_MODEL` | `openai/gpt-oss-120b` (déjà rempli) |
| `ADMIN_EMAILS` | ton e-mail (donne les droits admin dans l'application) |
| `ADMIN_TOKEN` | n'importe quelle chaîne aléatoire |

Pour générer un `JWT_SECRET` :
```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

> Ne colle jamais une clé dans un chat ou un commit. Le fichier `.env` est ignoré par Git.

## 4. Lancer les 9 services (15 à 30 min la première fois)

```bash
docker compose up -d --build
```
```bash
docker compose ps
```

Les 9 services doivent être **Up** : `mongo`, `mlflow`, `backend`, `gateway`, `frontend`, `prefect-server`, `trainer`, `prometheus` et `grafana`. Il faut aussi que `backend` et `gateway` soient **healthy**.

## 5. Les 6 onglets à ouvrir (dans cet ordre)

| # | Onglet | URL | Identifiants |
|---|---|---|---|
| 1 | GitHub Actions | https://github.com/Nawres2000/phytora/actions | – |
| 2 | MLflow | http://localhost:5001 | – |
| 3 | Prefect | http://localhost:4200 | – |
| 4 | Application | http://localhost:3000 | ton compte (voir 5.1) |
| 5 | Grafana | http://localhost:3001 | `admin` / `admin` (puis **Skip**) |
| 6 | Prometheus (alertes) | http://localhost:9090/alerts | – |

### 5.1 Créer un compte dans l'application

1. Sur http://localhost:3000, ouvre **S'inscrire** et crée le compte avec l'e-mail mis dans `ADMIN_EMAILS`.
2. Aucun serveur SMTP n'est configuré, donc le **lien de confirmation s'affiche dans les logs** :
   ```bash
   docker compose logs gateway | findstr "localhost:3000"
   ```
3. Copie le lien `http://localhost:3000/...` dans le navigateur, puis connecte-toi.

---

## 6. Préparer les démos MLflow et Prefect (20 à 30 min)

### 6.1 Petit échantillon de données (600 images, 15 classes)

Le dataset complet (environ 54 000 images) n'est pas nécessaire. On extrait 40 images par classe depuis l'historique Git. Crée le script :
```bash
notepad sample.ps1
```
Colle ce contenu, puis enregistre avec **Ctrl+S** :
```powershell
$dst = "data\raw\plantvillage\color"
$files = git ls-tree -r --name-only b0b28d3 PlantVillage | Where-Object { ($_ -split "/").Count -eq 3 }
$files | Group-Object { ($_ -split "/")[1] } | ForEach-Object {
  $cls = $_.Name
  New-Item -ItemType Directory -Force -Path "$dst\$cls" | Out-Null
  $_.Group | Select-Object -First 40 | ForEach-Object {
    $name = ($_ -split "/")[2]
    cmd /c "git show `"b0b28d3:$_`" > `"$dst\$cls\$name`""
  }
  Write-Host "$cls : 40 images"
}
```
Lance-le (de 1 à 3 minutes) :
```bash
powershell -ExecutionPolicy Bypass -File sample.ps1
```
Tu dois voir 15 lignes `... : 40 images`.

### 6.2 Réduire la mémoire de l'entraînement

```bash
notepad params.yaml
```
Dans la section `train:`, mets `batch_size: 16` et `num_workers: 0`, puis enregistre.

> Ces modifications de `params.yaml` sont **à ne pas commiter**. Annule-les après la validation avec `git checkout params.yaml`.

### 6.3 Remplir MLflow : 2 runs et 2 versions dans le Registry

Lance **une commande à la fois** et attends la fin de chacune.

1. Préparer les données. Résultat attendu : `train 420 | val 90 | test 90 | classes 15 | no leak`.
   ```bash
   docker compose exec -T trainer python -m src.data.prepare
   ```
2. Entraîner le modèle 1, un CNN baseline (quelques minutes) :
   ```bash
   docker compose exec -T trainer python -m src.models.train --model baseline_cnn --epochs-scale 0.25
   ```
3. Évaluer le modèle 1 sur le jeu de test. Les métriques de test et la matrice de confusion s'ajoutent au même run :
   ```bash
   docker compose exec -T trainer python -m src.models.evaluate
   ```
4. Exporter le modèle 1 en ONNX et l'enregistrer dans le Registry :
   ```bash
   docker compose exec -T trainer python -m src.models.export
   ```
5. Entraîner le modèle 2, MobileNetV3 en transfer learning :
   ```bash
   docker compose exec -T trainer python -m src.models.train --model mobilenet_v3_small --epochs-scale 0.25
   ```
6. Évaluer le modèle 2 :
   ```bash
   docker compose exec -T trainer python -m src.models.evaluate
   ```
7. Exporter le modèle 2 et l'enregistrer. Il ne passe en production que s'il est meilleur que le modèle 1 :
   ```bash
   docker compose exec -T trainer python -m src.models.export
   ```

**Vérification dans MLflow** (http://localhost:5001) :
- **Experiments → phytora-plantvillage** contient 2 runs. Coche-les puis clique sur **Compare**.
- **Model registry → phytora-classifier** contient des versions avec les alias **staging** et **production**. Une version n'est promue en production que si elle est meilleure que l'actuelle.

> Si une commande s'arrête **sans aucun message**, le conteneur a manqué de mémoire. Ferme d'autres applications et relance-la.

### 6.4 Prefect

1. Va dans **Deployments** : 5 flows doivent apparaître (`training-pipeline`, `monitoring-check`, `ingest-new-data`, `experiment-grid` et `cross-validation`).
2. Fais **d'abord une vingtaine de diagnostics dans l'application** (section 7), pour que la vérification de dérive ait des données.
3. Lance `monitoring-check` → **Run** → **Custom run**, mets `auto_retrain` à **false**, puis clique sur **Submit**. Tu obtiens un run **vert** avec le statut de dérive dans les logs.

> **Ne lance pas** `training-pipeline` ni `experiment-grid` sur un PC peu puissant : ils entraînent plusieurs modèles et peuvent faire planter Docker.

---

## 7. Démo de l'application (3 min devant le jury)

1. **Détection IA** : charge une feuille malade. Montre la classe, la confiance, le top 3, la sévérité et la latence.
2. Charge ensuite une feuille **saine** pour comparer.
3. **Webcam** (facultatif) : détection en temps réel.
4. **Chatbot** : par exemple « Comment traiter le mildiou de la tomate ? » (RAG sur le catalogue des maladies).
5. **Historique** : les diagnostics sauvegardés dans MongoDB.
6. **Page Modèle** : MobileNetV3, ONNX, 98,8 % d'accuracy, 38 classes.

Fais **10 à 20 diagnostics** au total : ils alimentent Grafana et la vérification de dérive.

---

## 8. Ce qu'il faut montrer pour chacun des 8 points du mail

| Point | Onglet | Ce qu'il faut montrer | Phrase clé |
|---|---|---|---|
| 1. Architecture | Slides | Schéma : front Next.js, gateway Express + MongoDB, API FastAPI + ONNX, MLflow, Prefect, Prometheus et Grafana | « 9 services orchestrés par docker compose » |
| 2. Versioning | GitHub + terminal | `dvc.yaml` (prepare → train → evaluate → export → reference), `params.yaml`, `models/legacy.dvc`, remote DagsHub | « Git versionne le code, DVC versionne les données et les modèles sur DagsHub » |
| 3. Expériences | MLflow | Experiment `phytora-plantvillage`, puis **Compare** des 2 runs (paramètres, métriques, courbes, artefacts) | « Chaque entraînement logge ses paramètres, métriques et artefacts » |
| 4. Model Registry | MLflow → Model registry | `phytora-classifier` avec ses versions et les alias staging / production | « Une nouvelle version n'est promue en production que si elle est meilleure ; l'ancienne est archivée » |
| 5. Orchestration | Prefect | Deployments, un run et son graphe de tâches, ses logs, et le code `src/pipelines/flows.py` (retries, backoff exponentiel, timeouts, `on_failure`, `rollback`, `QualityGateError`) | « Gestion d'erreurs : retries, rollback si le quality gate échoue » |
| 6. CI | GitHub Actions | `ci-tests.yml` en vert : 43 tests pytest et 15 tests du gateway, lint | « Chaque push lance les tests » |
| 7. CD / CT | GitHub Actions | `docker-build.yml` et `cd.yml` (images GHCR taguées par SHA, staging, smoke test, prod, rollback), `ct.yml` | « Le réentraînement se déclenche sur dérive ou sur de nouvelles données » |
| 8. Monitoring | Grafana + Prometheus + Prefect | Dashboard PHYTORA (requêtes, latence p95, confiance, classes), les 9 règles d'alerte, run `monitoring-check` (dérive Evidently) | « Monitoring système avec Prometheus et Grafana, monitoring modèle avec la dérive Evidently » |

**À dire si un score de la démo est bas** : « C'est un entraînement de démonstration sur un échantillon de 600 images, sur CPU. Le modèle en production, entraîné sur le jeu complet avec un GPU Kaggle, atteint 98,8 % d'accuracy et 98,3 % de F1 macro. »

---

## 9. Dépannage

| Problème | Solution |
|---|---|
| `500 Internal Server Error ... dockerDesktopLinuxEngine` | Docker a planté (disque ou RAM). **Quit Docker Desktop**, puis `wsl --shutdown`, libère de l'espace (corbeille, `%TEMP%`), relance Docker et refais `docker compose up -d` |
| Une commande `train` s'arrête sans message | Manque de mémoire : vérifie `num_workers: 0`, ferme Chrome et les autres applications, relance |
| `gateway` en état `Exited` | `JWT_SECRET` trop court (moins de 32 caractères) dans `.env`. Corrige-le puis lance `docker compose up -d gateway` |
| Chatbot : `LLM HTTP 404` | `GROQ_MODEL=openai/gpt-oss-120b` dans `.env`, puis `docker compose up -d gateway` |
| Chatbot : `401` | Clé `GROQ_API_KEY` invalide |
| Prédiction impossible, `backend` en erreur | Le dossier `models\legacy` manque ou est incomplet (étape 2). Lance `docker compose logs backend` |
| `mongo` en état `unhealthy` | PC lent ; ce n'est pas grave si la connexion à l'application fonctionne. Sinon : `docker compose restart mongo gateway` |
| Grafana affiche « No data » | Fais quelques diagnostics, attends 30 s, puis règle la période sur **Last 15 minutes** |
| Port déjà utilisé | Ferme l'autre application qui utilise ce port (3000, 5000, 5001, 8000, 4200, 3001 ou 9090) |

**Plan B, si le PC ne tient pas la charge** : démarre seulement l'application avec `docker compose up -d --no-build frontend`. Cette commande démarre aussi gateway, backend et mongo. Pour MLflow, Prefect et Grafana, utilise les captures d'écran des slides.

## 10. Après la validation

```bash
git checkout params.yaml
```
```bash
docker compose down
```
Supprime aussi `sample.ps1`. **Ne commite pas** `data/raw/` ni le fichier `.env`.
