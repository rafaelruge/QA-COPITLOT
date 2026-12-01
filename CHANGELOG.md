# Historial de cambios

Todos los cambios importantes de NexusQA (QA Copilot) se registran en este archivo.
El formato sigue [Keep a Changelog 1.1.0](https://keepachangelog.com/es-ES/1.1.0/) y el proyecto usa
[Versionado Semántico 2.0.0](https://semver.org/lang/es/): MAYOR.MENOR.PARCHE.

Cada versión tiene su tag en GitHub (`git tag -l`) y coincide con una entrega del curso.

## [Sin publicar]

## [1.2.0] - 2026-12 · Entrega 3: plataforma integrada

### Agregado
- `sqlserver/Dockerfile`: imagen propia de SQL Server a partir de la oficial
  `mcr.microsoft.com/mssql/server:2022-CU27-ubuntu-22.04`, con configuración fija y `HEALTHCHECK`.
- CircleCI (`.circleci/config.yml`) como segundo servicio de CI en la nube: construye, prueba y
  publica las imágenes `nexusqa-api` y `nexusqa-sqlserver` en GitHub Container Registry.
- `.travis.yml` con el mismo flujo para Travis CI.
- `codeship-services.yml` y `codeship-steps.yml` como referencia de CodeShip Pro (servicio retirado).
- `CHANGELOG.md` y tags de versión en GitHub.

### Cambiado
- Jenkinsfile: la etapa Build construye las imágenes de los **dos** servicios
  (`docker compose build api sqlserver`) y las etiqueta con el número de build, en lugar de
  descargar SQL Server con `docker compose pull` (observación de la Entrega 2).
- `docker-compose.yml`: el servicio `sqlserver` se construye desde `sqlserver/Dockerfile`
  (imagen `nexusqa-sqlserver:1.0.0`).

## [1.1.1] - 2026-11-21 · Correcciones del pipeline de Jenkins

### Corregido
- Jenkinsfile: la variable `URL` chocaba con la que usa el script de prueba; se renombra a
  `API_URL` (build #1 fallido → #2 verde). Commit `947f756`.
- Se revierte la prueba que rompía la conexión de la API con SQL Server (build #4 rojo → #5 verde).
  Commits `a4d7d86` y `3b1e1d2`.

## [1.1.0] - 2026-11-21 · Entrega 2: integración continua con Jenkins

### Agregado
- `Jenkinsfile` con etapas Checkout, Build y Test, bloque `post`, Poll SCM cada 2 minutos.
- Jenkins en Docker con Docker-in-Docker (`docker-compose.jenkins.yml`), imagen con plugins
  (`jenkins/Dockerfile`, `jenkins/plugins.txt`) y configuración como código (`jenkins/casc/jenkins.yaml`).
- Credenciales de SQL Server, JWT y cifrado en el almacén de Jenkins (`.env.jenkins.example`).
- Commits `0c39b74` y `17c95f6`.

## [1.0.0] - 2026-11-05 · Entrega 1: dos contenedores comunicados

### Agregado
- Dockerfile de la API .NET 10 en dos etapas (`QACopilot/Dockerfile`). Commit `cf1a350`.
- `docker-compose.yml` con API + SQL Server, red `red-nexusqa` y volumen `datos-sqlserver`. Commit `3cb18b8`.
- Migraciones de EF Core al arrancar cuando `Database:ApplyMigrations` es `true`. Commit `0c90bd2`.
- Prueba de ida y vuelta api → sqlserver (`scripts/prueba-nexusqa.sh` y `.ps1`). Commit `5a0895e`.
- Pipeline de GitHub Actions que construye y prueba los contenedores. Commit `f550e56`.

### Corregido
- `prueba-nexusqa.ps1` guardado en UTF-8 con BOM para que PowerShell muestre las tildes. Commit `f97560a`.

### Eliminado
- Ejemplo `entrega-docker` (Node + PostgreSQL) y su workflow; NexusQA queda como entrega principal. Commit `7d3540f`.

## [0.1.0] - 2026-11-05 · Proyecto base

### Agregado
- Primer commit de QA Copilot: API .NET, servicio de IA en Python y frontend. Commit `5c2fcf5`.

[Sin publicar]: https://github.com/rafaelruge/QA-COPITLOT/compare/v1.2.0...HEAD
[1.2.0]: https://github.com/rafaelruge/QA-COPITLOT/compare/v1.1.1...v1.2.0
[1.1.1]: https://github.com/rafaelruge/QA-COPITLOT/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/rafaelruge/QA-COPITLOT/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/rafaelruge/QA-COPITLOT/compare/v0.1.0...v1.0.0
[0.1.0]: https://github.com/rafaelruge/QA-COPITLOT/releases/tag/v0.1.0
