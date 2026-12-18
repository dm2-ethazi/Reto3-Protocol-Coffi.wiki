# Seguridad

## Sesiones y permisos

- **Escritorio y Android no llevan token dentro.** Se entra con usuario y contraseña contra `POST /api/v1/auth/token`. El servidor crea una sesión: 12 horas por defecto (`SESION_HORAS`) o 30 días si se pide `recordar=true` (`SESION_RECORDAR_DIAS`).
- En PostgreSQL solo se guarda el **SHA-256** del token de sesión. Las caducadas se rechazan en cada petición y se purgan al arrancar y al iniciar sesión.
- `POST /api/v1/auth/logout` cierra la sesión actual. El rol administrador puede cerrar todas las de una cuenta con `DELETE /api/v1/auth/users/{usuario}/sessions`. Cambiar contraseña, rol o estado también revoca todas las sesiones.
- **Contraseñas:** se guardan con PBKDF2-HMAC-SHA256 (600 000 iteraciones, sal aleatoria) en la tabla `usuario`. Mínimo 12 caracteres para la cuenta inicial y 8 para las demás altas.
- **Roles:** `basico` consulta y edita personajes y medios; `admin` gestiona además usuarios, importaciones, copias, restauración y mantenimiento. No se puede borrar ni quitar el rol al último administrador activo.
- **Cuenta protegida:** la migración `015` añade `usuario.protegido` con un índice único parcial y triggers que impiden `UPDATE`, `DELETE`, `TRUNCATE` e `INSERT` sobre ella salvo con el ajuste local que solo activa el arranque de la API. Se crea con `ADMIN_PROTEGIDO_PASSWORD` (cuenta `director`) y solo se cambia desde el servidor.
- **Cuenta inicial:** `admin` se crea solo si la base no tiene usuarios, con `ADMIN_INICIAL_PASSWORD` (mínimo 12 caracteres). La contraseña heredada `admln` está retirada y bloqueada en el código; si el log avisa de ella, hay que cambiarla con `python -m app.cli.usuarios --cambiar admin`.

## Token del juego (Unity)

- Unity no pide cuenta. Lleva un token fijo de `API_TOKENS` (cliente `unity`) con permiso único `read` (`API_SCOPES={"unity":["read"]}`).
- La dirección y el token van **cifrados dentro de la build** (`Resources/ApiSellada.bytes`); no se muestran, no salen en logs y no se pueden cambiar desde el juego.
- El cifrado evita leerlos abriendo los archivos, pero el juego necesita descifrarlos: alguien con conocimientos podría llegar a ellos. Por eso el token solo permite leer (cualquier escritura da `403 FORBIDDEN`) y se anula cambiando `API_TOKENS` y generando otra build.
- Un cliente que no aparezca en `API_SCOPES` conserva solo lectura.

## Rutas y exposición

- Solo la API se publica, y en localhost (`127.0.0.1:8000`). PostgreSQL y BaseX no están expuestos a Internet.
- Hacia fuera se usa el **relevo** de Cloudflare: el agente local abre un WebSocket saliente al puerto 443 del Worker y el Worker reenvía las peticiones. El servidor no abre ningún puerto a Internet.
- Las rutas públicas de servicio son `/health`, `/openapi.json` y `/docs`, de solo lectura y sin datos. La documentación interactiva se oculta con 404 ante cabeceras de reenvío salvo `API_DOCS_PUBLICAS=true`.
- Las rutas de copias, incluidas consultas y descargas, exigen permiso `admin`.
- Las copias ANR1 **no incluyen cuentas ni sesiones**.

## Defensas contra el abuso (§6.1)

| Defensa | Por defecto | Respuesta / variable |
|---|---|---|
| Peticiones por cliente autenticado | 600 por minuto | `429 RATE_LIMITED` con `Retry-After` (`API_RATE_LIMIT_REQUESTS`) |
| Peticiones por IP sin token | 120 por minuto | `429 RATE_LIMITED` (`API_RATE_LIMIT_ANONYMOUS`) |
| Canjes de `/auth/token` por IP | 10 por minuto | `429 RATE_LIMITED` (`API_RATE_LIMIT_AUTH_REQUESTS`) |
| Ventana del contador | 60 s | `API_RATE_LIMIT_WINDOW_S` |
| Cuerpo en rutas JSON | 1 MB | `413 PAYLOAD_TOO_LARGE` (`API_MAX_BODY_BYTES`) |
| Cuerpo en rutas de medios | 16 MB | `413 PAYLOAD_TOO_LARGE` (`API_MAX_BODY_MEDIA_BYTES`) |

Cada Bearer consume cuota por huella y por dirección de conexión, incluso si es inválido. Uvicorn se arranca con `--no-proxy-headers` para impedir que `X-Forwarded-For` suplante al cliente. Por el relevo todas las conexiones parecen locales; con `API_CONFIAR_RELEVO=true` la API aplica la cuota por visitante usando `X-Coffi-IP`, que añade el Worker. `/health` queda fuera de las cuotas. Los límites de tamaño se aplican también por trozos y se rechazan JSON con más de 64 niveles. La cuota es por proceso (el despliegue arranca un solo uvicorn).

## Inyección y validación

- **SQL:** siempre con parámetros; no hay concatenación de valores. No hay ORM.
- **XML:** el cliente no envía XQuery. Elige una consulta del catálogo Q1–Q6 y solo manda valores. BaseX valida con el XSD del servidor: un documento inválido da `422 XML_VALIDATION_FAILED` sin guardarse.
- **Medios:** el servidor decide el nombre del fichero y comprueba el MIME real por cabecera, no la extensión; límites de tamaño y validación de duración con `ffprobe`, transcodificación con FFmpeg y confinamiento de rutas a `data/media`.
- **Aplicaciones:** Android guarda el token de sesión cifrado con AES-256-GCM en Android Keystore (StrongBox si existe), con `allowBackup="false"` y reglas que excluyen preferencias y datos de copias. El escritorio no guarda la sesión al cerrar.
- **Unity:** la conexión se sella al compilar; no hay datos en claro en los archivos publicados (comprobado en las evidencias).

## Secretos y logs

- `.env` no se sube a Git y las claves se generan con `openssl rand -hex 32`.
- Los logs de la API son JSON con `request_id` y filtran `authorization`, `token`, `password`, `BASEX_PASSWORD` y `POSTGRES_PASSWORD`.
- El log del escritorio es JSON rotado (1 MB × 5) y su formateador filtra tokens, contraseñas y cabeceras `Authorization`; la evidencia `docs/evidencias/desktop/log-cliente/` comprueba 0 coincidencias.
- El historial de Git contiene un token antiguo de Unity que se retiró del árbol; el análisis lo reconoce y el token se sustituyó en el servidor.

## Riesgos que quedan declarados

- El token de Unity se puede extraer con esfuerzo; se mitiga con solo lectura y revocación en el servidor.
- Los límites de peticiones son por proceso: con varios workers habría una cuota por worker.
- El tráfico HTTP solo se permite en local en Android; en `release` se bloquea.
- Las pruebas de cámara y GPS de Android se hicieron en emulador; falta repetirlas en un móvil real.
