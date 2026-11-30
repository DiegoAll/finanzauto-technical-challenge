# Decisiones de diseño

Registro de las decisiones técnicas del reto. En cada una se indica qué se decidió, por qué, y qué alternativas se descartaron cuando aplica. 
Índice

- Entorno local: DD-01 a DD-05
- Infraestructura como código: DD-06 a DD-13
- Aplicación y datos: DD-14 a DD-19
- Seguridad de la cadena de suministro: DD-20 a DD-23
- CI/CD: DD-24 a DD-31, DD-36 y DD-37
- Forma de trabajo: DD-32 a DD-35
- Operación de Prod: DD-38 a DD-42

---

## Entorno local

### DD-01 · Floci como AWS emulado, fijado por versión y digest
**Decisión.** `floci/floci:2.4.0@sha256:…` en `docker-compose.yml`.
**Por qué.** El reto exige costo cero y Floci levanta contenedores reales para ECS y PostgreSQL reales para RDS. El digest garantiza que todos ejecutan exactamente la misma imagen aunque alguien mueva el tag.
**Descartado.** El instalador `curl | sh` (SEC-04).

### DD-02 · Un ambiente por cuenta de AWS emulada
**Decisión.** Dev, UAT y Prod viven en cuentas distintas de Floci (111111111111, 222222222222 y 333333333333). La cuenta se elige con el `AWS_ACCESS_KEY_ID`.
**Por qué.** Es el equivalente local de la separación por cuentas que se usa en AWS (AWS Organizations): un error en Dev no puede tocar recursos de Prod porque no los ve.
**Descartado.** Un solo ambiente con prefijos en los nombres, donde todo comparte la misma cuenta y el aislamiento depende de la disciplina.

### DD-03 · Volumen nombrado para el estado de Floci
**Decisión.** Volumen Docker `floci-data` en lugar de una carpeta del repo montada como bind mount.
**Por qué.** El estado de Floci contiene la contraseña de RDS y la llave privada de su CA (SEC-01, SEC-08). Fuera del árbol del repo no se puede commitear ni volcar por accidente. El reinicio completo es `docker compose down -v`.

### DD-04 · Servicios expuestos solo en localhost
**Decisión.** El endpoint de Floci, su consola y los puertos publicados de las tareas ECS escuchan solo en `127.0.0.1`.
**Por qué.** Floci no exige autenticación real. En una red compartida, cualquiera podría crear o borrar recursos.

### DD-05 · Compose separado para validar Traccar sin el emulador
**Decisión.** `docker-compose.traccar.yml` levanta Traccar y PostgreSQL sin Floci.
**Por qué.** Permitió validar primero la imagen y la conexión a PostgreSQL, y aislar los problemas del emulador (riesgos a y b del reto).

---

## Infraestructura como código

### DD-06 · Terraform en lugar de OpenTofu
**Decisión.** Terraform 1.14.1 con el provider AWS `~> 6.0`.
**Por qué.** El reto acepta cualquiera de los dos. Se eligió la herramienta con la que se trabaja a diario. Las versiones quedan fijadas en `versions.tf` y en el lock file.

### DD-07 · Estado remoto en S3, un bucket por ambiente
**Decisión.** Backend S3 con configuración parcial (`-backend-config`) y `use_lockfile`. Hay un bucket de estado por cuenta: `avl-tfstate-<env>`.
**Por qué.** El estado de cada ambiente vive en su propia cuenta, igual que sus recursos, así que Dev no puede leer el estado de Prod. `use_lockfile` evita aplicaciones concurrentes sin necesitar DynamoDB.
**Descartado.** Estado local, que no se comparte y se pierde; y un único bucket para todo, que mezcla permisos.

