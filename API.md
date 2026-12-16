# Uso de la API

## Direcciones

| Entorno | Dirección |
|---|---|
| Local | `http://127.0.0.1:8000/api/v1` |
| Pública (relevo) | `https://coffi-relay.coffi-anuario.workers.dev/api/v1` |
| Salud | `GET /health` (fuera de `/api/v1`) |
| Documentación interactiva | `GET /docs` |
| Esquema OpenAPI | `GET /openapi.json` |

`/health`, `/docs` y `/openapi.json` son públicas y de solo lectura. El resto de rutas de negocio exige token.

## Autenticación y permisos

Todas las rutas de negocio piden la cabecera:

```http
Authorization: Bearer <token>
```

- **Tokens por cliente (`API_TOKENS`)**: hay un token para `android`, otro para `desktop` y otro para `unity`. Se puede revocar uno sin afectar a los demás. `scripts/probar-token.sh` comprueba los tokens contra la API local y la URL pública.
- **Permisos (`API_SCOPES`)**: `read` (consultas), `write` (altas, cambios, subidas y borrados de medios) y `admin` (importaciones, snapshots, `/persistence/run` y gestión de usuarios). Unity está configurado solo con `read`; si intenta escribir recibe `403 FORBIDDEN`. Un cliente que no aparezca en `API_SCOPES` conserva los tres permisos.
- **Usuarios con contraseña**: la tabla `usuario` (migración `013`) guarda cuentas con contraseña PBKDF2, token fijo y rol `admin` o `basico`. `POST /api/v1/auth/token` canjea usuario y contraseña por token, rol y permisos. Las rutas `/api/v1/auth/users` (solo `admin`) listan, crean, cambian contraseña o rol, activan o desactivan, rotan el token y borran cuentas. El contrato §2.4 deja fuera las cuentas con contraseña: es una extensión para el escritorio. Android y Unity siguen usando `API_TOKENS`. La primera vez que arranca la API sin usuarios se crea `admin` con contraseña `admln`: cámbiala.

Defensas contra el abuso:

| Defensa | Valor por defecto | Respuesta |
|---|---|---|
| Peticiones por cliente autenticado | 600 por minuto | `429 RATE_LIMITED` con `Retry-After` |
| Peticiones por IP sin token | 120 por minuto | `429 RATE_LIMITED` con `Retry-After` |
| Canjes de `/auth/token` por IP | 10 por minuto | `429 RATE_LIMITED` |
| Cuerpo en rutas JSON | 1 MB | `413 PAYLOAD_TOO_LARGE` |
| Cuerpo en rutas de medios | 16 MB | `413 PAYLOAD_TOO_LARGE` |

Variables: `API_RATE_LIMIT_REQUESTS`, `API_RATE_LIMIT_ANONYMOUS`, `API_RATE_LIMIT_AUTH_REQUESTS`, `API_RATE_LIMIT_WINDOW_S`, `API_MAX_BODY_BYTES` y `API_MAX_BODY_MEDIA_BYTES`. `/health` no gasta cuota. La cuota es por proceso.

## Listados, búsqueda y paginación

- Los listados usan `page` y `size`. Por defecto `page=1` y `size=25`; el máximo es 100. La respuesta es `{items, page, size, total}`. `size=101` o más devuelve `400 VALIDATION_ERROR`. Para recorrer todo el catálogo se piden las páginas de `1` a `ceil(total / size)`.
- `GET /characters?q=` busca por palabra o prefijo de palabra en el nombre y en los alias. No distingue mayúsculas ni tildes. `%`, `_` y las comillas no actúan como comodines. Exige que aparezcan todos los términos. El `slug` queda fuera de la búsqueda. Ordena primero coincidencia exacta del nombre, luego prefijo del nombre, después palabra del nombre y al final alias.
- `role` admite `alumnado` y `profesorado` (y sinónimos como `estudiante` o `profesor`). Un rol fuera del anuario devuelve `400 VALIDATION_ERROR`.
- `sort` ordena por columnas del listado (por defecto `nombre`).
- Los personajes sin casa tienen `casa` `NULL` y se muestran como «Sin casa». El filtro por casa los excluye.
- El listado no publica el `id` interno: los clientes usan `slug`. El CSV de 23 columnas sí conserva `id`.
- `GET /characters` y `GET /houses` usan la regla de `f_nombre_propio()`: los nombres descriptivos de la fuente («Gryffindor fifth-year who congratulated Harry Potter») no son nombres de personaje y no salen en el listado ni en la búsqueda. Siguen en la base relacional, en el CSV y en el detalle por slug.
- `GET /characters` devuelve `retrato_url` y `video_url` absolutas. El binario exige el mismo token Bearer que el resto de la API.

