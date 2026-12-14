# PHYTORA : fiche de révision pour le jury MLOps

Ce document rassemble tous les détails techniques du projet et les réponses aux questions probables : DVC, MLflow, modèles, Prefect, tests, CI/CD, back-end et front-end, Docker et monitoring.

---

## 1. Le projet en une phrase

**PHYTORA** diagnostique les maladies des plantes à partir d'une **photo de feuille**. Il reconnaît **38 classes** du dataset **PlantVillage** (14 cultures, 26 maladies et les classes « saine »). Le modèle de production est un **MobileNetV3-Small** (transfer learning) exporté en **ONNX**. Il atteint **98,8 % d'accuracy** et **98,3 % de F1 macro** sur le jeu de test.

Le cycle MLOps complet est couvert :

**données versionnées (DVC) → pipeline reproductible → expériences suivies (MLflow) → Model Registry → orchestration (Prefect) → CI/CD/CT (GitHub Actions) → déploiement (Docker) → monitoring système et modèle (Prometheus, Grafana, Evidently) → réentraînement automatique.**

---

## 2. Architecture : back-end, front-end et services

### Front-end (ce que voit l'utilisateur)
- **Next.js (React)**, dans le dossier `frontend/`, sur le port **3000**.
- Pages : accueil, inscription et connexion, vérification d'e-mail, mot de passe oublié, et un **dashboard** avec les onglets `detection` (upload et webcam en temps réel), `history`, `crops` (catalogue des cultures), `guide`, `model` (fiche du modèle), `profile` et `admin`.
- Affiche la classe prédite, la confiance, le **top 3** sous forme de barres animées, la **sévérité** (pourcentage de surface malade), la **latence**, la carte **Grad-CAM** et une **bulle de chatbot**.

### Back-end : deux services
1. **API du modèle : FastAPI + ONNX Runtime**, dans `backend/`, sur le port **8000**. Elle fait l'inférence.
   - `GET /health` : état du serveur, modèle chargé, version
   - `GET /model/metadata` : classes, architecture, métriques du modèle
   - `POST /predict` : diagnostic d'une image (top-k, confiance, indicateur `uncertain`, sévérité, latence)
   - `POST /predict/batch` et `POST /predict/visualize` : plusieurs images, ou une carte Grad-CAM / Score-CAM en PNG
   - `GET /metrics` : métriques **Prometheus**
   - `GET /monitoring/drift` : résultat du dernier contrôle de dérive
   - `POST /admin/reload` : recharge le modèle après une promotion, protégé par `ADMIN_TOKEN`
   - Documentation automatique (Swagger) sur http://localhost:8000/docs
2. **Gateway : Express (Node.js) + MongoDB**, dans `gateway/`, sur le port **5000**. C'est la logique applicative.
   - **Authentification** : JWT dans un cookie httpOnly, mots de passe hachés, confirmation par e-mail, réinitialisation de mot de passe, rôles user et admin
   - **Historique** des diagnostics dans MongoDB (modèles `User`, `Scan`, `Conversation`)
   - **Proxy** vers l'API du modèle, avec traduction des résultats en français
   - **Chatbot RAG** : recherche dans un **catalogue des 38 maladies** (fiches en français), puis réponse générée par un LLM via **Groq** (`openai/gpt-oss-120b`), en **streaming**
   - **Sécurité** : `helmet`, CORS restreint, limitation du débit (rate limiting) sur l'authentification, les prédictions, la webcam et le chat, vérification du vrai type de fichier image (« sniffing » des octets)

**Pourquoi deux back-ends ?** Chacun fait ce pour quoi il est le plus adapté. Python est l'écosystème naturel du ML (ONNX, PyTorch, Grad-CAM). Node gère l'application web (utilisateurs, sessions, base de données, chatbot). L'API du modèle reste **stateless** : on peut la mettre à l'échelle et la remplacer, par exemple pour un nouveau modèle, sans toucher aux comptes utilisateurs.

### Les 9 services Docker (`docker-compose.yml`)

| Service | Image | Port | Rôle |
|---|---|---|---|
| `mongo` | mongo:7 | interne | Base de données (utilisateurs, historique, conversations) |
| `mlflow` | ghcr.io/mlflow/mlflow:v3.18.0 | 5001 | Tracking des expériences et Model Registry (SQLite et artefacts dans un volume) |
| `backend` | phytora-backend | 8000 | API FastAPI + ONNX |
| `gateway` | phytora-gateway | 5000 | Express : authentification, historique, chatbot |
| `frontend` | phytora-frontend | 3000 | Next.js |
| `prefect-server` | phytora-trainer | 4200 | Interface et API Prefect |
| `trainer` | phytora-trainer | – | Worker Prefect : exécute les flows (DVC, entraînement, dérive) |
| `prometheus` | prom/prometheus:v3.0.1 | 9090 | Collecte des métriques et 9 règles d'alerte |
| `grafana` | grafana/grafana:12.1.1 | 3001 | Dashboard « PHYTORA Monitoring » provisionné automatiquement |

