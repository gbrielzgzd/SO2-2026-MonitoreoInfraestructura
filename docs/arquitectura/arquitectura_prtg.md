# Arquitectura propuesta — PRTG

Estado: diseño pendiente de validación. PRTG se plantea como herramienta vigente según el README; confirmar aprobación docente.

```mermaid
flowchart LR
 A[Administrador] -->|HTTPS| B[PRTG en equipo compatible]
 B -->|ICMP / SSH / SNMP según sensor| C[VM Alpine Linux]
 B -->|HTTP| D[Servicio Nginx de laboratorio]
 E[Proxmox VE] --> C
 C --> D
 B --> F[Alertas e históricos]
 F -. Integración pendiente de validar .-> G[Telegram]
```

El servidor PRTG y su ubicación definitiva están pendientes de confirmar. Alpine es el objetivo de monitoreo, no se presupone que aloje el núcleo PRTG. Los protocolos son candidatos sujetos a compatibilidad y permisos.

| Componente | Responsabilidad | Estado |
|---|---|---|
| Proxmox | Virtualización | Pendiente de evidencia |
| Alpine Linux | Objetivo de monitoreo | Pendiente de evidencia |
| PRTG | Sensores, históricos y alertas | Pendiente de evidencia |
| Nginx | Servicio demostrativo opcional | Pendiente de evidencia |
| Telegram | Canal de notificación candidato | Pendiente de prueba |

No publicar credenciales, tokens, IP públicas ni datos sensibles.
