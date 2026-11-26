# SiColMed - Entorno de desarrollo y ejecución

Sistema de manejo de certificaciones y recertificaciones de médicos en Panamá (Desarrollo de Software III).

Este repositorio (`SiColMed-Infrastructure`) contiene lo necesario para levantar **todo el sistema con pocos comandos**: base de datos, API y web. Esta guía cubre desde clonar los repos hasta tener el sistema con datos de prueba y login funcionando, pensada para alguien que ejecuta el proyecto por primera vez en un equipo nuevo.

## 1. Repositorios

| Repositorio | Contenido |
|---|---|
| `SiColMed-BackEnd` | API en Python 3.12 + FastAPI, con su Dockerfile |
| `SiColMed-FrontEnd` | Web en PHP, HTML, CSS y JavaScript, con su Dockerfile |
| `SiColMed-Infrastructure` | `docker-compose.yml`, `.env.example` y esta documentación |

## 2. Herramientas

| Subgrupo | Lenguajes | Herramientas | Detalles |
|---|---|---|---|
| Backend | Python 3.12 | FastAPI, Visual Studio Code | Uso de Dockerfile. Patrón Router/Schema/Service/Repository |
| Frontend | PHP, CSS, JavaScript, HTML | Figma, Visual Studio Code | Sesiones, formularios y consumo de la API |
| Login | Python 3.12, CSS, HTML, JavaScript | Visual Studio Code | Autenticación con JWT |
| Pruebas | - | Visual Studio Code | `pytest` para la API y Swagger para pruebas manuales |
| Base de datos | SQL | PostgreSQL, draw.io / PlantUML | Diagramas en la carpeta `docs/` |

## 3. Requisitos previos

- **Docker Desktop** con el motor WSL 2 activado (Settings → General → *Use the WSL 2 based engine*), y con memoria suficiente asignada (4 GB o más recomendado).
- **GitHub Desktop** (o `git`) e inicio de sesión con la cuenta que tenga acceso a los tres repositorios.
- **Visual Studio Code** (recomendado: extensiones Python, PHP Intelephense y Docker). No es obligatorio para solo ejecutar el sistema.

No se necesita instalar Python, PHP, PostgreSQL ni XAMPP: todo corre dentro de Docker.

## 4. Instalación

### 4.1 Clonar los tres repositorios

Crea una carpeta (por ejemplo `SiColMed`) y clona dentro los tres repos. Las carpetas deben quedar **como hermanas y con estos nombres exactos**, porque el compose las referencia por ruta:

```text
SiColMed/
├── SiColMed-BackEnd/
├── SiColMed-FrontEnd/
└── SiColMed-Infrastructure/
```

Las tres deben estar en la rama `develop` (o la rama que el equipo indique como la que se va a evaluar), y **al mismo punto de commits entre sí**: una versión desincronizada del Backend contra el Frontend es la causa más común de fallos al ejecutar.

### 4.2 Crear el archivo `.env`

Dentro de `SiColMed-Infrastructure`:

```bash
cp .env.example .env          # Linux, Mac o WSL
copy .env.example .env        # CMD de Windows
```

El `.env` es **personal y nunca se sube a GitHub**.

Revisa estas dos variables antes de levantar el sistema, porque son la causa de la mayoría de los fallos reportados por el equipo:

| Variable | Por qué importa | Qué hacer |
|---|---|---|
| `ENVIRONMENT` | Si no está definida, los datos de prueba (catálogos, usuarios, cuentas de ejemplo) **no se cargan** y el login no tiene con quién probarse. | Dejarla en `development` (ya viene así en `.env.example`; solo confirma que la línea exista y no esté vacía o comentada). |
| `JWT_SECRET_KEY` | Si queda vacía, la API arranca igual, pero el login y cualquier ruta que valide el token **fallan silenciosamente**. | Poner cualquier cadena larga al azar. En PowerShell: `[guid]::NewGuid().ToString() + [guid]::NewGuid().ToString()`. En Linux/Mac/WSL: `openssl rand -hex 32`. |

