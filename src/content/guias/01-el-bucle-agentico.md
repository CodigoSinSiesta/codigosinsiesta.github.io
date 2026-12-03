---
title: "Vídeo 01 · El bucle agéntico"
description: "Cómo una llamada a la API se convierte en un agente: el bucle que ejecuta las herramientas que pide el modelo, cuándo tiene que parar según stop_reason y el mismo bucle ya hecho en el Agent SDK."
ruta: "claude-certified-architect"
orden: 1
duracion: "12 min"
video: "01-el-bucle-agentico.mp4"
subtitulos: "/subtitulos/claude-certified-architect/01-el-bucle-agentico.es.vtt"
---

Cómo una llamada a la API se convierte en un agente: el bucle que ejecuta las herramientas que pide el modelo, cuándo tiene que parar según stop_reason y el mismo bucle ya hecho en el Agent SDK.

<p class="guia__nota">Dura 12 min. Los títulos de cada capítulo saltan a ese punto del vídeo.</p>

> **Sobre la demo:** `bucle.py` y `con_sdk.py` no se han ejecutado contra Claude. El recorrido de tres vueltas del capítulo 2 es el que se espera, no una salida observada; el importe del envío (6,11 €) sí sale de las funciones de la tienda.

## Resumen por capítulos

### 1 · De una llamada a un agente

<p><button type="button" class="ir-a" data-t="18">▶ Ir a 0:18</button></p>

- **Una llamada a la API** es una pregunta y una respuesta: mandas un texto y el modelo te devuelve otro. No ha leído ningún fichero, no ha consultado ninguna base de datos y no ha hecho nada en el mundo.
- **Un agente** decide qué necesita mirar, lo mira, decide el siguiente paso y sigue hasta terminar. El modelo es el mismo: la diferencia es un bucle que escribes tú alrededor de la llamada.
- **Para quien diseña el sistema,** las preguntas cambian: qué puede hacer el agente, quién ejecuta cada cosa, cuándo se detiene y qué pasa cuando algo falla. Todas esas decisiones viven en el bucle.
- **La pieza más pequeña del curso.** Los subagentes (agentes a los que otro agente encarga una parte del trabajo), los hooks (código tuyo que se ejecuta en momentos fijos del bucle), el Agent SDK (la biblioteca que trae el bucle hecho) y el propio Claude Code son este bucle con más cosas encima.
- **Hoy:** el bucle a mano, vuelta a vuelta; cuándo parar, y tres formas equivocadas de decidirlo; los siete motivos de parada; y el mismo bucle ya hecho en el Agent SDK.

### 2 · El bucle, vuelta a vuelta

<p><button type="button" class="ir-a" data-t="101">▶ Ir a 1:41</button></p>

- **El modelo nunca ejecuta nada: solo escribe.** Cuando necesita una herramienta, la pide; quien la ejecuta es tu programa.
- **La lista de herramientas** va en cada llamada (`tools`). Cada una lleva un nombre, una descripción y un esquema (`input_schema`) con los datos que necesita. El ejemplo es el soporte de una tienda con dos: `buscar_pedido`, que devuelve los datos de un pedido, y `calcular_envio`, que dice cuánto cuesta mandarlo.
- **`tool_use`:** a la pregunta «¿Cuánto me cuesta el envío del pedido 1042?», el modelo no puede contestar. Su respuesta no es un texto para el cliente: es un bloque de tipo `tool_use` con el nombre de la herramienta que quiere y los datos de entrada.
- **`stop_reason`:** cada respuesta de la API trae este campo, el motivo por el que el modelo ha dejado de escribir. Aquí vale `tool_use`: «he parado porque necesito que ejecutes algo y me cuentes el resultado». Es el campo que gobierna todo el bucle.
- **Tu programa hace tres cosas:** guarda la respuesta del modelo en la conversación, entera y sin tocarla; ejecuta la herramienta; y añade un mensaje nuevo con el resultado, en un bloque `tool_result` que lleva el identificador (`tool_use_id`) de la petición a la que responde.
- **La API no guarda nada** entre una llamada y la siguiente: en cada vuelta mandas la conversación completa. Lo que no va en la petición, para el modelo no existe.
- **Cómo queda la conversación** tras la primera herramienta. No hay un tipo de mensaje aparte para las herramientas: el resultado viaja en un mensaje del usuario.

