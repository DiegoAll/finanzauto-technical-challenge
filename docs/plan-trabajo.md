# Plan de trabajo · finanzauto-technical-challenge

Seguimiento de etapas, entregables y commits. Estado al 29 nov 2026.

| # | Etapa | Estado | Tiempo real |
|---|-------|--------|-------------|
| 1 | Preparar el entorno | ✅ Terminada | _anotar_ |
| 2 | Infraestructura como código | ✅ Terminada | _anotar_ |
| 3 | Pipelines de CI y CD | ✅ Terminada | _anotar_ |
| 4 | Operación de Prod | ✅ Terminada | _anotar_ |
| 5 | Documentar y grabar | ⏳ En curso | |

---

## 1. Preparar el entorno ✅

Docker, Floci y Traccar con PostgreSQL en local.

**Hecho**
- [x] Prerrequisitos verificados (Docker 29.1.2, Compose v5.0.0, AWS CLI 2.24.16, Terraform 1.14.1, jq 1.6)
- [x] Floci fijado por versión y digest (`floci/floci:2.4.0@sha256:5ee85db6…`)
- [x] Estado de Floci en volumen con nombre (`floci-data`), fuera del repo
- [x] Puertos solo en `127.0.0.1`
- [x] Prueba de aislamiento entre cuentas (Dev 111…, UAT 222…, Prod 333…)
- [x] Prueba de RDS (PostgreSQL 16.3 real levantado por Floci)
- [x] Prueba de persistencia tras reinicio de Floci
- [x] Reinicio de Floci desde cero (estado limpio para Terraform)
- [x] `.env` y `.env.example` homologados
- [x] Imagen de Traccar 6.17.0 fijada por digest, configurada solo por variables de entorno
- [x] Traccar + PostgreSQL en compose local: `/api/server` responde, tablas `tc_*` en PostgreSQL, UI en `localhost:8082`
- [x] `.editorconfig` para evitar diffs fantasma

**Commits**

| Rama | Commit | Mensaje |
|------|--------|---------|
| `chore/local-floci-environment` | `7393baa` | chore(git): ignore local emulator state, terraform artifacts and env files |
| | `842ffa9` | chore(local): add floci emulator pinned by digest with named state volume |
| | `1d569a8` | chore(local): add env example for floci endpoint |
| `feat/traccar-image` | `8594251` | build(traccar): add traccar image configured via environment variables |
| | `9080a4c` | chore(local): add traccar and postgres compose for local validation |
| | `9bfbd1e` | build(traccar): pin base image by digest |
| | `d92f57b` | build(traccar): pin base image by digest _(duplicado accidental: quitó el newline final)_ |
| `chore/editorconfig` | `61c328a` | chore: add editorconfig to enforce consistent line endings |
| | `38e6212` | style(traccar): restore trailing newline in Dockerfile |

