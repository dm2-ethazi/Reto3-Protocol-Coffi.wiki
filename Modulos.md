# Módulos del proyecto

## Vista rápida

| Carpeta | Contenido | Rama con el código completo |
|---|---|---|
| `backend/` | API FastAPI por capas, pruebas y README | `develop`; cambios nuevos en `feature/api-desktop` |
| `sql/` | Migraciones numeradas, consultas objeto-relacionales, evidencias `EXPLAIN` y pruebas | `develop`; migración `014` en `feature/api-desktop` |
| `docker/` | Imagen y arranque de BaseX 11 | `develop` |
| `relay/` | Worker de Cloudflare y agente local del relevo público | `develop` |
| `scripts/` | Arranque del núcleo, relevo, túnel, prueba de tokens y del relevo | `develop` |
| `desktop/` | Cliente de escritorio JavaFX 21, pruebas y documentación | `feature/desktop` |
| `android/` | App Android nativa (Kotlin y Jetpack Compose) | `feature/android` |
| `unity/` | Proyecto Unity 6 (URP) «La Sala de los Retratos» | `feature/unity-escenario` |
| `docs/` | `docs/javafx-codigo.md` y capturas de evidencias del escritorio; en `develop`, `docs/ci.md` | `feature/desktop` y `develop` |
| `openapi/` | Reservada para la copia de `openapi.json` y la colección de peticiones | Pendiente |
| `data/` | Datos generados al ejecutar: JSON de origen, medios, snapshots, restauraciones, logs y datos del relevo | No se versiona |
| `media/` | Reservada para medios | Solo `.gitkeep` |
| `.githooks/` | Hooks locales versionados | `develop` |
| `.github/workflows/` | Integración continua: `ci.yml` en `develop` y `desktop.yml` en `feature/desktop` | `develop` y `feature/desktop` |

Las ramas cambian con el trabajo diario. Usa `git fetch` y `git branch -r` para ver el estado actual.

## Backend (`backend/`, rama `develop` y cambios en `feature/api-desktop`)

API HTTP/JSON hecha con Python 3.12 y FastAPI. Usa `uv` para las dependencias (`pyproject.toml` y `uv.lock`). Dependencias principales: FastAPI, uvicorn, httpx, psycopg 3, pydantic-settings y python-multipart. En desarrollo: pytest, pytest-cov, Ruff, mypy en modo estricto y lxml.

| Carpeta | Contenido |
|---|---|
| `app/api/` | Routers de `/api/v1` (`routes/auth.py`, `characters.py`, `media.py`, `sources_binary.py`, `sources_layers.py`, `sources_xml.py`, `exports.py`, `imports.py`, `snapshots.py`, `persistence.py`, `trace.py`) y `/health`. |
| `app/services/` | Lógica sin conocimiento de HTTP: importación de PotterDB, normalizador, CSV, XML, medios, snapshots ANR1, persistencia, trazabilidad, salud, usuarios, evidencia y restauración. |
| `app/repositories/` | Acceso a datos: `postgres.py`, `basex.py`, `xml_documento.py`, `anr1.py`, `usuarios.py`, `conexion.py`, `probes.py`. |
| `app/models/` | Modelos Pydantic de entrada y salida. |
| `app/core/` | Configuración, errores, logs, middleware, seguridad, defensas contra abuso, fechas, limpieza y contexto del `request_id`. |
| `app/cli/` | Órdenes de consola: `narrativa`, `persistencia`, `purga`, `roles` y `usuarios`. |
| `schemas/anuario.xsd` | Validación de los documentos XML de BaseX. |
| `tests/` | Pruebas unitarias, de API y de integración (más de 40 archivos). |

Diferencias de rama:

- `develop` tiene capas XML y binaria, CRUD de personajes, medios, subida por trozos, importación, CSV, snapshots, mantenimiento, traza, salud y usuarios con contraseña.
- `feature/api-desktop` añade sobre `develop`: `sources_layers.py` con lecturas de solo lectura para JSON, CSV y relacional; listado paginado `GET /api/v1/imports`; `POST /api/v1/characters/{slug}/restore-source`; marcas XML de la ficha (`campos_editados_xml`); desglose de conservados por almacén en la importación; migración `014` y pruebas `test_capas_y_restauracion.py`. Pendiente de integrar en `develop`.

Arranque rápido (sin Docker, con dependencias instaladas):

