# Problemas frecuentes

## Servidor y puesta en marcha

| Problema | Causa probable | Solución |
|---|---|---|
| Compose avisa de que falta una variable | Falta en `.env` | Rellénala y vuelve a ejecutar la orden. La versión 1.0 necesita `API_DB_PASSWORD` |
| `password authentication failed` | La base se creó con otra clave | Recupera la contraseña anterior. `docker compose down -v` empieza de cero, pero borra todos los datos |
| No se puede entrar con `admin` | La cuenta solo se crea si la base no tiene ninguna | Cambia la contraseña con `docker compose exec api python -m app.cli.usuarios --cambiar admin` |
| `/health` muestra `json` como `not_configured` | Aún no se ha importado nada | Es normal hasta la primera importación |
| La importación falla con `POTTERDB_UNAVAILABLE` | PotterDB caída o lenta | Reintenta. La importación no deja registros a medias |
| Error `BASEX_UNAVAILABLE` | BaseX no responde | Comprueba el servicio `basex` y vuelve a intentar. `verify` y `reconcile` reparan diferencias entre capas |
| Compose no encuentra `mantenimiento` al cargar una copia | El contenedor de ese perfil no está levantado | Usa el mismo comando del manual de instalación: `docker compose run --rm mantenimiento …` |
| La carga de una copia se niega | Ya hay datos en el servidor | La carga solo se permite en una instalación vacía |

## Aplicaciones que no conectan

| Problema | Causa probable | Solución |
|---|---|---|
| Ninguna aplicación conecta | API parada o URL fija incorrecta | Comprueba `http://127.0.0.1:8000/health` y, si es por fuera, `/health` en la dirección pública de `data/relay-public.txt` |
| Solo falla desde fuera | El relevo está caído | Reinicia el agente con `scripts\reiniciar-relay.ps1` o arranca todo con `scripts\arrancar-coffi.ps1` |
| «Demasiadas peticiones» | Límite de peticiones o de intentos de acceso | Espera un minuto. Hay 10 intentos de acceso por minuto |
| `403 Error 1010` de Cloudflare | Petición sin `User-Agent` | Envía una cabecera `User-Agent` (por ejemplo `-A 'MiCliente/1.0'` en `curl`) |
| `401 UNAUTHORIZED` | Sesión caducada o token mal escrito | Vuelve a iniciar sesión. El Bearer debe ser exactamente `Bearer ` + token, sin saltos de línea |
| El servidor rechaza la sesión | Cambió la contraseña o se cerraron las sesiones | Vuelve a entrar con la cuenta |

## Escritorio (JavaFX)

| Problema | Causa probable | Solución |
|---|---|---|
| El JAR no se abre | Falta Java 21 o se ejecuta otra versión | Ejecútalo desde una terminal y comprueba que `java -version` indica la 21 |
| No conecta con otro servidor | La dirección va fijada al compilar | Compila con `mvn -B package -DskipTests -Danuario.api.url=https://tu-servidor/api/v1` |
| El texto se ve pequeño o un control no cabe | Escala o tamaño de ventana | Usa 100, 115 o 130 % en Ajustes o maximiza la ventana. El mínimo de la ventana principal es 1024 × 700 |
| No sé qué significa un error | Código de la API | El mensaje muestra `code` y `request_id`; el log está en `~/.anuario-desktop/logs/` |
| Quiero recuperar un campo editado | Restauración | Abre la ficha y usa **Restaurar** en el campo o en el bloque de restauración |
| Quiero volver a la interfaz anterior de atajos | Uso | Mantén pulsado Alt: Ribbon Tips muestra la combinación sobre cada control tras 600 ms; al soltar Alt desaparece |
| Los avisos de teclado no se ven con Alt | Otro programa captura Alt o se pulsa muy rápido | Mantén Alt al menos un segundo con la ventana activa |

## Android

| Problema | Causa probable | Solución |
|---|---|---|
| No deja instalar el APK | Otra versión con firma distinta | Desinstala la versión anterior |
| Error al compilar | JDK incorrecto o falta SDK | Usa JDK 17 o 21 (no 25) y crea `local.properties` con `sdk.dir` |
| La sesión caduca | Pasaron las 12 horas o 30 días | Vuelve a entrar; el borrador sigue ahí |
| El vídeo se corta a los 60 s | Límite del contrato | Es lo esperado. El servidor rechaza más de 60 s con `422 VIDEO_TOO_LONG` |
| Subida cortada | Pérdida de conexión | Pulsa **Continuar subida**; se retoma aunque se cerrara la app |
| `MEDIA_TOO_LARGE` o `MEDIA_TYPE_UNSUPPORTED` | Foto de más de 8 MB o formato no válido | Usa JPEG, PNG o WebP de menos de 8 MB y al menos 512 px de lado |
| `LOCATION_OUT_OF_RANGE` | Coordenadas fuera de rango | Revisa latitud (-90 a 90) y longitud (-180 a 180) |
| La cámara o el GPS no responden | Permiso denegado o emulador | La app sigue operativa y ofrece la galería; en un emulador la cámara y el GPS son simulados |
| Quiero cambiar de servidor desde la app | No se puede | La dirección se fija al compilar con `-Panuario.api.url=...` |

## Juego Unity

| Problema | Causa probable | Solución |
|---|---|---|
| Unity pide otra versión | No es 6000.3.24f1 | Instala la versión exacta desde Unity Hub |
| La ficha o los retratos no cargan | Sin conexión o servidor parado | Sin conexión usa los últimos retratos guardados o un lienzo de repuesto. Arranca el servidor y reinicia |
| Faltan retratos recién subidos | Caché del juego | Reinicia el juego con el servidor en marcha |
| No sale la escena al pulsar Play | Se abrió otra escena | Abre `Assets/_Anuario/Escenas/Sala.unity` |
| La build no arranca o faltan salas | `Sala.unity` no está en la lista | Revisa *File > Build Profiles* |
| El juego no arranca sin Unity instalado | Falta algún archivo del ZIP | Descomprime el ZIP entero en una carpeta, sin separar `Anuario.exe` de las demás |
| Objetos que flotan o se hunden | Apoyos mal colocados | Menú *Anuario > Comprobar apoyos* |
| Baja el rendimiento tras mover muros | Faltan estáticos u oclusión | Menú *Anuario > Preparar escena (estáticos y oclusión)* |
| Quiero empezar de cero | Guardado en `PlayerPrefs` | Menú *Anuario > Borrar progreso* |

## Git, hooks y CI

| Problema | Causa probable | Solución |
|---|---|---|
| El commit se rechaza por el mensaje | El hook `commit-msg` exige el formato | Usa `tipo(ámbito): descripción (#issue)` |
| No deja hacer commit o push en `main` o `develop` | Los hooks bloquean el trabajo directo | Trabaja en una rama `feature/*` y abre una pull request |
| Los hooks no se ejecutan | No están activados o no tienen permiso | `git config core.hooksPath .githooks` y `chmod +x .githooks/*` |
| El job `docs` falla | Algún enlace local de un `.md` no existe | Corrige la ruta. El job indica archivo y enlace |
| El job `desktop` falla | Falló `mvn -B verify` | Ejecútalo en `desktop/` y revisa el error (i18n o cobertura de líneas < 80 %) |
| El job `backend` falla por cobertura | Menos del 85 % cubierto | Añade pruebas o revisa el informe |
| Un job se salta | No cambió esa carpeta | Es lo esperado: los jobs se activan por carpetas cambiadas |
| «LF will be replaced by CRLF» | Fin de línea en Windows | Es un aviso de Git, no un error |

Volver al [índice de la wiki](Home).
