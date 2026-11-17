# 4. Multitenancy y seguridad

## Modelo

PostgreSQL usa una base y un esquema compartidos. Cada fila de negocio tenant-scoped debe tener `tenant_id NOT NULL`. El backend debe autorizar el acceso usando el actor autenticado y una membresía activa validada por Tenancy. Un `tenant_id` enviado por el cliente solo selecciona contexto; nunca concede acceso.

El contexto de `tenant_id` y `actor_id` debe propagarse explícitamente por solicitud y operación transaccional. No se debe reutilizar contexto global entre solicitudes.

## RLS y persistencia

Las políticas RLS deben fallar cerradas, filtrar lectura y escritura con `USING` y `WITH CHECK`, y ejecutarse con un rol runtime sin privilegios de propietario, superusuario ni `BYPASSRLS`. Cada feature debe coordinar su entidad JPA, migración Flyway, constraints tenant-scoped, políticas y pruebas. La presencia de estas reglas en la arquitectura no certifica que estén implementadas en todas las features.

La base de Tenancy no demuestra por sí sola el aislamiento de todos los datos de negocio. No declares un flujo tenant-safe hasta revisar su autorización, consultas, migraciones y verificaciones de aislamiento.

## Referencias

- [Modelo multitenant](https://github.com/jeffersonmejia/app-distribuidas/blob/develop/docs/multitenancy.md)
- [Autenticación](https://github.com/jeffersonmejia/app-distribuidas/blob/develop/docs/autenticacion.md)
- [Política ORM Code First](https://github.com/jeffersonmejia/app-distribuidas/blob/develop/docs/orm-code-first.md)
- Línea base de seguridad: [OWASP Top 10:2025](https://top10.owasp.org/2025/)
