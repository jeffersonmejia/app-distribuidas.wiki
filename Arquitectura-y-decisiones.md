# Arquitectura y decisiones técnicas

## Vista general

Se acordó un monolito modular para el backend y una aplicación React para el frontend. La organización Feature-First agrupa el código por capacidad de negocio. La separación hexagonal dentro del backend se definió como objetivo arquitectónico por feature.

```text
Frontend (React + TypeScript)
        │ HTTP / REST (previsto)
Backend (Java + Spring Boot)
  ├── identity
  ├── tenancy
  ├── crm
  ├── pos
  ├── inventory
  ├── accounting
  ├── projects
  └── marketing
        │
PostgreSQL compartido (tenant_id acordado; aislamiento por implementar)
```

## Decisiones y estado comprobable

| Tema | Decisión / estado |
| --- | --- |
| Organización backend | Feature-First; monolito modular acordado. Spring Modulith todavía no aparece como dependencia en `backend/pom.xml`. |
| Capas backend | Arquitectura hexagonal por feature acordada; su código y contratos están pendientes. |
| Persistencia | JPA/Hibernate Code First está en los requisitos; actualmente no hay dependencia JPA ni entidades en el `pom.xml`. |
| Base de datos | PostgreSQL 16 en Docker Compose. Se acordó base compartida y columna `tenant_id`; modelo, políticas y migraciones están pendientes. |
| Frontend | React + TypeScript con Vite; organizado con separación de app, features, componentes y tema. |
| API | Spring Web y Springdoc OpenAPI aparecen en `backend/pom.xml`; Swagger/OpenAPI solo se habilita con el perfil local `dev`. |
| Calidad | SonarQube Community y PostgreSQL independiente están definidos en Compose; análisis y Quality Gate están pendientes. |
| CI de commits | GitHub Actions valida todos los commits del PR a `develop` y `main`; tipos permitidos actualmente: `feat`, `fix`, `refactor`. |

## Límites entre módulos

Cada feature debe ser propietaria de sus reglas y persistencia. Las interacciones entre features deben realizarse mediante contratos explícitos (por definir), evitando que un módulo acceda directamente a repositorios internos de otro. El tablero ya registra esta regla para las relaciones POS–Inventario y Marketing–CRM.

Las decisiones detalladas de contratos, eventos, transacciones y dependencias permitidas se encuentran pendientes de documentarse en la tarea ARC-001 del tablero.

## Directorios vacíos

Git solo versiona archivos. Los directorios vacíos de la estructura propuesta no aparecen en un clon; cada equipo deberá crear los directorios de su feature al iniciar el trabajo. No se usarán archivos de relleno para conservarlos.
