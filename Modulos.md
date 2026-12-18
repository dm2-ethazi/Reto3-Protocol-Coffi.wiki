# Módulos del proyecto

## Vista rápida

Todo el contenido está integrado en `main` y en `develop`. El tag `v1.0.0` es anterior al último arreglo de Android (icono y micrófono). En el remoto quedan ramas `feature/*` y `fix/*` de trabajo: casi todas están fusionadas y las dos que no lo están (`feature/api` y `feature/api-desktop`) son instantáneas antiguas ya superadas por `main`. No hay ninguna integración pendiente.

| Carpeta | Contenido | Documento |
|---|---|---|
| `backend/` | API FastAPI por capas, pruebas, esquemas XSD, Dockerfile y README | [backend/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/backend/README.md) |
| `sql/` | Migraciones `001`–`016`, consultas objeto-relacionales, evidencias `EXPLAIN` y pruebas | [sql/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/sql/README.md) |
| `desktop/` | Cliente JavaFX 21, pruebas, recursos y README | [desktop/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/desktop/README.md) |
| `android/` | App Android nativa (Kotlin y Jetpack Compose), pruebas y README | [android/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/android/README.md) |
| `unity/` | Proyecto Unity 6 (URP) «La Sala de los Retratos» y README | [unity/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/unity/README.md) |
| `docker/` | Imagen y arranque de BaseX 11.9 | [docker/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docker/README.md) |
| `relay/` | Worker de Cloudflare y agente local del relevo público | [relay/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/relay/README.md) |
| `scripts/` | Arranque, relevo, tokens y prueba de extremo a extremo | [scripts/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/scripts/README.md) |
| `docs/` | Manuales, persistencia, decisiones, UML, API, proceso, defensa, decálogo y evidencias | [docs/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/README.md) |
| `openapi/` | Carpeta reservada; la copia real del esquema está en `docs/api/` | [docs/api/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/api/README.md) |
| `data/` | Datos locales generados (no versionados): `raw/potterdb`, `media`, `anr1`, `logs` | `docs/persistencia.md` |
| `media/` | Recursos de imagen del repositorio | — |
| `.github/workflows/` | `ci.yml` y `desktop.yml` | [docs/ci.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/ci.md) |
| `.githooks/` | Hooks `pre-commit`, `pre-push` y `commit-msg` | [docs/ci.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/ci.md) |

## Backend (`backend/`)

```text
backend/
├── app/
│   ├── main.py              arranque FastAPI
│   ├── api/                 deps, health y rutas v1
│   ├── core/                configuración, seguridad, errores, defensas, logging y rutas
│   ├── models/              pydantic: auth, csv, documento, personaje, errores…
│   ├── repositories/        PostgreSQL y BaseX
│   ├── services/            lógica de personajes, importación, CSV, XML, medios, copias, usuarios…
│   ├── cli/                 roles, narrativa, persistencia, purga, usuarios, cargar_snapshot
│   └── datos/               descripciones editoriales de la sala de Unity
├── schemas/anuario.xsd      validación de la ficha XML
├── tests/                   pytest con cobertura mínima del 85 %
└── Dockerfile
```

La API se organiza en routers → servicios → repositorios. No hay ORM: el SQL está escrito a mano en `repositories/postgres.py` y siempre usa parámetros.

## SQL (`sql/`)

- Migraciones numeradas e idempotentes `001`–`015` más `016_sesiones.sql` (tabla `sesion`). Se aplican con `sql/apply.sh` y se registran en la tabla `migracion` con su checksum.
- `016_permisos.sh` crea el rol limitado `coffi_api` que usa la API y retira permisos sobrantes.
- `queries/` contiene las consultas Q1–Q5 de §5.2 con sus evidencias `EXPLAIN`.
- `tests/test_schema.sh` levanta un PostgreSQL 16 temporal y prueba migraciones, restricciones, índices y consultas.

## Escritorio (`desktop/`)

```text
desktop/
├── src/main/java/com/dm2/anuario/desktop/
│   ├── Launcher / App       entrada y ciclo de vida JavaFX
│   ├── api/                 ApiClient, Json, ApiException
│   ├── config/              AppConfig (preferencias locales)
│   ├── i18n/                I18n y 12 idiomas
│   ├── model/               Character, CharacterPage, House, DocumentoXml, ImportReport, Usuario…
│   ├── log/                 RegistroCliente, JsonLogFormatter, FiltroSecretos
│   └── ui/                  controladores, vistas, informes, copias, accesibilidad
├── src/main/resources/      FXML, CSS, fuentes, informes JRXML y mensajes
└── src/test/java/           JUnit 5 + TestFX con Monocle headless
```

El JAR sombreado incluye JavaFX para Windows y Linux, las plantillas compiladas y las fuentes.

## Android (`android/`)

Proyecto Gradle con un único módulo `app`:

- `data/`: `AnuarioApi` (OkHttp), modelos, `TokenVault` (AES-GCM con Android Keystore), `SettingsStore` y almacenamiento de subidas pendientes.
- `media/`: `PortraitProcessor` (recorte 1:1, EXIF, reescalado y validación).
- `ui/`: `AppRoot`, `AppViewModel`, navegación, estados, componentes, pantallas y tema Material 3.
- `res/values` y `values-*`: textos en 12 idiomas.

## Unity (`unity/`)

- Escena única `Assets/_Anuario/Escenas/Sala.unity` y prefabs `MOD_*` por sala.
- `Scripts/`: Jugador, Magia, Interaccion, Juego, Ambiente, Api e Interfaz.
- `Editor/`: menú **Anuario** (preparar escena, comprobar apoyos, medir rendimiento, borrar progreso…).
- `Assets/_Anuario/Tests/EditMode`: pruebas de limpieza de textos y cifrado de la conexión.
- `Herramientas/`: scripts de generación retirados; la escena se trabaja a mano desde diciembre de 2026.
- Recursos con su origen y créditos en `Modelos/CREDITOS.txt`, `Audio/CREDITOS.txt` y `Texturas/`.

## Docker, relevo y scripts

- `docker/basex/`: Dockerfile y `compose.yaml` propios para desarrollar con BaseX fuera del Compose raíz.
- `relay/worker.js` y `relay/agent.js`: relevo HTTP sobre WebSocket.
- `scripts/arrancar-coffi.ps1`: levanta Docker, migraciones, API y agente del relevo; es idempotente.
- `scripts/desplegar-relay.sh`, `relay-coffi.ps1`, `reiniciar-relay.ps1`, `probar-token.sh`, `prueba-relay.sh` y `tunel-coffi.ps1` (alternativa por Quick Tunnel).

## Documentación y evidencias (`docs/`)

- `instalacion.md`, `uso.md`, `persistencia.md`, `decisiones.md`, `decalogo.md`, `proceso.md`, `defensa.md`, `javafx-codigo.md`, `ci.md`.
- `uml/`: 14 diagramas con fuente `.mmd`, imagen `.png` y `generar.sh`.
- `api/`: `openapi.json`, colección de Postman y `generar_coleccion.py`.
- `evidencias/`: `backend/` (prueba integrada), `android/` (capturas), `unity/` (capturas), `desktop/` (aceptación, accesibilidad, maquetación, medios, restaurar, log).