| Rol | Contenido |
|---|---|
| `user` | La pregunta del cliente |
| `assistant` | La petición de herramienta (`tool_use`) |
| `user` | El resultado de la herramienta (`tool_result`) |

- **Las tres vueltas que se esperan:**
  1. El modelo pide `buscar_pedido` (`stop_reason: tool_use`).
  2. Ya ve el pedido: va a Jaén, pesa 2,4 kg y no llega al mínimo de envío gratis. Pide `calcular_envio` (`tool_use` otra vez) y le devuelves 6,11 €.
  3. Con todo lo que necesitaba, escribe la respuesta para el cliente: `stop_reason: end_turn`, «he terminado». Ahí sale tu programa del bucle.
- **Eso es un agente.** Nadie le dijo «primero el pedido, después el envío»: lo decide él en cada vuelta, con lo que hay en la conversación. Una secuencia de pasos que has programado tú es otra cosa.
- **Dos reglas sobre los resultados**, las que más errores dan:
  - Un `tool_result` por cada `tool_use`, también cuando la herramienta falla. El error no se calla: se devuelve marcado con `is_error`, y el modelo puede reintentar o explicárselo al cliente.
  - Si en una misma respuesta el modelo pide varias herramientas, todos los resultados vuelven juntos, en un solo mensaje.
- **El orden dentro de ese mensaje:** primero los `tool_result`; tu texto, si quieres añadir uno, detrás de todos ellos. Con el texto delante, la API rechaza la petición.

### 3 · Tres formas equivocadas de parar

<p><button type="button" class="ir-a" data-t="309">▶ Ir a 5:09</button></p>

Saber cuándo parar parece lo fácil, y es donde más se falla. Las tres formas equivocadas funcionan en la primera prueba.

| Forma equivocada | Por qué falla |
|---|---|
| Leer el texto: salir cuando aparece «he terminado» o «tarea completada» | Interpretas una frase. El modelo puede decirlo de veinte maneras, o a mitad del trabajo. Ya tienes un campo que lo dice sin ambigüedad |
| Dar el trabajo por terminado en cuanto la respuesta trae texto | Una respuesta puede traer texto y además una petición de herramienta («voy a consultar el pedido»). Si sales ahí, cortas al agente justo antes de que haga nada |
| Usar un tope de vueltas como forma de parar | Si la tarea necesitaba seis vueltas y pusiste cinco, la dejas a medias sin enterarte. Si necesitaba dos, no has arreglado nada |

- **El matiz del tope:** como red de seguridad sí tiene sentido, para que un fallo no deje al agente girando sin fin. El bucle para porque el modelo dice que ha terminado; el tope solo está por si algo va mal.
- **Lo que tienen en común:** sustituyen una señal que la API ya te da por una suposición tuya. Y una suposición funciona hasta el día en que el modelo se expresa de otra manera.

### 4 · Los siete motivos de parada

<p><button type="button" class="ir-a" data-t="406">▶ Ir a 6:46</button></p>

Con `tool_use` y `end_turn` se escribe un bucle que funciona casi siempre. Pero a noviembre de 2026 la documentación lista siete valores de `stop_reason`, y los otros cinco son los que aparecen en producción.

