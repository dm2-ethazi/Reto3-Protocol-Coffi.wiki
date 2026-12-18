# Glosario

Términos del contrato y del proyecto explicados en lenguaje sencillo.

| Término | Qué significa |
|---|---|
| **Anuario Digital** | Aplicación del Reto 3: catálogo de personajes de Hogwarts con tres clientes (escritorio, Android y juego Unity). |
| **PotterDB** | API externa de la que se importan los personajes. Se guarda su JSON original como evidencia. |
| **API** | Interfaz HTTP del backend (`/api/v1`) con la que se comunican los tres clientes. |
| **REST** | Estilo de API con recursos (por ejemplo `/characters`) y métodos HTTP (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`). |
| **FastAPI** | Framework de Python con el que está hecha la API. |
| **Uvicorn** | Servidor que ejecuta la aplicación FastAPI. |
| **PostgreSQL** | Base de datos relacional objeto-relacional donde viven personajes, casas, medios, importaciones, usuarios y sesiones. |
| **Objeto-relacional** | Base que añade objetos al modelo relacional: tipos compuestos, arrays e índices especiales. Aquí se usan `tipo_ubicacion`, `tipo_varita`, `alias text[]` con GIN y `jsonb`. |
| **Tipo compuesto** | Tipo de PostgreSQL con varios campos tratados como un solo valor, por ejemplo ubicación (latitud, longitud, nombre_lugar). |
| **ORM** | Capa que traduce objetos a tablas. El proyecto no la usa: el SQL está escrito a mano. |
| **GIN** | Índice de PostgreSQL que acelera búsquedas dentro de arrays y objetos. Se usa para buscar alias. |
| **CHECK / FK / UNIQUE** | Restricciones de la base: valor permitido, clave ajena y valor no repetido. |
| **Migración** | Fichero SQL numerado que cambia el esquema. Se aplica una vez y se registra con su checksum. |
| **BaseX** | Base de datos XML nativa. Guarda la ficha documental (nacimiento, muerte, familia, puestos, títulos y reseña) en una colección por casa. |
| **XQuery** | Lenguaje de consulta sobre XML de BaseX. El cliente solo elige entre las consultas Q1–Q6 del catálogo. |
| **XSD** | Esquema que define qué documentos XML son válidos. Un documento inválido no se guarda en BaseX. |
| **Q1–Q6** | Consultas del contrato: listar por casa, buscar texto, contar por casa, modificar un campo, validar y borrar. |
| **CSV** | Formato de texto con columnas separadas por comas. Se exporta en streaming con 23 columnas y se puede importar en modos `empty`, `merge` o `dry-run`. |
| **Lápida** | Marca de borrado lógico (`borrado_en`): el personaje no se borra de verdad y no reaparece al reimportar. |
| **Marca de edición** | Señal de que un campo se tocó a mano (`campos_editados` en PostgreSQL o `control/campo` en XML). Las importaciones la respetan. |
| **row_hash** | Huella de los campos de la fuente. Si no cambia, la importación no actualiza nada. |
| **ANR1** | Formato binario propio de copia de seguridad v2. Reúne tablas CSV, documentos XML y medios, con índice, CRC32 y sha256. No incluye cuentas ni sesiones. |
| **CRC32 / sha256** | Comprobaciones de integridad: CRC32 detecta daños y sha256 confirma el contenido. |
| **Snapshot / copia** | Fichero `.anr` generado en un momento concreto. Se crea, verifica y descarga con permiso de administración, y se recupera en el servidor con el anuario vacío. |
| **verify / reconcile / rebuild** | Modos de mantenimiento: comparar capas sin corregir, crear el XML que falte sin pisar lo existente y regenerar la copia binaria. |
| **Medio** | Retrato o vídeo de un personaje. Los bytes están en `data/media` y sus metadatos en la tabla `medio`. |
| **Range / ETag** | Cabeceras HTTP que permiten descargar un vídeo por partes y validar caché. |
| **Subida reanudable** | Subida de vídeo por trozos de 5 MB (`POST /uploads`, `PUT /uploads/{id}?offset=`) que se puede continuar tras un corte. |
| **ffprobe / FFmpeg** | Herramientas para leer propiedades del vídeo (duración, códec) y transcodificarlo. |
| **Sesión** | Permiso temporal que da la API al iniciar sesión. Caduca a las 12 horas o a los 30 días con «recordar». En la base solo está su SHA-256. |
| **Token** | Credencial Bearer. El escritorio y Android usan tokens de sesión; Unity usa un token fijo cifrado de solo lectura. |
| **Bearer** | Cabecera `Authorization: Bearer <token>` con la que se envía la credencial. |
| **PBKDF2** | Algoritmo lento con sal para guardar contraseñas hasheadas. La API usa PBKDF2-HMAC-SHA256 con 600 000 iteraciones. |
| **Rol básico / admin** | Básico consulta y edita personajes; admin también gestiona usuarios, importaciones, copias y mantenimiento. |
| **Cuenta protegida** | Cuenta `director` creada desde `.env` que no se puede borrar ni modificar desde las aplicaciones; solo en el servidor. |
| **Relevo** | Cloudflare Worker más un agente local que publican la API por HTTPS con un WebSocket saliente, sin abrir puertos del servidor. |
| **request_id** | Identificador único de cada petición; aparece en la respuesta y en el log para poder seguirla. |
| **Log JSON** | Registro estructurado, una línea JSON por evento, con rotación y filtrado de secretos. |
| **i18n** | Internacionalización. Escritorio y Android tienen 12 idiomas; Unity usa texto en pantalla. |
| **JavaFX / FXML** | Tecnología del cliente de escritorio y formato de sus vistas. |
| **Fat JAR** | Un solo archivo `.jar` con el código y todas sus dependencias, incluidas JavaFX para Windows y Linux. |
| **JasperReports / PDFBox** | Biblioteca que genera los informes PDF y biblioteca usada en las pruebas para leerlos. |
| **Monocle / TestFX** | Permiten probar la interfaz JavaFX sin pantalla. |
| **JaCoCo** | Mide la cobertura de las pruebas del escritorio. El mínimo es 80 % de líneas. |
| **Jetpack Compose / CameraX** | Tecnologías de la interfaz y la cámara de la app Android. |
| **Android Keystore** | Almacén cifrado de claves del dispositivo. Android guarda allí el token de sesión. |
| **Unity 6 / URP / Input System** | Motor y paquetes del juego «La Sala de los Retratos». |
| **Prefab** | Pieza reutilizable de Unity. La escena se monta con prefabs `MOD_*` por sala. |
| **EditMode** | Modo de pruebas de Unity que se ejecuta sin arrancar el juego. |
| **CI / workflow** | Integración continua: trabajos automáticos de GitHub Actions en cada push o pull request. |
| **Hook** | Script local de Git que valida commits, push o mensajes antes de completarlos. |
| **Sprint** | Periodo corto de trabajo con un objetivo y un criterio de salida. |
| **Release v1.0.0** | Entrega publicada en GitHub con los binarios, los manuales en PDF y las huellas SHA256. |
