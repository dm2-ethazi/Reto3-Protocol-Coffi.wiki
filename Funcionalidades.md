# Funcionalidades

Qué hace cada aplicación del Anuario Digital de Hogwarts. El manual de uso completo, con capturas, está en [docs/uso.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/uso.md).

| | Escritorio | Android | Juego |
|---|---|---|---|
| Buscar y ver fichas | Sí | Sí | Retratos de la sala |
| Crear, editar y borrar | Sí | No | No |
| Subir foto, vídeo y lugar | Foto y vídeo | Sí, con cámara y GPS | No |
| Informes PDF | Sí | No | No |
| Usuarios y copias | Con cuenta de administración | No | No |
| Capas de datos y consultas Q1–Q6 | Sí | No | No |

Hay dos tipos de cuenta: la **básica** consulta y edita personajes; la de **administración** gestiona además usuarios, importaciones, copias y mantenimiento.

## Escritorio (JavaFX 21)

Cliente de escritorio para Windows y Linux en un solo fat JAR.

- **Inicio de sesión:** usuario y contraseña; la sesión no se guarda al cerrar el programa.
- **Anuario:** búsqueda por nombre o alias, filtros por casa y rol, paginación y ficha con doble clic o Intro.
- **Ficha:** datos, retrato, vídeo y mapa esquemático con la ubicación; distintivo **Editado** y restauración de campos al valor de PotterDB.
- **CRUD:** crear, editar y borrar personajes; el editor valida los campos y marca los cambios para que las importaciones los respeten. La baja es lógica.
- **Medios:** desde Capas → Binaria se suben retratos (JPG o PNG) y vídeos (MP4 de hasta 60 s) y se borran.
- **Capas:** Documentos (JSON, CSV, XML, binaria y relacional; en XML se edita la reseña y otros campos documentales), Consultas Q1–Q6 con confirmación en Q6 y en Q4 con valor vacío, e Importación con el estado y los cambios propios conservados.
- **Informes PDF con JasperReports:** selección de personas, informe individual o agrupado, vista previa paginada, guardar e imprimir. El PDF lleva etiquetado, idioma y texto alternativo.
- **Copias de seguridad (administración):** crear, verificar y descargar ficheros `.anr` con tablas, XML y medios (sin cuentas).
- **Usuarios (administración):** crear cuentas, cambiar contraseña o rol, activar, desactivar, borrar y cerrar sesiones. La cuenta protegida solo se cambia en el servidor.
- **Ajustes, ayuda y accesibilidad:** 12 idiomas, tema claro u oscuro, reducción de movimiento, navegación completa por teclado, foco visible, contraste AA, nombres para lector de pantalla y tamaños de objetivo de al menos 32 px.
- **Atajos:** F1 (ayuda), mantener Alt (Ribbon Tips: muestra la combinación de teclas encima de cada botón o campo), Ctrl+B (buscar), Ctrl+N (nuevo), F5 (actualizar) y Esc (cerrar o volver).

![Escritorio](https://raw.githubusercontent.com/dm2-ethazi/Reto3-Protocol-Coffi/main/docs/evidencias/desktop/maquetacion/es-light-anuario-1024x700.png)

La arquitectura del código está en [docs/javafx-codigo.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/javafx-codigo.md).

## Android (Kotlin y Jetpack Compose)

App nativa para Android 8.0 o posterior. No guarda copia local del anuario: todo pasa por la API `/api/v1`.

- **Sesión:** usuario y contraseña; el token de sesión se guarda cifrado con AES-256-GCM en Android Keystore. La sesión dura hasta 30 días con «recordar». Se cierra desde Ajustes.
- **Anuario:** búsqueda por nombre o alias, filtro por casa (con nombre y color), paginación con «Cargar más», ficha con retrato, casa, rol y disponibilidad de foto, vídeo y lugar.
- **Autorretrato:** cámara con guía 1:1 o galería del sistema; recorte con zoom, reescalado a 1024 px, compresión y validación (MIME real, mínimo 512 px, máximo 8 MB) antes de subir. WebP se convierte a JPEG.
- **Vídeo mágico:** grabación con CameraX, temporizador visible y parada automática a los 60 s; vista previa antes de enviar; subida reanudable por trozos de 5 MB. Si se corta la conexión o se cierra la app, queda pendiente y se puede **Continuar subida**.
- **Lugar muggle (GPS):** ubicación en tiempo real con `FusedLocationProviderClient`, mapa esquemático, búsqueda por geocodificador, presets y validación de coordenadas y nombre. No se envía nada hasta guardar.
- **Accesibilidad:** 12 idiomas, etiquetas en todos los controles, regiones vivas, objetivos táctiles de 48 dp, texto escalable (probado al 200 %) y sin depender solo del color.

![Android](https://raw.githubusercontent.com/dm2-ethazi/Reto3-Protocol-Coffi/main/docs/evidencias/android/02-anuario.png)

## Juego Unity 6: La Sala de los Retratos

Escape room en primera persona (URP) para Windows de 64 bits.

- **Objetivo:** conseguir los emblemas de las cuatro casas (las llaves voladoras abren sus jaulas), liberar a Dobby, reunir las páginas de los cofres, coger el anuario del atril, leer la última página y escapar por la cripta.
- **Retratos vivos:** los retratos de las paredes son personas del anuario. Al acercarse y pulsar **E** muestran nombre, casa, rol, foto y descripción que llegan de la API. Si el personaje se borra, aparece un lienzo de repuesto y «Ficha no disponible» sin bloquear el juego.
- **Controles:** WASD y ratón, o mando (Xbox/PlayStation). Correr, saltar, usar, tres hechizos (Rayo, Lumos, Abrir) y pausa. La leyenda se muestra abajo a la derecha y cambia entre teclado y mando.
- **Guardado y opciones:** la partida se guarda sola en `PlayerPrefs`; los ajustes de gráficos, sonido y controles van aparte. **Nueva partida** y **Continuar** desde el menú principal.
- **Conexión:** dirección y token van cifrados en la build. El token de Unity es de solo lectura y se puede anular en el servidor. Sin conexión usa los últimos retratos guardados o un lienzo de repuesto.
- **Escena:** `Sala.unity` con prefabs por sala, arquitectura estática, oclusión y menú **Anuario** del editor para preparar escena, comprobar apoyos, medir rendimiento y borrar progreso.

![Juego](https://raw.githubusercontent.com/dm2-ethazi/Reto3-Protocol-Coffi/main/docs/evidencias/unity/03-ficha-harry.jpg)

## Funciones transversales

- **Búsqueda:** nombre propio y alias por palabra o prefijo, sin tildes ni mayúsculas; solo nombres propios y sin alias prestados.
- **Edición sin conflictos:** cada dato tiene un dueño; las importaciones respetan lo editado y `restore-source` devuelve el valor original.
- **Medios:** retratos y vídeos de hasta 60 s con ficheros en `data/media`, `Range`/`ETag`, validación real de contenido y subida reanudable de vídeo.
- **Copias:** ANR1 v2 con índice, CRC32 y sha256, creada, verificada y descargada con permiso de administración. Los datos se recuperan en el servidor, con el anuario vacío.
- **Logs:** JSON por línea con `request_id`, nivel, ruta, estado y duración; nunca incluyen tokens ni contraseñas.
- **Accesibilidad:** misma lista de criterios para los tres clientes (contraste, teclado, foco visible, lector de pantalla, tamaño de objetivo, movimiento reducido). El escritorio tiene auditoría propia en [docs/evidencias/desktop-a11y.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/evidencias/desktop-a11y.md).
