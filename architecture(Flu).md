# Arquitectura Skeleton Flutter Enterprise

Este documento describe la organizacion actual del proyecto. La referencia operativa para reutilizar esta base en otros repositorios esta en [project_base.md](project_base.md).

El proyecto implementa una estructura modular por features con separacion de capas, DI central y contratos en `core`. El objetivo es preservar comportamiento y reducir acoplamiento sin romper la app existente.

## 1. Capas de la Arquitectura

### 🔵 Capa de Presentación (Presentation Layer)
Contiene todo lo relacionado con la UI y la gestión de estados.
- **Widgets/Pages**: Componentes visuales de Flutter.
- **Cubit/BLoC**: Maneja el estado de la vista y se comunica con la capa de datos.
- **States**: Representan los diferentes estados de la UI (initial, loading, loaded, error).
- **Validators**: Lógica de validación de formularios específica de la feature.

### 🟢 Capa de Dominio (Domain Layer)
Contiene la lógica de negocio pura, independiente de frameworks externos.
- **Entities**: Objetos de negocio puros que representan los conceptos centrales.
- **Use Cases**: Casos de uso que orquestan la lógica de negocio.
- **Repository Interfaces**: Contratos abstractos que definen las operaciones disponibles.

### 🟠 Capa de Datos (Data Layer)
Encargada de la obtención y persistencia de datos.
- **Models**: Representaciones de datos (JSON) que extienden de `Equatable` e implementan las entidades de dominio.
- **Repositories**: Implementaciones de las interfaces del dominio que coordinan el flujo entre DataSources.
- **DataSources**: Consumo directo de APIs (Remote) o almacenamiento local (Local).

### 🟡 Capa Core
Contiene la lógica transversal compartida por toda la aplicación:
- **Config**: Configuraciones globales, variables de entorno y constantes de la aplicación.
- **DI**: Configuración de inyección de dependencias con `get_it`.
- **Network**: Cliente HTTP (Dio), interceptores (Auth, Connectivity), manejador de respuestas y endpoints.
- **Errors**: Manejo estandarizado de excepciones y fallos con traducción a mensajes de usuario.
- **Utils**: Extensiones, helpers, mixins y utilidades compartidas (validación, hex color, basic auth).
- **Presentation**: Componentes de UI compartidos entre features (SplashScreen, widgets comunes).

## 2. Flujo de Datos Típico

1. El **Widget** despacha un evento al **Cubit** (ej: `LoginCubit.login()`).
2. El **Cubit** emite estado `Loading` y llama a un método del **Repository** (vía interfaz del dominio).
3. El **Repository** decide la estrategia de datos (cache-first, network-only, etc.) y llama al **DataSource** apropiado.
4. El **DataSource** realiza la petición HTTP (Remote) o consulta la BD local (Local) y retorna un **Model**.
5. El **Repository** mapea el Model a Entity (si aplica) y devuelve el resultado al **Cubit**.
6. El **Cubit** aplica `emit()` con el estado correspondiente:
    - Éxito → `AuthLoaded(user: entity)`
    - Error → `AuthError(message: failure.message)`
7. La **UI** reacciona al estado mediante `BlocBuilder`/`BlocListener` y se actualiza automáticamente.

### Diagrama de Flujo
```
Widget → Cubit → Repository (Interface) → Repository → DataSource → API/DB
                                                              ↓
                                                           Model
                                                              ↓
Widget ← Cubit ← Entity/Failure ← Repository ←────────────────┘
```

## 3. Estructura de una Feature Típica

```
features/
└── auth/
    ├── data/
    │   ├── datasources/
    │   │   ├── auth_remote.dart
    │   │   └── auth_local.dart
    │   ├── models/
    │   │   └── user_model.dart
    │   └── repositories/
    │       └── auth_repository.dart
    ├── di/
    │   ├── auth_events.dart
    │   ├── auth_injection.dart
    │   └── auth_observer.dart
    └── presentation/
        ├── cubit/
        │   ├── auth_cubit.dart
        │   └── auth_state.dart
        ├── pages/
        │   └── auth_screen.dart
        └── widgets/
            ├── login_form.dart
            └── register_form.dart
```

## 4. Inyección de Dependencias

Utilizamos `get_it` en `core/di/core_injection.dart` y en cada feature (`features/{feature}/di/{feature}_injection.dart`) para gestionar el ciclo de vida de los objetos:

### Tipos de Registro
- **Singletons**: Para servicios globales que viven durante toda la aplicación.
  ```dart
  getIt.registerSingleton<AppConfig>(config);
  getIt.registerSingleton<Dio>(dioInstance);
  ```
- **LazySingletons**: Inicializados bajo demanda, persisten en memoria.
  ```dart
  getIt.registerLazySingleton<AuthRemoteDataSource>(() => AuthRemoteDataSourceImpl(dio: getIt()));
  ```
- **Factories**: Nueva instancia cada vez que se solicita. Ideal para Cubits.
  ```dart
  getIt.registerFactory<AuthCubit>(() => AuthCubit(loginUseCase: getIt()));
  ```

### Jerarquía de Registro
1. **Core** (`core_injection.dart`): Config, Logs, SecureStorage, Dio + Interceptors.
2. **Feature** (`feature_injection.dart`): DataSources → Repositories → UseCases → Cubits.

## 5. Sistema de Autenticación y Contratos (Spec-First)

El flujo de autenticación y todas las interacciones con la API se definen primero como contratos inmutables en la carpeta `specs/` de la raíz del proyecto. Esto asegura que el frontend y el backend estén sincronizados.