```bash
cd backend
uv sync --locked
uv run uvicorn app.main:app --host 127.0.0.1 --port 8000
```

La referencia detallada del backend está en [backend/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/develop/backend/README.md). Las rutas están en [Uso de la API](API).

## SQL (`sql/`, rama `develop`)

PostgreSQL es la verdad operativa. No hay ORM: el esquema, los tipos compuestos, los arrays y los índices están en SQL explícito.

| Fichero | Contenido |
|---|---|
| `001_tipos.sql` | Tipos compuestos `tipo_ubicacion` y `tipo_varita`. |
| `002_casas.sql` | Tabla `casa` y semilla de las cuatro casas. |
| `003_importacion.sql` | Tabla `importacion` con el informe de cada pasada de PotterDB. |
| `004_personaje.sql` | Tabla `personaje`, CHECK del compuesto y del slug, índices. |
| `005_medio.sql` | Tabla `medio` con los metadatos de retratos y vídeos. |
| `006_potterdb_identidad.sql` | `potterdb_id` único, `especie`, `genero` y `patronus`; más campos de `medio`. |
| `007_importacion_cerrojo.sql` | Un solo `en_curso` en `importacion` (escritor único). |
| `008_busqueda.sql` | Función `f_busqueda()` e índice de trigramas. |
| `009_busqueda_alias.sql` | `f_busqueda_alias()`: alias sin notas ni nombres prestados. |
| `010_busqueda_nombre_propio.sql` | `f_nombre_propio()` y `f_busqueda_nombre()`. |
| `011_listado_personajes.sql` | El listado y `/houses` usan `f_nombre_propio()`. |
| `012_topes_listas.sql` | Recorta `alias` a tres. |
| `013_anuario_usuarios.sql` | `personaje.varitas` (texto con todas las varitas) y tabla `usuario` (contraseña PBKDF2, token fijo y rol `admin` o `basico`). |
| `014_importacion_conservados_almacen.sql` | En `feature/api-desktop`: columnas `conservados_relational` y `conservados_xml` en `importacion`. |

`apply.sh` aplica las migraciones en orden, una transacción por fichero, y las registra en la tabla `migracion` (versión, nombre, checksum y fecha). Es idempotente: salta las ya aplicadas y falla si su checksum ha cambiado.

Contenido adicional:

- `queries/01`–`05`: consultas objeto-relacionales de §5.2 del contrato (lugar, alias con GIN, igualdad del compuesto, sustituir ubicación y renombrar lugar).
- `explain/`: planes de ejecución que demuestran el uso de índices.
- `tests/test_schema.sh`: prueba del esquema y de los planes.
- `README.md`: orden de migraciones, decisiones y evidencias.

Referencia: [sql/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/develop/sql/README.md). Detalle en [Base de datos](Base-de-datos).

## Escritorio (`desktop/`, rama `feature/desktop`)

Cliente JavaFX 21 que se empaqueta en un único fat JAR para Windows y Linux con JDK 21. Usa Jackson 2.18.2 para JSON, JasperReports 6.21.3 para los informes PDF y PDFBox para las pruebas de los informes. Se compila con Maven (`pom.xml`).

| Carpeta o paquete | Contenido |
|---|---|
| `src/main/java/com/dm2/anuario/desktop/` | `App.java` y `Launcher.java` (arranque). |
| `.../api/` | Cliente HTTP de la API, errores y JSON. |
| `.../config/` | Configuración local del usuario. |
| `.../i18n/` | Traducciones de la interfaz. |
| `.../log/` | Log JSON del cliente, rotación y filtro de secretos. |
| `.../model/` | Personajes, casas, usuarios, informe de importación y documentos XML. |
| `.../ui/` | Pantallas y controladores: Inicio, Anuario, Ficha, Editor, Capas (documentos, consultas e importación), Ajustes, Usuarios, Ayuda, Acerca de, vista previa de informes, navegación, temas, atajos, iconos y mapa esquemático. |
| `src/main/resources/css/` | Temas claro y oscuro y estilos de accesibilidad. |
| `src/main/resources/fxml/` | Vistas de las pantallas. |
| `src/main/resources/fonts/` | Fuentes Inter, Open Sans y Noto Sans SC (CJK) incrustadas. |
| `src/main/resources/i18n/` | Textos en 12 idiomas: `es`, `en`, `eu`, `ca`, `gl`, `fr`, `de`, `it`, `pt`, `zh`, `ja`, `ru`. |
| `src/main/resources/reports/` | Plantillas JasperReports de los informes (personaje y grupo). |
| `src/test/` | 22 archivos de pruebas JUnit 5 y TestFX con Monocle headless, servidor HTTP simulado y comprobaciones con PDFBox. |
| `README.md` | Índice del módulo y log JSON. |

