# Changelog


## [Unreleased]

## [1.0.6] - 2026-12-04

### Changed

- **Comandos traducibles**: los 7 mensajes de `/data_miner` (volcado, análisis de mods, monitor de rendimiento, trazadores de eventos y de latencia, parada y aviso de latencia no iniciada) usan ahora claves de idioma con el texto en inglés como respaldo. Antes iban fijos en el código y las claves antiguas de `lang` (`dataminer.command.dump*`, `dataminer.command.perf.*`) no se usaban. `en_us` y los 12 idiomas con las 7 claves nuevas.
- **Texto de ayuda**: el aviso de latencia no iniciada apunta a `/data_miner latency start` (en algunas líneas decía `/dataminer`).

## [1.0.5] - 2026-11-16

### Added

- **Traducciones**: añadidos los 12 idiomas estándar (`es_es`, `es_mx`, `pt_br`, `fr_fr`, `de_de`, `it_it`, `ru_ru`, `pl_pl`, `ja_jp`, `ko_kr`, `zh_cn`, `zh_tw`) para los textos de los comandos `/dataminer dump` y `/dataminer perf`. Sin cambios de funcionalidad.

### Change

- **Workflow de GitHub**: eliminado `.github/workflows/build.yml`; ya no se publica en el snapshot público ni se ejecuta en GitHub.
- **Enlaces del mod**: `homepage` y `sources` de `fabric.mod.json` apuntan ahora al repositorio público de GitHub (`github.com/codex-skd/data-miner`) en lugar de `fabricmc.net` y del GitLab privado.

## [1.0.4] - 2026-10-30

### Changed

- **Variables de CurseForge**: `docs/curseforge/project_vars.md` pasa a `docs/curseforge/project.env` (formato env: `PROJECT_ID`, `GAME_VERSIONS`, `RELEASE_TYPE`, `RELATIONS`). La documentación genérica se centraliza en `codex-docs/reference/CURSEFORGE.md` y los scripts de subida y consulta leen el nuevo fichero.
- **Sin cambios en el mod**: solo documentación y tooling. Versión **exenta de subida a CurseForge** (no hay JAR nuevo que publicar); se versiona por ser un cambio de proceso importante.

## [1.0.3] - 2026-10-29

### Changed

- **Tokens de CurseForge**: el token de subida y la clave Core ya no se guardan en `docs/curseforge/project_vars.md`; se leen de las variables de entorno de usuario `API_MOD_UPLOAD_CURSEFORGE` y `API_MOD_GET_CURSEFORGE`. Los scripts de subida y consulta se han adaptado y la documentación se ha actualizado.
- **Sin cambios en el mod**: solo documentación y tooling. Versión **exenta de subida a CurseForge** (no hay JAR nuevo que publicar); se versiona por ser un cambio de proceso importante.

## [1.0.2] - 2026-08-12

### Change

- **Nombre de JAR con versión del cargador**: el artefacto ahora se compila como `data_miner-26.2-fabric-0.19.3-1.0.2.jar` (se añade la versión de cargador/NeoForge al nombre del archivo). Empaquetado y documentación; sin cambios de funcionalidad.

Todos los cambios notables de DataMiner (Fabric) se documentan en este archivo.

El formato sigue [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
y el proyecto adhiere a [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.1] - 2026-08-02

### Cambiado

- **Release estable 1.0.1**. Promovido a estable tras prueba exitosa en instancia Fabric 26.2 (todos los archivos del startup generados correctamente).
- JAR: `data_miner-26.2-fabric-1.0.1.jar`.

## [1.0.0] - 2026-08-02

### Cambiado

- **Release estable 1.0.0**. Promovido desde `0.0.0-beta.2` tras prueba exitosa en instancia Fabric 26.2 (todos los archivos del startup generados correctamente).
- JAR: `data_miner-26.2-fabric-1.0.0.jar`.

## [0.0.0-beta.2] - 2026-08-02

### Cambiado

- Rebuild del JAR para subida a CurseForge con nombre de archivo correcto (`data_miner-26.2-fabric-0.0.0-beta.2.jar`).

## [0.0.0-beta.1] - 2026-08-02

### Añadido

- Port completo desde DataMiner NeoForge 26.2 a **Fabric 26.2** (Fabric Loader 0.19.3, Fabric API 0.156.0+26.2).
- Volcado de registros a JSON (blocks, items, entities, sound events, potions, etc.).
- Monitorización de rendimiento (FPS min/max/avg, MSPT min/max/avg).
- Trazado de eventos en vivo (movimiento, bloques, daño, muerte, chunks).
- Medición de latencia (comer, romper bloques, ticks lentos >50ms).
- Análisis de impacto de mods por namespace.
- Análisis completo de mods con dependencias y detección de problemas.
- Redirección de logs WARN/ERROR de terceros a `logs/captured.log`.
- Detección inteligente de incidencias (refmaps, ATs, texturas, pack.meta).
- Ejecución asíncrona de I/O para no bloquear el juego.
- 9 comandos: `/data_miner dump`, `perf start/stop`, `events start/stop`, `latency start/stop/stats`, `mods analyze`.
- Configuración JSON en `config/data_miner.json`.