| `stop_reason` | Qué ha pasado | Qué hace tu bucle |
|---|---|---|
| `tool_use` | Necesita que ejecutes algo | Ejecuta las herramientas y sigue |
| `end_turn` | Ha terminado | Sale |
| `max_tokens` | La respuesta llegó al límite de salida que pusiste en la petición: no ha terminado, se ha quedado sin espacio | No ejecutes una petición de herramienta que venga dentro: puede estar cortada. Sube el límite o pide que continúe |
| `stop_sequence` | Ha escrito una de las secuencias de parada que definiste | Solo ocurre si las usas |
| `pause_turn` | Con herramientas que ejecuta el propio servidor, como la búsqueda web, su bucle llegó a su límite de vueltas y te devuelve el control | No es un error: reenvía la conversación con esa respuesta y continúa donde estaba |
| `refusal` | El modelo ha declinado responder. Llega como una respuesta normal, no como un error | Si no miras el campo, tratarás una negativa como una respuesta válida. Lee el detalle que la acompaña y reintenta con otro modelo, o avisa a quien preguntó |
| `model_context_window_exceeded` | La respuesta ha llenado la ventana de contexto del modelo | Trátala como truncada |

- **Mejor agrupados que de memoria:** dos son el camino normal (`tool_use`, `end_turn`); dos dicen que la respuesta está incompleta (`max_tokens`, `model_context_window_exceeded`); uno pide que continúes sin más (`pause_turn`); y dos dependen de ti o de las reglas de seguridad (`stop_sequence`, `refusal`).
- **La regla práctica:** tu bucle sigue con `tool_use`, sale con `end_turn` y para todo lo demás necesita una rama propia. Lo que no puede hacer es seguir adelante a ciegas, como si cualquier respuesta fuera una respuesta terminada.

### 5 · El mismo bucle, ya hecho

<p><button type="button" class="ir-a" data-t="526">▶ Ir a 8:46</button></p>

- **El Agent SDK** trae este bucle hecho: las mismas herramientas, el mismo bucle y la misma gestión del contexto que mueven Claude Code. Con un matiz, según su documentación a noviembre de 2026: por defecto usa un prompt de sistema mínimo, no el de Claude Code. Si lo quieres, se lo pides.
- **`query()`:** le pasas lo que quieres pedir y unas opciones. El SDK manda la petición, ejecuta las herramientas, devuelve los resultados y repite hasta que el modelo responde sin pedir ninguna. Recibes los mensajes según van pasando y, al final, un mensaje de resultado (`ResultMessage`).
- **Herramientas propias:** las de la tienda se definen como funciones normales (con el decorador `@tool`) y se le pasan al SDK como un servidor MCP (Model Context Protocol, el protocolo para conectar herramientas y datos a un agente). Además trae las suyas, las de Claude Code: leer y editar ficheros, buscar y ejecutar comandos.
- **Permisos, la diferencia importante.** En el SDK dices qué herramientas se aprueban solas (`allowed_tools`). Una que no está en esa lista no se ejecuta por su cuenta: pasa por el modo de permisos que hayas elegido. Con el bucle a mano, esa decisión es código tuyo.
- **`max_turns`, el tope de vueltas.** Por defecto no hay límite: el bucle sigue hasta que el modelo termina. Si lo pones y se alcanza, el resultado no trae respuesta, sino un subtipo de error que dice que se quedó sin vueltas. Por eso el resultado se mira siempre (`subtype`) antes de leerlo.
- **`max_budget_usd`, el tope de gasto.** La documentación del SDK recomienda ponerlo en los agentes de producción. Es la misma idea de antes: una red de seguridad, no la forma de terminar.

| | A mano | Con el Agent SDK |
|---|---|---|
| Cuándo | Necesitas controlar cada paso, o no quieres depender de nada más | Quieres un agente que trabaje con ficheros y comandos sin reconstruir todo eso |
| Permisos | Los decide tu código | `allowed_tools` y el modo de permisos |
| Tope de vueltas | El tuyo (`RED_DE_SEGURIDAD`) | `max_turns`, sin límite por defecto |

- En los dos casos, por debajo hay lo mismo.

### 6 · Repaso y práctica

<p><button type="button" class="ir-a" data-t="651">▶ Ir a 10:51</button></p>

