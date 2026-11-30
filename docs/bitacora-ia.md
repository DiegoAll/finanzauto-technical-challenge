# Bitácora de uso de IA

Registro de cómo se usó la IA en el reto: qué herramientas, para qué, qué se le pidió, qué errores cometió y cómo se verificó el resultado. El criterio fue usar la IA como par de trabajo, con todo resultado verificado contra el sistema real antes de commitearlo.

## Herramientas

| Herramienta | Uso |
|---|---|
| Claude (Anthropic) | Asistente principal: diseño de la solución, Terraform, workflows, scripts, revisión de seguridad y documentación |
| Gemini (Google) | Exploración inicial del entorno local con Floci y Docker Compose |

Las decisiones finales, la ejecución de cada comando y la revisión de cada diff quedaron del lado humano. Ningún cambio entró a `main` sin pasar por un PR con los cinco checks del CI.

## Forma de trabajo

- **Primero el análisis, después el archivo.** Antes de generar código se discutía el enfoque y sus alternativas; varias decisiones de diseño salieron de esas discusiones (DD-25, DD-35).
- **Entregas como parche.** El código llegaba como parche (`git apply`), para revisar el diff completo antes de cada commit.
- **Diff y commit en bloques separados.** Surgió del error 8.
- **Verificar contra el sistema real.** Cada resultado se comprobó en Floci, en GitHub Actions o con `docker`, nunca solo con la explicación de la IA.
- **Contexto sin secretos.** Antes de compartir archivos con la IA se excluyen el estado del emulador, `.env` y el historial de Git (SEC-02, SEC-08).

## Prompts representativos

Resumidos; la conversación real fue iterativa.

1. "Verifica si Floci aísla los recursos por cuenta usando el `AWS_ACCESS_KEY_ID` y diseña una prueba que lo demuestre."
2. "Crea un módulo de Terraform para Traccar en ECS con RDS PostgreSQL, el secreto en Secrets Manager y mínimo privilegio en IAM; un solo root con variables por ambiente."
3. "Diseña el CI de PR con validación de Terraform, Checkov, hadolint, build con SBOM y escaneo de vulnerabilidades. Compara Trivy con Syft y Grype antes de elegir."
4. "El reto dice que si algo falla no se puede fusionar. Analicemos qué significa que un escaneo falle antes de hacer commits."
5. "Dev quedó en verde pero corre la imagen anterior. ¿Por qué el smoke test no lo detectó?"
6. "Diseña un rollback de Prod en menos de 5 minutos que no reconstruya la imagen y use la misma aprobación."
7. "Antes de construir la observabilidad, prueba qué soporta Floci de CloudWatch, SNS y SQS."
8. "Haz un backup de la base de Prod a S3 y una restauración que se pueda verificar, no solo ejecutar."
9. "Escribe un simulador GPS con el protocolo OsmAnd que cree el dispositivo si no existe."
10. "Arma una tabla de trazabilidad de cada requisito con su commit, su evidencia y su puntaje."

## Errores de la IA detectados y corregidos

De mayor a menor impacto. Cada entrada indica qué propuso la IA, cómo se detectó el problema y qué se hizo.

### Alto impacto

#### 1. Smoke test con falso positivo en el primer CD
- **IA:** escribió `make smoke`, que verificaba una sola deployment con las tareas corriendo y `/api/server` respondiendo.
- **Falla:** Dev y UAT quedaron en verde, pero seguían ejecutando la imagen anterior. Floci no aplica una task definition nueva a un servicio existente (DD-36), y el smoke test no comprobaba qué versión respondía.
- **Detección:** el responsable preguntó por qué no había fallado la descarga desde GHCR, que se esperaba privada. `docker ps` mostró contenedores de 15 horas con la imagen vieja.
- **Corrección:** se rechazó Prod en la compuerta manual, se aplicó `replace_triggered_by` (DD-36) y el smoke test ahora compara la task definition en ejecución con la desplegada (DD-37).

