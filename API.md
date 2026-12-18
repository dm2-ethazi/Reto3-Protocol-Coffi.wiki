# Uso de la API

La API es FastAPI sobre `/api/v1`. La referencia completa, generada desde el código, está en [`docs/api/openapi.json`](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/api/openapi.json) y la colección de peticiones en [`docs/api/anuario.postman_collection.json`](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/api/anuario.postman_collection.json). El detalle de cada ruta está en [backend/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/backend/README.md).

| Entorno | Dirección base |
|---|---|
| Local | `http://127.0.0.1:8000/api/v1` |
| Pública (relevo) | `https://coffi-relay.coffi-anuario.workers.dev/api/v1` |

Rutas de servicio fuera de `/api/v1`: `GET /health`, `GET /openapi.json` y `GET /docs`. Son públicas y de solo lectura. La documentación interactiva se oculta con 404 cuando llegan cabeceras de reenvío (el relevo), salvo que se active `API_DOCS_PUBLICAS=true`.

## Autenticación

- **Sesiones (escritorio y Android):** `POST /api/v1/auth/token` con `{"usuario": ..., "password": ...}` y el booleano opcional `recordar`. Devuelve `token`, `cliente`, `scopes`, `rol` y `caduca_en`. El token se envía como `Authorization: Bearer <token>`. Cada inicio crea una sesión de 12 horas (`SESION_HORAS`), o de 30 días con `recordar=true` (`SESION_RECORDAR_DIAS`). En la base solo se guarda el SHA-256 del token.
- **Cierre de sesión:** `POST /api/v1/auth/logout` cierra la sesión actual. Un administrador puede cerrar todas las de una cuenta con `DELETE /api/v1/auth/users/{usuario}/sessions`.
- **Token fijo (Unity):** `API_TOKENS` identifica clientes fijos. Unity lleva un token de solo lectura (`API_SCOPES={"unity":["read"]}`); si intenta escribir recibe `403 FORBIDDEN`. Un cliente que no aparezca en `API_SCOPES` solo puede leer.
- **Roles:** `basico` consulta y edita personajes y medios; `admin` gestiona además usuarios, importaciones, copias, mantenimiento y restauración.
- Tras un `401 UNAUTHORIZED` hay que volver a iniciar sesión o revisar el token.

## Rutas principales

### Personajes, casas y usuarios

| Método | Ruta | Qué hace |
|---|---|---|
| GET | `/api/v1/characters?q=&house=&rol=&page=&size=` | Listado paginado; 25 por defecto y 100 como máximo |
| GET | `/api/v1/characters/{slug}` | Ficha completa con marcas de edición (`campos_editados`, `campos_editados_xml`) |
| POST | `/api/v1/characters` | Alta de personaje (`201`); `409 SLUG_ALREADY_EXISTS` si el slug existe |
| PATCH | `/api/v1/characters/{slug}` | Edita campos de fuente y los marca en `campos_editados` |
| DELETE | `/api/v1/characters/{slug}` | Baja lógica (lápida); el personaje no reaparece al reimportar |
| GET | `/api/v1/houses` | Casas con su recuento |
| GET | `/api/v1/auth/users` · POST | Lista o crea usuarios (permiso `admin`) |
| PATCH/DELETE | `/api/v1/auth/users/{usuario}` | Cambia contraseña, rol o estado; borra la cuenta (permiso `admin`) |
| POST | `/api/v1/characters/{slug}/restore-source` | Cuerpo `{"campos": [...]}` → restaura el valor de PotterDB en el almacén dueño |

La búsqueda `q=` busca por palabra o prefijo de palabra en el nombre propio y en los alias, sin distinguir mayúsculas ni tildes, y exige que aparezcan todos los términos. El orden es: nombre exacto, nombre que empieza por la consulta, palabra del nombre y alias. Solo se listan nombres propios y no se cuentan alias prestados (migraciones `008`–`011`). El listado no publica el `id` interno: el cliente usa `slug`.

### Medios, subidas y capas

| Método | Ruta | Qué hace |
|---|---|---|
| PUT | `/api/v1/characters/{slug}/portrait` | Sube el retrato (JPEG o PNG, hasta 8 MB) |
| PUT | `/api/v1/characters/{slug}/video` | Publica el vídeo de la sesión abierta |
| PUT | `/api/v1/characters/{slug}/location` | Escribe el lugar muggle `{latitud, longitud, nombre_lugar}` |
| GET/DELETE | `/api/v1/characters/{slug}/media/{tipo}` | Sirve el medio con `Range`/`ETag` o lo borra |
| POST/GET/DELETE | `/api/v1/uploads[/{id}]` | Abre, consulta o descarta una subida reanudable |
| PUT | `/api/v1/uploads/{id}` | Añade un trozo de 5 MB en su desplazamiento |
| GET/PUT/DELETE | `/api/v1/sources/binary/characters[/{slug}]` | Vista de medios y cierre o borrado de una subida |
| GET | `/api/v1/exports/csv/characters` | CSV de 23 columnas en streaming (UTF-8 sin BOM, coma, RFC 4180, `\N` para nulos) |
| POST | `/api/v1/imports/csv?modo=merge` | Importa un CSV: `empty`, `merge` (respeta `campos_editados`) o `dry-run` |
| GET | `/api/v1/sources/{json,csv,relational}/characters[/{slug}]` | Capas de solo lectura paginadas; escribir en ellas da `409 LAYER_READ_ONLY` |

