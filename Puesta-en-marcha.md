# Puesta en marcha

El proyecto tiene un núcleo y tres clientes. El núcleo es la API FastAPI con PostgreSQL 16 y BaseX 11. Los clientes son el escritorio JavaFX, la app Android y el escenario Unity. Además hay un relevo para publicar la API, scripts de arranque y datos generados.

Cada parte vive en una rama. `develop` tiene el backend, SQL, Docker, relevo y scripts. `feature/api-desktop` tiene cambios nuevos de API pendientes de integrar. `feature/desktop` tiene el cliente JavaFX. `feature/android` tiene la app Android. `feature/unity-escenario` tiene el proyecto Unity. Hasta que todo se junte, cambia a la rama que necesites o copia los comandos de esa rama.

Los comandos se escriben desde la raíz del repositorio salvo que se indique otra carpeta.

## 1. Componentes y requisitos

| Componente | Dónde está | Qué necesita | Para qué sirve |
|---|---|---|---|
| API (backend) | `backend/` (`develop`; cambios nuevos en `feature/api-desktop`) | Docker Desktop o Docker Engine con Compose v2. También vale Python 3.12 y `uv` con PostgreSQL y BaseX propios | Da servicio HTTP/JSON, valida, importa, guarda y registra. |
| PostgreSQL 16 | `sql/` (`develop`) | Lo levanta Compose o una instancia propia | Verdad operativa, búsqueda y tipos objeto-relacionales. |
| BaseX 11 | `docker/basex/` (`develop`) | Docker o una instalación propia de BaseX 11 | Ficha documental XML con XSD y consultas Q1–Q6. |
| Relevo público | `relay/` (`develop`) | Bun (`tools/bun.exe`) para el agente local. Token de Cloudflare solo para desplegar | Publica la API por HTTPS para móviles y otros equipos. |
| Escritorio JavaFX | `desktop/` (`feature/desktop`) | JDK 21 y Maven 3.9 o superior. GStreamer en Ubuntu para el vídeo | Cliente de consulta, edición, capas e informes. |
| App Android | `android/` (`feature/android`) | JDK 17 o superior (probado con 21; Gradle 8.9 no arranca con 25), Android SDK 35 y Android 8.0 o superior | Cliente móvil de consulta y captura. |
| Unity | `unity/` (`feature/unity-escenario`) | Unity Hub y Unity 6000.3.24f1 | Escape room «La Sala de los Retratos». |
| Scripts, CI y hooks | `scripts/`, `.github/workflows/`, `.githooks/` | PowerShell 5 o superior y Git Bash en Windows | Arranque, relevo, CI y comprobaciones locales. |
| `cloudflared` | `tools/cloudflared.exe` | Opcional, versión reciente | Túnel alternativo al relevo. No hace falta para el relevo. |

El `Dockerfile` del backend incluye FFmpeg y `ffprobe` para validar y transcodificar vídeo.

## 2. Configuración común (`.env`)

Copia el ejemplo y cambia todos los valores:

```bash
cp .env.example .env
```

Variables principales:

| Variable | Uso |
|---|---|
| `API_TOKENS` | Un token por cliente (`android`, `desktop`, `unity`). La API los compara en tiempo constante. |
| `API_SCOPES` | Permisos por cliente: `read`, `write` y `admin`. Unity va solo con `read`. Un cliente que no aparezca conserva los tres. |
| `API_USERS` | Opcional. Usuarios con contraseña que canjean por su token. Vacío por defecto. |
| `POSTGRES_PASSWORD`, `POSTGRES_USER`, `POSTGRES_DB` | Credenciales y nombre de la base. Usuario y base por defecto: `anuario`. |
| `DATABASE_URL` | Cadena de conexión a PostgreSQL para uso fuera de Compose. |
| `BASEX_URL`, `BASEX_USER`, `BASEX_PASSWORD` | Acceso del backend a BaseX. Dentro de Compose la URL es `http://basex:8984`. |
| `POTTERDB_URL` | Fuente externa. Por defecto `https://api.potterdb.com/v1`. |
| `PUBLIC_BASE_URL` | URL pública para construir `retrato_url` y `video_url`. Vacía = el host de la petición. |
| `DATA_DIR`, `LOG_DIR`, `LOG_LEVEL` | Carpetas de datos y logs y nivel de registro. |