**Volumes nommés** : `mongo-data`, `mlflow-data`, `prefect-data`, `prometheus-data`, `grafana-data`, et `prediction-logs`. Ce dernier est partagé entre l'API, qui écrit le journal des prédictions, et le trainer, qui le lit pour contrôler la dérive.

---

## 3. Docker en détail

- **Builds multi-stage** pour avoir des images légères et sans outils de compilation :
  - **backend** : stage `builder` (virtualenv et dépendances), puis stage `runtime` en `python:3.13-slim` qui ne copie que le venv et le code utile. L'argument `WITH_TORCH=0` donne une image environ 4 fois plus petite, sans Grad-CAM.
  - **gateway** : `deps` (`npm ci --omit=dev`), puis `runtime` en `node:22-alpine`.
  - **frontend** : 3 stages, `deps`, puis `build` (`next build`), puis `runtime` qui ne garde que le serveur **standalone**, sans node_modules ni sources.
  - **trainer** (`docker/train.Dockerfile`) : `base` (git, curl), puis `deps` (PyTorch CPU, DVC, MLflow, Prefect, Evidently), puis `runtime`. Le dépôt est **monté** dans `/app`, car DVC a besoin de l'arbre Git.
- **Utilisateurs non-root** : `app` (uid 1001) pour l'API, `node` pour le gateway et le front-end. C'est une bonne pratique de sécurité.
- **Healthchecks** sur backend, gateway, mongo, prefect-server et trainer. `depends_on` attend `service_healthy`, ce qui donne un ordre de démarrage fiable.
- **Configuration par variables d'environnement** (fichier `.env`, jamais commité) : `JWT_SECRET`, `GROQ_API_KEY`, `ADMIN_TOKEN`, `MODEL_DIR`, `ONNX_VARIANT`, `MOCK`, etc.
- Les modèles sont montés **en lecture seule** dans l'API (`./models:/app/models:ro`).
- `restart: unless-stopped` : un service qui plante redémarre automatiquement.

---

## 4. Versioning du code et des données : Git + DVC

- **Git** (GitHub `Nawres2000/phytora`) versionne le code, `params.yaml`, `dvc.yaml`, `dvc.lock` et les petits fichiers `.dvc`.
- **DVC** versionne les **données** et les **modèles**, qui sont trop lourds pour Git. Git ne contient qu'un pointeur : le hash md5 dans le fichier `.dvc` ou dans `dvc.lock`.
- **Remote DVC : DagsHub**, en S3 compatible (`s3://dvc`, endpoint `https://dagshub.com/Nawres2000/phytora.s3`). Les identifiants sont dans `.dvc/config.local`, qui n'est **jamais commité**.
- Exemple : `models/legacy.dvc` correspond à un dossier de 7 fichiers et 17,6 Mo (modèle `.pt`, `.onnx` FP32/INT8/FP16, `classes.json`, `metadata.json`, `metrics.json`).

### `dvc.yaml` : le pipeline en 5 stages

Graphe : `prepare → train → evaluate → export → reference`

| Stage | Commande | Dépendances (`deps`) | Paramètres | Sorties (`outs`) | Métriques et plots |
|---|---|---|---|---|---|
| **prepare** | `python -m src.data.prepare` | `src/data/prepare.py`, `data/raw/plantvillage` | `seed`, `data` | `data/processed` (splits CSV) | `reports/data.json` |
| **train** | `python -m src.models.train` | code (dataset, augment, architecture, losses, train) + `data/processed` | `seed`, `train` | `models/model.pt` | `reports/train.json`, plot `train_history.csv` (val_macro_f1 par époque), `learning_curves.png` |
| **evaluate** | `python -m src.models.evaluate` | `models/model.pt`, `data/processed` | – | `classification_report.json`, `per_class.csv` | `reports/metrics.json`, `confusion_matrix.png`, `top_confusions.csv` |
| **export** | `python -m src.models.export` | `model.pt`, `metrics.json`, `data/processed` | `export` | `model.onnx`, `model.int8.onnx`, `model.fp16.onnx`, `metadata.json` | `reports/export.json` (latence, taille, accord entre variantes) |
| **reference** | `python -m src.monitoring.reference` | `model.onnx`, `metadata.json`, `data/processed` | `monitoring.reference_images` | `reports/monitoring/reference.csv` | `reference.json` |

