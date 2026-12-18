# 📜 Contrat d'interface — v1

> Source de vérité partagée par l'API, le worker, la plateforme et la CI.
> Toute modification passe par une PR relue par les rôles concernés.
>
> Validé par : API ☑ · Worker ☑ · Plateforme ☑ · CI & Ops ☑

## Ressources AWS (Floci)

| Élément | Valeur |
|---|---|
| Endpoint (dans le réseau Docker) | `http://floci:4566` |
| Région | `us-east-1` |
| Bucket S3 | `uploads` |
| Queue SQS | `jobs` (`VisibilityTimeout=30`) |
| Dead-letter queue | `jobs-dlq`, `maxReceiveCount=3` (RedrivePolicy sur `jobs`) |
| Table DynamoDB | `results`, clé de partition `job_id` (type `S`), `PAY_PER_REQUEST` |
| Clé S3 d'un fichier | `<job_id>/<filename>` (`filename` passé dans `secure_filename`, `fichier` si vide) |

## Message SQS (JSON, publié par l'API)

```json
{
  "job_id": "3f2a1c9e-8b7d-4e6f-a5b4-c3d2e1f0a9b8",
  "bucket": "uploads",
  "key": "3f2a1c9e-8b7d-4e6f-a5b4-c3d2e1f0a9b8/rapport.txt",
  "submitted_at": "2026-12-18T09:30:00.123456+00:00"
}
```

`job_id` = UUID v4 (36 caractères). `submitted_at` = ISO 8601 UTC. Champs obligatoires : `job_id`, `key`.

## Item DynamoDB (`results`)

| Attribut | Type | Écrit par | Remarque |
|---|---|---|---|
| `job_id` | S | API | clé de partition |
| `status` | S | API puis worker | `PENDING` (API) → `DONE` ou `FAILED` (worker) |
| `filename` | S | API, worker | nom du fichier déposé |
| `submitted_at` | S | API | ISO 8601 UTC |
| `processed_at` | S | worker | ISO 8601 UTC, présent si `DONE`/`FAILED` |
| `lines` | N | worker | `len(text.splitlines())` |
| `words` | N | worker | `len(text.split())` |
| `bytes` | N | worker | taille en octets |
| `sha256` | S | worker | empreinte hexadécimale (64 caractères) |
| `error` | S | worker | présent seulement si `FAILED` (ex. `fichier … introuvable`) |

Le texte est décodé en UTF-8 avec `errors="replace"` : un binaire ne fait jamais planter le worker.

## API HTTP (port 8000)

| Route | Requête | Réponses |
|---|---|---|
| `POST /upload` | `multipart/form-data`, champ `file` (≤ 10 Mo) | `202 {"job_id"}` · `400` champ manquant · `413` trop gros · `503` Floci indisponible |
| `GET /status/<job_id>` | — | `200` item DynamoDB (nombres en entiers) · `404 {"error"}` inconnu |
| `GET /healthz` | — | `200 {"status":"ok","version"}` si `head_bucket` OK · `503 {"status":"error"}` sinon |
| `GET /metrics` | — | `200` format texte Prometheus |

## Gestion des erreurs du worker

| Cas | Décision |
|---|---|
| Succès | item `DONE` écrit, `delete_message`, `jobs_processed_total` +1 |
| Fichier S3 absent (`NoSuchKey`) | erreur définitive : item `FAILED` + `error`, `delete_message`, `jobs_failed_total` +1 |
| Message illisible (JSON invalide, champ manquant, erreur passagère) | `change_message_visibility(0)` → re-livré ; après 3 réceptions SQS le déplace dans `jobs-dlq`. `jobs_failed_total` +1 à chaque essai |

Le worker ne plante jamais à cause d'un message. Sur `SIGTERM`, il termine le lot en cours puis sort (< 15 s).

## Métriques Prometheus

| Service | Port | Métriques |
|---|---|---|
| API | 8000 (`/metrics`) | `uploads_total` (Counter), `http_requests_total{route,code}` (Counter), `upload_bytes` (Histogram : 100 o → 10 Mo) |
| Worker | 9100 (`/metrics`) | `jobs_processed_total` (Counter), `jobs_failed_total` (Counter), `job_processing_seconds` (Histogram) |

## Configuration commune

| Variable | Défaut |
|---|---|
| `AWS_ENDPOINT_URL` | `http://floci:4566` |
| `AWS_DEFAULT_REGION` | `us-east-1` |
| `BUCKET_NAME` | `uploads` |
| `QUEUE_NAME` | `jobs` (DLQ : `${QUEUE_NAME}-dlq`) |
| `TABLE_NAME` | `results` |
| `METRICS_PORT` (worker) | `9100` |
| `APP_VERSION` (API) | `1.0.0` (build-arg) |
| `SECRETS_DIR` | `/run/secrets` |

**Secrets** : Docker secrets `aws_access_key_id` et `aws_secret_access_key`, lus dans
`/run/secrets/<nom>` (montés en tmpfs, mode Swarm uniquement). S'ils sont absents (compose),
repli sur les variables `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY`.
