# Arquitectura general

El sistema tiene tres clientes, una API propia y varias formas de persistencia. Solo la API habla con las bases de datos. Los clientes nunca leen ficheros del servidor ni se conectan a PostgreSQL o BaseX.

![Despliegue](https://raw.githubusercontent.com/dm2-ethazi/Reto3-Protocol-Coffi/main/docs/uml/01-despliegue.png)

## Piezas

| Pieza | Tecnología | Responsabilidad | Dónde |
|---|---|---|---|
| Backend y API | Python 3.12 y FastAPI | Autenticación, validación, normalización, escritura en la capa dueña, trazas y logs | `backend/` |
| PostgreSQL | PostgreSQL 16 | Verdad operativa: personajes, casas, medios, importaciones y sesiones | `sql/` y `compose.yaml` |
| BaseX | BaseX 11.9 | Ficha documental XML: nacimiento, muerte, familia, puestos, títulos y reseña | `docker/basex/` |
| Medios | Ficheros en `data/media` | Fotos y vídeos, con referencia y sha256 en PostgreSQL | `data/media` |
| CSV | Cálculo al pedirlo | Exportación e importación del catálogo en 23 columnas | `backend/` |
| Copia binaria | Formato propio ANR1 v2 | Copia fechada y verificable de tablas, XML y medios | `data/anr1` |
| Relevo | Cloudflare Worker y agente local | Publica la API por HTTPS sin abrir puertos del servidor | `relay/` |
| Escritorio | JavaFX 21 y JasperReports | Consulta, CRUD, capas, informes PDF, usuarios y copias | `desktop/` |
| Android | Kotlin, Jetpack Compose y CameraX | Consulta táctil, autorretrato, vídeo de 60 s y GPS | `android/` |
| Juego | Unity 6, URP e Input System | Escape room «La Sala de los Retratos» con retratos de la API | `unity/` |

![Componentes](https://raw.githubusercontent.com/dm2-ethazi/Reto3-Protocol-Coffi/main/docs/uml/02-componentes.png)

## Despliegue

Docker Compose levanta el servicio completo en la red interna `anuario-net`:

| Servicio | Imagen o construcción | Qué hace |
|---|---|---|
| `db` | `postgres:16-alpine` | Base operativa en el volumen `pgdata` |
| `basex` | `docker/basex` | BaseX 11.9 con la base `anuario` y la colección por casa |
| `migrator` | `postgres:16-alpine` | Aplica `sql/apply.sh`, `016_permisos.sh` y termina; es idempotente |
| `api` | `backend/Dockerfile` | API en `127.0.0.1:8000`; monta `./data` en `/app/data` |

Solo la API publica un puerto y solo en localhost. PostgreSQL (5432) y BaseX (8984, HTTP por la red interna) no salen al exterior.

Desde otros equipos se entra por el **relevo** de Cloudflare (`relay/`): un agente local abre un WebSocket saliente al puerto 443 del Worker y este le reenvía las peticiones con streaming, incluidas las subidas de vídeo por trozos y los `Range`/206. La red del centro bloquea el puerto que necesita Cloudflare Quick Tunnel (7844), por eso se eligió este relevo. El Worker añade `X-Coffi-IP` para que la API aplique cuotas por visitante cuando `API_CONFIAR_RELEVO=true`.

## Autenticación y permisos

- **Escritorio y Android** no llevan ningún token: se entra con usuario y contraseña. El servidor crea una sesión que caduca (12 horas, o 30 días si se marca «recordar» en Android) y solo guarda en PostgreSQL el SHA-256 de su token.
- **Unity** lleva un token cifrado de solo lectura. No puede modificar nada y se puede anular cambiando `API_TOKENS` en el servidor.
- Hay dos roles de cuenta: **básico** (consulta y edita personajes) y **administración** (además gestiona usuarios, importaciones, copias y mantenimiento).
- Las rutas públicas de servicio son `/health`, `/openapi.json` y `/docs` (la documentación interactiva se oculta ante cabeceras de reenvío salvo `API_DOCS_PUBLICAS=true`).

Los detalles están en [Seguridad](Seguridad) y en `backend/README.md`.

## Recorrido de una captura

Ejemplo con un autorretrato o un vídeo desde Android:

1. Android inicia sesión y envía el binario con `Authorization: Bearer`.
2. La petición entra por el relevo y llega a la `api`.
3. La API valida MIME real, tamaño, duración con `ffprobe` y confina la escritura a `data/media`.
4. Los bytes se escriben en `data/media`; los metadatos van a la tabla `medio` de PostgreSQL; la parte narrativa va a BaseX cuando corresponde; el CSV se calcula cuando se pide.
5. Los demás clientes ven el cambio en su siguiente consulta. El `request_id` de la respuesta enlaza con la línea del log.

## Recorrido de una importación

1. Descarga páginas de PotterDB (JSON original guardado con sha256 y fecha).
2. Limpia y normaliza nulos, espacios, Unicode y alias.
3. Descarta lo que no es alumnado o profesorado de Hogwarts.
4. Empareja por `potterdb_id` y, si no existe, por `slug`.
5. Escribe PostgreSQL en una transacción con `ON CONFLICT`, respetando los campos marcados en `campos_editados`.
6. Genera el documento XML en BaseX (colección de su casa, validado con XSD) salvo los campos marcados en BaseX.
7. Añade retrato si falta y la descripción editorial de los personajes de la sala de Unity si está vacía.

Si BaseX falla durante la importación directa, la respuesta es `503 BASEX_UNAVAILABLE` y no se aplica nada a medias; para lo que ocurre por fuera de la API existe `POST /persistence/run` con los modos `verify`, `reconcile` y `rebuild`.

## Un dueño por dato

Cada almacén manda sobre sus campos para no tener copias que sincronizar. La tabla completa está en [Base de datos](Base-de-datos) y en `docs/persistencia.md`.

![Recorrido del dato](https://raw.githubusercontent.com/dm2-ethazi/Reto3-Protocol-Coffi/main/docs/uml/14-actividad-flujo-dato.png)

## Código y despliegue de cada cliente

- **Escritorio:** fat JAR con JavaFX para Windows y Linux, vistas FXML, CSS propio, informes JasperReports y pruebas JUnit/TestFX con Monocle. Ver `docs/javafx-codigo.md`.
- **Android:** una actividad Compose con estado en ViewModel, cliente OkHttp, token de sesión cifrado en Android Keystore y subida reanudable de vídeo.
- **Unity:** escena `Sala.unity` con prefabs por sala, scripts por tema, Input System para teclado, ratón y mando, y conexión de solo lectura a la API con caché de retratos.
