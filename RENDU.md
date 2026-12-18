# 📝 Rendu de l'équipe

> Chaque section est rédigée par le(s) titulaire(s) du rôle, **dans une PR relue par un autre
> membre**. Réponses courtes et précises : 3 à 6 lignes, avec une commande ou un extrait de
> code quand c'est utile. Le post-mortem est rédigé ensemble.

**Équipe** : EQUIPE MAGIQUE · **Dépôt** : https://github.com/SamahFarez/atelier-pipeline · **Release** : `v1.0.0`

---

## 1. Rôle API — @SihamJ18

**Q1.** Pourquoi `POST /upload` renvoie-t-il `202 Accepted` et pas `200 OK` ? Que doit faire le client ensuite ?

> `202 Accepted` signifie « demande acceptée, traitement pas encore fait » : l'API a seulement rangé le fichier et publié un job, l'analyse se fait plus tard dans le worker. `200` laisserait croire que le résultat est prêt. Le client garde le `job_id` et interroge `GET /status/<job_id>` jusqu'à obtenir `DONE` ou `FAILED`.

**Q2.** Dans quel ordre l'API écrit-elle dans S3, DynamoDB et SQS ? Que se passerait-il si on envoyait le message SQS **avant** d'écrire `PENDING` ?

> Ordre : **S3 → DynamoDB (`PENDING`) → SQS**, chaque étape suppose la précédente faite. Si le message partait **avant** l'écriture `PENDING`, un worker rapide pourrait écrire `DONE` puis l'API écraser l'item avec `PENDING` (course) : le job resterait bloqué en `PENDING`. Envoyer le message avant `put_object` donnerait aussi un `FAILED` « fichier introuvable » à tort.

**Q3.** Comment l'API obtient-elle ses identifiants AWS en compose, puis en Swarm ? Pourquoi garder un « repli » sur les variables d'environnement ?

> `read_secret()` lit d'abord `/run/secrets/aws_access_key_id` (Docker secret, Swarm), sinon la variable `AWS_ACCESS_KEY_ID` (compose, tests `moto`, CI). Le repli permet d'utiliser **la même image** partout : les secrets n'existent qu'en Swarm, et on ne veut pas une image « dev » et une image « prod ».

**Q4.** Comparez `docker history` de votre image avant / après le multi-stage. Qu'est-ce qui a disparu de l'image finale, et pourquoi la taille ne baisse-t-elle pas autant qu'espéré ?

> Mesuré avec `docker image inspect` / `docker history` : image **avant** (template, `python:3.12.16-trixie`, mono-stage, root) **1745 Mo** en 21 couches → **après** (multi-stage `slim`, USER 10001) **263 Mo** en 20 couches. Disparus de l'image finale : la toolchain de compilation et les en-têtes de l'image complète (gcc, libc-dev…), le cache pip et la couche `pip install` (remplacée par une simple copie de `/opt/venv`). Le gain du multi-stage *seul* est limité : l'essentiel du poids restant est l'interpréteur Python et le venv (boto3/botocore ≈ 100 Mo), indispensables à l'exécution. Le vrai gain vient de la base `slim` (piste suivante : distroless).


## 2. Rôle Worker — @samuelacapochichi8-rgb

**Q1.** Que se passe-t-il si le worker plante **entre** `receive_message` et `delete_message` ? Le fichier est-il perdu ? Peut-il être traité deux fois ?

> Le message n'est supprimé qu'**après** l'écriture du résultat. Si le worker plante entre les deux, le message redevient visible à la fin du `VisibilityTimeout` (30 s) et un autre worker le reprend : **rien n'est perdu**. Il peut en revanche être **traité deux fois** (livraison « au moins une fois ») ; sans gravité ici car le traitement est **idempotent** (même fichier → même item `DONE`).

**Q2.** Quelle différence faites-vous entre une erreur « définitive » (→ `FAILED`) et une erreur « passagère » (→ retry puis DLQ) ? Donnez un exemple de chaque.

> **Définitive** : réessayer ne changera rien → `FAILED` immédiat et suppression du message (ex. objet S3 absent, `NoSuchKey`). **Passagère / inconnue** : peut réussir plus tard → visibilité remise à 0, nouvel essai, et après 3 réceptions SQS déplace le message en DLQ pour examen (ex. Floci momentanément injoignable ; un JSON invalide suit aussi ce chemin et finit en DLQ).

**Q3.** Pourquoi un long polling (`WaitTimeSeconds=10`) plutôt qu'une boucle `receive_message` + `sleep(1)` ?

> Le long polling garde la requête ouverte jusqu'à 10 s et répond **dès** qu'un message arrive : latence quasi nulle et ~1 appel / 10 s quand la queue est vide. `receive + sleep(1)` fait 10× plus d'appels à vide (coût, charge) et ajoute jusqu'à 1 s de latence. 10 s reste sous le `stop_grace_period` de 15 s, ce qui garantit un arrêt propre sur `SIGTERM`.

**Q4.** Avec 2 replicas du worker en Swarm, comment SQS évite-t-il qu'un même message soit traité par les deux en même temps ? Montrez-le avec une requête PromQL.