Otras variables opcionales del backend: `API_RATE_LIMIT_REQUESTS` (600 por minuto), `API_RATE_LIMIT_ANONYMOUS` (120), `API_RATE_LIMIT_AUTH_REQUESTS` (10), `API_RATE_LIMIT_WINDOW_S` (60), `API_MAX_BODY_BYTES` (1 MB) y `API_MAX_BODY_MEDIA_BYTES` (16 MB).

Avisos:

- `.env` nunca se versiona. Está en `.gitignore`.
- No uses las contraseñas de ejemplo.
- Si usas Compose y `API_USERS` contiene `$` en el hash de la contraseña, escribe el JSON entre comillas simples (`API_USERS='{...}'`).
- La API lee `.env` desde `backend/` o desde la raíz del repositorio.
- Revoca los tokens de prueba al terminar la defensa.

## 3. Backend y API (FastAPI)

### 3.1 Con Docker Compose (recomendado)

```bash
docker compose up -d --build
curl http://127.0.0.1:8000/health
```

Compose levanta cuatro servicios:

- `db`: PostgreSQL 16, sin puerto publicado, volumen `pgdata`.
- `basex`: BaseX 11, se construye desde `docker/basex/`, sin puerto publicado, volumen `basexdata`.
- `migrator`: aplica `sql/apply.sh` en orden y se apaga.
- `api`: FastAPI en `127.0.0.1:8000`, es el único puerto publicado, monta `./data` en `/app/data` y ejecuta las migraciones antes de arrancar.

`/health` devuelve `{estado, version, capas}`. Cada capa (`json`, `csv`, `xml`, `binary`, `relational`) se comprueba de verdad. Si alguna falla, el estado es `degraded`. Para ver el problema:

```bash
docker compose ps
docker compose logs -f api
```

### 3.2 Script de arranque en Windows

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts\arrancar-coffi.ps1
```

Qué hace:

1. Comprueba Docker. Si está parado, abre Docker Desktop y espera hasta 6 minutos.
2. Ejecuta `docker compose up -d --remove-orphans`.
3. Espera a que `http://127.0.0.1:8000/health` responda (hasta 3 minutos).
4. Si existe `data\relay-public.txt`, arranca el agente del relevo con `scripts\relay-coffi.ps1`.

Es idempotente. Deja registro en `data\logs\arranque-pc.log`. `scripts\arrancar-coffi.cmd` sirve para lanzarlo desde la carpeta de Inicio de Windows. El agente necesita `tools\bun.exe`.

### 3.3 API sin Docker

Necesitas PostgreSQL 16 y BaseX 11 accesibles desde tu equipo, con el esquema aplicado:

```bash
DATABASE_URL=postgresql://anuario:<clave>@127.0.0.1:5432/anuario bash sql/apply.sh

cd backend
uv sync --locked
uv run uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Si quieres levantar solo BaseX con Docker para desarrollo:

```bash
docker compose -f docker/basex/compose.yaml --env-file .env up -d --build
```

Ese Compose publica BaseX solo en `127.0.0.1:8984`, fuera de la red pública. Ajusta `BASEX_URL=http://127.0.0.1:8984` en el `.env` de la API.

### 3.4 Comprobaciones

- `GET http://127.0.0.1:8000/health`: estado y capas.
- `GET http://127.0.0.1:8000/docs`: documentación interactiva.
- `GET http://127.0.0.1:8000/openapi.json`: esquema OpenAPI.
- Las rutas de negocio están bajo `/api/v1` y piden `Authorization: Bearer <token>`.

