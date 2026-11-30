# Hallazgos de seguridad

Registro de hallazgos, riesgos aceptados y controles detectados durante la construcción del reto.
Cada hallazgo indica el estado y lo que cambiaría en AWS real.

| ID | Hallazgo | Severidad (local) | Estado |
|----|----------|-------------------|--------|
| SEC-01 | Floci persiste el estado de "AWS" sin cifrar en `.floci-data/` (contraseñas maestras de RDS, material de llaves KMS) | Media | Mitigado / riesgo aceptado |
| SEC-02 | Una contraseña de prueba quedó expuesta en una sesión con IA al volcar el directorio | Baja | Resuelto |
| SEC-03 | Montar `/var/run/docker.sock` en Floci equivale a dar root sobre el host | Media | Riesgo aceptado |
| SEC-04 | Instalación de Floci con `curl \| sh` (script remoto sin verificar) | Media | Descartado |
| SEC-05 | Defaults inseguros de la RDS emulada (`PubliclyAccessible=true`, `StorageEncrypted=false`, SG por defecto) | Baja | Resuelto en Terraform (DD-16) |
| SEC-06 | El tfstate guarda la contraseña de RDS generada con `random_password` | Media | Riesgo aceptado y mitigado (DD-15) |
| SEC-07 | Self-hosted runner de GitHub Actions en un repositorio público | Alta | Mitigado (DD-31) |
| SEC-08 | Llave privada de la CA local de Floci (`.floci-data/tls/floci-root-ca.key`) expuesta en una sesión con IA | Baja | Resuelto: estado regenerado |
| SEC-09 | Cadena de suministro de las GitHub Actions (caso Trivy, GHSA-69fq-xp46-6x23) | Alta | Mitigado (DD-21, DD-22, DD-29) |
| SEC-10 | Imagen de Traccar corría como root y con paquetes del SO desactualizados | Media | Resuelto (PR #1) |
| SEC-11 | CVEs del proveedor sin corrección propia (JRE y librerías Java de Traccar) | Media | Riesgo aceptado con fecha de revisión |
| SEC-12 | Credenciales del administrador de Traccar usadas por el simulador | Baja | Resuelto |

---

## SEC-01 · Estado del emulador sin cifrar

**Evidencia.** `.floci-data/rds-instances.json` guarda `masterPassword` en texto plano. `.floci-data/kms-keys.json` guarda el material de las llaves (`backingKeys`).

**Impacto.** Cualquier persona o proceso con lectura sobre el directorio del proyecto obtiene las credenciales de las bases emuladas.

**Mitigación aplicada.**
- El estado pasó a un volumen Docker nombrado (`floci-data`), fuera del árbol del repo (DD-03).
- `.floci-data/` sigue en `.gitignore` por si alguien vuelve al bind mount.
- El comando de volcado de archivos excluye `.floci-data/` y `.env`.
- El puerto de Floci solo escucha en `127.0.0.1`.

**En AWS real.** Las credenciales viven en Secrets Manager cifrado con KMS. El cifrado de RDS lo gestiona AWS y el material de KMS nunca sale del servicio.

## SEC-02 · Contraseña de prueba expuesta en sesión con IA

**Evidencia.** Al compartir un volcado del repositorio con un asistente de IA se incluyó `.floci-data/`, con la contraseña de la instancia de prueba `smoke-pg`.

**Respuesta.** La instancia era desechable y se eliminó. El comando de volcado se corrigió para excluir estado y secretos.

**Lección.** Antes de compartir contexto con una IA se excluyen el estado, los `.env` y el historial de Git. También va en la bitácora de IA.

**Recurrencia.** El volcado se repitió con el comando anterior (ver SEC-08). Respuesta definitiva: comando corregido en las notas y estado del emulador eliminado antes de la fase de Terraform.

## SEC-03 · Socket de Docker montado en Floci

**Evidencia.** `docker-compose.yml` monta `/var/run/docker.sock`. Floci lo necesita para levantar contenedores reales de RDS y ECS.

**Impacto.** Un contenedor con acceso al socket puede crear contenedores privilegiados y escapar al host.

**Mitigación.** La imagen está fijada por versión y digest (`floci/floci:2.4.0@sha256:5ee85db6…`), la UI está atada a loopback y el entorno es solo local.

**En AWS real.** No aplica: ECS y RDS son servicios gestionados.

## SEC-04 · Instalador remoto descartado

**Decisión.** No se usa `curl -fsSL https://floci.io/install.sh | sh`. Floci se levanta con Docker Compose versionado en el repositorio y la imagen fijada por digest.

**Razón.** Ejecutar un script remoto sin verificar es un riesgo de cadena de suministro. Además, no es reproducible para quien evalúa.

## SEC-05 · Defaults de la RDS emulada

**Evidencia.** `describe-db-instances` devuelve `PubliclyAccessible: true`, `StorageEncrypted: false`, `DeletionProtection: false` y el SG por defecto. El contenedor PostgreSQL inicia con autenticación `trust` para conexiones locales dentro del contenedor.

**Plan.** El módulo de Terraform fija explícitamente `publicly_accessible = false`, `storage_encrypted = true`, `deletion_protection = true` (en Prod) y un SG que solo admite tráfico desde el servicio de Traccar. Si Floci ignora alguno, se documenta, pero el código queda correcto para AWS real.

## SEC-06 · Secretos en el estado de Terraform

**Riesgo.** La contraseña de RDS se genera con `random_password`, así que queda en el tfstate.

**Decisión.** Se aceptó (DD-15): ninguna persona conoce ni escribe la contraseña, se guarda en Secrets Manager y ECS la inyecta con el campo `secrets`. La alternativa `manage_master_user_password` se descartó para no depender de una función que el emulador podría no soportar.

**Mitigación.** Bucket de estado por cuenta, privado, cifrado, con versionado y `BucketOwnerEnforced` (DD-07, DD-08). Los archivos de plan, que también pueden contener el valor, están en `.gitignore` y se borran tras el apply (DD-11).

**En AWS real.** `manage_master_user_password = true` con rotación automática, o el secreto creado fuera de Terraform y referenciado por ARN; estado cifrado con KMS.

## SEC-07 · Self-hosted runner en repositorio público

**Riesgo.** Un PR de un tercero podría ejecutar código arbitrario en la máquina del runner.

**Controles aplicados (DD-31).**
- Todo el CI de PR corre en runners efímeros de GitHub; el runner local solo recibe jobs de despliegue, rollback y backup (`push` a `main`, `workflow_dispatch` y `schedule`), nunca `pull_request`.
- "Require approval for all external contributors" activado.
- Label dedicado (`floci`) y usuario local sin sudo.
- El despliegue a Prod y el rollback exigen aprobación en el environment `production`, sin bypass de administradores.

**Riesgo residual.** Quien tenga permiso de escritura en el repo puede ejecutar código en la máquina. En AWS real se usarían runners efímeros (por ejemplo, en CodeBuild o en contenedores desechables) con rol OIDC de mínimo privilegio por ambiente.

## SEC-08 · Llave privada de la CA local de Floci

**Evidencia.** Al crear la primera RDS, Floci generó una CA local (`.floci-data/tls/floci-root-ca.crt` y `.key`) para los certificados TLS de RDS, válida para `127.0.0.1`, `localhost` y `172.27.0.2`. La llave privada se incluyó en un segundo volcado compartido con IA.

**Impacto.** Bajo mientras la CA no se instale como confiable en el sistema o en un navegador. Si se instalara, quien tenga la llave podría emitir certificados válidos para esos hosts.

**Respuesta.** Se eliminó `.floci-data/` y se reinició el emulador. El estado arranca vacío para la fase de Terraform y la CA se regenera.

**Regla.** La CA de Floci nunca se instala en el almacén de confianza del sistema.

## SEC-09 · Cadena de suministro de las GitHub Actions

**Contexto.** El CI usa actions de terceros (escáneres, setup de Terraform, build de imágenes). Una action corre dentro del runner con acceso a su sistema de archivos, a su memoria y a los tokens del workflow.

**Caso real (GHSA-69fq-xp46-6x23).** El 19 de marzo de 2026 un atacante con credenciales comprometidas publicó un binario malicioso de Trivy (v0.69.4) y reescribió 76 de los 77 tags de `aquasecurity/trivy-action` y todos los de `setup-trivy`. El código inyectado corría antes del escaneo legítimo, robaba secretos del runner (llaves SSH, credenciales de nube, tokens, archivos `.env`) y los enviaba cifrados a infraestructura del atacante. El pipeline seguía "en verde", así que no había señal visible.

**Matiz importante.** No bastaba con fijar por SHA: también quedaron afectados los pines a commits anteriores al 2025-04-09. El control correcto es fijar por SHA **a un commit verificado como seguro**, no a cualquier commit.

**Controles aplicados.**
- Todas las actions fijadas por SHA completo del commit, con la versión en un comentario (`@<sha> # v0.36.0`).
- Trivy se reemplazó por Syft + Grype por razones técnicas (DD-27), no por el incidente; el control contra ese riesgo es el pin por SHA.
- El binario de gitleaks se verifica con un SHA-256 fijado antes de ejecutarlo (DD-22).
- GitHub rechaza cualquier workflow con una action por tag ("Require actions to be pinned to a full-length commit SHA").
- `permissions: contents: read` en el CI: aunque una action se comprometa, el token no puede escribir en el repo ni publicar paquetes.
- El CI de PR no recibe secretos del repositorio.
- Dependabot (B3) propone las actualizaciones de SHA como PR, que pasan por el mismo CI y por revisión humana.

**Riesgo residual.** Un mantenedor comprometido puede publicar un commit malicioso nuevo; el pin evita la actualización silenciosa, pero la revisión de cada PR de Dependabot sigue siendo necesaria.

## SEC-10 · Imagen de Traccar como root

**Evidencia.** Checkov y hadolint marcaron en el PR #1 que la imagen corría como root, y Grype encontró paquetes del sistema operativo con versión corregida disponible.

**Respuesta.** Usuario de sistema `10001:10001`, permisos solo sobre `data/`, `logs/`, `override/` y `media/`, y `apk upgrade` en el build. Se verificó en ejecución que los contenedores de los tres ambientes corren como `10001:10001`. El bloqueo de la branch protection obligó a corregirlo antes del merge (DD-26).

## SEC-11 · Vulnerabilidades que solo puede corregir el proveedor

**Evidencia.** Después de parchar el sistema operativo, Grype seguía reportando CVEs HIGH en el JRE que trae la imagen oficial y en librerías Java empaquetadas por Traccar (commons-beanutils, jackson-core, snappy-java, guava, lz4-java).

**Decisión.** Se aceptan una por una en `.grype.yaml`, por CVE y por paquete, cada una con su razón y fecha de revisión (2026-12-31). No hay comodines: una vulnerabilidad nueva sí bloquea el PR. Dependabot vigila las nuevas versiones de la imagen base. La política de bloqueo está en DD-25.

**En AWS real.** Reconstruir el runtime con una imagen base endurecida (por ejemplo, Docker Hardened Images) y revisar las excepciones en cada release de Traccar.

## SEC-12 · Credenciales del administrador para el simulador

**Contexto.** El simulador (DD-41) necesita las credenciales del administrador de Traccar para crear el dispositivo por la API.

**Controles.** Se leen de `.env`, que está en `.gitignore`; `.env.example` solo trae las variables vacías y se revisó con `git diff --staged` antes del commit. gitleaks revisa todo el historial en cada PR.

**Registro abierto.** En Traccar el primer usuario registrado queda como administrador, así que el registro público debe estar cerrado. Verificado en los tres ambientes: `curl -s http://127.0.0.1:<puerto>/api/server | jq .registration` devuelve `false` en 8082, 8083 y 8084.

---

## Controles positivos registrados

- Imagen de Floci fijada por versión y digest, sin `latest`.
- Aislamiento por cuenta: Dev, UAT y Prod en "cuentas" de 12 dígitos distintas (verificado: un bucket de la cuenta Prod no es visible desde la cuenta Dev).
- Puertos publicados solo en `127.0.0.1`.
- Workflows con `permissions: contents: read` por defecto; solo el job que publica en GHCR pide `packages: write`.
- Ruleset de `main` sin bypass y environment `production` sin bypass de administradores.
- Backups con checksum SHA-256 verificado antes de restaurar, y restauración en una base aislada, nunca sobre Prod.
