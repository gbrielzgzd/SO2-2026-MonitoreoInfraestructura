# Evidencias — 09/12/2026

Se revisaron 78 capturas entregadas por Gabriel. Se incorporan siete representativas, recortadas cuando procede para reducir exposición de información. No se publican capturas de configuración con comunidades SNMP, URLs de bot o identificadores de chat.

| Evidencia | Resultado |
|---|---|
| [01 VirtualBox](2026-12-09/01_virtualbox.jpg) | VM Alpine con 2048 MB |
| [02 Net-SNMP](2026-12-09/02_instalacion_snmp.jpg) | Instalación exitosa tras elevar privilegios |
| [03 Instalación PRTG](2026-12-09/03_instalacion_prtg.jpg) | Instalador Windows, Npcap |
| [04 Fallo disco](2026-12-09/04_fallo_disco.jpg) | Error -2003 |
| [05 Fallo SNMP](2026-12-09/05_fallo_snmp.jpg) | Timeout de tiempo de actividad y carga |
| [06 Estado final](2026-12-09/06_sensores_operativos.jpg) | Cuatro sensores OK |
| [07 Telegram](2026-12-09/07_alertas_telegram.jpg) | Alertas de escalación y recuperación recibidas |

Pendiente: métrica de disco operativa, contraste independiente de CPU/RAM y prueba HTTP si corresponde.

## Validación complementaria (09/12/2026)

PRTG versión 26.4.126.1836+; SNMP v2c, puerto 161, espera 5 s, intervalo 60 s. Plantilla Telegram activa, envío inmediato sin resumen; acción HTTP POST con SNI y HTTP 1.0. No se incluyen credenciales. A las 15:25 se recibió advertencia Ping, a las 15:26 transición a fallo, a las 15:27 fallaron carga y memoria, a las 15:28 tiempo de actividad. La captura complementaria muestra los cuatro sensores en fallo, Ping con destino inaccesible y SNMP con timeout. La recuperación anterior de las 15:22 está documentada; no se demuestra una recuperación posterior a esta nueva caída. Disco y contraste de métricas siguen pendientes.

### Nuevas capturas (datos sensibles ocultos)
- [08_plantilla_telegram.jpg](2026-12-09/08_plantilla_telegram.jpg)
- [09_plantillas_activas.jpg](2026-12-09/09_plantillas_activas.jpg)
- [10_accion_http.jpg](2026-12-09/10_accion_http.jpg)
- [11_snmp.jpg](2026-12-09/11_snmp.jpg)
- [12_inventario.jpg](2026-12-09/12_inventario.jpg)
- [13_dispositivo.jpg](2026-12-09/13_dispositivo.jpg)
- [14_alertas_caida.jpg](2026-12-09/14_alertas_caida.jpg)
- [15_sensores_caidos.jpg](2026-12-09/15_sensores_caidos.jpg)
