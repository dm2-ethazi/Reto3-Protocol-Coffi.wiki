# Base de datos

## Resumen

El sistema tiene cinco formas de persistencia más los medios y los logs. Cada una tiene un papel distinto y un dueño claro:

| Formato | Qué guarda | Para qué sirve | Límite |
|---|---|---|---|
| JSON | Página cruda de PotterDB con su sha256 y fecha | Reimportar sin red y probar que el origen no se pierde | Solo crece; lo escribe el importador |
| CSV | 23 columnas de `personaje` | Revisar en hoja de cálculo, importar y exportar | UTF-8 sin BOM, RFC 4180, `\N` para `NULL` |
| XML en BaseX | Ficha documental y control de edición | Consultar con XPath/XQuery, modificar y validar con XSD | Solo seis campos documentales |
| PostgreSQL | Identidad, relaciones, marcas y metadatos de medios | Verdad operativa; es la base para el CSV | Sin ORM |
| Medios | Bytes JPEG/PNG y MP4 en `data/media` | Servir con `Range` y `ETag` | Retrato 8 MB; vídeo 60 s y 64 MB final |
| ANR1 v2 | Snapshot completo del anuario con CRC32 y sha256 | Exportar, verificar y restaurar sin red | Medios opcionales (`incluir_medios: false`) |

El PDF y los logs no son almacenes de datos: el PDF es una salida de JasperReports que no se guarda en el servidor y los logs son la evidencia de ejecución.

## PostgreSQL 16 (objeto-relacional)

PostgreSQL es la verdad operativa. No hay ORM: el acceso usa SQL explícito con `psycopg` desde `backend/app/repositories/postgres.py`. Las migraciones están en `sql/` y se aplican con `sql/apply.sh` o con el servicio `migrator` de Compose. Son idempotentes: se registran en la tabla `migracion` con su versión, nombre, checksum y fecha.

### Tipos y mecanismos objeto-relacionales

| Mecanismo | Definición | Uso |
|---|---|---|
| `TIPO_UBICACION` | Tipo compuesto con `latitud`, `longitud` y `nombre_lugar` | Viaja con el personaje sin `JOIN`. Un CHECK (`personaje_ubicacion_completa`) exige latitud en [-90, 90], longitud en [-180, 180] y nombre no vacío si hay ubicación. |
| `TIPO_VARITA` | Tipo compuesto con `madera`, `nucleo` y `longitud_cm` | La varita no existe sin su dueño; evita una tabla con clave foránea 1:N. |
| `alias` | `TEXT[]` | Lista de alias. Índice GIN para buscar por contención (`alias @> ARRAY[...]`). |
| `campos_editados` | `JSONB` | Lista de columnas de fuente que una persona ha editado. La importación no pisa esos campos. |
| Índice de expresión | Sobre `(ubicacion).nombre_lugar` | Permite filtrar por lugar sin `JOIN`. |
| Índice de trigramas | `f_busqueda()` de la migración `008` | Búsqueda por palabra o prefijo sin distinguir mayúsculas ni tildes. |

Por qué objeto-relacional y no solo relacional:

- La ubicación muggle sería en relacional tres columnas o una tabla con `JOIN`. Con `TIPO_UBICACION` viaja en la fila y la igualdad del compuesto se resuelve con una sola condición (`ubicacion = ROW(...)::tipo_ubicacion`).
- La integridad del grupo se valida con un CHECK: no hay ubicaciones a medias.
- Los alias siempre se leen con el personaje; en lugar de una tabla `alias` con `JOIN`, van en un array con índice GIN.
- La varita es un atributo del personaje, no una entidad independiente.

Coste asumido: si un lugar se compartiera o cambiara por sí solo, se volvería a una tabla normalizada. Los planes de ejecución de `sql/explain/` demuestran que las consultas usan los índices.

### Tablas

