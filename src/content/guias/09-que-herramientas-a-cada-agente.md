---
title: "Vídeo 09 · Qué herramientas a cada agente"
description: "Cómo repartir las herramientas entre un coordinador y sus subagentes: qué pasa si todos reciben todo, cómo limitar con tools y disallowed tools sin confundirlo con aprobar, cómo cambiar una herramienta genérica por una acotada, cómo abrir una puerta pequeña entre papeles y cómo garantizar el primer paso con tool choice y sin él."
ruta: "claude-certified-architect"
orden: 9
duracion: "20 min"
video: "09-que-herramientas-a-cada-agente.mp4"
subtitulos: "/subtitulos/claude-certified-architect/09-que-herramientas-a-cada-agente.es.vtt"
---

Cómo repartir las herramientas entre un coordinador y sus subagentes: qué pasa si todos reciben todo, cómo limitar con tools y disallowed tools sin confundirlo con aprobar, cómo cambiar una herramienta genérica por una acotada, cómo abrir una puerta pequeña entre papeles y cómo garantizar el primer paso con tool choice y sin él.

<p class="guia__nota">Dura 20 min. Los títulos de cada capítulo saltan a ese punto del vídeo.</p>

> **Sobre la demo:** `reparto.py` y `probar_local.py` no llaman a ninguna API y **sí se han ejecutado**: de ellos salen las cuadrículas, los mensajes de error y las cifras. `coordinador.py` (Agent SDK) y `primer_paso.py` (API) **no se han ejecutado contra Claude**: lo que se cuenta del sintetizador que lee por su cuenta y del orden de llamadas del agente de soporte es un riesgo o lo que se espera, no algo observado.

## Resumen por capítulos

### 1 · Todo el catálogo para todos

<p><button type="button" class="ir-a" data-t="19">▶ Ir a 0:19</button></p>

- **El montaje:** con el Agent SDK (la biblioteca de Anthropic para programar agentes con el motor de Claude Code), la investigación de los vídeos 02 y 03 (por qué subieron las devoluciones en octubre): un coordinador, tres subagentes que investigan (tickets, pedidos y envíos, reseñas) y un sintetizador que une lo que encuentran. Un subagente es un agente al que el coordinador le encarga una parte; se lanza con la herramienta `Agent`.
- **Lo que cambia:** la tienda ya no deja leer sus ficheros a cualquiera. Expone sus datos con herramientas propias desde un servidor MCP (Model Context Protocol, el estándar para ofrecer herramientas a un agente). La pregunta: ¿qué herramientas le das a cada agente?
- **El antes:** definiciones de subagente (`AgentDefinition`) con descripción y prompt, sin el campo `tools`. Según la documentación del Agent SDK, un subagente sin `tools` recibe **todas** las herramientas disponibles para subagentes.
- **En la tienda eso son diez herramientas:** las cuatro del vídeo 07 (`buscar_pedido`, `calcular_reembolso`…), las de soporte del vídeo 04 (con `reembolsar` y `traspasar_a_persona`) y una genérica, `leer_fichero`, que abre la ruta que le pidas. En la cuadrícula de agentes por herramientas: 4 × 10 = 40 marcas. El sintetizador puede reembolsar y el de reseñas puede pasar un caso a una persona. Nadie lo decidió: es el valor por defecto.
- **Los dos problemas que señala la guía de la certificación:**
  1. **Demasiadas herramientas empeoran la elección:** cada vez que actúa, el agente decide entre todas. A noviembre de 2026, la documentación de la API dice que la capacidad de elegir bien se degrada a partir de 30 a 50 herramientas, y aconseja la búsqueda de herramientas (tool search) desde diez. Con diez, aquí el problema no es tanto cuántas como cuáles.
  2. **Herramientas de fuera de su especialidad se usan mal.** El riesgo en la tienda (contado como riesgo, no visto): que el sintetizador, en vez de trabajar con los informes que le pasan, lea tickets por su cuenta con `leer_fichero`. Repetiría el trabajo del de soporte, mezclaría lo que lee con lo que le cuentan y el coordinador perdería el control de lo que circula.
- **Lo que sí dice la documentación:** limitar las herramientas de un subagente reduce el riesgo de acciones que no querías; su ejemplo es un revisor que solo puede leer, para que analice sin modificar nada por accidente.
- **Tool search en el Agent SDK** viene activa por defecto y deja diferidas las herramientas MCP (no se cargan hasta que se buscan). La demo la apaga, porque cada agente verá pocas y así las tiene todas a la vista desde el principio.
- **Un hook que solo anota:** antes de cada llamada a una herramienta de la tienda, apunta quién la hace. Dentro de un subagente, la entrada del hook trae `agent_type` con su nombre. Al final se imprime qué usó cada agente y se marca lo que cae fuera de su papel. (Un hook es una función que el SDK ejecuta en un momento fijo; vídeo 04.)

### 2 · Cada agente, solo lo suyo

<p><button type="button" class="ir-a" data-t="271">▶ Ir a 4:31</button></p>

- **Cada `AgentDefinition` lleva su lista `tools`:**

| Agente | Herramientas |
|---|---|
| Soporte | `tickets_de_semana` |
| Logística | `envios_de_semana` y `buscar_pedido` |
| Reseñas | `resenas_de_semana` |
| Sintetizador | `comprobar_importe` (capítulo 4) |