### DD-08 · Bootstrap del estado como root separado
**Decisión.** `infra/bootstrap` crea los buckets de estado con estado local, un workspace por ambiente. Los buckets tienen `prevent_destroy`, versionado, cifrado, bloqueo de acceso público y `BucketOwnerEnforced`.
**Por qué.** Resuelve el problema del huevo y la gallina: el bucket que guarda el estado no puede depender de ese mismo estado. El versionado permite recuperar un estado corrupto.

### DD-09 · Un solo root con variables por ambiente
**Decisión.** `infra/environments` es el único root, con `envs/<env>.tfvars` y `envs/<env>.s3.tfbackend`.
**Por qué.** Es lo que pide el O2: el mismo código y solo cambian los valores. Las diferencias entre ambientes quedan visibles en tres archivos pequeños.
**Descartado.** Una carpeta por ambiente con código duplicado, que termina divergiendo; y los workspaces de Terraform, que comparten backend y credenciales y hacen fácil aplicar en el ambiente equivocado.

### DD-10 · Módulo `traccar-stack`
**Decisión.** Toda la plataforma (red, RDS, secreto, ECS, logs, IAM y backups) es un módulo que el root instancia una vez por ambiente.
**Por qué.** Un único punto de cambio. Las diferencias por ambiente entran como variables con validación.

### DD-11 · Plan guardado antes de aplicar
**Decisión.** `make tf-plan` guarda el plan (`-out=<env>.tfplan`) y `make tf-apply` aplica exactamente ese plan y luego lo borra.
**Por qué.** Lo que se aplica es lo que se revisó: si algo cambió entre el plan y el apply, Terraform lo rechaza. Los archivos de plan están en `.gitignore` porque pueden contener valores sensibles.

### DD-12 · Lock file solo en los roots
**Decisión.** `.terraform.lock.hcl` se commitea en `bootstrap` y `environments`, no en el módulo.
**Por qué.** El lock file lo resuelve el root que ejecuta Terraform. En un módulo se ignora y solo genera confusión.

### DD-13 · Makefile como interfaz única
**Decisión.** `make floci-up`, `make bootstrap-all`, `make tf-plan ENV=prod`, etc. `check-env` rechaza ambientes inválidos y cada target fija la cuenta correcta.
**Por qué.** Los comandos son reproducibles y se reduce el riesgo de apuntar a la cuenta equivocada. El README se resume en pocos comandos (O9).

---

## Aplicación y datos

### DD-14 · Traccar configurado solo con variables de entorno
**Decisión.** `CONFIG_USE_ENVIRONMENT_VARIABLES=true` y variables `DATABASE_*`. No hay `traccar.xml` con credenciales en la imagen.
**Por qué.** La misma imagen sirve en los tres ambientes sin recompilar (O4), y las credenciales nunca quedan dentro de la imagen.

### DD-15 · Contraseña de la base generada y entregada por Secrets Manager
**Decisión.** Terraform genera la contraseña (`random_password`) y la guarda en Secrets Manager. ECS la inyecta con el campo `secrets` de la task definition. El rol de ejecución solo puede leer su propio secreto.
**Por qué.** Ninguna persona conoce ni escribe la contraseña, y no aparece en el código ni en las variables visibles de la tarea. Se verificó que Floci soporta la inyección (riesgo b del reto resuelto).
**Riesgo aceptado.** El tfstate contiene la contraseña (SEC-06); por eso el bucket de estado es privado, cifrado y está en la cuenta del ambiente.

### DD-16 · Base de datos no expuesta
**Decisión.** RDS con `publicly_accessible = false`, almacenamiento cifrado y un security group que solo acepta el puerto 5432 desde el security group de la aplicación.
**Por qué.** La base solo es alcanzable desde Traccar.

### DD-17 · Dimensionamiento y protección por ambiente
**Decisión.** Prod tiene más CPU y memoria, `deletion_protection`, snapshot final, 7 días de backups automáticos, 30 días de logs y bucket de backups. Dev y UAT usan recursos mínimos, sin protección contra borrado.
**Por qué.** Proteger lo que usan los clientes sin pagar esa protección en ambientes de prueba.

