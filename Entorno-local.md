# 5. Entorno local

## Requisitos

Docker Compose, Java 21 con Maven y Node.js/npm.

## Base de datos

Desde la raíz del repositorio, crea `docker/.env` a partir de `docker/.env.example`, completa valores locales y levanta PostgreSQL:

```powershell
Copy-Item docker/.env.example docker/.env
docker compose --env-file docker/.env -f docker/compose.yml up -d
```

PostgreSQL se publica solo en `127.0.0.1:5432` y conserva los datos en un volumen. Las cuentas de runtime y migración son distintas; no guardes credenciales reales en Git.

## Aplicación

Desde `backend/`, inicia el backend con el perfil local `dev`:

```powershell
mvn spring-boot:run "-Dspring-boot.run.profiles=dev"
```

Desde `frontend/`, instala dependencias e inicia Vite:

```powershell
npm ci
npm run dev
```

Swagger UI solo se habilita con el perfil `dev`. No uses ese perfil en producción.

## SonarQube local

SonarQube Community es opcional y no participa en el gate de PR. Su compose está en `docker/compose.sonarqube.yml`; consulta las instrucciones de [infraestructura](https://github.com/jeffersonmejia/app-distribuidas/tree/develop/infra) antes de iniciarlo.
