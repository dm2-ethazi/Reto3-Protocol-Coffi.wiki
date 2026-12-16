# Funcionalidades

## Escritorio (JavaFX)

Aplicación de gestión e informes. Está en la rama `feature/desktop`. La guía del código está en [docs/javafx-codigo.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/feature/desktop/docs/javafx-codigo.md).

- **Inicio de sesión**: portada con usuario y contraseña. El botón del ojo muestra u oculta la contraseña. Antes de entrar se puede abrir Ajustes para cambiar idioma, tema y dirección del servidor. La sesión se guarda en el perfil local. La primera vez usa `admin` / `admln`.
- **Roles**: solo las cuentas con rol `admin` ven el botón **Usuarios**.
- **Anuario**: tabla paginada con columnas Nombre, Casa, Rol, Especie y Actualizado. Ordena por columna, busca por nombre o alias y tiene índice de casas con número de personajes. Los filtros permiten combinar rol, género, patrónus y fecha de actualización. Paginación con tamaño configurable. Acciones: Nuevo, abrir ficha, Editar, Actualizar e Informe PDF.
- **Ficha**: cabecera con nombre, casa y rol; retrato; reproductor de vídeo (con pantalla completa); mapa esquemático de la ubicación; tabla de datos con marca «editado» en los campos modificados a mano; reseña; y acciones Editar, Editar reseña (se guarda en BaseX), Restaurar campos editados desde PotterDB, Informe PDF, Borrar (con confirmación y nombre del personaje), Actualizar y Volver.
- **Editor**: alta y modificación con listas de casas, roles, especies, géneros y patrónus. Valida antes de guardar: campos obligatorios, números, coordenadas en rango y nombre del lugar si hay ubicación.
- **Usuarios (solo admin)**: lista de cuentas como «usuario · rol · estado». Permite crear usuario (muestra el token fijo una sola vez), cambiar contraseña, cambiar rol, activar o desactivar, rotar token y borrar. Todas las acciones destructivas piden confirmación en una ventana propia. La ventana de contraseña muestra «Introduce la nueva contraseña» con el campo debajo y no deja guardar vacío. Tiene botón **Volver al anuario**.
- **Capas**: tres pestañas:
  - **Documentos**: selector de capa `json`, `csv`, `xml`, `binary` o `relational`. Lee por `GET /sources/{capa}/characters[/{slug}]`; puede indentar JSON y XML. En XML edita los seis campos documentales (`nacimiento`, `muerte`, `familia`, `puestos`, `titulos`, `resena`) y relee el documento guardado.
  - **Consultas**: lanza Q1–Q6 con sus variables contra `POST /sources/xml/query`. Q3 compara recuentos con PostgreSQL; Q4 pide confirmación si se vacía un campo; Q6 pide confirmación antes de borrar.
  - **Importación**: muestra el listado de importaciones o el informe de una ejecución por ID. Si la API no publica el listado, usa el detalle por ID.
- **Medios**: retrato, vídeo y ubicación en la ficha; la capa binaria permite consultar, subir y borrar retrato o vídeo.
- **Informes PDF (JasperReports)**: informe de una persona desde la ficha o desde el índice del Anuario, e informe de grupo con selección múltiple (por casa o por patrónus). Incluye miniatura, cabecera con fecha, paginación, marca de agua y resumen. Tiene vista previa paginada, impresión y guardado del PDF. Usa fuentes Inter, Open Sans y Noto Sans SC para japonés y chino.
- **Ajustes**: idioma (12 idiomas: es, en, eu, ca, gl, fr, de, it, pt, zh, ja, ru), tema claro u oscuro, escala de letra (100, 115 o 130 %), movimiento reducido, dirección del servidor, datos de la sesión y cerrar sesión con confirmación.
- **Ayuda y Acerca de**: ventana con todos los atajos agrupados por tipo y ventana con autores, tecnología y versión.
- **Atajos**: `F5` actualizar, `Ctrl+B` buscar, `F1` ayuda, `Alt` mostrar la lista de atajos, `Ctrl+1` Anuario, `Ctrl+2` o `Ctrl+,` Ajustes, `Esc` volver, `Ctrl+N` nuevo, `Ctrl+E` editar, `Ctrl+S` guardar, `Ctrl+0` ajustar vista previa.
- **Accesibilidad**: tema claro con contraste alto, foco visible (borde dorado), navegación completa con teclado, texto accesible para lectores de pantalla y ayuda emergente en los controles. Los estados y errores no dependen solo del color. La auditoría y sus límites están en [docs/evidencias/desktop-a11y.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/feature/desktop/docs/evidencias/desktop-a11y.md).
- **Log y errores**: el cliente escribe un log JSON en `~/.anuario-desktop/logs/`, con rotación de 1 MB × 5 y filtro de secretos. Cada error muestra el mensaje, el código y el `request_id` de la API. Los errores de red avisan de que no se pudo conectar con el servidor.

