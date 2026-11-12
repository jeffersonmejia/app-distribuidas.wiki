# ERP + CRM multitenant

Documentación técnica del scaffold y de las decisiones registradas para el ERP + CRM multitenant.

## Navegación

- [Requisitos iniciales](Requisitos-iniciales)
- [Arquitectura y decisiones técnicas](Arquitectura-y-decisiones)
- [Módulos y responsabilidades](Modulos-y-responsabilidades)
- [Entorno local](Entorno-local)
- [API y Swagger](API-y-Swagger)
- [Seguridad y multitenancy](Seguridad-y-multitenancy)
- [Flujo de trabajo y calidad](Flujo-de-trabajo-y-calidad)
- [Gestión del proyecto](Gestion-del-proyecto)

## Estado del documento

Esta wiki distingue entre decisiones acordadas, configuración que existe en el repositorio y trabajo pendiente. La presencia de una tecnología en los requisitos no significa que su implementación ya exista.

## Resumen

El proyecto prepara un ERP + CRM con frontend React/TypeScript y backend Java/Spring Boot. La organización acordada es Feature-First. Se eligió PostgreSQL compartido con `tenant_id`; el aislamiento efectivo por tenant, autenticación y Row-Level Security (RLS) siguen pendientes de diseño e implementación.

El repositorio incluye infraestructura local de PostgreSQL y SonarQube con Docker Compose, validación de Conventional Commits en Pull Requests, administración automatizada de GitHub Projects y configuración de Springdoc/OpenAPI para desarrollo local.
