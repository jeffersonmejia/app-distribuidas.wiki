# Entorno local

## Requisitos

- Git y GitHub CLI para colaborar y administrar el tablero.
- Node.js 22 para las herramientas compartidas de commitlint; la versión compatible del frontend se declara en su configuración de proyecto.
- Java 21 y Maven para el backend.
- Docker Compose para PostgreSQL y SonarQube.

## Variables de entorno

`docker/.env.example` contiene nombres y valores ilustrativos para:

- `ERP_POSTGRES_DB`, `ERP_POSTGRES_USER`, `ERP_POSTGRES_PASSWORD`.
- `SONAR_POSTGRES_DB`, `SONAR_POSTGRES_USER`, `SONAR_POSTGRES_PASSWORD`.

Crea un `.env` local a partir del ejemplo y reemplaza las claves de ejemplo. No guardes el `.env` real en Git ni compartas secretos en logs o documentación.

## PostgreSQL del ERP

Desde la raíz del repositorio, en PowerShell:

```powershell
Copy-Item docker/.env.example docker/.env
docker compose --env-file docker/.env -f docker/compose.yml up -d
docker compose --env-file docker/.env -f docker/compose.yml ps
```

El servicio usa PostgreSQL 16, publica el puerto solo en `127.0.0.1:5432`, conserva datos en volumen y define healthcheck y límites de recursos.

## SonarQube local

```powershell
docker compose --env-file docker/.env -f docker/compose.sonarqube.yml up -d
docker compose --env-file docker/.env -f docker/compose.sonarqube.yml ps
```

La interfaz se publica en `http://localhost:9000`. SonarQube tiene una base PostgreSQL separada y redes aisladas. La configuración Compose define límites de CPU y memoria; Docker los aplica según la plataforma/modo de Compose. SonarQube requiere parámetros del host adecuados para Elasticsearch; revisar los requisitos de la versión de imagen antes de ejecutarlo.

## Frontend

Desde `frontend`:

```powershell
npm install
npm run dev
```

## Backend

El backend usa Java 21 y Maven. La documentación Swagger se activa en el perfil `dev`; pasos y rutas están en [API y Swagger](API-y-Swagger). El código de arranque y los endpoints deben existir para que la aplicación pueda ejecutarse y Swagger muestre operaciones.
