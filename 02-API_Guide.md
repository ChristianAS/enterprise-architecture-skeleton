# 02 — API Guide (Rutas, Seguridad, Health, Pruebas)

Esta guía unifica cómo se enruta, protege y prueba la API.

Routing y Versionado (resumen)
- Prefijo configurable: `config('api.prefix', 'v1')` → por defecto `/v1`.
- Estructura: `routes/api.php` carga `routes/api/v1/{public,auth,protected}.php` y `routes/dev.php` en local.
- Fallback controller para rutas no encontradas.
- Sin closures en rutas para soportar `php artisan route:cache`.

Mapa de Endpoints
- Público
  - `GET /{prefix}/health` → `HealthController@index` (cacheado 30s).
  - `GET /{prefix}/health/detailed` → `HealthController@detailed` (throttle 10/min) — revisa DB, cache y queue.
  - `GET /{prefix}/version` → `VersionController@index` (cacheado 300s) — app, api y laravel versions.
- Autenticación Gateway (Basic + throttle)
  - `POST /{prefix}/auth/register`
  - `POST /{prefix}/auth/login`
  - `POST /{prefix}/auth/forgot-password`
  - `POST /{prefix}/auth/reset-password`
  - Middlewares: `auth.format` (exige `Authorization: Basic <TOKEN>`) + `throttle:5,1` (o `throttle:auth`).
- Protegido (Bearer Externo/ADISO)
  - Grupo `inject.client` (inyecta `client_id` desde `x-client-id`).
  - Pass-through (no requieren validación previa de token local, el servicio externo la hará):
    - `PUT /{prefix}/verify-user` → `AuthController@verifyUser`.
    - `POST /{prefix}/change-password` → `AuthController@changePassword`.
    - `POST /{prefix}/logout` → `AuthController@logout` (idempotente).
  - Grupo `auth.external.verify` (exige `Authorization: Bearer <TOKEN>` válido):
    - `GET /{prefix}/profile` → `AuthController@userProfile` (inyecta `adiso_user_profile` en request).
    - `POST /{prefix}/refresh-token` → `AuthController@refreshToken`.
    - Usuarios (`UserController`):
      - `POST /{prefix}/users` → `store` (soporta registro encadenado en auth externo).
      - `GET /{prefix}/users` → `index`.
      - `PUT /{prefix}/users/{userId}` → `update`.
    - Gestión de Procesamiento (`ProcessingManagementController`):
      - `POST /{prefix}/processingmanagements` → `store`.
      - `GET /{prefix}/processingmanagements` → `index`.
      - `GET /{prefix}/processingmanagements/{processingManagementId}` → `show`.
      - `PUT /{prefix}/processingmanagements/{processingManagementId}` → `update`.
Seguridad y Middlewares
- Aliases (definidos en `bootstrap/app.php`):
  - `auth.format` → `BasicAuthFormat`: valida `Authorization: Basic ...` en endpoints de auth gateway.
  - `auth.external.verify` (alias `adiso.verify`) → `VerifyAdisoToken`: valida Bearer contra ADISO. Implementa:
    - Circuit Breaker: detecta caídas del servicio externo para no saturarlo.
    - Caché: almacena perfiles válidos por TTL configurable.
    - Modo Mock: si `services.adiso.enable_authenticate=false`, inyecta un perfil de "Dev Mode".
  - `inject.client` → `InjectClientID`: exige header `x-client-id` y lo expone como `client_id`. Opcionalmente maneja `x-application-id`.
  - `internal.call` → `InternalCallMiddleware`: permite llamadas internas entre servicios usando headers especiales (`X-Internal-Call: 1`) y tokens internos.
  - `security.headers` → `SecurityHeaders`: headers de seguridad globales (CSP, HSTS, etc.).
  - `cache.response` → `CacheResponse`: caché en GET por N segundos.
- Rate limiting (`App\Providers\RouteServiceProvider`):
  - `auth`: `api.throttle.auth` (por IP). 429 con JSON personalizado.
  - `api`: `api.throttle.general` (por userId/IP). 429 con JSON personalizado.
- Manejo de errores JSON (`bootstrap/app.php`):
  - Para `api/*` o `{prefix}/*` responde JSON consistente. En debug añade `exception`, `file`, `line`.

Validaciones relevantes
- `AuthController@register` valida: `name`, `email`, `password|min:8|confirmed`, `application_id`, `ext_user_id`, `ext_client_id`. Nota: `application_id` puede venir en el body o en el header `x-application-id`.
- `AuthController@login` valida: `email`, `password|min:8`, `application_id`, `remember_me` opcional.
- `UserController@store|update` usan `CreateUserRequest`/`UpdateUserRequest` (ver app/Http/Requests/...).