## Formato de errores

Todos los errores devuelven:

```json
{
  "code": "CHARACTER_NOT_FOUND",
  "message": "El personaje no existe",
  "request_id": "0f1c2e3d4a5b"
}
```

Los clientes deciden qué mostrar por `code` y enseñan también el `request_id`. `message` nunca incluye tokens, contraseñas ni rutas internas.

| Código | HTTP | Cuándo ocurre |
|---|---|---|
| `UNAUTHORIZED` | 401 | Falta el token, es incorrecto o el cliente está revocado. |
| `FORBIDDEN` | 403 | El cliente no tiene el permiso necesario (por ejemplo, Unity intentando escribir). |
| `VALIDATION_ERROR` | 400 | Campo obligatorio ausente, tipo incorrecto o valor fuera de dominio. |
| `QUERY_NOT_ALLOWED` | 400 | Consulta XML fuera del catálogo Q1–Q6 o sin parámetros. |
| `LOCATION_OUT_OF_RANGE` | 400 | Latitud fuera de [-90, 90] o longitud fuera de [-180, 180]. |
| `CHARACTER_NOT_FOUND` / `HOUSE_NOT_FOUND` | 404 | El slug o la casa no existen en la capa consultada. |
| `MEDIA_NOT_FOUND` | 404 | No hay retrato o vídeo para ese slug y tipo. |
| `SNAPSHOT_NOT_FOUND` | 404 | Identificador de snapshot inválido o inexistente. |
| `SLUG_ALREADY_EXISTS` | 409 | Alta con un slug repetido. |
| `IMPORT_IN_PROGRESS` | 409 | Ya hay una importación en curso. |
| `SNAPSHOT_IN_PROGRESS` | 409 | Ya hay un snapshot en curso. |
| `LAYER_READ_ONLY` | 409 | Escritura sobre una capa de solo lectura. |
| `XML_FIELD_READ_ONLY` | 409 | Intento de cambiar nombre, alias, casa u otra clave de solo lectura en el XML. |
| `SOURCE_NOT_IMPORTED` | 409 | Se pide restaurar un campo y no hay importación previa de PotterDB (rama `feature/api-desktop`). |
| `PERSISTENCE_INCOMPLETE` | 409 | `rebuild` sin filas de PostgreSQL o con el maestro incompleto. |
| `DB_INTEGRITY_ERROR` | 409 | Violación de clave foránea o de CHECK. |
| `RATE_LIMITED` | 429 | Se superó la cuota de peticiones. Incluye `Retry-After`. |
| `PAYLOAD_TOO_LARGE` | 413 | El cuerpo supera el límite de la ruta. |
| `MEDIA_TOO_LARGE` | 413 | Retrato de más de 8 MB o vídeo final de más de 64 MB. El original se sube por trozos hasta 200 MB. |
| `MEDIA_TYPE_UNSUPPORTED` | 415 | El MIME real no está permitido (se mira el contenido, no la extensión). |
| `XML_VALIDATION_FAILED` | 422 | El XML no valida contra el XSD. |
| `VIDEO_TOO_LONG` / `VIDEO_UNREADABLE` | 422 | Más de 60 s o fichero ilegible según `ffprobe`. |
| `BINARY_CORRUPTED` | 422 | CRC32 o cabecera ANR1 inválidos. |
| `POTTERDB_UNAVAILABLE` | 502 | PotterDB no responde o devuelve un JSON inesperado. |
| `XML_UPDATE_FAILED` / `INTERNAL_ERROR` | 500 | La modificación XQuery no persiste o hay un fallo inesperado. |
| `BASEX_UNAVAILABLE` | 503 | BaseX no responde; la operación no se aplica. |

