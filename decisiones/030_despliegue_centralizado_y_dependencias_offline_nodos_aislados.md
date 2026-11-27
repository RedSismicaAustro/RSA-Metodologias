---
id: ADR-030
titulo: Despliegue Centralizado por Empuje y Gestión de Dependencias Offline para Nodos Aislados Detrás de un Concentrador
estado: Aceptado
fecha: 2026-11-27
temas: [deploy, dependencias, offline, rsync, ssh, wheelhouse, concentrador, arquitectura]
entorno: concentrador, coordinometro, edge-device
---

# ADR-030: Despliegue Centralizado por Empuje y Gestión de Dependencias Offline para Nodos Aislados Detrás de un Concentrador

## Estado

**Aceptado** | Fecha: 2026-11-27

## Contexto

En las arquitecturas de instrumentación distribuida de la Red Sísmica del Austro (RSA), flotas homogéneas de dispositivos de campo (nodos de adquisición, sensores inteligentes, coordinómetros o pasarelas secundarias) operan aislados de internet detrás de un **Concentrador Central** o bastión, comunicándose únicamente a través de redes internas (LAN cableada, enlaces inalámbricos Ad-Hoc o túneles SSH con `ProxyJump`).

Al escalar el mantenimiento de software sobre múltiples nodos idénticos en hardware y sistema operativo surgen cuatro restricciones críticas:
1. **Inviabilidad de `git pull` y `pip install` por nodo:** Los dispositivos aislados (*air-gap* lógico) no deben conectarse a internet (GitHub/PyPI), y replicar actualizaciones manualmente equipo por equipo resulta lento y propenso a divergencias.
2. **Desgaste y capacidad limitada de almacenamiento:** Muchos nodos embebidos operan sobre tarjetas MicroSD con desgaste sensible; mantener historiales `.git/` completos y cachés redundantes consume espacio y ciclos de escritura innecesarios.
3. **Heterogeneidad de arquitectura entre Concentrador y Nodos:** El concentrador suele ejecutar una arquitectura y versión de Python más reciente (ej. ARMv7/ARMv8, Python 3.9+) que los nodos de borde (ej. ARMv6l, sistemas legacy como Raspbian Stretch con Python 3.5 sin `venv/bin/pip` funcional). Descargar binarios C en el concentrador sin control genera incompatibilidades o compilaciones inviables en el nodo.
4. **Protección de configuración local:** Cada dispositivo conserva parámetros únicos de identidad, red y calibración (`.env`, archivos `.json` locales) que nunca deben sobrescribirse al actualizar el código fuente.

## Opciones Evaluadas

### Opción A: Clones Git Independientes + Actualización Manual o Scriptada con Acceso Temporal a Red
- **Ventajas:** Flujo estándar con `git pull` y `pip install -r requirements.txt` en cada nodo.
- **Desventajas:** Obliga a mantener salida a internet (o repositorios Git duplicados con `.git/`) en los N nodos; requiere intervención repetitiva y falla por completo en cuanto se aplica aislamiento perimetral de red.

### Opción B: Versionar Binarios Compilados y Paquetes `.deb` Completos Dentro de Git
- **Ventajas:** Permite disponibilidad total de paquetes de sistema sin internet.
- **Desventajas:** Infla el repositorio Git con decenas o cientos de megabytes dependientes de una arquitectura específica (ej. OpenCV compilado o paquetes APT), degradando clonaciones, historial y sincronizaciones sobre enlaces inalámbricos lentos.

### Opción C: Despliegue Centralizado por Empuje (`rsync`/SSH) + Estrategia Híbrida de Dependencias (Imagen Maestra SO + *Wheelhouse* Python Puro en Git) (ELEGIDA)
1. **Fuente Única de Verdad en el Concentrador:** El concentrador aloja un único clon maestro del repositorio actualizado manualmente (`git pull`) por el operador.
2. **Distribución *Push* Selectiva (`rsync -avz --delete` sobre SSH):**
   - Un script desplegador en el repositorio distribuye el código hacia un nodo individual, un subgrupo lógico o toda la flota mediante alias SSH (`~/.ssh/config` / `ProxyJump`), realizando un *pre-check* no interactivo (`BatchMode=yes`) para omitir nodos desconectados sin abortar el lote.
   - Excluye explícitamente `.git/`, `.env`, configuraciones locales (`*.json` activos, manteniendo `*.example.json` mediante `--include` previo), entornos virtuales, cachés y logs.
   - Escribe un archivo remoto `.deploy_info` (commit, rama, fecha y host origen) vía SSH sin ensuciar el clon maestro.
