# Módulos y responsabilidades

## Features de negocio

Los siguientes módulos aparecen en la arquitectura inicial. La lista identifica áreas previstas; no implica que sus casos de uso ya estén implementados.

| Feature | Alcance inicial conocido |
| --- | --- |
| Identity | Identidad y acceso; diseño pendiente. |
| Tenancy | Modelo de tenants y contexto de tenant; aislamiento pendiente. |
| CRM | Gestión inicial de clientes; tareas de diseño e implementación en el tablero. |
| POS | Flujo de ventas y coordinación con inventario mediante contrato explícito. |
| Inventory | Catálogo, existencias, entradas, salidas y reservas. |
| Accounting | Cuentas, asientos y movimientos; reglas por definir. |
| Projects | Proyectos, tareas y estados. |
| Marketing | Campañas y contactos; integración con CRM mediante contratos. |

## Organización backend prevista

```text
feature/
├── domain/          # modelo, repositorios de dominio y servicios
├── application/     # DTO, puertos de entrada/salida y casos de uso
├── infrastructure/  # persistencia, adaptadores y configuración
└── presentation/    # controladores y solicitudes HTTP
```

La estructura es una guía arquitectónica, no evidencia de que existan esas capas o clases en todas las features.

## Organización frontend

La estructura prevista separa `app` (router, providers y layouts), `features`, componentes reutilizables, tema, utilidades y assets. Dentro de una feature se contemplan componentes, páginas, hooks, servicios y tipos.

## Equipo inicial

El requisito inicial contempla seis colaboradores: Jefferson, Bruce, Sahid, Dayanara, Jennifer y Esteban. La asignación actual de trabajo está en el GitHub Project y puede cambiar; consulta allí responsables y estado vigentes.