### XML, consultas y mantenimiento

| Método | Ruta | Qué hace |
|---|---|---|
| GET | `/api/v1/sources/xml/characters[/{slug}]` | Claves de los documentos, o el XML de uno (`application/xml`) |
| POST/PUT/DELETE | `/api/v1/sources/xml/characters[/{slug}]` | Alta, edición de los seis campos documentales y borrado (Q6) |
| POST | `/api/v1/sources/xml/query` | Ejecuta una consulta del catálogo Q1–Q6 con `{query, variables}` |
| GET | `/api/v1/imports?page=1&size=25` | Importaciones, la más reciente primero, con `conservados_por_almacen` |
| POST | `/api/v1/persistence/run` y GET `/{run_id}` | `verify`, `reconcile` o `rebuild` de forma asíncrona |
| GET | `/api/v1/characters/{slug}/trace` | Presencia y checksum del personaje en cada capa |
| POST/GET | `/api/v1/snapshots` | Crea, lista y verifica copias ANR1 v2, o las extrae en una carpeta del servidor con `restore` (solo `admin`) |

### Catálogo de consultas XML (Q1–Q6)

El cliente nunca envía XQuery: elige una consulta del catálogo y manda solo sus valores.

| Consulta | Variables | Operación | Devuelve |
|---|---|---|---|
| Q1 · casa | `casa` | Predicado y orden sobre la colección de la casa | `slug, nombre, nacimiento, muerte` |
| Q2 · texto | `texto` | Coincidencia en nombre o alias | `slug, nombre, casa, alias, coincide_en` |
| Q3 | — | Cuenta documentos por casa | `casa, total` |
| Q4 · campo | `slug`, `campo`, `valor` | Modifica el campo, marca en `control`, valida con XSD y relee | `slug, coleccion, campo, valor, marcado` |
| Q5 · validar | `slug` | Valida un documento guardado con XSD | `slug, valido, errores` |
| Q6 · borrar | `slug` | Borra el documento y comprueba que ya no está | `slug, borrados, quedan` |

En Q4 las listas (`familia`, `puestos`, `titulos`) van como array JSON o separadas por `|`; un valor vacío retira el campo. Q4 sobre `muerte` y Q6 recalculan `vivo`.

## Errores

Los errores tienen siempre la forma:

```json
{"code": "UNAUTHORIZED", "message": "…", "request_id": "…"}
```

| Código | HTTP | Cuándo aparece |
|---|---|---|
| `UNAUTHORIZED` | 401 | Token ausente, inválido o sesión caducada |
| `FORBIDDEN` | 403 | El rol o los permisos no permiten la operación |
| `VALIDATION_ERROR` | 400 | Datos o parámetros inválidos, o CSV mal formado |
| `CHARACTER_NOT_FOUND` | 404 | No existe el personaje o su documento |
| `SLUG_ALREADY_EXISTS` | 409 | Ya hay un personaje con ese slug |
| `LAYER_READ_ONLY` | 409 | Escritura en una capa de solo lectura |
| `XML_FIELD_READ_ONLY` | 409 | Intento de cambiar una clave copiada en el XML |
| `XML_VALIDATION_FAILED` | 422 | El documento no valida con el XSD |
| `BASEX_UNAVAILABLE` | 503 | BaseX no responde o la escritura falla |
| `POTTERDB_UNAVAILABLE` | 502 | PotterDB no responde durante la importación |
| `RATE_LIMITED` | 429 | Se supera una cuota; incluye `Retry-After` |
| `PAYLOAD_TOO_LARGE` | 413 | Cuerpo mayor que el límite de la ruta |
| `BINARY_CORRUPTED` | 422 | Copia ANR1 dañada, truncada o con versión desconocida |
| `SNAPSHOT_NOT_FOUND` / `SNAPSHOT_IN_PROGRESS` | 404 / 409 | Copia inexistente u otra copia en curso |
| `USER_PROTECTED` | 403 | Cambio o borrado de la cuenta protegida |

## Ejemplos

```bash
# Salud
curl http://127.0.0.1:8000/health

# Iniciar sesión
curl -X POST http://127.0.0.1:8000/api/v1/auth/token \
  -H 'Content-Type: application/json' \
  -d '{"usuario":"admin","password":"tu-clave"}'

# Listar con filtros
curl "http://127.0.0.1:8000/api/v1/characters?q=harry&house=Gryffindor&page=1&size=25" \
  -H "Authorization: Bearer $token"

# Ficha, traza, CSV e importaciones
curl http://127.0.0.1:8000/api/v1/characters/harry-potter/trace -H "Authorization: Bearer $token"
curl http://127.0.0.1:8000/api/v1/exports/csv/characters -H "Authorization: Bearer $token"
curl "http://127.0.0.1:8000/api/v1/imports?page=1&size=25" -H "Authorization: Bearer $token"

# Consulta XML Q4
curl -X POST http://127.0.0.1:8000/api/v1/sources/xml/query \
  -H "Authorization: Bearer $token" -H 'Content-Type: application/json' \
  -d '{"query":"Q4","variables":{"slug":"harry-potter","campo":"resena","valor":"Buscador"}}'
```

Las cuotas y límites de cuerpo están en [Seguridad](Seguridad). Para probar con Postman, Bruno o Insomnia, importa la colección de `docs/api/` y ejecuta primero `POST /auth/token`.
