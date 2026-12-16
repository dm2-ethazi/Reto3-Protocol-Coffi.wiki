# Problemas frecuentes

## Backend y Docker

| Problema | Causa probable | Solución |
|---|---|---|
| Docker no arranca los servicios | Docker Desktop o el servicio de Docker está parado | Arranca Docker y comprueba con `docker info`. |
| Error «Falta POSTGRES_PASSWORD en .env», «Falta BASEX_PASSWORD en .env» o «Falta API_TOKENS en .env» | No existe `.env` o faltan variables | Copia `.env.example` a `.env` y rellena las variables. |
| El puerto 8000 está ocupado | Otra API o proceso usa el puerto | Para el proceso que lo usa o cambia el mapeo en `compose.yaml`. |
| `/health` responde `degraded` o una capa en `down` | Esa capa no responde (PostgreSQL, BaseX o permiso de escritura en `data`) | Mira `docker compose ps` y `docker compose logs api`. Revisa la capa concreta. |
| `503 BASEX_UNAVAILABLE` | BaseX está caído o mal configurado | Revisa `docker compose logs basex` y las credenciales `BASEX_*`. La operación no se aplica a medias. |
| `409 BASEX_UNAVAILABLE` en la importación | BaseX falló durante la regeneración del XML | La importación en PostgreSQL no se deshace; el fallo queda en el log. Ejecuta `verify` y después `reconcile` para crear el documento que falte. |
| `409 IMPORT_IN_PROGRESS` | Ya hay una importación en curso | Espera a que termine y consulta `GET /api/v1/imports/{id}`. |
| La importación informa `0` actualizaciones | La fuente no ha cambiado | Es el resultado correcto: la importación es idempotente. |
| `502 POTTERDB_UNAVAILABLE` | PotterDB no responde o devuelve algo inesperado | Comprueba internet y vuelve a intentarlo. El informe queda en error y no hay filas a medias. |
| `409 DB_INTEGRITY_ERROR` | Casa inexistente, `potterdb_id` repetido u otra restricción | Revisa los datos de la fila que falla. |
| `400 VALIDATION_ERROR` en CSV | El CSV no es UTF-8, no trae las 23 columnas o una celda no cuadra | La respuesta indica la fila. Corrige el fichero. |
| `409 LAYER_READ_ONLY` | Se intenta escribir en `/sources/json`, `/sources/csv` o `/sources/relational` | Esas capas son de solo lectura. Escribe la identidad por `/characters` o el XML por `/sources/xml`. |
| `409 SOURCE_NOT_IMPORTED` al restaurar | Se pide restaurar un campo sin importación previa de PotterDB | Importa primero desde PotterDB y repite la restauración. |
| `apply.sh` falla por checksum | Se modificó una migración ya aplicada | No edites migraciones aplicadas: crea una nueva numerada. |
| Error de `$` en `API_USERS` con Compose | Compose interpola el `$` del hash | Escribe el JSON entre comillas simples: `API_USERS='{...}'`. |
| `uv: command not found` | `uv` no está instalado | Instala `uv` o usa la opción con Docker Compose. |

## Relevo, túnel y scripts

| Problema | Causa probable | Solución |
|---|---|---|
| `AVISO: falta tools\bun.exe` | La carpeta `tools/` está ignorada y no tiene Bun | Descarga Bun y colócalo como `tools/bun.exe`. Sin él, la API solo queda en localhost. |
| `AVISO: falta data\relay-public.txt` | No se ha desplegado el Worker o se borró el archivo | Ejecuta `bash scripts/desplegar-relay.sh` con el token de Cloudflare en `$HOME/.cloudflare-token.txt`. |
| `AVISO: la red bloquea el puerto 7844` | La red no permite Quick Tunnel (QUIC ni HTTP/2) | Usa el relevo con `scripts\arrancar-coffi.ps1` o `scripts\relay-coffi.ps1`. |
| El agente no conecta | Falta `data/relay-key.txt` o la URL pública no es correcta | Revisa `data\logs\relay.log` y `data\logs\relay-error.log`. Reinicia con `scripts\reiniciar-relay.ps1`. |
| El agente se cae al cambiar de red | WebSocket cerrado | El agente reconecta solo; si no, `scripts\reiniciar-relay.ps1`. |

