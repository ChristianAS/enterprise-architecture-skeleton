# Base Reusable del Proyecto

Este repositorio esta organizado para servir como base de aplicaciones Flutter de negocio. La prioridad es preservar comportamiento, reducir acoplamiento y mantener una forma de crecimiento consistente.

## Objetivo

- Reutilizar la misma base en nuevos proyectos.
- Mantener features aisladas entre si.
- Conservar una capa `core` comun para infraestructura transversal.
- Evitar que la UI dependa de detalles de red, storage o configuracion global.

## Capas

### `core`

Contiene infraestructura compartida:

- `config`: configuracion, rutas, tema, strings, constantes y compatibilidad de entorno.
- `di`: composicion raiz de dependencias.
- `network`: cliente HTTP, interceptores, contratos de red y providers de token.
- `errors`: excepciones y fallos compartidos.
- `utils`: helpers, mixins y extensiones.
- `presentation`: widgets o pantallas compartidas.

### `features`

Cada feature debe ser una unidad aislada con:

- `data`: modelos, interfaces, data sources y repositorios.
- `presentation`: cubit, estados, paginas y widgets.
- `di`: registro de dependencias de la feature.

### `shared`

Solo para piezas reutilizables por varias features y que no pertenecen al core de infraestructura.

## Reglas de dependencia

1. `presentation` depende de `data` solo via contratos o cubits.
2. `data` no importa widgets ni estados de UI.
3. `repositories` coordinan fuentes de datos, no presentan UI.
4. `core` no debe conocer detalles de una feature especifica.
5. Las features no deben depender entre si por import directo salvo contratos realmente compartidos.

## Composicion

La aplicacion se monta desde tres puntos:

- `lib/main.dart`: arranque, plataforma y router.
- `lib/injection.dart`: ensamblado central.
- `lib/core/di/core_injection.dart`: registro de servicios base.

## Contrato de configuracion

`AppConfig` representa el entorno en tiempo de ejecucion.
`AppSettings` actua como fachada de compatibilidad y vive dentro de `core/config`.
Las pantallas nuevas no deben leer configuracion global salvo que sea estrictamente necesaria.

## Convenciones recomendadas

- Usar `Cubit` para estado local de pantalla.
- Usar interfaces en la capa de datos.
- Mapear excepciones a fallos antes de regresar a presentation.
- Registrar dependencias por feature.
- Mantener la UI declarativa y sin side effects de red.

## Calidad minima

Antes de dar una feature por terminada:

- `flutter analyze lib` debe quedar limpio.
- No deben quedar `print()` en codigo de produccion.
- La feature debe tener su modulo `di`.
- Los mensajes y constantes compartidas deben venir del core, no de texto hardcodeado dentro de widgets complejos.

## Extension a nuevos proyectos

Si este repositorio se usa como base, conserva esta secuencia:

1. Copia la estructura de `core`.
2. Crea una nueva feature aislada.
3. Registra sus dependencias de forma local.
4. Conecta todo desde la composicion raiz.
5. Mantiene compatibilidad con `AppConfig` y `AppSettings` mientras migra el proyecto.
