---
name: initial-deployment
description: >-
  Use this skill when the user wants to deploy their app, put it live, ship it,
  make it available on the internet, get a public URL or a domain, or asks things
  like "cómo despliego", "cómo lo subo a internet", "cómo lo dejo público", "cómo
  lo dejo disponible", "qué necesito para desplegar", or "what do I need to deploy".
  It explains what they must request from the infra team in the #dev-infra Slack
  channel to get the app deployed to Cloud Run.
---

# Desplegar tu app

El equipo de infraestructura se encarga del despliegue. El usuario tiene que pedirlo en Slack con la información correcta para que el equipo pueda ayudarlo rápido.

## Descubre qué necesita la app

Revisa el código y arma la lista de lo que necesita la app para funcionar, por ejemplo:

- Una base de datos.
- Un bucket para guardar archivos.
- Si es interna (se accede por Twingate) o externa (con un dominio de fintoc.com o fintoc.dev).
- Permisos para BigQuery.
- Permisos para otros servicios de GCP.
- Secretos como claves o tokens, que el equipo también ayuda a configurar.

Dedúcelo del código; no le pidas estos detalles técnicos al usuario.

## Antes de pedirlo

Tres cosas bloquean el despliegue:

- **El repo tiene que vivir en la organización `fintoc-com`.** La identidad de GCP se ata al ID del repo en esa organización y los runners de Blacksmith solo corren en repos de ella; desde un repo personal el deploy nunca se configura.
- **El repo tiene que estar en la instalación de la GitHub App de Blacksmith**, que corre los jobs de GitHub Actions. Si los tests de sus PRs quedan en cola sin empezar, falta esto; pídelo en #dev-infra apenas se crea el repo, aunque todavía no quiera desplegar.
- **Si la app usa base de datos, el nombre del servicio no puede pasar de 15 caracteres.** GCP rechaza nombres de SA de más de 30. El repo puede conservar su nombre.

## Cómo pedirlo

Pídele al usuario que escriba en el canal de Slack **#dev-infra** para desplegar su app, comparta el repositorio y mencione esa lista. Entrégasela lista para copiar y pegar, junto con el ID del repo (`gh api repos/fintoc-com/<repo> --jq .id`) y estos pedidos:

- Los recursos de GCP de la app en underworld-tf, con el binding de Workload Identity para GitHub Actions (módulo `circleci/project-wif` con `github_repository_id`).
- Las variables del repo en GitHub (Settings → Secrets and variables → Actions → Variables): `GCP_WIF_PROVIDER`, `GCP_DEPLOYER_SA`, `GCP_PROJECT`, `GCP_REGION`, `AR_REPO`, `SERVICE_NAME`, `CR_BUILD_SA`, `CR_MIGRATE_JOB` y `CR_DOPPLER_SECRET`.
- Agregar el repo a la instalación de la GitHub App de Blacksmith, si todavía no está.
- Registrar la app en Hive como `github_actions_deploy`.

## Qué pasa después

El equipo crea los recursos en GCP y setea las variables del repo. Desde ahí, cada merge a `main` despliega solo con GitHub Actions (`test → build → migrate → deploy`, en `.github/workflows/deploy.yml`). Mientras `GCP_DEPLOYER_SA` no esté seteada, un merge a `main` solo corre los tests y se salta el deploy, así que es seguro durante el desarrollo.
