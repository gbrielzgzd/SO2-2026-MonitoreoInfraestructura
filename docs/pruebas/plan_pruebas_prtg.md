# Plan de pruebas de aceptación

Todos los resultados están pendientes de evidencia. Ejecutar únicamente sobre infraestructura de laboratorio autorizada.

| ID | Prueba | Criterio de aceptación | Estado |
|---|---|---|---|
| P01 | Instalación | Consola accesible y versión documentada | Pendiente |
| P02 | Dispositivo | Alpine registrado y alcanzable | Pendiente |
| P03 | Disponibilidad | Detectar respuesta y fallo controlado | Pendiente |
| P04 | CPU | Lectura contrastada con top | Pendiente |
| P05 | RAM | Lectura contrastada con free -m | Pendiente |
| P06 | Disco | Lectura contrastada con df -h | Pendiente |
| P07 | HTTP | Detectar caída y recuperación de servicio de prueba | Pendiente |
| P08 | Alerta | Notificación recibida y registrada | Pendiente |
| P09 | Evidencias | Capturas fechadas y sin secretos | Pendiente |

Registrar fecha, sensor, valor esperado, observado, resultado, responsable y ruta de evidencia. Restaurar el servicio tras cualquier prueba de fallo. No confundir carga media con porcentaje de CPU ni disponibilidad ICMP con disponibilidad HTTP.
