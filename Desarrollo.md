# Desarrollo y pruebas

## Compilar y ejecutar

### Backend (`backend/`)

```bash
cd backend
uv sync --locked
uv run uvicorn app.main:app --host 127.0.0.1 --port 8000 --no-proxy-headers
```

Python 3.12. La configuración se lee de `.env` en `backend/` o en la raíz del repositorio.

### SQL (`sql/`)

```bash
DATABASE_URL=postgresql://usuario:clave@127.0.0.1:5432/anuario bash sql/apply.sh
bash sql/tests/test_schema.sh
```

`test_schema.sh` levanta un `postgres:16-alpine` temporal, aplica las migraciones dos veces, carga fixtures, prueba restricciones e índices y ejecuta Q1–Q5. No toca otras bases.

### Escritorio (`desktop/`)

Necesita JDK 21 y Maven.

```bash
cd desktop
mvn -B -q package -DskipTests
java -jar target/anuario-desktop.jar
mvn -B verify
```

- El JAR incluye JavaFX para Windows y Linux.
- La dirección de la API se fija al compilar: `mvn -B package -Danuario.api.url=https://tu-servidor/api/v1` (por defecto el relevo público).
- `verify` ejecuta JUnit 5 y TestFX con Monocle en modo headless, pruebas con servidor HTTP simulado y comprobaciones de PDF con PDFBox.
- JaCoCo genera `target/site/jacoco/index.html` y exige un mínimo del **80 % de líneas**. En la versión `v1.0.0` pasan **78 pruebas** y la cobertura es **83,17 % de líneas** (62,63 % de ramas, 85,29 % de instrucciones, 83,20 % de métodos).

### Android (`android/`)

Necesita JDK 17 o 21, Android SDK 35 y `local.properties` con `sdk.dir`.

```bash
cd android
./gradlew lint testDebugUnitTest assembleDebug assembleRelease
./gradlew :app:installDebug
```

La dirección de la API se fija con `-Panuario.api.url=...` o en `android/local.properties`. La variante `release` usa R8 y se firma con propiedades locales que no se versionan. Gradle 8.9 no arranca con JDK 25.

### Unity (`unity/`)

Se abre la carpeta `unity/` con Unity 6000.3.24f1. Pruebas: *Window > General > Test Runner > EditMode > Run All*. Build: *File > Build Profiles*, plataforma Windows, con `Sala.unity` en la lista de escenas. La escena se trabaja a mano; los scripts de `Herramientas/` están retirados.

## Calidad

| Módulo | Herramientas | Umbral o condición |
|---|---|---|
| Backend | `uv run ruff check .`, `uv run ruff format --check .`, `uv run mypy .`, `uv run pytest` | Cobertura mínima del 85 % en `pytest` |
| SQL | `bash sql/tests/test_schema.sh` | Migraciones idempotentes, restricciones, índices y Q1–Q5 |
| Escritorio | `mvn -B verify` | JaCoCo ≥ 80 % de líneas, i18n estricta |
| Android | `lint`, `testDebugUnitTest`, `assembleDebug` | CI en cada cambio de `android/` |
| Docs | Job `docs` | Enlaces locales existentes |

La i18n estricta del escritorio comprueba que las 12 lenguas (`es`, `en`, `eu`, `ca`, `gl`, `fr`, `de`, `it`, `pt`, `zh`, `ja`, `ru`) tengan las mismas claves.

## Integración continua

`.github/workflows/ci.yml` se ejecuta en cada push a `develop` y `feature/**` y en cada PR a `main` o `develop`.

| Job | Se activa con | Qué hace |
|---|---|---|
| `detect` | siempre | Mira qué carpetas cambian y decide qué jobs lanzar |
| `backend` | `backend/**` o `sql/**` | `uv sync --locked`, Ruff, formato, mypy y pytest con FFmpeg, PostgreSQL y BaseX reales |
| `desktop` | `desktop/**` | `mvn -B verify` con JDK 21 |
| `android` | `android/**` | lint, pruebas unitarias y `assembleDebug` |
| `docs` | `docs/**` o `README.md` | Comprueba que los enlaces locales existen |
| `ci` | siempre | Check agregado: falla si algún job aplicable está en rojo |

`.github/workflows/desktop.yml` se activa solo con cambios en `desktop/**`: ejecuta `mvn -B verify` en Ubuntu y Windows, sube el informe JaCoCo y el JAR sombreado como artefactos.

Unity no se compila en CI por la licencia; sus pruebas EditMode se ejecutan a mano. La release `v1.0.0` se publicó en GitHub con el JAR, el APK, el ZIP del juego y los PDF; no hay un workflow automático de release en `.github/workflows/`.

Más detalle en [docs/ci.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/ci.md).

## Hooks locales

```bash
git config core.hooksPath .githooks
```

| Hook | Qué comprueba |
|---|---|
| `pre-commit` | Bloquea commits en `main`/`develop`, espacios sobrantes, conflictos, JSON/TOML/YAML inválidos, ficheros de más de 2 MB y Ruff si hay Python en `backend/` |
| `pre-push` | Bloquea push directo a `main`/`develop` y lanza las pruebas rápidas del backend si existe |
| `commit-msg` | Exige `tipo(ámbito): descripción (#issue)` |

En Windows se ejecutan con Git Bash. Si un hook no arranca, comprueba `chmod +x .githooks/*` y `core.hooksPath`.

## Convenciones

- Nombres de dominio en español (`personaje`, `casa`, `medio`, `reserva`/`resena` en el XML) y explicaciones en clases y funciones.
- Rutas → servicios → repositorios en el backend; vista FXML y controlador en JavaFX.
- SQL siempre con parámetros; sin ORM. XQuery solo desde el catálogo cerrado Q1–Q6.
- Errores con `{code, message, request_id}`; los logs JSON filtran tokens y contraseñas.
- Un dueño por dato: nada de propagar copias entre almacenes; mantenimiento con `verify`, `reconcile` y `rebuild`.
- En escritorio, `Ui.java` reúne los diálogos y `AnuarioError` los errores de la API; los componentes compartidos de Android viven en `ui/components`.

## Evidencias de pruebas

- Backend: `docs/evidencias/backend/prueba-integrada.txt` (82 comprobaciones correctas).
- Escritorio: `docs/evidencias/desktop/` (T-11, T-12, T-13, T-18, T-19, T-20, T-26, medios, restaurar, log), `docs/evidencias/desktop-a11y.md` y `docs/evidencias/desktop/maquetacion/`.
- Android: capturas en `docs/evidencias/android/`.
- Unity: capturas en `docs/evidencias/unity/`.
