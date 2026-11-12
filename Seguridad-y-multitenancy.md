# Seguridad y multitenancy

## Decisión de almacenamiento

Se acordó PostgreSQL compartido con `tenant_id`. La aplicación debe derivar el tenant desde un contexto autenticado y autorizado en el backend. No debe confiar en un identificador de tenant enviado por el cliente como prueba de acceso.

## Pendiente de diseño e implementación

- Modelo de tenants, usuarios, membresías y roles.
- Autenticación y autorización de cada operación.
- Propagación y validación del contexto tenant en HTTP, aplicación y persistencia.
- Estrategia de Row-Level Security (RLS), roles de base de datos y ciclo de vida de transacciones.
- Restricciones que incluyan tenant en claves únicas y relaciones cuando aplique.
- Pruebas que intenten acceso cruzado entre tenants.

RLS aparece explícitamente como pendiente en los requisitos iniciales. La configuración actual de PostgreSQL no activa ni define RLS; no debe considerarse que `tenant_id` por sí solo proporciona aislamiento.

## Criterios técnicos

- Aplicar autorización en el backend y validar el acceso por tenant en cada lectura y escritura.
- Usar consultas parametrizadas, validación de entrada y errores que no filtren datos internos.
- Si se implementan transacciones, definir límites explícitos y conservar atomicidad, consistencia, aislamiento y durabilidad.
- No incluir secretos reales en Git. Usar variables locales o un gestor de secretos apropiado para cada entorno.
- Tratar el baseline OWASP Top 10:2025 del repositorio como mínimo, no como garantía completa.
