# hOn (community)

Version 0.3.10 lets one owner request that names two programs for the same load (for example Prewash, then Automatic)
cover both starts, with a live re-check before the second. La versión 0.3.10 permite que un solo pedido con dos
programas para la misma carga (por ejemplo Prelavado y luego Automático) cubra los dos arranques, con una nueva
verificación antes del segundo.

Version 0.3.9 adds Spanish labels for its keys and its program-start setting; it needs APX 2.17.5 or later. La
versión 0.3.9 agrega textos en castellano para sus claves y el ajuste de arranques; necesita APX 2.17.5 o posterior.

Version 0.3.8 keeps one hOn login for the server's calls, so preparing, starting and checking a program no
longer sign in again each time. La versión 0.3.8 reusa un solo inicio de sesión en hOn entre llamadas: preparar,
arrancar y verificar un programa ya no vuelven a iniciar sesión cada vez.

Version 0.3.6 makes the skill's guides readable from the skill, reports the stage and a fixed reason when a start
fails, and refuses a second start for at least five minutes after an attempt while cloud telemetry may still read
ready. La versión 0.3.6 permite leer las guías desde la skill, informa etapa y motivo fijo cuando falla un
arranque y rechaza un segundo arranque durante al menos cinco minutos tras un intento.

Version 0.3.2 adds bounded observation diagnostics to `hon_status`: up to 120 managed samples from the last
24 hours, without advancing the monitor or controlling the appliance. Automatic door opening is not yet a
physically validated completion path; idle or an open door does not prove success. See [MONITOR.md](skills/hon-status/MONITOR.md).

La versión 0.3.2 agrega diagnóstico acotado a `hon_status`: hasta 120 muestras administradas de las últimas
24 horas, sin avanzar el monitor ni controlar el aparato. El fin con apertura automática todavía no tiene
validación física: estar en espera o con puerta abierta no prueba éxito. Ver [MONITOR.md](skills/hon-status/MONITOR.md).