### Flujo Completo
1. **Contrato**: Definición del endpoint y reglas en `specs/auth/`.
1. **Registro**: POST `/v1/auth/register` con Basic Auth → Usuario creado (estado pendiente).
2. **Login**: POST `/v1/auth/login` con Basic Auth + credenciales → Token Bearer + Refresh Token.
3. **Almacenamiento Seguro**: Tokens guardados en `FlutterSecureStorage` con encriptación.
4. **Interceptor Automático**: `AuthInterceptor` adjunta el token Bearer a todas las peticiones no públicas.
5. **Refresh Token**: Ante error 401, se intenta renovar el token con `/v1/user/refresh-token`.
6. **Logout**: POST `/v1/logout` + limpieza de almacenamiento seguro.

### Capas de Seguridad
- **Basic Auth**: Solo para endpoints públicos (login/register). Credenciales de cliente (ID/Secret) de la Configuracion de la Aplicación.
- **Bearer Token**: Para endpoints protegidos. Token JWT almacenado en SecureStorage.
- **HTTP-only en Web**: Las cookies seguras se gestionan automáticamente en plataformas web.

## 6. Manejo de Errores Estandarizado

### Jerarquía de Excepciones
```
Exception (dart:core)
├── ServerException (Dio errors, 4xx/5xx)
├── ValidationException (Errores de formulario 422)
├── NoInternetException (Sin conectividad)
├── CacheException (Errores de almacenamiento local)
└── AuthException (Errores específicos de autenticación)
```

### Jerarquía de Fallos (Capa de Presentación)
```
Failure (abstract, Equatable)
├── ServerFailure (Errores del servidor)
├── NetworkFailure (Sin conexión)
└── CacheFailure (Errores locales)
```

### Mapeo Exception → Failure
Los **Repositories** capturan excepciones y las convierten en `Failure` usando un patrón consistente:
```dart
try {
  final result = await remoteDataSource.getData();
  return Right(result.toEntity());
} on ServerException catch (e) {
  return Left(ServerFailure(e.message));
} on NoInternetException {
  return const Left(NetworkFailure());
}
```

### Interceptor de Conectividad
`ConnectivityInterceptor` verifica la conexión antes de cada petición y rechaza inmediatamente con `NoInternetException` si no hay red.

## 7. Sistema de Logging (AdisoLog)

### Características
- **Formato Estructurado**: Campos fijos (nivel, módulo, función, mensaje) para facilitar el parseo.
- **Niveles de Log**: debug, info, warning, error, critical.
- **Rotación de Archivos**: Gestión automática de archivos de log por tamaño/fecha.
- **Integración con Interceptors**: Registro automático de peticiones HTTP y errores de red.

### Casos de Uso
- **Debugging**: Seguimiento del flujo de autenticación y redirecciones.
- **Auditoría**: Registro de acciones de usuario y respuestas del servidor.
- **Diagnóstico**: Errores 401, timeouts, y problemas de conectividad.


### Acceso Tipado
La clase `AppConfig` proporciona acceso tipado y validado a todas las variables de entorno, con fallbacks seguros para desarrollo.

## 9. Tema y Estilos

### Sistema de Colores Dinámico
- **Paleta Corporativa**: Colores definidos en `APP_COLORS` (primarios, acentos, texto, bordes).
- **Paleta Arcoíris**: Colores vibrantes y pastel para gráficos y visualizaciones.
- **Extensión HexColor**: Conversión segura de strings hexadecimales a `Color` de Flutter.
- **Material 3**: Soporte completo con `ColorScheme.fromSeed()`.

### Tipografía
- **Fuente Principal**: Montserrat (Google Fonts).
- **Escala Tipográfica**: displayLarge → labelLarge con pesos y tamaños predefinidos.
- **TextTheme Aplicado**: Colores por defecto sincronizados con la paleta corporativa.

### Componentes Tematizados
- **AppBar**: Fondo primario con texto blanco, sin elevación.
- **ElevatedButton**: Estilo consistente con colores corporativos.
- **InputDecoration**: Bordes y estilos de validación unificados.

## 10. Validación de Formularios

### Mixin de Validación Reutilizable
El mixin `Validation` proporciona validadores comunes:
- **Email**: Formato RFC 5322, campo obligatorio.
- **Password**: Longitud mínima configurable (8 caracteres por defecto).
- **Confirm Password**: Coincidencia exacta con el campo original.
- **Expresiones Regulares**: Centralizadas en `VALIDATION` map para consistencia.

### Patrones Validados
- RUT chileno: `^[0-9]{8,10}-([0-9]|K)$`
- Patentes vehiculares: `^[a-zA-Z0-9]{6,8}$`
- Teléfonos internacionales: `^\+?[1-9]\d{1,14}$`
- Tarjetas de crédito: Visa, Mastercard, Amex, etc.
- URLs, IPs, fechas, horas, códigos postales.

## 11. Extensiones y Utilidades

### Extensiones Disponibles
- **HexColor**: `.toColor()` en String para conversión segura de colores hexadecimales.
- **BuildContext**: Extensiones para navegación, temas, y media queries (pendiente de implementar).
- **DateTime**: Formateo y manipulación de fechas (pendiente de implementar).

### Mixins
- **BasicAuthorization**: Generación de headers Basic Auth para handshake inicial.
- **Validation**: Validadores de formularios reutilizables.

## 12. Navegación con GoRouter

### Características
- **Redirección Automática**: Basada en estado de autenticación del `AuthCubit`.
- **Rutas Tipadas**: Definidas en `AppRoutes` desde configuración central.
- **Deep Links**: Soporte nativo para navegación profunda (pendiente de configuración avanzada).
- **Transiciones**: Animaciones personalizables entre rutas (pendiente de implementar).