- **Nombres de herramientas MCP:** `mcp__<servidor>__<herramienta>`, con dos guiones bajos. El servidor se llama `tienda`, así que es `mcp__tienda__tickets_de_semana`.
- **La lista de las que no, `disallowedTools`:** a todos los investigadores se les quitan `reembolsar` y `traspasar_a_persona`. Según la documentación, si están las dos listas, primero se quita lo denegado y después se aplica `tools` sobre lo que queda; una herramienta que está en las dos, se quita.
- **Para qué, si `tools` ya no las nombra:** es una red. Si mañana alguien amplía la lista de un agente con un servidor entero, `reembolsar` sigue fuera. Las dos listas admiten servidores completos: en `tools`, el servidor con asterisco (`mcp__tienda__*`); en `disallowedTools`, un servidor o todas las herramientas MCP de cualquier servidor.
- **La cuadrícula de después:** 13 herramientas en el servidor y 5 marcas, una diagonal por papeles más la segunda de logística. Las que esta investigación no necesita siguen en el servidor para otros agentes. La dibuja una función local, sin modelo, que aplica la regla tal como la entendemos (primero lo denegado, luego `tools`; sin `tools`, todo): sirve para revisar el reparto antes de gastar nada.
- **Limitar no es aprobar.** Poner una herramienta en `tools` la deja disponible, pero no la preaprueba; lo dice la propia tabla de `AgentDefinition`. Igual que con `allowed_tools` en el vídeo 03.
- **Y aprobar importa más que nunca:** para que el SDK ejecute una herramienta propia sin preguntar, hay que listarla en `allowed_tools`. A noviembre de 2026, desde Claude Code 2.1.302, una aplicación del SDK arranca en modo `default`, y en ese modo se deniega cualquier llamada que necesite aprobación y no la tenga.
- **Las opciones del coordinador:** `allowed_tools=["mcp__tienda__*", "Agent"]`. El comodín solo vale detrás del prefijo y de un servidor concreto: `*` solo o `mcp__*` se ignoran y no aprueban nada.

| Capa | Qué decide |
|---|---|
| `tools` (de cada agente) | Qué herramientas ve |
| `allowed_tools` (de las opciones) | Qué se ejecuta sin preguntar |

- Preaprobar todo el servidor no le da a nadie más de lo que ya tiene, porque cada subagente solo ve lo suyo.
- **¿Y el coordinador?** Su `tools=["Agent"]` deja, de las herramientas integradas, solo la de delegar. Pero esa lista no afecta a las herramientas MCP, así que también ve las de la tienda. Su prompt le dice que no consulte datos y el hook que anota dirá si lo hace. Para impedirlo del todo haría falta un hook que deniegue (vídeo 04).

### 3 · De leer fichero a tickets de semana

<p><button type="button" class="ir-a" data-t="489">▶ Ir a 8:09</button></p>

- **Recortar la lista no basta si una herramienta es un embudo.** `leer_fichero` recibe cualquier ruta: al de soporte le sirve para abrir tickets, pero también pedidos, reseñas o código. En la prueba local abre el fichero de tickets de la semana 42 y, con la misma facilidad, `tienda.py`. En la demo está encerrada en su carpeta, pero dentro abre cualquier cosa.
- **La acotada, `tickets_de_semana`, no recibe una ruta sino una semana** con formato `AAAA-Www` (año, W y número). Comprueba que está bien escrita y que hay datos de esa semana; la ruta la construye ella dentro de la carpeta de tickets y comprueba que no se ha salido.
- **Probado en local:**

| Entrada | Resultado |
|---|---|
| Una ruta con puntos y barras que sale de la carpeta | Error: no es una semana; formato, ejemplo y semanas con datos |
| `2026-42` (sin la W) | El mismo error |
| `2026-W45` | Error: no hay datos; hay de la 40 a la 44 |
| `2026-W42` | Tres tickets |

- **Errores útiles, como en el vídeo 08:** dicen qué falló y qué hacer (cómo se escribe una semana y qué semanas hay). El agente puede corregirse en la vuelta siguiente sin preguntar.
- **Vacío no es fallo:** pedir una semana sin datos es un error; pedir los envíos de una semana en la que no salió ningún pedido devuelve una lista vacía, que es un resultado válido.
- **Otras ganancias:** una herramienta acotada se describe en una frase y no se confunde con otra («solo tickets; para envíos o reseñas hay otras»), y devuelve justo lo que el agente necesita, como aconseja la documentación: solo la información que sirve para el siguiente paso.

### 4 · Una puerta pequeña entre papeles

<p><button type="button" class="ir-a" data-t="620">▶ Ir a 10:20</button></p>

- **El caso real:** el informe de logística dice que el pedido 3231 costó 79,90 euros. Antes de escribirlo en la síntesis, el sintetizador quiere confirmarlo, y eso pasa en cada síntesis.
- **Dos salidas malas:** darle `buscar_pedido` o `leer_fichero` (vuelve a poder investigar por su cuenta), o que cada comprobación pase por el coordinador (una vuelta entera por cada cifra, para algo que se hace a todas horas).
- **La buena: una herramienta de otro papel, acotada al mínimo.** `comprobar_importe` recibe un pedido y un importe y responde sí o no. No devuelve el importe correcto ni ningún otro dato.
- **Probado en local:** 3231 con 79,90, coincide. Con 89,90, no coincide, con una nota: si necesitas el correcto, pídeselo al coordinador. Con el pedido 9999, que no existe, error y el mismo camino.
- **Lo que no se resuelve con esa puerta vuelve por el centro:** el prompt del sintetizador le dice que, si le falta algo de un pedido, no lo busque y diga qué falta; el del coordinador, que se lo pida a logística y vuelva a pasarle todo al sintetizador. La estrella del vídeo 02 (todo pasa por el coordinador) sigue entera.
- **El criterio:** cada agente, las herramientas de su papel. Alguna de otro papel solo para una necesidad muy frecuente, recortada hasta que no sirva para otra cosa. Lo raro o complejo, por el coordinador. En la cuadrícula: una diagonal con una sola marca fuera de sitio, puesta a propósito. El patrón es diseño nuestro siguiendo la guía; la documentación tiene las piezas, no el patrón con nombre.
- **Aviso de la documentación:** en `tools` se puede escribir `Agent(nombre1, nombre2)` para limitar a qué subagentes se puede lanzar, pero solo funciona en un agente que corre como hilo principal (lanzado con la opción `--agent` de Claude Code). En la definición de un subagente, la lista entre paréntesis se ignora. Aquí no hace falta: los subagentes no lanzan a otros (anidado limitado a una capa, como en el vídeo 02).

