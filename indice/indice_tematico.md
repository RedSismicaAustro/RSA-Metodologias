---
tipo: indice_maestro
actualizado: 2026-12-23
version: 2.0
published: false
---

# Índice de Conocimiento RSA

Índice federado del exocortex de la Red Sísmica del Austro.
Las sesiones se referencian por usuario usando el formato `@Usuario: ruta/relativa/archivo.md`.
Para resolver rutas, consulta `catalogo_contribuidores.md`.

---

## Contextos Técnicos (Código y Arquitectura)

- **acelerografo**:
  - `binary_to_mseed.py`: Convierte archivos binarios del acelerógrafo a formato miniSEED con dispersión O(N), preservación de fase, deduplicación, purga de glitches SPI y resiliencia ante archivos truncados por corte de energía → [RSA-Acelerografo/docs/context/binary_to_mseed_context.md](https://github.com/RedSismicaAustro/RSA-Acelerografo/blob/main/docs/context/binary_to_mseed_context.md)
  - `test_binary_to_mseed.py`: Suite de 13 pruebas unitarias sintéticas (T1 a T12) para certificar rendimiento O(N) sin livelock, integridad de fase, cruces de medianoche, purga de glitches SPI y resiliencia ante apagón en binary_to_mseed → [RSA-Acelerografo/docs/context/test_binary_to_mseed_context.md](https://github.com/RedSismicaAustro/RSA-Acelerografo/blob/main/docs/context/test_binary_to_mseed_context.md)
  - `extract_segment.py`: Extrae segmentos de tiempo de archivos miniSEED → [RSA-Acelerografo/docs/context/extract_segment_context.md](https://github.com/RedSismicaAustro/RSA-Acelerografo/blob/main/docs/context/extract_segment_context.md)
  - `event_extractor.py`: Orquestador de extracción de eventos desde el ring buffer y miniSEED → [RSA-Acelerografo/docs/context/event_extractor_context.md](https://github.com/RedSismicaAustro/RSA-Acelerografo/blob/main/docs/context/event_extractor_context.md)
  - `firmware`: Firmware del acelerógrafo (C) → [RSA-Acelerografo/docs/context/firmware_context.md](https://github.com/RedSismicaAustro/RSA-Acelerografo/blob/main/docs/context/firmware_context.md)
  - `frame_decoder.py`: Decodificador y validador de tramas binarias de 2506 bytes del acelerógrafo → [RSA-Acelerografo/docs/context/frame_decoder_context.md](https://github.com/RedSismicaAustro/RSA-Acelerografo/blob/main/docs/context/frame_decoder_context.md)
  - `gestor_archivos_acq.py`: Gestor de archivos de adquisición con cerrojo flock aislado en tmp-files/, discriminación de permisos, DNS real, colas prioritarias, desalojo dinámico iterativo y saneamiento JSON → [RSA-Acelerografo/docs/context/gestor_archivos_acq_context.md](https://github.com/RedSismicaAustro/RSA-Acelerografo/blob/main/docs/context/gestor_archivos_acq_context.md)
  - `subir_archivo.py`: Cliente y motor de subida a Google Drive API v3 con timeout Http 60s, reintentos exponenciales, registro de estados y autenticación OAuth2 → [RSA-Acelerografo/docs/context/subir_archivo_context.md](https://github.com/RedSismicaAustro/RSA-Acelerografo/blob/main/docs/context/subir_archivo_context.md)
  - `registrocontinuo.sh`: Script Bash orquestador del pipeline horario de adquisición continua con control systemd, conversión miniSEED, guarda de concurrencia y purga de cerrojos → [RSA-Acelerografo/docs/context/registrocontinuo_context.md](https://github.com/RedSismicaAustro/RSA-Acelerografo/blob/main/docs/context/registrocontinuo_context.md)
  - `procesar_y_subir_pendientes.py`: Herramienta desacoplada de conversión y subida con flags unificados (--convert-only, --upload-only), fail-fast DNS, guarda de disco (<10%) y purga de .dat por .mseed local → [RSA-Acelerografo/docs/context/procesar_y_subir_pendientes_context.md](https://github.com/RedSismicaAustro/RSA-Acelerografo/blob/main/docs/context/procesar_y_subir_pendientes_context.md)
  - `empaquetar_archivos.py`: Módulo de empaquetado diario a tar.gz, verificación criptográfica unificada sha256 y purga de fuentes para exportación SFTP → [RSA-Acelerografo/docs/context/empaquetar_archivos_context.md](https://github.com/RedSismicaAustro/RSA-Acelerografo/blob/main/docs/context/empaquetar_archivos_context.md)
  - `empaquetar.sh`: Wrapper CLI global (/usr/local/bin/empaquetar) para empaquetado diario y exportación SFTP → [RSA-Acelerografo/docs/context/empaquetar_context.md](https://github.com/RedSismicaAustro/RSA-Acelerografo/blob/main/docs/context/empaquetar_context.md)
  - `drive_status_manager.py`: Gestor de persistencia thread-safe del registro de subidas a Google Drive con operaciones atómicas y poda de archivos inexistentes → [RSA-Acelerografo/docs/context/drive_status_manager_context.md](https://github.com/RedSismicaAustro/RSA-Acelerografo/blob/main/docs/context/drive_status_manager_context.md)
  - `acquisition_watchdog.py`: Monitor de latencia y salud de adquisición del Ring Buffer con emisión periódica de estado en MQTT → [RSA-Acelerografo/docs/context/acquisition_watchdog_context.md](https://github.com/RedSismicaAustro/RSA-Acelerografo/blob/main/docs/context/acquisition_watchdog_context.md)
  - `sensor_watchdog.py`: Auditor periódico de integridad física del acelerómetro triaxial en reposo y sincronización de reloj → [RSA-Acelerografo/docs/context/sensor_watchdog_context.md](https://github.com/RedSismicaAustro/RSA-Acelerografo/blob/main/docs/context/sensor_watchdog_context.md)
  - `drive_watchdog.py`: Auditor periódico de sincronización MiniSEED con Google Drive, detección de backlog, espacio en disco y validación física contra falsos positivos → [RSA-Acelerografo/docs/context/drive_watchdog_context.md](https://github.com/RedSismicaAustro/RSA-Acelerografo/blob/main/docs/context/drive_watchdog_context.md)
  - `stream_processor.py`: Daemon de lectura de /tmp/my_pipe al Ring Buffer con arquitectura self-healing que detecta inodos huérfanos y se reconecta automáticamente en caliente → [RSA-Acelerografo/docs/context/stream_processor_context.md](https://github.com/RedSismicaAustro/RSA-Acelerografo/blob/main/docs/context/stream_processor_context.md)
  - `diagnostico.sh`: Script CLI de diagnóstico automatizado de salud, pipeline SPI, sensor y Drive con síntesis ejecutiva y soporte raw → [RSA-Acelerografo/docs/context/diagnostico_context.md](https://github.com/RedSismicaAustro/RSA-Acelerografo/blob/main/docs/context/diagnostico_context.md)
  - `ayuda.sh`: Guía interactiva CLI para control de adquisición, daemons en Supervisor, sincronización Drive, conversión offline, empaquetado SFTP y diagnóstico → [RSA-Acelerografo/docs/context/ayuda_context.md](https://github.com/RedSismicaAustro/RSA-Acelerografo/blob/main/docs/context/ayuda_context.md)
  - `mqtt_coordinator.py`: Agente MQTT daemon en Raspberry Pi; maneja telemetría unificada a 5 min (hardware, acquisition, sensor, drive), comando de seguridad stop_acquisition_safety y detecciones GPD locales → [RSA-Acelerografo/docs/context/mqtt_coordinator_context.md](https://github.com/RedSismicaAustro/RSA-Acelerografo/blob/main/docs/context/mqtt_coordinator_context.md)
  - `event_logger.py`: Registro CSV mensual thread-safe de detecciones sísmicas GPD, compartido entre worker y coordinador MQTT → [RSA-Acelerografo/docs/context/event_logger_context.md](https://github.com/RedSismicaAustro/RSA-Acelerografo/blob/main/docs/context/event_logger_context.md)
  - `structured_logger.py`: Logger estructurado con niveles personalizados y métodos semánticos por dominio (MQTT, GPD, telemetría, ring buffer) → [RSA-Acelerografo/docs/context/structured_logger_context.md](https://github.com/RedSismicaAustro/RSA-Acelerografo/blob/main/docs/context/structured_logger_context.md)
  - `mseed_event_extractor.py`: Extractor de eventos miniSEED → [RSA-Acelerografo/docs/context/mseed_event_extractor_context.md](https://github.com/RedSismicaAustro/RSA-Acelerografo/blob/main/docs/context/mseed_event_extractor_context.md)
  - `mseed_event_inspector.py`: Inspector de eventos miniSEED → [RSA-Acelerografo/docs/context/mseed_event_inspector_context.md](https://github.com/RedSismicaAustro/RSA-Acelerografo/blob/main/docs/context/mseed_event_inspector_context.md)
  - `registro_continuo.py`: Registro continuo de datos sísmicos (v4.5.0 en C) gobernado por systemd con auto-reinicio y reseteo por hardware dsPIC → [RSA-Acelerografo/docs/context/registro_continuo_context.md](https://github.com/RedSismicaAustro/RSA-Acelerografo/blob/main/docs/context/registro_continuo_context.md)
  - `wait_for_ntp.sh`: Helper de espera activa con timeout (120 s) para sincronización NTP en ExecStartPre de systemd → [RSA-Acelerografo/docs/context/wait_for_ntp_context.md](https://github.com/RedSismicaAustro/RSA-Acelerografo/blob/main/docs/context/wait_for_ntp_context.md)
  - `gpd_stream_worker.py`: Daemon de inferencia GPD en tiempo real — buffer 8 s, TFLite, bifurcación online/offline, registro CSV mensual y extracción autónoma (Fase 4) → [RSA-Acelerografo/docs/context/gpd_stream_worker_context.md](https://github.com/RedSismicaAustro/RSA-Acelerografo/blob/main/docs/context/gpd_stream_worker_context.md)
  - `ring_buffer_store.py`: Almacén rotativo FIFO de tramas en disco con consultas temporales → [RSA-Acelerografo/docs/context/ring_buffer_store_context.md](https://github.com/RedSismicaAustro/RSA-Acelerografo/blob/main/docs/context/ring_buffer_store_context.md)
  - `shared_memory_publisher.py`: Publica y lee tramas decodificadas del acelerógrafo a memoria compartida (/dev/shm) usando Seqlock → [RSA-Acelerografo/docs/context/shared_memory_publisher_context.md](https://github.com/RedSismicaAustro/RSA-Acelerografo/blob/main/docs/context/shared_memory_publisher_context.md)
  - `signal_preprocessor.py`: Módulo de downsampling (250 a 100 Hz), filtrado Butterworth pasabanda y normalización para GPD → [RSA-Acelerografo/docs/context/signal_preprocessor_context.md](https://github.com/RedSismicaAustro/RSA-Acelerografo/blob/main/docs/context/signal_preprocessor_context.md)
  - `normalizacion_canal_gpd.md`: Análisis técnico y contraste de la normalización por canal con el paper de Ross et al. (2018) → [RSA-Acelerografo/docs/analysis/normalizacion_canal_gpd.md](https://github.com/RedSismicaAustro/RSA-Acelerografo/blob/main/docs/analysis/normalizacion_canal_gpd.md)
  - `test_ring_buffer_store.py`: Pruebas unitarias de almacenamiento rotativo, retención FIFO y simulación de regresión temporal (cambio de día) → [RSA-Acelerografo/docs/context/test_ring_buffer_store_context.md](https://github.com/RedSismicaAustro/RSA-Acelerografo/blob/main/docs/context/test_ring_buffer_store_context.md)
  - `test_gestor_archivos_acq.py`: Suite de 10 pruebas unitarias para validación de cerrojo flock, permisos, rutas internas, resolución DNS real, exclusión de archivos activos y desalojo dinámico iterativo → [RSA-Acelerografo/docs/context/test_gestor_archivos_acq_context.md](https://github.com/RedSismicaAustro/RSA-Acelerografo/blob/main/docs/context/test_gestor_archivos_acq_context.md)
  - `web_context.md`: Entorno web de configuración (Flask/Vanilla JS) → [RSA-Acelerografo/docs/context/web_context.md](https://github.com/RedSismicaAustro/RSA-Acelerografo/blob/main/docs/context/web_context.md)
- **analisis-datos**:
  - `main.py`: Lanzador interactivo basado en menús que valida el entorno y ejecuta scripts de análisis de forma aislada. → [RSA-Analisis-Datos/docs/context/main_context.md](https://github.com/RedSismicaAustro/RSA-Analisis-Datos/blob/main/docs/context/main_context.md)
  - `mseed_event_extractor.py`: Interfaz gráfica interactiva para seleccionar, previsualizar y exportar eventos sísmicos en formato miniSEED. → [RSA-Analisis-Datos/docs/context/mseed_event_extractor_context.md](https://github.com/RedSismicaAustro/RSA-Analisis-Datos/blob/main/docs/context/mseed_event_extractor_context.md)
  - `mseed_event_inspector.py`: Interfaz gráfica para la visualización de formas de onda e inspección detallada de metadatos de archivos miniSEED. → [RSA-Analisis-Datos/docs/context/mseed_event_inspector_context.md](https://github.com/RedSismicaAustro/RSA-Analisis-Datos/blob/main/docs/context/mseed_event_inspector_context.md)
  - `detector_cable_1d.py`: Motor 1D determinista y subpíxel por mini-franjas y RANSAC acotado para detectar bordes y centro del cable de coordinómetros (inmune a bandas PWM, óxido, reflejos especulares y uniborde). → [RSA-Analisis-Datos/docs/context/detector_cable_1d_context.md](https://github.com/RedSismicaAustro/RSA-Analisis-Datos/blob/main/docs/context/detector_cable_1d_context.md)
  - `diagnostico_visual.py`: Generador compartido de paneles visuales de diagnóstico (600×460 px) con filas iluminadas, inliers/outliers y perfil 1D. → [RSA-Analisis-Datos/docs/context/diagnostico_visual_context.md](https://github.com/RedSismicaAustro/RSA-Analisis-Datos/blob/main/docs/context/diagnostico_visual_context.md)
  - `analizar_series_coordinometros.py`: Analizador por lotes paralelo e incremental (.jpg y .zip) con estabilización óptica de ancho W0 en [190, 265] px (Capa 1), ventana 61, rescate contra tramos sanos, fusión de preprocesadas y --recalibrar-csv. → [RSA-Analisis-Datos/docs/context/analizar_series_coordinometros_context.md](https://github.com/RedSismicaAustro/RSA-Analisis-Datos/blob/main/docs/context/analizar_series_coordinometros_context.md)
  - `nivelar_series_coordinometros.py`: Nivelador de series temporales (Capa 2) con enmascarado OPTICA_SEVERA, catálogo editable eventos_mantenimiento.csv, compensación MEDIANA_24H y regresión robusta Huber HS con niveles de embalse. → [RSA-Analisis-Datos/docs/context/nivelar_series_coordinometros_context.md](https://github.com/RedSismicaAustro/RSA-Analisis-Datos/blob/main/docs/context/nivelar_series_coordinometros_context.md)
  - `limpiar_tmp_diagnostico.py`: Utilidad segura con dry-run para limpiar paneles de diagnóstico y carpetas tmp/ vacías protegiendo originales. → [RSA-Analisis-Datos/docs/context/limpiar_tmp_diagnostico_context.md](https://github.com/RedSismicaAustro/RSA-Analisis-Datos/blob/main/docs/context/limpiar_tmp_diagnostico_context.md)
  - `visualizar_series_coordinometros.py`: Generador de tablero HTML interactivo 100 % offline (Plotly WebGL) con 3 subgráficos sincronizados (desplazamiento nivelado + crudo opcional + eventos, nivel del embalse y ancho óptico vs W0). → [RSA-Analisis-Datos/docs/context/visualizar_series_coordinometros_context.md](https://github.com/RedSismicaAustro/RSA-Analisis-Datos/blob/main/docs/context/visualizar_series_coordinometros_context.md)
  - `exportar_entrega_ingenieria.py`: Exportador autocontenido offline para Ingeniería Civil con CSV diarios (Original, Capa 1, Capa 2, embalse), consolidado matricial, LEEME_INGENIERIA.md y dashboard HTML simplificado con botones interactivos. → [RSA-Analisis-Datos/docs/context/exportar_entrega_ingenieria_context.md](https://github.com/RedSismicaAustro/RSA-Analisis-Datos/blob/main/docs/context/exportar_entrega_ingenieria_context.md)
  - `preprocesar_imagenes.py`: Herramienta de preprocesamiento de fotos oscuras/opacas (estiramiento, log, gamma, CLAHE, auto) con comparativa 2×3, entropía de Shannon y evaluación 1D. → [RSA-Analisis-Datos/docs/context/preprocesar_imagenes_context.md](https://github.com/RedSismicaAustro/RSA-Analisis-Datos/blob/main/docs/context/preprocesar_imagenes_context.md)
- **tig**:
  - `docker-compose-tig-mqtt`: Stack TIG con MQTT (Telegraf/InfluxDB/Grafana/Correlator/Event-Analyzer/DB-Sync) con perfiles multi-servidor → [RSA-Intern-TIG-MQTT/docs/context/docker-compose-tig-mqtt_context.md](https://github.com/RedSismicaAustro/RSA-Intern-TIG-MQTT/blob/main/docs/context/docker-compose-tig-mqtt_context.md)
  - `docker-compose-nodered`: Stack Node-RED con extracción manual y registro automático de metadatos en InfluxDB → [RSA-Intern-TIG-MQTT/docs/context/docker-compose-nodered_context.md](https://github.com/RedSismicaAustro/RSA-Intern-TIG-MQTT/blob/main/docs/context/docker-compose-nodered_context.md)
  - `regional_event_correlator`: Servicio daemon de correlación regional MQTT con sesión persistente (clean_session=False), emisión broadcast y metadatos a InfluxDB → [RSA-Intern-TIG-MQTT/docs/context/regional_event_correlator_context.md](https://github.com/RedSismicaAustro/RSA-Intern-TIG-MQTT/blob/main/docs/context/regional_event_correlator_context.md)
  - `event_analyzer`: Visualizador web interactivo (Streamlit + ObsPy + Plotly) con índice rápido en InfluxDB y clasificación cerrada MQTT → [RSA-Intern-TIG-MQTT/docs/context/event_analyzer_context.md](https://github.com/RedSismicaAustro/RSA-Intern-TIG-MQTT/blob/main/docs/context/event_analyzer_context.md)
  - `influx_client.py`: Módulo de consultas analíticas Flux y publicación de clasificaciones de eventos sísmicos con QoS 1 → [RSA-Intern-TIG-MQTT/docs/context/influx_client_context.md](https://github.com/RedSismicaAustro/RSA-Intern-TIG-MQTT/blob/main/docs/context/influx_client_context.md)
  - `fix_event_ids.py`: Script de migración retroactiva y sincronización temporal de event_id en InfluxDB v2 → [RSA-Intern-TIG-MQTT/docs/context/fix_event_ids_context.md](https://github.com/RedSismicaAustro/RSA-Intern-TIG-MQTT/blob/main/docs/context/fix_event_ids_context.md)
  - `backup_events.sh`: Protocolo de respaldo diario de InfluxDB (snapshot binario + CSV) con subida a Drive, rotación de 7 días y telemetría MQTT → [RSA-Intern-TIG-MQTT/docs/context/backup_events_context.md](https://github.com/RedSismicaAustro/RSA-Intern-TIG-MQTT/blob/main/docs/context/backup_events_context.md)
  - `restore_events.sh`: Protocolo de restauración destructiva de InfluxDB desde Google Drive con confirmación interactiva → [RSA-Intern-TIG-MQTT/docs/context/restore_events_context.md](https://github.com/RedSismicaAustro/RSA-Intern-TIG-MQTT/blob/main/docs/context/restore_events_context.md)
  - `mqtt_notify.py`: Microservicio en contenedor rsa-db-sync para publicación de telemetría de respaldos a MQTT con QoS 1 → [RSA-Intern-TIG-MQTT/docs/context/mqtt_notify_context.md](https://github.com/RedSismicaAustro/RSA-Intern-TIG-MQTT/blob/main/docs/context/mqtt_notify_context.md)
  - `manage_backup_timer.sh`: Gestor de instalación y control de automatización systemd agnóstico y portable con plantillas → [RSA-Intern-TIG-MQTT/docs/context/manage_backup_timer_context.md](https://github.com/RedSismicaAustro/RSA-Intern-TIG-MQTT/blob/main/docs/context/manage_backup_timer_context.md)
  - `telegraf.conf`: Configuración de recolección y ruteo dual de métricas de host y telemetría distribuida MQTT (estado, watchdog, sensor triaxial, drive y eventos) a InfluxDB v2 → [RSA-Intern-TIG-MQTT/docs/context/telegraf_context.md](https://github.com/RedSismicaAustro/RSA-Intern-TIG-MQTT/blob/main/docs/context/telegraf_context.md)
  - `seismic_monitor.json`: Dashboard principal de supervisión en matriz de 3 columnas con motor de votación jerárquico Flux y navegación directa a Health → [RSA-Intern-TIG-MQTT/docs/context/seismic_monitor_context.md](https://github.com/RedSismicaAustro/RSA-Intern-TIG-MQTT/blob/main/docs/context/seismic_monitor_context.md)
  - `health.json`: Dashboard analítico de diagnóstico detallado por estación en 4 filas colapsables (v13: deduplicación selectiva de transiciones, muestreo continuo triaxial 5 min y organize) → [RSA-Intern-TIG-MQTT/docs/context/health_context.md](https://github.com/RedSismicaAustro/RSA-Intern-TIG-MQTT/blob/main/docs/context/health_context.md)
- **edge-device**: (pendiente)
- **concentrador**:
  - `sincronizar_fotos_coordinometros.py`: Orquestador de transporte Ad-Hoc 802.11 IBSS con rsync incremental, barra de progreso en vivo, purga atómica condicionada y encadenamiento a ZIP → [RSA-Concentrador-Presas/docs/context/sincronizar_fotos_coordinometros_context.md](https://github.com/RedSismicaAustro/RSA-Concentrador-Presas/blob/main/docs/context/sincronizar_fotos_coordinometros_context.md)
  - `empaquetador_fotos.py`: Clasificador temporal de fotos en contenedores mensuales .zip con verificación CRC-32 y compatibilidad nativa Windows 11 → [RSA-Concentrador-Presas/docs/context/empaquetador_fotos_context.md](https://github.com/RedSismicaAustro/RSA-Concentrador-Presas/blob/main/docs/context/empaquetador_fotos_context.md)
  - `setup_adhoc_concentrador.py`: Aprovisionamiento idempotente de red Ad-Hoc IBSS Canal 5 con iw nativo, sincronización de hostname y reenvío IPv4 permanente → [RSA-Concentrador-Presas/docs/context/setup_adhoc_concentrador_context.md](https://github.com/RedSismicaAustro/RSA-Concentrador-Presas/blob/main/docs/context/setup_adhoc_concentrador_context.md)
  - `config.py`: Cargador de configuración y runtime con resolución recursiva de variables ${RSA_CONCENTRADOR_*} y desacoplamiento de Git → [RSA-Concentrador-Presas/docs/context/config_context.md](https://github.com/RedSismicaAustro/RSA-Concentrador-Presas/blob/main/docs/context/config_context.md)
- **coordinometro**:
  - `setup_adhoc_coordinometro.py`: Configuración Ad-Hoc 802.11 IBSS compatible con Python 3.5 en Raspbian Stretch con sincronización de hostname y verificación de enlace → [RSA-Coordinometro-Optico/docs/context/setup_adhoc_coordinometro_context.md](https://github.com/RedSismicaAustro/RSA-Coordinometro-Optico/blob/main/docs/context/setup_adhoc_coordinometro_context.md)
  - `migrar_nombres_fotos.py`: Herramienta de migración atómica secuencial de fotos a formato estándar <ESTACION>_YYYYMMDD_HHMMSS con cero duplicación en MicroSD → [RSA-Coordinometro-Optico/docs/context/migrar_nombres_fotos_context.md](https://github.com/RedSismicaAustro/RSA-Coordinometro-Optico/blob/main/docs/context/migrar_nombres_fotos_context.md)
  - `LeerArchivoJSON.py`: Módulo de configuración JSON y variables ${RSA_COORDINOMETRO_*} compatible con Python 3.5.3 → [RSA-Coordinometro-Optico/docs/context/LeerArchivoJSON_context.md](https://github.com/RedSismicaAustro/RSA-Coordinometro-Optico/blob/main/docs/context/LeerArchivoJSON_context.md)

---

## Sesiones por Entorno

- **acelerografo**:
  - @Milton: 2026/01/2026-01-15_optimizacion_logging.md, 2026/01/2026-01-28_correcion_bug_subida_drive.md, 2026/02/2026-02-03_refactorizacion_mqtt_coordinator.md, 2026/02/2026-02-11_migracion_trixie_bullseye.md, 2026/02/2026-02-23_conectividad_remota_estaciones.md, 2026/02/2026-02-24_planeacion_migracion_entornos_virtuales.md, 2026/04/2026-04-21_resolucion_bug_mqtt_coordinator.md, 2026/04/2026-04-23_configuracion_tailscale_estaciones.md, 2026/04/2026-04-24_reversion_debouncing_mqtt_coordinator.md, 2026/04/2026-04-27_correccion_deploy_acelerografo.md, 2026/05/2026-05-11_extraccion_remota_mqtt.md, 2026/05/2026-05-15_comandos_broadcast_mqtt.md, 2026/06/2026-06-03_unificacion_configuracion.md, 2026/06/2026-06-04_panel_web_config_fase4.md, 2026/06/2026-06-04_wifi_ap_seguro.md, 2026/06/2026-06-11_diagnostico_registro_continuo.md, 2026/06/2026-06-16_ring_buffer_acelerografo.md, 2026/06/2026-06-17_ring_buffer_fase4_event_extractor.md, 2026/06/2026-06-22_migracion_gui_analisis.md, 2026/06/2026-06-23_correccion_rotacion_ring_buffer.md, 2026/06/2026-06-30_shm_preprocesador_gpd.md, 2026/07/2026-07-02_worker_inferencia_gpd_fase3.md, 2026/07/2026-07-07_pipeline_extraccion_automatica_fase4.md, 2026/07/2026-07-07_configuracion_pruebas_fase5_gpd.md, 2026/07/2026-07-10_depuracion_gpd_logs.md, 2026/07/2026-07-15_depuracion_mqtt_gpd.md, 2026/09/2026-09-01_automatizacion_despliegue_acelerografo.md, 2026/09/2026-09-01_diagnostico_adquisicion_cha01.md, 2026/09/2026-09-02_resiliencia_pipeline_adquisicion.md, 2026/09/2026-09-03_sincronizacion_ntp_systemd.md, 2026/09/2026-09-10_modelo_alertas_visualizacion_grafana.md, 2026/09/2026-09-14_telemetria_sensor_drive_parada_seguridad.md, 2026/09/2026-09-15_self_healing_stream_processor_y_validacion_drive.md, 2026/09/2026-09-15_task_script_diagnostico_automatizado_telemetria.md, 2026/09/2026-09-17_optimizacion_registro_drive_y_diagnostico.md, 2026/09/2026-09-17_gobernanza_eventos_extraidos_y_store_and_forward.md, 2026/09/2026-09-18_heartbeat_telemetria_state.md, 2026/09/2026-09-21_despliegue_release_v452_canary.md, 2026/09/2026-09-23_diagnostico_red_drive_y_livelock_memoria.md, 2026/10/2026-10-01_evacuacion_drive_y_diagnostico_dns_cha02.md, 2026/10/2026-10-13_conversion_y_subida_resiliente_pendientes_drive.md, 2026/10/2026-10-16_blindaje_pipeline_drive_livelock_memoria.md, 2026/10/2026-10-19_robustecimiento_cerrojos_y_control_espacio_disco.md, 2026/10/2026-10-21_empaquetado_diario_contingencia_sftp_y_diagnostico_gaps.md, 2026/10/2026-10-23_refactorizacion_gaps_binary_to_mseed_y_blindaje_spi.md, 2026/10/2026-10-27_resiliencia_archivos_truncados_binary_to_mseed.md, 2026/12/2026-12-16_diagnostico_bcm2835_rpi4_stis.md
- **concentrador**:
  - @Milton: 2026/11/2026-11-11_arquitectura_distribuida_y_blueprints_concentrador.md, 2026/11/2026-11-16_red_adhoc_nl80211_coordinometros.md, 2026/11/2026-11-19_entorno_laboratorio_desacoplamiento_runtime_adhoc.md
- **coordinometro**:
  - @Milton: 2026/11/2026-11-19_entorno_laboratorio_desacoplamiento_runtime_adhoc.md, 2026/11/2026-11-26_despliegue_centralizado_coordinometros_offline.md, 2026/12/2026-12-11_herramientas_fotos_coordinometros_w11.md, 2026/12/2026-12-17_detector_1d_y_series_coordinometros.md, 2026/12/2026-12-22_nivelacion_embalse_y_entrega_ingenieria.md
- **edge-device**:
  - @Milton: 2026/04/2026-04-23_migracion_sensor_ultrasonico.md, 2026/07/2026-07-28_planificacion_pasantia_sensor_ultrasonico.md
- **entornos-virtuales**:
  - @Milton: 2026/05/2026-05-26_micromamba_w11.md, 2026/06/2026-06-22_migracion_gui_analisis.md
- **pasantias**:
  - @Milton: 2026/07/2026-07-15_planificacion_pasantias.md, 2026/07/2026-07-29_ensamblaje_red_monitorizacion_shm.md, 2026/07/2026-07-28_planificacion_pasantia_sensor_ultrasonico.md, 2026/09/2026-09-23_planificacion_red_monitorizacion_shm.md, 2026/09/2026-09-28_planificacion_pasantias_multiplexor_daq.md
- **tig**:
  - @Milton: 2026/02/2026-02-13_grafana_dashboard_persistence.md, 2026/02/2026-02-20_consolidacion_tig_mqtt.md, 2026/05/2026-05-12_nodered_dashboard_layout.md, 2026/05/2026-05-14_correccion_datos_duplicados_grafana.md, 2026/05/2026-05-15_estabilizacion_nodered_dashboard.md, 2026/05/2026-05-22_quiosco_grafana_seguro.md, 2026/07/2026-07-22_zona_horaria_nodered.md, 2026/07/2026-07-23_correlador_eventos_regionales_mqtt.md, 2026/07/2026-07-24_event_analyzer_fase1_streamlit.md, 2026/07/2026-07-31_despliegue_nuevo_servidor_ubuntu.md, 2026/08/2026-08-06_seleccion_calendario_downsampling_event_analyzer.md, 2026/08/2026-08-19_integracion_influxdb_event_analyzer_nodered.md, 2026/08/2026-08-21_diagnostico_resolucion_trazas_correlador_event_analyzer.md, 2026/08/2026-08-25_correccion_resolucion_trazas_migracion_influxdb.md, 2026/08/2026-08-26_plan_implementacion_fase5_respaldo_recuperacion.md, 2026/08/2026-08-27_respaldo_influxdb_multiservidor_fase5.md, 2026/08/2026-08-31_reubicacion_respaldos_influxdb_gdrive.md, 2026/09/2026-09-08_migracion_estaciones_influxdb_grafana.md, 2026/09/2026-09-10_modelo_alertas_visualizacion_grafana.md, 2026/09/2026-09-14_implementacion_alertas_visualizacion_grafana.md, 2026/09/2026-09-23_optimizacion_flux_health_dashboard.md, 2026/11/2026-11-06_migracion_servicios_rsa_monitor_sismico.md, 2026/11/2026-11-10_unificacion_docker_compose_modularizacion_y_release_v110.md

---

## Sesiones por Tema

- **adquisicion**:
  - @Milton: 2026/09/2026-09-01_diagnostico_adquisicion_cha01.md, 2026/09/2026-09-02_resiliencia_pipeline_adquisicion.md, 2026/09/2026-09-03_sincronizacion_ntp_systemd.md, 2026/09/2026-09-28_planificacion_pasantias_multiplexor_daq.md, 2026/11/2026-11-11_arquitectura_distribuida_y_blueprints_concentrador.md, 2026/11/2026-11-16_red_adhoc_nl80211_coordinometros.md, 2026/11/2026-11-19_entorno_laboratorio_desacoplamiento_runtime_adhoc.md, 2026/12/2026-12-16_diagnostico_bcm2835_rpi4_stis.md
- **alertas**:
  - @Milton: 2026/09/2026-09-10_modelo_alertas_visualizacion_grafana.md, 2026/09/2026-09-14_implementacion_alertas_visualizacion_grafana.md
- **almacenamiento**:
  - @Milton: 2026/09/2026-09-17_gobernanza_eventos_extraidos_y_store_and_forward.md, 2026/10/2026-10-19_robustecimiento_cerrojos_y_control_espacio_disco.md, 2026/10/2026-10-21_empaquetado_diario_contingencia_sftp_y_diagnostico_gaps.md, 2026/11/2026-11-19_entorno_laboratorio_desacoplamiento_runtime_adhoc.md, 2026/12/2026-12-11_herramientas_fotos_coordinometros_w11.md
- **arquitectura**:
  - @Milton: 2026/05/2026-05-15_comandos_broadcast_mqtt.md, 2026/11/2026-11-11_arquitectura_distribuida_y_blueprints_concentrador.md
- **automatizacion**:
  - @Milton: 2026/06/2026-06-03_unificacion_configuracion.md, 2026/09/2026-09-01_automatizacion_despliegue_acelerografo.md, 2026/09/2026-09-15_task_script_diagnostico_automatizado_telemetria.md, 2026/09/2026-09-17_optimizacion_registro_drive_y_diagnostico.md, 2026/09/2026-09-21_despliegue_release_v452_canary.md
- **backups**:
  - @Milton: 2026/08/2026-08-26_plan_implementacion_fase5_respaldo_recuperacion.md, 2026/08/2026-08-27_respaldo_influxdb_multiservidor_fase5.md, 2026/08/2026-08-31_reubicacion_respaldos_influxdb_gdrive.md, 2026/11/2026-11-06_migracion_servicios_rsa_monitor_sismico.md
- **bash**:
  - @Milton: 2026/04/2026-04-27_correccion_deploy_acelerografo.md
- **bcm2835**:
  - @Milton: 2026/12/2026-12-16_diagnostico_bcm2835_rpi4_stis.md
- **bom**:
  - @Milton: 2026/07/2026-07-15_planificacion_pasantias.md
- **broadcast**:
  - @Milton: 2026/05/2026-05-15_comandos_broadcast_mqtt.md, 2026/07/2026-07-23_correlador_eventos_regionales_mqtt.md
- **bugfix**:
  - @Milton: 2026/01/2026-01-28_correcion_bug_subida_drive.md, 2026/04/2026-04-21_resolucion_bug_mqtt_coordinator.md, 2026/04/2026-04-24_reversion_debouncing_mqtt_coordinator.md, 2026/05/2026-05-14_correccion_datos_duplicados_grafana.md, 2026/06/2026-06-23_correccion_rotacion_ring_buffer.md, 2026/07/2026-07-10_depuracion_gpd_logs.md, 2026/07/2026-07-15_depuracion_mqtt_gpd.md
- **cloudflare**:
  - @Milton: 2026/02/2026-02-23_conectividad_remota_estaciones.md
- **configuracion**:
  - @Milton: 2026/06/2026-06-03_unificacion_configuracion.md, 2026/06/2026-06-04_panel_web_config_fase4.md, 2026/06/2026-06-23_correccion_rotacion_ring_buffer.md, 2026/07/2026-07-07_configuracion_pruebas_fase5_gpd.md
- **conectividad**:
  - @Milton: 2026/04/2026-04-23_configuracion_tailscale_estaciones.md
- **contingencias**:
  - @Milton: 2026/10/2026-10-21_empaquetado_diario_contingencia_sftp_y_diagnostico_gaps.md
- **correlador**:
  - @Milton: 2026/07/2026-07-23_correlador_eventos_regionales_mqtt.md, 2026/08/2026-08-21_diagnostico_resolucion_trazas_correlador_event_analyzer.md, 2026/08/2026-08-25_correccion_resolucion_trazas_migracion_influxdb.md, 2026/08/2026-08-27_respaldo_influxdb_multiservidor_fase5.md
- **db-sync**:
  - @Milton: 2026/09/2026-09-08_migracion_estaciones_influxdb_grafana.md
- **dashboards**:
  - @Milton: 2026/02/2026-02-13_grafana_dashboard_persistence.md, 2026/05/2026-05-15_estabilizacion_nodered_dashboard.md
- **dependencias**:
  - @Milton: 2026/02/2026-02-11_migracion_trixie_bullseye.md, 2026/02/2026-02-24_planeacion_migracion_entornos_virtuales.md, 2026/07/2026-07-10_depuracion_gpd_logs.md, 2026/11/2026-11-26_despliegue_centralizado_coordinometros_offline.md
- **deploy**:
  - @Milton: 2026/04/2026-04-27_correccion_deploy_acelerografo.md, 2026/09/2026-09-01_automatizacion_despliegue_acelerografo.md, 2026/09/2026-09-21_despliegue_release_v452_canary.md, 2026/11/2026-11-26_despliegue_centralizado_coordinometros_offline.md, 2026/12/2026-12-16_diagnostico_bcm2835_rpi4_stis.md
- **diagnostico**:
  - @Milton: 2026/06/2026-06-11_diagnostico_registro_continuo.md, 2026/09/2026-09-01_diagnostico_adquisicion_cha01.md, 2026/09/2026-09-10_modelo_alertas_visualizacion_grafana.md, 2026/09/2026-09-15_self_healing_stream_processor_y_validacion_drive.md, 2026/09/2026-09-15_task_script_diagnostico_automatizado_telemetria.md, 2026/09/2026-09-17_optimizacion_registro_drive_y_diagnostico.md, 2026/09/2026-09-21_despliegue_release_v452_canary.md, 2026/09/2026-09-23_diagnostico_red_drive_y_livelock_memoria.md, 2026/10/2026-10-01_evacuacion_drive_y_diagnostico_dns_cha02.md, 2026/12/2026-12-16_diagnostico_bcm2835_rpi4_stis.md
- **csv**:
  - @Milton: 2026/07/2026-07-07_pipeline_extraccion_automatica_fase4.md, 2026/12/2026-12-22_nivelacion_embalse_y_entrega_ingenieria.md
- **deteccion-sismica**:
  - @Milton: 2026/07/2026-07-02_worker_inferencia_gpd_fase3.md, 2026/07/2026-07-07_pipeline_extraccion_automatica_fase4.md, 2026/07/2026-07-15_depuracion_mqtt_gpd.md, 2026/07/2026-07-23_correlador_eventos_regionales_mqtt.md
- **dns**:
  - @Milton: 2026/10/2026-10-01_evacuacion_drive_y_diagnostico_dns_cha02.md
- **dnsmasq**:
  - @Milton: 2026/06/2026-06-04_wifi_ap_seguro.md
- **docker**:
  - @Milton: 2026/02/2026-02-20_consolidacion_tig_mqtt.md, 2026/05/2026-05-12_nodered_dashboard_layout.md, 2026/05/2026-05-15_estabilizacion_nodered_dashboard.md, 2026/07/2026-07-23_correlador_eventos_regionales_mqtt.md, 2026/07/2026-07-24_event_analyzer_fase1_streamlit.md, 2026/07/2026-07-31_despliegue_nuevo_servidor_ubuntu.md, 2026/08/2026-08-27_respaldo_influxdb_multiservidor_fase5.md, 2026/08/2026-08-31_reubicacion_respaldos_influxdb_gdrive.md, 2026/11/2026-11-06_migracion_servicios_rsa_monitor_sismico.md, 2026/11/2026-11-10_unificacion_docker_compose_modularizacion_y_release_v110.md
- **documentacion**:
  - @Milton: 2026/02/2026-02-20_consolidacion_tig_mqtt.md, 2026/02/2026-02-24_planeacion_migracion_entornos_virtuales.md
- **drive**:
  - @Milton: 2026/01/2026-01-28_correcion_bug_subida_drive.md, 2026/07/2026-07-23_correlador_eventos_regionales_mqtt.md, 2026/08/2026-08-31_reubicacion_respaldos_influxdb_gdrive.md, 2026/09/2026-09-01_diagnostico_adquisicion_cha01.md, 2026/09/2026-09-14_telemetria_sensor_drive_parada_seguridad.md, 2026/09/2026-09-15_self_healing_stream_processor_y_validacion_drive.md, 2026/09/2026-09-17_optimizacion_registro_drive_y_diagnostico.md, 2026/09/2026-09-17_gobernanza_eventos_extraidos_y_store_and_forward.md, 2026/09/2026-09-23_diagnostico_red_drive_y_livelock_memoria.md, 2026/10/2026-10-01_evacuacion_drive_y_diagnostico_dns_cha02.md, 2026/10/2026-10-13_conversion_y_subida_resiliente_pendientes_drive.md, 2026/10/2026-10-16_blindaje_pipeline_drive_livelock_memoria.md, 2026/10/2026-10-19_robustecimiento_cerrojos_y_control_espacio_disco.md
- **dsp**:
  - @Milton: 2026/04/2026-04-23_migracion_sensor_ultrasonico.md, 2026/06/2026-06-30_shm_preprocesador_gpd.md, 2026/07/2026-07-24_event_analyzer_fase1_streamlit.md, 2026/08/2026-08-06_seleccion_calendario_downsampling_event_analyzer.md
- **dspic**:
  - @Milton: 2026/07/2026-07-29_ensamblaje_red_monitorizacion_shm.md, 2026/09/2026-09-23_planificacion_red_monitorizacion_shm.md
- **eagle**:
  - @Milton: 2026/07/2026-07-15_planificacion_pasantias.md
- **empaquetado**:
  - @Milton: 2026/10/2026-10-21_empaquetado_diario_contingencia_sftp_y_diagnostico_gaps.md, 2026/12/2026-12-11_herramientas_fotos_coordinometros_w11.md
- **esp32**:
  - @Milton: 2026/04/2026-04-23_migracion_sensor_ultrasonico.md, 2026/09/2026-09-28_planificacion_pasantias_multiplexor_daq.md
- **exportacion**:
  - @Milton: 2026/10/2026-10-21_empaquetado_diario_contingencia_sftp_y_diagnostico_gaps.md
- **event-analyzer**:
  - @Milton: 2026/07/2026-07-24_event_analyzer_fase1_streamlit.md, 2026/08/2026-08-06_seleccion_calendario_downsampling_event_analyzer.md, 2026/08/2026-08-19_integracion_influxdb_event_analyzer_nodered.md, 2026/08/2026-08-21_diagnostico_resolucion_trazas_correlador_event_analyzer.md, 2026/08/2026-08-25_correccion_resolucion_trazas_migracion_influxdb.md
- **eventos**:
  - @Milton: 2026/09/2026-09-17_gobernanza_eventos_extraidos_y_store_and_forward.md
- **fase4**:
  - @Milton: 2026/07/2026-07-07_pipeline_extraccion_automatica_fase4.md
- **flask**:
  - @Milton: 2026/06/2026-06-04_panel_web_config_fase4.md
- **flux**:
  - @Milton: 2026/02/2026-02-13_grafana_dashboard_persistence.md, 2026/09/2026-09-23_optimizacion_flux_health_dashboard.md
- **frontend**:
  - @Milton: 2026/06/2026-06-11_diagnostico_registro_continuo.md
- **gaps**:
  - @Milton: 2026/10/2026-10-23_refactorizacion_gaps_binary_to_mseed_y_blindaje_spi.md
- **fuse**:
  - @Milton: 2026/07/2026-07-23_correlador_eventos_regionales_mqtt.md
- **git**:
  - @Milton: 2026/02/2026-02-23_conectividad_remota_estaciones.md, 2026/09/2026-09-01_automatizacion_despliegue_acelerografo.md, 2026/09/2026-09-21_despliegue_release_v452_canary.md
- **gpd**:
  - @Milton: 2026/06/2026-06-30_shm_preprocesador_gpd.md, 2026/07/2026-07-02_worker_inferencia_gpd_fase3.md, 2026/07/2026-07-07_pipeline_extraccion_automatica_fase4.md, 2026/07/2026-07-07_configuracion_pruebas_fase5_gpd.md, 2026/07/2026-07-10_depuracion_gpd_logs.md, 2026/07/2026-07-15_depuracion_mqtt_gpd.md
- **gpo**:
  - @Milton: 2026/05/2026-05-26_micromamba_w11.md
- **grafana**:
  - @Milton: 2026/02/2026-02-13_grafana_dashboard_persistence.md, 2026/05/2026-05-14_correccion_datos_duplicados_grafana.md, 2026/05/2026-05-22_quiosco_grafana_seguro.md, 2026/07/2026-07-31_despliegue_nuevo_servidor_ubuntu.md, 2026/09/2026-09-08_migracion_estaciones_influxdb_grafana.md, 2026/09/2026-09-10_modelo_alertas_visualizacion_grafana.md, 2026/09/2026-09-14_implementacion_alertas_visualizacion_grafana.md, 2026/09/2026-09-23_optimizacion_flux_health_dashboard.md
- **gui**:
  - @Milton: 2026/06/2026-06-22_migracion_gui_analisis.md
- **hostapd**:
  - @Milton: 2026/06/2026-06-04_wifi_ap_seguro.md
- **influxdb**:
  - @Milton: 2026/02/2026-02-13_grafana_dashboard_persistence.md, 2026/05/2026-05-14_correccion_datos_duplicados_grafana.md, 2026/07/2026-07-31_despliegue_nuevo_servidor_ubuntu.md, 2026/08/2026-08-19_integracion_influxdb_event_analyzer_nodered.md, 2026/08/2026-08-21_diagnostico_resolucion_trazas_correlador_event_analyzer.md, 2026/08/2026-08-25_correccion_resolucion_trazas_migracion_influxdb.md, 2026/08/2026-08-26_plan_implementacion_fase5_respaldo_recuperacion.md, 2026/08/2026-08-27_respaldo_influxdb_multiservidor_fase5.md, 2026/08/2026-08-31_reubicacion_respaldos_influxdb_gdrive.md, 2026/09/2026-09-08_migracion_estaciones_influxdb_grafana.md
- **json**:
  - @Milton: 2026/06/2026-06-11_diagnostico_registro_continuo.md
- **kicad**:
  - @Milton: 2026/07/2026-07-15_planificacion_pasantias.md
- **kiosk**:
  - @Milton: 2026/05/2026-05-22_quiosco_grafana_seguro.md
- **livelock**:
  - @Milton: 2026/10/2026-10-23_refactorizacion_gaps_binary_to_mseed_y_blindaje_spi.md
- **logging**:
  - @Milton: 2026/01/2026-01-15_optimizacion_logging.md, 2026/01/2026-01-28_correcion_bug_subida_drive.md, 2026/06/2026-06-17_ring_buffer_fase4_event_extractor.md, 2026/07/2026-07-10_depuracion_gpd_logs.md
- **memoria**:
  - @Milton: 2026/09/2026-09-23_diagnostico_red_drive_y_livelock_memoria.md, 2026/10/2026-10-01_evacuacion_drive_y_diagnostico_dns_cha02.md, 2026/10/2026-10-16_blindaje_pipeline_drive_livelock_memoria.md
- **memoria-compartida**:
  - @Milton: 2026/06/2026-06-30_shm_preprocesador_gpd.md
- **microc**:
  - @Milton: 2026/07/2026-07-29_ensamblaje_red_monitorizacion_shm.md
- **micropython**:
  - @Milton: 2026/07/2026-07-28_planificacion_pasantia_sensor_ultrasonico.md
- **micromamba**:
  - @Milton: 2026/05/2026-05-26_micromamba_w11.md, 2026/12/2026-12-11_herramientas_fotos_coordinometros_w11.md
- **migracion**:
  - @Milton: 2026/02/2026-02-11_migracion_trixie_bullseye.md, 2026/09/2026-09-08_migracion_estaciones_influxdb_grafana.md, 2026/11/2026-11-06_migracion_servicios_rsa_monitor_sismico.md, 2026/11/2026-11-10_unificacion_docker_compose_modularizacion_y_release_v110.md
- **mqtt**:
  - @Milton: 2026/02/2026-02-03_refactorizacion_mqtt_coordinator.md, 2026/02/2026-02-20_consolidacion_tig_mqtt.md, 2026/04/2026-04-21_resolucion_bug_mqtt_coordinator.md, 2026/04/2026-04-24_reversion_debouncing_mqtt_coordinator.md, 2026/05/2026-05-11_extraccion_remota_mqtt.md, 2026/05/2026-05-12_nodered_dashboard_layout.md, 2026/05/2026-05-15_estabilizacion_nodered_dashboard.md, 2026/05/2026-05-15_comandos_broadcast_mqtt.md, 2026/06/2026-06-17_ring_buffer_fase4_event_extractor.md, 2026/07/2026-07-07_configuracion_pruebas_fase5_gpd.md, 2026/07/2026-07-15_depuracion_mqtt_gpd.md, 2026/07/2026-07-22_zona_horaria_nodered.md, 2026/07/2026-07-23_correlador_eventos_regionales_mqtt.md, 2026/07/2026-07-31_despliegue_nuevo_servidor_ubuntu.md, 2026/08/2026-08-19_integracion_influxdb_event_analyzer_nodered.md, 2026/08/2026-08-26_plan_implementacion_fase5_respaldo_recuperacion.md, 2026/08/2026-08-27_respaldo_influxdb_multiservidor_fase5.md, 2026/09/2026-09-01_automatizacion_despliegue_acelerografo.md, 2026/09/2026-09-02_resiliencia_pipeline_adquisicion.md, 2026/09/2026-09-10_modelo_alertas_visualizacion_grafana.md, 2026/09/2026-09-14_implementacion_alertas_visualizacion_grafana.md, 2026/09/2026-09-14_telemetria_sensor_drive_parada_seguridad.md, 2026/09/2026-09-18_heartbeat_telemetria_state.md
- **multi-servidor**:
  - @Milton: 2026/08/2026-08-27_respaldo_influxdb_multiservidor_fase5.md, 2026/11/2026-11-10_unificacion_docker_compose_modularizacion_y_release_v110.md
- **mseed**:
  - @Milton: 2026/01/2026-01-15_optimizacion_logging.md, 2026/05/2026-05-11_extraccion_remota_mqtt.md, 2026/06/2026-06-16_ring_buffer_acelerografo.md, 2026/06/2026-06-17_ring_buffer_fase4_event_extractor.md, 2026/07/2026-07-24_event_analyzer_fase1_streamlit.md, 2026/08/2026-08-21_diagnostico_resolucion_trazas_correlador_event_analyzer.md, 2026/08/2026-08-25_correccion_resolucion_trazas_migracion_influxdb.md, 2026/10/2026-10-23_refactorizacion_gaps_binary_to_mseed_y_blindaje_spi.md, 2026/10/2026-10-27_resiliencia_archivos_truncados_binary_to_mseed.md
- **named-pipe**:
  - @Milton: 2026/09/2026-09-01_diagnostico_adquisicion_cha01.md, 2026/09/2026-09-02_resiliencia_pipeline_adquisicion.md
- **node-red**:
  - @Milton: 2026/05/2026-05-12_nodered_dashboard_layout.md, 2026/05/2026-05-15_estabilizacion_nodered_dashboard.md, 2026/07/2026-07-22_zona_horaria_nodered.md, 2026/07/2026-07-31_despliegue_nuevo_servidor_ubuntu.md, 2026/08/2026-08-19_integracion_influxdb_event_analyzer_nodered.md, 2026/11/2026-11-06_migracion_servicios_rsa_monitor_sismico.md, 2026/11/2026-11-10_unificacion_docker_compose_modularizacion_y_release_v110.md
- **ntp**:
  - @Milton: 2026/09/2026-09-03_sincronizacion_ntp_systemd.md
- **obspy**:
  - @Milton: 2026/07/2026-07-24_event_analyzer_fase1_streamlit.md
- **opencv**:
  - @Milton: 2026/12/2026-12-17_detector_1d_y_series_coordinometros.md
- **os**:
  - @Milton: 2026/02/2026-02-11_migracion_trixie_bullseye.md
- **pasantias**:
  - @Milton: 2026/07/2026-07-15_planificacion_pasantias.md, 2026/07/2026-07-29_ensamblaje_red_monitorizacion_shm.md, 2026/07/2026-07-28_planificacion_pasantia_sensor_ultrasonico.md, 2026/09/2026-09-23_planificacion_red_monitorizacion_shm.md, 2026/09/2026-09-28_planificacion_pasantias_multiplexor_daq.md
- **planificacion**:
  - @Milton: 2026/09/2026-09-23_planificacion_red_monitorizacion_shm.md, 2026/09/2026-09-28_planificacion_pasantias_multiplexor_daq.md
- **plantillas**:
  - @Milton: 2026/06/2026-06-03_unificacion_configuracion.md
- **plotly**:
  - @Milton: 2026/07/2026-07-24_event_analyzer_fase1_streamlit.md, 2026/08/2026-08-06_seleccion_calendario_downsampling_event_analyzer.md, 2026/12/2026-12-17_detector_1d_y_series_coordinometros.md, 2026/12/2026-12-22_nivelacion_embalse_y_entrega_ingenieria.md
- **redes**:
  - @Milton: 2026/04/2026-04-23_configuracion_tailscale_estaciones.md, 2026/04/2026-04-24_reversion_debouncing_mqtt_coordinator.md, 2026/11/2026-11-11_arquitectura_distribuida_y_blueprints_concentrador.md, 2026/11/2026-11-16_red_adhoc_nl80211_coordinometros.md, 2026/11/2026-11-19_entorno_laboratorio_desacoplamiento_runtime_adhoc.md
- **rclone**:
  - @Milton: 2026/07/2026-07-23_correlador_eventos_regionales_mqtt.md, 2026/08/2026-08-26_plan_implementacion_fase5_respaldo_recuperacion.md, 2026/08/2026-08-27_respaldo_influxdb_multiservidor_fase5.md, 2026/08/2026-08-31_reubicacion_respaldos_influxdb_gdrive.md
- **refactorizacion**:
  - @Milton: 2026/02/2026-02-03_refactorizacion_mqtt_coordinator.md, 2026/06/2026-06-22_migracion_gui_analisis.md
- **resiliencia**:
  - @Milton: 2026/09/2026-09-02_resiliencia_pipeline_adquisicion.md, 2026/09/2026-09-03_sincronizacion_ntp_systemd.md, 2026/09/2026-09-15_self_healing_stream_processor_y_validacion_drive.md, 2026/09/2026-09-17_gobernanza_eventos_extraidos_y_store_and_forward.md, 2026/09/2026-09-18_heartbeat_telemetria_state.md, 2026/09/2026-09-23_diagnostico_red_drive_y_livelock_memoria.md, 2026/10/2026-10-01_evacuacion_drive_y_diagnostico_dns_cha02.md, 2026/10/2026-10-13_conversion_y_subida_resiliente_pendientes_drive.md, 2026/10/2026-10-16_blindaje_pipeline_drive_livelock_memoria.md, 2026/10/2026-10-19_robustecimiento_cerrojos_y_control_espacio_disco.md, 2026/10/2026-10-23_refactorizacion_gaps_binary_to_mseed_y_blindaje_spi.md, 2026/10/2026-10-27_resiliencia_archivos_truncados_binary_to_mseed.md
- **scripts**:
  - @Milton: 2026/04/2026-04-27_correccion_deploy_acelerografo.md, 2026/05/2026-05-11_extraccion_remota_mqtt.md
- **seguridad**:
  - @Milton: 2026/06/2026-06-04_wifi_ap_seguro.md
- **sensor**:
  - @Milton: 2026/04/2026-04-23_migracion_sensor_ultrasonico.md, 2026/07/2026-07-28_planificacion_pasantia_sensor_ultrasonico.md, 2026/09/2026-09-14_telemetria_sensor_drive_parada_seguridad.md
- **series-temporales**:
  - @Milton: 2026/12/2026-12-17_detector_1d_y_series_coordinometros.md, 2026/12/2026-12-22_nivelacion_embalse_y_entrega_ingenieria.md
- **shell**:
  - @Milton: 2026/05/2026-05-26_micromamba_w11.md
- **shm**:
  - @Milton: 2026/07/2026-07-15_planificacion_pasantias.md, 2026/07/2026-07-29_ensamblaje_red_monitorizacion_shm.md, 2026/09/2026-09-23_planificacion_red_monitorizacion_shm.md
- **streaming**:
  - @Milton: 2026/06/2026-06-16_ring_buffer_acelerografo.md, 2026/06/2026-06-17_ring_buffer_fase4_event_extractor.md, 2026/06/2026-06-23_correccion_rotacion_ring_buffer.md, 2026/06/2026-06-30_shm_preprocesador_gpd.md, 2026/07/2026-07-02_worker_inferencia_gpd_fase3.md, 2026/09/2026-09-02_resiliencia_pipeline_adquisicion.md, 2026/09/2026-09-15_self_healing_stream_processor_y_validacion_drive.md
- **supervisor**:
  - @Milton: 2026/09/2026-09-01_diagnostico_adquisicion_cha01.md
- **streamlit**:
  - @Milton: 2026/07/2026-07-24_event_analyzer_fase1_streamlit.md, 2026/08/2026-08-06_seleccion_calendario_downsampling_event_analyzer.md
- **systemd**:
  - @Milton: 2026/07/2026-07-23_correlador_eventos_regionales_mqtt.md, 2026/08/2026-08-27_respaldo_influxdb_multiservidor_fase5.md, 2026/09/2026-09-02_resiliencia_pipeline_adquisicion.md, 2026/09/2026-09-03_sincronizacion_ntp_systemd.md
- **tailscale**:
  - @Milton: 2026/04/2026-04-23_configuracion_tailscale_estaciones.md, 2026/11/2026-11-10_unificacion_docker_compose_modularizacion_y_release_v110.md
- **telegraf**:
  - @Milton: 2026/05/2026-05-14_correccion_datos_duplicados_grafana.md, 2026/09/2026-09-10_modelo_alertas_visualizacion_grafana.md, 2026/09/2026-09-14_implementacion_alertas_visualizacion_grafana.md, 2026/11/2026-11-10_unificacion_docker_compose_modularizacion_y_release_v110.md
- **telemetria**:
  - @Milton: 2026/02/2026-02-03_refactorizacion_mqtt_coordinator.md, 2026/04/2026-04-21_resolucion_bug_mqtt_coordinator.md, 2026/05/2026-05-11_extraccion_remota_mqtt.md, 2026/05/2026-05-15_comandos_broadcast_mqtt.md, 2026/06/2026-06-16_ring_buffer_acelerografo.md, 2026/07/2026-07-07_configuracion_pruebas_fase5_gpd.md, 2026/09/2026-09-10_modelo_alertas_visualizacion_grafana.md, 2026/09/2026-09-14_telemetria_sensor_drive_parada_seguridad.md, 2026/09/2026-09-15_task_script_diagnostico_automatizado_telemetria.md, 2026/09/2026-09-18_heartbeat_telemetria_state.md, 2026/09/2026-09-23_optimizacion_flux_health_dashboard.md, 2026/11/2026-11-11_arquitectura_distribuida_y_blueprints_concentrador.md
- **ubuntu**:
  - @Milton: 2026/05/2026-05-22_quiosco_grafana_seguro.md, 2026/07/2026-07-31_despliegue_nuevo_servidor_ubuntu.md
- **ui**:
  - @Milton: 2026/05/2026-05-12_nodered_dashboard_layout.md, 2026/05/2026-05-15_estabilizacion_nodered_dashboard.md, 2026/07/2026-07-22_zona_horaria_nodered.md
- **unificacion**:
  - @Milton: 2026/06/2026-06-03_unificacion_configuracion.md, 2026/11/2026-11-10_unificacion_docker_compose_modularizacion_y_release_v110.md
- **ultrasonico**:
  - @Milton: 2026/04/2026-04-23_migracion_sensor_ultrasonico.md, 2026/07/2026-07-28_planificacion_pasantia_sensor_ultrasonico.md
- **venv**:
  - @Milton: 2026/02/2026-02-11_migracion_trixie_bullseye.md, 2026/02/2026-02-23_conectividad_remota_estaciones.md, 2026/02/2026-02-24_planeacion_migracion_entornos_virtuales.md, 2026/11/2026-11-26_despliegue_centralizado_coordinometros_offline.md
- **vpn**:
  - @Milton: 2026/02/2026-02-23_conectividad_remota_estaciones.md, 2026/04/2026-04-23_configuracion_tailscale_estaciones.md
- **vision-artificial**:
  - @Milton: 2026/12/2026-12-17_detector_1d_y_series_coordinometros.md
- **vscode**:
  - @Milton: 2026/05/2026-05-26_micromamba_w11.md
- **web**:
  - @Milton: 2026/06/2026-06-04_panel_web_config_fase4.md, 2026/06/2026-06-11_diagnostico_registro_continuo.md
- **wayland**:
  - @Milton: 2026/05/2026-05-22_quiosco_grafana_seguro.md
- **wifi**:
  - @Milton: 2026/06/2026-06-04_wifi_ap_seguro.md
- **windows**:
  - @Milton: 2026/05/2026-05-26_micromamba_w11.md, 2026/06/2026-06-22_migracion_gui_analisis.md, 2026/12/2026-12-11_herramientas_fotos_coordinometros_w11.md, 2026/12/2026-12-17_detector_1d_y_series_coordinometros.md
- **zona-horaria**:
  - @Milton: 2026/07/2026-07-22_zona_horaria_nodered.md

---

## Decisiones de Arquitectura

- ADR-001: decisiones/001_unificacion_configuracion_acelerografo.md (configuracion, unificacion, plantillas, automatizacion) — Unificación de la configuración del acelerógrafo mediante plantillas y script de hidratación.
- ADR-002: decisiones/002_panel_web_configuracion_flask.md (web, configuracion, seguridad) — Selección de Flask sobre FastAPI para el servidor web de configuración del acelerógrafo por consumo de memoria.
- ADR-003: decisiones/003_wifi_ap_aislamiento_firewall.md (wifi, seguridad, redes) — Aislamiento del puerto 5000 en la interfaz eth0 mediante iptables durante el funcionamiento del WiFi AP.
- ADR-004: decisiones/004_implementacion_ring_buffer_acelerografo.md (acelerografo, streaming, ring-buffer, telemetria) — Implementación del Ring Buffer en archivos planos para adquisición y recuperación rápida e inmune a fallos de reloj.
- ADR-006: decisiones/006_apertura_named_pipe_lectura_escritura.md (acelerografo, streaming, pipe, named-pipe, self-healing) — Apertura O_RDWR del FIFO con auto-recuperación (self-healing) ante recreaciones de inodo en caliente sin reiniciar Supervisor.
- ADR-009: decisiones/009_memoria_compartida_seqlock_ipc_streaming.md (streaming, memoria-compartida, ipc, telemetria) — Implementación de IPC en memoria compartida con protocolo Seqlock para transmisión de tramas a baja latencia.
- ADR-010: decisiones/010_pipeline_inferencia_gpd_streaming_stride_buffer_cooldown.md (gpd, inferencia, streaming, tflite, deteccion_sismica) — Stride de 1 s, buffer de padding de 8 s, umbrales configurables (0.95) y cooldown anti-spam (30 s) para el worker de inferencia GPD en tiempo real.
- ADR-011: decisiones/011_bifurcacion_online_offline_pipeline_gpd_postdeteccion.md (gpd, deteccion_sismica, mqtt, streaming, fase4) — Bifurcación del pipeline GPD post-detección según `modo_adquisicion`: en online el coordinador MQTT extrae; en offline el worker extrae directamente. CSV mensual como estado compartido thread-safe.
- ADR-012: decisiones/012_formato_timestamp_extraccion_mseed.md (gpd, mseed, extraccion, formato, time) — Adaptación de formato de timestamp start_str en coordinador y worker para usar el formato heredado de la RSA.
- ADR-013: decisiones/013_downsampling_trazas_y_estado_reactivo_event_analyzer.md (event-analyzer, streamlit, plotly, dsp, downsampling, performance) — Diezmado dinámico de trazas (max 3000 pts) y selección reactiva por calendario en Event Analyzer para evitar congestión de WebSockets y demoras UI.
- ADR-014: decisiones/014_resampling_dinamico_alta_resolucion_plotly_resampler.md (event-analyzer, plotly-resampler, downsampling, sismologia, performance, docker) — Resampling dinámico de alta resolución mediante plotly-resampler para picada exacta de fases sísmicas P y S.
- ADR-015: decisiones/015_indice_eventos_sismicos_influxdb_clasificacion_mqtt.md (influxdb, mqtt, telegraf, event-analyzer, nodered, correlador, streaming) — Índice centralizado de eventos sísmicos en InfluxDB, ingesta desacoplada MQTT QoS 1 con Telegraf, Lazy Loading de trazas MiniSEED y ciclo cerrado de clasificación.
- ADR-016: decisiones/016_resolucion_global_trazas_y_determinacion_temporal_event_id.md (event-analyzer, correlador, miniseed, influxdb, mqtt, lazy-loading, consistencia-temporal, arquitectura) — Resolución global de trazas MiniSEED en Event Analyzer, aislamiento de datos de registro continuo y generación determinista del event_id a partir de dt_min en el Correlador Regional.
- ADR-017: decisiones/017_respaldo_influxdb_y_arquitectura_multiservidor_con_sesion_persistente_mqtt.md (influxdb, backup, restore, rclone, gdrive, systemd, multi-servidor, mqtt, sesion-persistente, clean_session, docker-compose, profiles, arquitectura) — Protocolo de respaldo híbrido de InfluxDB (snapshot + CSV), automatización portable con plantillas systemd y arquitectura multi-servidor con sesión persistente MQTT.
- ADR-018: decisiones/018_resiliencia_pipeline_adquisicion_acelerografo.md (acelerografo, resiliencia, adquisicion, systemd, dspic, named_pipe, watchdog, mqtt, supervisor) — Arquitectura de defensa en profundidad en 4 capas para auto-recuperación y desacoplamiento del pipeline de adquisición.
- ADR-019: decisiones/019_modelo_jerarquico_alertas_y_visualizacion_grafana.md (grafana, flux, alertas, jerarquia, dashboards, health, seismic-monitor, mqtt, telemetria, testing) — Motor de votación jerárquico Flux para diagnóstico sin ambigüedad en SeismicMonitor, filas colapsables en Health y arnés de pruebas sintéticas aisladas de 5 canales.
- ADR-020: decisiones/020_telemetria_especializada_cadencia_unificada_y_parada_seguridad_estaciones.md (mqtt, telemetria, watchdog, sensor, drive, resiliencia, contingencia, acelerografo) — Cadencia unificada a 5 min en ráfaga sincronizada, auditores de sensor triaxial y Google Drive con validación física en disco, retención MQTT y parada remota de seguridad stop_acquisition_safety.
- ADR-021: decisiones/021_sincronizacion_espejo_registro_drive_y_sintesis_diagnostico.md (drive, almacenamiento, saneamiento, sincronizacion, diagnostico, json, resiliencia, acelerografo) — Sincronización espejo del registro JSON de subidas a Google Drive con el disco físico, poda automática con salvaguarda ante volúmenes desmontados, comando bajo demanda --purge-registry y reporte sintético en diagnostico.sh.
- ADR-022: decisiones/022_gobernanza_ciclo_vida_eventos_extraidos_y_store_and_forward.md (eventos, drive, almacenamiento, retencion, resiliencia, store-and-forward, acelerografo) — Gobernanza integral del ciclo de vida de eventos extraídos en el gestor de archivos, subida asíncrona resiliente (Store & Forward), retención temporal configurable y prioridad de desalojo ante espacio crítico.
- ADR-023: decisiones/023_heartbeat_periodico_telemetria_state_y_resiliencia_lwt.md (mqtt, telemetria, lwt, heartbeat, resiliencia, acelerografo, observabilidad) — Latido periódico (heartbeat) cada 300 segundos para telemetry/state con retención, preservación del timestamp de sesión activa y resolución de condiciones de carrera con el Will Message (LWT) del broker.
- ADR-024: decisiones/024_blindaje_pipeline_drive_livelock_memoria_concurrencia.md (drive, memoria, flock, dns, bufferbloat, concurrencia, resiliencia, acelerografo, raspberry-pi) — Blindaje del pipeline de subida a Google Drive contra livelock de memoria, contienda de concurrencia y bufferbloat en estaciones Raspberry Pi 3B+.
- ADR-025: decisiones/025_robustecimiento_cerrojos_y_control_espacio_disco.md (flock, cerrojo, espacio-disco, almacenamiento, retencion, resiliencia, acelerografo, permissions) — Robustecimiento de cerrojos de proceso fcntl.flock, bucle de desalojo dinámico iterativo con reevaluación de umbral y política de retención para estabilidad de almacenamiento.
- ADR-026: decisiones/026_dispersion_vectorizada_gaps_y_blindaje_spi_binary_to_mseed.md (binary_to_mseed, livelock, gaps, fase_sismica, numpy, steim1, obspy, spi_glitch, deduplicacion, resiliencia) — Dispersión vectorizada O(N) con preallocado directo para relleno de gaps, preservación estricta de fase, deduplicación multidimensional y triple barrera contra ruido de bus SPI en binary_to_mseed.
- ADR-027: decisiones/027_resiliencia_archivos_truncados_y_desacople_timestamp_binary_to_mseed.md (binary_to_mseed, desacople_timestamp, archivos_truncados, corrupcion_trama, apagones, resiliencia, obspy, numpy) — Resiliencia ante cortes abruptos de energía en digitalizadores, autonomía de fecha/hora en memoria, aislamiento de colas truncadas y protección de directorios institucionales en binary_to_mseed.
- ADR-028: decisiones/028_unificacion_orquestacion_docker_compose_y_modularizacion_servicios.md (docker-compose, orquestacion, modularizacion, node-red, telegraf, influxdb, mqtt) — Unificación del microservicio Node-RED en el Docker Compose maestro, modularización simétrica de carpetas de configuración (Telegraf, InfluxDB, Node-RED) y aislamiento anti-colisión MQTT.
- ADR-029: decisiones/029_desacoplamiento_runtime_y_pipeline_empaquetado_zip_fotos_coordinometros.md (concentrador, coordinometro, desacoplamiento-runtime, zip, rsync, adhoc, windows11, almacenamiento) — Desacoplamiento de runtime y pipeline de empaquetado ZIP mensual para auscultación óptica de presas.
- ADR-030: decisiones/030_despliegue_centralizado_y_dependencias_offline_nodos_aislados.md (deploy, dependencias, offline, rsync, ssh, wheelhouse, concentrador, arquitectura) — Despliegue centralizado por empuje (rsync/SSH) desde un concentrador maestro con estrategia híbrida de dependencias offline (imagen maestra SO + wheelhouse Python puro en Git).


---

## Diagnósticos Técnicos

- **acelerografo**:
  - `2026-09-01` — Parada de adquisición CHA1: Fallo en cascada por named pipe tras reinicio y bloqueo de subidas a Google Drive.
    Estado: **resuelto** (2026-09-02). Produjo: ADR-018, blueprint 2026-09-02_plan_resiliencia_pipeline_adquisicion.md.
  - `2026-09-01` — Automatización y saneamiento del despliegue en estaciones acelerográficas (segregación main/develop y actualización OTA vía MQTT).
    Estado: **pendiente**.
    → [2026-09-01_diagnostico_automatizacion_despliegue.md](https://github.com/RedSismicaAustro/RSA-Acelerografo/blob/main/docs/analysis/2026-09-01_diagnostico_automatizacion_despliegue.md)
  - `2026-09-18` — Desincronización y falsos estados offline en telemetry/state por colisión de LWT en reconexión MQTT.
    Estado: **resuelto** (2026-09-18). Produjo: ADR-023, blueprint 2026-09-18_plan_heartbeat_telemetry_state.md.
    → [2026-09-18_diagnostico_falsos_offline_telemetry_state.md](https://github.com/RedSismicaAustro/RSA-Acelerografo/blob/main/docs/analysis/2026-09-18_diagnostico_falsos_offline_telemetry_state.md)
  - `2026-09-30` — Saturación crítica de memoria, concurrencia en subidas a Drive y pérdida de acceso remoto en CHA02.
    Estado: **resuelto** (2026-10-16). Produjo: ADR-024, blueprint 2026-10-14_plan_blindaje_scripts_livelock_memoria.md.
    → [2026-09-30_diagnostico_saturacion_memoria_y_bloqueo_subidas_drive.md](https://github.com/RedSismicaAustro/RSA-Acelerografo/blob/main/docs/analysis/2026-09-30_diagnostico_saturacion_memoria_y_bloqueo_subidas_drive.md)
  - `2026-10-19` — Acumulación de archivos en disco por fallo de control de espacio (NameError, cerrojo y desalojo) en DEV00 y TES00.
    Estado: **resuelto** (2026-10-19). Produjo: ADR-025, blueprint 2026-10-19_plan_correccion_acumulacion_y_robustecimiento_gestor_sync.md.
    → [2026-10-19_diagnostico_acumulacion_archivos_y_fallo_control_espacio_drive.md](https://github.com/RedSismicaAustro/RSA-Acelerografo/blob/main/docs/analysis/2026-10-19_diagnostico_acumulacion_archivos_y_fallo_control_espacio_drive.md)
  - `2026-10-22` — Bloqueo de CPU y livelock en conversión de binarios con gaps temporales (np.insert en binary_to_mseed).
    Estado: **resuelto** (2026-10-26). Produjo: ADR-026, blueprint 2026-10-23_plan_refactorizacion_gaps_binary_to_mseed.md.
    → [2026-10-22_diagnostico_bloqueo_cpu_relleno_gaps_binary_to_mseed.md](https://github.com/RedSismicaAustro/RSA-Acelerografo/blob/main/docs/analysis/2026-10-22_diagnostico_bloqueo_cpu_relleno_gaps_binary_to_mseed.md)
  - `2026-10-26` — Desacople de timestamp y pérdida de metadatos de fecha por tramas truncadas en binary_to_mseed tras cortes de energía.
    Estado: **resuelto** (2026-10-27). Produjo: ADR-027, blueprint 2026-10-27_plan_resiliencia_archivos_incompletos_y_desacople_timestamp_binary_to_mseed.md.
    → [2026-10-26_diagnostico_desacople_timestamp_archivos_incompletos_binary_to_mseed.md](https://github.com/RedSismicaAustro/RSA-Acelerografo/blob/main/docs/analysis/2026-10-26_diagnostico_desacople_timestamp_archivos_incompletos_binary_to_mseed.md)
  - `2026-12-17` — Fallo de inicialización (`SIGSEGV`) de `registro_continuo` en Raspberry Pi 4 por incompatibilidad de `libbcm2835` v1.58 y retorno ignorado en `ConfiguracionPrincipal()`.
    Estado: **pendiente**.
    → [2026-12-17_diagnostico_incompatibilidad_bcm2835_1_58_rpi4_sigsegv.md](https://github.com/RedSismicaAustro/RSA-Acelerografo/blob/main/docs/analysis/2026-12-17_diagnostico_incompatibilidad_bcm2835_1_58_rpi4_sigsegv.md)
- **tig**:
  - `2026-09-02` — Ingesta, persistencia y alertamiento de la telemetría status/acquisition en el Stack TIG.
    Estado: **pendiente**.
    → [2026-09-02_diagnostico_ingesta_telemetria_status_acquisition.md](https://github.com/RedSismicaAustro/RSA-Intern-TIG-MQTT/blob/main/docs/analysis/2026-09-02_diagnostico_ingesta_telemetria_status_acquisition.md)
  - `2026-09-09` — Modelo jerárquico de alertas y visualización centralizada de estaciones en Grafana.
    Estado: **resuelto** (2026-09-14). Produjo: ADR-019.
    → [2026-09-09_diagnostico_modelo_alertas_visualizacion_grafana.md](https://github.com/RedSismicaAustro/RSA-Intern-TIG-MQTT/blob/main/docs/analysis/2026-09-09_diagnostico_modelo_alertas_visualizacion_grafana.md)