#### 2. Comando con `...` literal que expuso secretos
- **IA:** entregó un comando para volcar el contenido del proyecto con un `...` sin reemplazar.
- **Falla:** el volcado incluyó `.floci-data`, con la contraseña de RDS y la llave privada de la CA de Floci (SEC-02, SEC-08).
- **Detección:** el responsable revisó la salida antes de seguir.
- **Corrección:** se borró la instancia y el estado, y el estado de Floci pasó a un volumen nombrado fuera del repo (DD-03).

#### 3. Imagen no root que no arrancaba
- **IA:** propuso el usuario 10001 con permisos solo sobre `data/` y `logs/`.
- **Falla:** Traccar crea `override/` al iniciar y se caía con `AccessDeniedException`.
- **Detección:** prueba local obligatoria antes del commit (`docker run`, revisión de `logs/tracker-server.log`).
- **Corrección:** se crean `override/` y `media/` con el usuario correcto en el build.

#### 4. Prueba local que dio un resultado engañoso
- **IA:** sugirió probar la imagen nueva con el compose local, en el puerto 8082.
- **Falla:** el puerto lo tenía Prod en Floci, el contenedor nuevo no arrancó y el `curl` respondió desde Prod con la imagen vieja.
- **Detección:** el responsable notó el error "port is already allocated" en la salida.
- **Corrección:** se probó con `docker run` en otro puerto (18082).

#### 5. HEALTHCHECK con el puerto fijo
- **IA:** escribió el `HEALTHCHECK` del Dockerfile contra `http://127.0.0.1:8082/api/server`, cuando cada ambiente ya tenía su propio puerto (Prod 8082, UAT 8083, Dev 8084; DD-18).
- **Falla:** Dev y UAT aparecían como `unhealthy` en Docker aunque Traccar respondía. Solo Prod salía `healthy`, porque coincide con el 8082.
- **Detección:** el responsable revisó `docker ps` después del despliegue y vio el estado de cada contenedor.
- **Corrección:** el chequeo usa la variable `WEB_PORT` de cada ambiente (`sh -c` dentro de la forma JSON, para seguir cumpliendo DL3025 de hadolint).

#### 6. Predicción errónea sobre la visibilidad de GHCR
- **IA:** anticipó que el paquete de GHCR se crearía privado y que el primer despliegue fallaría al descargar la imagen.
- **Realidad:** el paquete heredó la visibilidad pública del repositorio. Esa diferencia ayudó a destapar el falso positivo de la entrada 1, porque Dev "pasó" cuando se esperaba que fallara.

#### 7. Comando que devolvió Dev a la imagen sin parchar
- **IA:** indicó correr `make tf-plan ENV=dev` sin la variable `IMAGE` para revisar un cambio de infraestructura.
- **Falla:** sin `IMAGE`, Terraform tomó la imagen del `dev.tfvars` (la oficial de Traccar) y el apply reemplazó la imagen promovida por el CD. Dev quedó con una versión que no pasó por el pipeline.
- **Detección:** al revisar después del apply qué imagen ejecutaba el contenedor de Dev.
- **Corrección:** se volvió a aplicar con `IMAGE=ghcr.io/diegoall/finanzauto-technical-challenge/traccar:39de723…`. Lección: en un ambiente gestionado por el CD, cualquier plan manual debe recibir la imagen desplegada, o hacerse desde el pipeline.

### Impacto medio

#### 8. Commit duplicado
- **IA:** combinó `git diff` y `git commit` en el mismo bloque, mientras el editor quitaba el salto de línea final.
- **Detección:** el responsable vio dos commits con el mismo mensaje.
- **Corrección:** `.editorconfig` y un commit `style` que restaura el salto de línea, sin reescribir el historial. Desde entonces el diff y el commit van en bloques separados (DD-33).

#### 9. Hooks de pre-commit mal elegidos
- **IA:** incluyó `detect-aws-credentials` y `hadolint-docker`.
- **Falla:** el primero daba falsos positivos con la clave de prueba "test" de Floci; el segundo usaba el tag mutable `latest`, en contra de la política de pinning.
- **Detección:** corrida real de `pre-commit run --all-files`.
- **Corrección:** se quitó el primero y el segundo se reemplazó por un hook local con versión fija (DD-30).

