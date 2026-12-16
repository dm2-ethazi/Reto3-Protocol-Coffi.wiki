# Glosario

Términos que aparecen en el contrato y en esta wiki, explicados en lenguaje sencillo.

## Conceptos generales

| Término | Significado |
|---|---|
| API / ruta | Puerta de entrada del servidor. Las aplicaciones piden o envían datos a direcciones como `/api/v1/characters`. |
| Token (Bearer) | Clave de acceso que lleva cada aplicación en sus peticiones. Se puede anular sin afectar a las demás. |
| Backend / servidor | Programa central que guarda los datos, aplica las reglas y responde a las aplicaciones. |
| Docker Compose / contenedor | Forma de arrancar el servidor y las bases de datos con un solo comando, aislados entre sí. |
| Relevo | Programa que publica la API en internet. En este proyecto hay un Worker de Cloudflare y un agente local que abren una conexión saliente y reenvían las peticiones. |
| Túnel Cloudflare (Quick Tunnel) | Puente cifrado que permite al móvil llegar al servidor desde internet sin abrir el router ni contratar un dominio. Es la alternativa al relevo. |
| HTTPS | Conexión cifrada entre la aplicación y el servidor. |
| Red local (LAN) | Red de un mismo lugar (aula, casa). La API va sin cifrar; solo se usa en redes de confianza. |

## Formatos y datos

| Término | Significado |
|---|---|
| JSON | Formato de texto con llaves y comillas en el que PotterDB entrega los datos y en el que responde la API. |
| CSV | Tabla en texto separada por comas que se abre con una hoja de cálculo. |
| XML | Documento con etiquetas. Aquí guarda la ficha documental de cada personaje. |
| XSD | Reglas que debe cumplir un documento XML. |
| XQuery | Lenguaje para consultar y modificar documentos XML. |
| BaseX | Base de datos especializada en documentos XML. |
| PotterDB | API externa de la que se importan los personajes. Solo se consulta al importar. |
| Un dueño por dato | Regla de diseño: cada campo tiene una sola capa dueña y las demás no lo copian. |
| Consolidación | Regla que decide qué campos manda la fuente externa y cuáles la aplicación al reimportar. No es sincronización entre formatos. |
| Snapshot ANR1 / CRC32 | Paquete binario del anuario completo (manifiesto, CSV, XML, medios e índice). El CRC32 detecta si un byte ha cambiado. |
| SHA256 | Huella digital de un contenido. Sirve para comparar dos datos sin abrirlos. |
| PostgreSQL | Base de datos principal del anuario; manda en la identidad y las relaciones. |
| Objeto-relacional / tipo compuesto | Capacidad de PostgreSQL de guardar un dato con partes (latitud, longitud, lugar) en una sola columna. |
| Array / índice GIN | Lista de valores en una columna (los alias) y el índice que permite buscar dentro de ella rápido. |
| ORM | Librería que traduce objetos del programa a tablas. Este proyecto no la usa como mecanismo objeto-relacional. |
| `slug` | Identificador legible y estable de un personaje (`harry-potter`). |
| `potterdb_id` | Identificador del personaje en PotterDB. Es único y sobrevive a un cambio de `slug`. |
| `import_id` / `row_hash` | Número de la importación de la que sale un dato y huella de su contenido para comparar. |
| Lápida | Marca `borrado_en` que indica que un personaje está borrado. Impide que resucite al reimportar. |
| `campos_editados` | Lista (en JSON) de los campos de PostgreSQL que una persona ha editado a mano. |
| `control` | Elemento del XML que marca los campos documentales editados a mano. |
| Restaurar campo de fuente | Devolver un campo editado a su valor de PotterDB con `POST /characters/{slug}/restore-source`; quita la marca en el almacén dueño. |
| Capa de solo lectura | Capa que se puede consultar por la API pero no modificar; aquí JSON, CSV y relacional en `/sources`. |
| CRUD | Crear, leer, actualizar y borrar. |
| Idempotente | Que repetir la operación no cambia el resultado ni duplica datos. |
| Migración | Fichero SQL numerado que cambia el esquema de la base de datos. |
| Q1–Q6 | Catálogo cerrado de las seis consultas XML que permite la API. |

## Aplicaciones y herramientas

| Término | Significado |
|---|---|
| Fat JAR | Programa de escritorio empaquetado en un solo fichero con todas sus dependencias. |
| APK | Fichero instalable de una aplicación Android. |
| Build | Ejecutable generado de un proyecto, por ejemplo el de Unity para Windows. |
| Maven | Herramienta que compila y empaqueta el cliente de escritorio. |
| `uv` | Herramienta que instala dependencias y ejecuta órdenes de Python en el backend. |
| JasperReports | Herramienta que genera los informes PDF a partir de una plantilla. |
| `ffprobe` | Herramienta que mide la duración real de un vídeo en el servidor. |
| Range / ETag | Mecanismos para descargar un vídeo por partes y saber si ha cambiado. |
| Log / `request_id` | Registro de actividad del servidor. Cada petición tiene un número (`request_id`) para seguirla. |
| Javadoc | Formato de comentarios de Java que genera documentación del código. |
| PBKDF2 | Algoritmo que convierte una contraseña en un hash para guardarla sin texto claro. |
| Token fijo | Token que se asigna a una cuenta y no cambia hasta que se rota. |

## Trabajo y evaluación

| Término | Significado |
|---|---|
| Repositorio, issue, rama, PR | Almacén del código, tarea, línea de trabajo separada y petición para integrar un cambio revisado. |
| CI/CD / pipeline | Comprobaciones automáticas que se ejecutan en cada cambio y, en la entrega final, publican la versión. |
| Cobertura | Porcentaje del código que ejecutan las pruebas automáticas. El escritorio usa JaCoCo (mínimo 80 %). |
| JUnit / TestFX | Bibliotecas de pruebas de Java y de interfaces JavaFX usadas en el escritorio. |
| Hooks | Scripts locales de Git que bloquean commits o push que no cumplen las reglas. |
| Sprint | Periodo corto de trabajo (aquí, una semana) con un objetivo. |
| Scrum | Forma de organizar el trabajo en sprints, con reuniones diarias, planificación, revisión y retrospectiva. |
| Definition of Done | Lista de condiciones que debe cumplir una tarea para darse por terminada. |

## Unity

| Término | Significado |
|---|---|
| Prefab | Pieza reutilizable de Unity (un expositor, una antorcha). |
| Input System | Sistema de controles de Unity para teclado, ratón y mando. |
| Raycast | Rayo invisible que sale de la cámara y detecta con qué objeto choca; sirve para saber a qué mira el jugador. |
| URP | Canal de render de Unity usado por el proyecto. |
| EditMode (pruebas) | Pruebas de Unity que se ejecutan dentro del editor sin arrancar el juego. |

## Diseño y documentación

| Término | Significado |
|---|---|
| WCAG / contraste AA | Norma de accesibilidad; AA exige un contraste mínimo de 4,5:1 en el texto. |
| Mermaid | Lenguaje de texto para describir diagramas que se convierten en imagen. Permite versionarlos y revisarlos en las PR. |
| UML / caso de uso | Lenguaje estándar de diagramas. Un caso de uso es algo que un usuario consigue hacer con el sistema. |
| Accesibilidad | Que una persona pueda usar la aplicación con teclado, lector de pantalla, contraste alto o texto grande. |

Volver al [índice de la wiki](Home).
