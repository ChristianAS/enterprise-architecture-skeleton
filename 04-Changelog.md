# 04 — Changelog

2026-06-04
- Módulos:
  - Eliminado módulo `Suplier` (singular) y todas sus referencias en el sistema.
- Scaffolding (Comandos):
  - `MakeGetCommand` y `MakeApiModuleCommand`:
    - Eliminada la pluralización automática de rutas; ahora respetan el nombre del argumento tal cual.
    - Las nuevas rutas se insertan siempre al FINAL del grupo de middleware correspondiente.
    - Se añade automáticamente un comentario `// ModuleName` antes de las rutas generadas.
  - `DeleteGetCommand` y `DeleteApiModuleCommand`:
    - Sincronizados para manejar nombres sin pluralizar y eliminar los comentarios de cabecera.
- Logging y Trazabilidad:
  - Reestructuración de canales: separación estricta entre `trace` (trazabilidad ligera) y `AdisoLog/serverLog` (errores críticos).
  - Actualización de `config/adisolog.php` con `error_channel` y `trace_channel`.
  - El sistema discrimina automáticamente el canal según el nivel de log.

2026-05-17
- Rutas y Controladores:
  - Añadido `ProcessingManagementController` con soporte para listado, detalle, creación y actualización.
  - Registradas nuevas rutas protegidas para `processingmanagements` en `v1`.
- Arquitectura y Backend:
  - Implementación de `ProcessingManagementRepository` y su interfaz.
  - Vinculación automática de `ProcessingManagementRepositoryInterface` en `RepositoryServiceProvider`.
- Configuración:
  - Desactivado el uso de symlinks para el paquete `AdisoLogManager` en `composer.json`.

2026-04-13
- Actualización mayor de la arquitectura y documentación (Laravel 12).
- Rutas y Controladores:
  - Añadidas rutas de passthrough en `protected.php`: `verify-user`, `change-password`, `logout`.
  - Añadidas rutas bajo validación externa: `profile`, `refresh-token`.
  - Los endpoints de autenticación gateway ahora tienen el prefijo `/auth/`.
- Seguridad y Middlewares:
  - Renombrado/Alias de middleware: `auth.external.verify` (antes `adiso.verify`).
  - Nuevo middleware `internal.call` (`InternalCallMiddleware`) para comunicación entre microservicios.
  - Implementación de Circuit Breaker y caché de perfiles en la validación de tokens externos.
- Manejo de Errores:
  - Estandarización de respuestas JSON para `api/*`: en error devuelve body vacío con código de estado adecuado (401, 403, 500, etc.) y registra detalles (mensaje, archivo, línea) en los logs del servidor.
- Scaffolding:
  - Refuerzo de los comandos `make:api-module` y `delete:api-module` para manejo de versiones y limpieza de recursos.
- Documentación:
  - Actualización completa de `01-Overview.md`, `02-API_Guide.md` y `03-Scaffolding.md`.

2025-11-29
- Unificación y limpieza de la documentación.
  - Se crearon:
    - `01-Overview.md` (actualizado): visión general, principios y configuración esencial.
    - `02-API_Guide.md`: rutas/versionado, seguridad/middlewares, health/version y pruebas manuales.
    - `03-Scaffolding.md`: comandos Artisan y prácticas de desarrollo.
    - `04-Changelog.md`: historial de cambios.
  - Se eliminaron documentos duplicados o desactualizados para mantener una única fuente de verdad.

Cambios de arquitectura recientes (resumen)
- Rutas versionadas por prefijo configurable y sin closures (apto para `route:cache`).
- Middlewares con alias: `auth.format`, `adiso.verify`, `inject.client`, `security.headers`, `cache.response`.
- Rate limiting centralizado en `RouteServiceProvider`.
- Manejo de errores JSON global para `api/*` en `bootstrap/app.php`.
- Comando `make:api-module` para scaffolding de módulos completos.
