---
title: "Vídeo 04 · Que se cumpla: hooks y puertas"
description: "Cuándo basta con pedir una regla en el prompt y cuándo hay que imponerla con código, y cómo se escriben las piezas que lo garantizan en el Agent SDK: una puerta previa, un hook que bloquea y redirige, otro que normaliza datos y un traspaso a una persona."
ruta: "claude-certified-architect"
orden: 4
duracion: "17 min"
video: "04-que-se-cumpla-hooks-y-puertas.mp4"
subtitulos: "/subtitulos/claude-certified-architect/04-que-se-cumpla-hooks-y-puertas.es.vtt"
---

Cuándo basta con pedir una regla en el prompt y cuándo hay que imponerla con código, y cómo se escriben las piezas que lo garantizan en el Agent SDK: una puerta previa, un hook que bloquea y redirige, otro que normaliza datos y un traspaso a una persona.

<p class="guia__nota">Dura 17 min. Los títulos de cada capítulo saltan a ese punto del vídeo.</p>

> **Sobre la demo:** `probar_local.py` se ha ejecutado en local, sin API; de ahí salen las fechas normalizadas, los bloqueos y el motivo que lee el modelo. `agente.py` no se ha ejecutado contra Claude: el recorrido de los capítulos 5 y 6 es el esperado, no una salida observada. La ficha de traspaso está escrita a mano como ejemplo, y el límite de 150 € es nuestro.

## Resumen por capítulos

### 1 · Pedirlo o garantizarlo

<p><button type="button" class="ir-a" data-t="20">▶ Ir a 0:20</button></p>

- **El caso:** el agente de la tienda atiende devoluciones, y una de sus herramientas devuelve dinero. La pregunta ya no es si el agente suele hacerlo bien, sino qué pasa el día que no.
- **Dos maneras de que se respete una regla:**

| | Pedirla en el prompt | Imponerla por programa |
|---|---|---|
| Cómo | «Antes de reembolsar, comprueba el pedido» | Código tuyo que se ejecuta antes de la herramienta y, si falta la comprobación, no la deja pasar |
| Quién decide | El modelo: la entiende y casi siempre la sigue, pero con una conversación larga, un cliente que insiste o un caso raro, alguna vez se la salta | Nadie decide: el código se ejecuta cada vez y hace lo mismo cada vez |

- **Lo que dice la documentación:** los hooks (código tuyo que se ejecuta en un momento fijo del bucle del agente) dan control determinista, porque garantizan que ciertas acciones ocurran siempre en vez de confiar en que el modelo elija hacerlas. Y la guía de prompts, en su bloque de instrucciones para agentes que manejan pagos, avisa de que ese bloque guía al modelo pero no impone nada, y pide que una persona apruebe cada llamada a una herramienta que pueda mover dinero.
- **El criterio:** pregúntate qué pasa si la regla se incumple una sola vez. Si sale un texto algo peor, guíalo con el prompt. Si sale dinero, se borran datos o pasa algo que no se puede deshacer, la regla va en código. Lo normal es tener las dos: el prompt para que el modelo planifique bien y el código para que la regla se cumpla aunque no lo haga.
- **Hoy, con el agente de devoluciones:** una puerta previa que no deja reembolsar un pedido sin comprobarlo; un hook antes de la herramienta que bloquea los reembolsos por encima de un límite y los manda a una persona; un hook después que ordena los datos antes de que los lea el modelo; y un caso con dos problemas a la vez.

### 2 · La puerta previa

<p><button type="button" class="ir-a" data-t="153">▶ Ir a 2:33</button></p>

- **La regla:** no se reembolsa nada de un pedido sin haber comprobado antes que existe y que es de quien escribe. Comprobar es una herramienta, `comprobar_pedido`, que recibe el número y el email del cliente; reembolsar es otra. La segunda depende de un dato que devuelve la primera.
- **Puerta de requisito previo:** una herramienta que está cerrada hasta que otra ha devuelto un dato comprobado. A noviembre de 2026, la documentación no la trae como pieza hecha: se construye con piezas que sí existen, los hooks.
- **Hook, en detalle:** una función tuya que el Agent SDK (la biblioteca que trae hecho el bucle de un agente) llama en un momento concreto del bucle. En Python hay diez momentos posibles; hoy se usan dos:

| Momento | Cuándo salta | Qué puede hacer |
|---|---|---|
| `PreToolUse` | El modelo ha pedido una herramienta y todavía no se ha ejecutado | Bloquear la llamada |
| `PostToolUse` | La herramienta ya ha devuelto su resultado | Ver lo que ha salido (y cambiar lo que lee el modelo, capítulo 4) |

- **La puerta usa los dos.** Un `PostToolUse` sobre `comprobar_pedido` mira el resultado y, si dice verificado, apunta ese pedido como comprobado. Un `PreToolUse` sobre `reembolsar` mira esa lista: si el pedido no está, bloquea la llamada y le dice al modelo por qué; si está, no opina, y la llamada sigue su camino normal.
- **Las reglas viven en funciones normales**, sin nada del SDK, y así se prueban en local. *En la demo:* reembolsar el pedido 1043 sin comprobarlo, bloqueado; comprobarlo con un email que no es el de la clienta, no verificado y la puerta sigue cerrada; con su email, se abre.
- **Dos detalles de diseño:**
  - El estado de la puerta es tuyo: aquí, una lista en memoria para la sesión. Cuando el modelo pide varias consultas a la vez, los `PostToolUse` saltan a la vez, así que ese estado tiene que aguantar escrituras que llegan juntas.
  - Para unir el antes y el después de una misma llamada, los dos hooks reciben el mismo `tool_use_id`.

### 3 · El hook que bloquea y redirige

<p><button type="button" class="ir-a" data-t="282">▶ Ir a 4:42</button></p>