### 5 · El primer paso, con tool choice

<p><button type="button" class="ir-a" data-t="786">▶ Ir a 13:06</button></p>

- **El caso:** el agente de soporte atiende el ticket T214. La clienta dice que la Trail Sierra le queda pequeña y pregunta cuándo llegó el paquete; su texto no trae el número de pedido, el formulario sí. Lo devuelve `extraer_ticket`, junto con el motivo.
- **El orden importa:** si salta directo a `seguir_envio`, tiene que adivinar el pedido o preguntárselo a la clienta, que ya lo dio. Queremos que lo primero sea siempre `extraer_ticket`.
- **`tool_choice`, el parámetro de la API que controla si el modelo debe llamar a una herramienta** (se trata a fondo en el vídeo 17):

| Valor | Qué hace |
|---|---|
| `auto` | El modelo decide si llama a una herramienta o contesta. Por defecto cuando hay herramientas |
| `any` | Tiene que llamar a alguna, la que elija |
| `tool` con un nombre | Tiene que llamar a esa |
| `none` | No puede llamar a ninguna |

- **Cómo lo plantea la guía de la certificación:** primer turno con `{"type": "tool", "name": "extraer_ticket"}`, así la respuesta empieza por esa llamada; segundo turno con `any`, para que consulte el pedido o el envío (el que elija) y no conteste solo con texto; del tercero en adelante, `auto`.
- **Lo que se espera** en un modelo que admita forzar (no es una salida vista): turno 1, `extraer_ticket`, que devuelve el pedido 3231 y el motivo «talla»; turno 2, `seguir_envio` o `buscar_pedido`; turno 3, la respuesta a la clienta.

### 6 · El mismo orden, hoy

<p><button type="button" class="ir-a" data-t="899">▶ Ir a 14:59</button></p>

- **Lo que ha cambiado:** a noviembre de 2026, la documentación lista seis modelos recientes en los que `tool_choice` con `any` o con una herramienta concreta devuelve un error 400 (la API rechaza la petición). `auto` y `none` siguen funcionando, y otros modelos sí admiten forzar. El modelo de la demo es uno de esos seis, así que la primera vía captura el 400, lo imprime y deja paso a las otras dos. La idea de la guía sigue siendo buena; lo que cambia es quién la garantiza.
- **Vía 2, la que propone la referencia de la API:** `tool_choice` en `auto`, la expectativa escrita en el prompt («llama primero a extraer_ticket y consulta el pedido o el envío antes de contestar») y `strict` en las herramientas, para que los datos que mande el modelo cumplan el esquema.
- **Pero `auto` no garantiza la llamada**, y la documentación lo dice: comprueba que llegó y, si no, repite. Lo hace `llama_a()`: mira si la respuesta trae un bloque `tool_use` (la llamada a una herramienta) y, con nombre, si es de esa herramienta; sin nombre hace el papel de `any`.
- **Si la comprobación falla,** el programa repite la petición con un recordatorio al final del último mensaje, detrás de los resultados de herramienta si los hay. La respuesta que no servía no entra en la conversación. Tras tres intentos sin la llamada, se rinde con un error. Antes esa garantía te la daba la API; ahora son unas pocas líneas tuyas.
- **`disable_parallel_tool_use`** sigue valiendo con `auto`: como mucho una llamada por respuesta. Lo que desaparece en esos modelos es la combinación que daba exactamente una (con `any` o con una herramienta forzada). La demo la usa en el primer turno: si llega `extraer_ticket`, llega sola.
- **Vía 3, el paso en tu código:** si el primer paso es una consulta fija, tu programa la hace antes del bucle y mete los datos en el primer mensaje. `extraer_ticket` ni siquiera se ofrece como herramienta. El orden no depende del modelo.
- **En el Agent SDK de Python no hay opción `tool_choice`** (buscada en la versión instalada). El orden se impone haciendo el primer paso en tu código antes de llamar a `query`, o con la puerta previa del vídeo 04: un hook `PostToolUse` anota que `extraer_ticket` ya se hizo, y un hook `PreToolUse` sobre `buscar_pedido` y `seguir_envio` deniega la llamada mientras no esté anotado, con un motivo que el modelo lee («primero, extrae el ticket»). No fuerza qué llama el modelo, pero no deja pasar nada fuera de orden.

| Para… | Lo que plantea la guía | Para construir hoy con los modelos más recientes |
|---|---|---|
| Que el primer paso sea uno concreto | `tool_choice` con esa herramienta | `auto` con la instrucción y una comprobación tuya, el paso hecho en código o un hook en el Agent SDK |
| Que no conteste sin consultar | `any` | `llama_a()` sin nombre y repetir |
| El resto | `auto` | `auto` |

### 7 · Repaso y práctica

<p><button type="button" class="ir-a" data-t="1098">▶ Ir a 18:18</button></p>

- **Cuatro ideas:** sin la lista `tools`, un subagente hereda todo, y eso no es un reparto. Cada agente, las herramientas de su papel, acotadas y con errores útiles. Una herramienta de otro papel solo para lo muy frecuente, recortada al mínimo, y lo demás por el coordinador. `tools` limita, `allowed_tools` aprueba, y el orden de los pasos hoy lo garantizas tú.
- **Tres preguntas para comprobar que lo tienes:**
  1. Has listado una herramienta MCP en el `tools` de un subagente y todas sus llamadas se deniegan. ¿Qué te falta?
  2. El sintetizador necesita a veces la fecha de entrega de un pedido. ¿Le das `seguir_envio` o lo mandas por el coordinador, y por qué?
  3. Tu agente tiene que leer el formulario antes que nada y el modelo no admite forzar. ¿Qué dos caminos tienes?
- **Práctica:** ejecuta en local `reparto.py`. Añade al sintetizador `buscar_pedido` y mira cómo cambia la cuadrícula. Después añádela también a `disallowedTools` y mira qué marcas desaparecen: también la de logística, porque esa lista la comparten todos. Escribe tu propia versión acotada de `leer_fichero` para las reseñas, con un error que diga qué hacer.
- **Próximo vídeo:** Claude Code: cómo se conectan servidores MCP y cómo elegir entre sus herramientas integradas.

