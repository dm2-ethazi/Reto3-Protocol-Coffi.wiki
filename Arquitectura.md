# Arquitectura general

## Idea principal

El sistema tiene tres niveles y una prohibición explícita:

1. **Clientes**: presentan datos y capturan medios. Son el escritorio JavaFX, Unity 3D y Android.
2. **Backend y API**: concentra reglas, validaciones, transformaciones, trazabilidad y logs.
3. **Persistencia**: guarda cada dato en la capa que le corresponde.

Ningún cliente abre conexión directa a PostgreSQL o BaseX ni guarda una copia local del anuario. Los tres hablan el mismo contrato HTTP/JSON bajo `/api/v1`. Por eso lo que se captura en Android aparece en el escritorio y en Unity en la consulta siguiente.

Regla que ordena el diseño: **un dueño por dato**. Cada campo tiene una sola capa dueña y las demás no lo copian. Las claves (`slug`, `potterdb_id`, nombre como título del XML, alias para Q2 y casa como colección) se repiten solo como índice de consulta, nunca como segunda verdad.

## Componentes

| Componente | Tecnología | Responsabilidad | Dónde está |
|---|---|---|---|
| Backend y API | Python 3.12 y FastAPI | API propia, autenticación, importación de PotterDB, normalización, validación, escritura en la capa dueña, trazas y logs | `backend/` (rama `develop`; cambios nuevos en `feature/api-desktop`) |
| PostgreSQL 16 | PostgreSQL | Verdad operativa: identidad, relaciones, integridad, búsqueda y mecanismos objeto-relacionales | `sql/`, servicio `db` |
| BaseX 11 | BaseX | Ficha documental en la colección `anuario`, con XSD, XPath/XQuery y modificación persistente | `docker/basex/`, servicio `basex` |
| Medios | Ficheros | Retratos y vídeos en `data/media`; metadatos en la tabla `medio` de PostgreSQL | `data/media/` |
| Snapshot ANR1 v2 | Binario | Paquete del anuario completo (manifiesto, CSV por tabla, XML, medios, índice, CRC32 y sha256) para exportar, verificar y restaurar sin red | `data/anr1/` |
| JSON de origen | JSON | Página cruda de PotterDB con su sha256 y fecha; permite reimportar sin red | `data/raw/potterdb/` |
| CSV | Texto | 23 columnas de `personaje`, UTF-8 y RFC 4180; se calcula en streaming y no se guarda | Se genera en cada petición |
| Logs | JSON | Eventos con `request_id`, rotación de 10 MB × 5 en el servidor y filtro de secretos. El escritorio tiene su propio log JSON con rotación de 1 MB × 5 | `data/logs/` y `~/.anuario-desktop/logs/` |
| Escritorio | JavaFX 21 | Consulta, CRUD, reseña XML, capas y consultas Q1–Q6, usuarios, medios e informes PDF | `desktop/` (rama `feature/desktop`) |
| Android | Kotlin y Jetpack Compose | Consulta, autorretrato, vídeo de 60 s y GPS de lugar muggle | `android/` (rama `feature/android`) |
| Unity | Unity 6 (URP) | Sala de los Retratos: recorrido en primera persona y fichas pedidas a la API | `unity/` (rama `feature/unity-escenario`) |
| Relevo público | Node.js en Cloudflare Workers y agente local con Bun | Publica solo la API por HTTPS para Android y Unity | `relay/` (rama `develop`) |

## Capas de persistencia y dueño de cada dato