- **La firma:** en Python, un hook es una función asíncrona con tres argumentos. El primero trae los datos del momento (el nombre de la herramienta y su entrada; en `PostToolUse`, también la respuesta). El segundo es el `tool_use_id`. El tercero está reservado y hoy no trae nada.
- **La segunda regla, de negocio:** un reembolso de más de 150 € (límite nuestro, para el ejemplo) no lo decide el agente, sino una persona. Lo vigila otro `PreToolUse` sobre `reembolsar`, que lee el importe de la entrada y lo compara con el límite.
- **Cómo se bloquea:** el hook devuelve, dentro de `hookSpecificOutput`, el evento (`PreToolUse`), la decisión (`permissionDecision: "deny"`) y el motivo (`permissionDecisionReason`). Ese motivo no es para un registro: lo lee el modelo, donde esperaba el resultado de la herramienta.
- **De bloqueo a redirección.** Un «no» a secas deja al modelo sin saber qué hacer; un buen motivo le dice cuál es el camino correcto. El de la demo: el reembolso pasa del límite, no lo hagas tú, llama a `traspasar_a_persona` con el resumen del caso y dile al cliente que lo revisa una persona.
- **Sin nada que objetar**, el hook devuelve un objeto vacío (`{}`): sin opinión, la llamada sigue el flujo normal de permisos.
- **Si varios hooks del mismo momento responden distinto, gana el más restrictivo:** `deny` pesa más que `defer`, `defer` más que `ask` y `ask` más que `allow`. Por eso la puerta y el límite pueden ser dos hooks separados sobre la misma herramienta.
- **El registro:** en las opciones del agente, para cada momento, una lista de `HookMatcher`: un patrón con el nombre de la herramienta y las funciones que hay que llamar. Las herramientas de la demo son de un servidor MCP propio (MCP: Model Context Protocol, el protocolo para conectar herramientas y datos a un agente) llamado `tienda`, así que su nombre completo empieza por `mcp__tienda__`.
- **Los hooks van primero.** `reembolsar` está en `allowed_tools`, la lista de herramientas que se aprueban solas. Da igual: cuando el modelo pide una herramienta, lo primero que se evalúa son los hooks, y un hook puede denegar la llamada antes de llegar a esa lista.
- **Las trampas**, porque un hook mal hecho deja pasar justo lo que debía parar:
  - Si tu función lanza una excepción o no devuelve nada, eso **no** bloquea: la llamada sigue su flujo normal. Para que un fallo cierre la puerta, el `HookMatcher` lleva `on_failure="block"` (pide una versión reciente del SDK); y entonces, cuando no tengas nada que decir, devuelve `{}`.
  - `deny` va en minúsculas; con otra grafía, la respuesta cuenta como fallo.
  - El patrón del matcher solo mira el nombre de la herramienta, no sus argumentos: el importe se mira dentro de la función.
  - Un hook protege una herramienta, no una acción. Si la misma acción se puede hacer con otra herramienta, ese hook no la ve.
- **En Claude Code, sin el SDK:** los hooks se configuran en los ficheros de settings y suelen ser comandos de terminal. Un comando que sale con el código 2 bloquea la llamada igual que `deny`, y el modelo lee como motivo lo que el comando escribió en su salida de error.

### 4 · El hook después: un solo formato

<p><button type="button" class="ir-a" data-t="477">▶ Ir a 7:57</button></p>

- **Tres sistemas, tres formatos:** `comprobar_pedido` da la fecha como marca de tiempo Unix (segundos desde 1970) y el estado como un número; `seguir_envio`, fechas en ISO 8601, una en hora universal y otra con desfase; `ver_devolucion`, otra vez el estado como número.
- **Cada conversión es una ocasión de equivocarse:** casi 1.800 millones de segundos no dicen nada a simple vista, y una hora universal leída como hora de Madrid descuadra cualquier cuenta de retraso. Mejor que el modelo no vea nunca esos formatos.
- **Un `PostToolUse` sobre las tres consultas** pasa todas las fechas a año, mes, día, hora y minutos en hora de Madrid, y cambia cada número de estado por su palabra:

| Herramienta | Campo | Llega | Lo que lee el modelo |
|---|---|---|---|
| `comprobar_pedido` | `creado` | `1794675900` | `2026-11-14 18:05` |
| `comprobar_pedido` | `estado` | `4` | `entregado` |
| `seguir_envio` | `prometido` | `2026-11-18T20:00:00+01:00` | `2026-11-18 20:00` |
| `seguir_envio` | `entregado` | `2026-11-21T10:42:00Z` | `2026-11-21 11:42` |
| `ver_devolucion` | `estado` | `1` | `solicitada` |

- **`updatedToolOutput`:** así cambia el hook lo que lee el modelo, devolviendo la respuesta nueva dentro de `hookSpecificOutput`. A noviembre de 2026, este campo sustituye la salida de cualquier herramienta, sea de Claude Code o de un servidor MCP. En material anterior verás `updatedMCPToolOutput`: es el campo antiguo, solo para herramientas MCP, y la documentación recomienda el nuevo.
- **Sus condiciones:** en las herramientas integradas, la respuesta nueva tiene que respetar la forma de la salida original; si no, se ignora y el modelo ve la original. En las de MCP no se valida nada, así que el cuidado es tuyo. Por eso el hook de la demo devuelve la respuesta con la misma forma con la que la recibió y solo cambia los datos de dentro.
- **No lo confundas con sus vecinos:**
  - `additionalContext` no sustituye nada: añade un texto junto al resultado.
  - `decision: "block"` en `PostToolUse` añade un motivo, pero el modelo sigue viendo la salida original.
- **Lo más importante:** cuando salta `PostToolUse`, la herramienta ya se ha ejecutado. Cambias lo que ve el modelo, no lo que ha pasado. Lo que haya que impedir, se impide antes, en `PreToolUse`.
- **Normaliza el formato, no borres información.** Si al limpiar una respuesta quitas detalles de un error que el modelo necesita, seguirá adelante con una idea equivocada. El hook de la demo, si no reconoce lo que le llega, no opina y deja la respuesta como estaba.

### 5 · El traspaso a una persona

<p><button type="button" class="ir-a" data-t="638">▶ Ir a 10:38</button></p>