| Tabla | Contenido principal |
|---|---|
| `personaje` | 23 columnas: `id`, `slug` único, `potterdb_id` único, `nombre`, `nombre_original`, `especie`, `genero`, `casa` (FK), `rol`, `descripcion`, `patronus`, `vivo`, `alias` (`TEXT[]`), `varita` (`TIPO_VARITA`), `ubicacion` (`TIPO_UBICACION`), `retrato_ref`, `video_ref`, `video_duracion_s` (CHECK 1–60), `import_id`, `actualizado_en`, `row_hash`, `borrado_en`, `campos_editados` (`JSONB`). La migración `013` añade además `varitas` (texto con todas las varitas). |
| `casa` | Las cuatro casas. Un personaje sin casa tiene `casa` `NULL`; no hay fila comodín. La FK impide borrar una casa con personajes. |
| `importacion` | Informe de cada pasada de PotterDB: fechas, páginas, altas, actualizaciones, descartes, lápidas, duración y estado. Un solo registro `en_curso` a la vez. La migración `014` (`feature/api-desktop`) añade `conservados_relational` y `conservados_xml` como desglose de `conservados_por_edicion`. |
| `medio` | Metadatos de retratos y vídeos: `slug`, tipo, MIME, bytes, sha256, ancho, alto, duración, origen, estado, ruta, póster, códec y bitrate. `UNIQUE (slug, tipo)`. No guarda offset ni CRC: eso vive en el índice ANR1. |
| `usuario` | Cuentas del escritorio: `usuario`, `usuario_normalizado` único, `password_hash` (PBKDF2), `token` único, `rol` (`admin` o `basico`), `activo`, fechas. |
| `migracion` | Registro de migraciones aplicadas y su checksum. |

Reglas de integridad:

- Clave primaria, `UNIQUE` en `slug`, `potterdb_id` y `(slug, tipo)` en `medio`, claves foráneas a `casa` e `importacion` y CHECK de ubicación, duración y contadores no negativos.
- `potterdb_id` y `slug` no compiten: `potterdb_id` es la identidad de la fuente (sobrevive a un cambio de slug) y `slug` es la clave natural local que usan las rutas, el documento XML y el índice ANR1. La reimportación empareja por `potterdb_id` y, si no existe, por `slug`.
- `row_hash` se recalcula en cada escritura con los campos de fuente. Una edición local no parece un cambio de PotterDB.
- `borrado_en` distinto de `NULL` es una lápida: el personaje está borrado y no resucita al reimportar.
- `descripcion` es editorial: PotterDB no la trae y la importación no la toca.
- No hay tabla de procedencia: la propiedad es por campo y por almacén.

### Migraciones

| Fichero | Contenido |
|---|---|
| `001_tipos.sql` | `tipo_ubicacion` y `tipo_varita`. |
| `002_casas.sql` | `casa` y semilla de las cuatro casas. |
| `003_importacion.sql` | `importacion`. |
| `004_personaje.sql` | `personaje`, CHECK e índices. |
| `005_medio.sql` | `medio`. |
| `006_potterdb_identidad.sql` | `potterdb_id` único, `especie`, `genero`, `patronus` y más columnas de `medio`. |
| `007_importacion_cerrojo.sql` | Un solo `en_curso` en `importacion`. |
| `008_busqueda.sql` | `f_busqueda()` e índice de trigramas. |
| `009_busqueda_alias.sql` | Alias sin notas ni nombres prestados. |
| `010_busqueda_nombre_propio.sql` | `f_nombre_propio()` y `f_busqueda_nombre()`. |
| `011_listado_personajes.sql` | El listado y `/houses` usan `f_nombre_propio()`. |
| `012_topes_listas.sql` | Recorta `alias` a tres. |
| `013_anuario_usuarios.sql` | `personaje.varitas` y tabla `usuario`. |
| `014_importacion_conservados_almacen.sql` | En `feature/api-desktop`: `conservados_relational` y `conservados_xml` en `importacion`. |

### Consultas objeto-relacionales

| Fichero (`sql/queries/`) | Mecanismo |
|---|---|
| `01_vitoria_gasteiz.sql` | Proyecta `(ubicacion).nombre_lugar` y filtra por el índice de expresión. |
| `02_alias_gin.sql` | Contención de array con índice GIN. |
| `03_ubicacion_exacta.sql` | Igualdad del compuesto como una sola unidad. |
| `04_sustituir_ubicacion.sql` | Sustituye el compuesto entero y devuelve el lugar (ruta que usa Android). |
| `05_renombrar_lugar.sql` | Recompone el compuesto conservando latitud y longitud. |

Los planes que demuestran el uso de índices están en `sql/explain/`. La prueba `sql/tests/test_schema.sh` valida el esquema y los planes.

### Copias de seguridad

- Los datos viven en los volúmenes `pgdata` y `basexdata` y en la carpeta `data/`.
- El contrato documenta `pg_dump` como copia de seguridad manual; no es automática.
- El snapshot ANR1 v2 sirve para exportar y restaurar el anuario completo, y el `verify` de mantenimiento detecta incoherencias.

## BaseX 11 y la ficha documental