Qué incluye la rama:

- **Inicio** con usuario y contraseña (se canjean en `POST /api/v1/auth/token`).
- **Anuario**, **Ficha**, **Editor**, **Ajustes** y **Usuarios** (solo rol `admin`).
- **Capas**: tres pestañas (Documentos, Consultas e Importación). Lee `json`, `csv`, `xml`, `binary` y `relational`; edita los seis campos documentales del XML; lanza Q1–Q6; muestra el informe de importación o su detalle por ID.
- **Medios**: retrato, vídeo y ubicación en la ficha; gestión de medios en la capa binaria.
- **Restaurar**: devuelve a su valor de PotterDB los campos de fuente marcados como editados. El botón aparece en la ficha cuando la API lo permite (`feature/api-desktop`).
- **Informes PDF**: de una persona o de un grupo (por casa o patrónus), con selección múltiple, vista previa, impresión y guardado del archivo.
- **Accesibilidad**: tema, escala de letra (100, 115 y 130 %), movimiento reducido, foco visible, atajos y textos accesibles.
- **Cobertura y CI**: JaCoCo exige un 80 % de líneas; `.github/workflows/desktop.yml` ejecuta `mvn -B verify` en Ubuntu y Windows.

Documentación y evidencias:

- [desktop/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/feature/desktop/desktop/README.md)
- [docs/javafx-codigo.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/feature/desktop/docs/javafx-codigo.md)
- [docs/evidencias/desktop-a11y.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/feature/desktop/docs/evidencias/desktop-a11y.md)
- [docs/evidencias/desktop/maquetacion/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/feature/desktop/docs/evidencias/desktop/maquetacion/README.md)

Los manuales `MANUAL_INSTALACION.md` y `MANUAL_USUARIO.md` están en la copia local pendientes de confirmar y subir a la rama. La rama tiene también restos antiguos del esqueleto del backend; el código funcional del backend está en `develop`.

## Android (`android/`, rama `feature/android`)

App nativa en Kotlin 2.0.21 y Jetpack Compose con Material 3.

| Dato | Valor |
|---|---|
| Cámara | CameraX 1.4 (`ImageCapture` y `VideoCapture`/`Recorder`) |
| GPS | `FusedLocationProviderClient` (Play Services Location 21.3) |
| Red | OkHttp 4.12 sobre la API `/api/v1` |
| Gradle / AGP | 8.9 / 8.7.3 |
| SDK | `compileSdk` 35, `targetSdk` 35, `minSdk` 26 |
| Idiomas | Español (por defecto) e inglés |

Estructura del código (`app/src/main/java/com/protocolcoffi/anuario/`):

- `AnuarioApplication.kt` y `MainActivity.kt`: arranque, sesión de API, carga de imágenes con `Authorization` e idioma.
- `data/`: modelos, ajustes y cliente OkHttp.
- `media/`: recorte 1:1, reescalado y validación del retrato.
- `ui/`: navegación, estado y pantallas (Anuario, Ficha, Autorretrato, Vídeo, GPS y Ajustes), componentes y tema.

La URL y el token no se compilan: se escriben en la app, en **Ajustes de conexión**. Se explica en [Puesta en marcha](Puesta-en-marcha).

Límites conocidos (README del módulo):

- Solo consume la API; no implementa el CRUD ni las capas.
- El vídeo se sube en una sola petición `PUT`; el troceado de 5 MB del backend existe, pero este cliente aún no lo usa.
- No guarda copia local de medios.

Referencia: [android/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/feature/android/android/README.md).

## Unity (`unity/`, rama `feature/unity-escenario`)

Proyecto Unity 6 (6000.3.24f1) con URP. Es un escape room en primera persona llamado «La Sala de los Retratos»: el jugador explora salas, consigue los emblemas de las cuatro casas, libera a Dobby, reúne las páginas del anuario y escapa. Los retratos de las paredes son los alumnos y sus fotos y fichas vienen de la API.