## Autenticación y API

| Problema | Causa probable | Solución |
|---|---|---|
| `401 UNAUTHORIZED` | Falta el token, tiene espacios o no coincide con `API_TOKENS` | Envía exactamente `Bearer ` + el token del `.env`. Prueba con `bash scripts/probar-token.sh`. |
| `403` con `Error 1010` | Es Cloudflare: bloquea peticiones sin `User-Agent` | Añade un `User-Agent` en `curl` (`-A 'MiCliente/1.0'`). |
| `403 FORBIDDEN` | El token no tiene el permiso necesario (por ejemplo, Unity intentando escribir) | Usa un cliente con `write` o `admin` en `API_SCOPES`. |
| `429 RATE_LIMITED` | Se superó la cuota de peticiones | Espera lo que indica `Retry-After` y reduce la frecuencia. |
| `413 PAYLOAD_TOO_LARGE` | El cuerpo supera 1 MB en JSON o 16 MB en medios | Reduce el cuerpo o usa la subida por trozos de 5 MB. |
| `400 QUERY_NOT_ALLOWED` | Consulta XML fuera de Q1–Q6 o con parámetros que no cuadran | Envía solo un identificador del catálogo y sus variables. |
| No se ve `/docs` o `/openapi.json` | Estás usando otra ruta base | Están en la raíz del servidor (`/docs`), no dentro de `/api/v1`. |

## Escritorio (JavaFX)

| Problema | Causa probable | Solución |
|---|---|---|
| `java: command not found` o «no se reconoce como comando» | Java no está instalado o no está en el PATH | Instala JDK 21 y abre una terminal nueva. Prueba `java -version`. |
| `mvn: command not found` | Maven no está instalado o no está en el PATH | Instala Maven 3.9 o superior y abre una terminal nueva. |
| «Sin conexión» o «No se pudo conectar con el servidor» | La API no está en marcha o la URL no es correcta | Arranca el backend y revisa la dirección en Ajustes. El punto de la barra inferior debe estar verde. |
| «Las credenciales no son válidas o han caducado» | Usuario o contraseña incorrectos, o cuenta desactivada | Revisa los datos. Si no puedes entrar, un administrador debe reactivar la cuenta o cambiar la contraseña. La cuenta inicial es `admin` / `admln`. |
| No aparece el botón Usuarios | La cuenta tiene rol básico | Solo el rol `admin` ve la pantalla Usuarios. |
| La ventana no abre en Ubuntu | Falta un entorno gráfico o las librerías gráficas | Ejecuta la app dentro de una sesión de escritorio (GNOME, XFCE, KDE). |
| El vídeo no se reproduce en Ubuntu | Faltan paquetes de GStreamer | Instala `libgstreamer1.0-0`, `gstreamer1.0-plugins-base`, `gstreamer1.0-plugins-good` y `gstreamer1.0-libav`. |
| La ficha muestra «Sin retrato» o «Sin reseña» | El personaje no tiene ese dato | Es un estado normal. La reseña se añade desde la ficha con «Editar reseña». |
| `503 BASEX_UNAVAILABLE` en Capas | BaseX no responde | Revisa el servicio `basex`; el cambio XML no se aplicó. El resto de pantallas sigue funcionando. |
| No aparece el botón Restaurar | El campo no está editado o la API no tiene `restore-source` | El botón aparece en campos con marca «editado». La ruta `restore-source` está en `feature/api-desktop`; intégrala o usa la rama que la incluye. |
| Capas dice «El servidor no publica todavía esta ruta» | La API es `develop` y la pantalla pide una ruta nueva | Las capas JSON, CSV y relacional y el listado de importaciones están en `feature/api-desktop`; en `develop` se usan sus rutas antiguas. |
| `mvn -B verify` falla en la comprobación i18n | Faltan 31 claves en diez idiomas | Usa `mvn -B verify -Di18n.strict=false` mientras se completan las traducciones, o añade las claves que faltan. |
| `mvn -B verify` falla por cobertura | Menos del 80 % de líneas | Mira `target/site/jacoco/index.html` y añade pruebas para las líneas sin cubrir. |
| Se pide la contraseña en cada arranque | Se cerró sesión o se borró la configuración | Vuelve a iniciar sesión; la sesión se guarda en `~/.anuario-desktop/config.properties`. |
| Dónde están los errores del cliente | El log está en el perfil local | Mira `~/.anuario-desktop/logs/anuario-desktop.0.log` (rotación de 1 MB × 5). |