- Un documento por personaje en la colección de su casa: `anuario/<casa>/<slug>.xml`. La casa es la ruta, no un elemento del documento. Los personajes sin casa van en `anuario/sin-casa`.
- El XSD (`backend/schemas/anuario.xsd`) valida la estructura: slug en minúsculas y guiones, `potterdb-id` e `import-id` como UUID, textos de una línea, reseña de 1 a 4000 caracteres, como mucho 3 alias, 5 familiares y 3 puestos, alias sin duplicados y un elemento `control` obligatorio.
- El documento guarda solo lo documental: `nacimiento`, `muerte`, `familia`, `puestos`, `titulos` y `resena`. Los atributos `@slug`, `@potterdb-id`, `@import-id` y `@actualizado-en` y los elementos `nombre` y `alias` son claves copiadas para consultar.
- En el elemento `control` se marca cada campo editado a mano (`<campo nombre="familia" editado="true" actualizado-en="..."/>`). `resena` no se marca porque siempre es local.
- La validación se hace en el servidor, en la misma consulta que escribe. Si no valida, no se guarda nada y la API responde `422 XML_VALIDATION_FAILED`.
- El backend entra por la API REST de BaseX en el puerto 8984 dentro de la red interna. Ningún cliente entra directamente. Todas las consultas usan variables externas: nunca se concatena texto del cliente en XQuery.
- Al cambiar la casa de un personaje, el documento se mueve de colección en la misma petición.

Consultas permitidas (catálogo Q1–Q6):

| Consulta | Qué hace |
|---|---|
| Q1 | Personajes de una casa. |
| Q2 | Búsqueda por nombre o alias. |
| Q3 | Recuento por casa. |
| Q4 | Modificación persistente de un campo documental con su marca en `control` y relectura. |
| Q5 | Validación con XSD en el servidor. |
| Q6 | Borrado del documento y comprobación. |

El escritorio, en la pantalla **Capas**, lanza estas consultas con `POST /api/v1/sources/xml/query` y solo con el identificador y sus parámetros. El cambio de Q4 debe seguir ahí después de reiniciar BaseX.

## CSV de 23 columnas

- `GET /api/v1/exports/csv/characters` genera el CSV en streaming desde PostgreSQL. No se guarda en disco ni hay caché que se pueda desfasar. En `feature/api-desktop` también se lee en `/sources/csv/characters`.
- Cabecera obligatoria: `id, slug, nombre, nombre_original, casa, rol, descripcion, vivo, alias, varita, ubicacion, retrato_ref, video_ref, video_duracion_s, import_id, actualizado_en, row_hash, borrado_en, campos_editados, potterdb_id, especie, genero, patronus`.
- Codificación UTF-8 sin BOM, separador coma, reglas RFC 4180 y `\N` para `NULL`. Aliases, varita, ubicación y `campos_editados` viajan como JSON para que una coma, una comilla o un salto de línea no rompan el campo.
- `POST /api/v1/imports/csv?modo=empty|merge|dry-run`:
  - Valida todo el fichero antes de escribir. Si una fila falla, devuelve `400 VALIDATION_ERROR` con el número de fila y no escribe nada.
  - `merge` empareja por `slug` y, si no hay, por `potterdb_id`. Respeta `campos_editados` y cuenta `conservados_por_edicion`. Una fila con el mismo `row_hash` cuenta como `sin_cambios`.
  - `empty` vacía `personaje` (también las lápidas) antes de cargar.
  - `dry-run` ejecuta la carga y revierte la transacción.
- La prueba de ida y vuelta exporta, importa y comprueba que `row_hash` no cambia.

## Medios (retratos y vídeos)

- Decisión: ficheros en `data/media` con metadatos en la tabla `medio`. Se descartó guardar BLOB en PostgreSQL porque hincha la base y complica servir vídeo por tramos. Un almacén de objetos queda como evolución para mucha más escala.
- Retrato: JPEG, PNG o WebP de hasta 8 MB; se valida el MIME real por el contenido y se reescala en el servidor. El nombre del fichero lo genera el servidor y la escritura queda confinada a `data/media`.
- Vídeo: MP4/H.264 de hasta 60 s y 200 MB de original; el servidor lo transcodifica a H.264/AAC 1080p y 4 Mbps, con máximo de 64 MB final. La duración se valida en el cliente y otra vez en el servidor con `ffprobe`; más de 60 s devuelve `422 VIDEO_TOO_LONG`.
- Subida reanudable: `POST /uploads` abre la sesión, se envían trozos de 5 MB con `PUT /uploads/{id}?offset=N` y se cierra con `PUT /characters/{slug}/video` o `POST /sources/binary`.
- Escritura atómica: se escribe un temporal, se valida, se calcula sha256 y se publica con `os.replace`. Después se actualiza la fila de `medio`. Si falla la fila, `verify` detecta el huérfano.
- `GET /characters/{slug}/media/{tipo}` sirve el binario con `Range` y `ETag` para empezar a reproducir antes de descargar todo el vídeo.

