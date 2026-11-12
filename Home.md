# ERP + CRM multitenant

Guía breve del proyecto. Aquí se diferencia lo acordado de lo que ya está implementado.

## Índice

1. [Requisitos y alcance](#1-requisitos-y-alcance)
2. [Arquitectura](#2-arquitectura)
3. [Módulos](#3-módulos)
4. [Multitenancy y seguridad](#4-multitenancy-y-seguridad)
5. [Entorno local](#5-entorno-local)
6. [API](#6-api)
7. [Flujo y calidad](#7-flujo-y-calidad)
8. [Gestión del proyecto](#8-gestión-del-proyecto)

## 1. Requisitos y alcance

El objetivo inicial fue preparar el scaffold de un ERP + CRM multitenant para seis desarrolladores. El prompt inicial posponía el código de aplicación; el repositorio ha avanzado desde esa etapa y ya contiene frontend, configuración base del backend e infraestructura local.

## 2. Arquitectura

- **Backend:** Java 21 y Spring Boot 3.5.6. Se acordó monolito modular, Feature-First y arquitectura hexagonal por feature. Spring Modulith y JPA aún no están declarados en `backend/pom.xml`.
- **Frontend:** React + TypeScript con Vite, organizado por features, componentes y tema.
- **Datos:** PostgreSQL 16 compartido; `tenant_id` está acordado. El aislamiento aún debe implementarse.
- **Infraestructura:** Docker Compose para PostgreSQL del ERP y SonarQube con base separada.

Las dependencias entre features deben pasar por contratos explícitos; un módulo no debe acceder directamente a repositorios internos de otro.

## 3. Módulos

Features previstas: **Identity**, **Tenancy**, **CRM**, **POS**, **Inventory**, **Accounting**, **Projects** y **Marketing**. La arquitectura y las tareas concretas están en el GitHub Project.

## 4. Multitenancy y seguridad

Autenticación, autorización, contexto de tenant y RLS están pendientes. El backend debe autorizar cada acceso por tenant; no debe confiar en un `tenant_id` enviado por el cliente. `tenant_id` por sí solo no aísla datos.

Aplicar validación de entradas, consultas parametrizadas, manejo seguro de errores y límites transaccionales explícitos. No versionar secretos.

## 5. Entorno local

Requisitos: Docker Compose, Node.js para frontend/tooling y Java 21 con Maven para backend.

Desde la raíz, crea `docker/.env` a partir de `docker/.env.example`, cambia los valores de ejemplo y ejecuta:

```powershell
docker compose --env-file docker/.env -f docker/compose.yml up -d
docker compose --env-file docker/.env -f docker/compose.sonarqube.yml up -d
```

PostgreSQL solo publica `127.0.0.1:5432`; SonarQube publica `127.0.0.1:9000`. Cada servicio conserva datos en volúmenes.

## 6. API

Spring Web y Springdoc están declarados. OpenAPI y Swagger UI están apagados por defecto y se habilitan con el perfil local `dev`:

```powershell
mvn spring-boot:run "-Dspring-boot.run.profiles=dev"
```

Rutas: `/swagger-ui.html` y `/v3/api-docs` en `localhost:8080`. Requiere clase de arranque y controladores implementados; no habilitar `dev` en producción.

## 7. Flujo y calidad

- Ramas de integración: `main` y `develop`; colaboradores: Jefferson, Bruce, Sahid, Dayanara, Jennifer y Esteban.
- Conventional Commits permitidos actualmente: `feat`, `fix`, `refactor`; scope opcional.
- GitHub Actions valida todos los commits de PR hacia `main` y `develop`.
- SonarQube está disponible localmente; análisis Java/TypeScript y Quality Gate siguen pendientes.
- Git no conserva directorios vacíos; crear la estructura de cada feature al iniciar su trabajo.

## 8. Gestión del proyecto

El GitHub Project **ERP + CRM Multitenant** registra tareas, responsables, estados y dependencias. La sincronización se simula por defecto; `sync-project.ps1 -Apply` escribe en GitHub. El estado actual se consulta en el tablero.