Health & Observabilidad
- Logging y Trazabilidad:
  - **Canal `trace`**: Trazabilidad técnica ligera. Registra eventos de auditoría y detección de errores sin detalles sensibles extensos.
  - **Canal `AdisoLog` (serverLog)**: Registro empresarial estructurado para errores críticos. Incluye contexto enriquecido (Request ID, IP, Usuario, Acción, Stack Trace).
  - La lógica está centralizada en `LogService` y el trait `AdisoErrorLogger`, que discriminan automáticamente el destino según el nivel de log (Error/Critical a AdisoLog, Info/Debug a trace).
- `HealthController@detailed` verifica:
  - DB: conexión vía PDO.
  - Cache: set/get clave `health_check`.
  - Queue: cuenta tabla `jobs`.
- Responde `healthy` (200) o `degraded` (503) con detalles.

Pruebas manuales (cURL)
- Público
```bash
curl -s http://localhost:8000/v1/health | jq
curl -s http://localhost:8000/v1/health/detailed | jq
curl -s http://localhost:8000/v1/version | jq
```
- Auth (Basic)
```bash
BASIC="Basic $(printf 'client:secret' | base64)"
curl -s -X POST -H "Authorization: $BASIC" -H 'Content-Type: application/json' \
  -d '{"name":"Alice","email":"alice@example.com","password":"P4ssw0rd!","password_confirmation":"P4ssw0rd!","application_id":1,"ext_user_id":1,"ext_client_id":10}' \
  http://localhost:8000/v1/register | jq

curl -s -X POST -H "Authorization: $BASIC" -H 'Content-Type: application/json' \
  -d '{"email":"alice@example.com","password":"P4ssw0rd!","application_id":1}' \
  http://localhost:8000/v1/login | jq

curl -s -X POST -H 'Content-Type: application/json' http://localhost:8000/v1/logout | jq
```
- Protegido (Bearer + x-client-id)
```bash
TOKEN="<PASTE_TOKEN>"
curl -s -H "Authorization: Bearer $TOKEN" -H 'x-client-id: 10' \
  http://localhost:8000/v1/users | jq

curl -s -X POST -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"name":"Bob"}' http://localhost:8000/v1/users | jq

curl -s -X PUT -H "Authorization: Bearer $TOKEN" -H 'x-client-id: 10' -H 'Content-Type: application/json' \
  -d '{"name":"Bob Updated"}' http://localhost:8000/v1/users/123 | jq
```

Flujo especial: creación de usuarios y registro en auth
- Al crear un usuario en FAST mediante `POST /{prefix}/users`, el sistema construye el payload y realiza el registro mediante una llamada interna de servicio (sin auto-llamarse por URL) con el siguiente mapeo:
  - x (excluido del input final del cliente): `name` y `email` se obtienen del body original de creación de usuario. Si `name` no existe, se deriva de `first_name` + `last_name`.
  - y (desde entorno): `password` y `password_confirmation` se toman de `config('api.default_pass')` que a su vez lee `DEFAULT_PASS` desde `.env`.
  - z (ID FAST): `ext_user_id` se toma del ID del usuario recién creado en FAST (preferencia `user_id`, compatibilidad `id`). `application_id` se obtiene del body o, si falta, del header `x-application-id`.
  - w (cliente externo): `ext_client_id` se toma del header obligatorio `x-client-id` (o del campo `client_id` inyectado por el middleware `inject.client`).
- Para el registro en ADISO, si está disponible un `Authorization: Basic ...` válido puede reutilizarse; de lo contrario, se usa `ADISO_INTERNAL_BASIC` o se genera con credenciales internas (`ADISO_INTERNAL_USERNAME`/`ADISO_INTERNAL_PASSWORD`). Al ser una llamada directa de servicio, no depende de middlewares de rutas internas.
- La respuesta de `users.store` incluye un bloque `auth_register` con `called`, `ok` y `status`, pero un error en el registro externo no impide que el usuario FAST sea creado (se devuelve 201 con detalle del fallo de registro).

Ejemplo de creación y registro encadenado
```bash
TOKEN="Bearer <TOKEN_ADISO_VALID>"
curl -s -X POST \
  -H "Authorization: $TOKEN" \
  -H 'Content-Type: application/json' \
  -H 'x-client-id: 10' \
  -H 'x-ext-user-id: 1000' \
  -d '{
        "email":"dominga@ariketa.com",
        "first_name":"Dominga",
        "last_name":"Astudillo",
        "status_id":1,
        "user_type":"internal",
        "created_user_id":1
      }' \
  http://localhost:8000/v1/users | jq
```
Respuesta (ejemplo):
```json
{
  "message": "User creado exitosamente",
  "data": { "id": 3000, "email": "dominga@ariketa.com" },
  "auth_register": { "called": true, "ok": true, "status": 201 }
}
```

Buenas prácticas
- Cachear GET públicos y limitar tráfico sensible.
- Mantener `services.adiso.enable_authenticate=true` en prod; usar mock solo en dev/testing.
- No exponer datos sensibles en `health` y `version` en ambientes productivos (usar flags de `config/api.php`).