- **Tampoco hay un traspaso hecho** en la documentación: hay piezas, y cuál te conviene depende de si hay alguien delante mientras el agente trabaja.

| Pieza | Cómo funciona | Cuándo sirve |
|---|---|---|
| `ask` en `PreToolUse` | Claude Code pide confirmación a la persona, con tu motivo a la vista | Hay alguien delante. En una ejecución sin nadie que conteste, la llamada acaba denegada y el modelo lee el motivo |
| `defer` | Termina el turno con `stop_reason: tool_deferred` (`stop_reason` es el campo que dice por qué paró el modelo); tu aplicación pregunta por su cuenta y después reanuda la sesión | Solo en modo no interactivo y cuando el modelo ha pedido una sola herramienta en ese turno |
| Una herramienta de traspaso | `traspasar_a_persona` deja el caso en una cola y no mueve dinero | El agente atiende solo. Es la que usa la demo |

- **La idea viene de la guía de prompts:** para un agente que no debe pagar nunca, darle una herramienta que prepara o encola el pago para que lo libere una persona, y ninguna que mueva el dinero. El de la demo sí puede reembolsar, pero solo por debajo del límite.
- **Qué lleva el traspaso.** Quien lo recibe no ha visto la conversación, no sabe qué herramientas se llamaron y no tiene tiempo de averiguarlo. Con «la clienta tiene un problema con su pedido» tiene que empezar de cero. El resumen tiene que bastarle para decidir sin abrir nada más.
- **Por eso no es un texto libre, sino el `input_schema` de la herramienta (el esquema de los datos que recibe), con campos obligatorios:** quién es el cliente (nombre y email), qué pedido, qué problema tiene (en una frase), cuál es la causa según los datos, cuánto dinero hay en juego, qué se ha comprobado ya (cada cosa con su dato) y qué recomienda hacer el agente, y por qué.
- **La ficha que se espera para el caso** (un ejemplo escrito a mano; el modelo puede decirlo con otras palabras): clienta, Lucía Romero; pedido 1043; problema, la lámpara de pie llegó rota; importe, 189 €; comprobado, el pedido con su email, la entrega (el 21 en vez del 18 prometido), la devolución ya solicitada y los gastos de envío ya reembolsados; acción recomendada, reembolsar la lámpara y pedir la recogida.
- **El campo de lo comprobado separa lo visto de lo contado.** Que la lámpara está rota lo dice la clienta; que llegó tarde lo dicen los datos del envío. Quien va a aprobar 189 € necesita saber qué está confirmado y qué no.

### 6 · Dos problemas, una respuesta

<p><button type="button" class="ir-a" data-t="793">▶ Ir a 13:13</button></p>

- **El caso:** Lucía escribe que su pedido 1043 llegó tres días tarde y que la lámpara de pie venía rota. Dos problemas con reglas distintas: el retraso da derecho a recuperar los gastos de envío; el artículo roto, a recuperar su precio.
- **1 · Partir la petición** en dos elementos y tratar cada uno por separado. Si el agente los mezcla, lo fácil es que resuelva uno y se olvide del otro, o que conteste dos veces. Lo pide el prompt de sistema («si un mensaje trae varios problemas, sepáralos y resuélvelos todos antes de contestar»). Esto sí es guía y no garantía, y está bien, porque partir la petición no mueve dinero.
- **2 · Investigar en paralelo.** Las tres consultas no dependen unas de otras, así que el modelo puede pedirlas en una misma respuesta: por defecto, Claude puede llamar a varias herramientas a la vez. El detalle del Agent SDK: las herramientas propias se ejecutan de una en una salvo que las marques con `readOnlyHint`. Las de consulta de la demo lo llevan; las de acción, no.
- **Esa marca es información, no una regla.** Una herramienta marcada como de solo lectura puede escribir si su código escribe; la marca solo deja que el SDK las ejecute a la vez. Lo que protege el dinero siguen siendo los hooks.
- **3 · Contexto compartido.** El pedido se comprueba una vez y sirve para los dos problemas: abre la puerta para los dos reembolsos y da los precios y los gastos de envío. Las fechas del envío, ya normalizadas, confirman el retraso. Nadie pregunta dos veces lo mismo.
- **4 · Cada problema por su camino** (lo que se espera): el reembolso de los gastos de envío, 6,95 €, pasa la puerta y el límite, y se hace. El de la lámpara, 189 €, choca con el límite: el hook lo bloquea y el modelo, con el motivo en la mano, lo traspasa a una persona.
- **5 · Una sola respuesta** para Lucía, con lo hecho y lo pendiente juntos: ya se le han devuelto los gastos de envío por el retraso, y el reembolso de la lámpara lo está revisando una persona, que le escribirá.

### 7 · Repaso y práctica

<p><button type="button" class="ir-a" data-t="930">▶ Ir a 15:30</button></p>

- **Cuatro ideas para llevarte:**
  - El prompt guía y casi siempre se cumple; el código garantiza. Si incumplir una vez cuesta dinero o no se puede deshacer, la regla va en un hook.
  - `PreToolUse` impide y redirige con su motivo.
  - `PostToolUse` cambia lo que lee el modelo, no lo que ha pasado.
  - Quien recibe un traspaso no ha visto la conversación: dale una ficha con la que pueda decidir.
- **Tres preguntas para comprobar que lo tienes:**
  1. Tu hook `PreToolUse` lanza una excepción con un reembolso grande: ¿se bloquea la llamada, y qué cambiarías?
  2. Un hook `PostToolUse` devuelve `updatedToolOutput` con otra forma para una herramienta integrada: ¿qué ve el modelo?
  3. El agente atiende solo una de las dos quejas de un cliente: ¿lo arreglas con un hook o con el prompt, y por qué?
- **Práctica:** añade a la demo una regla tuya, por ejemplo que no se reembolse dos veces lo mismo. Escríbela primero solo en el prompt y después como hook, y prueba las dos versiones con casos que la incumplan. Luego cambia el formato de una de las consultas y comprueba que el hook de después lo sigue normalizando.
- **Próximo vídeo:** un paso atrás: cómo descomponer un trabajo grande en partes que un agente pueda resolver una a una.

