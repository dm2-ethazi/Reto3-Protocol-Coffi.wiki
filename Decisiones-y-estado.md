# Decisiones y estado

## Decisiones técnicas

| Tema | Decisión | Motivo |
|---|---|---|
| Propiedad del dato | Un dueño por dato; las demás capas no copian | Evita sincronizar copias y conflictos entre verdades. |
| Persistencia | Cinco formatos (JSON, CSV, XML, relacional y ANR1) más medios en ficheros | Cada formato resuelve una necesidad distinta: evidencia, intercambio, documento, verdad operativa, recuperación y bytes. |
| PostgreSQL objeto-relacional | `TIPO_UBICACION`, `TIPO_VARITA`, `TEXT[]` para alias y `JSONB` para `campos_editados`, sin ORM | El mecanismo debe ser del gestor de base de datos, no del lenguaje ni de una librería. |
| BaseX 11 | Colección `anuario/<casa>/<slug>.xml` con XSD y catálogo cerrado Q1–Q6 | Guarda los campos de estructura variable y permite validación y modificación persistente. El cliente no envía XQuery libre. |
| Snapshot ANR1 v2 | Paquete binario completo con manifiesto, CSV por tabla, XML, medios, índice, CRC32 y sha256 | Sirve para exportar, verificar y restaurar sin red. No es el almacén diario. Se descartaron ficheros sueltos como único almacén, `pickle`, `ObjectOutputStream`, volver a JSON y Protobuf/Avro. |
| Medios | Ficheros en `data/media` con metadatos en PostgreSQL y entrega con `Range`/`ETag` | Mantiene la base manejable y permite reproducir vídeo por tramos. Se descartó BLOB por tamaño y coste de servir; un almacén de objetos queda como evolución para más escala. |
| CSV | Se calcula en streaming desde PostgreSQL; no se guarda | No hay fichero ni caché que se puedan desfasar. |
| Importación | Idempotente por `potterdb_id`, páginas crudas guardadas con sha256 y emparejamiento por `potterdb_id` o `slug` | Repetirla no duplica y permite reimportar sin red. |
| Edición de campos de fuente | La marca vive en el almacén dueño: `campos_editados` en PostgreSQL y `control` en el XML | Un solo escritor por campo, sin fusión de tres vías ni bandeja de conflictos. |
| Restauración de campos | `POST /characters/{slug}/restore-source` quita la marca en el almacén dueño y vuelve al valor de la última importación; todo o nada | Cumple la consolidación con PotterDB (§4.2.2) sin copiar datos entre capas. Implementado en `feature/api-desktop`. |
| Borrados | Lápida `borrado_en`; los borrados no resucitan al reimportar | Mantiene la trazabilidad y evita que un borrado vuelva solo. |
| Búsqueda | Palabra o prefijo en nombre propio y alias, sin tildes ni mayúsculas, con funciones SQL e índices de trigramas | Evita resultados falsos por nombres descriptivos o alias prestados. |
| Capas de solo lectura | `json`, `csv` y `relational` se leen por `/sources/{capa}` y rechazan escrituras con `409 LAYER_READ_ONLY` | Cumple el contrato §3 y §4.8 sin duplicar la puerta de escritura. Implementado en `feature/api-desktop`. |
| Despliegue | Docker Compose con PostgreSQL, BaseX y API en el mismo PC; solo la API publica en `127.0.0.1:8000` | Coste cero, arranque reproducible y las bases no quedan expuestas. |
| Acceso público | Relevo en `relay/` (Worker y agente local por WebSocket 443) | La red del equipo bloquea el puerto 7844 que necesita Cloudflare Quick Tunnel. El túnel queda como alternativa (`scripts/tunel-coffi.ps1`). |
| Escritorio | JavaFX 21 en un único fat JAR para Windows y Linux; URL y token en Ajustes; log JSON sin secretos | Cumple «mismo programa en Linux y Windows» sin recompilar por máquina y deja rastro de errores. |
| Android | Kotlin y Jetpack Compose; cámara, vídeo de 60 s y GPS; URL y token en la app | Cliente nativo que captura y consulta sin copia local. |
| Unity | Unity 6 URP, escape room «La Sala de los Retratos» con fichas y retratos de la API | Escena recorrible, interacción y ficha dinámica; sin conexión usa caché o lienzo de repuesto. |
| Usuarios con contraseña | Tabla `usuario` con PBKDF2, token fijo y roles `admin` y `basico` | Extensión para el escritorio; el contrato deja fuera las cuentas con contraseña, y Android y Unity siguen con `API_TOKENS`. |
| Límites de listas | 3 alias, 5 familiares y 3 puestos | Acota el tamaño de filas y documentos; se aplica al importar, al editar y en el XSD. |

## Decisiones abiertas del contrato (§11.6)