### DD-18 · Puertos distintos por ambiente
**Decisión.** Prod 8082/5055, UAT 8083/5056, Dev 8084/5057.
**Por qué.** En Floci las tareas publican sus puertos en el mismo host, así que dos ambientes no pueden usar el mismo puerto. Es una concesión de la emulación: en AWS cada ambiente tendría su propio balanceador.

### DD-19 · Despliegue con corte breve y circuit breaker
**Decisión.** `deployment_minimum_healthy_percent = 0` con circuit breaker y rollback automático.
**Por qué.** Con un puerto fijo por ambiente no pueden coexistir dos tareas, así que hay un corte breve en cada despliegue. A cambio, ECS revierte solo si la nueva versión no queda sana. En AWS, con un balanceador, se usaría un rolling deploy sin corte.

---

## Seguridad de la cadena de suministro

### DD-20 · Imágenes fijadas por tag y digest
**Decisión.** Toda imagen base se referencia como `imagen:tag@sha256:…`.
**Por qué.** El tag documenta la versión; el digest garantiza el contenido. Dependabot actualiza ambos.

### DD-21 · Actions fijadas por SHA de commit verificado
**Decisión.** `uses: owner/action@<sha> # vX.Y.Z` en todos los workflows.
**Por qué.** Un tag se puede mover. En el incidente GHSA-69fq-xp46-6x23 se reescribieron 76 de 77 tags de trivy-action. El SHA debe ser de un commit verificado como seguro (SEC-09).
**Control de plataforma.** En Settings, Actions, General está activado "Require actions to be pinned to a full-length commit SHA": GitHub rechaza cualquier workflow que use una action por tag. La regla deja de depender de la disciplina de quien escribe el workflow.

### DD-22 · Binarios del CI verificados por checksum
**Decisión.** gitleaks se descarga y se compara con un SHA-256 fijado en el workflow antes de ejecutarlo.
**Por qué.** Si el archivo publicado cambia, el job falla en lugar de ejecutar código desconocido.

### DD-23 · Imágenes oficiales del proveedor
**Decisión.** `traccar/traccar` y `postgres` oficiales.
**Por qué.** Bitnami dejó de publicar imágenes gratuitas (pasaron a un catálogo de pago o a `bitnamilegacy`, sin actualizaciones). Docker Hardened Images queda registrado como mejora futura.

---

## CI/CD

### DD-24 · GitHub Actions en lugar de CodePipeline
**Decisión.** CI y CD en GitHub Actions.
**Por qué.** El reto pide GitHub Environments para la aprobación de Prod, y los pipelines quedan versionados junto al código, en el mismo repositorio que revisa el evaluador.

### DD-25 · Política de bloqueo del escaneo de vulnerabilidades
**Contexto.** El O3 pide que en cada PR se ejecuten formato y validación de la IaC, escaneo de seguridad de la IaC, construcción de la imagen y escaneo de vulnerabilidades, y que "si algo falla, no se puede fusionar".
**Interpretación.** "Si algo falla" se refiere a cualquiera de esos cuatro controles. El reto no define cuándo un escaneo de vulnerabilidades cuenta como fallido: no exige bloquear ante cualquier CVE ni fija un umbral. Esa política la define quien diseña el pipeline y debe poder justificarla.
**Opciones evaluadas.** Escaneo bloqueante con umbral por severidad, escaneo informativo (no bloqueante) o umbral distinto por capa.

**Decisión.** Escaneo bloqueante con umbral por severidad y solo sobre lo que tiene corrección:
- Grype falla con vulnerabilidades **HIGH o CRITICAL que tengan versión corregida** (`--fail-on high --only-fixed`).
- Lo que el equipo puede corregir se corrige, por ejemplo los paquetes del sistema operativo de la imagen.
- Lo que solo puede corregir el proveedor (dependencias internas de Traccar y su JRE, sin release que las arregle) se acepta en `.grype.yaml`, una por una y con su justificación. Dependabot vigila las nuevas versiones de la imagen base.

