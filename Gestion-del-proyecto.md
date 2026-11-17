# 8. Gestión del proyecto

El [GitHub Project ERP + CRM Multitenant](https://github.com/users/jeffersonmejia/projects/5) registra tareas, responsables, estado, dependencias y fechas. Cada tarea tiene un ID estable y un instructivo en `docs/tasks/`.

La sincronización manual se administra con el CLI de `.github/projects/sync/`. Su uso, los campos y la resolución de conflictos están documentados en el [README de Projects](https://github.com/jeffersonmejia/app-distribuidas/blob/develop/.github/projects/README.md).

`Status`, `Estado` y el estado abierto/cerrado del Issue son propiedades independientes. Al revisar una tarea, contrasta sus dependencias con el tablero y evita inferir que un PR cerrado demuestra por sí solo que todos los criterios de aceptación están cumplidos.
