# Manuales de usuario

Toda la documentación vive en la rama `main` del repositorio, dentro de `docs/` y en el README de cada módulo. La release `v1.0.0` incluye además estas versiones en PDF: `Manual-de-instalacion.pdf`, `Manual-de-uso.pdf`, `Analisis-del-proceso.pdf` y `Guion-de-la-defensa.pdf`.

## Documentación general

| Documento | Contenido |
|---|---|
| [docs/instalacion.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/instalacion.md) | Requisitos, servidor con Docker, primera importación, relevo, escritorio, Android, juego, copias, actualización y problemas. |
| [docs/uso.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/uso.md) | Recorrido por el escritorio, Android y el juego, con capturas y mensajes frecuentes. |
| [docs/persistencia.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/persistencia.md) | Qué guarda cada capa, flujo de PotterDB a pantalla y mantenimiento. |
| [docs/decisiones.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/decisiones.md) | Decisiones técnicas, alternativas descartadas y diferencias con el contrato. |
| [docs/uml/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/uml/README.md) | Diagramas de despliegue, componentes, clases, casos de uso, secuencias y actividad. |
| [docs/api/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/api/README.md) | Esquema OpenAPI, colección de Postman y cómo probarla. |
| [docs/proceso.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/proceso.md) | Análisis del trabajo en Git y propuestas de mejora. |
| [docs/defensa.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/defensa.md) | Guion de 20 minutos y preguntas previsibles. |
| [docs/javafx-codigo.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/javafx-codigo.md) | Arquitectura del cliente JavaFX para la defensa. |
| [docs/ci.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/ci.md) | Workflows y hooks. |

## Manuales por componente

### Escritorio JavaFX

- [desktop/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/desktop/README.md): compilación, ejecución, pruebas y formato del log JSON.
- [docs/instalacion.md · Escritorio](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/instalacion.md#4-escritorio): descargar el JAR, ejecutarlo con Java 21 y compilarlo para otro servidor.
- [docs/uso.md · Escritorio](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/uso.md#escritorio): iniciar sesión, buscar, editar, medios, Capas, informes, copias, usuarios, atajos y accesibilidad.
- Evidencias: [aceptación](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/evidencias/desktop/README.md), [accesibilidad](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/evidencias/desktop-a11y.md), [maquetación](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/evidencias/desktop/maquetacion/README.md), [medios](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/evidencias/desktop/medios/README.md), [restaurar e importación](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/evidencias/desktop/restaurar/README.md) y [log sin secretos](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/evidencias/desktop/log-cliente/README.md).

Resumen: descarga `anuario-desktop.jar` de la última release, ejecútalo con Java 21 y entra con tu cuenta. La dirección del servidor va fijada al compilar. Los ficheros locales están en `~/.anuario-desktop/`: `config.properties` (idioma, tema y preferencias, sin sesión) y `logs/` (JSON rotado, sin contraseñas).

### Backend

- [backend/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/backend/README.md): arranque con `uv` y Docker, actualización desde la migración `015`, sesiones y permisos, defensas contra abuso, rutas, CSV, importación de PotterDB, BaseX y narrativa, capa XML y Q1–Q6, mantenimiento, calidad, formato ANR1 v2, repositorio PostgreSQL, usuarios y CLI.
- Evidencia: [prueba integrada del servidor](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/evidencias/backend/README.md), con 82 comprobaciones correctas.

### SQL y PostgreSQL

- [sql/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/sql/README.md): orden de las migraciones `001`–`016`, cómo aplicar `sql/apply.sh`, mantenimiento de listas del XML, consultas Q1–Q5, límites de EXPLAIN y decisiones del esquema (23 columnas, tipos compuestos, alias GIN).

### Android

- [android/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/android/README.md): requisitos (JDK 17 o 21, SDK 35), compilación y firma, dirección compilada, sesión y seguridad, pantallas (Anuario, Ficha, Autorretrato, Vídeo, GPS, Ajustes), accesibilidad y estructura.
- [Documentación de uso · Android](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/uso.md#android) y [evidencias de aceptación](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/evidencias/android/README.md).

Resumen: instala `anuario-android.apk`, entra con tu cuenta y usa el Anuario para consultar. Desde **Retrato**, **Vídeo** y **GPS** se suben los medios y el lugar del personaje elegido. La sesión dura hasta 30 días y se cierra en **Ajustes**.

### Unity

- [unity/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/unity/README.md): requisitos (Unity 6000.3.24f1), controles, guardado, conexión cifrada con la API solo de lectura, pruebas EditMode, build de Windows, escena, menú del editor, reglas del juego, recursos y créditos.
- [Documentación de uso · Juego](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/uso.md#juego-la-sala-de-los-retratos) y [evidencias de aceptación](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docs/evidencias/unity/README.md).

Resumen: descarga y descomprime `anuario-juego-windows.zip` entero y abre `Anuario.exe`. No hace falta instalar Unity para jugar. Para generar una build con otro servidor se usa `unity/api.local.json` o las variables `ANUARIO_API_URL` y `ANUARIO_API_TOKEN`.

### Docker, relevo y scripts

- [docker/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/docker/README.md): servicios, arranque, volumen de PostgreSQL, BaseX, variables y parada.
- [relay/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/relay/README.md): Worker de Cloudflare, agente local con Bun, despliegue, comprobación y `X-Forwarded-Host`.
- [scripts/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/main/scripts/README.md): `arrancar-coffi.ps1`, `desplegar-relay.sh`, `probar-token.sh`, `prueba-relay.sh`, `tunel-coffi.ps1` y el resto.

### Evidencias

En [`docs/evidencias/`](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/tree/main/docs/evidencias) están las pruebas del backend, Android, Unity y escritorio. Las pruebas de backend se ejecutan con `cd backend && uv run pytest` y las de SQL con `bash sql/tests/test_schema.sh`.

Volver al [índice de la wiki](Home).
