# MVP vigente propuesto — PRTG

Referencia: [informe técnico](../proyecto/informe/informe_prtg.md). La aprobación docente definitiva y ejecución aún requieren confirmación.

| ID | Requisito | Aceptación |
|---|---|---|
| RF-01 | Registrar dispositivo | Alpine aparece identificado |
| RF-02 | Disponibilidad | Estado normal y fallo controlado |
| RF-03 | CPU | Métrica contrastada con Linux |
| RF-04 | RAM | Métrica contrastada con Linux |
| RF-05 | Almacenamiento | Métrica contrastada con Linux |
| RF-06 | Alertas | Notificación comprobada |
| RF-07 | Evidencias | Configuración y resultados reproducibles sin secretos |

Requisitos no funcionales: privilegio mínimo, acceso autorizado, trazabilidad de cambios, intervalos razonables, documentación reproducible y protección de credenciales.

Todos los requisitos están pendientes de validación mediante el [plan de pruebas](../pruebas/plan_pruebas_prtg.md).

## Avance verificado — 09/12/2026

El despliegue observado utiliza Oracle VirtualBox (VM Alpine de 2048 MB), no Proxmox. PRTG se instaló mediante instalador Windows; ubicación física y versión exacta por confirmar. Net-SNMP instalado en Alpine. Cuatro sensores finales OK: tiempo de actividad SNMP v2 (76 s), carga media Linux SNMP v2 (0,34 a 1 minuto), Meminfo SNMP v2 (96 % de memoria disponible) y Ping (4 ms). La carga media no equivale a porcentaje de CPU. El sensor de disco falló con -2003 y no figura en la lista final. Se observaron errores de comunicación SNMP y posteriores recuperaciones; Telegram recibió mensajes de prueba, escalación y recuperación a las 15:22. No se demuestra una caída HTTP ni contraste independiente de métricas.

Ver [registro de evidencias](../../evidencias/README.md).