## Código y comandos

Python con `claude-agent-sdk` y con el SDK de la API (`anthropic`). Lo que se indica como salida real se ha ejecutado en local, sin modelo.

### Antes y después: las definiciones de los subagentes

```python
def mcp(nombre: str) -> str:
    return f"mcp__tienda__{nombre}"

NUNCA = [mcp("reembolsar"), mcp("traspasar_a_persona")]  # se quitan antes de mirar tools

HERRAMIENTAS = {
    "soporte": [mcp("tickets_de_semana")],
    "logistica": [mcp("envios_de_semana"), mcp("buscar_pedido")],
    "resenas": [mcp("resenas_de_semana")],
    "sintetizador": [mcp("comprobar_importe")],  # la puerta pequeña hacia los pedidos
}

def antes() -> dict[str, AgentDefinition]:
    """Sin tools: cada subagente hereda todo lo disponible."""
    return {n: AgentDefinition(description=d, prompt=p) for n, (d, p) in PAPELES.items()}

def despues() -> dict[str, AgentDefinition]:
    return {n: AgentDefinition(description=d, prompt=p, tools=HERRAMIENTAS[n],
                               disallowedTools=NUNCA)
            for n, (d, p) in PAPELES.items()}
```

### El reparto, revisado sin modelo (reparto.py, salida real)

```text
DESPUÉS
                      sopor  logis  resen  sinte
buscar_pedido           .      x      .      .
seguir_envio            .      .      .      .
reembolsar              .      .      .      .
traspasar_a_persona     .      .      .      .
…
tickets_de_semana       x      .      .      .
envios_de_semana        .      x      .      .
resenas_de_semana       .      .      x      .
comprobar_importe       .      .      .      x
4 agentes, 13 herramientas, 5 marcas
```

Con `antes()`, la misma tabla sale llena: 4 agentes, 10 herramientas, 40 marcas.

### Las opciones del coordinador (resumidas)

```python
ClaudeAgentOptions(
    system_prompt=COORDINADOR,
    agents=agentes,
    tools=["Agent"],                                   # de las integradas, solo la de delegar
    mcp_servers={"tienda": servidor(catalogo)},
    allowed_tools=["mcp__tienda__*", "Agent"],         # tools limita; esto preaprueba
    hooks={"PreToolUse": [HookMatcher(matcher="^mcp__tienda__", hooks=[anotar_uso])]},
    env={"CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH": "1",  # los subagentes no lanzan otros
         "ENABLE_TOOL_SEARCH": "false"},               # cada uno ve sus definiciones enteras
    max_turns=30,                                      # red de seguridad
)
```

- `allowed_tools`: sin esto, en modo `default` las llamadas a la tienda se deniegan.
- `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` y `ENABLE_TOOL_SEARCH`: variables de entorno para limitar el anidado a una capa y apagar la búsqueda de herramientas.

### El hook que solo anota quién llama a qué

```python
async def anotar_uso(input_data, tool_use_id, context):
    """Solo anota quién llama a qué. agent_type llega cuando llama un subagente."""
    quien = input_data.get("agent_type") or "coordinador"
    USOS[quien][input_data["tool_name"].removeprefix("mcp__tienda__")] += 1
    return {}  # sin opinión: la llamada sigue su camino
```

### Una herramienta acotada con errores útiles

```python
@tool("tickets_de_semana", "Tickets de soporte de una semana: id, fecha y texto. "
      "Solo tickets; para envíos o reseñas hay otras herramientas.",
      {"semana": SEMANA}, annotations=SOLO_LECTURA)
async def tickets_de_semana(args: dict[str, Any]) -> dict[str, Any]:
    return resultado(tienda.tickets_de_semana, args["semana"])


def resultado(funcion, *args) -> dict[str, Any]:
    """Ejecuta una función de tienda.py. Si falla, el modelo lee el motivo (vídeo 08)."""
    try:
        datos = funcion(*args)
    except tienda.ErrorTienda as error:
        return {"content": [{"type": "text", "text": str(error)}], "is_error": True}
    texto = datos if isinstance(datos, str) else json.dumps(datos, ensure_ascii=False)
    return {"content": [{"type": "text", "text": texto}]}
```

`tienda.tickets_de_semana` valida la semana con `re.fullmatch(r"\d{4}-W\d{2}", semana)` y comprueba que haya datos antes de construir la ruta. Salida real en local:

```text
tickets_de_semana({'semana': '2026-42'}) -> ERROR: '2026-42' no es una semana. Escríbela como AAAA-Www, por ejemplo 2026-W40. Hay datos de 2026-W40 a 2026-W44.
tickets_de_semana({'semana': '2026-W45'}) -> ERROR: No hay datos de la semana 2026-W45. Hay de 2026-W40 a 2026-W44.
envios_de_semana({'semana': '2026-W44'}) -> ok: []
```

### La puerta pequeña del sintetizador (salida real)

```text
comprobar_importe({'pedido': '3231', 'importe': 79.9}) -> ok: {"pedido": "3231", "importe": 79.9, "coincide": true}
comprobar_importe({'pedido': '3231', 'importe': 89.9}) -> ok: {"pedido": "3231", "importe": 89.9, "coincide": false, "nota": "No es el importe de ese pedido. Si necesitas el correcto, pídeselo al coordinador."}
comprobar_importe({'pedido': '9999', 'importe': 10}) -> ERROR: No hay ningún pedido 9999. Esta herramienta solo confirma importes: para cualquier otra cosa de un pedido, pídesela al coordinador.
```

### Vía 1: forzar con tool_choice, como plantea la guía

```python
FORZADA = {"type": "tool", "name": "extraer_ticket"}  # turno 1: esta y ahora
ANY = {"type": "any"}                                 # turno 2: alguna herramienta; texto no
AUTO = {"type": "auto"}                               # del tercero en adelante

primeros = [FORZADA, ANY]
for vuelta in range(MAX_VUELTAS):
    eleccion = primeros[vuelta] if vuelta < len(primeros) else AUTO
    ...
```

