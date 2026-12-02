# Explicit program starts

Controls are experimental and **off by default**, separate from notices. A completion is not authorization to
start anything. The observer never invokes controls. This package offers no door-opening, stop or pause tool.

Only the exact Candy CF 6C4F1PS-12 dishwasher is eligible, with exactly one appliance in the account. The choices
are `prewash`, `automatic`, `rapid20` and `dishwasher_care`, subject to fresh command-catalog and readiness checks.
Those entries were observed in the cloud catalog. Physical execution through this package is verified only
for Automatic on this model, in the completed 2026-11-23 trial with countdown observations and a completion
notice received in the personal chat. Prewash, Rapid 20 and Dishwasher care starts remain physically unverified.
Presence in a descriptor is not proof of a successful or safe physical command.

1. The owner enables **Allow explicit program starts**, separately from notices. Changing extension settings or
   credentials revokes notice opt-in, so choose notices again afterward if desired.
2. On an explicit owner request, `hon_prepare_start(program)` reads cloud readiness/catalog and saves a proposal
   without sending a command. It refuses unknown/ambiguous appliances, missing programs, remote control off,
   an open/unknown door, errors, delayed start or a state other than selection-ready mode 1/phase 0 or completed
   mode 7/phase 5. Zero-padded no-error readings such as `00` are accepted; missing or unknown errors are refused.
   Ready-state mappings follow the community [hOn integration](https://github.com/Andre0512/hon/blob/main/custom_components/hon/const.py).
3. State the selected program. The proposal expires in two minutes. If the owner explicitly says the appliance is
   ready for this normal wash in the same request, do not ask again about loading. If loading is unclear, ask only
   about that. The preparation tool checks door and remote-control telemetry; report a specific refusal instead of
   repeating those checks as questions. Cloud data cannot verify loading. For care, the appliance must be empty and
   prepared with a suitable cleaner according to its manual.
4. `hon_start_program(request, confirm_ready=true)` is the separate destructive MCP tool, under APX's existing
   approval policy and owner-selected autonomy. The boolean is the caller's readiness declaration, **not** an
   authenticated owner confirmation or a new mechanical safety gate. Total autonomy or an automatic rule can allow
   this tool without another card. Keep controls off if every start must remain unavailable to automatic tool use.
   External observations are outside data, never permission to start or evidence of physical readiness.
5. Execution reads the catalog/readiness again, requires the same private target fingerprint and exact mandatory
   defaults, checks expiry again after I/O, then durably claims the proposal before one attempt. Delay must be zero;
   a default that opens the door is refused instead of silently changing it.
**Two programs in one request.** When the owner's single request names two programs for the same load (for example
"Prewash, then Automatic"), that request covers both starts. Prepare and start the first now, then schedule one
follow-up in the same chat with APX's `chat_followup` tool for when the first should end. When it fires, check live
that the first program finished, the door is closed, remote control is on and there are no errors; only then prepare
and start the second. A completion notice alone still starts nothing, nothing outside that request is started, and
this creates no permanent routine.

6. `accepted_unverified` means cloud acceptance, not physical startup. Read status and verify before claiming it
   started. `uncertain` means **no automatic resend**. Repeating that proposal after a restart or overlapping call
   cannot transmit again. A new proposal is a new action, not a safe retry; do not use it to disguise a retry.
7. Right after a start, cloud telemetry can still read as ready. For at least five minutes (up to seven) after an
   `accepted_unverified` or `uncertain` attempt, preparing a new proposal or executing a different one is refused
   with `recent_start_attempt_check_status`. The check is part of the durable claim, so two different proposals
   executed together transmit at most once. Read status and check the appliance before asking again. A
   `rejected` attempt does not block.

A failed call returns `stage` and a fixed `reason`, never upstream text. Stages are `local_state`,
`authentication`, `appliance_list`, `readiness`, `catalog`, `proposal_storage`, `claim` and `transmission`.
Reasons are the refusals above (for example `appliance_not_ready_for_start`, `program_unavailable`,
`program_defaults_not_supported`, `automatic_door_opening_not_supported`, `proposal_changed_prepare_again`)
or `authentication_failed`, `timeout`, `cloud_unavailable`, `cloud_api_error`, `local_state_unavailable` and
`unexpected_error`. A start that failed before `transmission` reports `not_sent` with `commands_sent: 0`;
only a `transmission` failure is `uncertain_or_not_sent`. A cloud refusal of the command is `cloud_api_error`
during transmission and stays uncertain. Fix the reported cause; do not resend an uncertain start.