## Rutas

La columna **Permiso** indica el permiso mínimo cuando no basta con estar autenticado. Las rutas marcadas con `feature/api-desktop` están en esa rama y todavía no están en `develop`.

### Salud y autenticación

| Método | Ruta | Permiso | Qué hace |
|---|---|---|---|
| GET | `/health` | Público | `{estado, version, capas}`. Comprueba de verdad PostgreSQL, BaseX, medios y las capas JSON, CSV y relacional. |
| GET | `/docs` | Público | Documentación interactiva (OpenAPI). |
| GET | `/openapi.json` | Público | Esquema OpenAPI. |
| POST | `/api/v1/auth/token` | Público (con límite) | Cuerpo `{usuario, password}`. Devuelve `{token, cliente, rol, scopes}`. |
| GET | `/api/v1/auth/users` | `admin` | Lista las cuentas sin contraseña ni token. |
| POST | `/api/v1/auth/users` | `admin` | Crea una cuenta `{usuario, password, rol}`. Devuelve el token fijo una sola vez. |
| PATCH | `/api/v1/auth/users/{usuario}` | `admin` | Cambia `password`, `rol` o `activo` (todo opcional). |
| POST | `/api/v1/auth/users/{usuario}/token` | `admin` | Rota el token fijo y lo devuelve una vez. |
| DELETE | `/api/v1/auth/users/{usuario}` | `admin` | Borra la cuenta y deja su token sin valor. |

### Personajes, casas y medios

| Método | Ruta | Qué hace |
|---|---|---|
| GET | `/api/v1/characters?q,house,role,page,size,sort` | Lista paginada desde PostgreSQL. |
| GET | `/api/v1/characters/{slug}` | Ficha completa: casa, rol, varita, alias, medios y ubicación. En `feature/api-desktop` incluye `campos_editados` (marcas de PostgreSQL) y `campos_editados_xml` (marcas del documento; `null` si BaseX no responde). |
| POST | `/api/v1/characters` | Alta. Responde `201` con `Location`; `409 SLUG_ALREADY_EXISTS` si el slug existe. |
| PATCH | `/api/v1/characters/{slug}` | Modifica campos y anota en `campos_editados` los campos de fuente tocados. `404` si no existe. |
| POST | `/api/v1/characters/{slug}/restore-source` | (`feature/api-desktop`) Cuerpo `{"campos": ["nombre", "familia"]}`. Quita la marca en el almacén dueño de cada campo y vuelve a aplicar el valor de la última importación. Responde `{restaurados: {postgres, xml}, omitidos, personaje}`. Es todo o nada: si BaseX falla, no se confirma PostgreSQL. |
| DELETE | `/api/v1/characters/{slug}` | `204`. Deja lápida (`borrado_en`) y limpia el documento y los medios. |
| GET | `/api/v1/houses` | Casas con su número de personajes. |
| GET | `/api/v1/characters/{slug}/trace` | Presencia y checksum del personaje en PostgreSQL, BaseX y ANR1. |
| PUT | `/api/v1/characters/{slug}/portrait` | Sube el retrato (binario JPEG/PNG/WebP; máximo 8 MB). Responde `{sha256, ancho, alto}`. `413` o `415` si no vale. |
| PUT | `/api/v1/characters/{slug}/video` | Sube el vídeo final (MP4/H.264, hasta 60 s y 64 MB). Responde `{duracion_s, sha256}`. `422 VIDEO_TOO_LONG` si dura más. |
| PUT | `/api/v1/characters/{slug}/location` | Guarda la ubicación muggle `{latitud, longitud, nombre_lugar}`. `400` fuera de rango. |
| GET | `/api/v1/characters/{slug}/media/{tipo}` | Sirve el binario desde `data/media` con `Range` y `ETag`. `tipo` es `retrato` o `video`. |
| DELETE | `/api/v1/characters/{slug}/media/{tipo}` | Borra el retrato o el vídeo del personaje. |

### Subida de vídeo por trozos