#### 10. Lock file en el módulo
- **IA:** el flujo generó `.terraform.lock.hcl` dentro de `modules/traccar-stack`.
- **Corrección:** se borró; los lock files van solo en los roots (DD-12).

#### 11. Afirmaciones sin verificar
- **IA:** dijo que no existía un conector de Perplexity, y escribió en DD-24 que CodePipeline no estaba disponible en Floci.
- **Detección:** el responsable mostró evidencia del conector; la afirmación sobre CodePipeline se detectó en una revisión del documento.
- **Corrección:** se buscó y documentó el MCP oficial de Perplexity, y la justificación de DD-24 se cambió por la real.

#### 12. Probe que terminaba sin publicar métricas
- **IA:** escribió en `probe.sh` un `curl -w '%{http_code} %{time_total}'` leído con `read` bajo `set -e`.
- **Falla:** la salida no terminaba en salto de línea, `read` llegaba al fin de archivo y devolvía error, y el script salía en silencio sin publicar nada.
- **Detección:** `make probe` no imprimía resultados y `make status` no mostraba métricas nuevas.
- **Corrección:** se agregó `\n` al formato de `-w`. Se verificó con shellcheck y corriendo el probe.

#### 13. Alarma prematura sobre los contenedores de Dev
- **IA:** interpretó un `docker ps` como si Dev hubiera quedado con la versión equivocada.
- **Realidad:** el comando se ejecutó antes de que terminara el despliegue. Al repetirlo, Dev tenía la imagen correcta.
- **Lección:** verificar el estado del job antes de sacar conclusiones de lo que corre en el host.

### Impacto bajo

#### 14. Errores de forma en comandos y archivos
- Placeholder `<VERSION_FIJA>` en el compose; se reemplazó por la versión y el digest.
- `docker rm` usado sobre un volumen; el correcto es `docker volume rm`.
- `make help` imprimía "Makefile" porque `-include .env` agrega un segundo archivo a `grep`; se corrigió con `grep -h`.
- Conteos incorrectos (líneas y tabs) al revisar archivos; se corrigieron al verificar.
- Archivos que empiezan con punto (`.tflint.hcl`) pierden el punto al descargarlos; desde entonces se entregan como parche o script.

#### 15. Errores de Gemini en la exploración inicial
- Propuso el compose fuera del repositorio y la imagen `floci/floci:latest` (mutable). Se corrigió con un compose versionado y la imagen fijada por versión y digest (DD-01).
- El aislamiento por cuenta quedó incompleto y omitió el riesgo de montar el socket de Docker. Se diseñó la prueba de aislamiento y se documentó el riesgo (DD-02, SEC-03).

## Verificaciones manuales

| Qué se verificó | Cómo |
|---|---|
| Aislamiento entre cuentas | Bucket creado en Prod, invisible desde Dev |
| La contraseña no está en el código ni en la imagen | gitleaks sobre todo el historial; variables de la tarea en ECS; imagen configurada solo por variables |
| Qué versión corre de verdad | `docker ps` y `make smoke`, que compara la task definition en ejecución con la aplicada |
| Imagen no root | `docker run` local y usuario `10001:10001` en los contenedores desplegados |
| Bloqueo del merge | PR #1 con checks en rojo y el botón deshabilitado |
| Rollback | Medido en ambos sentidos: 1 min 7 s tras la aprobación |
| Restauración | Conteos idénticos entre el backup y la base restaurada (50 tablas, 60 posiciones) |
| Alerta | Transición de OK a ALARM y de vuelta a OK, con ambas notificaciones en SQS |
| Registro cerrado | `/api/server` con `registration: false` en los tres ambientes |

## Lecciones

- La IA acierta en la estructura y falla en los supuestos del entorno: el emulador no se comporta como AWS, y eso solo se descubre ejecutando.
- Un "en verde" no prueba nada si la verificación no mira lo correcto (error 1).
- Las afirmaciones de la IA sobre productos y servicios externos se verifican siempre (errores 6 y 11).
