# Proyecto: Dashboard Administrativo - Cuentas por Pagar

**Documentación, acceso y rastreabilidad**

[![Node.js](https://img.shields.io/badge/Backend-Node.js-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![React](https://img.shields.io/badge/Frontend-React-61DAFB?logo=react&logoColor=0A192F)](https://react.dev/)
[![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL%2015-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Docker](https://img.shields.io/badge/Infrastructure-Docker-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)

</div>

## Introducción

**Dashboard administrativo V2** diseñado como una segunda versión del producto que responde a las necesidades de documentación, acceso y rastreabilidad que se presentan en el equipo de Cuentas por Pagar del departamento de Finanzas.

El proyecto permite centralizar tareas, documentos, recordatorios y permisos dentro de una experiencia administrativa clara y organizada.

## Tecnologías

| Capa | Tecnologías |
| :--- | :--- |
| **Backend** | Node.js, Docker, PostgreSQL, Prisma ORM, Mailpit y Multer |
| **Frontend** | React y Tailwind CSS |

## Arquitectura

El proyecto implementa una arquitectura **Single Page Application (SPA)**. La aplicación carga inicialmente `index.html` y, a partir de ese punto, los elementos de la interfaz se actualizan dinámicamente sin necesidad de reiniciar ni recargar la página principal.

## Esquema de datos

El esquema para este proyecto en específico se encuentra organizado en dos grandes grupos: seguridad y acceso, y operaciones de Cuentas por Pagar.

```text
db_cuentas_por_pagar (PostgreSQL 15)
|
|-- ACCESO Y SEGURIDAD (RBAC)
|   |-- Rol (id_rol, nombre_rol)
|       |-- PermisoRol (id_rol, id_permiso)
|       |   |-- Permiso (id_permiso, codigo_permiso)
|       |
|       |-- Usuario (id_usuario, nombre, email, password, activo, id_rol)
|           |
|           |-- Relaciones de Usuario
|               |-- RotacionSemanal (id_rotacion, id_usuario, id_modulo, fecha_inicio, fecha_fin)
|               |-- Tarea [Creador] (id_tarea, id_creador)
|               |-- Tarea [Asignado] (id_tarea, id_asignado)
|               |-- Documento [Subido por] (id_documento, id_usuario)
|               |-- RecordatorioEvento [Creador] (id_evento, id_creador)
|               |-- LogAuditoria (id_log, id_usuario, accion, entidad, fecha)
|
|-- OPERACIONES Y MODULOS DE AP
    |-- Modulo (id_modulo, nombre_modulo, descripcion, orden_visual)
    |   |-- Prioridad
    |   |-- Proveedores
    |   |-- Franquicias
    |   |-- Corporativo
    |   `-- Facturas Generales
    |
    |-- RotacionSemanal (id_modulo, id_usuario, semana_anio, anio)
    |-- Documento (id_documento, id_modulo, id_tarea, nombre_original, ruta_archivo)
    `-- Tarea (id_tarea, id_modulo, titulo, estado, prioridad, fecha_limite)
        |
        |-- Documento (id_tarea, ...)
        `-- RecordatorioEvento (id_evento, id_tarea, titulo, fecha_evento, alerta_enviada)
```

## Requisitos previos

Antes de instalar, compruebe que tenga:

| Herramienta | Versión | Para qué se usa |
| :--- | :--- | :--- |
| **Git** | Cualquiera reciente | Descargar el repositorio |
| **Docker Desktop** | Con Docker Compose v2 | Base de datos PostgreSQL y API |
| **Node.js** | 22 | Servidor de desarrollo del frontend |
| **Google Chrome** | Reciente | Solo para las pruebas E2E |

> Docker Desktop debe estar **abierto y en ejecución** (ícono con el estado "Engine running") antes de usar los comandos de `docker compose`.

## Instalación

**1. Descargue el repositorio**

```bash
git clone https://github.com/LuzM-08/dashadmin-tip.git
cd dashadmin-tip
```

**2. Cree el archivo de variables del backend (opcional con Docker)**

El contenedor de la API toma su configuración (base de datos, `JWT_SECRET`, correo y puertos) del `docker-compose.yml`, así que para ejecutar con Docker este archivo no es necesario. Créelo solo si va a ejecutar Prisma o el backend **fuera de Docker**:

```bash
# Windows (PowerShell o CMD)
copy backend\.env.example backend\.env

# macOS / Linux
cp backend/.env.example backend/.env
```

Los valores de ejemplo coinciden con los del `docker-compose.yml` de desarrollo, con `localhost` como host de la base y del correo.

> Dentro de Docker, la API alcanza la base de datos con el nombre del servicio (`postgres`); desde su equipo, en `localhost:5432`.

**3. Cree el archivo de variables del frontend**

```bash
# Windows
copy frontend\.env.example frontend\.env

# macOS / Linux
cp frontend/.env.example frontend/.env
```

**4. Instale las dependencias del frontend**

```bash
cd frontend
npm install
cd ..
```

## Ejecución en desarrollo

**1. Levante la base de datos y la API (Docker)**

Desde la raíz del repositorio:

```bash
docker compose up -d
```

Esto inicia PostgreSQL (puerto 5432), la API (`http://localhost:4000`) y Mailpit, que recibe los correos de desarrollo y cuya bandeja web está en `http://localhost:8025`. La primera vez se construye la imagen de la API y puede tardar unos minutos. Para comprobar que todo está arriba:

```bash
docker compose ps
```

**2. Prepare la base de datos (solo la primera vez)**

```bash
docker compose exec app-node npm run db:deploy
docker compose exec app-node npm run db:seed
```

El primer comando crea las tablas y el segundo carga roles, permisos, los cinco módulos y los datos de demostración.

**3. Levante el frontend**

```bash
cd frontend
npm run dev
```

Abra `http://localhost:5173` en el navegador. Ese puerto es fijo: si está ocupado, Vite falla en lugar de usar otro.

**4. Inicie sesión**

El seed de demostración crea estas cuentas, todas con la contraseña `ApDemo2026!`:

| Rol | Correo | Acceso |
| :--- | :--- | :--- |
| Jefatura | `jefatura.ap@empresa.local` | Completo, incluida la administración de usuarios |
| Analista | `diego.fuentes@empresa.local` | Tareas, documentos y recordatorios |
| Analista | `valentina.soto@empresa.local` | Tareas, documentos y recordatorios |
| Visor | `rodrigo.paredes@empresa.local` | Solo lectura |

> Estas cuentas y su contraseña son **solo para desarrollo**. El seed de demostración se niega a correr con `NODE_ENV=production`.

## Conectarse a la base de datos con un cliente

PostgreSQL publica el puerto 5432 en su equipo, así que puede abrir la base con DBeaver, pgAdmin o `psql`:

| Campo | Valor |
| :--- | :--- |
| Host | `localhost` |
| Puerto | `5432` |
| Base de datos | `cuentas_por_pagar_db` |
| Usuario | `admin_ap` |
| Contraseña | `ap_password2026` |

> Son credenciales de **desarrollo**, definidas en el `docker-compose.yml`. No las reutilice en producción. Si ya tiene un PostgreSQL instalado en su equipo, el puerto 5432 estará ocupado: cambie la línea `"5432:5432"` del compose por `"5433:5432"` y conéctese al 5433.

## Comandos útiles

| Acción | Comando |
| :--- | :--- |
| Ver el estado de los servicios | `docker compose ps` |
| Ver los registros de la API | `docker compose logs -f app-node` |
| Reiniciar la API tras cambiar código | `docker compose restart app-node` |
| Detener todo conservando los datos | `docker compose down` |
| Detener todo y **borrar la base de datos** | `docker compose down -v` |
| Reconstruir tras cambiar dependencias | `docker compose down` y luego `docker compose up -d --build -V` |
| Recargar permisos nuevos | `docker compose exec app-node npm run db:seed` |

> `docker compose down -v` elimina el volumen `pgdata`. Después de usarlo hay que repetir `db:deploy` y `db:seed`.

## Pruebas automatizadas (E2E)

El repositorio incluye una suite con **Selenium y Mocha** (84 casos) en la carpeta `e2e/`. Verifica el login, los permisos por rol y los flujos de tareas, módulos, documentos, eventos y usuarios.

**Preparación.** Los inicios de sesión de la suite superan el límite normal de 10 intentos por IP cada 15 minutos. El `docker-compose.yml` de desarrollo ya define `RATE_LIMIT_AUTH=1000` en el servicio `app-node`, por lo que no hay que configurar nada. Si aparece el error `429`, recree el contenedor con `docker compose up -d`.

> No use `RATE_LIMIT_AUTH` en producción: esa protección frena los intentos de adivinar contraseñas.

**Ejecución.** Con la API en el puerto 4000 y el frontend en el 5173:

```bash
cd e2e
npm install
copy .env.example .env      # en macOS/Linux: cp .env.example .env
npm run test:humo           # prueba rápida (18 casos)
npm test                    # suite completa (84 casos)
```

| Comando | Qué hace |
| :--- | :--- |
| `npm run test:humo` | Solo los 18 casos marcados como humo |
| `npm test` | Los 84 casos, con Chrome sin ventana |
| `npm run test:visible` | Todos los casos con el navegador visible, para depurar |
| `npm run test:informe` | Todos los casos y un informe HTML en `e2e/informes/informe-e2e` |

Si un caso falla, se guarda una captura de pantalla en `e2e/capturas/`. Las pruebas crean datos con el prefijo `E2E`, que borran o desactivan al terminar; las cuentas de demostración no se modifican.

## Despliegue en producción

La producción usa `docker-compose.prod.yml` con cuatro servicios: PostgreSQL, la API, el frontend (nginx) y Caddy, que entrega HTTPS en los puertos 80 y 443.

1. Copie `.env.prod.example` a `.env.prod` y complete los valores. El backend se niega a arrancar con un `JWT_SECRET` de menos de 32 caracteres o con `CORS_ORIGIN` igual a `*`.
2. Elija el modo de HTTPS con `TLS_MODO`: `letsencrypt` (con nombre DNS real), `interno` (por IP, con advertencia del navegador) o `archivos` (certificados propios).
3. Levante los servicios y cargue los datos base:

```powershell
function dc { docker compose -f docker-compose.prod.yml --env-file .env.prod @args }
dc up -d --build
dc exec -e ADMIN_EMAIL=correo@tuempresa.cl -e "ADMIN_NAME=Nombre Apellido" -e "ADMIN_PASSWORD=una-clave-larga-y-unica" app-node node prisma/seed.prod.js
```

Esto crea la primera jefatura. La contraseña debe tener al menos 12 caracteres, con letras y números.

> **Nunca suba `.env.prod` al repositorio.** 

## Estructura del repositorio

```text
├── backend/        API REST (Node, Express, Prisma): prisma/, src/
├── frontend/       SPA (React, Vite, Tailwind): src/, nginx/
├── caddy/          Configuración de HTTPS en producción
├── certs/          Certificados propios, si se usan
├── docs/           Documentación, informe final y elementos relacionados al proyecto
├── e2e/            Pruebas automatizadas con Selenium y Mocha
└── docker-compose.prod.yml
```

## Problemas frecuentes

| Síntoma | Causa probable | Qué hacer |
| :--- | :--- | :--- |
| `failed to connect to the docker API` | Docker Desktop no está en ejecución | Abrirlo y esperar a "Engine running" |
| `no configuration file provided` | Comando ejecutado fuera de la raíz | Ir a la carpeta con el `docker-compose.yml` |
| Login con "Credenciales inválidas" en las cuentas demo | El seed no se ejecutó | `docker compose exec app-node npm run db:seed` |
| `GET /api/...` devuelve 404 tras cambiar código | La API no recargó | `docker compose restart app-node` |
| `Cannot find module ...` | Volumen de `node_modules` desactualizado | `docker compose down` y `docker compose up -d --build -V` |
| Prisma `P1001` (no alcanza `postgres:5432`) | El `.env` se usa fuera de Docker | Usar `localhost` como host en ese `.env` |
| `port is already allocated` (5432, 4000 u 8025) | Otro programa usa ese puerto | Cerrarlo, o cambiar el puerto del lado izquierdo en el `docker-compose.yml` |
| Las cuentas demo y los datos desaparecieron | Se borró el volumen con `docker compose down -v` | Repetir `db:deploy` y `db:seed` |
| Error `429 Demasiados intentos` al correr las pruebas | El contenedor conserva el contador de intentos | Recrearlo con `docker compose up -d` |
| `curl -H` falla en PowerShell | `curl` es un alias de `Invoke-WebRequest` | Usar `Invoke-RestMethod` o `curl.exe` |