En los modelos que no admiten forzar, la petición falla con un 400 (`anthropic.BadRequestError`); la demo lo captura y sigue con las otras vías.

### Vía 2: auto, instrucción, comprobar y repetir

```python
INSTRUCCION = ("Llama primero a extraer_ticket. Después consulta el pedido o el envío "
               "con una herramienta antes de contestar al cliente.")
UNA_SOLA = {"type": "auto", "disable_parallel_tool_use": True}  # turno 1


def llama_a(respuesta, nombre: str | None = None) -> bool:
    """¿Trae la respuesta un tool_use? Con nombre, ¿de esa herramienta?"""
    return any(b.type == "tool_use" and (nombre is None or b.name == nombre)
               for b in respuesta.content)


def con_recordatorio(mensajes, recordatorio: str) -> list:
    """Copia de la conversación con un texto añadido al último mensaje del usuario,
    detrás de los tool_result si los hay."""
    ultimo = mensajes[-1]["content"]
    bloques = [{"type": "text", "text": ultimo}] if isinstance(ultimo, str) else ultimo
    return mensajes[:-1] + [{"role": "user", "content": [*bloques, {"type": "text", "text": recordatorio}]}]
```

En el bucle, el turno 1 espera `extraer_ticket` y el 2 cualquier herramienta (`nombre=None`). Si `llama_a()` falla, se repite la petición con `con_recordatorio(mensajes, "Antes de seguir, llama a …")`, hasta tres intentos; la respuesta que no servía no entra en la conversación. Las herramientas llevan `"strict": True`.

### Vía 3: el primer paso en tu código

```python
def en_codigo(cliente, traza) -> str:
    """El primer paso no se le deja al modelo: lo hace tu programa antes del bucle."""
    datos = tienda.extraer_ticket(TICKET)  # sin modelo de por medio
    mensajes = [{"role": "user", "content": f"Atiende este ticket: "
                 f"{json.dumps(datos, ensure_ascii=False)}"}]
    for _ in range(MAX_VUELTAS):
        respuesta = pedir(cliente, mensajes, [BUSCAR, SEGUIR], AUTO)  # ya sin EXTRAER
        ...
```

## Fuentes

