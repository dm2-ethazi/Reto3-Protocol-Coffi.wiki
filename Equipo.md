# Equipo y organización

## Equipo

El equipo Protocol-Coffi tiene tres integrantes. Cada uno tenía unas 70 horas asignadas y seis de los 18 issues iniciales del repositorio.

| Integrante | GitHub | Área principal | Módulos del contrato |
|---|---|---|---|
| Jairo Beneitez | [@jairoben](https://github.com/jairoben) | Núcleo de la API y CI, esquema PostgreSQL, relevo público, Android y release | I (esquema y trazabilidad), IV (errores y excepciones), V (PROM) |
| Carlos Méndez | [@CarlosMendez21](https://github.com/CarlosMendez21) | Repositorio PostgreSQL, CRUD y errores, importador, CSV, medios, escritorio y PDF | I (repositorio, importador y CSV), II (DEIN), IV (importador y CSV) |
| Iván Salazar | [@ivansalcole](https://github.com/ivansalcole) | BaseX con XSD y XQuery, snapshot ANR1, integridad, Unity, UML y documentación | I (BaseX y ANR1), III (Unity) |

La persistencia está repartida para que los tres trabajen todas las capas: Jairo diseña el esquema objeto-relacional y la trazabilidad de la API; Carlos implementa el repositorio PostgreSQL, las consultas objeto-relacionales, el importador JSON y el CSV; Iván implementa BaseX con XSD y XQuery, ANR1 y la verificación de integridad.

Para la defensa, el reparto de temas es: API, SQL y Android (Jairo); repositorio de datos, importador, CSV y escritorio (Carlos); BaseX, XQuery, ANR1 y Unity (Iván). Cada persona debe poder explicar también una parte que no hizo.

## Reparto real del trabajo

El análisis del proceso está en [docs/proceso.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/proceso.md), con cifras del 18/12/2026 sobre `develop` (`8a3fb82`), antes de las PR de cierre.

- **SQL, Android y Unity** siguieron el plan. El coste es que cada una la conoce sobre todo una persona.
- **El backend** fue realmente compartido: API, PostgreSQL y BaseX pasaron por los tres integrantes.
- **El escritorio** lo empezó Carlos y lo terminó Jairo. **La documentación** también cambió de manos.

## Ramas y flujo de trabajo

- **`main`**: versión entregable. Recibe la pull request de entrega desde `develop` y lleva el tag `v1.0.0`.
- **`develop`**: integración del sprint.
- **`feature/*` y `fix/*`**: una rama por apartado o corrección. Se borra al integrar. En el remoto quedan algunas ramas antiguas; casi todas están fusionadas y las dos que no (`feature/api` y `feature/api-desktop`) son instantáneas viejas ya superadas por `main`.

Normas de trabajo del contrato:

- Un issue por tarea, con criterio de aceptación y estimación.
- Commits atómicos en imperativo que citan el issue (`#N`).
- Pull request que cierra el issue (`Closes #N`), revisada por otro integrante.
- Nadie empuja directamente a `main` ni a `develop`.
- El análisis del proceso se hace con evidencias de GitHub (issues, pull requests, Network, Insights, Contributors y Actions).

Formato de commit que exige el hook `commit-msg`:

```text
tipo(ámbito): descripción (#issue)
```

Ejemplo: `feat(desktop): muestra Ribbon Tips en todas las pantallas con atajo (#10)`.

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

## Lo que el proceso muestra y lo que mejoraríamos

Del análisis en `docs/proceso.md`:

- La división por apartados funcionó, pero falló la integración: PR demasiado grandes, ninguna revisión escrita en GitHub y el 49 % de los commits en los últimos días.
- De las 14 PR fusionadas que analiza el documento, 5 las fusionó otra persona y ninguna tiene revisión registrada. El tamaño va de 4 líneas a más de 12 800.
- La protección de `main` y `develop` dependía de hooks locales, que se pueden saltar.
- 106 de 166 commits no citan su tarea; el historial se reescribió una vez; se versionaron archivos generados y un token de lectura de Unity que ya se ha retirado y sustituido en el servidor.

Tres mejoras propuestas:

1. PR de menos de 400 líneas, una por tarea.
2. Una aprobación obligatoria de otra persona, exigida por GitHub.
3. Integrar cada semana el recorrido completo, del importador a un cliente.
