# Gestión del proyecto

La administración del trabajo se define en `.github/project-management/project.yml` y `tasks.yml`. `sync-project.ps1` sincroniza Issues y GitHub Projects V2; por defecto simula y solo escribe en GitHub con `-Apply`.

## Proyecto

El script crea o reutiliza el proyecto **ERP + CRM Multitenant**, lo vincula al repositorio y configura campos de estado, prioridad, área, identificador de tarea y fechas. Las vistas previstas son Kanban agrupado por estado y tabla.

## Tareas

Cada tarea tiene un identificador estable, área, prioridad, rama, descripción, criterios de aceptación, dependencias y, cuando corresponda, Issue y fecha de finalización. Las dependencias representan relaciones `blocked by`; el script rechaza referencias inexistentes y ciclos. No inventa fechas objetivo ni borra Issues ajenos.

El archivo de tareas registra trabajo de arquitectura y multitenancy, CRM, POS, inventario, frontend, contabilidad, proyectos, marketing, testing, calidad, CI y operaciones. El tablero de GitHub es la vista operativa; consulta sus Issues para el estado actual, porque los datos locales pueden quedar desactualizados.

## Sincronización segura

Desde PowerShell:

```powershell
gh auth status
gh repo view --json nameWithOwner,owner,viewerPermission
.\.github\project-management\sync-project.ps1
.\.github\project-management\sync-project.ps1 -Apply
```

Requiere scopes `repo` y `project`. El modo de simulación no escribe. El modo `-Apply` detecta cambios divergentes y omite conflictos; la automatización no concede accesos. No pongas tokens en archivos del repositorio.
