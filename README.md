# Vibe Template

Next.js (Pages Router) + Bun + PostgreSQL (en Docker) + Drizzle.

Creado por [Daniel Leal](https://github.com/daleal).

## Requisitos previos

0. Instala Bun: https://bun.sh/docs/installation

    ```sh
    curl -fsSL https://bun.com/install | bash

    echo -e '\nexport BUN_INSTALL="$HOME/.bun"\nexport PATH="$BUN_INSTALL/bin:$PATH"' >> ~/.zshrc

    source ~/.zshrc
    ```

1. Instala Docker (incluye Docker Compose): https://docs.docker.com/get-docker/

## Ejecutar en local (paso a paso)

0. Clona este repositorio y entra a la carpeta

1. Inicia Postgres (en Docker):

```bash
docker compose up
```

2. Ejecuta el script de setup:

```bash
./scripts/setup.sh
```

3. Inicia el servidor de desarrollo:

```bash
bun run dev
```

4. Abre la app:

http://localhost:3000. Para detenerlo: Ctrl+C.

## Opcional

- UI de base de datos (Drizzle Studio):

Drizzle Studio es una interfaz web local para ver tablas y datos que hay en tu aplicación. Requiere que Postgres esté corriendo (paso 1).

```bash
bun run db:studio
```

Al ejecutarlo, verás una URL en la terminal. Ábrela en tu navegador (normalmente https://local.drizzle.studio). Para detenerlo: Ctrl+C.

## Configuración

En un archivo `.env`, puedes agregar configuración extra.

- `DATABASE_URL` es opcional. Valor por defecto:

`postgresql://postgres:postgres@localhost:5432/postgres`

(Coincide con `compose.yaml`.)

## Despliegue

La app se despliega a Cloud Run con GitHub Actions. En cada PR corre `.github/workflows/ci.yml` (lint, build y `check:deploy`); cada merge a `main` corre `.github/workflows/deploy.yml`: `test → build → migrate → deploy`.

Los jobs corren en runners de Blacksmith, que solo toman repos agregados a la instalación de su GitHub App. **Al crear el repo desde la plantilla**, pide en **#dev-infra** que lo agreguen; si no, los tests de cada PR quedan en cola sin runner.

Una app nueva creada desde esta plantilla no despliega hasta que infraestructura la configure; mientras tanto, un merge a `main` solo corre los tests. Para habilitar el deploy, pide en **#dev-infra**:

1. Los recursos de GCP de la app en underworld-tf, con el binding de Workload Identity para GitHub Actions: módulo `circleci/project-wif` con `github_repository_id` (el ID sale de `gh api repos/fintoc-com/<repo> --jq .id`).
2. Las variables del repo en GitHub (Settings → Secrets and variables → Actions → Variables):

    | Variable | Valor |
    |---|---|
    | `GCP_WIF_PROVIDER` | Provider de Workload Identity de GitHub Actions |
    | `GCP_DEPLOYER_SA` | SA que despliega la app |
    | `GCP_PROJECT`, `GCP_REGION` | Proyecto y región de GCP |
    | `AR_REPO` | Repositorio de Artifact Registry |
    | `SERVICE_NAME` | Servicio de Cloud Run |
    | `CR_BUILD_SA` | SA de Cloud Build |
    | `CR_MIGRATE_JOB` | Job de Cloud Run que corre las migraciones |
    | `CR_DOPPLER_SECRET` | Secreto de Secret Manager con el blob de Doppler |

3. Registrar la app en Hive como `github_actions_deploy`, para que vea los deploys que le avisa `deploy.yml`.

Los jobs de GCP corren con `environment: production`: la SA solo acepta tokens de `main` con ese environment.
