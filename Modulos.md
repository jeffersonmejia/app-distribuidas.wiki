# 3. Módulos

La tabla distingue código existente de flujos frontend completos. La implementación evoluciona por PR; el Project es la fuente del estado de tareas.

| Feature | Implementación disponible | Límite actual |
| --- | --- | --- |
| Identity y Tenancy | Módulos y contratos para identidad, membresías y contexto tenant. | La autorización ejecutable y el aislamiento deben confirmarse en cada flujo; no se asumen completos por existir estos módulos. |
| CRM | Gestión de clientes y controlador REST. | La experiencia de clientes en frontend sigue pendiente. |
| Inventory | Servicio de movimientos, disponibilidad y persistencia. | No se identifica aquí una API REST de inventario. |
| POS | Servicio de ventas y persistencia; consume contratos de Inventory y Accounting. | La pantalla de ventas sigue pendiente. |
| Accounting | Registro contable de ventas y persistencia. | No se identifica aquí un controlador REST público de contabilidad. |
| Projects | API REST de proyectos y tareas con persistencia propia. | Su pantalla frontend sigue pendiente. |
| Marketing | API de campañas, plantillas, consentimiento y envío manual. | Su pantalla frontend sigue pendiente. |
| Frontend base | Tema, router, navegación, layout y páginas placeholder. | Las vistas de dominio y su integración con APIs siguen pendientes. |

Los controladores REST presentes se resumen en [API](API). Los contratos y responsabilidades por módulo están en [arquitectura](https://github.com/jeffersonmejia/app-distribuidas/blob/develop/docs/arquitectura.md).