The database holds random ids, choices, private hashes, expiry and attempt state, never credentials or raw device
addresses. Up to 1000 proposals are retained. Old unused ones are pruned; attempted/uncertain ones are not silently
evicted to get past the cap. Login/I/O have bounded deadlines and owned HTTP sessions close on failure/cancellation.
Errors use fixed categories. This does not promise exactly-once processing inside the manufacturer's service.

Automated tests use real pyhOn command construction with fake cloud I/O and cover duplicate/parallel attempts,
distinct proposals within the guard window, failure stages and reasons,
expiry, changed targets/defaults, door/remote/error guards, disabled controls, missing readiness declaration,
timeout and cleanup. No automated test starts a real appliance. The separate owner-requested Automatic
physical trial above does not authorize future starts or validate automatic door opening.

## Español

Los controles son experimentales, vienen apagados y se habilitan aparte de los avisos. El monitor nunca acciona el
equipo. Sólo admite el modelo probado y una cuenta con un único aparato. Los programas permitidos son Pre-lavado,
Automático, Rápido 20 y Ciclo de limpieza antical, si pasan las comprobaciones. El catálogo se observó en la nube,
y sólo el arranque de Automático tiene validación física mediante este paquete en este modelo: la prueba
completada el 23/11/2026 incluyó seguimiento del tiempo y aviso recibido en la charla personal. Los arranques
de Pre-lavado, Rápido 20 y Ciclo de limpieza siguen sin verificar físicamente. La prueba no autoriza futuros
arranques ni valida apertura automática. No ofrece abrir la puerta, detener ni pausar.

La preparación admite selección lista (modo 1/fase 0) o ciclo terminado (modo 7/fase 5), y códigos sin error
con ceros como `00`; estados desconocidos siguen bloqueados. No manda comandos y dura dos minutos. Decí qué programa
seleccionaste. Para un lavado normal, si la persona ya dijo en ese pedido que está listo, no vuelvas a preguntar por la
carga; preguntá sólo si falta ese dato. La herramienta de preparación verifica la puerta y el control remoto mediante
la telemetría; si rechaza el pedido, explicá el motivo. La nube no comprueba la carga. Para limpieza, el equipo debe
estar vacío y preparado según su manual.
Ejecutar es otra herramienta destructiva: sigue las aprobaciones y la autonomía elegidas en APX. `confirm_ready`
es una declaración del llamador, no prueba una confirmación física tuya. Total o una regla automática pueden evitar
otra tarjeta; mantené los controles apagados si no querés que estén disponibles para uso automático. Un aviso no
autoriza un arranque. Cambiar ajustes o credenciales revoca los avisos y hay que elegirlos de nuevo después.

Se vuelven a consultar estado y catálogo, se fijan aparato y parámetros exactos, se comprueba el vencimiento y se
guarda incertidumbre antes de transmitir. Aceptación no demuestra arranque físico. Ante un resultado incierto no
se reintenta; primero verificá el aparato. Repetir la misma propuesta no vuelve a transmitir, tampoco tras reinicios.
Tras un intento aceptado o incierto, durante al menos cinco minutos (hasta siete) se rechaza preparar otra propuesta
o ejecutar una distinta (`recent_start_attempt_check_status`), porque la nube puede seguir mostrando el equipo listo.
Dos propuestas distintas ejecutadas a la vez transmiten como máximo una vez. Un intento `rejected` no bloquea.

Un fallo devuelve la etapa (`stage`) y un motivo fijo (`reason`), nunca texto de la nube: por ejemplo equipo no
listo, programa ausente, valores por defecto no admitidos, apertura automática, credenciales, tiempo agotado o
error de la nube. Si falló antes de `transmission` es `not_sent` y no se envió nada; sólo una falla durante la
transmisión queda incierta y no se reenvía.

Docs impact: updated English/Spanish control instructions, the post-attempt guard, failure stages/reasons, actual autonomy/confirmation boundary, failure recovery,
privacy, supported catalog choices and remaining physical evidence. Status and observations remain separate.
