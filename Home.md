# Wiki del proyecto · Anuario Digital de Hogwarts

Bienvenido a la wiki del repositorio [dm2-ethazi/Reto3-Protocol-Coffi](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi).

Anuario Digital de Hogwarts del Reto 3 (modelo ETHAZI, DM2). El equipo Protocol-Coffi construye un backend con API, cinco formas de persistencia y tres clientes: escritorio JavaFX, Unity 3D y Android.

| Dato | Valor |
|---|---|
| Cliente | Departamento de IT de Hogwarts |
| Contrato técnico | Versión 3.5 (26 de noviembre de 2026) |
| Plazo | 3 semanas, del 24 de noviembre al 15 de diciembre de 2026 |
| Equipo | Protocol-Coffi (Jairo Beneitez, Carlos Méndez e Iván Salazar) |
| Repositorio | https://github.com/dm2-ethazi/Reto3-Protocol-Coffi |

## Páginas de la wiki

| Página | Qué contiene |
|---|---|
| [Equipo y organización](Equipo) | Integrantes, roles, sprints, ramas, issues y normas de trabajo. |
| [Arquitectura general](Arquitectura) | Clientes, API, persistencia, capas, recorrido del dato y despliegue. |
| [Módulos del proyecto](Modulos) | Qué hay en cada carpeta y en cada rama del repositorio. |
| [Puesta en marcha](Puesta-en-marcha) | Requisitos y arranque por componentes y apps: backend, PostgreSQL, BaseX, relevo, escritorio, Android y Unity. |
| [Uso de la API](API) | Direcciones, autenticación, rutas, ejemplos, consultas XML y errores. |
| [Base de datos](Base-de-datos) | PostgreSQL objeto-relacional, BaseX, CSV, medios, ANR1 y trazabilidad. |
| [Funcionalidades](Funcionalidades) | Qué hace cada cliente y qué funciones son transversales. |
| [Manuales de usuario](Manuales) | Enlaces a los manuales de instalación y de uso de cada módulo. |
| [Desarrollo y pruebas](Desarrollo) | Compilación, pruebas, CI, hooks y convenciones de código. |
| [Seguridad](Seguridad) | Tokens, roles, contraseñas, secretos, límites y medios. |
| [Problemas frecuentes](Problemas-frecuentes) | Errores habituales y cómo resolverlos. |
| [Decisiones y estado](Decisiones-y-estado) | Decisiones técnicas, decisiones abiertas y estado del proyecto. |
| [Glosario](Glosario) | Términos del contrato explicados en lenguaje sencillo. |

## Por dónde empezar

- **Si vienes nuevo al proyecto:** lee primero [Arquitectura general](Arquitectura) y después [Módulos del proyecto](Modulos).
- **Si vas a instalar y arrancar el sistema:** sigue [Puesta en marcha](Puesta-en-marcha).
- **Si vas a usar la aplicación de escritorio:** lee [Manuales de usuario](Manuales) y [docs/javafx-codigo.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/feature/desktop/docs/javafx-codigo.md).
- **Si vas a consumir la API:** empieza por [Uso de la API](API).
- **Si vas a desarrollar o revisar un cambio:** lee [Desarrollo y pruebas](Desarrollo) y [Equipo y organización](Equipo).

## Documentación de cada módulo

Algunos módulos tienen su propia documentación dentro de su carpeta y en su rama:

| Documento | Dónde está |
|---|---|
| Escritorio JavaFX: índice, arquitectura del código, accesibilidad y maquetación | [desktop/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/feature/desktop/desktop/README.md), [docs/javafx-codigo.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/feature/desktop/docs/javafx-codigo.md), [docs/evidencias/desktop-a11y.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/feature/desktop/docs/evidencias/desktop-a11y.md), [evidencias de maquetación](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/feature/desktop/docs/evidencias/desktop/maquetacion/README.md) (rama `feature/desktop`) |
| Manuales de instalación y uso del escritorio | `desktop/MANUAL_INSTALACION.md` y `desktop/MANUAL_USUARIO.md`: preparados en la copia local, pendientes de confirmar y subir a `feature/desktop` |
| API del backend | [backend/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/develop/backend/README.md) (rama `develop`; cambios nuevos en `feature/api-desktop`) |
| SQL y PostgreSQL | [sql/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/develop/sql/README.md) (rama `develop`) |
| Android | [android/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/feature/android/android/README.md) (rama `feature/android`) |
| Unity | [unity/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/feature/unity-escenario/unity/README.md) (rama `feature/unity-escenario`) |
| Integración continua y hooks | [docs/ci.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/develop/docs/ci.md) (rama `develop`) |

## Estado de esta wiki

Esta wiki describe el contrato técnico v3.5 y lo que hay en las ramas del repositorio a fecha del 16 de diciembre de 2026. Las páginas están en la pestaña **Wiki** de GitHub; no hay copias `.md` de la wiki dentro de `docs/` en el repositorio.

El contrato pide otros documentos dentro de `docs/`: manual general de instalación y uso, flujo y persistencia, decisiones técnicas, evidencias de pruebas, diagramas UML, colección de la API, análisis del proceso y guion de la defensa. El escritorio ya aporta `docs/javafx-codigo.md` y capturas en `docs/evidencias/desktop/` (accesibilidad y maquetación). Siguen pendientes `docs/uml/`, `docs/api/`, `docs/proceso.md`, `docs/defensa.md` y los documentos conjuntos de persistencia, decisiones y evidencias. Consulta [Decisiones y estado](Decisiones-y-estado) para ver qué falta.

Volver al [README del repositorio](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/README.md).