- [Agent SDK · Subagents](https://code.claude.com/docs/en/agent-sdk/subagents): tabla de `AgentDefinition` (`tools` limita y no preaprueba; sin `tools` hereda todo), `disallowedTools` y restricciones de herramientas.
- [Claude Code · Subagents](https://code.claude.com/docs/en/sub-agents): herramientas disponibles, primero `disallowedTools` y después `tools`, y `Agent(...)` solo en el hilo principal.
- [Agent SDK · Custom tools](https://code.claude.com/docs/en/agent-sdk/custom-tools): nombres `mcp__servidor__herramienta`, `allowedTools` para preaprobar, comodín por servidor y `tools` que no afecta a las herramientas MCP.
- [Agent SDK · Permissions](https://code.claude.com/docs/en/agent-sdk/permissions): `allowed_tools` preaprueba y no restringe, comodines solo tras `mcp__<servidor>__` y el modo `default`.
- [Agent SDK · Tool search](https://code.claude.com/docs/en/agent-sdk/tool-search): activa por defecto y cómo apagarla.
- [Agent SDK · Hooks](https://code.claude.com/docs/en/agent-sdk/hooks): `agent_id` y `agent_type` en la entrada del hook dentro de un subagente, matchers y motivo de denegación.
- [Define tools](https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools): forzar el uso de herramientas, los cuatro valores de `tool_choice`, los modelos que no admiten forzar y buenas prácticas para definir herramientas.
- [Tool search tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool) y [Manage tool context](https://platform.claude.com/docs/en/agents-and-tools/tool-use/manage-tool-context): la degradación a partir de 30 a 50 herramientas y la búsqueda desde diez.
- Paquete `claude-agent-sdk` 0.2.189 para Python.
- Vídeos relacionados de la serie: 02 y 03 (coordinador y subagentes), 04 (hooks y puertas), 07 (el catálogo), 08 (errores útiles), 10 (MCP en Claude Code) y 17 (salida estructurada y `tool_choice`).

## Transcripción

<details>
<summary>Ver la transcripción de la locución</summary>

Texto de la locución tal como se dice en el vídeo (los nombres de fichero y de campo se leen en voz alta: «punto md» es <code>.md</code>).

**1 · Todo el catálogo para todos**

Volvemos a la investigación de los vídeos dos y tres: por qué subieron las devoluciones de la tienda en octubre. Un coordinador, tres subagentes que investigan, uno de tickets, uno de pedidos y envíos y uno de reseñas, y un sintetizador que une lo que encuentran. Allí cada subagente leía su fichero con la herramienta de leer, y el sintetizador iba sin herramientas para leer datos.

Hoy cambia una cosa. La tienda ya no deja leer sus ficheros a cualquiera: expone sus datos con herramientas propias, desde un servidor eme ce pe. Son las que hemos ido escribiendo en el curso, más alguna nueva. Y aparece la pregunta de este vídeo: de todas esas herramientas, ¿cuáles le das a cada agente?

Vamos a ver cinco cosas. Qué pasa si no eliges y todos reciben todo. Cómo se limita lo que tiene cada subagente, y por qué limitar no es lo mismo que aprobar. Cómo se cambia una herramienta genérica por otra acotada. Cómo se abre una puerta pequeña entre dos papeles. Y cómo se consigue que un paso vaya siempre el primero, con tool choice y sin él.

Empezamos por el antes. Escribimos las definiciones de los subagentes sin el campo tools, con su descripción y su prompt y nada más. Es lo que sale si no te paras a pensarlo. Y la documentación del Agent SDK dice qué pasa entonces: un subagente sin tools recibe todas las herramientas disponibles para subagentes.

En nuestra tienda, eso es el catálogo entero. Las cuatro herramientas del vídeo siete, como buscar pedido o calcular reembolso. Las de soporte del vídeo cuatro, con reembolsar y traspasar a una persona. Y una genérica, leer fichero, que abre la ruta que le pidas. Diez herramientas en total.

Si lo pintamos como una cuadrícula, con los agentes en columnas y las herramientas en filas, sale todo marcado. Cuatro agentes por diez herramientas, cuarenta marcas. El sintetizador puede reembolsar. El de reseñas puede pasar un caso a una persona. Nadie lo ha decidido así: es el valor por defecto.

¿Y qué tiene de malo, si cada agente tiene su prompt? La guía de la certificación señala dos problemas. El primero: dar a un agente muchas más herramientas de las que necesita empeora lo bien que elige. Cada vez que va a actuar, decide entre todas, y cuantas más hay, más difícil es esa decisión.

A noviembre de dos mil veintiséis, la documentación de la API pone cifras a ese efecto. La capacidad del modelo para elegir la herramienta correcta se degrada cuando pasas de entre treinta y cincuenta herramientas disponibles. Y la búsqueda de herramientas, tool search, se aconseja a partir de diez.

Nuestras diez quedan lejos de treinta. Así que aquí el problema no es tanto cuántas como cuáles. Y un matiz: en el Agent SDK la búsqueda de herramientas viene activa por defecto y deja diferidas las herramientas eme ce pe. En nuestra demo la apagamos, porque cada agente va a ver pocas: así tiene todas las suyas a la vista desde el principio.

El segundo problema que señala la guía es ese: un agente con herramientas de fuera de su especialidad tiende a usarlas mal. En nuestro caso, lo que puede pasar es que el sintetizador, en vez de trabajar con los informes que le pasan, se ponga a leer tickets por su cuenta con leer fichero. Lo contamos como un riesgo, no como algo visto: esta demo no se ha ejecutado contra Claude.

¿Por qué es un problema, si al fin y al cabo está leyendo datos de verdad? Porque el valor del sintetizador está en trabajar con lo que el coordinador le pasa, hallazgos completos y con su fuente, como en el vídeo tres. Si lee por su cuenta, repite el trabajo del de soporte, mezcla lo que leyó con lo que le contaron y el coordinador pierde el control de lo que circula.

Las páginas de la documentación que hemos leído no lo cuentan con esas palabras. Lo que sí dicen es que limitar las herramientas de un subagente reduce el riesgo de acciones que no querías, y pone el ejemplo de un revisor que solo puede leer, para que analice sin modificar nada por accidente.

Para verlo cuando se ejecute, la demo trae un hook que solo anota. Antes de cada llamada a una herramienta de la tienda apunta quién la hace. Dentro de un subagente, la entrada del hook trae el campo agent type con su nombre. Al final, el programa imprime qué usó cada agente y marca lo que cae fuera de su papel.

**2 · Cada agente, solo lo suyo**

El arreglo empieza en la definición. Cada agent definition lleva su lista tools con las herramientas de su papel. El de soporte, solo tickets de semana. El de logística, envíos de semana y buscar pedido. El de reseñas, reseñas de semana. Y el sintetizador, una sola, comprobar importe, que veremos en el capítulo cuatro.

Fíjate en cómo se escriben los nombres. Una herramienta de un servidor eme ce pe se nombra con el prefijo eme ce pe, el nombre del servidor y el de la herramienta, separados por dos guiones bajos. Nuestro servidor se llama tienda, así que tickets de semana se escribe con el prefijo y tienda delante.

Además de la lista de las que sí, hay una lista de las que no: disallowed tools. A todos los investigadores les quitamos reembolsar y traspasar a una persona. Según la documentación, si están las dos listas, primero se quita lo denegado y después se aplica tools sobre lo que queda. Y una herramienta que aparece en las dos, se quita.

¿Para qué la segunda lista, si tools ya no las nombra? Es una red. Si mañana alguien amplía la lista de un agente con un servidor entero, reembolsar sigue fuera. Las dos listas admiten servidores completos: en tools, el nombre del servidor seguido de un asterisco; en disallowed tools, el servidor, o todas las herramientas eme ce pe de cualquier servidor.

Con eso, la cuadrícula de después ya no está llena. Trece herramientas en el servidor y cinco marcas: una diagonal por papeles, más el de logística con dos. Las del catálogo que esta investigación no necesita siguen en el servidor, para otros agentes, pero ninguno de estos cuatro las tiene.

Esa cuadrícula la dibuja una función local que no llama a ningún modelo. Aplica la regla de la documentación tal como la hemos entendido: primero lo denegado, luego tools, y sin tools, todo. Sirve para revisar el reparto antes de gastar nada, como la comprobación de solapes del vídeo dos.

Ahora, un matiz que da muchos sustos. Poner una herramienta en tools la deja disponible, pero no la aprueba. La documentación lo escribe en la misma tabla del agent definition: listarla no la preaprueba. Limitar lo que un agente puede ver y aprobar que lo use sin preguntar son dos cosas distintas, igual que vimos en el vídeo tres con allowed tools.

Y aprobar importa más que nunca. Para que el SDK ejecute una herramienta propia sin preguntar, la documentación indica listarla en allowed tools. A noviembre de dos mil veintiséis, desde la versión dos punto uno punto trescientos dos de Claude Code, una aplicación del SDK arranca en modo default, y en ese modo se deniega cualquier llamada que necesite aprobación y no la tenga.

Por eso las opciones del coordinador llevan allowed tools con dos entradas: todas las herramientas del servidor tienda, con el asterisco, y la herramienta Agent. Ojo con el comodín: solo vale detrás del prefijo y de un servidor concreto. Un asterisco solo, o el prefijo eme ce pe con un asterisco, se ignoran y no aprueban nada.

Quedan así dos capas, y conviene no mezclarlas. Tools decide qué ve cada agente. Allowed tools decide qué se ejecuta sin preguntar. Preaprobar todo el servidor no le da a nadie más de lo que ya tiene, porque cada subagente solo ve lo suyo.

¿Y el coordinador? En sus opciones, tools lleva solo Agent: de las herramientas integradas, únicamente la de delegar. Pero esa lista no afecta a las herramientas eme ce pe, así que el coordinador también ve las de la tienda. Su prompt le dice que no consulte datos, y el hook que anota nos dirá si lo hace. Si quisieras impedirlo del todo, sería un hook que deniega, como los del vídeo cuatro.

**3 · De leer fichero a tickets de semana**

Recortar la lista no basta si una de las herramientas es un embudo. Leer fichero recibe una ruta, la que sea, y devuelve lo que haya dentro. Al de soporte le sirve para abrir tickets, pero también para abrir pedidos, reseñas o código. La herramienta no sabe qué es un ticket.

En la prueba local se ve. Leer fichero abre el fichero de tickets de la semana cuarenta y dos, y con la misma facilidad abre tienda punto pe y, el código de la propia tienda. En la demo la hemos encerrado en su carpeta para que no lea ficheros del equipo, pero dentro de esa carpeta abre cualquier cosa.

La acotada se llama tickets de semana. No recibe una ruta: recibe una semana, escrita con el año, una uve doble y el número de semana. Comprueba que está bien escrita y que hay datos de esa semana. La ruta la construye ella, dentro de la carpeta de tickets, y antes de abrir comprueba que no se ha salido.

Probamos lo que haría daño con la genérica. Una ruta con puntos y barras que sale de la carpeta: error, eso no es una semana. Una semana sin la uve doble: mismo error, con el formato y un ejemplo. La semana cuarenta y cinco: no hay datos, hay de la cuarenta a la cuarenta y cuatro. Y la cuarenta y dos: tres tickets.

Fíjate en los mensajes, porque son errores útiles, como en el vídeo ocho. No dicen solo que algo falló. Dicen qué falló y qué hacer: cómo se escribe una semana y qué semanas hay. El agente puede corregirse en la vuelta siguiente sin preguntar a nadie.

Y una distinción que viene del mismo vídeo. Pedir una semana de la que no hay datos es un error. Pero pedir los envíos de una semana en la que no salió ningún pedido no lo es: es una lista vacía, y es un resultado válido. La herramienta los separa para que el agente no confunda un fallo con un cero.

Hay otra ganancia, menos visible. Una herramienta acotada se describe en una frase y no se confunde con otra: tickets de semana dice que solo da tickets y que para envíos o reseñas hay otras. Y devuelve justo lo que el agente necesita, que es lo que aconseja la documentación: respuestas con solo la información que sirve para el siguiente paso.

**4 · Una puerta pequeña entre papeles**

Hasta aquí, cada uno con lo suyo. Pero el reparto estricto choca con un caso real. El informe de logística dice que el pedido tres mil doscientos treinta y uno costó setenta y nueve euros con noventa. Antes de escribir esa cifra en la síntesis, el sintetizador quiere confirmarla. Y eso pasa en cada síntesis, porque todas citan importes.

Hay dos salidas malas. Una es darle al sintetizador buscar pedido, o volver a darle leer fichero. Entonces vuelve a poder investigar por su cuenta, y estamos en el capítulo uno. La otra es que cada comprobación pase por el coordinador: una vuelta entera de la estrella por cada cifra, para algo que se hace a todas horas.

La salida buena es una herramienta de otro papel, pero acotada a lo mínimo: comprobar importe. Recibe un pedido y un importe y responde sí o no. No devuelve el importe correcto ni ningún otro dato del pedido. Sirve para lo frecuente, confirmar una cifra, y para nada más.

En la prueba local, el pedido tres mil doscientos treinta y uno con setenta y nueve con noventa: coincide. Con ochenta y nueve con noventa: no coincide, y una nota que dice que, si necesita el importe correcto, se lo pida al coordinador. Con un pedido que no existe, el nueve mil novecientos noventa y nueve: error, y el mismo camino.

Porque lo que no se resuelve con esa puerta vuelve por el centro. El prompt del sintetizador le dice que, si le falta algo de un pedido, no lo busque: que diga qué falta. Y el del coordinador le dice que, en ese caso, se lo pida al de logística y vuelva a pasarle todo al sintetizador. La estrella del vídeo dos sigue entera.

El criterio, entonces, es este. Cada agente, las herramientas de su papel. Alguna de otro papel solo para una necesidad muy frecuente, y recortada hasta que no sirva para otra cosa. Lo que sea raro o complejo, por el coordinador. En la cuadrícula se ve como una diagonal con una sola marca fuera de sitio, y esa marca está puesta a propósito.

Ese patrón es diseño nuestro, siguiendo lo que plantea la guía. En las páginas que hemos leído están las piezas, tools en cada subagente y la herramienta Agent en el coordinador, pero no el patrón con nombre propio.

Y un aviso de la documentación, para no buscar el control donde no está. En la lista tools se puede escribir Agent con nombres de subagentes entre paréntesis, para limitar a cuáles se puede lanzar. Eso solo funciona en un agente que corre como hilo principal, lanzado con la opción agent de Claude Code. En la definición de un subagente, la lista entre paréntesis se ignora.

En nuestro diseño no hace falta, porque los subagentes no lanzan a otros: limitamos el anidado a una capa, como en el vídeo dos. Quien decide a quién se llama es el coordinador.

**5 · El primer paso, con tool choice**

Cambiamos de agente. El de soporte atiende el ticket doscientos catorce. La clienta escribe que la Trail Sierra le queda pequeña y pregunta cuándo llegó el paquete. Su texto no trae el número de pedido. El formulario del ticket, sí. Lo devuelve una herramienta, extraer ticket, junto con el motivo.

Aquí el orden importa. Si el agente salta directo a seguir envío, tiene que adivinar el pedido, o preguntárselo a la clienta, que ya lo dio al rellenar el formulario. Queremos que lo primero sea siempre extraer ticket, y que después mire el pedido o el envío.

Para eso existe un parámetro que ya vimos en el vídeo diecisiete, tool choice, y aquí solo lo recordamos. Tiene cuatro valores. Auto: el modelo decide si llama a una herramienta o contesta, y es el valor por defecto cuando hay herramientas. Any: tiene que llamar a alguna, la que elija. Tool con un nombre: tiene que llamar a esa. Y none: no puede llamar a ninguna.

Así lo plantea la guía de la certificación para el orden. En la primera llamada pones tool choice de tipo tool con extraer ticket. La respuesta empieza directamente por esa llamada: el modelo no puede contestar ni escoger otra. Y en las llamadas siguientes vuelves a auto, para que decida él con los datos del ticket ya delante.

Any sirve para otra garantía. No queremos que el agente conteste a la clienta sin haber consultado nada. En el segundo turno no importa qué consulte, el pedido o el envío, pero algo tiene que consultar. Con any, el modelo elige la herramienta, pero no puede responder con texto. Del tercer turno en adelante, auto.

Lo que esperamos de ese recorrido, en un modelo que admita forzar: en el primer turno, extraer ticket, que devuelve el pedido tres mil doscientos treinta y uno y el motivo talla. En el segundo, seguir envío o buscar pedido. Y en el tercero, la respuesta a la clienta. Es lo que se espera, no una salida que hayamos visto.

**6 · El mismo orden, hoy**

Ahora lo que ha cambiado. A noviembre de dos mil veintiséis, la documentación lista seis modelos recientes en los que tool choice con any o con una herramienta concreta devuelve un error cuatrocientos. La API rechaza la petición. Auto y none siguen funcionando, y otros modelos sí admiten forzar. El modelo de nuestra demo es uno de esos seis.

Por eso la primera vía de la demo captura ese error, lo imprime y deja paso a las otras dos. Con estos modelos, ni forzar el primer paso ni any para garantizar una llamada sirven ya tal cual. La idea de la guía sigue siendo buena. Lo que cambia es quién la garantiza.

La segunda vía es la que propone la referencia de la API. Tool choice en auto. La expectativa, escrita en el prompt: llama primero a extraer ticket, y después consulta el pedido o el envío antes de contestar. Y strict en las herramientas, para que los datos que mande el modelo cumplan el esquema, como vimos en el vídeo diecisiete.

Pero auto no garantiza la llamada, y la documentación lo dice: comprueba que llegó y, si no, repite. Eso hace nuestra función llama a. Mira si la respuesta trae un bloque tool use y, si le das un nombre, si es de esa herramienta. Sin nombre, hace el papel de any: vale cualquier herramienta, pero no solo texto.

Si la comprobación falla, el programa repite la petición con un recordatorio al final del último mensaje, detrás de los resultados de herramienta si los hay. La respuesta que no servía no entra en la conversación. Tras tres intentos sin la llamada, se rinde con un error. Antes, esa garantía te la daba la API. Ahora son unas pocas líneas tuyas.

Un detalle más de la misma referencia. Disable parallel tool use sigue valiendo con auto: como mucho una llamada por respuesta. Lo que desaparece en esos modelos es la combinación que daba exactamente una, la de esa opción con any o con una herramienta forzada. La demo la usa en el primer turno: si llega extraer ticket, llega sola y es la primera.

La tercera vía no le pregunta al modelo. Si el primer paso es una consulta fija, como leer el formulario del ticket, tu programa la hace antes de entrar en el bucle y mete los datos en el primer mensaje. Extraer ticket ni siquiera se ofrece como herramienta. El orden no depende de lo que decida el modelo, porque no se lo has dejado decidir.

¿Y en el Agent SDK? El Agent SDK de Python no tiene una opción tool choice: la hemos buscado en la versión instalada y no está. Allí el orden se impone de dos maneras. Haciendo el primer paso en tu código antes de llamar a query, como en la tercera vía. O con la puerta previa del vídeo cuatro.

Es el mismo mecanismo de entonces. Un hook post tool use anota que extraer ticket ya se hizo. Y un hook pre tool use sobre buscar pedido y seguir envío deniega la llamada mientras no esté anotado, con un motivo que el modelo lee: primero, extrae el ticket. El hook no fuerza qué llama el modelo, pero no deja pasar nada fuera de orden.

Con qué te quedas. El modelo mental de la guía: forzar el primer paso, any para que no se escape con texto, y auto para el resto. Y para construir hoy, con los modelos más recientes: auto con la instrucción y una comprobación tuya, el paso hecho en código, o un hook en el Agent SDK. Es la misma idea con la garantía en otro sitio.

**7 · Repaso y práctica**

Cuatro ideas para llevarte. Sin la lista tools, un subagente hereda todo, y eso no es un reparto. Cada agente, las herramientas de su papel, acotadas y con errores útiles. Una herramienta de otro papel solo para lo muy frecuente, recortada al mínimo, y lo demás por el coordinador. Y tools limita, allowed tools aprueba, y el orden de los pasos hoy lo garantizas tú.

Tres preguntas para comprobar que lo tienes. Una: has listado una herramienta eme ce pe en la lista tools de un subagente, y todas sus llamadas se deniegan; ¿qué te falta? Dos: el sintetizador necesita a veces la fecha de entrega de un pedido; ¿le das seguir envío o lo mandas por el coordinador, y por qué? Tres: tu agente tiene que leer el formulario antes que nada y el modelo no admite forzar; ¿qué dos caminos tienes?

La práctica. Ejecuta en local el fichero del reparto. Añade al sintetizador buscar pedido y mira cómo cambia la cuadrícula. Después añádela también a la lista de las que no, y mira qué marcas desaparecen: también la de logística, porque esa lista la comparten todos. Y escribe tu propia versión acotada de leer fichero para las reseñas, con un error que diga qué hacer.

En el siguiente vídeo pasamos a Claude Code: cómo se conectan servidores eme ce pe y cómo elegir entre sus herramientas integradas.

</details>

