# 📜 Contrat d'interface — v1

> Source de vérité partagée par l'API, le worker, la plateforme et la CI.
> À remplir **ensemble** en séquence 0, puis à valider dans l'issue « Contrat d'interface v1 »
> (template `📜 Contrat d'interface`). Toute modification ultérieure passe par une PR relue
> par les rôles concernés.
>
> Validé par : API ☐ · Worker ☐ · Plateforme ☐ · CI & Ops ☐

## Ressources AWS (Floci)

| Élément | Valeur |
|---|---|
| Endpoint (dans le réseau Docker) | `http://floci:4566` |
| Région | `us-east-1` |
| Bucket S3 | `uploads` |
| Queue SQS | `jobs` |
| Dead-letter queue | `jobs-dlq`, `maxReceiveCount=3` |
| Table DynamoDB | `results`, clé de partition `job_id` (type `S`), mode `PAY_PER_REQUEST` |
| Clé S3 d'un fichier | `<job_id>/<filename>` (`filename` passé dans `secure_filename`, `fichier` s'il est vide) |

## Message SQS (JSON, publié par l'API)

```json
{
  "job_id": "3f2b8c1e-9a4d-4e7b-b0c2-5d6e7f8a9b0c",
  "bucket": "uploads",
  "key": "3f2b8c1e-9a4d-4e7b-b0c2-5d6e7f8a9b0c/hello.txt",
  "submitted_at": "2026-12-03T09:40:00.000000+00:00"
}
```

- `job_id` : UUID v4 (36 caractères), généré par l'API
- `bucket` : nom du bucket S3 où se trouve le fichier
- `key` : clé S3 du fichier (`<job_id>/<filename>`)
- `submitted_at` : date de dépôt, ISO 8601 UTC

## Item DynamoDB (`results`)

| Attribut | Type | Écrit par | Remarque |
|---|---|---|---|
| `job_id` | S | API | clé de partition |
| `status` | S | API, Worker | valeurs possibles : `PENDING` (API), `DONE` ou `FAILED` (worker) |
| `filename` | S | API, Worker | nom du fichier ; le worker le déduit de `key` (après le `/`) |
| `submitted_at` | S | API | ISO 8601 UTC |
| `processed_at` | S | Worker | ISO 8601 UTC, fin du traitement |
| `lines` | N | Worker | nombre de lignes (`str.splitlines`), si `DONE` |
| `words` | N | Worker | nombre de mots (`str.split`), si `DONE` |
| `bytes` | N | Worker | taille en octets, si `DONE` |
| `sha256` | S | Worker | empreinte SHA-256 hexadécimale, si `DONE` |
| `error` | S | Worker | si `FAILED` : cause de l'échec (contient « introuvable » si le fichier S3 est absent) |

<!-- À vérifier (API + Worker) : le worker fait un put_item qui remplace tout l'item.
     Sans précaution, `submitted_at` écrit par l'API disparaît. Choisir : le worker
     recopie `submitted_at` depuis le message SQS, ou utilise update_item. -->

## API HTTP (port 8000)

| Route | Requête | Réponses |
|---|---|---|
| `POST /upload` | `multipart/form-data`, champ `file` (10 Mo max) | `202 {"job_id": "<uuid>"}` · `400 {"error": "champ multipart 'file' manquant"}` · `413` si fichier > 10 Mo |
| `GET /status/<job_id>` | – | `200` + item DynamoDB en JSON (nombres en entiers) · `404 {"error": "…"}` si job inconnu |
| `GET /healthz` | – | `200 {"status": "ok", "version": "<APP_VERSION>"}` · `503 {"status": "error"}` si Floci injoignable |
| `GET /metrics` | – | `200`, format texte Prometheus |

<!-- À vérifier (API) : le 413 n'est couvert par aucun test, c'est le comportement par défaut
     de Flask avec MAX_CONTENT_LENGTH. Garder tel quel ou renvoyer un JSON {"error": …} ? -->

## Gestion des erreurs du worker

| Cas | Décision |
|---|---|
| Succès | item `status=DONE` + `lines`, `words`, `bytes`, `sha256`, `filename`, `processed_at` ; `delete_message` ; `jobs_processed_total` +1 |
| Fichier S3 absent | erreur définitive (`PermanentError`) : item `status=FAILED` + `error` ; `delete_message` ; `jobs_failed_total` +1 |
| Message illisible | erreur temporaire : `change_message_visibility(VisibilityTimeout=0)` (retry immédiat) ; après 3 réceptions, SQS le déplace dans `jobs-dlq` ; `jobs_failed_total` +1 ; aucun item écrit |

Le worker ne plante jamais à cause d'un message. Il lit la queue en long polling (`WaitTimeSeconds=10`, `MaxNumberOfMessages=5`) et s'arrête proprement sur `SIGTERM` après le message en cours.

## Métriques Prometheus

| Service | Port | Métriques |
|---|---|---|
| API | `8000` (`/metrics`) | `uploads_total` (Counter) · `http_requests_total` (Counter, labels `route` et `code`) · `upload_bytes` (Histogram, buckets de 100 o à 10 Mo) |
| Worker | `9100` (`/metrics`) | `jobs_processed_total` (Counter) · `jobs_failed_total` (Counter) · `job_processing_seconds` (Histogram) |

<!-- À définir (API + CI & Ops) : valeurs exactes des buckets de `upload_bytes`, utiles pour le dashboard Grafana. -->

## Configuration commune

| Variable | Défaut |
|---|---|
| `AWS_ENDPOINT_URL` | `http://floci:4566` |
| `AWS_DEFAULT_REGION` | `us-east-1` |
| `AWS_ACCESS_KEY_ID` | `test` (compose) ; Docker secret en Swarm |
| `AWS_SECRET_ACCESS_KEY` | `test` (compose) ; Docker secret en Swarm |
| `BUCKET_NAME` | `uploads` |
| `QUEUE_NAME` | `jobs` |
| `TABLE_NAME` | `results` |
| `SECRETS_DIR` | `/run/secrets` |
| `METRICS_PORT` | `9100` (worker) |
| `APP_VERSION` | `dev` (image : `${TAG:-1.0.0}`) |

**Secrets** : Docker secrets `aws_access_key_id` et `aws_secret_access_key` (créés par `scripts/swarm-up.sh`, consommés par `api`, `worker` et `init`), lus dans `/run/secrets/<nom>` (`$SECRETS_DIR`) ; si le fichier est absent, repli sur la variable d'environnement `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` (cas de `docker compose`).
