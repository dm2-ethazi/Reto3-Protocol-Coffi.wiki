# Equipo y organización

## Equipo

El equipo Protocol-Coffi tiene tres integrantes. Cada uno tiene unas 70 horas asignadas y seis de los 18 issues del repositorio.

| Integrante | GitHub | Área principal | Módulos del contrato |
|---|---|---|---|
| Jairo Beneitez | [@jairoben](https://github.com/jairoben) | Núcleo de la API y CI, esquema PostgreSQL, relevo público, Android y release | I (esquema y trazabilidad), IV (errores y excepciones), V (PROM) |
| Carlos Méndez | [@CarlosMendez21](https://github.com/CarlosMendez21) | Repositorio PostgreSQL, CRUD y errores, importador, CSV, medios, escritorio y PDF | I (repositorio, importador y CSV), II (DEIN), IV (importador y CSV) |
| Iván Salazar | [@ivansalcole](https://github.com/ivansalcole) | BaseX con XSD y XQuery, snapshot ANR1, integridad, Unity, UML y documentación | I (BaseX y ANR1), III (Unity) |

Roles de Scrum:

- Iván Salazar facilita las ceremonias.
- Jairo Beneitez es el interlocutor de requisitos con el cliente.
- Los tres desarrollan y revisan cambios de los demás.

La persistencia está repartida para que los tres trabajen todas las capas: Jairo diseña el esquema objeto-relacional y la trazabilidad de la API; Carlos implementa el repositorio PostgreSQL, las consultas objeto-relacionales, el importador JSON y el CSV; Iván implementa BaseX con XSD y XQuery, ANR1 y la verificación de integridad.

## Sprints e hitos

Tres sprints de una semana, del 24 de noviembre al 15 de diciembre de 2026.

| Sprint | Fechas | Objetivo | Criterio de salida |
|---|---|---|---|
| Sprint 1 | 24/11 – 1/12 | Esqueleto vertical: API, esquema, repositorio, BaseX y ANR1 en pie. | Un personaje real recorre las tres capas con almacenamiento propio; `/health` y `/trace` responden. |
| Sprint 2 | 2/12 – 8/12 | Capas completas y los tres clientes conectados. | 23 operaciones probadas, Q1–Q6 ejecutadas y los tres clientes conectados. |
| Sprint 3 | 9/12 – 15/12 | Calidad, builds, documentación, ensayo y entrega. | Binarios y documentación, cobertura acreditada, cero credenciales en logs y demo ensayada dos veces. |

Hitos:

- **H1 · Esqueleto vertical** (fin del Sprint 1): un personaje recorre identidad, documento y medio; `/health` y `/trace` responden.
- **H2 · Capas completas** (fin del Sprint 2): las 23 operaciones responden y los tres clientes consultan y capturan.
- **H3 · Calidad y entrega** (fin del Sprint 3): cobertura y jobs en verde, cero credenciales, release v1.0.0 y demo ensayada dos veces.

Ceremonias: reuniones diarias de 10 a 15 minutos, planificación al inicio de cada sprint, revisión y retrospectiva al final. Si el tiempo aprieta, se recorta primero lo visual y nunca una capa ni una prueba de aceptación.

## Ramas y flujo de trabajo

Ramas principales:

- **`main`**: versión entregable. Solo recibe la pull request de entrega desde `develop`. Los hooks bloquean commits y push directos.
- **`develop`**: integración del sprint. Los hooks bloquean commits y push directos; cada cambio entra por pull request revisada.
- **`feature/*`**: una rama por apartado. Los issues se reparten dentro de cada rama y la rama se borra al integrar.

Reglas del contrato:

- Un issue por tarea, con criterio de aceptación y estimación.
- Commits atómicos en imperativo que citan el issue (`#N`).
- Pull request que cierra el issue (`Closes #N`), revisada por otro integrante.
- Nadie empuja directamente a `main` ni a `develop`.
- El análisis del proceso se hace con evidencias de GitHub (issues, pull requests, Network, Insights, Contributors y Actions), no con un recuento de commits.

Formato de commit que exige el hook `commit-msg`:

```text
tipo(ámbito): descripción (#issue)
```

Ejemplo: `feat(desktop): botón volver en Usuarios y mejoras en diálogos (#10)`.

Tipos admitidos: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore` y `revert`.

## Hooks locales

Los hooks están versionados en `.githooks/`. Se activan una vez por copia del repositorio:

```bash
git config core.hooksPath .githooks
```

| Hook | Qué comprueba |
|---|---|
| `pre-commit` | Bloquea commits en `main` y `develop`, espacios sobrantes, conflictos, JSON/TOML/YAML inválidos, ficheros de más de 2 MB y Ruff si hay Python en `backend/`. |
| `pre-push` | Bloquea el push directo a `main` y `develop` y lanza las pruebas rápidas del backend si existen. |
| `commit-msg` | Exige el formato `tipo(ámbito): descripción (#issue)`. |

En Windows los hooks se ejecutan con Git Bash. Si un hook no arranca, comprueba que tiene permiso de ejecución (`chmod +x .githooks/*`).

## Contenido de las ramas (16/12/2026)

| Rama | Contenido principal |
|---|---|
| `main` | Estructura inicial del repositorio (README y carpetas). |
| `develop` | Backend FastAPI completo, migraciones SQL `001`–`013`, `compose.yaml`, `docker/basex/`, `relay/`, `scripts/`, hooks, CI (`ci.yml`) y `docs/ci.md`. |
| `feature/api-desktop` | Sobre `develop`: capas de solo lectura `/sources/{json,csv,relational}`, listado `GET /imports`, `POST /characters/{slug}/restore-source`, marcas XML en la ficha, migración `014` y pruebas nuevas. Pendiente de integrar. |
| `feature/desktop` | Cliente JavaFX 21 completo: Inicio, Anuario, Ficha, Editor, Capas, Ajustes, Usuarios, Ayuda y Acerca de; informes PDF con vista previa e impresión; 12 idiomas; accesibilidad; log JSON; 22 archivos de pruebas JUnit/TestFX con JaCoCo; workflow `desktop.yml`; `README.md`, `docs/javafx-codigo.md` y evidencias de accesibilidad y maquetación. Los manuales `MANUAL_INSTALACION.md` y `MANUAL_USUARIO.md` están en la copia local pendientes de subir. |
| `feature/android` | App Android nativa (Kotlin y Jetpack Compose) y su README. |
| `feature/unity-escenario` | Proyecto Unity 6 completo: escena, prefabs, scripts, pruebas, README e inglés como opción de idioma. |
| Otras ramas de trabajo | `feature/api`, `feature/sql`, `feature/infra`, `feature/basex-anr1`, `feature/xquery-persistencia` y `feature/unity` (histórica). |

Las ramas cambian con el trabajo diario. Usa `git fetch` y `git branch -r` para ver el estado actual.

## Evidencias del proceso

El contrato pide analizar el desarrollo con las evidencias de GitHub:

- De issues y tablero: altas, cierres y tiempos por columna.
- De pull requests: tamaño, tiempo hasta la revisión y comentarios.
- De Network e Insights: ritmo de integración semanal.
- De Contributors: reparto real por área frente al planificado.
- De Actions: pull requests con checks fallidos y reintentos.

El documento `docs/proceso.md` con ese análisis y sus tres mejoras concretas está pendiente de redactar. El guion de la defensa va en `docs/defensa.md`. Las capturas de accesibilidad y maquetación del escritorio ya están en `docs/evidencias/desktop/` de la rama `feature/desktop`.

Volver al [índice de la wiki](Home).
