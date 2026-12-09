# Arquitectura propuesta — PRTG

Estado: diseño pendiente de validación. PRTG se plantea como herramienta vigente según el README; confirmar aprobación docente.

```mermaid
flowchart LR
 A[Administrador] -->|HTTPS| B[PRTG en equipo compatible]
 B -->|ICMP / SSH / SNMP según sensor| C[VM Alpine Linux]
 B -->|HTTP| D[Servicio Nginx de laboratorio]
 E[Oracle VirtualBox] --> C
 C --> D
 B --> F[Alertas e históricos]
 F -. Integración pendiente de validar .-> G[Telegram]
```

El servidor PRTG y su ubicación definitiva están pendientes de confirmar. Alpine es el objetivo de monitoreo, no se presupone que aloje el núcleo PRTG. Los protocolos son candidatos sujetos a compatibilidad y permisos.

| Componente | Responsabilidad | Estado |
|---|---|---|
| Oracle VirtualBox | Virtualización | Observado |
| Alpine Linux | Objetivo de monitoreo | Observado |
| PRTG | Sensores, históricos y alertas | Cuatro sensores OK |
| Nginx | Servicio demostrativo opcional | Pendiente de evidencia |
| Telegram | Canal de notificación | Recepción demostrada |

No publicar credenciales, tokens, IP públicas ni datos sensibles.

## Avance verificado — 09/12/2026

El despliegue observado utiliza Oracle VirtualBox (VM Alpine de 2048 MB), no Proxmox. PRTG se instaló mediante instalador Windows; ubicación física y versión exacta por confirmar. Net-SNMP instalado en Alpine. Cuatro sensores finales OK: tiempo de actividad SNMP v2 (76 s), carga media Linux SNMP v2 (0,34 a 1 minuto), Meminfo SNMP v2 (96 % de memoria disponible) y Ping (4 ms). La carga media no equivale a porcentaje de CPU. El sensor de disco falló con -2003 y no figura en la lista final. Se observaron errores de comunicación SNMP y posteriores recuperaciones; Telegram recibió mensajes de prueba, escalación y recuperación a las 15:22. No se demuestra una caída HTTP ni contraste independiente de métricas.

Ver [registro de evidencias](../../evidencias/README.md).