**Descartado.** Bloquear solo en CRITICAL, que baja la vara para que el pipeline pase; y bloquear ante cualquier CVE, que obliga a reconstruir el runtime de Traccar, queda fuera del alcance del reto y se registra como mejora para producción real.

### DD-26 · La branch protection hace cumplir el bloqueo
**Decisión.** `main` está protegida: exige PR, exige que pasen los cinco checks del CI, exige la rama actualizada y **no permite que nadie la salte, ni siquiera los administradores**.
**Por qué.** Los checks en rojo solo informan; sin protección, el botón de merge sigue habilitado. El dueño del repositorio es administrador, y sin la opción que impide saltar la regla podría fusionar igual. La protección se activó antes de corregir los hallazgos del primer PR, para que el bloqueo quedara demostrado sobre un caso real.
**Nota.** No se exigen aprobaciones de revisión porque hay un único contribuidor y GitHub no permite aprobar el propio PR.
**Implementación.** Ruleset `main-protection` (rulesets de GitHub, no la protección clásica):
- Enforcement `Active` y bypass list vacía.
- Target: rama por defecto (`main`).
- Restrict deletions y Block force pushes: el historial de `main` no se puede borrar ni reescribir.
- Require a pull request before merging, con 0 aprobaciones.
- Require status checks to pass, con "Require branches to be up to date before merging". Checks obligatorios: `Terraform fmt, validate and tflint`, `Checkov (Terraform and Dockerfile)`, `hadolint`, `Build, SBOM (Syft) and vulnerability scan (Grype)` y `gitleaks (full history)`.
- Cada check está amarrado a la fuente **GitHub Actions**: otra integración o una llamada a la API no puede marcarlo como exitoso con el mismo nombre.

**Evidencia.** PR #1 con 3 checks obligatorios en rojo y el botón de merge deshabilitado: "Merging is blocked due to failing merge requirements" (captura del 2026-11-27, antes de corregir los hallazgos).

### DD-27 · Syft + Grype en lugar de Trivy para la imagen
**Decisión.** Syft genera el SBOM (CycloneDX y syft-json) y Grype escanea ese SBOM. Checkov cubre la IaC y gitleaks los secretos.
**Por qué.** El SBOM queda como artefacto versionado de cada imagen y permite volver a escanear la imagen desplegada sin reconstruirla. Grype aporta EPSS y KEV para priorizar. Las bases de vulnerabilidades son equivalentes para esta imagen (ver `vuln-scanners.md`) y el reto permite cambiar herramientas por equivalentes explicando la razón.
**Lo que no motivó el cambio.** El incidente de Trivy. El control contra ese riesgo es fijar las actions por SHA (DD-21).

### DD-28 · Excepciones de Checkov justificadas
**Decisión.** Los hallazgos de Checkov que no aplican a un laboratorio emulado (Multi-AZ, KMS propio, replicación entre regiones, etc.) se excluyen en `.checkov.yaml`, cada uno con su razón, y quedan como riesgos para AWS real en el informe. Lo que se puede corregir sin costo se corrige.
**Por qué.** Triage en lugar de silenciar todo o de apagar el escáner.

### DD-29 · Workflow de CI de mínimo privilegio
**Decisión.** `permissions: contents: read`, `persist-credentials: false` en cada checkout, sin secretos en el CI de PR, y `concurrency` para cancelar corridas obsoletas.
**Por qué.** Aunque una action se comprometa, el token no puede escribir en el repositorio ni publicar paquetes.

### DD-30 · Pre-commit como capa local, el CI como control
**Decisión.** Hooks de pre-commit con los mismos chequeos del CI, más `no-commit-to-branch` y `detect-private-key`.
**Por qué.** Da retroalimentación en segundos. No reemplaza al CI porque se puede saltar con `--no-verify`.
**Ajustes.** Se quitó `detect-aws-credentials` porque comparaba los archivos con el `~/.aws/credentials` local y la clave de prueba "test" de Floci daba falsos positivos; gitleaks cubre los secretos reales. Se reemplazó `hadolint-docker`, que usa el tag mutable `latest`, por un hook local con versión fija.