- **`deps`** : si l'une change, le stage est relancé.
- **`params`** : les clés de `params.yaml` suivies par le stage.
- **`outs`** : les fichiers mis en cache et versionnés par DVC.
- **`metrics` / `plots`** : comparables avec `dvc metrics diff` et `dvc plots`. L'option `cache: false` les laisse dans Git, car ils sont petits et lisibles.
- **`dvc.lock`** : fige les hashes exacts de chaque dépendance et de chaque sortie. C'est ce qui rend le pipeline **reproductible**.

### Commandes clés

| Commande | Effet |
|---|---|
| `dvc repro` | Rejoue uniquement les stages dont une dépendance a changé |
| `dvc dag` | Affiche le graphe du pipeline |
| `dvc exp run -S train.model=efficientnet_v2_s` | Lance une expérience en modifiant un paramètre, sans toucher au fichier |
| `dvc exp show` | Tableau comparatif des expériences |
| `dvc metrics diff` | Compare les métriques avec un autre commit |
| `dvc push` / `dvc pull` | Envoie ou récupère les données et modèles sur DagsHub |

### `params.yaml` (les hyperparamètres, tous suivis)

- **`seed`** : 42.
- **`data`** :
  - `val_size` et `test_size` à 0,15, soit un split **70 / 15 / 15** ;
  - `group_near_duplicates: true` (voir plus bas) ;
  - `quick_n` pour faire un essai rapide sur un échantillon.
- **`train`** :
  - `model` (`baseline_cnn`, `mobilenet_v3_small`, `efficientnet_v2_s` ou `convnext_tiny`), `img_size` 224, `batch_size` 32 ;
  - nombre d'époques par phase, learning rates, scheduler cosine, `loss` (`ce`, `weighted_ce` ou `focal`), `mix` (mixup ou cutmix), `randaugment`, `amp`.
- **`export`** : opset 17, INT8 et FP16, variante servie par l'API.
- **`monitoring`** : seuils de dérive.
- **`pipeline.min_test_macro_f1: 0.90`** : le **quality gate**.

### Préparation des données (`src/data/prepare.py`) : pourquoi on n'a pas de fuite
1. Suppression des **doublons exacts** grâce au hash **md5** de chaque fichier.
2. Calcul d'un **dHash**, une empreinte perceptuelle, pour regrouper les **quasi-doublons** : la même feuille photographiée plusieurs fois, ou redimensionnée.
3. **Split stratifié par groupe** : toutes les images d'un même groupe vont dans le **même** jeu (train, val ou test).
4. `assert_no_leak()` vérifie qu'aucune image n'est partagée entre train et test. La sortie affiche `no leak`.

Sans cette précaution, PlantVillage donne des scores artificiellement gonflés, parce que des photos quasi identiques se retrouvent à la fois en train et en test.

---

## 5. Les modèles (Deep Learning)

| Modèle | Type | Test accuracy | Test F1 macro |
|---|---|---|---|
| **baseline_cnn** | CNN entraîné de zéro (blocs conv, BN, ReLU, pooling) | 95,5 % | 94,2 % |
| **mobilenet_v3_small** (production) | Transfer learning depuis ImageNet | **98,8 %** | **98,3 %** |
| efficientnet_v2_s, convnext_tiny | Autres architectures disponibles dans la grille d'expériences | – | – |

### Entraînement en 2 phases pour le transfer learning
- **Phase « head »** (2 époques) : le backbone est **gelé**, seule la tête de classification apprend (learning rate 1e-3).
- **Phase « finetune »** (4 époques) : les **3 derniers blocs sont dégelés**, avec des learning rates différenciés (backbone 1e-4, tête 5e-4). Les couches BatchNorm restent figées (`freeze_bn`).
- La baseline fait une seule phase de 8 époques.

Autres réglages :
- optimiseur **AdamW** (weight decay 1e-4) et scheduler **cosine** ;
- **AMP** (précision mixte) quand un GPU est disponible.

### Le déséquilibre des classes
- **Weighted cross-entropy** : le poids de chaque classe est inversement proportionnel à sa fréquence.
- **Focal loss** (gamma = 2) en option : elle insiste sur les exemples difficiles.
- Augmentations : flips, rotations, variations de couleur, **RandAugment**, **MixUp** et **CutMix** en option.

### Métrique principale : le F1 macro
L'accuracy est trompeuse quand les classes sont déséquilibrées : un modèle peut avoir une bonne accuracy en se trompant sur les petites classes. Le **F1 macro** donne le même poids à chaque classe.

