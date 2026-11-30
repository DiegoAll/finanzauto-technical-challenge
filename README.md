# finanzauto-technical-challenge

Plataforma de rastreo GPS [Traccar](https://www.traccar.org/) con PostgreSQL, desplegada en tres ambientes (Dev, UAT y Prod) sobre AWS emulado con [Floci](https://floci.io/floci). Infraestructura en Terraform; CI/CD en GitHub Actions con promoción de una imagen inmutable y aprobación manual para Prod; observabilidad, rollback y backups con restauración probada. Costo cero.

## Video

<a href="https://youtu.be/VIDEO_ID_REAL"><img src="https://img.youtube.com/vi/VIDEO_ID_REAL/maxresdefault.jpg" width="720" alt="Video de la solución"></a>

CI/CD con promoción de Dev a UAT y a Prod con aprobación, rollback, backup y restauración, alerta disparada y simulador GPS, en menos de 10 minutos.

## Resultados

| Aspecto | Resultado |
|---|---|
| Ambientes | Dev, UAT y Prod en cuentas de AWS separadas, desde un solo código de Terraform |
| CI | 5 checks obligatorios en cada PR (IaC, Checkov, hadolint, imagen con SBOM y Grype, gitleaks); `main` protegida sin bypass |
| CD | Una imagen por commit (`traccar:<sha>`) promovida a Dev, UAT y Prod; cerca de 5 min de tiempo técnico más la aprobación |
| Rollback | 1 min 7 s tras la aprobación, sin reconstruir la imagen |
| Backups | `pg_dump` diario a S3 con checksum; restauración en una base aislada con conteos idénticos (50 tablas, 60 posiciones) |
| Observabilidad | Logs en CloudWatch, dashboard con disponibilidad, errores y recursos, y alerta probada de OK a ALARM y de vuelta a OK |
| Bonus | Simulador GPS (B1), smoke test que verifica la versión desplegada (B2) y Dependabot (B3) |

## Ejecución

Requisitos: Docker con Compose v2, AWS CLI v2, Terraform 1.14 y `jq`.

```bash
git clone https://github.com/DiegoAll/finanzauto-technical-challenge.git
cd finanzauto-technical-challenge
cp .env.example .env          # TRACCAR_ADMIN_* solo hace falta para el simulador

make floci-up                 # AWS emulado
make bootstrap-all            # buckets de estado de los tres ambientes
make tf-plan ENV=prod && make tf-apply ENV=prod   # repetir con uat y dev
make smoke ENV=prod
```

Traccar queda en `http://127.0.0.1:8082` (Prod), `:8083` (UAT) y `:8084` (Dev). `make help` lista todos los comandos.

<details>
<summary><b>Arquitectura</b></summary>

<a id="arquitectura"></a>

Cada ambiente vive en su propia cuenta de AWS emulada; la cuenta se elige con el `AWS_ACCESS_KEY_ID`. El mismo módulo de Terraform crea los recursos en cada cuenta y solo cambian las variables.

```mermaid
flowchart TB
    subgraph GH[GitHub]
        REPO[Repositorio<br/>ruleset main-protection] --> ACT[GitHub Actions<br/>runners hospedados]
        ACT --> GHCR[GHCR<br/>traccar:sha]
    end
    RUN[Runner self-hosted<br/>máquina local]
    GHCR --> RUN
    subgraph FLOCI[Floci 2.4.0 en localhost:4566]
        subgraph PROD[Cuenta Prod 333333333333]
            P_ECS[ECS Traccar<br/>:8082 web, :5055 GPS] --> P_RDS[(RDS PostgreSQL 16)]
            P_SM[Secrets Manager] -. contraseña .-> P_ECS
            P_ECS --> P_CW[CloudWatch<br/>logs, métricas, alarmas]
            P_CW --> P_SNS[SNS alertas] --> P_SQS[SQS bandeja]
            P_RDS -. pg_dump .-> P_S3[S3 backups]
            P_ST[S3 tfstate]
        end
        subgraph UAT[Cuenta UAT 222222222222]
            U_ECS[ECS Traccar<br/>:8083 web, :5056 GPS] --> U_RDS[(RDS PostgreSQL 16)]
            U_ST[S3 tfstate]
        end
        subgraph DEV[Cuenta Dev 111111111111]
            D_ECS[ECS Traccar<br/>:8084 web, :5057 GPS] --> D_RDS[(RDS PostgreSQL 16)]
            D_ST[S3 tfstate]
        end
    end
    RUN -- terraform apply --> DEV
    RUN -- terraform apply --> UAT
    RUN -- terraform apply<br/>con aprobación --> PROD
```

| Diferencia | Dev y UAT | Prod |
|---|---|---|
| Tarea ECS | Mínima | 1 vCPU y 2 GB |
| Base de datos | `db.t3.micro`, sin protección contra borrado ni snapshot final | `db.t3.small`, 7 días de backups automáticos, protección contra borrado y snapshot final |
| Logs | 1 día (Dev) y 7 días (UAT) | 30 días |
| Backups a S3 | No | Diarios, con retención de 30 días |

El detalle de cada decisión está en [decisiones de diseño](docs/decisiones-diseno.md), y las diferencias con AWS real en [hallazgos de Floci](docs/hallazgos-floci.md).

</details>

<details>
<summary><b>Pipeline: fases, procesos y actividades</b></summary>

```mermaid
flowchart LR
    DEV[Desarrollo<br/>rama corta] -- pull request --> CI
    subgraph CI[CI en cada PR]
        direction TB
        C1[terraform fmt,<br/>validate y tflint] --> C2[Checkov<br/>IaC y Dockerfile]
        C2 --> C3[hadolint]
        C3 --> C4[Build, SBOM con Syft<br/>y escaneo con Grype]
        C4 --> C5[gitleaks<br/>todo el historial]
    end
    CI -- 5 checks en verde<br/>merge a main --> BUILD
    subgraph BUILD[Build y publicación]
        direction TB
        B1[Build único] --> B2[SBOM y Grype]
        B2 --> B3[Push a GHCR<br/>traccar:sha]
    end
    BUILD --> D[Deploy Dev<br/>plan, apply, smoke]
    D --> U[Deploy UAT<br/>plan, apply, smoke]
    U --> A{{Aprobación<br/>manual}}
    A --> P[Deploy Prod<br/>plan, apply, smoke]
    subgraph OPS[Operación de Prod]
        direction TB
        O1[Rollback<br/>a una imagen anterior]
        O2[Backup diario<br/>y restore test]
        O3[Probe, alarmas<br/>y alertas]
    end
    P --> OPS
```

- La imagen se construye una sola vez y viaja por los tres ambientes con el mismo tag; no se recompila por ambiente.
- El smoke test exige que todas las tareas corran la task definition recién aplicada antes de consultar `/api/server`.
- El CI corre en runners efímeros de GitHub. Solo los despliegues, el rollback y el backup usan el runner local, que es el único que alcanza a Floci.

</details>

<details>
<summary><b>Operación: despliegue, rollback, backup y alertas</b></summary>

**Despliegue.** Un merge a `main` dispara el CD: build y escaneo de la imagen, despliegue en Dev y UAT y, tras aprobar en *Review deployments*, en Prod. El runner local debe estar activo (`cd ~/actions-runner && ./run.sh`).

**Rollback.** En Actions, *Rollback*, *Run workflow*, con el SHA completo de una versión ya publicada en GHCR. Pide la misma aprobación de Prod y corre el mismo smoke test.

**Backup y restauración.**

```bash
make backup ENV=prod          # pg_dump a S3 con checksum y conteos
make restore-test ENV=prod    # restaura el último backup en una base temporal y compara conteos
```

El workflow *Backup* lo ejecuta todos los días a las 06:17 UTC.

**Observabilidad y alertas.**

```bash
make probe-loop ENV=prod      # publica disponibilidad, latencia, errores, CPU y memoria cada 15 s
make status ENV=prod          # últimas métricas y estado de las alarmas
make alerts ENV=prod          # notificaciones que llegaron a la cola SQS
```

**Simulador GPS.**

```bash
make simulate ENV=prod POINTS=60 INTERVAL=2
```

</details>

<details>
<summary><b>Trazabilidad de requisitos</b></summary>

&#9745; cumplido · &#9744; pendiente

**Requisitos obligatorios y bonus**

| &#9745; | # | Requisito | Criterio (pts) | Está listo cuando… | Implementación | Evidencia | PR | Commits | Decisiones | Video |
|:-:|:-:|---|---|---|---|---|:-:|---|---|:-:|
| &#9745; | **O1** | Traccar con PostgreSQL | Traccar en Prod (15) | Traccar corre en ECS sobre Floci con RDS PostgreSQL (no H2) y responde en `/api/server` | [`traccar-stack/main.tf`](infra/modules/traccar-stack/main.tf) · [`Dockerfile`](images/traccar/Dockerfile) | `make smoke ENV=prod` | [#1][pr1] [#3][pr3] [#4][pr4] | [`cd9ed94`][cd9ed94] [`8594251`][8594251] [`9bfbd1e`][9bfbd1e] [`789c354`][789c354] [`9f11939`][9f11939] | DD-14, DD-16, DD-18 · [decisiones][dd] | [▶ 00:00][v-o1] |
| &#9745; | **O2** | Tres ambientes, un solo código | IaC y ambientes (20) | Dev, UAT y Prod salen del mismo Terraform, con variables y estado separados; Prod se diferencia en recursos, logs y backups | [`infra/bootstrap`](infra/bootstrap) · [`infra/environments`](infra/environments) · [`envs/`](infra/environments/envs) | `make tf-output ENV=<env>` · [prod.tfvars](infra/environments/envs/prod.tfvars) | — | [`0f7d36a`][0f7d36a] [`0ae6bd7`][0ae6bd7] [`cd9ed94`][cd9ed94] [`4aa971f`][4aa971f] [`c16f61f`][c16f61f] | DD-02, DD-07 a DD-13, DD-17 · [decisiones][dd] | [▶ 00:00][v-o2] |
| &#9745; | **O3** | Pipeline de CI | CI y CD (20) | En cada PR: formato y validación de la IaC, escaneo de la IaC, build de la imagen y escaneo de vulnerabilidades; si algo falla, no se puede fusionar | [`ci.yml`](.github/workflows/ci.yml) · [`.checkov.yaml`](.checkov.yaml) · [`.grype.yaml`](.grype.yaml) · ruleset `main-protection` | [PR #1 bloqueado y luego en verde][pr1] · [runs del CI][ci-runs] · [escáneres][vuln] | [#1][pr1] | [`5c72a11`][5c72a11] [`3af96b0`][3af96b0] [`ecedf2e`][ecedf2e] [`4bbe993`][4bbe993] | DD-21, DD-22, DD-25 a DD-29 · [decisiones][dd] | [▶ 00:00][v-o3] |
| &#9745; | **O4** | CD con promoción | CI y CD (20) | La imagen se etiqueta con el SHA y esa misma imagen va a Dev, UAT y Prod; Prod exige aprobación manual | [`cd.yml`](.github/workflows/cd.yml) · [`deploy.yml`](.github/workflows/deploy.yml) · environment `production` | [runs del CD][cd-runs] · [paquete GHCR][ghcr] | [#2][pr2] [#3][pr3] | [`879e6ef`][879e6ef] [`6ebfabc`][6ebfabc] [`123e823`][123e823] | DD-31, DD-35, DD-36 · [hallazgos Floci][fl] | [▶ 00:00][v-o4] |
| &#9745; | **O5** | Secretos fuera del código | IaC y ambientes (20) | Ninguna contraseña en el repo, el historial ni la imagen; se usa Secrets Manager | `random_password` + Secrets Manager en [`main.tf`](infra/modules/traccar-stack/main.tf) · [`.env.example`](.env.example) | gitleaks sobre todo el historial en cada PR · [hallazgos de seguridad][sec] | [#1][pr1] [#7][pr7] | [`7393baa`][7393baa] [`1d569a8`][1d569a8] [`cd9ed94`][cd9ed94] [`5c72a11`][5c72a11] [`969696e`][969696e] | DD-03, DD-14, DD-15 · SEC-06, SEC-12 | [▶ 00:00][v-o5] |
| &#9745; | **O6** | Observabilidad | Observabilidad (10) | Logs centralizados, una vista con disponibilidad, errores y recursos, y una alerta probada | [`monitoring.tf`](infra/modules/traccar-stack/monitoring.tf) · [`probe.sh`](scripts/probe.sh) · [`status.sh`](scripts/status.sh) · [`alerts.sh`](scripts/alerts.sh) | `make probe-loop` · `make status` · `make alerts` (OK, ALARM y de vuelta a OK en SQS) | [#6][pr6] | [`fc028b9`][fc028b9] [`a6f4b17`][a6f4b17] [`16b76e6`][16b76e6] [`e8fddb3`][e8fddb3] | DD-38 · FL-09, FL-10 · [hallazgos Floci][fl] | [▶ 00:00][v-o6] |
| &#9745; | **O7** | Rollback | Rollback y backups (15) | Prod vuelve a la versión anterior en menos de 5 min con un job del pipeline | [`rollback.yml`](.github/workflows/rollback.yml) | 1 min 7 s medido · [runs del rollback][rb-runs] | [#4][pr4] | [`8d3b264`][8d3b264] [`123e823`][123e823] [`c1e8bdb`][c1e8bdb] | DD-39 · [decisiones][dd] | [▶ 00:00][v-o7] |
| &#9745; | **O8** | Backups | Rollback y backups (15) | Backup de la base de Prod en S3 y restauración probada en otra base | [`backup.sh`](scripts/backup.sh) · [`restore-test.sh`](scripts/restore-test.sh) · [`backup.yml`](.github/workflows/backup.yml) | `make backup ENV=prod` · `make restore-test ENV=prod` (conteos idénticos) · [runs del backup][bk-runs] | [#5][pr5] | [`200a89b`][200a89b] [`8ba2854`][8ba2854] [`aaed9f0`][aaed9f0] | DD-40 · [decisiones][dd] | [▶ 00:00][v-o8] |
| &#9745; | **O9** | Diagrama y documentación | Documentación (10) + Uso de IA (10) | Diagrama propio, README en pocos comandos, bitácora de IA e informe | [`docs/`](docs) · este README | [arquitectura](#arquitectura) · [informe][inf] · [bitácora IA][ia] | — | commits `docs:` | [decisiones][dd] · [plan][plan] | [▶ 00:00][v-o9] |
| &#9745; | **B1** | Simulador GPS | Bonus (+4) | Un script envía posiciones OsmAnd y el vehículo se mueve en el mapa de Prod | [`gps-simulator.sh`](scripts/gps-simulator.sh) | `make simulate ENV=prod` (60/60 HTTP 200) | [#7][pr7] | [`71df8e2`][71df8e2] [`969696e`][969696e] | DD-41 | [▶ 00:00][v-b1] |
| &#9745; | **B2** | Prueba de humo automática | Bonus (+3) | Después de cada despliegue, el pipeline verifica que Traccar responde y falla si no | target `smoke` del [`Makefile`](Makefile) · paso en [`deploy.yml`](.github/workflows/deploy.yml) | Paso *Smoke test* en cada run del CD | [#2][pr2] [#3][pr3] | [`879e6ef`][879e6ef] [`c1e8bdb`][c1e8bdb] | DD-37 | [▶ 00:00][v-b2] |
| &#9745; | **B3** | Actualizaciones automáticas | Bonus (+3) | Dependabot abre PRs por nuevas versiones de la imagen base, los providers y las actions | [`dependabot.yml`](.github/dependabot.yml) | [runs de Dependabot][dep-runs] | [#4][pr4] | [`72d7cdc`][72d7cdc] | DD-42 | [▶ 00:00][v-b3] |

**Resumen por criterio de evaluación**

| &#9745; | Criterio | Puntos | Requisitos | Dónde se ve mejor |
|:-:|---|:-:|---|---|
| &#9745; | IaC y ambientes | 20 | O2, O5 | [`infra/`](infra) · DD-06 a DD-13 |
| &#9745; | Pipelines de CI y CD | 20 | O3, O4 | [PR #1][pr1] · [runs del CD][cd-runs] |
| &#9745; | Traccar en Prod con PostgreSQL | 15 | O1 | `make smoke ENV=prod` · `make simulate ENV=prod` |
| &#9745; | Rollback y backups | 15 | O7, O8 | Rollback en 1 min 7 s · restore con conteos idénticos |
| &#9745; | Observabilidad | 10 | O6 | Transición OK, ALARM y de vuelta a OK en SQS |
| &#9745; | Diagrama y documentación | 10 | O9 | [`docs/`](docs) |
| &#9745; | Uso de IA con criterio | 10 | O9 | [bitácora IA][ia] |
| | **Total** | **100** | | |
| &#9745; | Bonus | **+10** | B1, B2, B3 | Simulador, smoke test, Dependabot |

</details>

<details>
<summary><b>Seguridad</b></summary>

- Ninguna contraseña en el repositorio, el historial ni la imagen: Terraform genera la de la base, la guarda en Secrets Manager y ECS la inyecta.
- Imágenes fijadas por tag y digest; actions fijadas por SHA, algo que también exige la configuración del repositorio.
- Imagen de Traccar con usuario no root y paquetes del sistema parchados. Las CVEs que solo puede corregir el proveedor se aceptan una por una, con razón y fecha de revisión.
- `main` sin bypass, ni siquiera para administradores, y Prod exige aprobación, también sin bypass.
- El runner self-hosted nunca ejecuta código de PRs.

Detalle en [hallazgos de seguridad](docs/hallazgos-seguridad.md) y en la [comparación de escáneres](docs/vuln-scanners.md).

</details>

<details>
<summary><b>Del laboratorio a AWS real</b></summary>

Qué se hizo en el laboratorio emulado y qué cambiaría al llevarlo a una cuenta real de AWS.

| Tema | En este reto | En AWS real |
|---|---|---|
| Red | VPC por defecto y puertos publicados en el host | VPC dedicada con subredes privadas y un balanceador por ambiente |
| Despliegue | Corte breve: el servicio se recrea en cada versión (limitación de Floci) | Rolling deploy sin corte |
| Alarmas | El probe fija el estado porque Floci no evalúa alarmas | CloudWatch las evalúa solo |
| Alta disponibilidad | Una tarea y una base sin Multi-AZ | Multi-AZ y al menos dos tareas |
| Cifrado | Llaves gestionadas por AWS | KMS propias y rotación de secretos |
| Runner | Self-hosted en la máquina local | Runners efímeros con roles OIDC por ambiente |
| Imagen base | JRE y librerías del proveedor con CVEs aceptadas | Imagen base endurecida y revisión en cada release |

</details>

## Documentación

| Documento | Contenido |
|---|---|
| [Informe](docs/informe.md) | Resumen de ejecución en dos páginas: tiempos, decisiones y riesgos |
| [Bitácora de IA](docs/bitacora-ia.md) | Herramientas, prompts, errores de la IA detectados y cómo se verificó cada cosa |
| [Decisiones de diseño](docs/decisiones-diseno.md) | DD-01 a DD-42, con las alternativas descartadas |
| [Hallazgos de Floci](docs/hallazgos-floci.md) | Diferencias del emulador con AWS y cómo se resolvió cada una |
| [Hallazgos de seguridad](docs/hallazgos-seguridad.md) | Riesgos detectados, aceptados y mitigados |
| [Escáneres de vulnerabilidades](docs/vuln-scanners.md) | Trivy frente a Syft y Grype |
| [Plan de trabajo](docs/plan-trabajo.md) | Etapas, commits y evidencia |
| [Referencias](docs/referencias.md) | Fuentes consultadas |

[pr1]: https://github.com/DiegoAll/finanzauto-technical-challenge/pull/1
[pr2]: https://github.com/DiegoAll/finanzauto-technical-challenge/pull/2
[pr3]: https://github.com/DiegoAll/finanzauto-technical-challenge/pull/3
[pr4]: https://github.com/DiegoAll/finanzauto-technical-challenge/pull/4
[pr5]: https://github.com/DiegoAll/finanzauto-technical-challenge/pull/5
[pr6]: https://github.com/DiegoAll/finanzauto-technical-challenge/pull/6
[pr7]: https://github.com/DiegoAll/finanzauto-technical-challenge/pull/7

[0f7d36a]: https://github.com/DiegoAll/finanzauto-technical-challenge/commit/0f7d36a
[0ae6bd7]: https://github.com/DiegoAll/finanzauto-technical-challenge/commit/0ae6bd7
[1d569a8]: https://github.com/DiegoAll/finanzauto-technical-challenge/commit/1d569a8
[123e823]: https://github.com/DiegoAll/finanzauto-technical-challenge/commit/123e823
[16b76e6]: https://github.com/DiegoAll/finanzauto-technical-challenge/commit/16b76e6
[200a89b]: https://github.com/DiegoAll/finanzauto-technical-challenge/commit/200a89b
[3af96b0]: https://github.com/DiegoAll/finanzauto-technical-challenge/commit/3af96b0
[4aa971f]: https://github.com/DiegoAll/finanzauto-technical-challenge/commit/4aa971f
[4bbe993]: https://github.com/DiegoAll/finanzauto-technical-challenge/commit/4bbe993
[5c72a11]: https://github.com/DiegoAll/finanzauto-technical-challenge/commit/5c72a11
[6ebfabc]: https://github.com/DiegoAll/finanzauto-technical-challenge/commit/6ebfabc
[71df8e2]: https://github.com/DiegoAll/finanzauto-technical-challenge/commit/71df8e2
[72d7cdc]: https://github.com/DiegoAll/finanzauto-technical-challenge/commit/72d7cdc
[7393baa]: https://github.com/DiegoAll/finanzauto-technical-challenge/commit/7393baa
[789c354]: https://github.com/DiegoAll/finanzauto-technical-challenge/commit/789c354
[8594251]: https://github.com/DiegoAll/finanzauto-technical-challenge/commit/8594251
[879e6ef]: https://github.com/DiegoAll/finanzauto-technical-challenge/commit/879e6ef
[8ba2854]: https://github.com/DiegoAll/finanzauto-technical-challenge/commit/8ba2854
[8d3b264]: https://github.com/DiegoAll/finanzauto-technical-challenge/commit/8d3b264
[969696e]: https://github.com/DiegoAll/finanzauto-technical-challenge/commit/969696e
[9bfbd1e]: https://github.com/DiegoAll/finanzauto-technical-challenge/commit/9bfbd1e
[9f11939]: https://github.com/DiegoAll/finanzauto-technical-challenge/commit/9f11939
[a6f4b17]: https://github.com/DiegoAll/finanzauto-technical-challenge/commit/a6f4b17
[aaed9f0]: https://github.com/DiegoAll/finanzauto-technical-challenge/commit/aaed9f0
[c16f61f]: https://github.com/DiegoAll/finanzauto-technical-challenge/commit/c16f61f
[c1e8bdb]: https://github.com/DiegoAll/finanzauto-technical-challenge/commit/c1e8bdb
[cd9ed94]: https://github.com/DiegoAll/finanzauto-technical-challenge/commit/cd9ed94
[e8fddb3]: https://github.com/DiegoAll/finanzauto-technical-challenge/commit/e8fddb3
[ecedf2e]: https://github.com/DiegoAll/finanzauto-technical-challenge/commit/ecedf2e
[fc028b9]: https://github.com/DiegoAll/finanzauto-technical-challenge/commit/fc028b9

[ci-runs]: https://github.com/DiegoAll/finanzauto-technical-challenge/actions/workflows/ci.yml
[cd-runs]: https://github.com/DiegoAll/finanzauto-technical-challenge/actions/workflows/cd.yml
[rb-runs]: https://github.com/DiegoAll/finanzauto-technical-challenge/actions/workflows/rollback.yml
[bk-runs]: https://github.com/DiegoAll/finanzauto-technical-challenge/actions/workflows/backup.yml
[dep-runs]: https://github.com/DiegoAll/finanzauto-technical-challenge/actions/workflows/dependabot/dependabot-updates
[ghcr]: https://github.com/DiegoAll/finanzauto-technical-challenge/pkgs/container/finanzauto-technical-challenge%2Ftraccar

[dd]: docs/decisiones-diseno.md
[fl]: docs/hallazgos-floci.md
[sec]: docs/hallazgos-seguridad.md
[vuln]: docs/vuln-scanners.md
[plan]: docs/plan-trabajo.md
[inf]: docs/informe.md
[ia]: docs/bitacora-ia.md

[v-o1]: https://youtu.be/VIDEO_ID_REAL_REAL?t=0
[v-o2]: https://youtu.be/VIDEO_ID_REAL_REAL?t=0
[v-o3]: https://youtu.be/VIDEO_ID_REAL_REAL?t=0
[v-o4]: https://youtu.be/VIDEO_ID_REAL_REAL?t=0
[v-o5]: https://youtu.be/VIDEO_ID_REAL_REAL?t=0
[v-o6]: https://youtu.be/VIDEO_ID_REAL_REAL?t=0
[v-o7]: https://youtu.be/VIDEO_ID_REAL_REAL?t=0
[v-o8]: https://youtu.be/VIDEO_ID_REAL_REAL?t=0
[v-o9]: https://youtu.be/VIDEO_ID_REAL_REAL?t=0
[v-b1]: https://youtu.be/VIDEO_ID_REAL_REAL?t=0
[v-b2]: https://youtu.be/VIDEO_ID_REAL_REAL?t=0
[v-b3]: https://youtu.be/VIDEO_ID_REAL_REAL?t=0