## Código y comandos

El código de las ventanas de terminal del vídeo, reunido por fichero. Usa el paquete `claude-agent-sdk`; `puerta.py`, `normalizar.py` y `traspaso.py` no saben nada del SDK y se prueban en local.

### puerta.py · las dos reglas, como funciones puras

```python
LIMITE_EUROS = 150.00


class Puerta:
    """Recuerda qué pedidos se han comprobado en esta sesión, y de quién son."""

    def __init__(self) -> None:
        self.comprobados: dict[str, str] = {}  # número de pedido -> email del cliente

    def anotar(self, datos: dict) -> None:
        if datos.get("verificado") is True:
            self.comprobados[datos["numero"]] = datos["email"]

    def motivo_para_bloquear(self, entrada: dict) -> str | None:
        numero = str(entrada.get("numero", ""))
        if numero in self.comprobados:
            return None
        return (f"El pedido {numero} no está comprobado. Llama antes a comprobar_pedido "
                "con el número y el email del cliente, y reembolsa solo si sale verificado.")


def motivo_por_limite(entrada: dict) -> str | None:
    importe = float(entrada.get("importe", 0))
    if importe <= LIMITE_EUROS:
        return None
    return (f"Un reembolso de {importe:.2f} euros pasa del límite de {LIMITE_EUROS:.2f}. "
            "No lo hagas tú: llama a traspasar_a_persona con el resumen del caso "
            "y dile al cliente que lo revisa una persona.")
```

Cada función devuelve `None` si la llamada puede seguir, o el motivo del bloqueo, que es lo que leerá el modelo. El motivo del límite no solo dice «no»: dice qué hacer en su lugar.

### hooks.py · los hooks, con la firma del SDK de Python

```python
puerta = Puerta()  # una por sesión del agente


def denegar(motivo: str) -> dict[str, Any]:
    """Salida de PreToolUse que bloquea la llamada. El modelo lee el motivo."""
    return {"hookSpecificOutput": {
        "hookEventName": "PreToolUse",
        "permissionDecision": "deny",  # en minúsculas: «Deny» cuenta como fallo
        "permissionDecisionReason": motivo,
    }}


# --- Antes de la herramienta (PreToolUse), sobre reembolsar ---

async def puerta_previa(input_data, tool_use_id, context):
    motivo = puerta.motivo_para_bloquear(input_data["tool_input"])
    return denegar(motivo) if motivo else {}


async def limite_reembolso(input_data, tool_use_id, context):
    motivo = motivo_por_limite(input_data["tool_input"])
    return denegar(motivo) if motivo else {}


# --- Después de la herramienta (PostToolUse) ---

async def anotar_comprobado(input_data, tool_use_id, context):
    """Sobre comprobar_pedido: si salió verificado, abre la puerta para ese pedido."""
    datos = extraer_datos(input_data["tool_response"])
    if datos:
        puerta.anotar(datos)
    return {}


async def normalizar_salida(input_data, tool_use_id, context):
    """Sobre las tres consultas: cambia lo que lee el modelo, no lo que pasó."""
    respuesta = input_data["tool_response"]
    datos = extraer_datos(respuesta)
    if datos is None:
        return {}
    herramienta = input_data["tool_name"].split("__")[-1]  # mcp__tienda__x -> x
    return {"hookSpecificOutput": {
        "hookEventName": "PostToolUse",
        "updatedToolOutput": con_datos_nuevos(respuesta, normalizar(herramienta, datos)),
    }}
```

- `input_data`, `tool_use_id`, `context`: los datos del momento, el identificador de la llamada y un argumento reservado.
- `return {}`: sin opinión; la llamada sigue el flujo normal de permisos.
- `updatedToolOutput`: la respuesta nueva que leerá el modelo, con la misma forma que la original.

### normalizar.py · un solo formato para fechas y estados

```python
ZONA = ZoneInfo("Europe/Madrid")
CAMPOS_FECHA = {"creado", "prometido", "entregado", "abierta"}

ESTADOS = {
    "comprobar_pedido": {1: "pagado", 2: "preparando", 3: "enviado", 4: "entregado"},
    "ver_devolucion": {0: "ninguna", 1: "solicitada", 2: "en revisión", 3: "hecha"},
}


def a_fecha(valor: int | float | str) -> str:
    """Marca de tiempo Unix o texto ISO 8601 -> «AAAA-MM-DD hh:mm», hora de Madrid."""
    if isinstance(valor, (int, float)):
        momento = datetime.fromtimestamp(valor, tz=timezone.utc)
    else:
        momento = datetime.fromisoformat(valor)  # entiende «Z» y «+01:00»
    return momento.astimezone(ZONA).strftime("%Y-%m-%d %H:%M")


def normalizar(herramienta: str, datos: dict) -> dict:
    """Copia de los datos con las fechas y el estado en un solo formato."""
    limpio = dict(datos)
    for campo in CAMPOS_FECHA & limpio.keys():
        if limpio[campo] is not None:
            limpio[campo] = a_fecha(limpio[campo])
    codigos = ESTADOS.get(herramienta)
    if codigos and isinstance(limpio.get("estado"), int):
        limpio["estado"] = codigos.get(limpio["estado"], "desconocido")
    return limpio


def con_datos_nuevos(respuesta: Any, datos: dict) -> Any:
    """La misma respuesta, con la misma forma, pero con otros datos dentro."""
    texto = json.dumps(datos, ensure_ascii=False)
    bloques = [{"type": "text", "text": texto}]
    if isinstance(respuesta, dict):
        if "content" not in respuesta:
            return datos
        return {**respuesta, "content": bloques}
    if isinstance(respuesta, list):
        return bloques
    return texto
```

- `normalizar()`: las fechas, a hora de Madrid; los estados, de número a palabra. Lo que no reconoce lo deja como estaba.
- `con_datos_nuevos()`: devuelve la respuesta con la misma forma con la que llegó. `extraer_datos()`, en el mismo fichero, hace el camino inverso.

