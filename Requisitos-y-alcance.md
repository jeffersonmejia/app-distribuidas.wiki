# 1. Requisitos y alcance

## Objetivo

Construir de forma incremental un ERP + CRM para varias organizaciones. La aplicación usa una base PostgreSQL compartida y organiza el backend como monolito modular por feature.

El alcance se ejecuta mediante tareas con criterios de aceptación y dependencias en el [GitHub Project](https://github.com/users/jeffersonmejia/projects/5). La wiki resume el sistema; las tareas y sus instructivos son la fuente para el trabajo concreto.

## Estado de esta etapa

- Hay implementaciones backend para CRM, inventario, POS, contabilidad, proyectos y marketing, además de la base de identidad y tenancy.
- El frontend ya tiene tema visual, router, navegación y layout general.
- Las interfaces de dominio de clientes/sesión, inventario/ventas y proyectos/marketing/contabilidad siguen pendientes. FRONT-003, FRONT-004 y FRONT-005 están disponibles para ejecución.
- INT-001 continúa bloqueada hasta que se completen esas tareas frontend.

El estado puede cambiar con cada integración. Verifica siempre el tablero antes de usar esta lista para asignar trabajo.

## Fuera de alcance de una afirmación general

Que exista una feature o un endpoint no significa que toda la aplicación esté integrada ni que todos los módulos tengan una API HTTP. La autorización y el aislamiento tenant deben verificarse para cada flujo y persistencia antes de tratarlo como listo para producción.

**Referencias:** [GitHub Project](https://github.com/users/jeffersonmejia/projects/5) · [Tareas del repositorio](https://github.com/jeffersonmejia/app-distribuidas/tree/develop/docs/tasks)