### DD-31 · CI en runners de GitHub, despliegue en runner self-hosted, registro GHCR
**Decisión.**
- El **CI** (lint, escaneos, build y SBOM) y la construcción y publicación de la imagen corren en runners hospedados por GitHub (`runs-on: ubuntu-latest`): máquinas temporales que se crean para cada job y se destruyen al terminar.
- Solo los **jobs de despliegue** del CD corren en un runner self-hosted en la máquina local, la única que alcanza a Floci.
- La imagen se publica en GHCR con el SHA del commit como tag.

**Por qué.** Los runners hospedados son efímeros y aislados: el código de un PR nunca toca la máquina local. Se usa el runner self-hosted solo donde no hay alternativa, que es llegar al emulador, y con el mínimo de trabajo posible. GHCR es gratuito y está integrado con el repositorio.
**Environments.** `dev` y `uat` sin reglas. `production` con **Required reviewers** (el dueño del repositorio), "Prevent self-review" desactivado porque hay un único contribuidor, y **"Allow administrators to bypass" desactivado**: nadie despliega a Prod sin aprobación, ni siquiera un administrador. Es el mismo criterio que la bypass list vacía del ruleset (DD-26).
**Controles aplicados.** El runner (labels `self-hosted, Linux, X64, floci`) solo ejecuta jobs de despliegue disparados por push a `main`, `workflow_dispatch` o `schedule`, nunca por PRs; está activado "Require approval for all external contributors"; y corre con el usuario local, sin sudo (SEC-07).
**Paquete GHCR.** Quedó público porque hereda la visibilidad del repositorio. Es aceptable: la imagen no contiene secretos (DD-14) y el evaluador puede descargarla. En un proyecto real sería privado y el runner se autenticaría con `GITHUB_TOKEN`.
**Concurrencia.** `ci-<ref>` cancela corridas obsoletas de un PR. CD y Rollback comparten el grupo `cd` sin cancelación, para que nunca corran dos despliegues a la vez sobre el mismo estado. Backup tiene su propio grupo. Consecuencia práctica: un CD que queda esperando aprobación de Prod bloquea el grupo, así que se aprueba o se cancela antes de lanzar un rollback.

---

## Forma de trabajo

### DD-32 · Conventional Commits, commits pequeños y PRs
**Decisión.** Tipos `feat`, `fix`, `chore`, `build`, `ci`, `docs`, `style` y `refactor`. Desde la etapa 3, todo cambio entra por PR. Cuando una buena práctica mejora algo que ya funcionaba, va en un commit aparte.
**Por qué.** El historial cuenta cómo se construyó la solución y deja a la vista cada mejora.

### DD-33 · `.editorconfig`
**Decisión.** UTF-8, LF y salto de línea final en todos los archivos.
**Por qué.** Surgió de un problema real: el editor quitó el salto de línea final del Dockerfile y generó un commit duplicado. Desde entonces el formato se aplica automáticamente.

### DD-34 · Material confidencial fuera del repositorio
**Decisión.** El PDF del reto y las notas personales viven en una carpeta excluida por `.git/info/exclude`, nunca en `.gitignore` ni en el historial.
**Por qué.** El documento es de uso exclusivo del proceso de selección.

