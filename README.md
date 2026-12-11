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
