# Informe de ejecución

Traccar con PostgreSQL en Dev, UAT y Prod sobre AWS emulado (Floci 2.4.0), con Terraform, CI/CD en GitHub Actions, observabilidad, rollback y backups. Se cumplieron los nueve requisitos obligatorios y los tres bonus.

## Resultado

| Requisito | Resultado |
|---|---|
| O1 Traccar con PostgreSQL | Traccar 6.17.0 en ECS con RDS PostgreSQL 16; `/api/server` responde en los tres ambientes |
| O2 Tres ambientes | Un módulo y un root de Terraform; cada ambiente en su propia cuenta, con su propio bucket de estado; Prod con más recursos, 30 días de logs, backups y protección contra borrado |
| O3 CI | 5 checks obligatorios; la branch protection sin bypass impidió fusionar el PR #1 hasta corregir sus hallazgos |
| O4 CD | Imagen `traccar:<sha>` construida una vez y promovida a Dev, UAT y Prod; Prod con aprobación manual sin bypass |
| O5 Secretos | Contraseña generada por Terraform, guardada en Secrets Manager e inyectada por ECS; gitleaks sobre todo el historial |
| O6 Observabilidad | Logs en CloudWatch, dashboard, 3 alarmas y alerta probada con entrega a SQS |
| O7 Rollback | Workflow que redespliega una imagen anterior: 1 min 7 s tras la aprobación |
| O8 Backups | `pg_dump` a S3 con checksum, diario; restauración en una base aislada con conteos idénticos |
| B1, B2, B3 | Simulador OsmAnd, smoke test que verifica la versión desplegada y Dependabot |

## Tiempos medidos

| Proceso | Tiempo |
|---|---|
| CI de un PR | 1 min 30 s a 1 min 55 s |
| CD completo, sin contar la espera de la aprobación | Cerca de 5 min (build 1 min 43 s, Dev 1 min 6 s, UAT 1 min 8 s, Prod 1 min 11 s) |
| Rollback de Prod | 1 min 7 s (plan 40 s, apply 4 s, smoke 16 s) |
| Detección y recuperación de la alerta de prueba | 45 s entre la transición a ALARM y la vuelta a OK |

## Decisiones principales

- **Una cuenta emulada por ambiente.** Equivale a la separación por cuentas de AWS Organizations: Dev no ve los recursos ni el estado de Prod.
- **Un solo root de Terraform con variables por ambiente.** Las diferencias quedan en tres archivos pequeños y no hay código duplicado que diverja. Se descartaron los workspaces y una carpeta por ambiente.
- **Promoción por artefacto, trunk-based.** La misma imagen viaja de Dev a Prod; los ambientes no tienen rama propia. Se descartaron GitFlow y las ramas por ambiente.
- **Syft y Grype en lugar de Trivy.** El SBOM queda como artefacto de cada imagen y permite volver a escanear sin reconstruir. El riesgo de cadena de suministro de las actions se controla fijándolas por SHA, exigido por la configuración del repositorio.
- **Política de vulnerabilidades.** Bloquear HIGH y CRITICAL que tengan corrección; lo que solo puede corregir el proveedor se acepta una por una, con razón y fecha de revisión.
- **CI en runners efímeros de GitHub; solo el despliegue en el runner local.** El código de un PR nunca toca la máquina que alcanza al emulador.
- **Rollback por el mismo camino que el despliegue.** Mismo workflow reutilizable, misma aprobación y mismo smoke test; no hay un procedimiento de emergencia sin ensayar.

## Hallazgos del emulador

| Hallazgo | Impacto | Solución |
|---|---|---|
| `UpdateService` no aplica una task definition nueva | El primer CD quedó en verde con la imagen anterior; Prod se rechazó en la compuerta | El servicio se recrea con cada task definition y el smoke test verifica la versión en ejecución |
| CloudWatch no evalúa alarmas | La alarma nunca cambia de estado sola | El probe fija el estado cuando cambia el resultado; la acción SNS se dispara de verdad |
| Puertos de las tareas publicados en el host | Dos ambientes no pueden usar el mismo puerto | Puertos distintos por ambiente y un corte breve en cada despliegue |
| IAM no se aplica y no hay TLS | Las políticas no restringen nada | Políticas escritas con mínimo privilegio para que sean correctas en AWS; todo solo en localhost |

## Riesgos y cambios para AWS real

- VPC dedicada con subredes privadas y un balanceador por ambiente, con rolling deploy sin corte.
- Multi-AZ en RDS y al menos dos tareas en Prod.
- Llaves KMS propias y contraseña gestionada por RDS con rotación, para que no quede en el estado de Terraform.
- Runners efímeros con roles OIDC por ambiente en lugar del runner local.
- Imagen base endurecida para eliminar las CVEs aceptadas del JRE y las librerías del proveedor.
- Alarmas evaluadas por CloudWatch, Container Insights y notificaciones a un canal real.

## Uso de IA

Se usó Claude como asistente principal y Gemini en la exploración inicial. Se registraron 15 errores de la IA detectados y corregidos; el más relevante fue un smoke test con falso positivo que se detectó antes de aprobar Prod. Detalle en la [bitácora de IA](bitacora-ia.md).

## Tiempo invertido

El reto se distribuyó en un fin de semana.

| Día | Trabajo | Tiempo |
|---|---|---|
| 1 | Entorno local: Floci, Traccar con PostgreSQL y pruebas del emulador | 30 min |
| 2 | Infraestructura como código, CI/CD, observabilidad, rollback, backups y bonus | 3 h |
| 3 | Documentación (30 min) y video (1 h) | 1 h 30 min |
| | **Total** | **5 h** |