### DD-35 · Trunk-based con ramas cortas; promoción por artefacto, no por ramas
**Decisión.** `main` es la única rama de larga vida. Cada cambio sale de una rama corta (`feat/`, `fix/`, `ci/`…) que vive horas y entra por PR. Los ambientes no tienen rama propia: el merge a `main` despliega a Dev, y la **misma imagen** (tag = SHA del commit) se promueve a UAT y a Prod.
**Por qué.** Es el flujo que describe el reto: un artefacto por commit que viaja entre ambientes sin recompilarse. Con un único contribuidor, más ramas solo agregan merges sin aportar control: el control lo dan el CI obligatorio, la branch protection y la aprobación manual de Prod.
**Descartado.** GitFlow (`develop`, `release/*`, `hotfix/*`), pensado para software con versiones publicadas y varios equipos, que aquí agrega ceremonia. Ramas por ambiente (`dev`, `uat`, `prod`), que obligan a recompilar o a mezclar código por ambiente y rompen el principio de "la misma imagen hasta Prod".

### DD-36 · El servicio ECS se recrea con cada task definition nueva (concesión del emulador)
**Hallazgo.** En el primer CD, Dev y UAT terminaron en verde pero seguían ejecutando la imagen anterior. Terraform registró la revisión nueva de la task definition, pero Floci acepta `UpdateService` y no aplica el cambio: el servicio sigue en la revisión anterior, incluso con `--force-new-deployment`, y al detener la tarea la vuelve a levantar con la imagen vieja.
**Decisión.** `lifecycle { replace_triggered_by = [aws_ecs_task_definition.app] }` en el servicio: cada task definition nueva recrea el servicio, así que cada despliegue y cada rollback cambian de verdad lo que corre. Todo queda en Terraform, sin comandos manuales en el pipeline.
**Costo.** Un corte breve en cada despliegue, ya aceptado en DD-19.
**En AWS real.** Se elimina el bloque: ECS reemplaza las tareas solo, con un rolling deploy.

### DD-37 · El smoke test verifica la versión desplegada, no solo la disponibilidad
**Hallazgo.** El primer smoke test comprobaba que ECS tuviera una sola deployment con las tareas corriendo y que `/api/server` respondiera. Con la limitación de DD-36 eso daba un falso positivo: respondía la versión anterior. Se detectó antes de aprobar Prod, revisando qué imagen ejecutaban los contenedores, y el despliegue a Prod se rechazó en la compuerta manual.
**Decisión.** `make smoke` exige que **todas** las tareas en estado RUNNING usen exactamente la task definition que Terraform acaba de aplicar (`terraform output task_definition_arn`), y solo entonces consulta `/api/server`. Si en 5 minutos no se cumple, el despliegue falla.
**Lección.** Un smoke test de despliegue debe comprobar **qué versión** responde, no solo **si algo** responde.

---

## Operación de Prod

### DD-38 · Observabilidad con CloudWatch, SNS y SQS, alimentada por un probe
**Decisión.**
- Logs de Traccar en CloudWatch Logs (`/ecs/avl-traccar-<env>`, driver `awslogs`).
- `monitoring.tf` crea, por ambiente: un tópico SNS de alertas, una cola SQS suscrita (con política que solo acepta mensajes de ese tópico), tres alarmas (disponibilidad, errores y CPU) con acciones de alarma y de recuperación, y un dashboard con cinco métricas.
- `scripts/probe.sh` mide desde fuera: `GET /api/server` (disponibilidad, latencia y errores HTTP) y `docker stats` del contenedor (CPU y memoria). Publica las métricas en el namespace `AVL/Traccar`. `make probe-loop` lo repite cada 15 s.
- `make status` muestra las últimas métricas y el estado de cada alarma; `make alerts` lee las notificaciones que llegaron a la cola.

**Por qué.** Cubre lo que pide el O6 (logs, disponibilidad, errores y recursos, y una alerta probada) solo con servicios de AWS, definidos en Terraform y sin herramientas extra. La cola SQS hace de bandeja verificable: demuestra que la alerta salió y llegó.
**Concesión del emulador.** Floci no evalúa las alarmas (FL-09). El probe calcula el resultado y fija el estado con `set-alarm-state` solo cuando cambia; la transición dispara la acción SNS de verdad. En AWS real ese paso sobra.
**Prueba.** En una prueba controlada en Prod, con Traccar sin responder, la alarma de disponibilidad pasó a ALARM y la notificación llegó a SQS; al restablecerlo volvió a OK con su notificación (45 s entre ambas transiciones).
**Descartado.** Prometheus y Grafana: más contenedores que operar, fuera del modelo de AWS que pide el reto. En AWS real se sumaría Container Insights y una alarma sobre el balanceador.

