# Manuales de usuario

Los manuales completos de cada módulo están en su carpeta y en su rama. Esta página reúne los enlaces y resume qué contiene cada uno.

## Escritorio JavaFX (`feature/desktop`)

| Documento | Contenido |
|---|---|
| [desktop/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/feature/desktop/desktop/README.md) | Índice del módulo, compilación, pruebas, URL de la API y log JSON del cliente. |
| [docs/javafx-codigo.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/feature/desktop/docs/javafx-codigo.md) | Arquitectura y recorrido del cliente JavaFX para la defensa: MVC, arranque, llamadas asíncronas, informes, Capas, XQuery, idiomas, accesibilidad y pruebas. |
| [docs/evidencias/desktop-a11y.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/feature/desktop/docs/evidencias/desktop-a11y.md) | Comprobación de accesibilidad: contraste, foco, tamaños, atajos y límites conocidos. |
| [docs/evidencias/desktop/maquetacion/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/feature/desktop/docs/evidencias/desktop/maquetacion/README.md) | Capturas y comprobaciones de maquetación en 12 idiomas, temas claro y oscuro y varios tamaños. |

Los manuales `desktop/MANUAL_INSTALACION.md` y `desktop/MANUAL_USUARIO.md` están preparados en la copia local, pendientes de confirmar y subir a la rama `feature/desktop`. Cubren:

- **Instalación**: requisitos, instalación de JDK 21 y Maven en Windows 10/11 y Ubuntu, descarga, compilación del fat JAR, acceso directo o lanzador, configuración de la API, carpeta `~/.anuario-desktop`, problemas frecuentes y desinstalación.
- **Uso**: inicio de sesión, estructura de la ventana, Anuario, Ficha, Editor, Usuarios (solo administradores), informes PDF, Ajustes, atajos de teclado, Ayuda, Acerca de y catálogo de errores frecuentes.

Resumen de uso del escritorio:

1. Instala JDK 21 y Maven 3.9 o superior.
2. Compila y ejecuta:

   ```bash
   cd desktop
   mvn -B -q package -DskipTests
   java -jar target/anuario-desktop.jar
   ```

3. Comprueba la dirección de la API en **Ajustes** (por defecto `http://localhost:8000/api/v1`).
4. Entra con tu usuario y contraseña. Si es la primera vez, usa la cuenta inicial `admin` / `admln` y cámbiala.
5. En **Capas** se leen las capas JSON, CSV, XML, binaria y relacional, se edita el XML y se lanzan las consultas Q1–Q6.
6. En la ficha se pueden restaurar los campos editados a su valor de PotterDB (cuando la API lo permite) y borrar medios.

La configuración local se guarda en `~/.anuario-desktop/config.properties` (en Windows, `C:\Users\<usuario>\.anuario-desktop\config.properties`). Contiene la URL de la API, el idioma, el tema, la escala, el movimiento reducido y la sesión (token, usuario y rol). No la compartas. Los logs están en `~/.anuario-desktop/logs/`.

## Backend (`develop`)

El manual del backend está en [backend/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/develop/backend/README.md). Explica:

- Arranque con `uv` y con Docker.
- Usuarios opcionales (`API_USERS`) y cuentas con contraseña.
- Defensas contra el abuso.
- Rutas de la API.
- CSV de personajes, importación de PotterDB, BaseX y narrativa, capas XML y consultas Q1–Q6.
- Mantenimiento (`verify`, `reconcile`, `rebuild`), snapshot ANR1 v2 y calidad.

La puesta en marcha paso a paso está en [Puesta en marcha](Puesta-en-marcha). Las rutas y los ejemplos de petición están en [Uso de la API](API), incluidos los cambios de `feature/api-desktop`: capas de solo lectura JSON, CSV y relacional, listado de importaciones y restauración de campos editados.

## SQL (`develop`)

El manual de la base relacional está en [sql/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/develop/sql/README.md). Explica el orden de las migraciones, cómo aplicar `sql/apply.sh`, las consultas objeto-relacionales, las evidencias `EXPLAIN` y las decisiones del esquema. La rama `feature/api-desktop` añade la migración `014`. El resumen está en [Base de datos](Base-de-datos).

## Android (`feature/android`)

El manual de la app Android está en [android/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/feature/android/android/README.md). Explica:

- Requisitos (JDK 17 o superior, Android SDK 35 y Android 8.0 o superior en el dispositivo).
- Compilación e instalación con Gradle.
- Configuración de la conexión en la app (URL base y token, sin recompilar).
- Pantallas: Anuario, Ficha, Autorretrato muggle, Vídeo mágico, GPS de lugar muggle y Ajustes.
- API utilizada, accesibilidad y TalkBack, estructura del código y límites conocidos.

Resumen de uso:

1. Instala la app (`./gradlew :app:assembleDebug` y `./gradlew :app:installDebug`).
2. Abre **Ajustes de conexión** (icono de engranaje).
3. Escribe la URL base (por ejemplo `https://coffi-relay.coffi-anuario.workers.dev/api/v1`) y el token del cliente Android.
4. Comprueba la conexión con `/health`.
5. Elige un personaje en el Anuario para ver su ficha o subir autorretrato, vídeo o lugar.

## Unity (`feature/unity-escenario`)

El manual del proyecto Unity está en [unity/README.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/feature/unity-escenario/unity/README.md). Explica:

- Instalación de Unity 6000.3.24f1 y apertura de la carpeta `unity/`.
- Escena `Sala.unity`, cómo empezar una partida y cómo continuar la guardada.
- Controles de teclado, ratón y mando.
- Guardado automático y cómo borrar el progreso.
- Conexión con la API (Ajustes del juego, `api.local.json` o `Resources/ApiAnuario.json`) y prueba de conexión.
- Pruebas EditMode, cómo hacer la build de Windows y cómo está montada la escena.
- Reglas del juego, recursos y créditos.

## Otros documentos de referencia

| Documento | Dónde está |
|---|---|
| Integración continua y hooks | [docs/ci.md](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/develop/docs/ci.md) |
| Workflow del escritorio | [desktop.yml](https://github.com/dm2-ethazi/Reto3-Protocol-Coffi/blob/feature/desktop/.github/workflows/desktop.yml) |
| Contrato técnico v3.5 (DOCX) y pliego del Reto 3 (PDF) | Entregados por el cliente; copia de trabajo fuera del repositorio |

Volver al [índice de la wiki](Home).