Alcance frente al contrato (§6.2): el contrato habla de siete pantallas, incluidas **Capas** y **Medios**, y de dos plantillas de informe. En esta rama existen Inicio, Anuario, Ficha, Editor, Capas, Ajustes y Usuarios, además de Ayuda y Acerca de. Los medios se ven en la ficha y se suben o borran en la capa binaria; no hay una pantalla Medios aparte. Las plantillas de informe son `informe-personaje.jrxml` e `informe-grupo.jrxml`. Los manuales `MANUAL_INSTALACION.md` y `MANUAL_USUARIO.md` están en la copia local pendientes de subir a la rama.

## Android (Kotlin y Jetpack Compose)

App de captura y consulta. Está en la rama `feature/android` y se detalla en su README.

- **Anuario**: búsqueda por nombre o alias, filtro por casa con etiqueta de color y nombre (incluida la opción «Sin casa»), contador y paginación reales, fichas con retrato, insignia de casa, rol y disponibilidad de retrato, vídeo y GPS. Estados de carga, vacío y error con `code` y `request_id`; permite reintentar o abrir Ajustes si es `UNAUTHORIZED`.
- **Ficha del personaje**: retrato, nombre, nombre original, casa, estado, rol, descripción, alias, varita y lugar muggle. Acciones rápidas de autorretrato, vídeo y GPS. Reproductor del vídeo servido por la API y trazabilidad del retrato.
- **Autorretrato muggle**: cámara (CameraX) con guía de recorte 1:1 o galería del sistema. Recorte cuadrado con zoom, reescalado a 1024 px y compresión JPEG/PNG. Valida antes de enviar: MIME real, lado mínimo de 512 px y máximo de 8 MB. Envía con `PUT /characters/{slug}/portrait` y muestra `sha256`, ancho y alto.
- **Vídeo mágico**: grabación con cámara y micrófono si hay permiso, temporizador visible `mm:ss / 01:00` y parada automática a los 60 s. Al terminar comprueba duración y tamaño reales (máximo 60 s y 64 MB), permite reproducirlo y lo sube.
- **GPS de lugar muggle**: obtiene la ubicación en tiempo real y propone un nombre con Geocoder. Valida coordenadas en rango y un nombre de 3 a 100 caracteres, y envía `PUT /characters/{slug}/location`.
- **Ajustes de conexión**: URL base, token, prueba de `/health`, idioma (español e inglés).
- **Accesibilidad**: etiquetas en todos los controles, objetivos táctiles de 44 a 48 dp, texto escalable, contraste alto y la casa siempre con nombre en texto además del color.
- **Permisos**: se piden en contexto. Si se deniegan, la app sigue funcionando y ofrece la galería.

Límites conocidos: solo consume la API; la subida de vídeo es una sola petición `PUT` (no usa el troceado de 5 MB del backend); no guarda copia local del anuario ni de los medios.

## Unity 3D «La Sala de los Retratos»

Proyecto Unity 6 (URP) de la rama `feature/unity-escenario`. Se detalla en su README.

