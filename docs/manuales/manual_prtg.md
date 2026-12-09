# Manual de implementación preliminar

Estado: procedimiento propuesto, no ejecución certificada.

1. Confirmar edición, versión y requisitos del servidor PRTG en el [manual oficial](https://www.paessler.com/manuals/prtg).
2. Preparar un equipo compatible para el núcleo PRTG; registrar ubicación y recursos.
3. En Alpine verificar `cat /etc/os-release`, `ip addr`, `free -m`, `df -h`, `top` y, si aplica, `docker ps`.
4. Verificar conectividad desde el equipo PRTG.
5. Crear dispositivo en PRTG con nombre consistente.
6. Agregar sensor Ping y sensores de recursos compatibles; revisar requisitos SSH/SNMP antes de habilitarlos.
7. Si hay Nginx de laboratorio, agregar sensor HTTP con URL y puerto reales.
8. Definir umbrales e intervalos tras observar la línea base.
9. Configurar notificación de prueba; si se utiliza Telegram, verificar recepción sin publicar token ni identificador del chat.
10. Ejecutar el [plan de pruebas](../pruebas/plan_pruebas_prtg.md) y guardar evidencias.

No almacenar contraseñas ni tokens. Contactar al responsable antes de modificar firewall o detener servicios.

## Avance verificado — 09/12/2026

El despliegue observado utiliza Oracle VirtualBox (VM Alpine de 2048 MB), no Proxmox. PRTG se instaló mediante instalador Windows; ubicación física y versión 26.4.126.1836+. Net-SNMP instalado en Alpine. Cuatro sensores finales OK: tiempo de actividad SNMP v2 (76 s), carga media Linux SNMP v2 (0,34 a 1 minuto), Meminfo SNMP v2 (96 % de memoria disponible) y Ping (4 ms). La carga media no equivale a porcentaje de CPU. El sensor de disco falló con -2003 y no figura en la lista final. Se observaron errores de comunicación SNMP y posteriores recuperaciones; Telegram recibió mensajes de prueba, escalación y recuperación a las 15:22. No se demuestra una caída HTTP ni contraste independiente de métricas.

Ver [registro de evidencias](../../evidencias/README.md).

## Validación complementaria (09/12/2026)

PRTG versión 26.4.126.1836+; SNMP v2c, puerto 161, espera 5 s, intervalo 60 s. Plantilla Telegram activa, envío inmediato sin resumen; acción HTTP POST con SNI y HTTP 1.0. No se incluyen credenciales. A las 15:25 se recibió advertencia Ping, a las 15:26 transición a fallo, a las 15:27 fallaron carga y memoria, a las 15:28 tiempo de actividad. La captura complementaria muestra los cuatro sensores en fallo, Ping con destino inaccesible y SNMP con timeout. La recuperación anterior de las 15:22 está documentada; no se demuestra una recuperación posterior a esta nueva caída. Disco y contraste de métricas siguen pendientes.
