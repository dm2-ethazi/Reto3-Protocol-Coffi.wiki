# Wiki del proyecto · Anuario Digital de Hogwarts

Bienvenido a la wiki del repositorio [dm2-ethazi/Reto3-Protocol-Coffi](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi).

El equipo Protocol-Coffi construye el Anuario Digital de Hogwarts del Reto 3 (modelo ETHAZI, DM2): una API con cinco formas de persistencia y tres clientes (escritorio JavaFX, juego Unity y app Android).

| Dato | Valor |
|---|---|
| Cliente | Departamento de IT de Hogwarts |
| Contrato técnico | Versión 3.5 (26 de noviembre de 2026) |
| Plazo | Del 24 de noviembre al 18 de diciembre de 2026 |
| Equipo | Protocol-Coffi (Jairo Beneitez, Carlos Méndez e Iván Salazar) |
| Repositorio | https://github.com/dm2-ethazi/Reto3-Protocol-Coffi |
| Versión entregada | `v1.0.0` (tag sobre `main`, 18 de diciembre de 2026) |

## Estado actual

La rama `main` tiene la versión entregable y `develop` la integración; las dos tienen el mismo contenido. `main` va por delante del tag `v1.0.0`: incluye el icono definitivo y el botón del micrófono de Android, que el APK publicado ya lleva. Todo el código, la documentación y las evidencias están integrados en `main`. En el remoto quedan ramas `feature/*` y `fix/*` antiguas: casi todas están fusionadas en `main` y las dos que no lo están (`feature/api` y `feature/api-desktop`) son instantáneas viejas cuyo contenido ya quedó integrado o sustituido. No hay trabajo pendiente en ellas.

La release [v1.0.0](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/releases/tag/v1.0.0) incluye:

- `anuario-desktop.jar` (Windows y Linux), `anuario-android.apk` y `anuario-juego-windows.zip`.
- `Manual-de-instalacion.pdf`, `Manual-de-uso.pdf`, `Analisis-del-proceso.pdf` y `Guion-de-la-defensa.pdf`.
- `SHA256SUMS.txt` con las huellas de los binarios.

![Despliegue](https://raw.githubusercontent.com/dm2-ethazi/Reto3-Protocol-Coffi/main/docs/uml/01-despliegue.png)

## Páginas de la wiki

| Página | Qué contiene |
|---|---|
| [Equipo y organización](Equipo) | Integrantes, reparto real del trabajo, ramas, issues, hooks y análisis del proceso. |
| [Arquitectura general](Arquitectura) | Clientes, API, persistencia, capas, recorrido del dato y despliegue. |
| [Módulos del proyecto](Modulos) | Qué hay en cada carpeta del repositorio. |
| [Puesta en marcha](Puesta-en-marcha) | Requisitos y arranque del servidor, el relevo y las tres aplicaciones. |
| [Uso de la API](API) | Autenticación, rutas, capas, consultas XML y errores. |
| [Base de datos](Base-de-datos) | PostgreSQL objeto-relacional, BaseX, CSV, medios, ANR1 y trazabilidad. |
| [Funcionalidades](Funcionalidades) | Qué hace cada cliente y qué funciones son transversales. |
| [Manuales de usuario](Manuales) | Enlaces a los manuales y a la documentación de cada módulo. |
| [Desarrollo y pruebas](Desarrollo) | Compilación, pruebas, CI, hooks y convenciones. |
| [Seguridad](Seguridad) | Sesiones, permisos, contraseñas, token del juego, límites y secretos. |
| [Problemas frecuentes](Problemas-frecuentes) | Errores habituales y cómo resolverlos. |
| [Decisiones y estado](Decisiones-y-estado) | Decisiones técnicas, diferencias con el contrato y pendientes reales. |
| [Glosario](Glosario) | Términos del proyecto explicados en lenguaje sencillo. |

## Documentación dentro del repositorio (rama `main`)

La wiki resume el proyecto. La documentación completa está en `docs/` y en el README de cada módulo:

| Documento | Qué contiene |
|---|---|
| [docs/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/README.md) | Índice de toda la documentación y evidencias. |
| [docs/instalacion.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/instalacion.md) | Manual de instalación del servidor y de las tres aplicaciones. |
| [docs/uso.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/uso.md) | Manual de uso del escritorio, Android y el juego, con capturas. |
| [docs/persistencia.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/persistencia.md) | Flujo del dato y qué guarda cada capa. |
| [docs/decisiones.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/decisiones.md) | Decisiones técnicas y diferencias respecto al contrato. |
| [docs/uml/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/uml/README.md) | 14 diagramas UML en Mermaid (`.mmd`) y PNG. |
| [docs/api/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/api/README.md) | `openapi.json`, colección de Postman y script que la regenera. |
| [docs/proceso.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/proceso.md) | Análisis del trabajo en Git con cifras y mejoras. |
| [docs/defensa.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/defensa.md) | Guion de la demostración y preguntas previsibles. |
| [docs/decalogo.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/decalogo.md) | El decálogo del buen programa aplicado al proyecto. |
| [docs/javafx-codigo.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/javafx-codigo.md) | Arquitectura y recorrido del cliente JavaFX. |
| [docs/ci.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/ci.md) | Integración continua y hooks. |

## Por dónde empezar

- **Si vienes nuevo al proyecto:** lee primero [Arquitectura general](Arquitectura) y después [Módulos del proyecto](Modulos).
- **Si vas a instalar y arrancar el sistema:** sigue [Puesta en marcha](Puesta-en-marcha).
- **Si vas a usar una aplicación:** consulta [Manuales de usuario](Manuales).
- **Si vas a consumir la API:** empieza por [Uso de la API](API).
- **Si vas a desarrollar o revisar un cambio:** lee [Desarrollo y pruebas](Desarrollo) y [Equipo y organización](Equipo).

## Estado de esta wiki

Esta wiki se actualizó el 18 de diciembre de 2026 a partir de `main` (`951c48c`, posterior al tag `v1.0.0`). Las páginas enlazan a los documentos del repositorio para que cualquier dato se pueda comprobar en su fuente.
