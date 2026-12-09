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