| Tema | Responsable | Estado o nota |
|---|---|---|
| Visibilidad del repositorio | Equipo | Resuelta: el repositorio ya es público en `dm2-ethazi/Reto3-Protocol-Coffi`. |
| Congelación de PotterDB | Equipo | Última importación el día anterior al ensayo. |
| URL pública de la demo | Jairo | Resuelta con el relevo (`https://coffi-relay.coffi-anuario.workers.dev`) en lugar de Quick Tunnel por el bloqueo del puerto 7844. |
| Fechas de sprints, entrega y defensa | Profesorado | Se ajustan al calendario oficial. |
| Base XML nativa | Iván | BaseX 11; eXist-db como alternativa si falla. |
| `ffprobe` | Jairo | FFmpeg está en la imagen de la API; si no, se valida por metadatos MP4. |
| Licencia de Unity para CI | Iván y profesorado | Las pruebas de Unity se hacen en local y se adjuntan a la PR. |
| Edición desde Unity | Equipo | Solo lectura y captura; el CRUD vive en el escritorio y la API. |
| Personajes de Unity | Equipo y cliente | El equipo elige los personajes salvo petición del cliente. |
| Umbral de cobertura | Equipo | 85 % backend y 80 % escritorio con JaCoCo; revisable. |
| Protección de ramas | Jairo | El repositorio es público; faltan activar las reglas de protección de `main` y `develop` y la PR de entrega. |
| Medios y snapshot | Equipo | Medios en `data/media` con metadatos en PostgreSQL; ANR1 v2 es el snapshot de exportación y restauración con opción sin medios. |
| Edición por almacén y `potterdb_id` | Equipo | La marca vive donde vive el dato y la importación empareja por `potterdb_id`. |
| Traducciones del escritorio | Equipo | 12 idiomas; faltan 31 claves en diez idiomas y la comprobación estricta falla. |

## Estado del proyecto (16/12/2026)

Lo que hay en las ramas en esta fecha:

- **`develop`**: backend FastAPI completo con rutas de personajes, casas, medios, subidas por trozos, capas XML y binaria, consultas XML Q1–Q6, importación de PotterDB, CSV, snapshots ANR1, mantenimiento (`verify`, `reconcile`, `rebuild`), salud, traza y usuarios con contraseña. Migraciones SQL `001`–`013`, `compose.yaml`, `docker/basex/`, relevo en `relay/`, scripts de arranque y despliegue, `ci.yml`, hooks y `docs/ci.md`. Más de 40 archivos de pruebas.
- **`feature/api-desktop`**: sobre `develop`, añade capas de solo lectura `/sources/{json,csv,relational}`, listado `GET /imports`, `POST /characters/{slug}/restore-source`, marcas XML en la ficha (`campos_editados_xml`), migración `014` y pruebas `test_capas_y_restauracion.py`. Pendiente de integrar en `develop`.
- **`feature/desktop`**: cliente JavaFX 21 completo con Inicio (login), Anuario, Ficha, Editor, Capas (Documentos, Consultas e Importación), Ajustes, Usuarios, Ayuda y Acerca de; informes PDF con vista previa e impresión; 12 idiomas; accesibilidad; log JSON sin secretos; 22 archivos de pruebas JUnit/TestFX con JaCoCo al 80 %; workflow `desktop.yml`; `desktop/README.md`, `docs/javafx-codigo.md` y evidencias de accesibilidad y maquetación en `docs/evidencias/desktop/`. Los manuales `MANUAL_INSTALACION.md` y `MANUAL_USUARIO.md` están preparados en la copia local, pendientes de confirmar y subir a la rama.
- **`feature/android`**: app Kotlin y Jetpack Compose completa con anuario, ficha, autorretrato, vídeo de 60 s, GPS, ajustes y README.
- **`feature/unity-escenario`**: proyecto Unity 6 completo (escena, prefabs, scripts, pruebas, README e inglés como opción de idioma) con el escape room «La Sala de los Retratos».
- **`main`**: solo la estructura inicial. La integración de `develop` y de los clientes está pendiente.

Lo que pide el contrato y queda pendiente o parcial (revisar con el equipo antes de la entrega):

| Tema | Estado |
|---|---|
| Unir `develop`, `feature/api-desktop` y los clientes y abrir la PR de entrega a `main` | Pendiente. |
| Release v1.0.0 con fat JAR, APK y build de Windows adjuntos | Pendiente. No hay workflow de release en `.github/workflows/`. |
| Manuales del escritorio y documentación conjunta | `MANUAL_INSTALACION.md` y `MANUAL_USUARIO.md` están en la copia local pendientes de subir. Faltan `docs/persistencia.md`, `docs/decisiones.md`, `docs/proceso.md`, `docs/defensa.md` y el manual general del sistema. |
| Diagramas UML (`docs/uml/`) y API (`docs/api/` y `openapi/`) | Pendientes: diagramas Mermaid/PNG, copia de `openapi.json` y colección de peticiones. |
| Evidencias globales T-01 a T-36 | Pendiente de reunir capturas, consola y resultados del pipeline. El escritorio ya tiene evidencias de accesibilidad y maquetación en `docs/evidencias/desktop/`. |
| Traducciones y accesibilidad del escritorio | Faltan 31 claves i18n en diez idiomas (la comprobación estricta falla; usar `-Di18n.strict=false` mientras tanto) y la pasada manual con lector de pantalla. |
| Revisión del alcance de Unity y Android frente al contrato | El equipo debe confirmar que el escape room de Unity y los límites de Android (vídeo en una sola petición, sin pantalla Medios aparte en escritorio) se aceptan tal cual. |
| Reglas de protección de ramas | El repositorio es público; faltan activar las reglas de `main` y `develop` en GitHub. |
| Token de la demo | Revocar los tokens de prueba al terminar la defensa. |

Para confirmar el estado real de ramas y PR en cualquier momento: `git fetch`, `git branch -r`, `git log --oneline --graph --all` y la pestaña de pull requests e issues en GitHub.

Volver al [índice de la wiki](Home).
