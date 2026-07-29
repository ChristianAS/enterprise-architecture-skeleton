# 03 — Scaffolding (Comandos y prácticas)

Este documento resume cómo generar módulos y las prácticas recomendadas, actualizado al esquema de versionado y middlewares vigente.

## Módulos CRUD Completos
```bash
# Crear módulo API completo (incluye GET, POST, PUT)
php artisan make:api-module {Name} [--force] [--api-version|-A=v1]
```

## Reparación y Ampliación de Módulos
Si un módulo ya existe pero le faltan métodos o archivos base (Models, Requests), se puede usar el comando inteligente de chequeo:
```bash
# Analizar y completar un endpoint existente
php artisan check:endpoint {endpoint_name} [--api-version|-A=v1]
```
**,
search:
**Características de check:endpoint:**
- **Evaluación Inteligente**: Detecta qué rutas faltan en `protected.php` y qué métodos faltan en Controlador, Servicio y Repositorio.
- **Creación de Archivos Base**: Genera automáticamente `TableModel`, `ViewModel`, `CreateRequest` y `UpdateRequest` si no existen.
- **Limpieza de Rutas**: Evalúa si el módulo ya tiene rutas registradas; si existen, las elimina todas y las vuelve a escribir de forma consolidada para evitar duplicidad y desorden.
- **Soporte PK Compuesta**: Los modelos generados incluyen la estructura (comentada) para manejar llaves primarias compuestas (`setKeysForSaveQuery`).
- **Nomenclatura Automática**: Deduce nombres de tablas (`t_`, `v_`) y llaves primarias a partir del nombre del endpoint.
- **Case-Insensitivity**: Al añadir rutas, crea alias para soportar llamadas con mayúsculas/minúsculas mezcladas.

## Eliminación de Módulos y Endpoints
Para eliminar un módulo completo o partes específicas de forma segura:
```bash
# Eliminar un módulo completo (archivos, rutas y bindings)
php artisan delete:api-endpoint {Name} [--force] [--api-version|-A=v1]

# Eliminar solo un método específico de un endpoint
# Métodos soportados: index, show, store, update
php artisan delete:api-endpoint {Name} --method={method} [--force] [--api-version|-A=v1]
```

### Características de delete:api-endpoint:
- **Limpieza Selectiva**: Permite borrar métodos individuales de todos los archivos (Controller, Service, Repository, Interface) y de `protected.php`.
- **Eliminación de Requests**: Borra automáticamente los archivos `CreateRequest` y `UpdateRequest` asociados al remover los métodos `store` o `update`.
- **Limpia Bindings**: Al eliminar un módulo completo, remueve automáticamente el registro en `RepositoryServiceProvider`.
- **Seguridad**: Solicita confirmación antes de borrar, a menos que se use el flag `--force`.

## Módulos de Solo Lectura (Legacy)
Nota: Se recomienda usar `make:api-module` o `check:endpoint` para mayor control.
```bash
# Crear módulo GET (index/show)
php artisan makeGet {Name} [--force] [--api-version|-A=v1]
```

### Características de makeGet:
- **Generación Selectiva**: Solo crea Controller, Service, Repository e Interface.
- **Nombre de Módulo**: Respeta el nombre ingresado tal cual (sin pluralización automática). Ej: `ClientAppConfig` generará rutas `/clientappconfig`.
- **Modelo de Vista**: Crea el modelo en `app/Models/Views/{Name}.php` apuntando a una tabla `v_{name}`.
- **Sin Validaciones**: No genera `FormRequests` al ser solo lectura.
- **Rutas Automáticas**: Añade las rutas `index` y `show` (GET) al FINAL del grupo de middleware correspondiente en `protected.php`, precedidas por un comentario identificador (`// ModuleName`).

### Características de make:api-module:
- **Marcadores de Posición**: Inicializa `$table` y `$primaryKey` como `'*******'` en el modelo de tabla para obligar a la configuración manual y evitar errores accidentales.
- **CRUD Estándar**: Genera métodos `index`, `show`, `store` y `update` (sin `destroy` por política de proyecto).
- **Inteligencia de Pluralización**: Utiliza `Str::singular()` para parámetros de ID y mensajes de error (ej. `{cityId}`, "City no encontrado").
- **PK Compuesta**: Incluye la estructura para `setKeysForSaveQuery` comentada.
- **Rutas Consolidadas**: Inserta rutas en un solo bloque dentro de `protected.php`.
- **Log de Errores**: Implementa `AdisoErrorLogger` de forma nativa.