| Método | Ruta | Qué hace |
|---|---|---|
| POST | `/api/v1/uploads` | Abre una sesión reanudable. Responde `201 {subida_id, chunk_size}` (trozos de 5 MB). |
| GET | `/api/v1/uploads/{subida_id}` | Estado de la sesión y siguiente desplazamiento. |
| PUT | `/api/v1/uploads/{subida_id}?offset=N` | Envía el siguiente trozo. Un hueco devuelve `400` para reanudar. |
| DELETE | `/api/v1/uploads/{subida_id}` | Cancela la sesión. |

### Capas de persistencia: XML y binaria

| Método | Ruta | Qué hace |
|---|---|---|
| GET | `/api/v1/sources/xml/characters` | Lista las claves de los documentos XML. |
| GET | `/api/v1/sources/xml/characters/{slug}` | Devuelve el documento XML del personaje. |
| POST / PUT / DELETE | `/api/v1/sources/xml/characters[/{slug}]` | Alta, edición y borrado del documento (Q6) en BaseX. Solo se escriben los seis campos documentales: `resena`, `nacimiento`, `muerte`, `familia`, `puestos` y `titulos`. `nombre`, alias y casa devuelven `409 XML_FIELD_READ_ONLY`. |
| POST | `/api/v1/sources/xml/query` | Ejecuta una consulta permitida del catálogo Q1–Q6. Cuerpo `{"query": "Q1", "variables": {"casa": "Gryffindor"}}`. Nunca se envía XQuery libre. |
| GET | `/api/v1/sources/binary/characters` | Lista los medios publicados. |
| GET | `/api/v1/sources/binary/characters/{slug}` | Medios de un personaje. |
| PUT | `/api/v1/sources/binary/characters/{slug}` | Publica una subida ya recibida por `/uploads`. |
| DELETE | `/api/v1/sources/binary/characters/{slug}` | Borra un medio. |

### Capas de solo lectura: JSON, CSV y relacional (`feature/api-desktop`)

Estas rutas existen en `feature/api-desktop`. En `develop` el JSON se lee en `data/raw/potterdb`, el CSV en `/exports/csv/characters` y el relacional en `/characters`.

| Método | Ruta | Qué hace |
|---|---|---|
| GET | `/api/v1/sources/json/characters?page&size` | Recursos de la evidencia JSON de PotterDB, en el orden de las páginas guardadas. |
| GET | `/api/v1/sources/json/characters/{slug}` | Recurso JSON de un personaje. Si hay fila en PostgreSQL, usa su `potterdb_id`. |
| GET | `/api/v1/sources/csv/characters` | Proyección CSV de 23 columnas, en streaming y sin cabecera de adjunto. |
| GET | `/api/v1/sources/csv/characters/{slug}` | Cabecera y fila CSV de un personaje. |
| GET | `/api/v1/sources/relational/characters?page&size` | Filas de la tabla `personaje` paginadas, lápidas incluidas. |
| GET | `/api/v1/sources/relational/characters/{slug}` | Fila de un personaje con sus tipos compuestos. |
| POST / PUT / PATCH / DELETE | `/api/v1/sources/{json,csv,relational}/...` | Devuelve `409 LAYER_READ_ONLY`: son capas de solo lectura. |

### Importación, CSV, snapshots y mantenimiento

| Método | Ruta | Qué hace |
|---|---|---|
| POST | `/api/v1/imports` | `202 {import_id}`. Inicia la importación de PotterDB en segundo plano. `409 IMPORT_IN_PROGRESS` si ya hay una. |
| GET | `/api/v1/imports?page=1&size=25` | (`feature/api-desktop`) Lista de importaciones, la más reciente primero, con el desglose de conservados por almacén. |
| GET | `/api/v1/imports/{import_id}` | Estado e informe: páginas, altas, actualizaciones, conservados por edición, descartes, lápidas y duración. |
| POST | `/api/v1/imports/csv?modo=empty\|merge\|dry-run` | Importa un CSV de 23 columnas. Valida antes de escribir y hace rollback completo si una fila falla. |
| GET | `/api/v1/exports/csv/characters` | Descarga el CSV de `personaje` en streaming (23 columnas, UTF-8 sin BOM, RFC 4180 y `\N` para `NULL`). Incluye `Content-Disposition`. |
| POST | `/api/v1/snapshots` | Exporta o restaura ANR1 v2. Cuerpo `{"modo": "export", "incluir_medios": false}` o `{"modo": "restore", "snapshot_id": "..."}`. Responde `202 {snapshot_id, modo}`. |
| POST | `/api/v1/persistence/run` | Cuerpo `{"modo": "verify" \| "reconcile" \| "rebuild"}`. Responde `202 {run_id, modo}`. |
| GET | `/api/v1/persistence/run/{run_id}` | Estado y resultado de la ejecución. |

