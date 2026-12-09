# Plataforma de Monitoreo de Infraestructura TI

Proyecto académico de **Sistemas Operativos II (SO2-2026)**.  
**Equipo:** LGS SecOps.


## Avance verificado — 09/12/2026

El despliegue observado utiliza Oracle VirtualBox (VM Alpine de 2048 MB), no Proxmox. PRTG se instaló mediante instalador Windows; ubicación física y versión 26.4.126.1836+. Net-SNMP instalado en Alpine. Cuatro sensores finales OK: tiempo de actividad SNMP v2 (76 s), carga media Linux SNMP v2 (0,34 a 1 minuto), Meminfo SNMP v2 (96 % de memoria disponible) y Ping (4 ms). La carga media no equivale a porcentaje de CPU. El sensor de disco falló con -2003 y no figura en la lista final. Se observaron errores de comunicación SNMP y posteriores recuperaciones; Telegram recibió mensajes de prueba, escalación y recuperación a las 15:22. No se demuestra una caída HTTP ni contraste independiente de métricas.

Ver [registro de evidencias](evidencias/README.md).


## Descripción del proyecto

El proyecto propone implementar una plataforma de monitoreo para supervisar la infraestructura TI del entorno académico, previsto con Proxmox y máquinas virtuales Linux. El objetivo es observar la disponibilidad de los equipos y el uso de sus recursos para identificar oportunamente posibles problemas.

De acuerdo con el cambio de herramienta comunicado por el equipo, la solución se plantea con **PRTG Network Monitor** como herramienta principal. La supervisión se organizará mediante dispositivos y sensores compatibles con cada sistema.

 > **Estado actual:** implementación parcial demostrada, pendiente de validación completa.nica pendiente de instalación y validación. Las métricas descritas son objetivos por comprobar; no se afirma que PRTG esté instalado ni que los sensores estén funcionando.

## Objetivo general

Proponer una solución de monitoreo basada en PRTG que permita supervisar la disponibilidad y el uso de recursos de la infraestructura seleccionada, registrar resultados y generar alertas cuando se detecten condiciones que requieran atención.

### Objetivos específicos

- Identificar los servidores, máquinas virtuales y servicios que se incluirán en el monitoreo.
- Evaluar y configurar sensores compatibles con los equipos seleccionados.
- Obtener, cuando la configuración y los permisos lo permitan, indicadores de CPU, memoria RAM, almacenamiento y disponibilidad.
- Definir umbrales de alerta apropiados para los indicadores seleccionados.
- Documentar la configuración y validar el funcionamiento mediante pruebas reproducibles.
- Conservar evidencias de los resultados sin publicar contraseñas, tokens ni otros secretos.

## Herramienta de monitoreo: PRTG Network Monitor

PRTG Network Monitor es una plataforma que permite supervisar dispositivos y servicios mediante sensores. Cada sensor comprueba indicadores concretos, como disponibilidad, tráfico, uso de recursos o estado de servicios, de acuerdo con el protocolo y el tipo de equipo.

La selección de sensores dependerá de la tecnología monitoreada, la conectividad, los permisos disponibles y las funciones admitidas por la versión instalada. Por tanto, no se presupone que todos los indicadores estén disponibles automáticamente.

## Indicadores que se desean monitorear

| Indicador | Propósito | Validación necesaria |
|---|---|---|
| Disponibilidad | Detectar si un equipo o servicio responde. | Elegir un sensor y método de comprobación adecuado; verificar estados disponibles y no disponibles. |
| CPU | Observar la utilización del procesador. | Confirmar que el sistema exponga la métrica mediante un método compatible y autorizado. |
| Memoria RAM | Identificar consumo elevado o falta de memoria. | Configurar un sensor compatible y contrastar sus datos con el sistema monitoreado. |
| Disco | Revisar espacio utilizado, libre o estado del almacenamiento, según el sensor. | Confirmar qué métrica entrega el sensor y comprobarla en el equipo objetivo. |
| Alertas | Avisar cuando un indicador supere un umbral o un servicio deje de responder. | Probar una condición controlada y comprobar que se genere la notificación. |

No necesariamente se obtendrán todos los indicadores con un único sensor. La disponibilidad de cada uno depende del dispositivo, del método de acceso y de la versión instalada.

## Alcance propuesto