### traspaso.py · el esquema del traspaso

```python
ESQUEMA_TRASPASO = {
    "type": "object",
    "properties": {
        "cliente": {"type": "string", "description": "Nombre y email del cliente"},
        "pedido": {"type": "string", "description": "Número de pedido"},
        "problema": {"type": "string", "description": "Qué le pasa, en una frase"},
        "causa": {"type": "string", "description": "Por qué ha pasado, según los datos"},
        "importe": {"type": "number", "description": "Euros en juego"},
        "comprobado": {
            "type": "array", "items": {"type": "string"},
            "description": "Lo que ya se ha comprobado con herramientas, con su dato",
        },
        "accion_recomendada": {"type": "string",
                               "description": "Qué haría el agente y por qué"},
    },
    "required": ["cliente", "pedido", "problema", "causa", "importe",
                 "comprobado", "accion_recomendada"],
}
```

El `input_schema` de `traspasar_a_persona`: con todos los campos obligatorios, el modelo no puede dejar el caso en la cola sin decir quién, qué, por qué, cuánto y qué recomienda.

### agente.py · herramientas, hooks, prompt y opciones (resumido)

```python
SOLO_LECTURA = ToolAnnotations(readOnlyHint=True)  # deja que vayan en paralelo


@tool("comprobar_pedido", "Comprueba que un pedido existe y es del cliente. Devuelve "
      "artículos, precios, gastos de envío, estado y fecha. Solo consulta.",
      {"numero": str, "email": Annotated[str, "Email del cliente"]},
      annotations=SOLO_LECTURA)
async def comprobar_pedido(args: dict[str, Any]) -> dict[str, Any]:
    return respuesta(tienda.comprobar_pedido(args["numero"], args["email"]))

# seguir_envio y ver_devolucion, igual, con annotations=SOLO_LECTURA


@tool("reembolsar", "Devuelve dinero al cliente por un pedido. Mueve dinero de verdad.",
      {"numero": str, "importe": Annotated[float, "Euros"], "motivo": str},
      annotations=ToolAnnotations(destructiveHint=True))
async def reembolsar(args: dict[str, Any]) -> dict[str, Any]:
    return respuesta(tienda.reembolsar(args["numero"], args["importe"], args["motivo"]))


@tool("traspasar_a_persona", "Deja el caso en la cola de una persona con un resumen que "
      "se entiende sin leer la conversación. No mueve dinero.", ESQUEMA_TRASPASO)
async def traspasar_a_persona(args: dict[str, Any]) -> dict[str, Any]:
    return respuesta(tienda.traspasar_a_persona(args))


HERRAMIENTAS = [comprobar_pedido, seguir_envio, ver_devolucion, reembolsar,
                traspasar_a_persona]
servidor = create_sdk_mcp_server(name="tienda", version="1.0.0", tools=HERRAMIENTAS)
NOMBRES = [f"mcp__tienda__{h.name}" for h in HERRAMIENTAS]

REEMBOLSAR = "mcp__tienda__reembolsar"
COMPROBAR = "mcp__tienda__comprobar_pedido"
CONSULTAS = ("mcp__tienda__comprobar_pedido|mcp__tienda__seguir_envio"
             "|mcp__tienda__ver_devolucion")  # lista exacta separada por |

HOOKS = {
    "PreToolUse": [
        HookMatcher(matcher=REEMBOLSAR, hooks=[puerta_previa, limite_reembolso],
                    on_failure="block"),  # si un hook falla, no hay reembolso
    ],
    "PostToolUse": [
        HookMatcher(matcher=COMPROBAR, hooks=[anotar_comprobado]),
        HookMatcher(matcher=CONSULTAS, hooks=[normalizar_salida]),
    ],
}

SISTEMA = """Atiendes devoluciones y reembolsos de una tienda online.
Si un mensaje trae varios problemas, sepáralos y resuélvelos todos antes de contestar.
Comprueba el pedido con el email del cliente antes de cualquier reembolso.
Los reembolsos grandes los revisa una persona: si te bloquean uno, traspasa el caso.
Artículo roto: se reembolsa su precio.
Envío entregado tarde: se reembolsan los gastos de envío.
Contesta al cliente una sola vez, con lo que se ha hecho y lo que queda pendiente."""

PETICION = ("Hola, soy Lucía (lucia@example.com). Mi pedido 1043 llegó tres días tarde "
            "y encima la lámpara de pie venía rota. ¿Qué podéis hacer?")


MODELO = "…"  # el identificador del modelo que uses


async def main() -> None:
    opciones = ClaudeAgentOptions(
        model=MODELO,
        system_prompt=SISTEMA,
        tools=[],  # sin las herramientas integradas: solo las de la tienda
        mcp_servers={"tienda": servidor},
        allowed_tools=NOMBRES,  # los hooks se evalúan antes que esta lista
        hooks=HOOKS,
        max_turns=12,  # red de seguridad
    )
    …
```

- `readOnlyHint=True`: las consultas pueden ir en paralelo. Es información, no una barrera.
- `HOOKS`: dos hooks antes de `reembolsar` (la puerta y el límite) con `on_failure="block"`, y dos después (anotar lo comprobado y normalizar las tres consultas).
- `allowed_tools=NOMBRES`: `reembolsar` se aprueba sola, pero los hooks se evalúan antes.
- `SISTEMA`: lo que es guía (partir la petición, contestar una vez) va en el prompt.

### probar_local.py · la puerta y el límite (en local, sin API, recortada)

```text
4. La puerta previa
   reembolsar sin comprobar: deny
   comprobado con otro email (verificado: False): deny
   comprobado con su email: sin opinión
5. El límite (150.00 euros)
      6.95 euros: sin opinión
    150.00 euros: sin opinión
    189.00 euros: deny
   motivo que lee el modelo:
   Un reembolso de 189.00 euros pasa del límite de 150.00. No lo hagas tú: llama a traspasar_a_persona con el resumen del caso y dile al cliente que lo revisa una persona.
```

Las reglas probadas sin modelo: `sin opinión` es el objeto vacío, y la llamada sigue su camino normal.

