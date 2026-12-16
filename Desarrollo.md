# Desarrollo y pruebas

## Compilar y ejecutar cada módulo

### Backend (`backend/`, rama `develop`)

```bash
cd backend
uv sync --locked
uv run uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Control de calidad:

```bash
uv run ruff check .
uv run ruff format --check .
uv run mypy .
uv run pytest
```

- Python 3.12, FastAPI y `uv` con dependencias bloqueadas en `uv.lock`.
- `pytest` exige una cobertura de al menos el 85 % (`--cov-fail-under=85` en `pyproject.toml`).
- Las pruebas de integración contra PostgreSQL y BaseX reales se activan con `POSTGRES_TEST_URL` y `BASEX_TEST_URL`; sin esas variables se saltan.
- `mypy` funciona en modo estricto y Ruff con longitud de línea 100.
- La rama `feature/api-desktop` añade `tests/test_capas_y_restauracion.py` y amplía pruebas de personajes, usuarios, normalizador, importación y purga.

### Escritorio (`desktop/`, rama `feature/desktop`)

```bash
cd desktop
mvn -B -q package -DskipTests   # genera target/anuario-desktop.jar
java -jar target/anuario-desktop.jar
mvn -B verify                   # pruebas, cobertura JaCoCo y comprobación i18n
```

- JDK 21 y Maven 3.9 o superior.
- También se puede lanzar en desarrollo con `mvn javafx:run`.
- Compilación rápida sin empaquetar: `mvn -q -DskipTests compile`.
- El JAR incluye JavaFX 21.0.5 para Windows y Linux, Jackson 2.18.2, JasperReports 6.21.3, PDFBox para pruebas, fuentes Inter, Open Sans y Noto Sans SC, y las plantillas de informes.
- **Pruebas**: 22 archivos en `desktop/src/test` con JUnit 5.11.4 y TestFX 4.0.18. TestFX usa Monocle en modo headless (`-Dtestfx.headless=true`). Hay un servidor HTTP simulado (`FakeApiServer`) y comprobaciones de PDF con PDFBox.
- **Cobertura**: JaCoCo 0.8.12 exige un 80 % de líneas del módulo. El informe queda en `target/site/jacoco/index.html`. Se excluyen `Launcher` e `InformeDemo`.
- **Traducciones**: existe una comprobación estricta de claves i18n. En la revisión actual falla por 31 claves ausentes en diez idiomas (`es` y `en` están completos). Para ejecutar la suite y evaluar la cobertura mientras se completan las traducciones se puede usar `mvn -B verify -Di18n.strict=false`.
- **CI**: `.github/workflows/desktop.yml` ejecuta `mvn -B verify` en Ubuntu y Windows, y sube el informe JaCoCo y el JAR como artefactos.
- **Muestras de informes**: desde `desktop/`, `java -cp target/anuario-desktop.jar com.dm2.anuario.desktop.ui.InformeDemo` genera PDF e imagen de la primera página en `target/informes-demo/` para selecciones de 1, 5 y 200 personajes.
- **Log del cliente**: JSON por línea en `~/.anuario-desktop/logs/anuario-desktop.%g.log`, rotación de 1 MB × 5 y filtro de tokens, contraseñas y cabeceras `Authorization`.

Guía de la arquitectura y de las pruebas: [docs/javafx-codigo.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/feature/desktop/docs/javafx-codigo.md).

### Android (`android/`, rama `feature/android`)

```bash
cd android
./gradlew :app:assembleDebug
./gradlew :app:installDebug
./gradlew lint testDebugUnitTest
```

- JDK 17 o superior (probado con Temurin 21); Gradle 8.9 no arranca con JDK 25.
- Hace falta `local.properties` con `sdk.dir=<ruta-al-Android-Sdk>` (ignorado por Git).
- `compileSdk` y `targetSdk` 35, `minSdk` 26, AGP 8.7.3.
- El APK de release se firma fuera del repositorio (`.gitignore` excluye `*.jks` y `*.apk`).

### Unity (`unity/`, rama `feature/unity-escenario`)

- Unity 6000.3.24f1 (URP) e Input System.
- Se abre la carpeta `unity/` desde Unity Hub y la escena `Assets/_Anuario/Escenas/Sala.unity`.
- Pruebas: *Window > General > Test Runner > EditMode > Run All*.
- Build: *File > Build Profiles > Windows*.
- La escena y los prefabs se trabajan a mano en el editor. Los scripts de `Herramientas/` están retirados.

## Integración continua (CI)

La rama `develop` tiene `.github/workflows/ci.yml`. Se ejecuta en cada push a `develop` y a ramas `feature/**`, y en cada pull request a `main` o `develop`. La explicación detallada está en [docs/ci.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/develop/docs/ci.md).

| Job | Se activa cuando cambia | Qué hace |
|---|---|---|
| `detect` | Siempre | Mira qué carpetas cambian y activa solo los jobs afectados. |
| `backend` | `backend/**` o `sql/**` | `uv sync --locked`, Ruff, formato, mypy y pytest con cobertura. |
| `desktop` | `desktop/**` | `mvn -B verify` con Temurin 21. |
| `android` | `android/**` | Lint, pruebas unitarias y `assembleDebug`. |
| `docs` | `docs/**` o `README.md` | Comprueba que los enlaces locales de todos los `.md` existen. |
| `ci` | Siempre | Check agregado: falla si algún job aplicable está en rojo. |

La rama `feature/desktop` tiene su propio workflow `.github/workflows/desktop.yml`: ejecuta `mvn -B verify` en Ubuntu y Windows y sube el informe JaCoCo y el JAR.

Notas:

- Mientras una carpeta no tiene su proyecto (`backend/uv.lock`, `desktop/pom.xml` o `android/gradlew`), su job se salta y `ci` sigue en verde.
- Unity no se compila en CI por la licencia; sus pruebas se adjuntan a la pull request.
- En la protección de ramas se exige el check `ci`, no los jobs individuales, para que una pull request que solo toca documentación no quede bloqueada.
- El contrato pide además un job de release al integrar en `main` (imagen en GHCR, JAR y APK adjuntos) y umbrales de cobertura por módulo. A esta fecha el repositorio solo tiene `ci.yml` y `desktop.yml`; no hay workflow de release.

## Hooks locales

Los hooks están en `.githooks/` y se activan una vez por copia:

```bash
git config core.hooksPath .githooks
```

| Hook | Comprueba |
|---|---|
| `pre-commit` | Bloquea commits en `main`/`develop`, espacios sobrantes, conflictos, JSON/TOML/YAML inválidos, ficheros de más de 2 MB y Ruff si hay Python en `backend/`. |
| `pre-push` | Bloquea el push directo a `main`/`develop` y lanza las pruebas rápidas del backend si existen. |
| `commit-msg` | Exige `tipo(ámbito): descripción (#issue)`. |

## Convenciones de código y comentarios

- **Backend**: Python 3.12 con tipos estrictos (`mypy`), Ruff para estilo y formato, nombres y mensajes de error en español. Las capas están separadas: `api` (transporte) → `services` (lógica) → `repositories` (datos). Ni SQL ni XQuery fuera de los repositorios. Los errores de dominio llevan código y estado HTTP.
- **SQL**: migraciones numeradas e idempotentes; cada cambio de esquema es un fichero nuevo. No se modifica una migración ya aplicada porque el checksum lo impide.
- **Escritorio**: Java 21, JavaFX con FXML y CSS propio, paquetes por responsabilidad (`api`, `config`, `i18n`, `log`, `model`, `ui`). Todo el código está comentado y documentado con Javadoc. Las llamadas HTTP no bloquean la interfaz (`Async` con `Task` y pool de 4 hilos; `Platform.runLater` para actualizar la interfaz). Las vistas tienen 12 idiomas; los textos nuevos se añaden a los diccionarios `messages_*.properties`.
- **Android**: Kotlin y Compose; textos en `res/values` (español) y `values-en` (inglés).
- **Unity**: los cambios se hacen en el editor. La escena y los prefabs son la fuente de verdad; los scripts de `Herramientas/` están retirados.
- **General**: los textos visibles se traducen; no se escriben credenciales ni rutas de máquina en el código. Los clientes reciben URL y token en Ajustes, no compilados.

## Flujo de un cambio

1. Abre o elige un issue con criterio de aceptación.
2. Trabaja en la rama `feature/*` correspondiente.
3. Escribe commits atómicos con el formato `tipo(ámbito): descripción (#issue)`.
4. Compila y pasa las pruebas del módulo que tocas.
5. Abre una pull request que cierre el issue (`Closes #N`), con qué se ha probado.
6. Otro integrante la revisa. Los checks deben estar en verde.
7. Se integra en `develop` y la rama se borra. `main` solo recibe la pull request de entrega desde `develop`.

## Pruebas previstas en el contrato

El contrato define 36 pruebas (T-01 a T-36) con evidencia en `docs/evidencias/`:

| Nivel | Pruebas | Qué cubren |
|---|---|---|
| Unitarias | T-01 a T-10 | Normalización, CSV con caracteres especiales, ANR1, XSD, importación repetida, compuesto de ubicación, filtro de secretos y normalización de texto en Unity. |
| Funcionales | T-11 a T-21 | Listar, buscar, CRUD, reseña, mantenimiento, límites de medios, coordenadas, capas de solo lectura, consultas no permitidas, PDF, Android sin red o sin permisos y traza. |
| Integración | T-22 a T-27 | Traza por capas, Q1 frente a PostgreSQL, persistencia de Q4 tras reiniciar BaseX, captura desde Android visible en los otros clientes, mismo JAR en Windows y Linux y PR con checks. |
| Sistema y aceptación | T-28 a T-36 | Instalación limpia, búsqueda de secretos en logs, demo completa, build de Unity sin Unity, cobertura y release, y las cuatro pruebas de consolidación (reimportar tras editar lo propio, borrado que no resucita, cambio de casa y edición y restauración de nombre). |

El listado completo con el resultado esperado de cada prueba está en el contrato (§9). Las pruebas automáticas del backend están en `backend/tests/`; las del escritorio en `desktop/src/test/`; las de Android y Unity se ejecutan en local y se adjuntan a la pull request. La rama `feature/api-desktop` incluye pruebas para las capas de solo lectura y la restauración (T-18 y T-36). Queda pendiente reunir las evidencias globales de T-01 a T-36 en `docs/evidencias/`.

## Documentación que pide el contrato

El contrato pide estos documentos en `docs/`:

| Documento | Estado |
|---|---|
| Manual de instalación | Manual del escritorio `desktop/MANUAL_INSTALACION.md` preparado en la copia local, pendiente de subir a `feature/desktop`; manual de Android en `android/README.md`; manual de Unity en `unity/README.md`. Falta el manual general del sistema. |
| Manual de uso | Manual del escritorio `desktop/MANUAL_USUARIO.md` preparado en la copia local, pendiente de subir; README de Android y Unity en sus ramas. Falta el documento conjunto. |
| Código JavaFX explicado (`docs/javafx-codigo.md`) | Existe en la rama `feature/desktop`: MVC, arranque, trabajo asíncrono, informes, Capas, XQuery, idiomas, accesibilidad, pruebas y recorrido para la defensa. |
| Evidencias de accesibilidad y maquetación del escritorio | Existen en `docs/evidencias/desktop-a11y.md` y `docs/evidencias/desktop/maquetacion/README.md` (rama `feature/desktop`), con capturas en `docs/evidencias/desktop/`. |
| Flujo y persistencia (`docs/persistencia.md`) | Pendiente. El contenido está en esta wiki: [Base de datos](Base-de-datos) y [Arquitectura](Arquitectura). |
| Decisiones técnicas (`docs/decisiones.md`) | Pendiente. Resumen en [Decisiones y estado](Decisiones-y-estado). |
| Validación global (`docs/evidencias/`) | Pendiente de reunir las capturas, consola y resultados del pipeline de T-01 a T-36. Ya hay evidencias del escritorio. |
| Diagramas UML (`docs/uml/`) | Pendiente: despliegue, componentes, clases, casos de uso y secuencias en Mermaid y PNG. |
| API (`docs/api/` y `openapi/`) | Pendiente: copia de `openapi.json` y colección de peticiones. |
| Proceso (`docs/proceso.md`) | Pendiente: análisis Git con evidencias de GitHub. |
| Defensa (`docs/defensa.md`) | Pendiente: guion y preguntas previstas. |
| Calidad pendiente del escritorio | Completar las 31 claves i18n ausentes en diez idiomas y la pasada manual con lector de pantalla. |

Volver al [índice de la wiki](Home).