### Export ONNX (`src/models/export.py`)
- **FP32** (référence), **INT8** (quantification statique QDQ calibrée sur 128 images de train, modèle de **1,9 Mo**) et **FP16**.
- On vérifie que chaque variante prédit la même chose que le modèle FP32 (cible d'accord : 98 %).
- **Latence** : ONNX FP32 en **1,5 ms** contre PyTorch en 5,7 ms par image sur CPU. Côté API, le **p95 de `/predict`** est de **41,7 ms**, prétraitement compris.
- **Pourquoi ONNX ?** C'est un format portable : pas besoin de PyTorch en production, une image plus légère et une inférence plus rapide.

### Explicabilité et incertitude
- **Grad-CAM / Score-CAM** : une carte de chaleur montre les zones de la feuille qui ont influencé la décision.
- **Prédiction incertaine** : si la confiance est inférieure à **0,60**, ou si l'écart entre le 1er et le 2e choix est inférieur à **0,10**, l'application indique « résultat incertain » au lieu d'un faux diagnostic.
- **Sévérité** : pourcentage de surface malade, estimé par analyse de couleur (`src/utils/severity.py`).

---

## 6. MLflow : suivi des expériences et Model Registry

- Serveur : `mlflow server` avec un backend **SQLite** et un stockage d'artefacts dans un **volume Docker**. Interface sur **:5001**.
- Expérience : **`phytora-plantvillage`**.
- **Ce qui est loggé à chaque entraînement** (`src/models/train.py`) :
  - **paramètres** : tout `params.yaml` aplati, plus le nombre de paramètres du modèle, le device, la taille de train et de validation ;
  - **métriques par époque** : `train_loss`, `val_loss`, `train_acc`, `val_acc`, `train_macro_f1`, `val_macro_f1`, temps par époque, puis `best_val_macro_f1` à la fin ;
  - **tags** : `stage=train` et l'architecture ;
  - **artefacts** : `train_history.csv`, `learning_curves.png`, le **checkpoint** `.pt` et le résumé des données.
- Le stage **evaluate** logge les métriques de **test**, la matrice de confusion et le rapport par classe.

### Model Registry (`register()` dans `export.py`)
1. Le modèle ONNX est enregistré sous le nom **`phytora-classifier`**, ce qui crée une nouvelle **version**.
2. Cette version reçoit l'alias **`staging`**.
3. Elle est **promue `production`** seulement si son F1 macro de test est **meilleur** que celui de la version en production. L'ancienne version de production est alors **archivée**.
4. Avant ça, le **quality gate** de Prefect bloque tout modèle dont le F1 macro de test est inférieur à **0,90**.

**Pourquoi des alias plutôt que des stages ?** Dans MLflow 3, les *stages* (Staging, Production) sont dépréciés au profit des **alias**. On met quand même à jour l'ancien stage quand c'est supporté, pour l'affichage dans l'interface.

**Variante cloud** : le notebook `notebooks/03_kaggle_gpu_training.ipynb` entraîne sur un **GPU Kaggle** et logge dans le **MLflow hébergé par DagsHub**, avec le même code.

---

## 7. Orchestration : Prefect 3

Le service `trainer` **sert 5 deployments** (`src/pipelines/serve.py`) :

| Flow | Planification | Rôle |
|---|---|---|
| **training-pipeline** | chaque **lundi à 3 h** (`0 3 * * 1`) et à la demande | Pull des données, validation, prepare, train, evaluate, quality gate, export et Registry, reference, push DVC, rechargement de l'API |
| **monitoring-check** | **toutes les 6 h** (`0 */6 * * *`) | Contrôle de dérive Evidently ; si dérive : alerte et **réentraînement** |
| **ingest-new-data** | **toutes les 30 min** | Trie les nouvelles images de `data/incoming` (mise en quarantaine des fichiers corrompus), les versionne avec DVC, et réentraîne s'il y en a au moins 20 |
| **experiment-grid** | à la demande | Grille de 4 configurations (`dvc exp run --temp`), résultats dans `reports/experiments.md` |
| **cross-validation** | à la demande | **StratifiedGroupKFold**, groupes par dHash, runs MLflow imbriqués |

### Gestion des erreurs et reprise (`src/pipelines/flows.py`)
- **Retries avec backoff exponentiel** sur les étapes sujettes aux erreurs réseau ou transitoires :
  - `pull_data` : 3 retries ;
  - `run_stage` : 2 retries, **timeout de 6 h** ;
  - `push_artifacts` : 3 retries (10 s, 30 s, 90 s) ;
  - `reload_api` : 3 retries (5 s, 15 s, 45 s) ;
  - `drift_check` : 1 retry.
- **Pas de retry sur les erreurs déterministes** : `quality_gate` et `validate_data` ne sont jamais relancés. Un modèle mauvais reste mauvais si on le réessaie.
- **Erreurs typées** :
  - `DataValidationError` : une classe a trop peu d'images ;
  - `QualityGateError` : F1 inférieur à 0,90 ;
  - `StageError` : une commande DVC échoue, et son message d'erreur est remonté.
- **Rollback automatique** : si `train`, `evaluate`, le gate, `export` ou `reference` échouent, on restaure `dvc.lock` depuis Git, puis on fait `dvc checkout`. **La production garde l'ancien modèle.**
- **Hooks** `on_failure` et `on_completion` : alerte JSON vers un webhook Slack, Teams ou Discord si `ALERT_WEBHOOK_URL` est défini.
- **Rechargement sans coupure** : l'API garde l'ancien modèle si le nouveau ne se charge pas.
- **Déclenchement du réentraînement** : par le deployment Prefect, ou à défaut par GitHub `ct.yml` via un `repository_dispatch`.
- **Expérience qui échoue** : la grille continue avec les autres (testé par `test_experiment_grid_survives_a_failing_experiment`).

**Pourquoi Prefect ?** On écrit les flows en Python pur avec des décorateurs (`@flow`, `@task`). Prefect apporte l'interface (graphe, logs, historique), la planification (cron), les retries, et les runs paramétrés depuis l'interface.

---

## 8. Les tests

**Environ 40 fonctions pytest** (43 cas exécutés avec le paramétrage), plus **15 tests du gateway** (`node:test`).

### API du modèle (`backend/tests/test_api.py`, 19 tests)
- `/health`, y compris l’état **dégradé** sans modèle ; `/model/metadata`.
- **Structure** de la réponse de `/predict`, Grad-CAM, indicateur `uncertain`.
- **Robustesse** : refus d'un fichier qui n'est pas une image, validation des paramètres, **503** si aucun modèle n'est chargé, `/predict/visualize` (PNG) ou **501** sans module d'explication, endpoint batch.
- **Vrai modèle ONNX** quand il est disponible ; **budget de latence**.
- **Monitoring** : `/metrics` expose les métriques système et modèle, la prédiction est loggée en JSON avec les descripteurs de dérive, endpoint de dérive et jauge associée.
- **Sécurité** : `/admin/reload` exige le token.

### Pipeline ML (`tests/test_pipeline.py`, 9 tests)
- Taille de sortie des 4 architectures.
- La **focal loss vaut la cross-entropy quand gamma = 0**.
- Poids des classes équilibrés, MixUp et CutMix gardent les dimensions, taille de sortie des transformations.
- **dHash robuste au redimensionnement**, **split sans fuite et stratifié**.
- Sévérité croissante avec la surface des lésions, cartes Grad-CAM et Score-CAM.

### Orchestration (`tests/test_pipelines.py`, 7 tests)
- `validate_data` : cas valide, et classe trop petite rejetée.
- Quality gate ; une erreur de stage remonte bien le message de DVC.
- **Un gate échoué déclenche le rollback et l'alerte.**
- Un pipeline réussi exécute tous les stages dans l'ordre.
- L'ingestion **met en quarantaine** les fichiers invalides.
- La grille survit à une expérience qui échoue.

### Monitoring (`tests/test_monitoring.py`, 5 tests)
- Clés et plages des statistiques d'image ; « données insuffisantes » sous 30 prédictions.
- **Pas de dérive sur la même distribution** ; **dérive détectée** sur des images sombres avec une confiance basse.
- Les lignes de log corrompues sont ignorées.

### Gateway (`gateway/test`, 15 tests)
- Politique de mot de passe et **confirmation d'e-mail obligatoire** ; routes protégées ; un utilisateur **ne peut pas lire les données d'un autre** ; routes admin réservées ; un compte désactivé perd l'accès immédiatement.
- Proxy du modèle et traduction en français ; la prédiction webcam ne sauvegarde rien ; **le RAG retrouve la bonne fiche maladie** ; streaming du chat ; conversations privées ; événement d'erreur quand le LLM échoue.
- Le catalogue couvre bien les **38 classes**.

**Techniques utilisées** : fixtures (`conftest.py`), API testée avec le **TestClient FastAPI** et un modèle factice (mode `MOCK`), **monkeypatch** des appels DVC dans les tests Prefect, **MongoDB en mémoire** et LLM simulé pour le gateway. Les tests ne font donc aucun vrai appel réseau.

---

## 9. CI/CD/CT : GitHub Actions (4 workflows)

### `ci-tests.yml` : CI (sur chaque push vers main ou rayen, et sur chaque pull request)
1. **python-lint** : `flake8` et `black --check` (style), puis `dvc dag` pour vérifier que **`dvc.yaml` est valide**.
2. **python-tests** : installation de PyTorch CPU, puis `pytest -v`. Le rapport **JUnit** est publié comme artefact.
3. **gateway** : `npm ci`, `npm run lint` (ESLint), `npm test`.
4. **frontend** : `npm ci`, lint, puis build Next.js.

### `docker-build.yml` : build des images et smoke test
- Build des images Docker.
- **compose-smoke-test** : lance la stack, puis `scripts/smoke_test.sh` vérifie l'API, le gateway et l'application web. Ensuite, contrôle de MLflow, Prefect, Prometheus et Grafana.

### `cd.yml` : déploiement continu (déclenché quand `docker-build` réussit sur main, ou à la main)
1. **release** : build et **push sur GHCR** (GitHub Container Registry), avec un tag **immuable égal au SHA du commit** et un tag `staging`.
2. **deploy-staging** : récupère le modèle via DVC (le vrai si les secrets DagsHub existent, un mock sinon), déploie, puis lance un **smoke test**.
3. **promote-production** : **mémorise les images de production actuelles** (point de rollback), puis **retague** les images testées en `prod`, **sans rebuild**. Smoke test de production. **S'il échoue, rollback automatique** vers les anciennes images.

Scripts : `scripts/deploy.sh`, `scripts/rollback.sh`, `scripts/smoke_test.sh`.

**Pourquoi retaguer au lieu de reconstruire ?** On déploie en production **exactement** l'image qui a été testée en staging, au bit près.

### `ct.yml` : entraînement continu (Continuous Training)
- **Déclencheurs** :
  - nouvelles données (un fichier `data/**/*.dvc` modifié sur main) ;
  - **dérive** détectée par Prefect (`repository_dispatch` de type `retrain`) ;
  - **chaque lundi à 4 h 17** (cron) ;
  - manuellement.
- Étapes : vérification des secrets, `dvc pull`, réentraînement (`dvc exp`), `dvc push`, puis **ouverture d'une pull request** avec le nouveau `dvc.lock` et les métriques. **Un humain valide.**
- Les runners GitHub n'ont pas de GPU : ce workflow utilise `quick_n` images par classe. Le réentraînement complet passe par Prefect ou par Kaggle GPU, avec le même pipeline.

**CI / CD / CT en une phrase** :
- **CI** : on vérifie le code.
- **CD** : on livre et on déploie automatiquement.
- **CT** : on **réentraîne** le modèle automatiquement quand les données changent ou dérivent. C'est spécifique au MLOps.

---

## 10. Monitoring : système et modèle

### Monitoring système (Prometheus et Grafana)
Métriques exposées par l'API sur `/metrics` :
- `phytora_http_requests_total` (par méthode, route et statut) et la **latence** HTTP (histogramme) ;
- **temps d'inférence** (histogramme) ;
- `phytora_predictions_total` par classe prédite (saine ou malade), histogramme de **confiance**, `phytora_uncertain_predictions_total`, histogramme de **sévérité** ;
- `phytora_model_loaded`, `phytora_data_drift_share`, `phytora_drift_detected`, `phytora_drift_check_age_seconds`, `phytora_drift_current_mean_confidence`.

**9 règles d'alerte Prometheus** (`configs/prometheus/alerts.yml`) :

| Catégorie | Alertes |
|---|---|
| Système | `ModelApiDown`, `ModelNotLoaded`, `HighLatencyP95`, `HighErrorRate`, `HighMemory` |
| Modèle | `LowMeanConfidence`, `HighUncertainRate`, `DataDriftDetected`, `DriftCheckStale` (contrôle de dérive trop ancien) |

**Grafana** : le dashboard **« PHYTORA Monitoring »** est **provisionné automatiquement** depuis `configs/grafana/` (aucun clic nécessaire). Il montre les requêtes par seconde, la latence p95, les erreurs, la confiance, la répartition des classes et l'état de la dérive.

### Monitoring du modèle : dérive des données avec Evidently
1. **Référence** : le stage DVC `reference` calcule, sur **500 images de validation**, 9 descripteurs par image (`brightness`, `contrast`, `saturation`, `sharpness` (variance du laplacien), `green_ratio`, `leaf_coverage`, `width`, `height`, `aspect_ratio`) ainsi que la confiance du modèle.
2. **Production** : chaque prédiction est loggée **en JSON** avec les mêmes descripteurs.
3. **Contrôle** (`src/monitoring/drift.py`, flow `monitoring-check`) : comparaison des **500 dernières** prédictions avec la référence, à l'aide de tests statistiques Evidently.
4. **Verdict** :
   - **dérive des données** si au moins **30 %** des colonnes dérivent ;
   - **dérive des prédictions** si la confiance moyenne baisse de plus de **10 points**, ou si le taux de prédictions incertaines augmente de plus de **15 points** ;
   - aucun verdict sous **30** prédictions.
5. En cas de dérive : alerte, **réentraînement** (CT) et rapport HTML Evidently.

**Démonstration réalisée** : avec des images assombries, la part de dérive est passée de **0 % à 54,6 %** et la confiance de **98,1 % à 92,0 %**. La dérive a bien été détectée.

**Pourquoi des descripteurs d'image ?** On n'a pas la vraie étiquette en production, donc on ne peut pas calculer directement l'accuracy. On surveille donc deux choses :
- les **entrées** : des photos plus sombres, floues, ou un autre type de feuille ;
- les **sorties** : la confiance et la part de prédictions incertaines.

Ce sont des **indicateurs indirects** (des *proxies*) de la baisse de performance.

---

## 11. Questions probables et réponses

**Q1. Pourquoi DVC et pas Git pour les données ?**
Git n'est pas fait pour des Go de binaires. DVC stocke les fichiers sur un remote (DagsHub) et ne met dans Git qu'un hash. On a ainsi la même traçabilité que pour le code : chaque commit correspond à une version précise des données et du modèle.

**Q2. Que contient `dvc.lock` ?**
Les hashes md5 exacts de chaque dépendance, de chaque paramètre et de chaque sortie, au moment du dernier `dvc repro`. Avec `git checkout <commit>` suivi de `dvc checkout`, on retrouve exactement les données et le modèle de ce commit.

**Q3. Comment DVC sait-il quoi relancer ?**
Il compare les hashes actuels des `deps` et des `params` avec ceux de `dvc.lock`. Seuls les stages dont une dépendance a changé sont réexécutés.

**Q4. Différence entre une expérience MLflow et `dvc exp` ?**
`dvc exp` gère la **reproductibilité** : il crée une variante du pipeline avec d'autres paramètres, liée à Git. MLflow gère le **suivi et la comparaison** : métriques par époque, courbes, artefacts, interface. On utilise les deux : chaque `dvc exp run` logge un run MLflow.

**Q5. Comment choisissez-vous le modèle de production ?**
Il y a deux barrières. D'abord le **quality gate** (F1 macro de test supérieur ou égal à 0,90). Ensuite, le nouveau modèle doit être **meilleur que la version en production** dans le Model Registry. Sinon, il reste en `staging`.

**Q6. Que se passe-t-il si l'entraînement échoue au milieu ?**
Prefect relance les erreurs transitoires (retries avec backoff). Si l'erreur persiste, ou si le gate échoue, la tâche `rollback` restaure le modèle précédent (`dvc.lock` depuis Git, puis `dvc checkout`), une alerte est envoyée, et l'API continue à servir l'ancien modèle.

**Q7. Différence entre staging et production ?**
- **Côté modèle** : ce sont des alias MLflow sur deux versions de `phytora-classifier`.
- **Côté déploiement** : ce sont deux environnements GitHub. Les images sont testées en staging, puis promues en production par un retag.

**Q8. Comment le modèle arrive-t-il dans l'API ?**
Le stage `export` produit `model.onnx` et `metadata.json`. Le flow Prefect appelle ensuite `POST /admin/reload` avec le token admin. L'API charge le nouveau modèle sans redémarrer, et garde l'ancien si le chargement échoue.

**Q9. Comment détectez-vous la dérive sans les vraies étiquettes ?**
Par des indicateurs indirects : la distribution des caractéristiques des images (luminosité, netteté, couleur, couverture de la feuille), comparée à la référence avec des tests Evidently, et la baisse de confiance ou la hausse des prédictions incertaines.

**Q10. Comment évitez-vous la fuite de données ?**
Doublons exacts supprimés (md5), quasi-doublons regroupés (dHash), et split stratifié **par groupe**. Un test unitaire le vérifie.

**Q11. Pourquoi MobileNetV3 plutôt que EfficientNet ou ConvNeXt ?**
C'est le meilleur compromis entre précision et coût : 98,8 % d'accuracy, environ 1 million de paramètres, 1,5 ms par image en ONNX sur CPU, et 1,9 Mo en INT8. On peut donc le servir sans GPU, voire sur mobile.

**Q12. Pourquoi le F1 macro ?**
Parce que les classes sont déséquilibrées. Le F1 macro donne le même poids à chaque maladie, y compris les plus rares.

**Q13. Quels tests tournent en CI ?**
Le lint (flake8, black, ESLint), la validation de `dvc.yaml`, environ 40 tests pytest (API, pipeline, orchestration, monitoring), 15 tests du gateway, le build du front-end, puis le build des images Docker et un smoke test de la stack complète.

**Q14. Que vérifie un smoke test ?**
Que les services démarrent et répondent : `/health` de l'API, le gateway, la page web, puis MLflow, Prefect, Prometheus et Grafana. C'est un test rapide de bout en bout, juste après un déploiement.

**Q15. Comment faites-vous un rollback en production ?**
`cd.yml` mémorise les tags des images de production avant la promotion. Si le smoke test de production échoue, il retague les anciennes images (`scripts/rollback.sh`).

**Q16. Pourquoi des builds Docker multi-stage ?**
Les images finales ne contiennent que ce qui est nécessaire à l'exécution, sans compilateur, cache ou sources inutiles. Elles sont plus petites, plus rapides à déployer, et ont une surface d'attaque réduite. On utilise aussi un utilisateur non-root.

**Q17. Comment les services communiquent-ils ?**
Par le réseau Docker Compose, avec les noms de service comme noms d'hôte (`http://backend:8000`, `http://mlflow:5000`, `mongodb://mongo`). Le navigateur passe par le gateway (port 5000), qui appelle l'API du modèle.

**Q18. Où sont les secrets ?**
Dans `.env`, qui est ignoré par Git, et dans `.dvc/config.local` pour DagsHub. En CI, ils sont dans les **GitHub Secrets**. Rien n'est commité.

**Q19. Comment fonctionne le chatbot ?**
C'est un RAG. La question est comparée par mots-clés au catalogue des 38 fiches maladies en français, et les meilleures fiches sont injectées dans le prompt du LLM (Groq), dont la réponse est envoyée en streaming. Si un diagnostic est attaché, la fiche de la maladie détectée est prioritaire.

**Q20. Quelle est la différence entre CD et CT ?**
Le CD redéploie quand le **code** change. Le CT **réentraîne** quand les **données** changent ou dérivent, ou selon un planning. Le nouveau modèle passe par le gate et le Registry avant d'être déployé.

**Q21. Pourquoi Prefect en plus de GitHub Actions ?**
GitHub Actions est fait pour la CI/CD du code : runners éphémères, sans GPU. Prefect orchestre les **tâches ML longues et planifiées** (entraînement, dérive toutes les 6 h, ingestion toutes les 30 min), sur notre propre machine ou sur un GPU, avec une interface de suivi. Les deux sont reliés : Prefect peut déclencher `ct.yml`.

**Q22. Comment passer à l'échelle ?**
L'API est stateless : on peut lancer plusieurs réplicas derrière un load balancer, par exemple sur Kubernetes. On peut aussi activer ONNX INT8 et utiliser des workers Prefect sur GPU. MongoDB se réplique.

**Q23. Limites et améliorations ?**
- PlantVillage contient des photos de laboratoire sur fond uniforme. Sur des photos prises au champ, la performance baisserait. Il faudrait des données réelles, et la boucle d'ingestion est prête pour ça.
- La sévérité est estimée par analyse de couleur, ce n'est pas un modèle de segmentation.
- On pourrait passer à Kubernetes et ajouter de l'A/B testing ou du déploiement canary.

---

## 12. Les chiffres à retenir

| Élément | Valeur |
|---|---|
| Classes | 38 (PlantVillage) |
| Modèle de production | MobileNetV3-Small : **98,8 % d'accuracy / 98,3 % de F1 macro** |
| Baseline CNN | 95,5 % d'accuracy / 94,2 % de F1 macro |
| Latence | ONNX 1,5 ms contre PyTorch 5,7 ms ; p95 de `/predict` à 41,7 ms |
| Taille du modèle INT8 | 1,9 Mo |
| Split | 70 / 15 / 15, groupé par dHash, sans fuite |
| Quality gate | F1 macro de test ≥ 0,90 |
| Stages DVC | 5 (prepare, train, evaluate, export, reference) |
| Flows Prefect | 5 |
| Workflows GitHub | 4 (CI, Docker, CD, CT) |
| Tests | environ 40 pytest et 15 gateway |
| Services Docker | 9 |
| Alertes Prometheus | 9 |
| Démo de dérive | part de dérive de 0 % à 54,6 % ; confiance de 98,1 % à 92,0 % |