Los demás valores del `.env.example` (`POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, `CORS_ORIGINS`, `DEMO_*`) sirven para desarrollo local sin cambios.

### 4.3 Levantar el sistema

```bash
docker compose up --build
```

La primera vez tarda porque descarga e instala las imágenes. Deja la terminal abierta o agrega `-d` para dejarlo en segundo plano:

```bash
docker compose up --build -d
```

Confirma que los tres servicios estén arriba:

```bash
docker compose ps
```

Debe mostrar `db`, `api` y `web` como `Up` (o `healthy` en el caso de `db`). Si alguno no aparece o se reinicia en bucle, revisa sus logs antes de continuar (sección 12).

## 5. Inicialización de la base de datos (paso obligatorio)

Una base de datos recién creada está **vacía**: sin tablas, sin catálogos y sin usuarios. Sin este paso, el login falla y las pantallas de catálogos (provincias, especialidades, etc.) aparecen vacías. Ejecuta, en orden, desde `SiColMed-Infrastructure`:

```bash
# 1. Crea las tablas y funciones de la base de datos
docker compose exec api alembic upgrade head

# 2. Carga los catálogos permanentes (roles, división política, especialidades)
docker compose exec api python -m app.scripts.seed_catalogos

# 3. Carga los usuarios y datos de prueba (requiere ENVIRONMENT=development|qa|test)
docker compose exec -e ENVIRONMENT=development api python -m app.scripts.seed_qa
```

Los tres comandos son seguros de repetir: no duplican datos ni borran nada si ya se habían ejecutado antes.

Verificación rápida de que todo quedó aplicado:

```bash
docker compose exec api alembic current    # debe coincidir con "alembic heads" (sin "(head)" faltante)
docker compose exec api alembic check      # esperado: "No new upgrade operations detected"
```

### Credenciales de prueba (solo entornos de desarrollo/QA)

| Rol | Correo | Contraseña |
|---|---|---|
| Admin CMP | `admin@colmed.dev` | `Admin123!` |
| Médico | `medico1@colmed.dev` a `medico4@colmed.dev` | `Medico123!` |


## 6. Verificación de que el sistema funciona

| Comprobación | Cómo | Resultado esperado |
|---|---|---|
| Salud de la API | Abrir `http://localhost:8000/health` | `{"status":"ok"}` |
| Salud de la base de datos | Abrir `http://localhost:8000/health/db` | `{"database":"ok", ...}` |
| Swagger | Abrir `http://localhost:8000/docs` | Lista de endpoints, sin errores al cargar |
| Login desde la web | Entrar a `http://localhost:3000`, iniciar sesión con `admin@colmed.dev` / `Admin123!` | Redirige al panel de administrador |
| Pruebas automatizadas (opcional) | `docker compose exec api python -m pytest -q app/tests` | La mayoría de las pruebas pasan; puede haber algún fallo o skip documentado, no indica que el sistema no funcione |

Si los dos primeros responden `ok` pero el login falla, el problema casi siempre es `JWT_SECRET_KEY` vacía o el paso 2 (`seed_qa`) no ejecutado.

## 7. Servicios y direcciones

| Servicio | Dirección | Qué es |
|---|---|---|
| Web (PHP) | http://localhost:3000 | Interfaz de usuario |
| API (FastAPI) | http://localhost:8000 | Backend |
| Swagger | http://localhost:8000/docs | Documentación y pruebas manuales de la API |
| Salud de la API | http://localhost:8000/health | Debe responder `{"status":"ok"}` |
| Salud de la BD | http://localhost:8000/health/db | Debe responder `{"database":"ok"}` |
| PostgreSQL | `localhost:5432` | Base de datos |

## 8. Comandos de uso diario

```bash
docker compose up --build     # levantar (reconstruye si hubo cambios)
docker compose up             # levantar sin reconstruir
docker compose start          # reanudar contenedores detenidos (sin recrearlos)
docker compose down           # detener (conserva los datos)
docker compose down -v        # detener y BORRAR la base de datos y los archivos subidos (ver aviso abajo)
docker compose restart api    # reiniciar solo la API tras cambiar código
docker compose logs api       # ver los mensajes de un servicio
docker compose logs db        # ver los mensajes de la base de datos
docker compose ps             # ver el estado de los servicios
```

**Aviso sobre `docker compose down -v`:** borra los volúmenes `pgdata` (toda la base de datos) y `uploads` (fotos y certificados PDF subidos). Úsalo solo si realmente quieres empezar de cero; después hay que repetir la sección 5 completa.

Para entrar a la consola de PostgreSQL:

```bash
docker compose exec db psql -U sicolmed -d sicolmed
```

Comandos útiles dentro de `psql`: `\l` (bases de datos), `\dt` (tablas), `\q` (salir).

## 9. Base de datos

- Cada persona tiene **su propia base de datos local**, dentro de un volumen de Docker (`pgdata`). No se comparte ni se sube a GitHub.
- Lo que sí se comparte es la **estructura** (migraciones) y los **datos de prueba** (scripts de seed), nunca datos reales de médicos.
- Para conectar una herramienta gráfica (DBeaver, pgAdmin): host `localhost`, puerto `5432`, y la base, el usuario y la contraseña de tu `.env`.
- Las variables `POSTGRES_*` solo se aplican **la primera vez** que se crea el volumen. Si las cambias después, hay que ejecutar `docker compose down -v` (borra todo) y volver a levantar.

## 10. Arquitectura

```text
Navegador → Web PHP (:3000) → API FastAPI (:8000) → PostgreSQL (:5432)
```

Reparto de responsabilidades:

| Capa | Responsabilidad |
|---|---|
| **PHP (frontend)** | Presentación, sesiones (el token JWT se guarda en la sesión del servidor), validación de formularios para dar mensajes claros, páginas según el rol |
| **FastAPI (backend)** | Toda la lógica de negocio, la validación real, la autenticación y los permisos. La API valida siempre, aunque el frontend ya lo haya hecho |
| **PostgreSQL** | Almacenamiento de los datos, mediante funciones SQL llamadas desde los repositories |

Dentro de la red de Docker, PHP llama a la API con `http://api:8000`. Desde el navegador, la API se ve en `http://localhost:8000`.

## 11. Estructura del backend

```text
app/
├── main.py            # Punto de entrada de FastAPI
├── config.py          # Configuración desde variables de entorno
├── database.py        # Conexión y sesión de SQLAlchemy
├── models/            # Tablas de la base de datos (SQLAlchemy)
├── schemas/           # Esquemas Pydantic: forma de los datos de entrada y salida
├── routers/           # Rutas HTTP de cada endpoint
├── services/          # Lógica de negocio y validaciones
├── repositories/      # Llamadas a las funciones SQL
├── funciones/         # Funciones PL/pgSQL versionadas
└── scripts/           # seed_catalogos.py, seed_qa.py, seed.py
```

## 12. Problemas comunes

| Síntoma | Causa y solución |
|---|---|
| El login falla aunque `/health` y `/health/db` respondan `ok` | `JWT_SECRET_KEY` vacía en `.env`, o no se ejecutó `seed_qa` (sección 5). Revisa ambos. |
| Las pantallas de catálogos (provincias, especialidades) salen vacías | No se ejecutó `seed_catalogos` (sección 5, paso 2). |
| `seed_qa` se niega a correr o no crea usuarios | Falta `ENVIRONMENT=development` en el `.env`, o se ejecutó sin el `-e ENVIRONMENT=development` del comando de la sección 5. |
| `relation "..." does not exist` o `function ... does not exist` | No se ejecutó `alembic upgrade head`, o la base quedó a medio migrar. Corre `docker compose exec api alembic current` para ver en qué migración está. |
| `empty compose file` | El `docker-compose.yml` está vacío o sin guardar. Vuelve a clonar o pegar el contenido y guarda. |
| `no configuration file provided` | Se está ejecutando el comando fuera de `SiColMed-Infrastructure`. Verifica la carpeta actual. |
| `invalid tag ... must be lowercase` | Los nombres de imagen de Docker van en minúsculas. |
| `port is already allocated` | Otro programa usa ese puerto (3000, 8000 o 5432). Ciérralo o cambia el mapeo en el compose (por ejemplo `"5433:5432"`). |
| `password authentication failed` | La base se creó con otra contraseña en un intento anterior. Ejecuta `docker compose down -v` (borra los datos) y vuelve a levantar desde cero, incluyendo la sección 5. |
| `Field required` / `database_url` | La API no recibió la variable. Revisa que el `.env` exista junto al `docker-compose.yml`, en `SiColMed-Infrastructure`. |
| `ImportError` o `Attribute "app" not found` | Un archivo de Python está vacío o incompleto en el repositorio clonado. Vuelve a clonar el Backend. |
| Un servicio se reinicia en bucle (`docker compose ps` lo muestra como `Restarting`) | Revisa `docker compose logs <servicio>` para ver el error real antes de intentar nada más. |
| La web no muestra datos de la API | Revisa `docker compose logs api` y que `/health/db` responda `ok`. |
| Todo estaba funcionando y dejó de hacerlo tras un cambio de rama o `pull` | Confirma que los tres repositorios estén en el mismo punto (misma rama, sin commits pendientes de traer), y vuelve a correr `alembic upgrade head` por si hay migraciones nuevas. |

## 13. Seguridad

- **Nunca subir el archivo `.env`**, contraseñas, claves ni datos reales de médicos. El `.env.example` solo lleva valores de ejemplo.
- Las credenciales de la sección 5 son exclusivamente para entornos de desarrollo y QA.
- Usar solo datos de prueba ficticios.

## 14. Flujo de trabajo con Git

Ramas:

- `main`: versión estable, la que se entrega.
- `develop`: integración del trabajo diario.
- `feature/nombre-corto`: una rama por funcionalidad.

Commits con prefijos `feat:`, `fix:`, `test:` o `docs:`. Pull requests hacia `develop`, con al menos una aprobación antes de fusionar. `main` se actualiza desde `develop` también por pull request.