| Carpeta | Contenido |
|---|---|
| `Assets/_Anuario/Escenas/` | `Sala.unity`, la escena principal. |
| `Assets/_Anuario/Prefabs/` | Módulos de sala y piezas reutilizables (antorchas, retratos, cofres, emblemas, etc.). |
| `Assets/_Anuario/Scripts/` | Código por tema: `Jugador/`, `Magia/`, `Interaccion/`, `Juego/`, `Ambiente/`, `Api/`, `Interfaz/`. |
| `Assets/_Anuario/Editor/` | Menú «Anuario» del editor y comprobaciones. |
| `Assets/_Anuario/Tests/EditMode/` | Pruebas de limpieza de texto que llega de la API. |
| `Assets/_Anuario/Modelos/`, `Texturas/`, `Materiales/`, `Audio/`, `Shaders/` | Recursos del juego con sus créditos. |
| `Herramientas/` | Scripts de apoyo usados al principio; retirados del trabajo diario. |

Conexión con la API: nombre, foto y ficha se piden a la API. La URL y el token se leen en este orden: lo guardado en **Ajustes** del juego, un archivo `api.local.json` junto al `.exe` (o en `unity/` en el editor) y `Resources/ApiAnuario.json`. Sin conexión el juego sigue funcionando con retratos en caché o un lienzo de repuesto.

Controles: WASD y ratón (o sticks en mando) para moverse y mirar; E para usar, hablar o coger; 1, 2 y 3 con clic para los hechizos; Esc para pausa; F1 para calidad gráfica. La build es para Windows x86-64. El idioma se elige en Ajustes (español e inglés).

Referencia y pasos detallados: [unity/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/feature/unity-escenario/unity/README.md).

## Infraestructura, relevo y scripts (`develop`)

- `compose.yaml`: servicios `db`, `basex`, `migrator` y `api`.
- `docker/basex/`: Dockerfile y `arranque.sh` de BaseX 11.9; también hay un `docker/basex/compose.yaml` para levantar solo BaseX en desarrollo.
- `relay/`: `worker.js` (Worker de Cloudflare), `agent.js` (agente local) y `package.json`.
- `scripts/`:
  - `arrancar-coffi.ps1` y `arrancar-coffi.cmd`: arrancan Docker, las bases, la API y el agente del relevo; es idempotente y se puede lanzar al iniciar sesión.
  - `desplegar-relay.sh`: despliega el Worker y crea la clave y la URL pública.
  - `relay-coffi.ps1`, `reiniciar-relay.ps1`: gestionan el agente local.
  - `tunel-coffi.ps1`: alternativa con Cloudflare Quick Tunnel.
  - `probar-token.sh`: prueba los tokens contra la API local y la URL pública.
  - `prueba-relay.sh`: prueba de extremo a extremo del relevo con vídeo.
- `.github/workflows/ci.yml`: integración continua de `develop`.
- `.github/workflows/desktop.yml`: integración continua del escritorio en `feature/desktop` (Ubuntu y Windows).
- `.githooks/`: hooks de commit, push y mensaje.
- `docs/ci.md`: explicación de la CI y de los hooks (rama `develop`).
- `tools/`: carpeta ignorada por Git con `bun.exe` y `cloudflared.exe` para el agente del relevo y el túnel.

## Datos generados (`data/`, `media/`)

No se versionan (solo queda `.gitkeep`). Al ejecutar el sistema aparecen:

| Ruta | Contenido |
|---|---|
| `data/raw/potterdb/<import_id>/pagina-NNNN.json` | Páginas crudas de PotterDB con su sha256 y fecha. |
| `data/raw/potterdb/indice.json` | Última copia conocida de cada página. |
| `data/media/` | Retratos y vídeos publicados. |
| `data/anr1/<snapshot_id>.anr` | Snapshots ANR1 v2. |
| `data/restored/<id>/` | Restauraciones verificadas de un snapshot. |
| `data/logs/` | Logs JSON rotados. |
| `data/uploads/` | Sesiones temporales de subida por trozos. |
| `data/persistence/` | Estado de cada ejecución de mantenimiento. |
| `data/relay-key.txt`, `data/relay-public.txt`, `data/tunel-url.txt` | Secreto y URL del relevo y URL del túnel. |

`openapi/` sigue reservada: la API ya publica `/openapi.json` y `/docs`, pero la copia del esquema y la colección de peticiones que pide el contrato en `docs/api/` están pendientes.

Volver al [índice de la wiki](Home).