## 4. PostgreSQL y SQL

El servicio `migrator` aplica `sql/apply.sh` al levantar Compose. También se puede aplicar a mano si tienes `psql`:

```bash
DATABASE_URL=postgresql://anuario:<clave>@127.0.0.1:5432/anuario bash sql/apply.sh
```

- Las migraciones se aplican en orden, una transacción por fichero. Se registran en la tabla `migracion` con versión, nombre, checksum y fecha.
- Son idempotentes: la segunda pasada no aplica nada. Si el checksum de una migración ya aplicada cambia, el script falla.
- `develop` tiene las migraciones `001`–`013`. `feature/api-desktop` añade `014_importacion_conservados_almacen.sql` (desglose de conservados por almacén).
- Prueba del esquema y de los planes de ejecución:

```bash
bash sql/tests/test_schema.sh
```

La prueba levanta un PostgreSQL 16 en un puerto libre, aplica las migraciones dos veces, carga datos y comprueba CHECK, claves, índices y Q1–Q5. Al terminar limpia sus contenedores.

Detalles de tablas, tipos y consultas: [Base de datos](Base-de-datos).

## 5. BaseX 11 y XML

- El servicio `basex` se construye desde `docker/basex/`. Usa Temurin JRE 21 y descarga el ZIP oficial de BaseX 11.9. No usa la imagen antigua `basex/basexhttp`, que ya no está en Docker Hub.
- Al arrancar, `docker/basex/arranque.sh` fija usuario y contraseña con `BASEX_USER` y `BASEX_PASSWORD`. No usa `admin/admin` ni escribe la contraseña en el log.
- El XSD está en `backend/schemas/anuario.xsd`.
- Los documentos van a la colección `anuario/<casa>/<slug>.xml`. Los personajes sin casa van a `anuario/sin-casa`.
- Para cargar la narrativa desde la evidencia JSON de PotterDB, desde `backend/`:

```bash
uv run python -m app.cli.narrativa ../data/raw/potterdb
```

- Las consultas Q1–Q6 se lanzan por `POST /api/v1/sources/xml/query` o desde la pantalla **Capas** del escritorio.
- Detalles de validación, marcas y consultas: [Base de datos](Base-de-datos).

## 6. Datos y usuarios

Con el núcleo en marcha, define un token de `.env`:

```bash
TOKEN='<token-de-desktop>'
```

Importar desde PotterDB (idempotente, se ejecuta en segundo plano):

```bash
curl -X POST http://127.0.0.1:8000/api/v1/imports \
  -H "Authorization: Bearer $TOKEN"
curl http://127.0.0.1:8000/api/v1/imports/<import_id> \
  -H "Authorization: Bearer $TOKEN"
```

En `feature/api-desktop` existe además el listado paginado `GET /api/v1/imports?page=1&size=25`. En `develop` se consulta el detalle por identificador.

Órdenes de consola útiles (desde `backend/`):

```bash
uv run python -m app.cli.roles --fuente ../data/raw/potterdb              # simula el reparto de roles
uv run python -m app.cli.roles --fuente ../data/raw/potterdb --aplicar    # escribe el rol
uv run python -m app.cli.narrativa ../data/raw/potterdb                   # carga la narrativa en BaseX
uv run python -m app.cli.purga                                            # aplica la limpieza de datos
uv run python -m app.cli.usuarios --listar                                # lista cuentas
uv run python -m app.cli.usuarios --crear <nombre> --rol basico           # crea una cuenta y muestra su token fijo
uv run python -m app.cli.persistencia --verify                           # revisa la coherencia de las capas
```

Si ejecutas las órdenes desde otra carpeta, pasa la ruta correcta en `--fuente` o `DATA_DIR`.

