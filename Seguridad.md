# Seguridad

## Tokens y permisos

- Todas las rutas de negocio exigen `Authorization: Bearer <token>`. Las únicas rutas públicas son `/health`, `/docs` y `/openapi.json`, de solo lectura y sin datos.
- `API_TOKENS` en `.env` tiene un token por cliente (`android`, `desktop`, `unity`). La API los compara en tiempo constante. Se puede revocar un cliente sin tocar a los demás.
- `API_SCOPES` limita lo que puede hacer cada token:
  - `read`: consultas.
  - `write`: altas, cambios, subidas y borrados de medios, y restauración de campos de fuente.
  - `admin`: importaciones, snapshots, `/persistence/run` y gestión de usuarios.
  - Un cliente que no aparezca en `API_SCOPES` conserva los tres permisos. Unity está configurado solo con `read`; si intenta escribir recibe `403 FORBIDDEN`.
- La URL y el token de los clientes se configuran en Ajustes, nunca se compilan en el código.
- Los tokens de prueba se revocan al terminar la defensa.

## Cuentas con contraseña (extensión para el escritorio)

El contrato §2.4 deja fuera las cuentas con registro y contraseña. Para la pantalla de login del escritorio, la migración `013` añade la tabla `usuario`:

- Contraseña guardada como hash PBKDF2-SHA256; nunca en claro y nunca en los logs.
- Token fijo por usuario; al crear la cuenta o rotar el token se muestra una sola vez.
- Roles `admin` y `basico`:
  - `admin`: gestiona usuarios y operaciones de administración.
  - `basico`: lee y edita personajes y medios; no gestiona usuarios ni lanza importaciones, snapshots o persistencia.
- Cuenta desactivada: no puede iniciar sesión.
- Alta de usuario: contraseña de al menos 8 caracteres.
- `POST /api/v1/auth/users` y los cambios de cuenta están en `/api/v1/auth/users`. No se puede borrar ni quitar el rol al último administrador activo.
- `POST /api/v1/auth/token` tiene un límite de 10 intentos por minuto y por IP.

**Aviso importante:** la primera vez que arranca la API sin usuarios se crea la cuenta `admin` con la contraseña `admln`. Es una contraseña conocida y débil: cámbiala en cuanto arranques el sistema, desde la pantalla **Usuarios** del escritorio o con `python -m app.cli.usuarios --crear ...`.

En el escritorio, la sesión (token, usuario y rol) se guarda en `~/.anuario-desktop/config.properties`. Ese archivo no se comparte y se borra al cerrar sesión o al eliminar la carpeta `~/.anuario-desktop`. El log del cliente está en `~/.anuario-desktop/logs/` y filtra tokens, contraseñas y cabeceras `Authorization`.

Android y Unity no usan usuario ni contraseña: usan su token de `API_TOKENS`.

## Secretos y configuración

- `.env` está ignorado por Git y nunca se versiona. `.env.example` solo tiene valores de ejemplo.
- No se versionan claves privadas (`*.jks`), APK ni credenciales. La carpeta `tools/` y los ficheros `data/relay-key.txt` y `data/relay-public.txt` están ignorados.
- `API_USERS` es opcional y vacío por defecto. Si se usa con Compose, el JSON se escribe entre comillas simples cuando contiene `$` en el hash para que Compose no lo interprete.
- El logger del servidor filtra `authorization`, `token`, `password`, `BASEX_PASSWORD` y `POSTGRES_PASSWORD`. Las coordenadas se registran con dos decimales. El cliente JavaFX tiene su propio filtro de secretos en el log.
- Un test del backend recorre los logs de una ejecución completa y falla si aparece un valor real de `.env`.
- Los mensajes de error de la API tienen la forma `{code, message, request_id}` y nunca incluyen tokens, contraseñas ni rutas internas.
- El registro de defensas contra el abuso y los límites de tamaño de cuerpo están en [Uso de la API](API) y [Base de datos](Base-de-datos).

## Exposición en la red

