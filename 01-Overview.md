# 01 — Overview

Plantilla de API REST en Laravel 12 enfocada en: versionado de rutas, seguridad explícita por middleware, límites de tráfico y comandos Artisan para escaffolding de módulos.

- Laravel: 12.x
- PHP: 8.3
- DB: SQL Server (driver `sqlsrv`)
- Autenticación: híbrida — Basic (solo para endpoints de autenticación) + Bearer externo (ADISO) para rutas protegidas.
- Middlewares: `auth.format`, `auth.external.verify` (antes `adiso.verify`), `inject.client`, `security.headers`, `cache.response`, `internal.call`.
- Queue/Cache: configurables (ver `.env.example`).
- Paquetes: HTTP Client (Laravel), Guzzle, logging interno (AdisoLog / AdisoErrorLogger).
- Manejo de Errores: Respuestas JSON consistentes (vacías con código de estado adecuado) para rutas `api/*` y `v1/*`. Errores críticos registrados en `AdisoLog`, trazabilidad en `trace`.
Pilares de la plantilla:
- Rutas versionadas (v1, v2, …) sin closures, aptas para `route:cache`.
- Inyección de contexto: `inject.client` inyecta `client_id` (desde `x-client-id`).
- Seguridad: Headers de seguridad globales y validación de tokens externos con caché local y Circuit Breaker.
- Generación de código: Comandos `make:api-module` y `delete:api-module` para ciclo de vida de módulos.
- Middlewares explícitos por responsabilidad: formato de Authorization, verificación de Bearer contra proveedor externo, headers de seguridad, cache de respuestas.
- Configuración centralizada en `config/api.php` (prefijo, throttling, flags de seguridad) y `config/app.php` (versión).
- Manejo de errores JSON consistente para todo `api/*` (configurado en `bootstrap/app.php`).
- Comando Artisan `make:api-module` para crear módulos (controller, requests, service, repository, modelos, rutas y provider) con wiring automático.

Estructura clave:
- Rutas: `routes/api.php` carga `routes/api/v1/public.php`, `auth.php`, `protected.php` y `routes/dev.php` en entornos locales.
- Controladores v1: `app/Http/Controllers/Api/V1/*` (por ejemplo `HealthController`, `UserController`).
- Seguridad: `app/Http/Middleware/*` (`BasicAuthFormat` → alias `auth.format`, `VerifyAdisoToken` → alias `adiso.verify`, `InjectClientID` → alias `inject.client`, `SecurityHeaders`, `CacheResponse`).
- Configuración: `config/api.php`, `config/app.php`, `config/cors.php`.

Flujo alto nivel:
1) Público: `GET /{prefix}/health`, `GET /{prefix}/version`.
2) Auth (Basic + throttle): `POST /{prefix}/login|register|forgot-password|reset-password`.
3) Protegido (Bearer ADISO): grupo `adiso.verify` y, cuando aplica, subgrupo `inject.client` para requerir `x-client-id`.