La primera vez que arranca la API sin usuarios se crea la cuenta `admin` con la contraseña `admln`. Es una contraseña conocida y débil: cámbiala en cuanto arranques el sistema, desde la pantalla **Usuarios** del escritorio o con `python -m app.cli.usuarios --crear ...`. Las cuentas con contraseña son una extensión para el escritorio; Android y Unity usan `API_TOKENS`.

Otros ejemplos:

```bash
# Descargar el CSV de 23 columnas
curl -H "Authorization: Bearer $TOKEN" -OJ \
  http://127.0.0.1:8000/api/v1/exports/csv/characters

# Exportar un snapshot ANR1 sin medios
curl -X POST -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"modo": "export", "incluir_medios": false}' \
  http://127.0.0.1:8000/api/v1/snapshots

# Mantenimiento: verify, reconcile o rebuild
uv run python -m app.cli.persistencia --verify
```

## 7. Relevo y túnel: publicar la API

El escritorio y Unity en el mismo PC pueden usar `http://127.0.0.1:8000/api/v1`. El móvil y otros equipos necesitan una URL accesible por HTTPS. Hay tres caminos.

### 7.1 Relevo (el que usa el repositorio)

- Worker ya desplegado en `https://coffi-relay.coffi-anuario.workers.dev`.
- Para desplegarlo de nuevo hace falta un token de Cloudflare en `$HOME/.cloudflare-token.txt` con permiso «Account · Workers Scripts · Edit»:

```bash
bash scripts/desplegar-relay.sh
```

El script crea `data/relay-key.txt` (secreto compartido con el agente) y `data/relay-public.txt` (URL pública del relevo).

- El agente local se inicia con `scripts\arrancar-coffi.ps1` o `scripts\reiniciar-relay.ps1`, o directamente con `scripts\relay-coffi.ps1`. Abre un WebSocket saliente al puerto 443 y reconecta solo. No necesita abrir puertos en el router.
- Necesita `tools/bun.exe` y el fichero `data/relay-public.txt`. Sus logs están en `data\logs\relay.log` y `data\logs\relay-error.log`.
- Comprobaciones:

```bash
curl https://coffi-relay.coffi-anuario.workers.dev/health
bash scripts/probar-token.sh
bash scripts/prueba-relay.sh /tmp/video.mp4
```

### 7.2 Cloudflare Quick Tunnel (alternativa del contrato)

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts\tunel-coffi.ps1
```

Necesita `tools\cloudflared.exe` y salida por el puerto 7844. Publica solo `http://127.0.0.1:8000` como una URL `https://<aleatoria>.trycloudflare.com` y la guarda en `data\tunel-url.txt`. No pide cuenta ni dominio. Si el proceso o el PC se apagan, la URL cambia. La red del equipo bloquea el 7844; por eso el repositorio usa el relevo.

### 7.3 Red local

Solo en una red de confianza y sin datos sensibles: el token viaja sin cifrar. La API de Compose publica solo `127.0.0.1:8000`. Para usarla desde otro equipo de la red hay que cambiar ese mapeo de puertos o pasar por el relevo.

Avisos con Cloudflare y tokens:

- Un `403` con `Error 1010` no es un token inválido: Cloudflare bloquea peticiones sin `User-Agent`. Añade uno en `curl` (`-A 'MiCliente/1.0'`). `scripts/probar-token.sh` ya lo envía.
- Un `401 UNAUTHORIZED` significa que el token no llega, tiene espacios o no coincide con `API_TOKENS`.

## 8. Escritorio (JavaFX)

En la rama `feature/desktop`:

```bash
cd desktop
mvn -B -q package -DskipTests
java -jar target/anuario-desktop.jar
```