### Incluido

- Preparar una instancia de PRTG en un equipo compatible con los requisitos oficiales de la versión elegida.
- Registrar los dispositivos y servicios que el equipo tenga autorización para monitorear.
- Seleccionar y configurar sensores para disponibilidad y, cuando sea técnicamente posible, CPU, RAM y disco.
- Establecer umbrales iniciales de alerta y ajustarlos después de observar el comportamiento real.
- Revisar estados, datos históricos y alertas desde la interfaz de PRTG.
- Documentar la configuración, las limitaciones, las pruebas y las evidencias.

### Fuera del alcance hasta contar con confirmación

- Afirmar que PRTG ya está instalado, configurado o funcionando sin evidencias.
- Asegurar compatibilidad con cada componente del entorno sin probar el sensor correspondiente.
- Publicar direcciones, credenciales o datos de infraestructura que puedan comprometer la seguridad.
- Implementar cambios en producción sin autorización del responsable del entorno.

## Diseño de implementación propuesto

1. **Inventario:** identificar las máquinas virtuales Linux, el host o entorno Proxmox y los servicios que se pueden monitorear.
2. **Revisión de requisitos:** comprobar los requisitos oficiales de PRTG y elegir dónde se ejecutará.
3. **Conectividad y permisos:** verificar rutas de red, firewall y el método autorizado para consultar cada equipo.
4. **Alta de dispositivos:** registrar los objetivos de monitoreo en PRTG.
5. **Selección de sensores:** escoger sensores apropiados para disponibilidad y para las métricas de recursos soportadas.
6. **Configuración inicial:** establecer intervalos de sondeo y umbrales razonables para evitar alertas excesivas.
7. **Pruebas:** validar cada sensor por separado y registrar los resultados.
8. **Documentación:** guardar capturas, configuración no sensible, observaciones y problemas encontrados.
9. **Revisión:** ajustar sensores y umbrales según la evidencia obtenida.

La supervisión de Proxmox y de las máquinas virtuales Linux debe validarse específicamente. Antes de elegir un sensor se comprobarán en el manual de PRTG su compatibilidad y requisitos de acceso.

## Requisitos funcionales propuestos

| ID | Requisito | Criterio de aceptación |
|---|---|---|
| RF-01 | Registrar los dispositivos seleccionados. | Los dispositivos autorizados aparecen configurados en PRTG con identificación clara. |
| RF-02 | Comprobar disponibilidad. | El sensor refleja correctamente un caso disponible y un caso no disponible controlado. |
| RF-03 | Consultar CPU. | Un sensor compatible entrega valores contrastados con una fuente del sistema objetivo. |
| RF-04 | Consultar memoria RAM. | Un sensor compatible entrega valores verificables de memoria. |
| RF-05 | Consultar almacenamiento. | Un sensor compatible muestra la métrica de disco definida para el alcance. |
| RF-06 | Generar alertas. | Se demuestra una alerta ante una condición de prueba documentada. |
| RF-07 | Conservar evidencia. | Se almacenan capturas y resultados sin secretos ni información sensible innecesaria. |

RF-03, RF-04 y RF-05 solo se considerarán cumplidos cuando exista evidencia de que los sensores obtienen datos correctos.

## Plan de pruebas

- **Servicio de monitoreo:** verificar que PRTG esté instalado y que sus servicios estén activos.
- **Conectividad:** comprobar que el equipo de monitoreo pueda alcanzar los objetivos autorizados.
- **Disponibilidad:** validar el sensor frente a un objetivo accesible y un caso de fallo controlado.
- **CPU:** comparar los valores reportados por PRTG con una fuente de referencia del equipo monitoreado.
- **RAM:** contrastar la lectura del sensor con el estado de memoria del sistema.
- **Disco:** verificar que el sensor represente correctamente la métrica de almacenamiento seleccionada.
- **Alertas:** confirmar que una condición de prueba genere el estado o la notificación configurada.
- **Evidencias:** registrar fecha, objetivo, sensor, resultado esperado, resultado observado y observaciones.

Cada prueba debe marcarse como aprobada, fallida o pendiente. Los resultados no deben modificarse para aparentar que una prueba fue exitosa.

## Requisitos no funcionales y seguridad