## Fuentes

Documentación leída el 25 de noviembre de 2026:

- [Hooks en el Agent SDK](https://code.claude.com/docs/en/agent-sdk/hooks): cómo funcionan, eventos de Python, `HookMatcher`, firma del callback, salidas de `PreToolUse` y `PostToolUse`, precedencia, `on_failure` y problemas comunes.
- [Referencia de hooks de Claude Code](https://code.claude.com/docs/en/hooks): patrones del matcher, herramientas MCP, control de decisión en `PreToolUse` y `PostToolUse`, `defer` y hooks en paralelo.
- [Guía de hooks de Claude Code](https://code.claude.com/docs/en/hooks-guide): el control determinista.
- [Permisos en el Agent SDK](https://code.claude.com/docs/en/agent-sdk/permissions): cómo se evalúan los permisos; los hooks van primero.
- [El bucle del Agent SDK](https://code.claude.com/docs/en/agent-sdk/agent-loop): ejecución de herramientas en paralelo.
- [Herramientas propias en el Agent SDK](https://code.claude.com/docs/en/agent-sdk/custom-tools): anotaciones de las herramientas (`readOnlyHint`).
- [Varias herramientas en paralelo](https://platform.claude.com/docs/en/agents-and-tools/tool-use/parallel-tool-use).
- [Buenas prácticas de prompts](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices): el apartado sobre pagos, números de cuenta y registros financieros.

## Transcripción

<details>
<summary>Ver la transcripción de la locución</summary>

Texto de la locución tal como se dice en el vídeo (los nombres de fichero y de campo se leen en voz alta: «punto md» es <code>.md</code>).

**1 · Pedirlo o garantizarlo**

Hasta ahora le hemos dado herramientas al agente y le hemos explicado en el prompt cómo usarlas. Para consultar un pedido, con eso basta. Pero hoy el agente de la tienda atiende devoluciones, y una de sus herramientas devuelve dinero. Ahí la pregunta cambia. Ya no es si el agente suele hacerlo bien. Es qué pasa el día que no.

Hay dos maneras de conseguir que se respete una regla. La primera es pedirla en el prompt: antes de reembolsar, comprueba el pedido. El modelo la entiende y casi siempre la sigue. La segunda es imponerla por programa: un trozo de código tuyo que se ejecuta antes de la herramienta y que, si falta la comprobación, no la deja pasar.

La diferencia está en esa palabra, casi. Una instrucción en el prompt influye en lo que decide el modelo, pero quien decide sigue siendo él. Con una conversación larga, un cliente que insiste o un caso raro, alguna vez se la saltará. El código no decide nada: se ejecuta cada vez, y cada vez hace lo mismo.

La documentación de Claude Code lo dice así: los hooks dan control determinista, porque garantizan que ciertas acciones ocurran siempre, en vez de confiar en que el modelo elija hacerlas. Y la guía de prompts, cuando propone un bloque de instrucciones para agentes que manejan pagos, avisa de que ese bloque guía al modelo pero no impone nada. Por eso pide que una persona apruebe cada llamada a cualquier herramienta que pueda mover dinero.

El criterio para elegir es sencillo. Pregúntate qué pasa si la regla se incumple una sola vez. Si lo que sale es un texto algo peor, guíalo con el prompt. Si sale dinero, se borran datos o pasa algo que no se puede deshacer, la regla va en código. Y lo normal es tener las dos: el prompt, para que el modelo planifique bien, y el código, para que la regla se cumpla aunque no lo haga.

Hoy escribimos las piezas que lo garantizan, con el agente de devoluciones de la tienda. Una puerta previa, que no deja reembolsar un pedido sin haberlo comprobado. Un hook antes de la herramienta, que bloquea los reembolsos por encima de un límite y los manda a una persona. Un hook después, que ordena los datos antes de que los lea el modelo. Y un caso con dos problemas a la vez.

**2 · La puerta previa**

Empezamos por la regla más clara. El agente no puede reembolsar nada de un pedido sin haber comprobado antes que ese pedido existe y que es de quien escribe. Comprobar es una herramienta, comprobar pedido, que recibe el número y el email del cliente. Reembolsar es otra. La regla dice que la segunda depende de un dato que devuelve la primera.

A eso lo llamamos una puerta de requisito previo: una herramienta que está cerrada hasta que otra ha devuelto un dato comprobado. Conviene saber una cosa antes de buscarla. A noviembre de dos mil veintiséis, la documentación no trae una puerta así como pieza hecha. Se construye con piezas que sí existen, y esas piezas son los hooks.

Un hook es una función tuya que el Agent SDK llama en un momento concreto del bucle. En Python hay diez momentos posibles, y hoy usamos dos. Pre tool use salta cuando el modelo ha pedido una herramienta y antes de que se ejecute. Post tool use salta cuando la herramienta ya ha devuelto su resultado. El primero puede bloquear la llamada. El segundo ve lo que ha salido.

La puerta usa los dos. Un hook post tool use sobre comprobar pedido mira el resultado y, si dice verificado, apunta ese pedido como comprobado. Un hook pre tool use sobre reembolsar mira esa lista. Si el pedido no está, bloquea la llamada y le dice al modelo por qué. Si está, no opina, y la llamada sigue su camino normal.

Las reglas viven en funciones normales, sin nada del SDK, y así se prueban en local. En la demo, si se intenta reembolsar el pedido mil cuarenta y tres sin comprobarlo, la puerta bloquea. Si se comprueba con un email que no es el de la clienta, el resultado dice que no está verificado y la puerta sigue cerrada. Con su email, se abre.

Dos detalles de diseño. El estado de la puerta es tuyo: aquí, una lista en memoria para la sesión. Y cuando el modelo pide varias consultas a la vez, los post tool use saltan a la vez, así que ese estado tiene que aguantar escrituras que llegan juntas. Si alguna vez necesitas unir el antes y el después de una misma llamada, los dos reciben el mismo tool use id.

**3 · El hook que bloquea y redirige**

Vamos con el código. En Python, un hook es una función asíncrona con tres argumentos. El primero trae los datos del momento: el nombre de la herramienta y su entrada, y en post tool use también la respuesta. El segundo es el tool use id. El tercero está reservado y hoy no trae nada.

La segunda regla es de negocio. En nuestra tienda, un reembolso de más de ciento cincuenta euros no lo decide el agente: lo decide una persona. Ese límite es nuestro, para el ejemplo. Lo vigila otro hook pre tool use sobre reembolsar, que lee el importe de la entrada y lo compara con el límite.

Para bloquear, el hook devuelve un objeto con tres datos dentro de hook specific output. El evento, pre tool use. La decisión, permission decision, con el valor deny. Y el motivo, permission decision reason. Ese motivo no es para un registro: lo lee el modelo, en el lugar donde esperaba el resultado de la herramienta.

Y aquí está lo que convierte un bloqueo en una redirección. Un no a secas deja al modelo sin saber qué hacer. Un buen motivo le dice cuál es el camino correcto. El nuestro dice: este reembolso pasa del límite, no lo hagas tú, llama a traspasar a persona con el resumen del caso y dile al cliente que lo revisa una persona.

Si no hay nada que objetar, el hook devuelve un objeto vacío. Eso significa sin opinión: la llamada sigue el flujo normal de permisos. Y si varios hooks del mismo momento responden distinto, gana el más restrictivo: deny pesa más que defer, defer más que ask, y ask más que allow. Por eso la puerta y el límite pueden ser dos hooks separados sobre la misma herramienta.

Los hooks se registran en las opciones del agente. Para cada momento, una lista de hook matcher: un patrón con el nombre de la herramienta y las funciones que hay que llamar. Nuestras herramientas son de un servidor eme ce pe propio llamado tienda, así que su nombre completo empieza por eme ce pe y el nombre del servidor.

Un detalle que da tranquilidad. Reembolsar está en la lista de herramientas que se aprueban solas, para que el agente no pida permiso a cada paso. Da igual: cuando el modelo pide una herramienta, lo primero que se evalúa son los hooks, y un hook puede denegar la llamada antes de llegar a esa lista.

Ahora, las trampas, porque un hook mal hecho deja pasar justo lo que debía parar. Si tu función lanza una excepción o no devuelve nada, eso no bloquea: la llamada sigue su flujo normal. Para que un fallo cierre la puerta, el hook matcher lleva on failure block, que pide una versión reciente del SDK. Y entonces, cuando no tengas nada que decir, devuelve un objeto vacío.

Más trampas. Deny se escribe en minúsculas; con otra grafía, la respuesta cuenta como fallo. El patrón del matcher solo mira el nombre de la herramienta, no sus argumentos, así que el importe se mira dentro de la función. Y un hook protege una herramienta, no una acción: si la misma acción se puede hacer con otra herramienta, ese hook no la ve.

Lo mismo existe en Claude Code, sin el SDK. Allí los hooks se configuran en los ficheros de settings y suelen ser comandos de terminal. Un comando que sale con el código dos bloquea la llamada igual que deny, y el modelo lee como motivo lo que el comando escribió en su salida de error.

**4 · El hook después: un solo formato**

Pasamos al otro lado de la herramienta. Nuestro agente consulta tres sistemas, y cada uno habla a su manera. Comprobar pedido da la fecha como marca de tiempo Unix, los segundos desde mil novecientos setenta, y el estado como un número. Seguir envío da fechas en ISO ocho mil seiscientos uno, una en hora universal y otra con desfase. Ver devolución vuelve a dar el estado con un número.

El modelo puede convertir todo eso, pero cada conversión es una ocasión de equivocarse. Casi mil ochocientos millones de segundos no dicen nada a simple vista, y una hora universal leída como hora de Madrid descuadra cualquier cuenta de retraso. Es mejor que el modelo no vea nunca esos formatos. Para eso está post tool use.

Un hook post tool use sobre las tres consultas coge cada respuesta, pasa todas las fechas a año, mes, día, hora y minutos en hora de Madrid, y cambia cada número de estado por su palabra. Así, el pedido se creó el catorce de noviembre a las seis y cinco de la tarde y está entregado. El envío se prometió para el dieciocho a las ocho de la tarde y llegó el veintiuno a las once y cuarenta y dos. La devolución está solicitada.

¿Cómo cambia el hook lo que lee el modelo? Devolviendo, dentro de hook specific output, el campo updated tool output con la respuesta nueva. A noviembre de dos mil veintiséis, ese campo sustituye la salida de cualquier herramienta, sea de Claude Code o de un servidor eme ce pe. Si estudias con material anterior verás updated eme ce pe tool output: es el campo antiguo, solo para herramientas eme ce pe, y la documentación recomienda el nuevo.

Tiene condiciones, y conviene decirlas. En las herramientas integradas, la respuesta nueva tiene que respetar la forma de la salida original; si no, se ignora y el modelo ve la original. En las de eme ce pe no se valida nada, así que el cuidado es tuyo. Por eso nuestro hook devuelve la respuesta con la misma forma con la que la recibió, y solo cambia los datos de dentro.

No confundas updated tool output con sus vecinos. Additional context no sustituye nada: añade un texto junto al resultado. Decision block, en post tool use, añade un motivo, pero el modelo sigue viendo la salida original. Y lo más importante: cuando salta post tool use, la herramienta ya se ha ejecutado. Cambias lo que ve el modelo, no lo que ha pasado. Lo que haya que impedir, se impide antes, en pre tool use.

Un aviso más de la documentación. Si al limpiar una respuesta quitas detalles de un error que el modelo necesita, seguirá adelante con una idea equivocada. Normaliza el formato, pero no borres información. Nuestro hook, si no reconoce lo que le llega, no opina y deja la respuesta como estaba.

**5 · El traspaso a una persona**

Volvamos al reembolso bloqueado. El hook le ha dicho al modelo que lo pase a una persona. ¿Cómo se pasa? Igual que con la puerta, la documentación no trae un traspaso hecho. Trae piezas, y cuál te conviene depende de si hay alguien delante mientras el agente trabaja.

Si hay alguien, pre tool use puede devolver ask, y Claude Code le pide confirmación a esa persona con tu motivo a la vista. Pero en una ejecución sin nadie que conteste, esa llamada acaba denegada y el modelo lee el motivo. La otra pieza es defer: termina el turno con stop reason tool deferred, tu aplicación pregunta por su cuenta y después reanuda la sesión. Solo funciona en modo no interactivo y cuando el modelo ha pedido una sola herramienta en ese turno.

Nuestro agente atiende solo, así que usamos lo más simple: una herramienta más, traspasar a persona, que deja el caso en una cola y no mueve dinero. Es lo que sugiere la guía de prompts para un agente que no debe pagar nunca: darle una herramienta que prepara o encola el pago para que lo libere una persona, y ninguna que mueva el dinero. El nuestro sí puede reembolsar, pero solo por debajo del límite.

Lo que importa es qué lleva ese traspaso. Quien lo recibe no ha visto la conversación, no sabe qué herramientas se llamaron y no tiene tiempo de averiguarlo. Si le llega «la clienta tiene un problema con su pedido», tiene que empezar de cero. El resumen tiene que bastarle para decidir sin abrir nada más.

Por eso el traspaso no es un texto libre: es el input schema de la herramienta, con campos obligatorios. Quién es el cliente, con nombre y email. Qué pedido. Qué problema tiene, en una frase. Cuál es la causa, según los datos. Cuánto dinero hay en juego. Qué se ha comprobado ya, cada cosa con su dato. Y qué recomienda hacer el agente, y por qué.

Así es la ficha que esperamos para nuestro caso. Clienta, Lucía Romero. Pedido mil cuarenta y tres. Problema: la lámpara de pie llegó rota. Importe: ciento ochenta y nueve euros. Comprobado: el pedido, con su email; la entrega, tres días después de lo prometido; la devolución, ya solicitada; y los gastos de envío, ya reembolsados. Acción recomendada: reembolsar la lámpara y pedir la recogida. Es un ejemplo escrito por nosotros; el modelo puede decirlo con otras palabras.

Fíjate en el campo de lo comprobado. Separa lo que el agente ha visto en una herramienta de lo que ha contado el cliente. Que la lámpara está rota lo dice la clienta. Que llegó tarde lo dicen los datos del envío. Quien va a aprobar ciento ochenta y nueve euros necesita saber qué está confirmado y qué no.

**6 · Dos problemas, una respuesta**

Queda el caso que lo junta todo. Lucía escribe: mi pedido mil cuarenta y tres llegó tres días tarde, y encima la lámpara de pie venía rota. Son dos problemas en un mensaje, con reglas distintas. El retraso da derecho a recuperar los gastos de envío. El artículo roto, a recuperar su precio.

Lo primero es partir la petición en dos elementos y tratar cada uno por separado. Si el agente los mezcla, lo fácil es que resuelva uno y se olvide del otro, o que conteste dos veces. El prompt de sistema se lo pide: si un mensaje trae varios problemas, sepáralos y resuélvelos todos antes de contestar. Esto sí es guía y no garantía, y está bien que lo sea, porque partir la petición no mueve dinero.

Después, investigar en paralelo. Las tres consultas no dependen unas de otras, así que el modelo puede pedirlas en una misma respuesta: por defecto, Claude puede llamar a varias herramientas a la vez. En el Agent SDK hay un detalle. Las herramientas propias se ejecutan de una en una, salvo que las marques con read only hint. Las nuestras de consulta lo llevan; las de acción, no.

Esa marca es información, no una regla. Una herramienta marcada como de solo lectura puede escribir si su código escribe. Sirve para que el SDK pueda ejecutarlas a la vez. Lo que protege el dinero siguen siendo los hooks.

Las dos investigaciones comparten contexto. El pedido se comprueba una vez y sirve para los dos problemas: abre la puerta para los dos reembolsos y da los precios y los gastos de envío. Las fechas del envío, ya normalizadas, confirman el retraso. Nadie pregunta dos veces lo mismo, y todo queda en la misma conversación.

Luego, cada problema por su camino. Esto es lo que se espera que pase. El reembolso de los gastos de envío, seis euros con noventa y cinco, pasa la puerta y el límite, y se hace. El de la lámpara, ciento ochenta y nueve euros, choca con el límite: el hook lo bloquea y el modelo, con el motivo en la mano, lo traspasa a una persona.

Por último, una sola respuesta para Lucía, que reúne los dos: te hemos devuelto ya los gastos de envío por el retraso, y el reembolso de la lámpara lo está revisando una persona, que te escribirá. Lo hecho y lo pendiente, juntos. Recuerda que este recorrido es el esperado: la demo no se ha ejecutado contra Claude.

**7 · Repaso y práctica**

Cuatro ideas para llevarte. El prompt guía y casi siempre se cumple; el código garantiza. Si incumplir una vez cuesta dinero o no se puede deshacer, la regla va en un hook. Pre tool use impide y redirige con su motivo; post tool use cambia lo que lee el modelo, no lo que ha pasado. Y quien recibe un traspaso no ha visto la conversación: dale una ficha con la que pueda decidir.

Tres preguntas para comprobar que lo tienes. Una: tu hook pre tool use lanza una excepción con un reembolso grande; ¿se bloquea la llamada, y qué cambiarías? Dos: un hook post tool use devuelve updated tool output con otra forma para una herramienta integrada; ¿qué ve el modelo? Tres: el agente atiende solo una de las dos quejas de un cliente; ¿lo arreglas con un hook o con el prompt, y por qué?

La práctica. Coge la demo y añade una regla tuya: por ejemplo, que no se reembolse dos veces lo mismo. Escríbela primero solo en el prompt y después como hook, y prueba las dos versiones con casos que la incumplan. Luego cambia el formato de una de las consultas y comprueba que el hook de después lo sigue normalizando.

En el siguiente vídeo damos un paso atrás: cómo descomponer un trabajo grande en partes que un agente pueda resolver una a una.

</details>