- URL de la API por defecto: `http://localhost:8000/api/v1`. Se cambia en **Ajustes** sin recompilar. Si escribes solo el host, la app añade `/api/v1`.
- Al abrir pide usuario y contraseña. La primera vez usa `admin` / `admln` y cámbiala.
- La configuración se guarda en `~/.anuario-desktop/config.properties` (en Windows, `C:\Users\<usuario>\.anuario-desktop\config.properties`).
- Los logs JSON del cliente se guardan en `~/.anuario-desktop/logs/anuario-desktop.%g.log`, con rotación de 1 MB × 5 ficheros.
- El JAR incluye JavaFX 21 para Windows y Linux, las fuentes y las plantillas de los informes.
- En Ubuntu, para reproducir vídeo hacen falta los paquetes de GStreamer: `libgstreamer1.0-0`, `gstreamer1.0-plugins-base`, `gstreamer1.0-plugins-good` y `gstreamer1.0-libav`.
- También se puede lanzar en desarrollo con `mvn javafx:run`.
- Para compilar, pasar pruebas y medir cobertura: `mvn -B verify`. Genera el informe en `target/site/jacoco/index.html` y exige el 80 % de líneas. Si la comprobación estricta de traducciones falla por las 31 claves que faltan en diez idiomas, usa `mvn -B verify -Di18n.strict=false`.

Documentación del módulo:

- [desktop/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/feature/desktop/desktop/README.md)
- [docs/javafx-codigo.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/feature/desktop/docs/javafx-codigo.md): arquitectura y recorrido del código para la defensa.
- [docs/evidencias/desktop-a11y.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/feature/desktop/docs/evidencias/desktop-a11y.md) y [evidencias de maquetación](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/feature/desktop/docs/evidencias/desktop/maquetacion/README.md).

Los manuales `desktop/MANUAL_INSTALACION.md` y `desktop/MANUAL_USUARIO.md` están preparados en la copia local, pero aún no están confirmados y subidos a la rama `feature/desktop`.

## 9. App Android

En la rama `feature/android`:

```bash
cd android
echo "sdk.dir=<ruta-al-Android-Sdk>" > local.properties
./gradlew :app:assembleDebug
./gradlew :app:installDebug
```

- El APK queda en `android/app/build/outputs/apk/debug/app-debug.apk`.
- Requisitos: JDK 17 o superior (probado con Temurin 21; no uses JDK 25), Android SDK con plataforma 35 y build-tools 35, dispositivo o emulador Android 8.0 o superior. `local.properties` está ignorado por Git.
- La URL y el token se escriben en la app, en **Ajustes de conexión** (engranaje de la cabecera). No se compilan.
- La app normaliza la URL: añade `http://` y `/api/v1` si faltan. Por defecto usa `http://192.168.1.42:8000/api/v1`.
- Direcciones útiles:
  - Móvil por el relevo: `https://coffi-relay.coffi-anuario.workers.dev/api/v1`.
  - Emulador contra el PC: `http://10.0.2.2:8000/api/v1`.
  - Móvil en la misma red: `http://<IP-del-PC>:8000/api/v1`.
- El botón **Comprobar /health (5 capas)** de Ajustes consulta la raíz del backend y muestra el estado.
- El tráfico HTTP en claro está permitido para la red local y el túnel (`usesCleartextTraffic`).
- Permisos de cámara y micrófono: se piden en contexto. Si se deniegan, la app sigue operativa y ofrece la galería.

Pasos completos y permisos: [android/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/feature/android/android/README.md).

## 10. Unity

En la rama `feature/unity-escenario`:

1. Instala Unity 6000.3.24f1 desde Unity Hub.
2. En Unity Hub, *Add project from disk* y elige la carpeta `unity/` (no la raíz del repositorio).
3. La primera vez tarda varios minutos en importar. Los paquetes (URP, Input System, etc.) se descargan solos.
4. Abre la escena `Assets/_Anuario/Escenas/Sala.unity`.
5. Pulsa **Play**. Sale el menú principal: *Nueva partida* empieza desde cero y *Continuar* sigue la partida guardada.
6. Configura la API en **Ajustes** del juego, o con un `api.local.json` junto al `.exe` (o en `unity/` en el editor), o en `Resources/ApiAnuario.json`. Formato: `{"url": "https://...", "token": "..."}`. Orden de prioridad: Ajustes del juego, `api.local.json`, `Resources/ApiAnuario.json`.
7. Sin conexión el juego sigue funcionando: usa los retratos guardados o un lienzo de repuesto. *Ajustes* tiene un botón para probar la conexión.
8. Build: *File > Build Profiles*, plataforma Windows, comprueba que `Sala.unity` está en la lista y pulsa *Build*.
9. Pruebas: *Window > General > Test Runner > EditMode > Run All*.
10. Guardado: la partida se guarda sola en `PlayerPrefs`. Para empezar de cero en el editor: *Anuario > Borrar progreso*.

Controles y reglas del juego: [unity/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/feature/unity-escenario/unity/README.md).

## 11. Scripts, CI y hooks

Scripts de `scripts/` (rama `develop`):

| Script | Uso |
|---|---|
| `arrancar-coffi.ps1` / `arrancar-coffi.cmd` | Arranca Docker, el núcleo y el agente del relevo. |
| `relay-coffi.ps1` | Mantiene vivo el agente del relevo. |
| `reiniciar-relay.ps1` | Reinicia el agente y comprueba que conecta. |
| `desplegar-relay.sh` | Despliega el Worker y crea la clave y la URL pública. |
| `tunel-coffi.ps1` | Alternativa con Cloudflare Quick Tunnel. |
| `probar-token.sh` | Prueba los tokens contra la API local y la URL pública. |
| `prueba-relay.sh` | Prueba de extremo a extremo con un vídeo por trozos de 5 MB. |

Integración continua:

- `develop` tiene `.github/workflows/ci.yml`: detecta carpetas cambiadas y ejecuta los jobs `backend`, `desktop`, `android`, `docs` y `ci`.
- `feature/desktop` tiene `.github/workflows/desktop.yml`: ejecuta `mvn -B verify` en Ubuntu y Windows, y sube el informe JaCoCo y el JAR.
- Los hooks están en `.githooks/`. Se activan una vez por clon con `git config core.hooksPath .githooks`.
- El contrato pide además un job de release al integrar en `main`. A esta fecha no existe.

Comandos y detalles: [Desarrollo y pruebas](Desarrollo).

## 12. Parar y limpiar

| Acción | Comando | Qué hace |
|---|---|---|
| Parar los contenedores | `docker compose down` | Para los servicios y conserva los volúmenes y `data/`. |
| Parar y borrar las bases | `docker compose down -v` | Borra también `pgdata` y `basexdata`. No se puede deshacer. |
| Cerrar sesión en el escritorio | Botón **Cerrar sesión** | Borra la sesión local y vuelve a la portada. |
| Borrar toda la configuración del escritorio | Elimina `~/.anuario-desktop` | Borra URL, idioma, tema, sesión y logs. |
| Regenerar datos | Vuelve a importar o restaura un snapshot | Los datos generados no están en Git. |

## 13. Orden recomendado para una demo

1. Configura `.env` y arranca el núcleo con `docker compose up -d --build` o `scripts\arrancar-coffi.ps1`.
2. Comprueba `http://127.0.0.1:8000/health`. Las cinco capas deben estar bien.
3. Importa PotterDB, aplica roles y narrativa, y crea o cambia las cuentas.
4. Abre el escritorio, cambia la URL si hace falta y entra con un usuario `admin`.
5. Si vas a usar Android o Unity desde otro equipo, arranca el relevo y usa su URL pública.
6. Configura URL y token en Android y Unity.
7. Haz una consulta, una captura y una edición para ver el dato en los demás clientes.

Si algo falla, consulta [Problemas frecuentes](Problemas-frecuentes).

Volver al [índice de la wiki](Home).