## Funcionamiento Interno
- **Versión de API**: Normaliza `--api-version` a `V1`. Si se omite, busca la carpeta más reciente.
- **Nombres**: No pluraliza automáticamente la ruta del endpoint. El nombre ingresado se usa tal cual.
- **Validaciones**: Genera Controller, FormRequests, Interface, Repository, Models (Table/View) y Service.
- **Bindings**: Actualiza automáticamente `RepositoryServiceProvider`.

Qué hace (App\Console\Commands\DeleteApiEndpointCommand):
- **Eliminación por Nombre**: Borra todos los componentes de un módulo API.
- **Eliminación por Método**: Permite remover solo una función específica del flujo (ej. solo el `update`).
- **Limpieza de Rutas**: Utiliza expresiones regulares para identificar y remover solo las líneas de rutas pertinentes en `protected.php`.
- **Limpia Bindings**: Remueve la vinculación en el `RepositoryServiceProvider` de forma automática.

Estructura generada (ejemplo `Product` para V1):
- Controller: `app/Http/Controllers/Api/V1/ProductController.php`
- Requests: `app/Http/Requests/CreateProductRequest.php`, `app/Http/Requests/UpdateProductRequest.php`
- Alternativa soportada por Delete: `app/Http/Resources/Requests/CreateProductRequest.php`, `UpdateProductRequest.php`
- Interface: `app/Interfaces/ProductRepositoryInterface.php`
- Repository: `app/Repositories/Eloquent/ProductRepository.php`
- Models: `app/Models/Tables/Product.php` (y/o `app/Models/Views/Product.php` si aplica)
- Service: `app/Services/ProductService.php`
- Service Provider: binding `Interface -> Repository`
- Rutas: modificaciones en `routes/api/v1/protected.php`

Rutas versionadas y carga dinámica
- El archivo `routes/api.php` usa `config('api.prefix', 'v1')` para cargar dinámicamente los archivos de la versión actual:
  - `routes/api/{prefix}/public.php`
  - `routes/api/{prefix}/auth.php`
  - `routes/api/{prefix}/protected.php`
- Asegúrate de que `API_PREFIX` esté definido en `.env` (por ejemplo, `API_PREFIX=v1`).

Middlewares y headers requeridos
- Todas las rutas protegidas se agrupan bajo `Route::middleware(['adiso.verify','inject.client'])`.
- El middleware `inject.client` exige únicamente el header:
  - `x-client-id` (obligatorio)
- Si viene `x-application-id`, se inyecta como `application_id` pero no es obligatorio para acceder a rutas protegidas.

Rutas generadas para un módulo `{products}`
Se registran dentro del grupo protegido combinado y requieren al menos `x-client-id`:
```
POST   /api/{vX}/products        -> {products}.store    (requiere x-client-id)
GET    /api/{vX}/products        -> {products}.index    (requiere x-client-id)
GET    /api/{vX}/products/{id}   -> {products}.show     (requiere x-client-id)
PUT    /api/{vX}/products/{id}   -> {products}.update   (requiere x-client-id)
```
Nota: `{vX}` corresponde a `API_PREFIX` (p.ej. `v1`). Los nombres de ruta no incluyen el prefijo de versión porque `routes/api.php` ya lo aplica con `->as($apiPrefix . '.')`.

Uso recomendado
1) Generar o reparar el módulo:
```bash
php artisan make:api-module Product --api-version=v1
# O si ya existe pero le faltan partes
php artisan check:endpoint product
```
2) Eliminar si es necesario:
```bash
# Eliminar módulo completo
php artisan delete:api-endpoint Product --force
```
3) Completar lógica en `Service` y `Repository` (consultas, reglas de negocio).
4) Revisar el Provider y bindings.
5) Validar las Requests y pruebas manuales (ver guía de API).
6) Refrescar cachés tras cambios en rutas o config:
```
php artisan route:clear && php artisan route:cache
php artisan config:clear && php artisan config:cache
```

Prácticas de arquitectura
- Sin closures en routes; usar controladores dentro del namespace versionado.
- Validar entrada con FormRequests.
- Regla de negocio en Services; acceso a datos en Repositories.
- Usar middlewares explícitos (auth.*, adiso.verify, inject.client, cache.response).
- Controlar rate limiting en `config/api.php` y políticas de seguridad asociadas.

