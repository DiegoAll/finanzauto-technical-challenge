# Hallazgos de la plataforma: Floci 2.4.0

Comportamientos del emulador que difieren de AWS y que afectaron al diseño. Cada uno indica cómo se manifestó, cómo se resolvió y qué cambia en AWS real.

| ID | Hallazgo | Cómo se manifestó | Resolución en el reto | En AWS real |
|---|---|---|---|---|
| FL-01 | `UpdateService` no aplica una task definition nueva a un servicio existente | Responde con la revisión nueva, pero `describe-services` sigue en la anterior, incluso con `--force-new-deployment`; al detener la tarea, la vuelve a levantar con la imagen vieja | `replace_triggered_by` recrea el servicio en cada task definition nueva (DD-36); el smoke test verifica la revisión en ejecución (DD-37) | ECS hace un rolling deploy; el bloque se elimina |
| FL-02 | Los puertos de las tareas se publican en el host, uno por puerto | Dos ambientes no pueden usar el mismo puerto; una prueba local chocó con Prod en el 8082 | Puertos distintos por ambiente (DD-18) y corte breve en cada despliegue (DD-19) | Un balanceador por ambiente, sin choque de puertos |
| FL-03 | IAM no se aplica | Las políticas se crean, pero no restringen nada | Las políticas se escriben igual, con mínimo privilegio, para que sean correctas en AWS | Se aplican |
| FL-04 | Sin TLS | Endpoint `http://localhost:4566` | Todo escucha solo en localhost (DD-04) | TLS en todos los endpoints |
| FL-05 | Estado sin cifrar en disco | El volumen contiene secretos y la CA en claro (SEC-01, SEC-08) | Volumen nombrado fuera del repo (DD-03) | Cifrado gestionado por AWS |
| FL-06 | Volúmenes huérfanos al borrar RDS | Quedan volúmenes `floci-aws-rds-*` | Limpieza manual con `docker volume rm` | No aplica |
| FL-07 | La consola web solo ve la cuenta 000000000000 | Los recursos de Dev, UAT y Prod (cuentas 111…, 222…, 333…) no aparecen en la UI | Verificación con la CLI por cuenta | Consola por cuenta |
| FL-08 | Inyección de `secrets` en ECS: funciona | Riesgo (b) del reto | Verificado: la contraseña llega desde Secrets Manager (DD-15) | Igual |
| FL-09 | CloudWatch guarda métricas y ejecuta las acciones de las alarmas, pero no evalúa las alarmas | `put-metric-data` y `describe-alarms` funcionan, pero la alarma nunca se evalúa (queda sin estado calculado) aunque la métrica cruce el umbral | `probe.sh` publica las métricas y, cuando cambia el resultado, fija el estado con `set-alarm-state`; la transición sí dispara la acción SNS (DD-38) | CloudWatch evalúa la alarma solo; el `set-alarm-state` del probe sobra |
| FL-10 | Entrega de SNS a SQS y dashboards de CloudWatch: funcionan | Riesgo de que la alerta no llegara a ningún lado | Verificado: cada transición de OK a ALARM y de vuelta a OK llega a la cola SQS de alertas y `put-dashboard` guarda el tablero (DD-38) | En AWS real la suscripción sería a correo, Slack o PagerDuty |
