# Requisitos iniciales

Fuente: [`requerimientos_iniciales.md`](https://github.com/jeffersonmejia/app-distribuidas/blob/main/requerimientos_iniciales.md), el prompt de arranque del proyecto.

## Objetivo original

Preparar la estructura base de un ERP + CRM multitenant para seis desarrolladores. El alcance inicial prohibía implementar lógica de negocio y código de aplicación; permitía preparar la estructura y configuraciones funcionales de Docker, PostgreSQL, SonarQube, commitlint y GitHub Actions.

## Arquitectura solicitada

- Backend: Java y Spring Boot, monolito modular con Spring Modulith, organización Feature-First y arquitectura hexagonal dentro de cada feature.
- Persistencia: JPA/Hibernate Code First sobre PostgreSQL compartido con `tenant_id`.
- Frontend: React y TypeScript, Feature-First, componentes reutilizables, tema y tokens globales.
- Módulos iniciales: identity, tenancy, CRM, POS, inventory, accounting, projects y marketing.
- RLS, autenticación y lógica de negocio quedaban expresamente pendientes en la etapa de scaffold.

## Restricciones originales

- No crear clases Java, componentes React, entidades, controladores, endpoints ni pruebas en la etapa inicial.
- No crear contenedores de las aplicaciones ni agregar Kubernetes, Grafana o Prometheus.
- No versionar credenciales reales. Los servicios locales usan variables de entorno y valores de ejemplo.
- No conservar directorios vacíos con `.gitkeep`; Git no versiona directorios vacíos.
- No cambiar ramas ni realizar commits o push como parte del scaffolding original.

## Evolución del alcance

El repositorio actual ya incluye una base ejecutable de frontend, un `pom.xml` de backend y documentación de Swagger. El tablero también contiene tareas de implementación. Esto refleja trabajo posterior al alcance de scaffold descrito aquí. Las restricciones iniciales son el registro del objetivo original, no una descripción completa del estado actual.