- **Escena recorrible en primera persona**: escape room en una mazmorra bajo el colegio. El jugador consigue los emblemas de las cuatro casas, libera a Dobby, reúne las páginas sueltas, coge el anuario del atril y sale por la cripta.
- **Retratos y fichas desde la API**: los retratos de las paredes son alumnos; su nombre, foto y ficha se piden a la API. La escena no guarda los textos escritos a mano.
- **Controles**: WASD y ratón (o sticks en mando) para moverse y mirar; Mayús para correr; Espacio para saltar; E para usar, hablar o coger; 1, 2 y 3 con clic para los hechizos; Esc para pausa; F1 para calidad gráfica. La leyenda cambia sola entre teclado y mando.
- **Guardado**: la partida se guarda sola en `PlayerPrefs` (emblemas, llaves, páginas, Dobby, tiempo jugado). Hay una opción de menú para borrar el progreso.
- **Sin conexión**: el juego sigue funcionando con retratos en caché o un lienzo de repuesto. Un fallo de red no impide seguir recorriendo la sala.
- **Ajustes**: URL y token de la API, prueba de conexión, calidad gráfica, sonido, controles e idioma (español e inglés).
- **Pruebas**: pruebas EditMode de limpieza de texto que llega de la API.
- **Build**: Windows x86-64.

El contrato pide como mínimo una escena con al menos ocho personajes, interacción con expositores, ficha dinámica, feedback visual, cerrar y seguir, prefabs y build de Windows. El proyecto cumple esos puntos y amplía el recorrido con salas, objetos y hechizos.

## Backend y API

- **API propia** con paginación, CRUD de personajes, casas, medios, capas XML y binaria, consultas XML Q1–Q6, importación de PotterDB, CSV de 23 columnas, snapshots ANR1 v2 y mantenimiento (`verify`, `reconcile`, `rebuild`). El detalle está en [Uso de la API](API).
- **Cambios de `feature/api-desktop`** (pendientes de integrar en `develop`): vistas de solo lectura `/sources/json`, `/sources/csv` y `/sources/relational`; listado paginado `GET /imports`; restauración de campos editados con `POST /characters/{slug}/restore-source`; marcas XML de la ficha (`campos_editados_xml`); desglose de conservados por almacén en la importación.
- **Importación idempotente de PotterDB**: páginas crudas guardadas con sha256, normalización, emparejamiento por `potterdb_id` y `slug`, marcas por campo, lápidas que no resucitan y límites en las listas.
- **Un dueño por dato**: cada campo vive en una sola capa; no hay sincronización entre copias.
- **Medios**: validación de MIME real y tamaño, transcodificación de vídeo con FFmpeg, subida por trozos de 5 MB y entrega con `Range`/`ETag`.
- **Búsqueda**: por palabra o prefijo en nombre y alias, sin tildes ni mayúsculas, con orden por relevancia.
- **Logs y trazabilidad**: JSON con `request_id`, filtro de secretos y traza por capa.
- **Mantenimiento**: `verify`, `reconcile`, `rebuild` y snapshot binario con CRC32 y sha256.
- **Defensas**: límite de peticiones por cliente e IP, tamaño máximo de cuerpo, tokens por cliente con permisos y cuentas con contraseña para el escritorio.

## Diseño y accesibilidad

El contrato fija una identidad sobria inspirada en el anuario: papel, tinta y dorado, con los colores de las casas como acento. Los colores de casa nunca son el único portador de información: la casa siempre se escribe.

| Uso | Color | Nota |
|---|---|---|
| Fondo principal | Pergamino `#F5EFE1` | Escritorio y fichas |
| Texto principal | Tinta `#1B1B1B` | Contraste 15,0:1 |
| Cabeceras y acentos | Verde profundo `#1E3B2F` | Contraste 10,6:1 |
| Detalles y focos | Dorado `#B08D57` | Solo marcos e iconos |
| Gryffindor / Slytherin / Ravenclaw | `#7F0909` / `#1A472A` / `#0E1A40` | Etiquetas de casa |
| Hufflepuff | `#ECB939` con texto tinta | Etiquetas de casa |

El escritorio usa temas claro y oscuro, escala de letra, movimiento reducido y foco visible. La app Android usa tema Material 3 y objetivos táctiles amplios. Unity usa paneles opacos para el texto y texto alternativo en el HUD.

Evidencias del escritorio ya guardadas en `docs/evidencias/desktop/` (rama `feature/desktop`): accesibilidad (`desktop-a11y.md`) y maquetación (`maquetacion/README.md` y capturas en 12 idiomas, temas claro y oscuro). Queda pendiente la pasada manual con lector de pantalla y las evidencias globales de T-01 a T-36.

Volver al [índice de la wiki](Home).