**Quedó pendiente para otras etapas (resuelto)**
- [x] Imagen corría como root: corregido cuando lo marcó el CI (`789c354`, PR #1)
- [x] Conexión de Traccar a la RDS de Floci: probada en la etapa 2 con ECS

---

## 2. Infraestructura como código ✅

Terraform para Dev, UAT y Prod con estado separado.

- [x] **Bootstrap** (`feat/iac-bootstrap`): buckets `avl-tfstate-<env>` con versionado, cifrado, bloqueo público y `prevent_destroy`
- [x] Proveedor AWS `~> 6.0` (v6.74.0) configurado contra Floci, sin credenciales en el código
- [x] `Makefile` con flujo de plan guardado: `make bootstrap-plan ENV=<env>` y luego `make bootstrap-apply ENV=<env>`
- [x] Buckets creados en las tres cuentas y aislamiento verificado (cada cuenta ve solo su bucket)

**Commits 2.1**

| Rama | Commit | Mensaje |
|------|--------|---------|
| `feat/iac-bootstrap` | `0f7d36a` | feat(iac): add state bootstrap with per-environment tfstate buckets |
| | `a7dbc88` | build: add makefile targets for floci and state bootstrap |
| | `6baea8e` | chore(git): ignore terraform plan files |
| | `0ae6bd7` | build(make): split bootstrap into plan and apply using a saved plan file |

- [x] Documentación de ECS en Floci revisada: red de tareas, publicación de puertos, logs `awslogs`, despliegues
- [x] Floci configurado para ECS: `FLOCI_SERVICES_ECS_DOCKER_NETWORK=avl` y `FLOCI_SERVICES_ECS_PUBLISH_AWSVPC_PORTS_TO_HOST=true`
- [x] **Módulo** `infra/modules/traccar-stack/` (22 recursos): RDS, secreto, IAM mínimo privilegio, cluster/servicio/task ECS, log group, bucket de backups
- [x] **Raíz única** `infra/environments/`: mismo código, `envs/<env>.tfvars` + `envs/<env>.s3.tfbackend`
- [x] Makefile: `make tf-plan ENV=<env>` y luego `make tf-apply ENV=<env>` (plan guardado), `make tf-output`
- [x] **Prod aplicado primero** (22 recursos), luego UAT y Dev (17 cada uno, sin backups)
- [x] Prod se diferencia: más CPU/memoria, `db.t3.small`, backups RDS 7 días, `deletion_protection`, snapshot final, logs 30 días, bucket de backups
- [x] Los tres ambientes responden: Prod `:8082`, UAT `:8083`, Dev `:8084`, todos con `6.17.0`

**Evidencia en Prod (para el video y la sustentación)**
- `/api/server` responde `6.17.0`; servicio ECS `ACTIVE`, 1/1 tareas
- `DATABASE_PASSWORD` presente en el contenedor (inyectada por ECS desde Secrets Manager)
- Tablas `tc_*` en la RDS de Prod (`psql` desde la red `avl` con la contraseña de Secrets Manager)
- Logs de Traccar en CloudWatch (`aws logs tail /ecs/avl-traccar-prod`)
- Puerto OsmAnd `5055` publicado (400 al abrirlo en el navegador: esperado)

**Commits 2.3 / 2.4** (`feat/iac-traccar-module`)

| Commit | Mensaje |
|--------|---------|
| `ae3a457` | chore(local): enable ecs task networking and host port publishing in floci |
| `cd9ed94` | feat(iac): add traccar-stack module with rds, ecs, secrets, logs and backups |
| `4aa971f` | feat(iac): add environments root config with per-env tfvars and state backends |
| `c16f61f` | build(make): add terraform plan, apply and output targets for environments |
| `f07e7b8` | Merge branch 'feat/iac-traccar-module' |

**Requisitos que cubre:** O1, O2, O5

---

## 3. Pipelines de CI y CD ✅

- [x] CI en cada PR: `terraform fmt`/`validate`, tflint, Checkov, hadolint, build, SBOM con Syft, escaneo con Grype, gitleaks (PR #1)
      Trivy reemplazado por Syft + Grype (DD-27)
- [x] Branch protection en `main`: ruleset `main-protection`, 5 checks obligatorios amarrados a GitHub Actions, sin bypass (DD-26)
- [x] Actions fijadas por SHA, exigido también a nivel de plataforma ("Require actions to be pinned to a full-length commit SHA", DD-21)
- [x] Imagen publicada en GHCR con tag = SHA del commit (PR #2), escaneada otra vez antes del push y con SBOM como artefacto
- [x] Self-hosted runner endurecido: solo jobs de despliegue, solo `push` a main y `workflow_dispatch`, aprobación obligatoria para contribuidores externos (DD-31)
- [x] CD: Dev automático, luego UAT y Prod con aprobación (GitHub Environments, sin bypass de administradores) (PR #2)
- [x] Root en la imagen corregido cuando lo marcó el CI: usuario 10001 y paquetes del SO parchados (PR #1)
- [x] Bonus B2: smoke test después de cada despliegue, que verifica la task definition en ejecución (PR #2 y PR #3, DD-37)
- [x] Despliegue real en Floci: el servicio se recrea con cada task definition nueva (PR #3, DD-36, FL-01)
- [x] Bonus B3: Dependabot (Docker, Terraform, Actions agrupadas; DD-42)

**Evidencia (capturas para el video)**
- PR #1 bloqueado: 3 checks obligatorios en rojo, "Merging is blocked"
- PR #1 en verde: 5 checks y merge habilitado
- CD #1: Prod rechazado en la compuerta manual (falso positivo del smoke test detectado a tiempo)
- CD #2: Dev, UAT y Prod en verde con la misma imagen `traccar:6de0666…`, usuario `10001:10001`
- Panel de Deployments (production, uat, dev) y paquete en GHCR

**Commits**

| PR | Rama | Commit | Mensaje |
|----|------|--------|---------|
| #1 | `ci/pull-request-checks` | `5c72a11` | ci: add pull request checks for iac, dockerfile, image and secrets |
| | | `3af96b0` | build(lint): add tflint config with terraform and aws rulesets |
| | | `8e43483` | style(local): add trailing newline to docker-compose.yml |
| | | `789c354` | fix(traccar): run as non-root user with patched os packages |
| | | `0f5942d` | fix(iac): enable rds minor upgrades, snapshot tags and multipart cleanup |
| | | `ecedf2e` | chore(security): add checkov config with justified skips |
| | | `4bbe993` | chore(security): accept upstream traccar vulnerabilities with justification |
| | | `ac65b07` | Merge pull request #1 |
| #2 | `ci/cd-pipeline` | `879e6ef` | build(make): add image override and smoke test target |
| | | `6ebfabc` | ci: add cd pipeline with image promotion and prod approval |
| | | `51f4405` | Merge pull request #2 |
| #3 | `fix/ecs-rollout` | `123e823` | fix(iac): recreate ecs service on new task definition for floci |
| | | `c1e8bdb` | fix(make): verify running task definition in smoke test |
| | | `6de0666` | Merge pull request #3 |

**Requisitos que cubre:** O3, O4, B2, B3

---

## 4. Operación de Prod ✅

Observabilidad, rollback, backups y simulador.

- [x] HEALTHCHECK con el puerto de cada ambiente (`${WEB_PORT:-8082}`): Dev y UAT ya salen `healthy` (PR #4)
- [x] Usuario administrador creado en Prod (credenciales en `.env`, no versionado)
- [x] Registro abierto desactivado en los tres ambientes, verificado con `/api/server` (SEC-12)
- [x] Logs de Traccar en CloudWatch Logs (`/ecs/avl-traccar-<env>`)
- [x] Vista con disponibilidad, errores y recursos: dashboard de CloudWatch + `make status` (DD-38)
- [x] Alerta disparada en prueba controlada: de OK a ALARM a las 05:52:33 y de vuelta a OK a las 05:53:18, ambas en SQS (DD-38, FL-09)
- [x] Rollback de Prod con workflow: 1 min 7 s técnico, probado en ambos sentidos (`6de0666` ↔ `1eef9f3`) (DD-39)
- [x] Backup de Prod a S3 con checksum y conteos; workflow diario 06:17 UTC (DD-40)
- [x] Restauración probada en base aislada: 50 tablas, 1 usuario, 1 dispositivo, 60 posiciones, todo OK (DD-40)
- [x] Bonus B1: simulador GPS OsmAnd, 60/60 posiciones con HTTP 200 en Prod (PR #7, DD-41)
- [x] CD #6 (`ee0be0b`): build 1m43s, Dev 1m6s, UAT 1m8s, Prod 1m11s (total 19m22s incluye la espera de aprobación)

**Evidencia (capturas para el video)**
- Workflow de rollback, tabla de versiones y log del smoke test
- Salida de backup y restore-test con datos del simulador
- `make probe-loop` con las transiciones, `make status` en ALARM y `make alerts` con las notificaciones
- Traccar con "Vehiculo simulado" y su ruta
- CD #6 con Prod esperando aprobación y luego en verde

**PRs**

| PR | Rama | Contenido |
|----|------|-----------|
| #4 | `fix/traccar-healthcheck` | `9f11939` HEALTHCHECK con `WEB_PORT`, `72d7cdc` Dependabot, `8d3b264` rollback; merge `1eef9f3` |
| #5 | `feat/prod-backup` | `200a89b` scripts, `8ba2854` workflow diario, `aaed9f0` targets; merge `39de723` |
| #6 | `feat/observability` | `fc028b9` IaC, `a6f4b17` skip Checkov, `16b76e6` scripts, `e8fddb3` targets; merge `7088906` |
| #7 | `feat/gps-simulator` | `71df8e2` simulador, `969696e` target `simulate`; merge `ee0be0b` |

**Requisitos que cubre:** O6, O7, O8, B1

---

## 5. Documentar y grabar ⏳

- [x] Diagramas de arquitectura y del pipeline (fases, procesos y actividades) en Mermaid dentro del README
- [x] README con acordeones: ejecución, arquitectura, pipeline, operación, trazabilidad de requisitos, seguridad y paso a AWS real
- [x] `docs/bitacora-ia.md`: herramientas, prompts, errores de la IA detectados y verificaciones
- [x] `docs/informe.md` (máx. 2 páginas)
- [x] Decisiones, hallazgos de Floci y de seguridad, escáneres y referencias actualizados
- [x] Política final del escaneo de vulnerabilidades (DD-25)
- [x] `AGENTS.md` y `CLAUDE.md` con las reglas del repositorio
- [ ] Video ≤10 min con cámara: CI/CD con aprobación, rollback, backup y restauración, alerta, simulador
- [ ] Enlace del video en el README
- [ ] `.pre-commit-config.yaml` (rama propia, al final)
- [ ] Actualizar la descripción del repo (dice "Terraform/OpenTofu")
- ~~Personalizar la interfaz de Traccar con `override/`~~: descartado por tiempo

**Requisitos que cubre:** O9

---

## Notas para el informe y la bitácora

**Errores de la IA detectados**
- Gemini: compose fuera del repo, `floci/floci:latest`, aislamiento por cuenta incompleto, omitió el riesgo del socket.
- Claude: comando con `...` literal (`...: command not found`).
- Claude: `git diff` y `git commit` en el mismo bloque: commit duplicado.
- Claude: smoke test con falso positivo; HEALTHCHECK con puerto fijo; hooks de pre-commit mal elegidos; afirmaciones sin verificar (detalle en `bitacora-ia.md`).

**Diferencias Floci vs AWS real**
- IAM no se aplica (`policy enforcement disabled`)
- TLS desactivado (HTTP plano)
- Estado del emulador sin cifrar (contraseñas, material KMS)
- Borrar una RDS no elimina su volumen de datos (`floci-aws-rds-*`)
- La consola web solo ve la cuenta por defecto `000000000000`
- `UpdateService` no aplica una task definition nueva (FL-01, detalle en `hallazgos-floci.md`)
- CloudWatch no evalúa alarmas; el probe fija el estado (FL-09)

**Calidad del repositorio**
- Un editor guardó el Dockerfile sin salto de línea final y generó un commit "fantasma" duplicado (`d92f57b`). No se reescribió main: se corrigió hacia adelante y se agregó `.editorconfig` (`61c328a`).
- El `.editorconfig` demostró su valor de inmediato: al editar `.gitignore` en `feat/iac-bootstrap`, el salto de línea final que faltaba desde el primer commit se corrigió solo (`6baea8e`).
- Lección: los problemas de formato se previenen con configuración versionada, no con disciplina manual. Complemento futuro: validarlo en CI.
- Bootstrap evolucionó en dos commits: primero funcional (`apply` directo), después endurecido con plan guardado (`-out`), que es la base del flujo de aprobación del CD.

**Decisiones de IaC**
- `.terraform.lock.hcl` solo se versiona en configuraciones raíz (`infra/bootstrap/`, `infra/environments/`), no en módulos (`infra/modules/traccar-stack/`).
  - El módulo declara rangos de versiones (`aws ~> 6.0`); la raíz que lo usa fija la versión exacta y sus hashes (`aws 6.74.0`).
  - Al inicializar `infra/environments`, Terraform resuelve proveedores para todo el árbol y escribe un único lock ahí; un lock dentro del módulo se ignora.
  - Commitearlo en el módulo daría una falsa sensación de versiones fijadas y podría divergir del lock real.
  - Analogía: una librería declara rangos; la aplicación que la consume tiene el lockfile.
- El `terraform init -backend=false` en el módulo es solo para validar; su `.terraform/` y su lock se borran.

**Resultados clave de la etapa 2**
- **Riesgo (b) del PDF resuelto sin plan B:** Floci sí inyecta el campo `secrets` de la task definition. El interruptor `inject_db_password_as_env` queda en `false`.
- **Riesgo (a) del PDF resuelto:** Traccar en ECS llega a la RDS por el proxy de Floci en la red `avl` (`172.27.0.2:7001/7002/7003`).
- `engine_version = "16"` aceptado por la RDS de Floci.
- Puertos por ambiente (Prod 8082/5055, UAT 8083/5056, Dev 8084/5057) vía `WEB_PORT`/`OSMAND_PORT` de Traccar: `containerPort = hostPort` (válido en AWS real) sin choques en local. Concesión de la emulación: en AWS real cada cuenta podría usar 8082.
- `minimum_healthy_percent = 0`: con puertos estables solo una tarea a la vez tiene el puerto, así que hay un corte breve en despliegues y rollbacks (documentado; sigue muy por debajo de 5 min).
- Raíz única `infra/environments/` en lugar de una carpeta por ambiente: "un solo código" literal, sin `main.tf` duplicados que se desincronicen. Nombre `environments` elegido sobre `live` por claridad.
- VPC por defecto: en AWS real, la mejora es una VPC dedicada con subredes privadas.

**Riesgos y decisiones**
- Primer usuario registrado en Traccar queda como admin: se creó el admin al desplegar Prod y el registro quedó cerrado
- Pipelines en GitHub Actions, no CodePipeline (el reto exige GitHub Environments)
- Bitnami descartado (versionado de pago); Docker Hardened Images como mejora futura
- Socket de Docker montado en Floci = root sobre el host (riesgo aceptado)
