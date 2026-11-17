# 2. Arquitectura

## Stack

- Backend: Java 21 y Spring Boot 3.5.6.
- Frontend: React, TypeScript y Vite.
- Datos: PostgreSQL 16.
- Persistencia: JPA/Hibernate Code First y migraciones Flyway revisadas.

## Organización

El backend es un monolito modular **Feature-First**. Cada feature conserva su dominio, casos de uso, adaptadores y presentación. Las dependencias entre features pasan por contratos públicos; no se comparten entidades JPA, repositorios ni tablas internas.

Dentro de cada feature, las capas siguen una dirección hacia el dominio:

```text
presentation → application → domain
infrastructure → ports definidos por application
```

Las entidades JPA y los adaptadores de persistencia viven en `infrastructure/persistence`. Flyway modifica el esquema; Hibernate valida el mapeo y no actualiza automáticamente bases persistentes.

## Integración entre módulos

POS consume contratos de Inventory y Accounting; Marketing consume el contrato público de CRM. Las features son propietarias de sus reglas y datos. Los detalles aprobados están en [arquitectura](https://github.com/jeffersonmejia/app-distribuidas/blob/develop/docs/arquitectura.md) y [ORM Code First](https://github.com/jeffersonmejia/app-distribuidas/blob/develop/docs/orm-code-first.md).