- **Cuatro ideas para llevarte:**
  - Un agente es un bucle alrededor de una llamada.
  - El modelo pide las herramientas; tu programa las ejecuta.
  - El bucle lo gobierna `stop_reason`, no el texto de la respuesta.
  - Un tope de vueltas es una red de seguridad, no un criterio para terminar.
- **Tres preguntas para comprobar que lo tienes:**
  1. La respuesta trae una frase y un bloque `tool_use`: ¿sigue el bucle o sale?
  2. Una herramienta lanza una excepción: ¿qué le devuelves al modelo?
  3. Llega un `stop_reason: max_tokens` con una petición de herramienta dentro: ¿la ejecutas?
- **Práctica:** escribe el bucle a mano con dos herramientas tuyas. Haz una pregunta que necesite las dos y provoca un fallo en una de ellas para ver qué hace el modelo con el error.
- **Próximo vídeo:** varios de estos bucles trabajando juntos: un coordinador que reparte el trabajo y unos subagentes que lo hacen.

## Código y comandos

El código de las ventanas de terminal del vídeo, sin los recortes del plano. Solo faltan los `import` y el identificador del modelo.

### bucle.py · las dos herramientas de la tienda

```python
HERRAMIENTAS = [
    {
        "name": "buscar_pedido",
        "description": (
            "Devuelve los datos de un pedido de la tienda a partir de su número: estado, destino, peso y subtotal. "
            "Úsala cuando la pregunta nombre un pedido concreto. No calcula el envío."
        ),
        "input_schema": {
            "type": "object",
            "properties": {"numero": {"type": "string", "description": "Número de pedido, por ejemplo 1042"}},
            "required": ["numero"],
        },
    },
    {
        "name": "calcular_envio",
        "description": (
            "Calcula el coste de envío de un pedido. Necesita el destino, el peso en kilos y el subtotal, "
            "que salen de buscar_pedido. Devuelve el importe y si el envío es gratis."
        ),
        "input_schema": {
            "type": "object",
            "properties": {
                "destino": {"type": "string"},
                "peso_kg": {"type": "number"},
                "subtotal": {"type": "number"},
            },
            "required": ["destino", "peso_kg", "subtotal"],
        },
    },
]
```

La lista que viaja en cada llamada: nombre, descripción y `input_schema` de cada herramienta. Las funciones de verdad (`buscar_pedido` y `calcular_envio`) están en `tienda.py` y no llaman a nada externo.

### bucle.py · ejecutar(): un tool_result por cada tool_use

```python
FUNCIONES = {"buscar_pedido": buscar_pedido, "calcular_envio": calcular_envio}


def ejecutar(bloque) -> dict:
    """Ejecuta una herramienta y devuelve su tool_result. Un fallo también se devuelve, con is_error."""
    try:
        resultado = FUNCIONES[bloque.name](**bloque.input)
        return {"type": "tool_result", "tool_use_id": bloque.id,
                "content": json.dumps(resultado, ensure_ascii=False)}
    except Exception as error:
        return {"type": "tool_result", "tool_use_id": bloque.id,
                "content": f"Error: {error!r}", "is_error": True}
```

- `"tool_use_id": bloque.id`: el identificador de la petición a la que responde.
- `"is_error": True`: el fallo vuelve marcado, y el modelo puede reintentar o explicárselo al cliente.

### bucle.py · el bucle entero

