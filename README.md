# 🚀 Enterprise Architecture & Ecosystem Skeleton

Repositorio oficial de arquitectura, especificaciones y documentación técnica para el ecosistema enterprise basado en **Laravel 12 (Backend)** y **Flutter (Frontend)**.

---

## ℹ️ Nota de Autoría, Alcance y Propiedad Intelectual

> **Aviso de Confidencialidad, IP y Ecosistema de Servicios:**  
> Este repositorio constituye una **documentación técnica de arquitectura, diseño de sistemas y especificaciones del ecosistema**.  
> 
> * **Diseño Ecosistémico Completo:** Concebí y diseñé personalmente la arquitectura tecnológica integral de la empresa, implementando una arquitectura de microservicios e integraciones clave:
>   1. **Core Skeleton / API Gateway:** Estructura base modular en Laravel 12 / PHP 8.3 con resiliencia y utilidades CLI.
>   2. **Plataforma Centralizada de Identidad y Validación:** Microservicio autónomo en Laravel para autenticación y gestión de usuarios vía tokens **JWT**, actuando como proveedor de identidad central para todo el ecosistema.
>   3. **Microservicio de Notificaciones Centralizado (Notify Hub):** Servicio dedicado para orquestación y envío de notificaciones multicanal integrado con **Twilio** (SMS/WhatsApp) y correo.
>   4. **Frontend Cross-Platform:** Aplicación móvil/desktop en Flutter basada en Clean Architecture y BLoC/Cubit.
> * **Autoría:** Todo el diseño arquitectónico, la definición de patrones, el flujo inter-servicios y las herramientas CLI documentadas han sido **concebidos y desarrollados en su totalidad por mi persona** de forma individual como Arquitecto de Software / Líder Técnico.
> * **Herramientas de Desarrollo:** El flujo de trabajo y la estructuración del código han sido construidos utilizando el ecosistema profesional de **JetBrains (PhpStorm / IntelliJ IDEA)** bajo licencias activas.
> * **Restricción de Código Fuente:** El código fuente propietario de la implementación final no se incluye de forma pública en este repositorio por razones contractuales y de propiedad intelectual. Este espacio sirve exclusivamente como **portafolio de arquitectura y prueba de capacidad técnica de diseño enterprise**.

---

## 📌 Visión General del Sistema

Este repositorio consolida las buenas prácticas de diseño de software (Clean Architecture, DDD, SOLID), patrones de resiliencia y utilidades de desarrollo para construir soluciones de grado corporativo de manera estandarizada y escalable.

---

## 🛠️ Componentes de la Arquitectura

### 🐘 Backend (Laravel 12 & PHP 8.3)
Documentación de API Gateway, versionado de rutas, observabilidad y herramientas de automatización CLI:

* [01 — Overview](01-Overview.md): Visión general, middlewares y principios de diseño.
* [02 — API Guide](02-API_Guide.md): Rutas, seguridad, Circuit Breaker y guía de integración.
* [03 — Scaffolding](03-Scaffolding.md): Generación base de módulos vía CLI.
* [04 — Changelog](04-Changelog.md): Historial de evolución de la arquitectura.
* [05 — Commands](05-Commands.md): Comandos Artisan personalizados (`check:endpoint` y `delete:api-endpoint`).

---

### 📱 Frontend (Flutter Cross-Platform)
Estructura modular por *features* desacopladas usando Clean Architecture y gestión de estado reactiva:

* [Flutter Architecture Guide](architecture(Flu).md): Capas de presentación, dominio, datos y flujo con BLoC/Cubit.
* [Base Reusable](project_base(Flu).md): Reglas de desacoplamiento, inyección de dependencias y composición.

---

## 🔒 Pilares Clave Integrados

* **Seguridad & Autenticación:** Esquema híbrido con Basic Auth (Gateway) y validación de Bearer Tokens (JWT).
* **Resiliencia:** Patrón Circuit Breaker y caché local para resguardo de servicios externos de identidad.
* **Integración Multicanal:** Microservicio para despacho de notificaciones vía Twilio (SMS/WhatsApp) y proveedores SMTP.
* **Observabilidad:** Sistema de logs estructurado en JSON (`AdisoLog`) y trazabilidad por canal.
* **Productividad:** Automatización de boilerplate y wiring de capas vía comandos Artisan dedicados.