> Un message reçu devient **invisible** pour les autres consommateurs pendant le `VisibilityTimeout` : l'autre replica ne peut pas le recevoir en même temps. Dans Prometheus, chaque replica traite une partie des jobs et la somme égale le nombre d'uploads :
>
> ```promql
> sum by (instance) (increase(jobs_processed_total[5m]))
> ```

## 3. Rôle Plateforme — @SamahFarez

**Q1.** Pourquoi le worker n'est-il **pas** sur le réseau `front` ? Quel risque concret cela évite-t-il ?

> Le worker n'a **aucune raison** d'être joint par un utilisateur : il lit SQS et expose ses métriques à Prometheus (présent sur `back`). Hors de `front`, un conteneur exposé compromis (Grafana, Portainer) ne peut ni l'atteindre ni s'en servir comme relais vers Floci et les rapports stockés : c'est le moindre privilège appliqué au réseau.

**Q2.** Named volume ou bind mount : lequel avez-vous utilisé pour quoi, et pourquoi ?

> **Named volumes** (`floci-data`, `prometheus-data`, `grafana-data`) pour les **données** : gérés par Docker, ils survivent à `docker compose down` (pas à `down -v`), sans problème de droits sur l'hôte. **Bind mounts `:ro`** pour la **configuration versionnée** (`infra/init`, `observability/`) : modifiée dans le dépôt, visible tout de suite, non modifiable par le conteneur. En Swarm : `configs`.

**Q3.** Pourquoi `docker stack deploy` a-t-il besoin d'une registry, alors que `docker compose` non ?

> `docker stack deploy` ignore `build:` : chaque nœud doit **télécharger** l'image par son nom, puisqu'un service peut être planifié sur n'importe quel nœud. Il faut donc une registry joignable par tous (`localhost:5000` ici, GHCR en vrai). `docker compose` construit et lance sur la même machine : l'image locale suffit.

**Q4.** Les Docker secrets n'existent qu'en mode Swarm. Où se trouve le secret dans le conteneur, et en quoi est-ce mieux qu'une variable d'environnement ?

> Il est monté en **tmpfs** (mémoire) dans `/run/secrets/<nom>`, uniquement dans les conteneurs des services autorisés. Contrairement à une variable d'environnement, il n'apparaît ni dans `docker inspect`, ni dans `/proc/<pid>/environ`, ni dans les logs ou les processus enfants, et il est chiffré au repos dans le Raft du Swarm et en transit.

## 4. Rôle CI & Ops — @…

**Q1.** Pourquoi scanner l'image **avant** de la pousser sur GHCR, et pas après ?

> Scanner **avant** garantit qu'aucune image avec une CVE critique corrigeable n'est **publiée** : une fois sur GHCR, elle peut être tirée et déployée (`latest`) avant qu'on ne s'en aperçoive. C'est exactement la même image (même tarball) qui est scannée, testée en e2e, puis poussée.

**Q2.** Pourquoi la protection de `main` exige-t-elle le job `ci-ok` plutôt que directement `e2e` ? (Indice : que vaut un job *sauté* pour GitHub ?)

> Pour la protection de branche, un job **sauté** compte comme **réussi**. Si `e2e` était exigé directement, un build rouge ferait sauter `e2e`… qui passerait au vert. `ci-ok` tourne toujours (`if: always()`) et vérifie lui-même que chaque job est `success` (seul `push` peut être sauté) : un seul check à exiger, qui ne ment pas, et qui reste vert sur les PR équipe/doc.

**Q3.** Pourquoi Prometheus utilise-t-il `tasks.api` en Swarm et pas `api` ?

> En Swarm, `api` résout vers la **VIP** du service : une IP unique, load-balancée, donc chaque scrape tomberait sur une replica différente et les compteurs feraient le yo-yo. `tasks.api` renvoie l'IP de **chaque tâche** : avec `dns_sd_configs` (type A), Prometheus scrape chaque replica comme une cible distincte (label `instance`).

**Q4.** Collez une capture (ou la requête PromQL) du panel Grafana le plus utile pendant `./scripts/load.sh`, et expliquez ce qu'il montre.

> Panel « Jobs traites / echoues par replica » (dashboard Pipeline), pendant `./scripts/load.sh 200 8`.
>
> ```promql
> sum by (instance) (rate(jobs_processed_total[1m]))
> ```
>
> Le débit monte puis redescend, et les deux replicas du worker se partagent les jobs (deux courbes du même ordre de grandeur), sans hausse de `jobs_failed_total`.

## 5. Questions d'équipe

**E1.** Décrivez le rolling update de l'API (version affichée par `/healthz` avant/après) et le rollback sur l'image cassée : commandes, durée, y a-t-il eu une coupure ?

