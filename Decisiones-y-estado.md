# Decisiones y estado

El detalle de cada decisión está en [docs/decisiones.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/decisiones.md).

## Decisiones técnicas

### PostgreSQL objeto-relacional, sin ORM

Se usa el gestor de verdad: tipos compuestos `tipo_ubicacion` y `tipo_varita`, alias en `text[]` con índice GIN y marcas en `jsonb`. Un ORM ocultaría estas funciones. El SQL está escrito a mano y siempre con parámetros.

Se comparó con un diseño puramente relacional: leer una ficha es una fila frente a varios `JOIN`; una ubicación a medias es imposible gracias a un `CHECK`; el coste es que una ubicación compartida se repite y cambiar de gestor cuesta más. Como la varita y la ubicación no existen sin su personaje y los alias siempre se leen con él, compensa.

### BaseX como base XML nativa

BaseX 11.9 por XQuery 3.1, validación XSD y REST. Se descartó eXist-db (más pesado) y los XML sueltos (el pliego los excluye). Una colección por casa; XSD en el servidor; catálogo Q1–Q6 cerrado para que el cliente no envíe XQuery.

### Formato binario propio ANR1 v2

Se descartaron `pickle` (puede ejecutar código), `ObjectOutputStream` (ata el formato a Java), Protobuf/Avro (generan código para algo sencillo), ZIP (no demuestra índice y verificación) y `pg_dump` (no incluye BaseX ni medios). ANR1 lleva índice para acceso directo, CRC32 contra daños y sha256 para confirmar contenido; se escribe en un temporal y se renombra. Coste: hay que mantener el formato, con número de versión y documentado byte a byte.

### Fotos y vídeos como ficheros con referencia

Se descartó el BLOB (la base crece y servir vídeo por partes es costoso) y S3 (añade un servicio y credenciales). Permite `Range`/`ETag` y mantiene ligera la base; el riesgo de ficheros sin dueño lo cubre `verify` por ruta y sha256.

### Sesiones en vez de tokens dentro de las aplicaciones

Un token en una app se puede extraer. Escritorio y Android no llevan ninguno: inician sesión y el servidor entrega una sesión que caduca; en la base solo queda su SHA-256. Unity, que no pide cuenta, lleva un token cifrado de solo lectura; se puede anular en el servidor.

### Relevo con Cloudflare Worker

La red del centro bloquea el puerto 7844 que necesita Cloudflare Quick Tunnel. El agente local abre una conexión saliente por el 443 y el Worker reenvía las peticiones; el servidor no expone ningún puerto a Internet.

### Clientes

| Cliente | Elección | Motivo |
|---|---|---|
| Escritorio | JavaFX 21 y JasperReports en un fat JAR | El mismo fichero sirve en Windows y Linux |
| Android | Kotlin, Compose y CameraX | Acceso nativo a cámara y GPS |
| Unity | Unity 6, URP e Input System | Teclado, ratón y mando con las mismas acciones |

### Diferencias con el contrato

| Contrato | Entregado | Motivo |
|---|---|---|
| URL y token configurables en Ajustes | Dirección fija al compilar y cuentas con sesión | Más seguro: no hay token que extraer en escritorio y Android |
| Cloudflare Quick Tunnel | Relevo propio | La red del centro bloquea el puerto del túnel |
| El snapshot no se sirve por la API | Se descarga solo con permiso de administración | Guardar una copia fuera del servidor |
| Dos idiomas | Doce idiomas en escritorio y Android | Ampliación |

## Estado del proyecto

- `main` y `develop` tienen el mismo contenido. Parten del tag `v1.0.0` (18 de diciembre de 2026) y añaden el icono definitivo y el botón del micrófono de Android (PR #51 y #52), ya incluidos en el APK publicado.
- Release publicada con `anuario-desktop.jar`, `anuario-android.apk`, `anuario-juego-windows.zip`, los PDF de manuales, proceso y defensa, y `SHA256SUMS.txt`.
- Pruebas: escritorio con 78 pruebas y 83,17 % de líneas (mínimo 80 %); backend con cobertura mínima del 85 %; prueba integrada del servidor con 82 comprobaciones correctas; SQL con `test_schema.sh`.
- Documentación completa en `docs/`: manuales, persistencia, decisiones, 14 diagramas UML, API (OpenAPI y Postman), proceso, defensa, decálogo y evidencias de backend, Android, Unity y escritorio.

## Pendientes y límites reales

Recogidos en [docs/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/README.md) y en las evidencias:

| Tema | Estado |
|---|---|
| Token del juego | Va cifrado, pero alguien con conocimientos podría extraerlo. Solo permite leer y se anula en el servidor |
| Unity en CI | No se compila en GitHub Actions por la licencia. Las pruebas EditMode se ejecutan a mano |
| Lector de pantalla del escritorio | Revisado con UI Automation; algunos controles propios de JavaFX se anuncian en inglés |
| Copias | Al cargar una copia se comparan todas las filas, pero no se recalcula la huella de los valores originales que una edición sustituyó |
| Release automática | No hay workflow de release; la `v1.0.0` se publicó a mano |
| Evidencias T-01 a T-36 | No están reunidas todas: hay evidencias de T-11, T-12, T-13, T-17, T-18, T-19, T-20 y T-26, además de la prueba integrada y las capturas de los tres clientes |
| Android en móvil real | Cámara y GPS se probaron en emulador; falta repetirlo en un móvil real |
| Juego | Falta jugar una partida completa y abrirlo en un PC sin Unity instalado |
| Proceso | PR grandes, sin revisión registrada en GitHub y con la mayoría de commits en los últimos días |

Volver al [índice de la wiki](Home).