### DD-39 · Rollback como redespliegue de una imagen ya publicada
**Decisión.** Workflow `rollback.yml` (`workflow_dispatch`) que recibe el SHA completo (40 caracteres, validado) de una versión anterior y llama al mismo `deploy.yml` del CD, con la misma aprobación de `production` y el mismo smoke test. No reconstruye nada: la imagen `traccar:<sha>` ya existe en GHCR.
**Por qué.** Con imágenes inmutables por commit, volver atrás es solo apuntar Terraform a otro tag. Usar el mismo camino que el despliegue normal evita un procedimiento de emergencia que nunca se ensaya.
**Medición.** 1 min 7 s de tiempo técnico tras la aprobación (plan 40 s, apply 4 s, smoke 16 s), probado en ambos sentidos (Prod a `6de0666` y de vuelta a `1eef9f3`). El O7 pide menos de 5 min.
**Descartado.** `git revert` y un CD completo: reconstruye la imagen y pasa por Dev y UAT, mucho más lento cuando Prod está caído.

### DD-40 · Backup lógico a S3 con restauración probada
**Decisión.**
- `scripts/backup.sh` hace `pg_dump -Fc` de la base de Prod desde un contenedor `postgres:16-alpine` en la red `avl`, con la contraseña leída de Secrets Manager. Sube a `s3://avl-traccar-prod-backups/traccar/` el dump, su SHA-256 y los conteos de filas del momento.
- `scripts/restore-test.sh` descarga el último backup, verifica el checksum, lo restaura en un PostgreSQL temporal aislado (no en Prod) y compara los conteos (tablas, `tc_users`, `tc_devices`, `tc_positions`). Falla si alguno difiere.
- `backup.yml` corre todos los días a las 06:17 UTC en el runner self-hosted, y también a mano.

**Por qué.** Un backup que no se ha restaurado no es un backup. La comparación de conteos convierte "se restauró" en algo verificable. El bucket ya tenía versionado, cifrado, bloqueo público y ciclo de vida (DD-17).
**Evidencia.** Con el simulador (DD-41): 50 tablas, 1 usuario, 1 dispositivo y 60 posiciones, idénticos en el backup y en la base restaurada.
**Complementa.** Los backups automáticos de RDS (7 días en Prod). El dump lógico es portable y se puede restaurar en otra instancia o cuenta.

### DD-41 · Simulador GPS con el protocolo OsmAnd (B1)
**Decisión.** `scripts/gps-simulator.sh` (`make simulate ENV=<env>`) crea el dispositivo `fz-sim-001` por la API de Traccar si no existe y envía N posiciones OsmAnd por HTTP al puerto GPS del ambiente, en un recorrido circular en Medellín. Las credenciales del administrador se leen de `.env` (no versionado); `.env.example` solo trae las variables vacías.
**Por qué.** OsmAnd es el protocolo más simple que Traccar acepta (un GET con parámetros), sin dependencias extra. Además, genera datos reales para probar el backup y la restauración con algo más que tablas vacías.

### DD-42 · Dependabot para imágenes, Terraform y Actions (B3)
**Decisión.** `.github/dependabot.yml` vigila `docker` (Dockerfile de Traccar), `terraform` (los roots y el módulo) y `github-actions`, con las actions agrupadas en un solo PR. Prefijos `build(deps)` y `ci(deps)` para respetar Conventional Commits.
**Por qué.** Mantiene los pines de DD-20 y DD-21 al día sin perder el control: cada PR de Dependabot pasa por el mismo CI y la misma branch protection.