## Android

| Problema | Causa probable | Solución |
|---|---|---|
| La app no conecta con la API | URL local (`localhost` o `127.0.0.1`) o token incorrecto | Usa la URL pública del relevo o la IP del PC en la red local. En el emulador, `http://10.0.2.2:8000/api/v1`. Prueba `/health` en Ajustes. |
| `401 UNAUTHORIZED` en la app | Token ausente o con espacios | Vuelve a pegar el token del cliente Android. |
| `UNAUTHORIZED` al abrir la ficha | El token no llega en la carga de imágenes | Comprueba que es el token correcto y que la API está en marcha. |
| El vídeo se corta a los 60 s | Límite del contrato | Es lo esperado. El servidor también rechaza más de 60 s con `422 VIDEO_TOO_LONG`. |
| `MEDIA_TOO_LARGE` o `MEDIA_TYPE_UNSUPPORTED` | Foto de más de 8 MB o formato no válido | Usa JPEG, PNG o WebP de menos de 8 MB y al menos 512 px de lado. |
| `LOCATION_OUT_OF_RANGE` | Coordenadas fuera de rango | Revisa latitud (-90 a 90) y longitud (-180 a 180). |
| La app funciona sin permisos de cámara | Permiso denegado | Es lo esperado: sigue operativa y ofrece la galería. |
| Error al compilar con Gradle | JDK incorrecto o falta el SDK | Usa JDK 17 o superior (probado con 21, no 25) y crea `local.properties` con `sdk.dir`. |

## Unity

| Problema | Causa probable | Solución |
|---|---|---|
| Unity pide otra versión | No es 6000.3.24f1 | Instala la versión exacta con Unity Hub. |
| La ficha o los retratos no cargan | URL o token mal puestos, o sin conexión | Configura Ajustes del juego o `api.local.json` junto al `.exe` (o en `unity/`). Usa el botón de probar conexión. Sin conexión el juego sigue con retratos en caché. |
| No sale la escena al pulsar Play | Se abrió otra escena | Abre `Assets/_Anuario/Escenas/Sala.unity`. |
| La build no arranca o le faltan salas | `Sala.unity` no está en la lista de escenas | En *File > Build Profiles*, comprueba que `Sala.unity` está incluida. |
| Objetos que flotan o se hunden | Apoyos mal colocados | Usa *Anuario > Comprobar apoyos*. |
| El rendimiento baja tras mover muros | Faltan estáticos u oclusión | Usa *Anuario > Preparar escena (estáticos y oclusión)*. |
| Se perdió el progreso del editor | Se borró el guardado | El progreso está en `PlayerPrefs`. Usa *Anuario > Borrar progreso* para empezar de cero. |

## Git, hooks y CI

| Problema | Causa probable | Solución |
|---|---|---|
| El commit se rechaza por el mensaje | El hook `commit-msg` exige el formato | Usa `tipo(ámbito): descripción (#issue)`. |
| No deja hacer commit o push en `main` o `develop` | Los hooks bloquean el trabajo directo | Trabaja en una rama `feature/*` y abre una pull request. |
| Los hooks no se ejecutan | No están activados o no tienen permiso | Ejecuta `git config core.hooksPath .githooks` y `chmod +x .githooks/*`. |
| El job `docs` falla | Algún enlace local de un `.md` no existe | Corrige la ruta del enlace. El job indica el archivo y el enlace. |
| El job `desktop` falla | `mvn -B verify` no termina bien, por i18n o cobertura | Ejecuta `mvn -B verify` en `desktop/` y revisa el error. Para i18n, `mvn -B verify -Di18n.strict=false`. |
| El job `backend` falla por cobertura | Menos del 85 % cubierto | Añade pruebas o revisa qué líneas faltan en el informe. |
| Aviso «LF will be replaced by CRLF» | Configuración de fin de línea en Windows | Es un aviso de Git, no un error. |
| Un job se salta | No hay proyecto en esa carpeta o no cambió | Es lo esperado: los jobs se activan por carpetas cambiadas. |

Volver al [índice de la wiki](Home).