```python
MODELO = "…"  # el identificador del modelo que uses
RED_DE_SEGURIDAD = 10  # no es la forma de parar: solo evita un bucle sin fin si algo va mal


def agente(pregunta: str) -> str:
    cliente = anthropic.Anthropic()
    mensajes = [{"role": "user", "content": pregunta}]

    for vuelta in range(1, RED_DE_SEGURIDAD + 1):
        respuesta = cliente.messages.create(
            model=MODELO, max_tokens=16000, tools=HERRAMIENTAS, messages=mensajes
        )
        print(f"vuelta {vuelta}: stop_reason = {respuesta.stop_reason}")

        if respuesta.stop_reason == "end_turn":
            return "".join(b.text for b in respuesta.content if b.type == "text")

        if respuesta.stop_reason == "tool_use":
            # La respuesta entera vuelve a la conversación, sin tocar, y después un tool_result por cada tool_use.
            mensajes.append({"role": "assistant", "content": respuesta.content})
            resultados = [ejecutar(b) for b in respuesta.content if b.type == "tool_use"]
            mensajes.append({"role": "user", "content": resultados})
            continue

        # max_tokens, refusal, model_context_window_exceeded, stop_sequence, pause_turn: aquí no se sigue a ciegas.
        raise RuntimeError(f"El modelo paró por {respuesta.stop_reason}: hay que tratarlo aparte")

    raise RuntimeError("Demasiadas vueltas: revisa las herramientas o la pregunta")
```

- Llamar, mirar `stop_reason`, ejecutar las herramientas, devolver los resultados y volver a llamar.
- `end_turn` sale; `tool_use` sigue; cualquier otro motivo va a su propia rama en lugar de tratarse como una respuesta terminada.
- `RED_DE_SEGURIDAD`: el tope solo salta si algo va mal.

### con_sdk.py · el mismo caso con el Agent SDK

```python
@tool("buscar_pedido", "Devuelve estado, destino, peso y subtotal de un pedido a partir de su número", {"numero": str})
async def buscar_pedido(args: dict[str, Any]) -> dict[str, Any]:
    try:
        return {"content": [{"type": "text", "text": json.dumps(tienda.buscar_pedido(args["numero"]), ensure_ascii=False)}]}
    except KeyError:
        return {"content": [{"type": "text", "text": f"No existe el pedido {args['numero']}"}], "is_error": True}


@tool(
    "calcular_envio",
    "Calcula el coste de envío con el destino, el peso en kilos y el subtotal de un pedido",
    {"destino": str, "peso_kg": float, "subtotal": float},
)
async def calcular_envio(args: dict[str, Any]) -> dict[str, Any]:
    return {"content": [{"type": "text", "text": json.dumps(tienda.calcular_envio(**args), ensure_ascii=False)}]}


servidor = create_sdk_mcp_server(name="tienda", version="1.0.0", tools=[buscar_pedido, calcular_envio])


async def main():
    opciones = ClaudeAgentOptions(
        mcp_servers={"tienda": servidor},
        allowed_tools=["mcp__tienda__buscar_pedido", "mcp__tienda__calcular_envio"],
        max_turns=6,  # red de seguridad; por defecto no hay límite
    )
    try:
        async for mensaje in query(prompt="¿Cuánto me cuesta el envío del pedido 1042?", options=opciones):
            if isinstance(mensaje, ResultMessage):
                print(mensaje.result if mensaje.subtype == "success" else f"Paró por: {mensaje.subtype}")
    except Exception as error:
        # query() lanza una excepción después de entregar un resultado de error.
        print(f"La sesión terminó con un error: {error}")


asyncio.run(main())
```

- `@tool` y `create_sdk_mcp_server`: las herramientas de la tienda, como funciones normales, servidas al SDK.
- `allowed_tools`: las que se aprueban solas. Su nombre completo empieza por `mcp__` y el nombre del servidor.
- `mensaje.subtype == "success"`: si se alcanza `max_turns`, el resultado no trae respuesta, sino un subtipo de error.

## Fuentes

Documentación leída el 24 de noviembre de 2026:

- [Motivos de parada](https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons): los siete valores de `stop_reason` y qué hacer con cada uno.
- [Gestionar las llamadas a herramientas](https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls): `tool_use`, `tool_result`, `is_error` y el orden de los bloques.
- [El bucle del Agent SDK](https://code.claude.com/docs/en/agent-sdk/agent-loop): `query()`, `max_turns`, `max_budget_usd` y el mensaje de resultado.
- [Herramientas propias en el Agent SDK](https://code.claude.com/docs/en/agent-sdk/custom-tools): herramientas propias en el Agent SDK.

## Transcripción

<details>
<summary>Ver la transcripción de la locución</summary>

Texto de la locución tal como se dice en el vídeo (los nombres de fichero y de campo se leen en voz alta: «punto md» es <code>.md</code>).

**1 · De una llamada a un agente**

Una llamada a la API de Claude es una pregunta y una respuesta. Tú mandas un texto, el modelo te devuelve otro, y ahí se acaba. No ha leído ningún fichero, no ha consultado ninguna base de datos y no ha hecho nada en el mundo.

Un agente es otra cosa. Le pides algo, y él decide qué necesita mirar, lo mira, decide el siguiente paso y sigue hasta terminar. La diferencia no está en el modelo, que es el mismo. Está en un bucle que escribes tú alrededor de la llamada.

Para quien diseña el sistema, esto cambia las preguntas. Ya no decides solo qué le dices al modelo. Decides qué puede hacer, quién ejecuta cada cosa, cuándo se detiene y qué pasa cuando algo falla. Todas esas decisiones viven en el bucle.

Ese bucle es la pieza más pequeña de todo lo que vamos a ver en este curso. Los subagentes, los hooks, el Agent SDK y el propio Claude Code son este bucle con más cosas encima. Si lo entiendes bien, lo demás se ordena solo.

Hoy vamos a hacer cuatro cosas. Escribir el bucle a mano, vuelta a vuelta. Ver cuándo tiene que parar, y tres formas equivocadas de decidirlo. Repasar todos los motivos por los que el modelo puede detenerse, que son más de los que parece. Y terminar con el mismo bucle ya hecho, en el Agent SDK.

**2 · El bucle, vuelta a vuelta**

Empezamos por una idea que conviene tener clara desde el principio: el modelo nunca ejecuta nada. Solo escribe. Cuando necesita una herramienta, lo que hace es pedirla, y quien la ejecuta es tu programa.

Para que pueda pedirla, en cada llamada le mandas la lista de herramientas que tiene. Cada una lleva un nombre, una descripción y un esquema con los datos que necesita. Nuestro ejemplo es el soporte de una tienda, con dos herramientas: buscar pedido, que devuelve los datos de un pedido, y calcular envío, que dice cuánto cuesta mandarlo.

Le preguntamos: ¿cuánto me cuesta el envío del pedido mil cuarenta y dos? El modelo no puede saberlo. Así que su respuesta no es un texto para el cliente. Es un bloque de tipo tool use, con el nombre de la herramienta que quiere, buscar pedido, y los datos de entrada, el número de pedido.

Y aquí está el campo que gobierna todo el bucle. Cada respuesta de la API trae un stop reason, el motivo por el que el modelo ha dejado de escribir. En este caso vale tool use. Significa: he parado porque necesito que ejecutes algo y me cuentes el resultado.

Tu programa hace entonces tres cosas. Primero, guarda la respuesta del modelo en la conversación, entera y sin tocarla. Segundo, ejecuta la herramienta. Y tercero, añade un mensaje nuevo con el resultado, en un bloque de tipo tool result que lleva el identificador de la petición a la que responde.

Con eso vuelves a llamar a la API. Fíjate en que mandas otra vez la conversación completa, porque la API no guarda nada entre una llamada y la siguiente. Lo que no va en la petición, para el modelo no existe.

Merece la pena mirar cómo queda la conversación en ese momento. Tiene tres mensajes. El primero es la pregunta del cliente. El segundo es la respuesta del modelo, con su petición de herramienta. Y el tercero es tuyo, con el resultado. Para la API, el resultado de una herramienta viaja en un mensaje del usuario. No hay un tipo de mensaje aparte para las herramientas.

Segunda vuelta. El modelo ya ve el pedido: va a Jaén, pesa dos kilos cuatrocientos y no llega al mínimo de envío gratis. Ahora pide la otra herramienta, calcular envío, con esos datos. Otra vez stop reason tool use, otra vez ejecutas y devuelves el resultado: seis euros con once.

Tercera vuelta. El modelo ya tiene todo lo que necesitaba, así que escribe la respuesta para el cliente. Y esta vez el stop reason vale end turn: he terminado. Ahí sale tu programa del bucle.

Eso es todo el bucle. Llamar, mirar el stop reason, y si pide herramientas, ejecutarlas, devolver los resultados y volver a llamar. Nadie le ha dicho al modelo que primero buscara el pedido y después calculara el envío. Lo ha decidido él en cada vuelta, con lo que había en la conversación. Eso es lo que lo distingue de una secuencia de pasos que has programado tú.

Dos reglas sobre los resultados, porque son las que más errores dan. La primera: un tool result por cada tool use, también cuando la herramienta ha fallado. Si falla, no te lo calles. Devuelve el error marcado con is error, y el modelo podrá reintentar o explicárselo al cliente. La segunda: si en una misma respuesta el modelo pide varias herramientas, todos los resultados vuelven juntos, en un solo mensaje.

Y un detalle de formato que da errores difíciles de leer. En ese mensaje, los resultados van primero. Si quieres añadir un texto tuyo, va detrás de todos ellos. Con el texto delante, la API rechaza la petición.

**3 · Tres formas equivocadas de parar**

Saber cuándo parar parece lo fácil, y es donde más se falla. Hay tres formas equivocadas de decidirlo, y las tres funcionan en la primera prueba.

La primera es leer el texto. Buscar en la respuesta algo como «he terminado» o «tarea completada» y salir cuando aparece. El problema es que estás interpretando una frase, y el modelo puede decir lo mismo de veinte maneras, o decirlo a mitad del trabajo. Ya tienes un campo que te lo dice sin ambigüedad. Úsalo.

La segunda es dar por terminado el trabajo en cuanto la respuesta trae texto. Pero una respuesta puede traer texto y además una petición de herramienta. El modelo suele escribir una frase antes de pedirla, algo como «voy a consultar el pedido». Si sales ahí, cortas al agente justo antes de que haga nada.

La tercera es usar un tope de vueltas como forma de parar. Decides que el agente da cinco vueltas y se acabó. Si la tarea necesitaba seis, la dejas a medias sin enterarte. Y si necesitaba dos, no has arreglado nada.

Ojo, que esto tiene un matiz. Un tope de vueltas como red de seguridad sí tiene sentido, para que un fallo no deje al agente girando sin fin. Lo que no puede ser es el mecanismo principal. El bucle para porque el modelo dice que ha terminado. El tope solo está por si algo va mal.

Las tres formas tienen algo en común. Sustituyen una señal que la API ya te da por una suposición tuya. Y una suposición funciona hasta el día en que el modelo se expresa de otra manera.

**4 · Los siete motivos de parada**

Hasta aquí hemos visto dos valores del stop reason: tool use y end turn. Con esos dos se escribe un bucle que funciona casi siempre. Pero a día de hoy la documentación lista siete, y los otros cinco son los que aparecen en producción.

Max tokens. La respuesta ha llegado al límite de salida que tú pusiste en la petición. No ha terminado: se ha quedado sin espacio. Si en ese momento estaba pidiendo una herramienta, la petición puede estar cortada a la mitad, así que no la ejecutes. Sube el límite o pide que continúe.

Stop sequence. El modelo ha escrito una de las secuencias de parada que tú definiste. Solo ocurre si las usas.

Pause turn. Este aparece con las herramientas que ejecuta el propio servidor, como la búsqueda web. El servidor tiene su propio bucle, con un límite de vueltas, y cuando lo alcanza te devuelve el control. No es un error. Vuelves a enviar la conversación con esa respuesta y continúa donde estaba.

Refusal. El modelo ha declinado responder. Llega como una respuesta normal, no como un error, así que si no miras el campo vas a tratar una negativa como si fuera una respuesta válida. Lo habitual es leer el detalle que la acompaña y reintentar con otro modelo, o avisar a quien preguntó.

Y model context window exceeded. La respuesta ha llenado la ventana de contexto del modelo. Hay que tratarla como truncada.

No hace falta aprenderse los siete como una lista. Sirve más agruparlos. Dos son el camino normal: seguir y terminar. Dos dicen que la respuesta está incompleta: el límite de salida y la ventana de contexto. Uno pide que continúes sin hacer nada más, que es la pausa. Y dos dependen de ti o de las reglas de seguridad: la secuencia de parada y la negativa.

La consecuencia práctica es sencilla. Tu bucle sigue con tool use, sale con end turn, y para todo lo demás necesita una rama propia. Lo que no puede hacer es seguir adelante a ciegas, como si cualquier respuesta fuera una respuesta terminada.

**5 · El mismo bucle, ya hecho**

Todo esto lo puedes escribir tú, y merece la pena hacerlo una vez. Pero no hace falta escribirlo siempre. El Agent SDK de Claude trae este mismo bucle ya hecho: las mismas herramientas, el mismo bucle y la misma gestión del contexto que mueven Claude Code. Con un matiz: por defecto no usa el prompt de sistema de Claude Code, sino uno mínimo. Si lo quieres, se lo pides.

Con el SDK llamas a una función, query, con lo que quieres pedir y unas opciones. Él manda la petición, ejecuta las herramientas, devuelve los resultados y repite hasta que el modelo responde sin pedir ninguna. Tú recibes los mensajes según van pasando, y al final un mensaje de resultado.

Nuestras dos herramientas de la tienda se definen como funciones normales y se le pasan al SDK. Además trae las suyas, las mismas de Claude Code: leer y editar ficheros, buscar y ejecutar comandos.

Y hay una diferencia importante con el bucle a mano: los permisos. En el SDK tú dices qué herramientas se aprueban solas y cuáles no. Una herramienta que no está en esa lista no se ejecuta por su cuenta: pasa por el modo de permisos que hayas elegido. Con el bucle a mano, esa decisión es código tuyo.

Hay dos opciones que conectan con lo que acabamos de ver. La primera es max turns, el tope de vueltas. Por defecto no hay límite: el bucle sigue hasta que el modelo termina. Si lo pones y se alcanza, el resultado no trae respuesta. Trae un subtipo de error que te dice que se quedó sin vueltas. Por eso el resultado hay que mirarlo siempre antes de leerlo.

La segunda es max budget, un tope de gasto. La documentación del SDK recomienda poner un presupuesto en los agentes de producción. Es la misma idea de antes: una red de seguridad, no la forma de terminar.

Entonces, ¿cuándo escribes el bucle a mano y cuándo usas el SDK? A mano, cuando necesitas controlar cada paso o no quieres depender de nada más. Con el SDK, cuando quieres un agente que trabaje con ficheros y comandos sin reconstruir todo eso. En los dos casos por debajo hay lo mismo, y ahora ya sabes qué es.

**6 · Repaso y práctica**

Cuatro ideas para llevarte. Un agente es un bucle alrededor de una llamada. El modelo pide las herramientas y tu programa las ejecuta. El bucle lo gobierna el stop reason, no el texto de la respuesta. Y un tope de vueltas es una red de seguridad, no un criterio para terminar.

Tres preguntas para comprobar que lo tienes. Una: la respuesta trae una frase y un bloque tool use; ¿sigue el bucle o sale? Dos: una herramienta lanza una excepción; ¿qué le devuelves al modelo? Tres: llega un stop reason max tokens con una petición de herramienta dentro; ¿la ejecutas?

La práctica. Escribe el bucle a mano con dos herramientas tuyas, las que quieras. Haz una pregunta que necesite las dos. Y provoca un fallo en una de ellas para ver qué hace el modelo con el error.

En el siguiente vídeo ponemos varios de estos bucles a trabajar juntos: un coordinador que reparte el trabajo y unos subagentes que lo hacen.

</details>

