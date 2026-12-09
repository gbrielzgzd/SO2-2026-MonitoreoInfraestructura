# Plan de pruebas de aceptación

Resultados observados el 09/12/2026; pruebas adicionales pendientes. Ejecutar únicamente sobre infraestructura de laboratorio autorizada.

| ID | Prueba | Criterio de aceptación | Estado |
|---|---|---|---|
| P01 | Instalación | Consola accesible y versión documentada | Parcial: versión 26.4.126.1836+ confirmada |
| P02 | Dispositivo | Alpine registrado y alcanzable | Demostrado |
| P03 | Disponibilidad | Detectar respuesta y fallo controlado | Parcial: Ping OK y fallo SNMP observado |
| P04 | CPU | Lectura contrastada con top | Parcial: carga media 0,34 |
| P05 | RAM | Lectura contrastada con free -m | Parcial: 96 % disponible |
| P06 | Disco | Lectura contrastada con df -h | Fallo -2003 |
| P07 | HTTP | Detectar caída y recuperación de servicio de prueba | Pendiente |
| P08 | Alerta | Notificación recibida y registrada | Demostrado en Telegram |
| P09 | Evidencias | Capturas fechadas y sin secretos | Selección registrada |

Registrar fecha, sensor, valor esperado, observado, resultado, responsable y ruta de evidencia. Restaurar el servicio tras cualquier prueba de fallo. No confundir carga media con porcentaje de CPU ni disponibilidad ICMP con disponibilidad HTTP.

## Avance verificado — 09/12/2026

El despliegue observado utiliza Oracle VirtualBox (VM Alpine de 2048 MB), no Proxmox. PRTG se instaló mediante instalador Windows; ubicación física y versión 26.4.126.1836+. Net-SNMP instalado en Alpine. Cuatro sensores finales OK: tiempo de actividad SNMP v2 (76 s), carga media Linux SNMP v2 (0,34 a 1 minuto), Meminfo SNMP v2 (96 % de memoria disponible) y Ping (4 ms). La carga media no equivale a porcentaje de CPU. El sensor de disco falló con -2003 y no figura en la lista final. Se observaron errores de comunicación SNMP y posteriores recuperaciones; Telegram recibió mensajes de prueba, escalación y recuperación a las 15:22. No se demuestra una caída HTTP ni contraste independiente de métricas.

Ver [registro de evidencias](../../evidencias/README.md).

## Validación complementaria (09/12/2026)

PRTG versión 26.4.126.1836+; SNMP v2c, puerto 161, espera 5 s, intervalo 60 s. Plantilla Telegram activa, envío inmediato sin resumen; acción HTTP POST con SNI y HTTP 1.0. No se incluyen credenciales. A las 15:25 se recibió advertencia Ping, a las 15:26 transición a fallo, a las 15:27 fallaron carga y memoria, a las 15:28 tiempo de actividad. La captura complementaria muestra los cuatro sensores en fallo, Ping con destino inaccesible y SNMP con timeout. La recuperación anterior de las 15:22 está documentada; no se demuestra una recuperación posterior a esta nueva caída. Disco y contraste de métricas siguen pendientes.