## Snapshot binario ANR1 v2

ANR1 v2 no es el almacén diario: empaqueta el anuario completo en un fichero para exportar, verificar y restaurar sin red. Si el snapshot y la base discrepan, manda la base y el snapshot se regenera.

- Ruta: `data/anr1/<snapshot_id>.anr`.
- Cabecera de 32 bytes en big-endian: `magic` (`ANR1`), `version` (2), `flags` (bit 0: incluye medios), `record_count`, `index_offset`, `manifest_offset` y `crc_header`.
- Contenido: manifiesto JSON, un CSV por tabla (`casa`, `importacion`, `personaje`, `medio`), los XML de BaseX y los medios de `data/media` (opcionales con `incluir_medios: false`).
- Índice ordenado por ruta: cada entrada lleva ruta, tipo, offset, longitud, CRC32 y sha256; al final, CRC32 del índice. `sha256_conjunto` en el manifiesto cubre el conjunto.
- Escritura con un solo escritor (cerrojo de fichero y de hilo), fichero temporal y `os.replace`. Un segundo snapshot simultáneo recibe `409 SNAPSHOT_IN_PROGRESS`.
- Lectura: se comprueban cabecera, índice y que cada entrada cae dentro del fichero antes de leer datos. Cada entrada se verifica entera antes de entregar su primer byte. Un byte alterado da `422 BINARY_CORRUPTED` con el nombre de la entrada.
- Restauración: `POST /api/v1/snapshots` con `{"modo": "restore", "snapshot_id": "..."}` verifica todo y extrae en `data/restored/<id>/`; cada ruta se confina a ese directorio y se rechazan rutas absolutas, `..`, barras invertidas y enlaces simbólicos.

## JSON de origen (evidencia de PotterDB)

- Cada página de PotterDB se guarda tal cual llega en `data/raw/potterdb/<import_id>/pagina-NNNN.json`, con su sha256 y su fecha. Nada se sobrescribe.
- `data/raw/potterdb/indice.json` apunta a la última copia conocida de cada página y se confirma después del `commit`.
- Solo se procesan las páginas cuya huella cambia. Repetir la importación sin cambios informa `0` actualizaciones.
- En `feature/api-desktop` se puede leer por API en `/api/v1/sources/json/characters` y `/api/v1/sources/json/characters/{slug}`, siempre en modo de solo lectura.
- Normas de limpieza: campos anidados aplanados, nulos y cadenas vacías a `NULL`, Unicode NFC con `trim`, alias sin vacíos ni duplicados, y descarte de personajes sin `id`, sin nombre o con casa fuera del catálogo. Las varitas se convierten de pulgadas a centímetros.
- La importación asigna el rol con `clasificar_rol`: el anuario solo importa alumnado y profesorado y descarta el resto.

## Logs y trazabilidad

- Los logs se escriben en JSON en consola y en fichero rotado de 10 MB × 5 en `data/logs/`.
- El escritorio escribe su propio log JSON por línea en `~/.anuario-desktop/logs/anuario-desktop.%g.log`, con rotación de 1 MB × 5 y filtro de tokens, contraseñas y cabeceras `Authorization`.
- Cada petición lleva un `request_id` que se devuelve en la respuesta y en los errores.
- Se registran: arranque, petición relevante, error de validación, fallo interno, importación, operación principal, escritura XML, escritura de medio y verificación o reconstrucción.
- El registro filtra `authorization`, `token`, `password`, `BASEX_PASSWORD` y `POSTGRES_PASSWORD`. Las coordenadas se registran con dos decimales.
- `GET /characters/{slug}/trace` devuelve, para cada capa con almacenamiento propio (PostgreSQL, BaseX y ANR1), si el personaje está presente, su checksum y su tamaño.

Mantenimiento (`POST /api/v1/persistence/run` o CLI `python -m app.cli.persistencia`):

| Modo | Qué hace |
|---|---|
| `verify` | Compara `(slug, casa, potterdb_id)` con los documentos de BaseX, comprueba marcas y medios y lista incidencias sin corregir. |
| `reconcile` | Crea el documento XML mínimo de un slug que no lo tenga y reindexa medios presentes. No pisa marcas ni recrea personajes borrados. |
| `rebuild` | Regenera el índice del snapshot ANR1 desde PostgreSQL y compacta registros libres. No reescribe documentos ni datos. |

Cada ejecución devuelve un `run_id` y deja auditoría en el log.

Volver al [índice de la wiki](Home).