Columnas del CSV de personajes:

```text
id, slug, nombre, nombre_original, casa, rol, descripcion, vivo, alias, varita,
ubicacion, retrato_ref, video_ref, video_duracion_s, import_id, actualizado_en,
row_hash, borrado_en, campos_editados, potterdb_id, especie, genero, patronus
```

Los tipos compuestos y arrays viajan como JSON; los nulos, como `\N`.

## Consultas XML permitidas (Q1–Q6)

| Consulta | Qué hace |
|---|---|
| Q1 | Personajes de una casa: filtra y ordena sobre la colección `anuario/<casa>`. |
| Q2 | Búsqueda por nombre o alias con estructura variable. |
| Q3 | Recuento por casa con `count(collection(...))`. |
| Q4 | Modificación persistente de un campo documental (`resena`, `familia`, `puestos`, `titulos`, `nacimiento` o `muerte`) con su marca en `control` y relectura. |
| Q5 | Validación del documento contra el XSD en el servidor. |
| Q6 | Borrado del documento y comprobación. |

Las consultas se ejecutan con variables externas. Un identificador fuera del catálogo devuelve `400 QUERY_NOT_ALLOWED` sin ejecutar XQuery libre.

## Ejemplos con `curl`

```bash
# Salud (no pide token)
curl http://127.0.0.1:8000/health

# Login de un usuario del escritorio
curl -X POST http://127.0.0.1:8000/api/v1/auth/token \
  -H "Content-Type: application/json" \
  -d '{"usuario": "admin", "password": "<contraseña>"}'

# Listado filtrado y paginado
curl -H "Authorization: Bearer $TOKEN" \
  "http://127.0.0.1:8000/api/v1/characters?q=harry&house=Gryffindor&page=1&size=25"

# Traza de un personaje en las capas
curl -H "Authorization: Bearer $TOKEN" \
  http://127.0.0.1:8000/api/v1/characters/harry-potter/trace

# Descargar el CSV
curl -H "Authorization: Bearer $TOKEN" -OJ \
  http://127.0.0.1:8000/api/v1/exports/csv/characters

# Importar desde PotterDB
curl -X POST -H "Authorization: Bearer $TOKEN" \
  http://127.0.0.1:8000/api/v1/imports

# Consulta XML Q1
curl -X POST -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"query": "Q1", "variables": {"casa": "Gryffindor"}}' \
  http://127.0.0.1:8000/api/v1/sources/xml/query

# Exportar un snapshot sin medios
curl -X POST -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"modo": "export", "incluir_medios": false}' \
  http://127.0.0.1:8000/api/v1/snapshots

# Verificar la coherencia de las capas
curl -X POST -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"modo": "verify"}' \
  http://127.0.0.1:8000/api/v1/persistence/run

# Restaurar campos editados desde PotterDB (feature/api-desktop)
curl -X POST -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"campos": ["nombre", "familia"]}' \
  http://127.0.0.1:8000/api/v1/characters/harry-potter/restore-source
```

En PowerShell los ejemplos se adaptan cambiando `\` por el carácter de continuación de PowerShell o escribiendo todo en una línea.

## Documentación de la API

- La API publica el esquema en `/openapi.json` y la documentación interactiva en `/docs`. Ambas viajan también por el relevo o el túnel.
- El contrato pide guardar en `docs/api/` una copia de `openapi.json` y una colección de peticiones. La carpeta `openapi/` del repositorio está reservada para ello y está pendiente.

Volver al [índice de la wiki](Home).
