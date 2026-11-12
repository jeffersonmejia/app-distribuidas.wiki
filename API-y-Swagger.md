# API y Swagger

El backend declara Spring Web y `springdoc-openapi-starter-webmvc-ui` en `backend/pom.xml`. No hay todavía contratos de negocio ni endpoints documentados aquí; aparecerán cuando se implementen controladores y modelos REST.

## Perfiles

- `application.properties`: OpenAPI y Swagger UI están deshabilitados por defecto.
- `application-dev.properties`: se habilitan para desarrollo local.
- No habilites el perfil `dev` en entornos compartidos o productivos.

## Ejecución local

Cuando el backend tenga una clase de arranque y controladores implementados, desde `backend`:

```powershell
mvn spring-boot:run "-Dspring-boot.run.profiles=dev"
```

- Swagger UI: `http://localhost:8080/swagger-ui.html`
- OpenAPI JSON: `http://localhost:8080/v3/api-docs`

La guía del repositorio está en [`docs/prueba-apis.md`](https://github.com/jeffersonmejia/app-distribuidas/blob/main/docs/prueba-apis.md). Sin controladores, la interfaz no tendrá operaciones que probar.