- Limitar el monitoreo a equipos para los que el equipo tenga autorización.
- Utilizar credenciales con los permisos mínimos necesarios.
- No almacenar contraseñas, tokens, claves privadas ni credenciales en GitHub.
- Restringir el acceso a la consola de PRTG y a sus notificaciones según las necesidades del equipo.
- Mantener nombres de dispositivos y sensores consistentes.
- Documentar la versión instalada y los cambios relevantes de configuración.
- Considerar la licencia, los límites de sensores y los requisitos del sistema antes del despliegue.

## Riesgos y aspectos pendientes

- **Compatibilidad:** algunos sensores pueden requerir protocolos, agentes, permisos o configuraciones específicas.
- **Acceso de red:** reglas de firewall o rutas pueden impedir que PRTG consulte los dispositivos.
- **Permisos:** los datos de CPU, RAM o disco pueden no estar disponibles sin habilitar un método de consulta autorizado.
- **Licenciamiento y recursos:** se debe comprobar que la versión seleccionada y la capacidad del equipo sean suficientes para el número de sensores previsto.
- **Alertas excesivas:** umbrales o intervalos inadecuados pueden generar notificaciones innecesarias.
- **Estado real desconocido:** la documentación disponible no demuestra que PRTG haya sido instalado ni probado; el estado debe actualizarse cuando exista evidencia.

## Evidencias que se deben incorporar

- Versión y estado de instalación de PRTG.
- Inventario de dispositivos autorizados para monitoreo.
- Lista de sensores configurados y explicación de su propósito.
- Capturas de estados y valores obtenidos.
- Resultados de las pruebas de disponibilidad, CPU, RAM, disco y alertas.
- Problemas encontrados y medidas correctivas aplicadas.
- Configuración relevante sin contraseñas ni secretos.

## Equipo de trabajo

- **Gabriel Zerpa** — Product Owner.
- **Leonardo Sebastian Garcia Mendoza** — Developer.
- **Alvaro Santiago Beltran Menini** — Scrum Master.

Las responsabilidades se mantienen según la información registrada en el repositorio. Los entregables concretos por persona deben acordarse dentro del equipo.

## Documentación del repositorio

- [Informe técnico de monitoreo con PRTG](docs/proyecto/informe/informe_prtg.md)
- [Cuestionario de aprobación y estado del proyecto](docs/cuestionario_aprobacion.md)
- [Definición del MVP y requisitos propuestos](docs/mvp_requisitos.md)

El informe técnico contiene el desarrollo detallado de la propuesta, el alcance, los indicadores, los requisitos, el plan de pruebas y las referencias.

## Documentación vigente propuesta y seguimiento

- [MVP PRTG](docs/requisitos/mvp_prtg.md)
- [Arquitectura y flujo de monitoreo](docs/arquitectura/arquitectura_prtg.md)
- [Manual preliminar](docs/manuales/manual_prtg.md)
- [Plan de pruebas](docs/pruebas/plan_pruebas_prtg.md)
- [Backlog](docs/proyecto/backlog.md)
- [Cronograma](docs/proyecto/gantt/cronograma.md)
- [Registro de evidencias](evidencias/README.md)

Los documentos de Prometheus se conservan como antecedentes históricos; no representan el alcance vigente propuesto. La aprobación docente y los resultados de ejecución deben confirmarse con evidencias.

## Referencias oficiales

- [PRTG Network Monitor](https://www.paessler.com/prtg)
- [Manual de PRTG](https://www.paessler.com/manuals/prtg)
- [Documentación de sensores de PRTG](https://www.paessler.com/manuals/prtg/sensors)

## Validación complementaria (09/12/2026)

PRTG versión 26.4.126.1836+; SNMP v2c, puerto 161, espera 5 s, intervalo 60 s. Plantilla Telegram activa, envío inmediato sin resumen; acción HTTP POST con SNI y HTTP 1.0. No se incluyen credenciales. A las 15:25 se recibió advertencia Ping, a las 15:26 transición a fallo, a las 15:27 fallaron carga y memoria, a las 15:28 tiempo de actividad. La captura complementaria muestra los cuatro sensores en fallo, Ping con destino inaccesible y SNMP con timeout. La recuperación anterior de las 15:22 está documentada; no se demuestra una recuperación posterior a esta nueva caída. Disco y contraste de métricas siguen pendientes.