An unofficial community connection to the hOn cloud, using [pyhOn 0.17.5](https://github.com/Andre0512/pyhOn). Not made, endorsed or supported by Haier, Candy, Hoover or hOn. Requires internet and the hOn cloud; undocumented cloud APIs may change without notice.

## Connect

1. Install [uv](https://docs.astral.sh/uv/getting-started/installation/) on the computer running APX, and make `uv` available on APX's PATH. Restart APX yourself if you changed its PATH. No local virtual environment or Node packages are bundled.
2. Install this extension from Marketplace. It installs off. Open its page and enter **hOn email** and **hOn password** in its private credential fields, then turn it on when ready. These are extension-owned secrets (`hon_email`, `hon_password`), not shared variables or another connector's credentials. Never paste credentials into chat.
3. Use an email/password login accepted by the hOn app. Interactive Google sign-in is not supported. If your account uses Google, establish a hOn password for that same account through hOn's supported account recovery/password flow and verify it in hOn first. This extension cannot set or reset it.
4. Ask to check hOn appliance status with `hon_status`, with no arguments and no appliance controls. For notices, separately enable them in the extension's settings and choose a personal chat and quiet hours. APX calls `hon_events_poll` every five minutes in idle, every minute while the supported cycle runs, without a model turn per check. No Flow or pasted state path is needed. See [MONITOR.md](skills/hon-status/MONITOR.md) for the program-independent, model-scoped state mapping, durable replay and the completed physical Automatic trial on the supported model.

At first launch uv may download Python 3.13 and the dependencies in `server.py.lock` into its own cache. The PEP 723 script pins pyhOn 0.17.5, MCP Python 1.30.0 and aiohttp 3.14.5; the lock pins all transitive packages and artifact hashes. `--locked` refuses a stale/missing lock rather than silently updating it. Downloads require internet, disk space and access to Python distribution/PyPI hosts. On other operating systems the same lock selects platform-specific wheels; only macOS ARM64 has been exercised for this package. A missing uv executable or an unavailable wheel prevents startup before the tool can answer. No installer runs during APX extension inspection.

## What it reads

Authentication → appliance list → attributes for up to 50 appliances. The login stays in memory while the extension's process runs (at most six hours), so a status read, a start proposal and the start itself do not each log in again; calls take turns on it. Any cloud failure discards it, and a reused login that fails before a command is sent is replaced by one fresh login once. A failure while sending a start is never retried. The status tool uses no MQTT, command submission, program start/stop/pause, appliance settings changes, background polling or file persistence. The separately enabled managed monitor stores a local cursor and replays a durable completion id; APX's extension events schedule the polls and delivery without a Flow. Login necessarily sends credentials to the upstream authentication service and obtains session tokens in memory.

The response includes the query time, temporary appliance numbers, a known type code, a known connection category, allowlisted numeric telemetry and a fixed monitor-profile marker only for the exact supported model. It deliberately excludes free-text names/models, MACs, serial numbers, tokens, unknown parameter names and nested objects. Numbers identify positions in this response only. Several appliances of the same type cannot be reliably distinguished here. Numeric codes are model-specific: there is no verified generic mapping of running/finished, program names, errors or time units. Query time is not a device freshness guarantee.

Only **Candy CF 6C4F1PS-12 (DW dishwasher)** has physical pilot read evidence. Other models/brands that pyhOn supports are not verified with this extension. Unknown or nonnumeric fields are omitted; `telemetry_available: false` means no supported values, not an idle/offline device. Cloud readings can be stale; use the appliance/hOn app for safety-relevant decisions.

## Optional program starts

Controls are experimental and off by default, separate from notices. The owner can enable **Allow explicit program starts** and request a prepared Prewash, Automatic, Rapid 20 or Dishwasher care start if its catalog and readiness checks pass. A proposal lasts two minutes and sends no command. Starting is a separate destructive tool under APX's normal approvals and autonomy: `confirm_ready` is the caller's readiness declaration, not proof of a physical owner confirmation. Never take an observation as authorization. For care, the appliance must be empty and prepared according to its manual. An uncertain attempt is never automatically resent; cloud acceptance is not proof the program physically started. No door-opening, stop or pause is offered. Physical execution through this package is verified only for Automatic on Candy CF 6C4F1PS-12: the completed 2026-11-23 trial included managed observations and a completion notice received in the personal chat. Other program starts, other models and automatic door opening remain physically unverified. See [CONTROLS.md](skills/hon-status/CONTROLS.md).

## Troubleshooting

- `missing_credentials`: enter both credentials on the extension page; unresolved secret references are refused.
- `authentication_failed`: hOn did not complete login. Check the account/password in hOn, and cloud availability. This intentionally does not distinguish invalid credentials from authentication service failure.
- `cloud_unavailable`: listing/status failed after login, or the response was unexpected. Check hOn and internet access; retry later.
- `timeout`: a read exceeded 45 seconds (API cleanup and HTTP session cleanup each have a separate 5-second limit). No partial status is returned on failure. APX may impose its own earlier tool deadline.
- Start failures include `stage` and a fixed `reason` (for example `readiness` / `appliance_not_ready_for_start`). Only a `transmission` failure is uncertain. After a start attempt, other starts are refused for at least five minutes (`recent_start_attempt_check_status`); check the appliance first. See [CONTROLS.md](skills/hon-status/CONTROLS.md).
- An authenticated empty `appliances` list means no usable appliances were returned for that account. Check account pairing in hOn. Malformed entries are counted as skipped; more than 50 entries are truncated explicitly.
- Unknown fields do not get guessed or decoded. Turn the extension off to stop its MCP process; remove it to uninstall. This does not modify your hOn account or appliances.

## Privacy, license and maintenance

Credentials are injected at runtime by APX and never included in the package. Upstream logging is suppressed because authentication diagnostics can contain sensitive response bodies. Tool errors use fixed categories, not exception text. Selected status results can enter chat history and the configured model provider. There is no extra analytics service. This is a privacy-reduced status reader, not a promise about the upstream cloud's data handling.

The wrapper is MIT licensed (LICENSE). pyhOn and MCP Python are installed from their locked distributions, not vendored; each retains its own license and notices. See THIRD-PARTY.md. They are needed to reuse hOn's community authentication/attribute API and the Python MCP protocol rather than reimplementing either. aiohttp was already a locked transitive dependency; it is declared directly because the wrapper now owns and closes the shared HTTP session, including upstream authentication recovery and API cleanup failures. This adds no new distribution. Native dependency wheels may be substantial at first use; runtime is a separate on-demand Python process. Review dependency updates and regenerate the lock before publishing a new version. Never rewrite a published archive.

## Español

Conexión comunitaria **no oficial** a la nube hOn, sin respaldo de Haier, Candy, Hoover ni hOn. Requiere internet; la API puede cambiar. Instalá uv en la computadora que ejecuta APX y asegurate de que esté disponible para APX. La extensión se instala apagada: cargá el email y la contraseña hOn en su ficha (no en el chat), y activala cuando estés listo. Usa secretos propios y no reutiliza los de otro conector. El inicio interactivo con Google no está soportado; primero definí una contraseña hOn para la misma cuenta por el mecanismo admitido por hOn y comprobala en la app.

Al iniciar, uv puede descargar Python 3.13 y las dependencias fijadas con hashes en server.py.lock. No incluye un entorno virtual local. Sólo se probó el runtime de este paquete en macOS ARM64; otras plataformas y sus paquetes quedan sin verificar. Si falta uv o no hay una distribución compatible, el servidor no inicia. Inspeccionar la extensión no instala dependencias.

La herramienta hon_status consulta la cuenta y los atributos de hasta 50 aparatos. El inicio de sesión queda en memoria mientras corre el proceso de la extensión (como máximo seis horas), así una consulta, una propuesta y el arranque no vuelven a iniciar sesión cada uno; las llamadas se turnan. Cualquier falla de la nube lo descarta, y si una sesión reutilizada falla antes de enviar un comando se reemplaza una sola vez por una nueva. Una falla al enviar un arranque nunca se reintenta. No envía comandos, cambia ajustes, inicia/pausa/detiene programas, usa MQTT ni sondea en segundo plano. Sólo el lavavajillas **Candy CF 6C4F1PS-12 (DW)** tiene evidencia física del piloto. Otros modelos no están verificados. Devuelve la hora de consulta, posiciones temporales, tipo, conexión y telemetría numérica permitida. Omite nombres, modelos libres, MAC, seriales, tokens, campos desconocidos y objetos anidados. No identifica de forma estable varios equipos del mismo tipo ni interpreta códigos, programas, errores o unidades sin un mapeo validado. La hora de consulta no demuestra que el aparato haya actualizado los datos.

Los avisos vienen apagados: activalos por separado en la configuración de la extensión y elegí una charla personal y horarios de silencio. APX consulta hon_events_poll cada cinco minutos en reposo y cada minuto durante el ciclo compatible, sin llamar al modelo por cada consulta. No requiere un Flow ni pegar una ruta de estado. Guarda un cursor local y repite un identificador estable de final que APX deduplica incluso tras reinicios. El reconocimiento admite todos los códigos de programa del modelo compatible mediante progreso y estados comunes de ejecución y fin; el prelavado tiene muestras físicas y Automático completó una prueba física de seguimiento, detección del final y aviso recibido en la charla personal el 23/11/2026 en el Candy CF 6C4F1PS-12. Esto no valida otros programas, modelos ni apertura automática, ni garantiza avisos para todos los ciclos futuros. No controla el aparato. Ver [MONITOR.md](skills/hon-status/MONITOR.md) para el contrato técnico, privacidad y límites de frescura.

Los arranques experimentales vienen apagados, separados de los avisos. Podés habilitarlos y pedir preparar Pre-lavado, Automático, Rápido 20 o Ciclo de limpieza antical si pasan las comprobaciones del catálogo y del estado. La propuesta dura dos minutos y no envía comandos; ejecutar es otra herramienta con las aprobaciones y la autonomía normales de APX. El argumento confirm_ready declara preparación, pero no prueba una confirmación física tuya. Un aviso no autoriza un arranque. Para limpiar, el aparato debe estar vacío y preparado según su manual. Un intento incierto nunca se reenvía automáticamente; aceptación de la nube no demuestra arranque físico. No ofrece apertura de puerta, pausa ni detención. Sólo el arranque de Automático tiene validación física mediante este paquete en el Candy CF 6C4F1PS-12, con seguimiento y aviso recibido en la prueba completada el 23/11/2026. Los arranques de los demás programas, otros modelos y la apertura automática siguen sin validación física. Ver [CONTROLS.md](skills/hon-status/CONTROLS.md).

missing_credentials pide completar las claves; authentication_failed puede ser contraseña inválida o falla de autenticación en la nube; cloud_unavailable indica error o respuesta inesperada tras el login; timeout limita la lectura a 45 segundos más hasta 5 para cerrar la API y otros 5 para cerrar la sesión HTTP, incluso si falla el cierre de la API. El wrapper es dueño de la sesión compartida también durante la recuperación de autenticación; aiohttp ya estaba fijado como dependencia transitiva y ahora se declara directamente, sin agregar otra distribución. Un fallo no devuelve estados parciales. Si falla un arranque, `stage` y `reason` indican la etapa y el motivo; sólo una falla durante la transmisión queda incierta, y tras un intento se rechaza otro arranque durante al menos cinco minutos. Una lista vacía no significa que el aparato esté apagado: revisá la cuenta y el emparejamiento en hOn. Los equipos malformados se cuentan como omitidos y la truncación se informa. telemetry_available falso significa que faltan datos compatibles. Para decisiones de seguridad, consultá el aparato o la app.

Las credenciales sólo se inyectan al ejecutar; los errores no revelan diagnósticos privados. Los resultados elegidos pueden quedar en el chat y llegar al proveedor de IA. No agrega analítica. El wrapper es MIT; pyhOn y MCP conservan sus licencias en sus distribuciones, sin código vendorizado. Para desactivar, apagá la extensión; quitarla no modifica la cuenta ni los aparatos. Las actualizaciones requieren revisar dependencias y regenerar el lock en una versión nueva.

Docs impact: updated — this README, MONITOR.md, CONTROLS.md, PRIVACY.md and the bilingual listing cover setup, downloads, read-only status, managed events, explicit starts, privacy, bounded recovery, the completed Automatic trial and remaining physical-validation limits. Managed notices require the corresponding APX extension-events capability.
