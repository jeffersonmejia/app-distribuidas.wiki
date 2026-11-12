# Flujo de trabajo y calidad

## Ramas

El trabajo colaborativo contempla `main` y `develop`; el workflow de commitlint se ejecuta en Pull Requests dirigidos a ambas ramas. Las ramas personales iniciales son Jefferson, Bruce, Sahid, Dayanara, Jennifer y Esteban. Las reglas de protección deben configurarse en GitHub Rulesets; el repositorio no las cambia automáticamente.

## Conventional Commits

Formato: `tipo(scope): descripción`; el scope es opcional. La configuración efectiva (`commitlint.config.cjs`) solo permite:

- `feat`
- `fix`
- `refactor`

Ejemplos: `feat(crm): agrega clientes`, `fix: corrige cálculo`.

El prompt inicial enumera también `test` y `chore`, pero la configuración y los criterios de aceptación registrados en el repositorio restringen los tipos a `feat`, `fix` y `refactor`. La configuración vigente es la fuente operativa hasta que se cambie explícitamente.

## Validación CI

`.github/workflows/commitlint.yml` corre en PR a `develop` y `main`, obtiene el historial completo y valida el rango base/head con commitlint. El workflow declara permiso de solo lectura para contenidos y no instala hooks locales obligatorios.

## Pruebas y calidad

La estrategia de pruebas unitarias, integración y contrato está registrada como trabajo del proyecto. No se deben inferir cobertura, análisis Java/TypeScript ni Quality Gates activos: las tareas actuales los mantienen pendientes. SonarQube local provee infraestructura, no una configuración de análisis terminada.