| Capa | Qué guarda | Quién escribe | Cómo se comprueba |
|---|---|---|---|
| JSON | Página cruda de PotterDB con sha256 y fecha | Solo el importador; por API es de solo lectura | Reimportar sin red y sin duplicar |
| CSV | 23 columnas de `personaje` | Se calcula desde PostgreSQL; por API es de solo lectura | Exportar e importar con el mismo `row_hash` |
| XML (BaseX) | `nacimiento`, `muerte`, `familia`, `puestos`, `titulos`, `resena` y la marca `control` | `PUT/POST/DELETE /sources/xml/characters` (solo los seis campos documentales) | Consultas Q1–Q6 y relectura tras reiniciar BaseX |
| Relacional (PostgreSQL) | Identidad y relaciones: casa, rol, varita, ubicación, alias, especie, género, patrónus, `vivo`, metadatos de medios, `campos_editados` | CRUD en `/characters` y rutas de medios | Tipo compuesto, array y CRUD real |
| Medios | Bytes de retratos y vídeos | Rutas de medios y `/sources/binary` | `Range`/`ETag` y suma sha256 |
| ANR1 v2 | Snapshot completo del anuario | Exportar y restaurar | CRC32 y sha256 por entrada |

La rama `feature/api-desktop` añade vistas de solo lectura para JSON, CSV y relacional en `/sources/json`, `/sources/csv` y `/sources/relational`. Cualquier escritura en esas capas devuelve `409 LAYER_READ_ONLY`. `develop` todavía solo expone las vistas XML y binaria.

Propiedad de los campos:

- **Fuente (manda PotterDB):** nombre, nombre original, especie, género, casa, patrónus, vivo, varita, alias, nacimiento, muerte, familia, puestos y títulos.
- **Propios (manda la aplicación):** descripción, reseña, rol, ubicación GPS, retrato, vídeo y duración.
- **Claves (solo consulta):** `slug`, `potterdb_id`, nombre como título del XML, alias para Q2 y casa como colección.

Edición de campos de fuente:

- Cada almacén guarda su propia marca. En PostgreSQL, la columna JSONB `campos_editados` de `personaje`. En BaseX, el elemento `control` del documento.
- La importación refresca los campos de fuente salvo los marcados; nunca toca los campos propios.
- `resena`, GPS, rol y medios no se tocan en la importación.
- Un personaje borrado tiene una lápida (`borrado_en`) y no reaparece al reimportar.
- La restauración de un campo editado a su valor de PotterDB (`POST /characters/{slug}/restore-source`, contrato §4.2.2) está implementada en `feature/api-desktop` y responde `{restaurados: {postgres, xml}, omitidos, personaje}`. En `develop` todavía no está.

## Recorrido del dato

1. El importador pide páginas a PotterDB (`page[size]=100`) y guarda cada página tal cual llega, con su sha256 y su fecha, en `data/raw/potterdb/<import_id>/pagina-NNNN.json`.
2. Normaliza los datos: aplana campos anidados, convierte nulos y cadenas vacías en `NULL`, pasa el texto a NFC con `trim`, limpia alias sin vacíos ni duplicados y limita las listas (3 alias, 5 familiares y 3 puestos).
3. Empareja por `potterdb_id` y, si no existe, por `slug`. Escribe en PostgreSQL con `INSERT ... ON CONFLICT` y respeta los campos marcados en `campos_editados`. Calcula `row_hash` solo con los campos de fuente.
4. Escribe la ficha documental en BaseX: valida contra el XSD y sustituye cada campo de fuente salvo el marcado en `control`; conserva `resena` y `control`. Si cambia la casa, mueve el documento de colección.
5. Recalcula `vivo` desde la muerte del documento y lo guarda en PostgreSQL en la misma petición que escribe el XML.
6. Los medios van a `data/media`; PostgreSQL guarda MIME, tamaño, ruta, póster y sha256.
7. El CSV se calcula desde PostgreSQL cuando un cliente lo pide. No hay fichero que actualizar.
8. Los clientes consultan la API. Cada escritura va a la capa dueña del campo.
9. `GET /characters/{slug}/trace` dice en qué capas está el personaje y con qué checksum. `verify`, `reconcile` y `rebuild` comparan y reparan sin copiar datos entre capas.

El seguimiento se apoya en cuatro valores: `slug`, `potterdb_id`, `import_id`, `row_hash` y el estado `borrado_en`.

