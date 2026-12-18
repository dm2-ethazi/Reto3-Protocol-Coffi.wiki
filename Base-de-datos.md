# Base de datos y persistencia

El detalle completo está en [docs/persistencia.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/persistencia.md), [sql/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/sql/README.md) y [backend/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/backend/README.md).

![Recorrido del dato](https://raw.githubusercontent.com/dm2-ethazi/Reto3-Protocol-Coffi/main/docs/uml/14-actividad-flujo-dato.png)

## Un dueño por dato

Cada dato tiene un único almacén que manda. Así no hay copias que sincronizar.

| Almacén | Qué guarda | Quién escribe |
|---|---|---|
| `data/raw/potterdb` (JSON) | Respuesta original de PotterDB, con sha256 y fecha | Solo la importación |
| PostgreSQL | Identidad, casa, rol, descripción, alias, varita, ubicación y marcas de edición | `/characters` y la importación |
| BaseX (XML) | Nacimiento, muerte, familia, puestos, títulos y reseña | `/sources/xml` y la importación |
| `data/media` | Bytes de retratos y vídeos | Rutas de medios |
| CSV | Nada: se calcula desde PostgreSQL al pedirlo | — |
| ANR1 (binario) | Copia fechada de todo lo anterior | Administración |
| Tablas `usuario` y `sesion` | Cuentas y sesiones | Autenticación y administración |

Única excepción: `vivo` se calcula a partir de la muerte del documento XML y se guarda en PostgreSQL para poder filtrar.

## PostgreSQL objeto-relacional

- **23 columnas** en `personaje`, sin ORM. El SQL está escrito a mano en `backend/app/repositories/postgres.py` y va siempre con parámetros.
- Tipos compuestos `tipo_ubicacion` (latitud, longitud, nombre_lugar) y `tipo_varita` (madera, núcleo, longitud). Un `CHECK` valida que una ubicación esté completa y dentro de rango.
- `alias` es `text[]` con índice **GIN** para la contención de Q2.
- `campos_editados` es `jsonb` con los campos que tocó un cliente; las importaciones los respetan.
- Índices: GIN de alias, B-tree sobre casa y expresión sobre `(ubicacion).nombre_lugar`.
- `slug` es `UNIQUE`; `medio` tiene `UNIQUE (slug, tipo)`; `potterdb_id` es `UNIQUE`. `borrado_en` actúa como lápida.
- La comparación con un diseño puramente relacional está en [docs/decisiones.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/decisiones.md): una fila frente a varios `JOIN`, y el coste de repetir una ubicación que no tiene vida propia.

### Migraciones

Se aplican con `sql/apply.sh` en orden y cada una se registra en `migracion` con su checksum. Son idempotentes. Si el checksum registrado no coincide, el script falla y pide una migración nueva.

| Fichero | Contenido |
|---|---|
| `001_tipos.sql` | `tipo_ubicacion`, `tipo_varita` |
| `002_casas.sql` | `casa` y semilla de las cuatro casas |
| `003_importacion.sql` | Tabla `importacion` (informe de cada pasada de PotterDB) |
| `004_personaje.sql` | `personaje`, CHECK del compuesto y del slug, índices |
| `005_medio.sql` | `medio` (metadatos de ANR1) |
| `006_potterdb_identidad.sql` | `potterdb_id`, `especie`, `genero`, `patronus`; estado, ruta, póster, códec y bitrate en `medio` |
| `007_importacion_cerrojo.sql` | Un solo `en_curso` en `importacion` (escritor único) |
| `008_busqueda.sql` | `f_busqueda()` y su índice trigrama |
| `009_busqueda_alias.sql` | `f_busqueda_alias()`: alias sin notas ni nombres prestados |
| `010_busqueda_nombre_propio.sql` | `f_nombre_propio()` y `f_busqueda_nombre()` |
| `011_listado_personajes.sql` | El listado y `/houses` usan `f_nombre_propio()` |
| `012_topes_listas.sql` | Recorta `alias` a tres; familia (5) y puestos (3) se ajustan en BaseX |
| `013_anuario_usuarios.sql` | `personaje.varitas` y tabla `usuario` (contraseña PBKDF2, rol admin/basico) |
| `014_importacion_conservados_almacen.sql` | Desglose `conservados_relational` y `conservados_xml` |
| `015_admin_protegido.sql` | Cuenta protegida `usuario.protegido` con triggers e índice único parcial |
| `016_sesiones.sql` | Tabla `sesion` (SHA-256 del token y caducidad), retirada de la columna `usuario.token` y función `f_revocar_sesiones()` |
| `016_permisos.sh` | Script de apoyo: rol limitado `coffi_api` y permisos para la API |

Las sesiones viven en la tabla `sesion`: en PostgreSQL solo se guarda el SHA-256 del token y su caducidad (`backend/README.md`).

### Consultas Q1–Q5 (SQL)

| Fichero | Consulta | Mecanismo |
|---|---|---|
| `queries/01_vitoria_gasteiz.sql` | Q1 | Proyecta `(ubicacion).nombre_lugar` y filtra por el índice de expresión |
| `queries/02_alias_gin.sql` | Q2 | `alias @> ARRAY[...]`, contención con GIN |
| `queries/03_ubicacion_exacta.sql` | Q3 | Compara `ubicacion = ROW(...)::tipo_ubicacion` |
| `queries/04_sustituir_ubicacion.sql` | Q4 | Sustituye el compuesto y devuelve el lugar |
| `queries/05_renombrar_lugar.sql` | Q5 | Recompone el compuesto conservando latitud y longitud |

Las pruebas están en `sql/tests/test_schema.sh`; los planes `EXPLAIN` en `sql/explain/`.

## BaseX (capa XML)

BaseX 11.9 se levanta en un contenedor propio y expone HTTP dentro de la red interna (puerto 8984). Se eligió por XQuery 3.1, validación XSD y REST; se descartaron eXist-db (más pesado) y los XML sueltos (el pliego los excluye).

- **Una colección por casa** (`anuario/gryffindor`, `slytherin`, `ravenclaw`, `hufflepuff`, `sin-casa`). La casa es la ruta, no un elemento. Cambiar de casa en el CRUD mueve el documento en la misma petición.
- **XSD en el servidor:** un documento inválido responde `422 XML_VALIDATION_FAILED` con línea, columna y regla, y no se guarda.
- **Catálogo cerrado Q1–Q6:** el cliente elige una consulta y envía valores; nunca envía XQuery, así que no puede inyectarlo.
- **Campos:** los de la fuente (`nacimiento`, `muerte`, `familia`, `puestos`, `titulos`) se refrescan al importar salvo marca en `control/campo`; `resena` es local y nunca se pisa; las claves copiadas (`@slug`, `@potterdb-id`, `nombre`, `alias`) siempre se refrescan.
- La reseña editada con Q4 sobrevive a parar y arrancar BaseX. La capa XML y la consola `db:put` se usan a través de la API y sus utilidades `verify`/`reconcile`.

![Secuencia de importación](https://raw.githubusercontent.com/dm2-ethazi/Reto3-Protocol-Coffi/main/docs/uml/10-secuencia-importacion.png)

## CSV

- **Exportación:** `GET /api/v1/exports/csv/characters` proyecta la tabla `personaje` en streaming. 23 columnas, UTF-8 sin BOM, coma, escapado RFC 4180, `\N` para nulos y arrays u objetos en JSON para `alias`, `varita`, `ubicacion` y `campos_editados`. No se guarda un fichero de CSV.
- **Importación:** `POST /api/v1/imports/csv?modo=merge` valida el fichero entero antes de escribir. Modos `empty` (vacía antes), `merge` (respeta los campos editados) y `dry-run` (revierte al terminar). Un CSV mal formado da `400 VALIDATION_ERROR`.

## Medios

- Ficheros con referencia en `data/media`: elegido frente a BLOB (base más ligera y `Range`/`ETag` para vídeo) y frente a S3 (menos servicios y credenciales).
- El nombre del fichero lo decide el servidor y comprueba el contenido real por cabecera MIME, no la extensión.
- Retrato: JPEG o PNG de hasta 8 MB y al menos 512 px de lado. Vídeo: MP4 de hasta 60 s y 64 MB, validado con `ffprobe` y transcodificado con FFmpeg.
- Subida de vídeo por trozos de 5 MB con `POST /uploads`, `PUT /uploads/{id}?offset=` y publicación con `PUT /characters/{slug}/video`.

![Secuencia de vídeo](https://raw.githubusercontent.com/dm2-ethazi/Reto3-Protocol-Coffi/main/docs/uml/11-secuencia-video.png)

## Copia binaria ANR1 v2

Formato propio, documentado byte a byte en `backend/README.md`. Se eligió frente a `pickle` (puede ejecutar código al abrirse), `ObjectOutputStream` (ata el formato a Java), Protobuf/Avro (generan código para algo muy sencillo), ZIP (no demuestra índice ni verificación) y `pg_dump` (no incluye BaseX ni medios).

```text
cabecera (32 bytes)   "ANR1", versión, nº de entradas, posiciones y CRC32
datos                 cada entrada, una detrás de otra
manifiesto JSON       fecha, contenido y sha256 del conjunto
índice + CRC32        ruta, tipo, posición, longitud, CRC32 y sha256 por entrada
```

- Contiene tablas en CSV, documentos XML y medios (se pueden omitir con `incluir_medios: false`).
- **No** contiene cuentas ni sesiones.
- Se escribe en un temporal y se renombra; un byte alterado da `BINARY_CORRUPTED` con el nombre de la entrada.
- Crear, verificar y descargar se hace con permiso `admin`, y solo puede haber una operación de copia en curso. El modo `restore` de la API verifica la copia y la extrae en `data/restored/<id>`; no cambia los datos del anuario.
- Para recuperar los datos hay que cargarla en una instalación vacía con `app.cli.cargar_snapshot`; si ya hay datos, se niega sin cambiar nada.

![Secuencia de la copia](https://raw.githubusercontent.com/dm2-ethazi/Reto3-Protocol-Coffi/main/docs/uml/13-secuencia-copia.png)

## Trazabilidad y mantenimiento

Cuatro valores y un estado permiten seguir el rastro: `slug`, `potterdb_id`, `import_id`, `row_hash` (solo en PostgreSQL; el CSV lo exporta), más el checksum de cada capa y `borrado_en`. `GET /api/v1/characters/{slug}/trace` indica en qué capas está el personaje y con qué checksum.

`POST /api/v1/persistence/run` tiene tres modos:

| Modo | Qué hace |
|---|---|
| `verify` | Compara PostgreSQL, BaseX, medios y copia binaria. Informa sin corregir |
| `reconcile` | Crea el documento XML que falte. No pisa documentos ni marcas existentes |
| `rebuild` | Genera una copia binaria nueva desde PostgreSQL |

Comportamiento de la reimportación:

| Situación | Resultado |
|---|---|
| La fuente no ha cambiado | 0 altas y 0 actualizaciones |
| Alguien editó un campo | Se conserva; la marca está en `campos_editados` o en `control/campo` |
| El personaje se borró | No reaparece: queda una lápida en `borrado_en` |
| Se quiere volver al original | `POST /characters/{slug}/restore-source` |

## Transformaciones por formato

| Dato | PostgreSQL | CSV | XML |
|---|---|---|---|
| Nulo | `NULL` | `\N` | El elemento no aparece |
| Alias | `text[]` | Array JSON en la celda | Hasta tres elementos `<alias>` |
| Varita y ubicación | Tipo compuesto | Objeto JSON en la celda | No se guardan |
| Casa | Clave ajena a `casa` | Nombre | Colección donde vive el documento |
| Medio | Ruta y sha256 | Ruta | No se guarda |