3. **Actualización Explícita Bajo Demanda (`--update` -> `update.sh --offline`):**
   - La sincronización de archivos está desacoplada de la ejecución del instalador; solo cuando se pasa `--update` se ejecuta `update.sh --offline` en el nodo destino.
4. **Estrategia Híbrida de Dependencias Offline:**
   - **Librerías nativas / compiladas en C** (ej. OpenCV, NumPy, drivers GPIO/cámara): residen en la **imagen maestra del sistema operativo** del hardware objetivo y se heredan en el entorno virtual mediante `--system-site-packages`. Los paquetes `.deb` auxiliares opcionales quedan excluidos de Git (`.gitignore`).
   - **Librerías Python puras y livianas (`py3-none-any.whl`):** se almacenan dentro del propio repositorio (`offline_deps/wheelhouse/` + `requirements.offline.txt` + `offline_deps/manifest.json`), viajando en el mismo `git pull` hacia el concentrador y en el mismo `rsync` hacia los nodos.
   - **Fallback sin `pip` en entornos legacy:** si el `venv` del nodo destino carece de `pip` ejecutable, `update.sh --offline` extrae los `.whl` Python puros directamente en `site-packages` mediante el módulo estándar `zipfile` de Python.

## Decisión

Se eligió la **Opción C** porque consolida código y dependencias Python portables en una única fuente de verdad auditable, respeta el aislamiento perimetral total de los nodos de borde, protege las configuraciones locales de campo y evita compilaciones o transferencias pesadas sobre enlaces inalámbricos de baja capacidad.

## Consecuencias

- **Positivas:**
  - Actualización determinista de flotas completas desde el Concentrador Central con un único comando (`<HOST>`, `--grupo`/`--lado` o `--all`) sin acceso a internet en los nodos.
  - Preservación garantizada de `.env` y archivos de configuración locales durante sincronizaciones con `--delete`.
  - Ausencia de `.git/` en los nodos nuevos, ahorrando almacenamiento y escrituras en MicroSD.
  - Operación offline funcional incluso en distribuciones Python legacy sin `ensurepip`/`pip` funcional en `venv`.
- **Negativas / Consideraciones:**
  - Si un nodo ya tenía un `.git/` de un clon previo a la adopción de este patrón, `rsync --exclude=.git/` no lo elimina automáticamente; requiere una limpieza manual única (`rm -rf <destino>/.git`).
  - El directorio `offline_deps/wheelhouse/` versionado en Git debe restringirse estrictamente a paquetes Python puros (`py3-none-any.whl`) y livianos; la incorporación de nuevas dependencias con extensiones C sigue requiriendo actualizar la imagen maestra del SO o distribuir paquetes `.deb` fuera de Git.
- **Trabajo Futuro:**
  - Replicar este patrón en cualquier nuevo subsistema de borde administrado detrás de un concentrador central (sensores de nivel, nodos sísmicos secundarios o pasarelas aisladas), adaptando únicamente el inventario de hosts y la lista de `requirements.offline.txt`.

## Referencias

- Sesión de origen: [`2026-11-26_despliegue_centralizado_coordinometros_offline.md`](../../../institucional/RSA-Bitacora-LLM-Milton/sesiones/2026/11/2026-11-26_despliegue_centralizado_coordinometros_offline.md)
- Implementación de referencia (`RSA-Coordinometro-Optico`):
  - Contexto técnico: `RSA-Coordinometro-Optico/docs/context/pull_coordinometro_context.md`
  - Blueprint: `RSA-Coordinometro-Optico/docs/blueprints/2026-11-26_despliegue_centralizado_dependencias_offline.md`
  - Módulos: `src/deploy/pull_coordinometro.py`, `src/deploy/preparar_deps_offline.sh`, `update.sh`
- ADR institucional relacionado: [ADR-029: Desacoplamiento de Runtime y Pipeline de Empaquetado ZIP Mensual](029_desacoplamiento_runtime_y_pipeline_empaquetado_zip_fotos_coordinometros.md)