## Despliegue

El núcleo se levanta con Docker Compose (`compose.yaml` en la rama `develop`):

| Servicio | Imagen o construcción | Puertos | Volumen |
|---|---|---|---|
| `db` | `postgres:16-alpine` | No publica puertos; se alcanza como `db:5432` en la red interna | `pgdata` |
| `basex` | Se construye desde `docker/basex` (BaseX 11.9 sobre Temurin JRE 21) | No publica puertos; se alcanza como `basex:8984` | `basexdata` |
| `migrator` | `postgres:16-alpine` con `sql/apply.sh` | No aplica; se apaga tras aplicar las migraciones | `./sql` en solo lectura |
| `api` | Se construye desde `backend/` (Python 3.12, FFmpeg) | Publica `127.0.0.1:8000:8000`; es el único servicio expuesto | `./data` en `/app/data` |

Salida a internet:

- **Relevo (`relay/`)**: es la solución que usa el repositorio. El agente local abre un WebSocket saliente al puerto 443 del Worker en Cloudflare y el Worker reenvía las peticiones. La URL pública es `https://coffi-relay.coffi-anuario.workers.dev`. Se eligió porque la red del equipo bloquea el puerto 7844 que necesita Cloudflare Quick Tunnel.
- **Cloudflare Quick Tunnel** (`scripts/tunel-coffi.ps1`): alternativa documentada en el contrato. Publica solo `http://127.0.0.1:8000` como `https://<aleatoria>.trycloudflare.com`, sin cuenta ni dominio. Se mantiene mientras el proceso y el PC estén encendidos.

Solo la API cruza el puerto público. PostgreSQL (5432) y BaseX (8984) no se publican. Las rutas de servicio `/health`, `/docs` y `/openapi.json` son públicas de solo lectura; el resto de rutas de negocio exigen `Authorization: Bearer <token>`.

```mermaid
flowchart LR
  subgraph clientes [Clientes]
    D[Escritorio JavaFX]
    A[Android Kotlin]
    U[Unity 3D]
  end
  R[Relevo HTTPS / Tunel] --> API[API FastAPI /api/v1]
  D -->|HTTP/JSON + Bearer| API
  A -->|HTTPS/JSON + Bearer| R
  U -->|HTTP/JSON + Bearer| API
  API --> PG[(PostgreSQL 16)]
  API --> BX[(BaseX 11)]
  API --> M[data/media]
  API --> ANR[data/anr1]
  API --> RAW[data/raw/potterdb]
  API -.->|importa| P[PotterDB]
  API --> LOG[data/logs]
```

## Flujo de una captura

Ejemplo con un autorretrato o un vídeo desde Android:

1. Android pide el token en Ajustes y envía el binario por HTTPS con `Authorization: Bearer`.
2. La petición entra por el relevo o el túnel y llega a `api`.
3. La API valida MIME real, tamaño y duración; confina la escritura a `data/media`.
4. Los bytes se escriben en `data/media`; los metadatos van a la tabla `medio` de PostgreSQL; la narrativa de la ficha va a BaseX cuando corresponde; el CSV se recalcula cuando se pide.
5. El escritorio, Unity y la propia app Android ven el cambio en la consulta siguiente. El `request_id` aparece en el log.

## Flujo de una importación

El detalle está en [Base de datos](Base-de-datos) y en el contrato (§4.2). En resumen: se guarda el JSON original, se normaliza, se escribe PostgreSQL con `ON CONFLICT` y marcas, se regenera el documento XML en BaseX salvo los campos marcados y se cierra el informe con altas, actualizaciones, descartes y conservados por edición. Si BaseX falla durante la importación, el fallo se registra en el log y no deshace PostgreSQL: `verify` lista el documento que falte y `reconcile` lo crea. La escritura directa en BaseX sí responde `503 BASEX_UNAVAILABLE` y no se aplica a medias.

Volver al [índice de la wiki](Home).