- Docker Compose publica solo la API en `127.0.0.1:8000`. PostgreSQL (5432) y BaseX (8984) no se publican: solo son alcanzables desde la red interna de Compose.
- **Relevo (`relay/`)**: el agente local abre un WebSocket saliente al puerto 443 del Worker de Cloudflare. El Worker reenvía las peticiones a la API. No hay que abrir puertos en el router.
- **Cloudflare Quick Tunnel** (alternativa): publica solo `http://127.0.0.1:8000` detrás de HTTPS. No expone las bases de datos.
- **Red local**: la API va sin cifrar. Se usa solo en una red de confianza y nunca con tokens reales en redes públicas.
- Si Cloudflare devuelve `403` con `Error 1010`, no es un token inválido: falta la cabecera `User-Agent`.

## Validación de entradas y ficheros

- **Modelos Pydantic** en la API: validan campos, tipos, longitudes y rangos antes de llegar a la lógica. Los errores devuelven `400 VALIDATION_ERROR`.
- **Paginación**: `size` máximo 100; `page` mínimo 1.
- **Límite de peticiones**: 600 por minuto por cliente autenticado, 120 por minuto por IP sin token, 10 canjes de token por minuto. Respuesta `429 RATE_LIMITED` con `Retry-After`.
- **Tamaño de cuerpo**: 1 MB en rutas JSON y 16 MB en rutas de medios. Respuesta `413 PAYLOAD_TOO_LARGE`.
- **Medios**:
  - Se comprueba el MIME real por el contenido, no por la extensión (`MEDIA_TYPE_UNSUPPORTED`).
  - Retrato: máximo 8 MB; vídeo final: máximo 64 MB y 60 s; original de vídeo: hasta 200 MB por trozos de 5 MB.
  - La duración se mide con `ffprobe` en el servidor aunque el cliente ya haya cortado a los 60 s.
  - El nombre del fichero lo genera el servidor. Los parámetros `{capa}`, `{tabla}`, `{tipo}` y `{slug}` se validan contra listas cerradas. La escritura queda confinada a `data/media`.
- **Capas**: en `feature/api-desktop`, `json`, `csv` y `relational` son de solo lectura por API; cualquier intento de escritura devuelve `409 LAYER_READ_ONLY`.
- **Restauración de campos**: `POST /characters/{slug}/restore-source` solo acepta campos de fuente restaurables y quita la marca en el almacén dueño. Si un almacén falla, no se confirma el otro. Un campo sin marca no se escribe y se devuelve en `omitidos`.
- **Snapshot ANR1**:
  - Al restaurar se verifica el snapshot completo antes de escribir nada.
  - Cada ruta se confina a `data/restored/<id>/`; se rechazan rutas absolutas, `..`, barras invertidas y enlaces simbólicos.
  - Un byte alterado devuelve `422 BINARY_CORRUPTED` con el nombre de la entrada y sin datos parciales.
- **XML**: se valida contra el XSD en el servidor en la misma petición que escribe. Los nombres, alias y casa no se pueden editar por la ruta XML (`XML_FIELD_READ_ONLY`).
- **XQuery**: el cliente nunca envía XQuery libre. Solo manda un identificador del catálogo Q1–Q6 y sus parámetros; las consultas usan variables externas y están en el repositorio.
- **SQL**: se usa `psycopg` con parámetros, sin ORM y sin concatenar texto del cliente. No hay SQL ni XQuery fuera de los repositorios.
- **Logs**: JSON con `request_id`, rotación de 10 MB × 5 y filtro de secretos. El `request_id` permite seguir una petición y un error sin exponer datos sensibles.
- **CORS y cabeceras de proxy**: el Compose configura `--proxy-headers` con lista restringida para registrar la IP real del cliente. Detrás del relevo o del túnel, la IP real llega en cabeceras de proxy.

## Checklist antes de la entrega

- [ ] Cambiar la contraseña inicial `admin` / `admln`.
- [ ] Confirmar que `.env` no está en Git (`git ls-files .env` no devuelve nada).
- [ ] Revocar los tokens de prueba al terminar la defensa.
- [ ] Buscar credenciales reales en los logs (`Authorization`, `token`, `password`): cero coincidencias.
- [ ] Tener `/health` en verde antes de la demo.
- [ ] No compartir `~/.anuario-desktop/config.properties` ni la carpeta `~/.anuario-desktop/logs`.
- [ ] Cerrar sesión en el escritorio y en las cuentas de prueba si el PC se comparte.

Volver al [índice de la wiki](Home).
