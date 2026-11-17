# 6. API

Springdoc/OpenAPI está apagado por defecto. Para explorarlo localmente, levanta el backend con el perfil `dev`; las direcciones son:

- Swagger UI: <http://localhost:8080/swagger-ui.html>
- OpenAPI JSON: <http://localhost:8080/v3/api-docs>

## Rutas REST disponibles en el código

| Área | Base de rutas |
| --- | --- |
| CRM | `/api/v1/crm/customers` |
| Projects | `/api/v1/projects` y `/api/v1/projects/{projectId}/tasks` |
| Marketing | `/api/v1/marketing/campaigns`, `/api/v1/marketing/templates` y `/api/v1/marketing/contacts/{customerId}` |

Inventory, POS y Accounting incluyen servicios/contratos internos; no todos exponen rutas HTTP propias en esta etapa. Consulta Swagger con el backend ejecutándose para ver operaciones, parámetros y esquemas reales.

Las solicitudes tenant-scoped requieren autorización backend. El selector `X-Tenant-ID` no sustituye la autenticación, la membresía activa ni los permisos.