> **Rolling update 1.0.0 → 1.1.0** (`docker service update --image localhost:5000/pipeline-api:1.1.0 pipeline_api`) : une sonde interrogeait `/healthz` toutes les 0,5 s pendant toute la séquence. **208 sondes, 208 réponses `ok`, 0 erreur.** 52 réponses en `"version": "1.0.0"`, puis bascule à 12:25:23 et 156 réponses en `"1.1.0"`. Pendant quelques secondes les deux versions coexistent (`order: start-first`, `parallelism: 1`, `delay: 10s`) : la nouvelle tâche est *healthy* avant l'arrêt de l'ancienne, donc **aucune coupure**.
>
> **Rollback automatique** : image `broken` (`CMD ["false"]`) → les nouvelles tâches échouent leur healthcheck pendant `monitor: 30s` → `failure_action: rollback`. `docker service inspect pipeline_api` affiche `rollback_completed localhost:5000/pipeline-api:1.1.0`. Grâce à `start-first`, les anciennes tâches 1.1.0 n'ont jamais été arrêtées : toujours 0 erreur côté client.
>
> Bug trouvé pendant cette séquence : `docker stack deploy` ignore `tmpfs:`, l'API (read-only) plantait (`OSError: [Errno 30] Read-only file system: '/tmp/wgunicorn-…'`, api 0/2). Corrigé par un montage `type: tmpfs` dans `stack.yml` (issue #22, PR #23).


**E2.** Quelle modification du contrat (`docs/CONTRAT.md`) avez-vous dû négocier entre rôles ? Lien vers l'issue ou la PR.

> Contrat : issue #2, PR #14. Point négocié : le worker a besoin de `filename` pour l'item `DONE` ; on l'a **déduit de la clé S3** (`<job_id>/<filename>`) plutôt que d'ajouter un champ au message SQS.

**E3.** Quelle review vous a fait trouver un vrai problème ? Lien vers le commentaire.

> Pendant la séquence 3, la stack Swarm affichait `api 0/2`. Les logs (`docker service logs pipeline_api`) montraient `OSError: [Errno 30] Read-only file system` sur `/tmp` : `docker stack deploy` ignore l'option `tmpfs:` alors que l'API est en `read_only`. Issue #22, correction relue dans la PR #23 (montage `type: tmpfs`).

**E4.** Si vous deviez passer de 1 à 3 nœuds Swarm, que faudrait-il changer (registry, volumes, Floci…) ?

> - **Registry** : `localhost:5000` n'est joignable que du manager → GHCR (ou registry TLS sur le réseau) + `--with-registry-auth`.
> - **Volumes** : un named volume est **local au nœud** → épingler Floci, Prometheus, Grafana (`placement.constraints`) ou stockage partagé (NFS, plugin).
> - **Floci** reste à 1 replica, contraint sur un nœud (état non partagé).
> - Ports Swarm ouverts (2377, 7946, 4789/udp), `docker swarm join` ; idéalement 3 managers pour le quorum Raft.

## 6. Post-mortem d'incident (séquence 4)

| | |
|---|---|
| Issue | #24 |
| PR de correction | #25 |
| Détecté à / résolu à | 12:37:53 / 12:38:04 |

**Résumé** (2 lignes, compréhensible par un non-technicien) :

> Pendant l'incident, plus aucun rapport ne pouvait être déposé : la file SQS jobs avait été supprimée. Le service a été rétabli en relançant l'initialisation.

**Chronologie** :

| Heure | Événement |
|---|---|
| 12:34:17 | Lancement de ./scripts/incident.sh (panne tirée au sort, délai 1 à 4 min) |
| 12:34:17 | Surveillance : upload de test + état Floci/worker toutes les 10 s (jobs_failed_total de départ : 0) |
| 12:37:53 | DÉTECTION : POST /upload répond 503, la queue SQS jobs n'existe plus |
| 12:37:56 | Issue #24 ouverte : https://github.com/SamahFarez/atelier-pipeline/issues/24 |
| 12:37:58 | Diagnostic collecté (ps, logs api/worker, état Floci, /healthz) et ajouté à l'issue |
| 12:38:04 | RÉPARATION : docker compose run --rm init (initialisation idempotente : recrée la ressource manquante) |
| 12:38:04 | Vérification : tests/e2e.sh vert, service rétabli |
| 12:38:05 | État après réparation : queue=1 table=1 dlq=0 |
| 12:38:11 | PR de correction #25 ouverte : https://github.com/SamahFarez/atelier-pipeline/pull/25 |

**Cause racine** (les « 5 pourquoi ») :

> Les dépôts échouaient → l'API ne trouvait plus la file SQS jobs → la ressource avait été supprimée en production → rien ne la recrée automatiquement → et /healthz ne vérifiait que le bucket, donc l'API restait « healthy » et aucun signal ne remontait.

**Ce qui a bien marché / ce qui a mal marché** :

> ✅ L'initialisation idempotente (init-aws.sh) a recréé la ressource en une commande, sans toucher aux données existantes.
> ❌ /healthz restait « ok » pendant la panne : le HEALTHCHECK et la supervision étaient aveugles.

**Actions pour que ça ne se reproduise pas** (avec un responsable chacune) :

- [x] /healthz vérifie bucket + queue + table (@SihamJ18) : PR #25
- [x] Alerte Api5xx (@SamahFarez) : PR #25
- [ ] Relancer init automatiquement quand /healthz échoue (@SamahFarez)
