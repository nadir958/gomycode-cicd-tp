# CI/CD Checkpoint - GitLab CI/CD

Mes fichiers et notes pour le TP CI/CD.

## Fichiers
- `.gitlab-ci.yml` : pipeline avec les stages `build` et `test` (`build1`, `test1`, `environment echoes`, `build image`, `build app`)
- `Dockerfile` : build multi-stage Go (`golang:1.11-alpine` -> `alpine:latest`)
- `main.go` : serveur HTTP Go sur le port `8080` (`/`, `/healthz`, `/liveness`)

## Variables d'environnement utilisées
- `CI_REGISTRY` : registre GitLab Container Registry
- `CI_REGISTRY_USER` / `CI_REGISTRY_PASSWORD` : identifiants automatiques du runner
- `CI_REGISTRY_IMAGE` / `CI_COMMIT_REF_SLUG` / `CI_COMMIT_SHA` : tag de l'image Docker (`$CI_REGISTRY_IMAGE/$CI_COMMIT_REF_SLUG:$CI_COMMIT_SHA`)

## Étapes principales
1. Création du projet `CICD Demo` sur GitLab.
2. Configuration de `.gitlab-ci.yml` avec les jobs `build1`, `test1` et `environment echoes`.
3. Ajout de `main.go` et du `Dockerfile`, puis build & push de l'image vers le Container Registry (`Deploy > Container Registry`).
4. Génération de l'artefact binaire `app` via le job `build app` (`expire_in: 1 hour`).

## Résultats du Pipeline `#3184733598` (Passed — 1m 18s)
- **Pipeline :** https://gitlab.com/nadir958/cicd-demo/-/pipelines/3184733598
- **Jobs :**
  - `build1` (`build`) : https://gitlab.com/nadir958/cicd-demo/-/jobs/18875938619
  - `test1` (`test`) : https://gitlab.com/nadir958/cicd-demo/-/jobs/18875938623
  - `environment echoes` (`build`) : https://gitlab.com/nadir958/cicd-demo/-/jobs/18875938620
  - `build image` (`build`) : https://gitlab.com/nadir958/cicd-demo/-/jobs/18875938621
  - `build app` (`build`) : https://gitlab.com/nadir958/cicd-demo/-/jobs/18875938622

## Artefact & Container Registry
- **Artefact `app` (`8.3 MiB`) :** https://gitlab.com/nadir958/cicd-demo/-/jobs/18875938622/artifacts/browse
- **Container Registry :** https://gitlab.com/nadir958/cicd-demo/container_registry/13219005
- **Image Docker poussée :** `registry.gitlab.com/nadir958/cicd-demo/main:fead2f8f6e3143e7398983365ca17165cfb001f9` (`6.85 MiB`)
