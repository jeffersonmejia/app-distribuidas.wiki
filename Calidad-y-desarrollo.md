# 7. Calidad y desarrollo

## Verificaciones

El workflow `.github/workflows/quality-gate.yml` configura pruebas/build, cobertura diferencial mínima del 80% para líneas nuevas o modificadas y análisis CodeQL para los lenguajes del repositorio. CodeQL debe quedar sin alertas nuevas High/Critical de seguridad ni Error general; los hallazgos de seguridad también requieren revisión manual.

El workflow prepara estos checks, pero su presencia no demuestra que el ruleset de `develop` esté bloqueando merges. Confirma el ruleset y un análisis exitoso antes de afirmar que el gate está activo. SonarQube Community local es opcional y no es un gate.

## Flujo de contribución

- Las ramas personales permitidas se integran a `develop` mediante Pull Request.
- Los cambios de `develop` se promueven a `main` mediante Pull Request con revisión.
- Los commits siguen Conventional Commits según `commitlint.config.cjs`.
- Pruebas de rendimiento k6 se ejecutan con datos representativos y umbrales aprobados; no se apuntan a producción.

Consulta [quality.md](https://github.com/jeffersonmejia/app-distribuidas/blob/develop/docs/quality.md) y [testing.md](https://github.com/jeffersonmejia/app-distribuidas/blob/develop/docs/testing.md) para la política completa.
