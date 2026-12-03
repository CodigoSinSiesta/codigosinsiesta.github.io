---
title: "Vídeo 08 · Errores que el agente puede usar"
description: "Cómo devolver los fallos de una herramienta para que el agente sepa qué hacer: la marca de error en cada capa, cuatro tipos de fallo con sus metadatos, reglas de negocio con una frase para el cliente, la diferencia entre vacío y fallo, y reintentos que se quedan abajo."
ruta: "claude-certified-architect"
orden: 8
duracion: "20 min"
video: "08-errores-que-el-agente-puede-usar.mp4"
subtitulos: "/subtitulos/claude-certified-architect/08-errores-que-el-agente-puede-usar.es.vtt"
---

Cómo devolver los fallos de una herramienta para que el agente sepa qué hacer: la marca de error en cada capa, cuatro tipos de fallo con sus metadatos, reglas de negocio con una frase para el cliente, la diferencia entre vacío y fallo, y reintentos que se quedan abajo.

<p class="guia__nota">Dura 20 min. Los títulos de cada capítulo saltan a ese punto del vídeo.</p>

> **Sobre la demo:** `casos.py`, `capas.py` y `tickets.py` llaman a las herramientas en local, a través de un cliente MCP en el mismo programa y sin modelo; **sí se han ejecutado** y de su salida salen las cifras y los textos del vídeo. El agente (`agente.py`) y la investigación con subagente (`investigacion.py`) **no se han ejecutado contra Claude**: lo que se cuenta de cómo reaccionarían es lo que se espera, no algo observado.

## Resumen por capítulos

### 1 · Un error que no dice nada

<p><button type="button" class="ir-a" data-t="19">▶ Ir a 0:19</button></p>

- **Elegir bien no basta, porque las herramientas fallan:** el servicio de envíos se cae, un cliente escribe mal su número de pedido o pide algo que la tienda no permite.
- **El montaje:** el catálogo del vídeo 07 pasa a ser un servidor MCP de la tienda, escrito en Python con el Agent SDK (la biblioteca de Anthropic para programar agentes con el mismo motor que Claude Code). MCP (Model Context Protocol) es el protocolo estándar para ofrecer herramientas a un agente; aquí cada herramienta es una función con el decorador `@tool` y todas se reúnen con `create_sdk_mcp_server` en un servidor que corre dentro de tu propio programa. Se añade una quinta herramienta, `abrir_devolucion`, porque puede chocar con una regla de la tienda.
- **Cuatro salidas ante un fallo:** repetir la llamada (el fallo era pasajero), corregir lo que mandó y volver a llamar, explicarle al cliente por qué no se puede, o parar y pasar el problema a quien corresponda. Para elegir, el agente necesita saber qué ha pasado.
- **Con un error genérico** («no se pudo completar la operación») para el servicio caído, el número con almohadilla y las zapatillas fuera de plazo, el agente ve un único mensaje para tres problemas distintos. Adivina, y suele fallar de dos maneras: reintenta lo que no tiene arreglo o le cuenta al cliente un error técnico.
- **El consejo de la documentación de la API:** en vez de un mensaje genérico como «failed», di qué ha fallado y qué debería probar Claude después.

### 2 · La marca de error

<p><button type="button" class="ir-a" data-t="148">▶ Ir a 2:28</button></p>

- **La especificación de MCP (revisión vigente) separa dos clases de fallo**, y no son intercambiables:

| | Errores de protocolo | Errores de ejecución |
|---|---|---|
| Qué son | Herramienta que no existe, petición mal formada, error del propio servidor | La herramienta se ejecutó y falló: fallo de una API, entrada no válida (una fecha mal escrita), error de lógica de negocio |
| Cómo viajan | Error de JSON-RPC (el formato de mensajes sobre el que va MCP), con su código; no es un resultado | Resultado normal con el texto del error dentro y la marca de error a verdadero |
| ¿Al modelo? | El cliente puede pasárselos, pero es menos probable que se recupere con ellos | El cliente debería pasárselos para que se corrija |

- **La marca** le dice al agente que la llamada falló y que el texto que la acompaña es la explicación de un fallo, no un dato raro. Todo el vídeo se apoya en ella.
- **Se escribe distinto en cada capa:**

| Capa | Grafía |
|---|---|
| Resultado MCP | `isError` |
| Agent SDK de TypeScript | `isError` |
| Manejador de Python con `@tool` | `is_error` |
| Bloque `tool_result` de la API de Claude | `is_error` |
| Flujo de mensajes del SDK de Python | `ToolResultBlock.is_error` |

- **La demo lo enseña sin modelo** (`capas.py`): el diccionario del manejador lleva `is_error`; lo que viaja por MCP lleva `isError` y, a noviembre de 2026, también `resultType: "complete"`. El bloque `tool_result` que recibe el modelo no lo construye tu código y no se ha observado: en el vídeo es un esquema nuestro con los campos que documenta la API (el identificador de la llamada, el contenido y la marca).
- **La trampa:** si escribes en Python la marca como en MCP (`isError`), el paquete no la reconoce; solo mira la clave con guion bajo. El resultado viaja como un éxito, con el texto del fallo dentro, y el agente lo lee como un dato. Comprobado en el paquete instalado, leyendo su código y ejecutándolo en local: sale `isError: false` y no salta ningún aviso. Por eso conviene una sola función que construya los errores, y que nadie los escriba a mano.
- **Lo que el SDK de Python hace por ti,** siempre con la marca puesta y sin cortar el bucle:
  - Si los argumentos no cumplen el esquema, no llama a tu función y devuelve un error de validación.
  - Si llega una llamada a una herramienta que el servidor no tiene, devuelve un error de resultado (en el protocolo sería un error de JSON-RPC).
  - Si tu función lanza una excepción sin capturar, la convierte en un resultado de error con el mensaje tal cual.
- **Pero el texto crudo de la excepción suele ser tan genérico como el del principio.** La documentación del SDK lo dice así: captura tú el error cuando el mensaje crudo no le basta a Claude para actuar, y compón el mensaje que va a leer.

### 3 · Cuatro tipos de fallo

<p><button type="button" class="ir-a" data-t="373">▶ Ir a 6:13</button></p>

- **La guía de la certificación reparte los errores de herramienta en cuatro tipos.** La especificación de MCP no define categorías: pone ejemplos y no nombra ni los transitorios ni los de permiso.

| Tipo | Qué es | Caso de la tienda | Reacción | ¿Reintentable? |
|---|---|---|---|---|
| Transitorio | Tiempo agotado, servicio caído | El servicio de envíos no responde | Reintentar | Sí |
| Validación | La entrada no es válida | Número de pedido con almohadilla | Corregir la entrada o preguntar | No (otra llamada, corregida) |
| Negocio | La petición va contra una regla | Zapatillas fuera de plazo | Explicárselo al cliente | No |
| Permiso | Quien pregunta no tiene acceso | Pedido de otra cuenta | Parar, sin dar ningún detalle | No |

- **Los metadatos que pide la guía** (el tipo, si se puede reintentar y una descripción que se entienda) **no tienen campos ni en MCP ni en la API de Claude**, a noviembre de 2026. Solo existe la marca de error, y los nombres de campo de la guía no están en ninguna de las dos.
- **Dónde van, entonces:** dentro del texto del resultado, como un JSON pequeño con nombres que elegimos nosotros. El `@tool` de Python solo reenvía el contenido y la marca; para datos estructurados aparte haría falta un servidor MCP propio. Es una convención y hay que escribirla dos veces: en el código que construye los errores y en el prompt de sistema, que le explica al agente qué significa cada campo. Si el agente no la conoce, solo ve un texto.
- **Nuestra convención, cuatro campos:** `tipo` (uno de los cuatro), `reintentable` (si tiene sentido repetir la misma llamada tal cual), `detalle` (para el agente: qué falló y qué probar) y `para_cliente` (una frase que el agente puede decir sin traducir nada). Los construye una sola función, `error()`, que además pone `is_error`.
- **`reintentable` sale del tipo, no de quien escribe el error.** Solo los transitorios se repiten. Uno de validación tampoco: repetir la llamada con el mismo «#1043» daría el mismo error; lo que toca es otra llamada con la entrada corregida.
- **Por qué evita reintentos inútiles:** la documentación de la API avisa de que, tras un error, Claude puede volver a llamar a la herramienta, y pide limitar cuántos reintentos permite tu bucle. El tope es la red de seguridad; `reintentable: false` es la razón para no gastarlo.
- **Probado en local, sin modelo:** con «#1043» sale un error de validación, no reintentable, con un detalle que dice qué sobra y una pregunta para el cliente por si no está claro.
- **La validación del formato va dentro de la función, a propósito.** Con un patrón en el esquema, el SDK corta la llamada antes y devuelve su propio error de validación, marcado pero sin tipo ni frase para el cliente. El esquema dice qué clase de dato es; el formato, con su explicación, lo comprueba la herramienta.
- **El de permiso:** el pedido 1050 es de otro cliente. La herramienta devuelve un error de permiso cuyo detalle le dice al agente que no dé ningún dato ni confirme que el pedido existe, y la frase para el cliente es la misma que si no existiera. Así no se filtra nada.
- **El prompt de sistema** (las instrucciones generales del agente, antes de la conversación) explica los cuatro campos y qué hacer con cada tipo: transitorio, repite una vez como mucho y, si vuelve a fallar, usa la frase para el cliente; validación, corrige o pregunta; negocio y permiso, no reintentes. Ese «una vez» es decisión nuestra: la documentación no da un número, solo pide que haya un límite.

### 4 · Cuando la regla dice que no

<p><button type="button" class="ir-a" data-t="623">▶ Ir a 10:23</button></p>

- **La regla:** 30 días para devolver un artículo desde la entrega. Una cliente quiere devolver las zapatillas del pedido 1038, entregadas el 2 de octubre.
- **Consulta frente a acción:**
  - `comprobar_devolucion` es una consulta. Si responde que no se puede, **no es un error**: es una respuesta válida con su motivo y su fecha límite, y no lleva la marca.
  - `abrir_devolucion` es una acción. Si la regla no la permite, la acción no se hace, y **eso sí es un fallo** que el agente tiene que conocer: comprueba el plazo por su cuenta y devuelve un error de negocio, no reintentable, con un detalle que dice que ha pasado el plazo.
- **La frase para el cliente la calcula la herramienta** con las fechas del pedido: «El plazo para devolver este artículo terminó el 1 de noviembre: son 30 días desde la entrega. Por eso no puedo abrir la devolución.» El agente no tiene que inventarse la política ni hacer cuentas con fechas.
- **Por qué la escribe la herramienta y no el modelo:** la regla vive en el código de la tienda. Si mañana el plazo pasa a 45 días, cambia una constante y la frase cambia con ella. Si la redacta el modelo, cada cliente puede recibir una versión distinta de la política, y alguna equivocada.
- **Lo que se espera del agente** (sin ejecutar contra Claude): que no reintente, porque `reintentable` es falso y el prompt lo dice, y que explique el motivo con esa frase. Lo que no debería pasar: varios intentos más y un error técnico para el cliente.

### 5 · Vacío no es fallo

<p><button type="button" class="ir-a" data-t="743">▶ Ir a 12:23</button></p>

- **Vacío es éxito:** una cliente pregunta por la devolución del pedido 1043. `estado_devolucion` consulta la base y no hay ninguna abierta. La consulta funcionó: la respuesta es «no hay devolución abierta», sin marca de error, y el agente puede decirlo con seguridad.
- **Fallo es error:** el mismo pedido con la base de devoluciones caída. La herramienta reintenta, no lo consigue y devuelve un error transitorio, reintentable, cuyo detalle dice: no sabes si hay una devolución abierta, así que no digas que no la hay. La frase para el cliente le pide que pruebe dentro de unos minutos.
- **Qué pasa si se confunden:** un bloque que captura cualquier excepción y devuelve `abierta: false` «para no romper nada». Con el 1043 acertaría por casualidad, pero el pedido 1041 tiene una devolución en revisión: con la base caída, el agente le diría a ese cliente que no tiene ninguna.
- **La especificación de MCP tiene una regla parecida para los recursos:** un recurso que no existe no puede devolverse con un contenido vacío, porque el vacío es ambiguo (¿existe y está vacío, o no existe?). Tiene que ser un error.
- **Regla práctica:** captura las excepciones para informar mejor, nunca para devolver un resultado vacío. Un vacío dice «miré y no hay nada»; un error dice «no pude mirar». Son dos frases distintas para el cliente.

### 6 · Reintentar dentro, subir lo que falta

<p><button type="button" class="ir-a" data-t="866">▶ Ir a 14:26</button></p>

- **Reintenta abajo, donde ocurrió.** Un fallo pasajero muchas veces se arregla en un segundo; no tiene sentido que suba al modelo, ni a un coordinador. Lo que sube es lo que no se ha podido resolver.
- **Reintento con espera exponencial (`con_reintentos`):** si el servicio falla por algo pasajero, espera y vuelve a probar, cada vez el doble: medio segundo, un segundo, hasta tres intentos. Solo repite los fallos pasajeros; uno de validación, de negocio o de permiso sale a la primera.
- **Probado en local:** con un servicio de envíos falso que falla dos veces y a la tercera responde, `buscar_pedido` devuelve los datos del 1043 sin marca de error, tras esperar 0,5 s y 1 s. El agente ni se entera. Si el servicio está caído del todo, se agotan los tres intentos y sale el error transitorio con el registro de cada intento en el detalle.
- **Con varios agentes:** la investigación de los vídeos 02 y 03. Un coordinador y un subagente (un agente al que el coordinador le encarga una parte del trabajo) que lee doce tickets de un servicio, de cuatro en cuatro: tres páginas. El servicio se corta después de la segunda.
- **El reintento vive en la herramienta del subagente:** las páginas 1 y 2 llegan (tickets T201 a T208); la tercera falla tres veces y devuelve un error transitorio que dice qué página falta y cuántas hay. El coordinador no se entera de ningún reintento. (Esto se ha ejecutado en local, sin modelo.)
- **Lo que se espera del subagente** (sin ejecutar contra Claude): su prompt le permite repetir la llamada una vez y, si sigue fallando, no insistir ni inventar nada. Termina con un informe de tres apartados:

| Apartado | Qué lleva | En el caso |
|---|---|---|
| Leído | Lo que cuentan los tickets, con identificador y fecha | Ocho tickets |
| Intentado | Qué páginas pidió y cómo fallaron | La página 3, sin éxito |
| Falta | Qué no pudo leer | La página 3 de 3 |

- **Con eso el coordinador decide:** esperar y repetir, seguir con lo que tiene y decirlo, o avisar a una persona. Lo que no debería hacer es rellenar el hueco.
- **Las dos cosas que se evitan:** que el subagente falle entero y se pierdan los ocho tickets leídos (tira trabajo), y que devuelva lo leído como si fuera todo (peor: el coordinador sacaría conclusiones de dos tercios de los tickets sin saberlo).
- **Claude Code hace algo parecido** con sus subagentes cuando los corta un error de la API: si uno en primer plano ya había escrito algo, el padre recibe esa salida parcial con una nota de que no terminó; si estaba en segundo plano, se marca como fallido y el mensaje final incluye su última salida.
- **Propagar errores entre agentes y anotar en la síntesis qué quedó sin cubrir:** vídeo 23.

### 7 · Repaso y práctica

<p><button type="button" class="ir-a" data-t="1086">▶ Ir a 18:06</button></p>

- **Cuatro ideas:** un fallo de ejecución se devuelve como resultado, con la marca de error, y la marca se escribe distinto en cada capa. El tipo, si se puede reintentar y la frase para el cliente son una convención tuya, dentro del texto. Un vacío es una respuesta y un fallo es un error: no los mezcles. Los fallos pasajeros se reintentan abajo; arriba sube lo leído, lo intentado y lo que falta.
- **Tres preguntas para comprobar que lo tienes:**
  1. Tu herramienta de Python devuelve el fallo con la marca escrita como en MCP, `isError`. ¿Qué ve el agente?
  2. Un número de pedido llega con letras. ¿Es reintentable, y qué tiene que hacer el agente?
  3. La base de devoluciones no responde. ¿Por qué tu herramienta no puede contestar que no hay ninguna devolución abierta?
- **Práctica:** coge una herramienta tuya que llame a un servicio externo. Escribe una función que construya sus errores con tipo, reintentable, detalle y frase para el cliente, y explica la convención en el prompt de sistema. Provoca los cuatro tipos de fallo y un resultado vacío, y mira qué hace el agente en cada caso. Después escribe la marca con la grafía equivocada y mira qué cambia.
- **Próximo vídeo:** las herramientas desde el reparto: qué herramientas le das a cada agente y cómo decidir cuál llama primero.

## Código y comandos

El servidor de la tienda en Python con `claude-agent-sdk`. Lo que se indica como salida real se ha ejecutado en local, sin modelo.

### Una sola función para los errores

```python
import json

# Si tiene sentido repetir la misma llamada, tal cual, según el tipo de error.
REINTENTABLE = {"transitorio": True, "validacion": False, "negocio": False, "permiso": False}


def texto(datos: dict) -> list[dict]:
    return [{"type": "text", "text": json.dumps(datos, ensure_ascii=False)}]


def exito(datos: dict) -> dict:
    """Una respuesta válida, aunque diga que no hay nada. Sin marca de error."""
    return {"content": texto(datos)}


def error(tipo: str, detalle: str, para_cliente: str | None) -> dict:
    """Un fallo, marcado como error y con lo que el agente necesita para decidir."""
    cuerpo = {
        "tipo": tipo,
        "reintentable": REINTENTABLE[tipo],
        "detalle": detalle,            # para el agente: qué falló y qué probar
        "para_cliente": para_cliente,  # una frase que el agente puede decir tal cual
    }
    return {"content": texto(cuerpo), "is_error": True}  # en Python, con guion bajo
```

- `REINTENTABLE`: el campo sale del tipo; solo los transitorios se repiten.
- `"is_error": True`: con guion bajo. Escrito `"isError"`, el paquete lo ignora y el fallo viaja como éxito.

### El mismo error en dos capas (capas.py, salida real, una línea por capa)

```text
== 1 · manejador de Python
{"content": [{"type": "text", "text": "{\"tipo\": \"negocio\", …}"}], "is_error": true}

== 2 · resultado MCP
{"content": [{"type": "text", "text": "{\"tipo\": \"negocio\", …}"}], "isError": true, "resultType": "complete"}

== trampa · resultado MCP
{"content": [{"type": "text", "text": "no se pudo"}], "isError": false, "resultType": "complete"}
```

En la trampa, el manejador escribió `"isError": True` en Python: el fallo sale como éxito.

### Una herramienta que choca con una regla de negocio

```python
@tool("abrir_devolucion", DESC_ABRIR_DEVOLUCION,
      esquema(numero_pedido=NUMERO_PEDIDO, articulo=ARTICULO))
async def abrir_devolucion(args: dict) -> dict:
    numero, articulo = args["numero_pedido"], args["articulo"]
    if fallo := acceso(numero):
        return fallo
    plazo = tienda.comprobar_devolucion(numero, articulo)
    if not plazo["se_puede"]:
        return error("negocio", f"No se abre: {plazo['motivo']}. No reintentes.",
                     para_cliente(plazo))
    return exito(tienda.abrir_devolucion(numero, articulo))


def para_cliente(plazo: dict) -> str:
    """La frase para el cliente cuando la regla no deja abrir la devolución."""
    if plazo["motivo"] == "ha pasado el plazo":
        return (f"El plazo para devolver este artículo terminó el "
                f"{fecha_larga(plazo['fecha_limite'])}: son {tienda.PLAZO_DIAS} días desde "
                "la entrega. Por eso no puedo abrir la devolución.")
    return f"No puedo abrir la devolución: {plazo['motivo']}."
```

`PLAZO_DIAS = 30` vive en el código de la tienda: si cambia, la frase cambia con él. En cambio, `comprobar_devolucion` devuelve su «no se puede» con `exito()`, porque es una consulta.

### Permiso: la misma frase que si el pedido no existiera

```python
pedido = tienda.PEDIDOS.get(numero)
if pedido is None:
    return error("validacion", f"No existe el pedido {numero}.", NO_ESTA_EN_TU_CUENTA)
if pedido["cliente"] != tienda.CLIENTE_SESION:
    return error(
        "permiso",
        "El pedido es de otra cuenta. No des ningún dato de él ni digas que existe.",
        NO_ESTA_EN_TU_CUENTA,  # la misma frase que si no existiera
    )
```

### Vacío frente a fallo

```python
async def estado_devolucion(args: dict) -> dict:
    numero = args["numero_pedido"]
    if fallo := acceso(numero):
        return fallo
    try:
        consulta = lambda: tienda.estado_devolucion(numero)
        datos, _ = await con_reintentos(lambda: BASE_DEVOLUCIONES.llamar(consulta))
    except Agotado as agotado:
        return error(
            "transitorio",
            f"No se pudo consultar la base de devoluciones ({agotado}). No sabes si hay "
            "una devolución abierta: no digas que no la hay.",
            f"Ahora mismo no puedo ver tus devoluciones. {PRUEBA_LUEGO}",
        )
    return exito(datos)  # {"abierta": false} también es éxito: la consulta funcionó
```

### Reintento con espera exponencial

```python
async def con_reintentos(llamada, intentos: int = 3, espera: float = 0.5):
    """Llama hasta `intentos` veces; entre una y otra espera, y cada vez el doble."""
    registro = []
    for n in range(1, intentos + 1):
        try:
            valor = llamada()
            registro.append(f"intento {n}: respondió")
            return valor, registro
        except ServicioNoResponde as fallo:   # solo los fallos pasajeros
            registro.append(f"intento {n}: {fallo}")
            if n < intentos:
                await dormir(espera)         # dormir = asyncio.sleep
                espera *= 2
    raise Agotado(registro)                  # lleva el registro de lo intentado
```

### El prompt de sistema explica la convención

```text
Atiendes a clientes de una tienda online. Cuando una herramienta falla, su
resultado viene marcado como error y su texto es un JSON con cuatro campos:
- tipo: transitorio, validacion, negocio o permiso.
- reintentable: si tiene sentido repetir la misma llamada tal cual.
- detalle: qué ha fallado y qué probar. Es para ti, no para el cliente.
- para_cliente: una frase que puedes decirle al cliente.
Qué hacer según el tipo:
- transitorio: repite la llamada una vez como mucho; si vuelve a fallar, usa para_cliente.
- validacion: corrige la entrada como dice el detalle, o pregúntale al cliente.
- negocio: no reintentes; explícaselo al cliente con para_cliente.
- permiso: no reintentes y no des ningún dato del pedido; usa para_cliente.
Un resultado sin marca de error es una respuesta válida, aunque diga que no hay nada.
```

### Los casos, en local (casos.py, salida real, resumida)

```text
== 1 · envíos falla dos veces y responde · buscar_pedido {'numero_pedido': '1043'}
isError: False · esperas: [0.5, 1.0]
== 3 · validación: número con almohadilla · buscar_pedido {'numero_pedido': '#1043'}
isError: True · esperas: []
{"tipo": "validacion", "reintentable": false, "detalle": "numero_pedido «#1043» no vale: son cuatro cifras, sin almohadilla ni letras. Quita lo que sobra y vuelve a llamar; si no está claro, pregunta.", "para_cliente": "¿Me confirmas el número de pedido? Son cuatro cifras, como 1043."}
== 6 · vacío: sin devolución abierta · estado_devolucion {'numero_pedido': '1043'}
isError: False · esperas: []
{"abierta": false, "paso": null, "fecha_reembolso": null}
== 7 · fallo: base de devoluciones caída · estado_devolucion {'numero_pedido': '1043'}
isError: True · esperas: [0.5, 1.0]
{"tipo": "transitorio", "reintentable": true, "detalle": "No se pudo consultar la base de devoluciones (…). No sabes si hay una devolución abierta: no digas que no la hay.", …}
```

### El prompt del subagente de soporte (sin ejecutar contra Claude)

```python
SOPORTE = AgentDefinition(
    # …
    prompt="Lees los tickets con leer_tickets, de la página 1 a la última. La herramienta "
    "ya reintenta los fallos pasajeros. Si aun así devuelve un error reintentable, "
    "repite esa llamada una vez como mucho; si vuelve a fallar, no insistas y no "
    "inventes nada. "
    "Termina siempre con un informe de tres apartados. LEÍDO: lo que cuentan los tickets "
    "que leíste, con su id y su fecha. INTENTADO: qué páginas pediste y cómo fallaron. "
    "FALTA: qué páginas no pudiste leer.",
    # …
)
```

## Fuentes

- [MCP · Tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools), apartado «Error Handling»: errores de protocolo y de ejecución, `isError` y `resultType`.
- [MCP · Resources](https://modelcontextprotocol.io/specification/2026-07-28/server/resources), apartado «Error Handling»: un contenido vacío es ambiguo.
- [Handle tool calls](https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls): campos de `tool_result`, errores con `is_error`, mensajes instructivos en vez de «failed» y limitar los reintentos del bucle.
- [Agent SDK · Custom tools](https://code.claude.com/docs/en/agent-sdk/custom-tools), apartado «Handle errors»: `"is_error": True` en Python e `isError: true` en TypeScript.
- [Agent SDK · Subagents](https://code.claude.com/docs/en/agent-sdk/subagents): `AgentDefinition`, herramientas y servidores MCP de cada subagente.
- [Claude Code · Subagents](https://code.claude.com/docs/en/sub-agents): qué recibe el padre cuando un error de la API corta a un subagente.
- Paquetes `claude-agent-sdk` 0.2.189 y `mcp` 2.3.0 para Python.
- Vídeos relacionados de la serie: 02 y 03 (la investigación de las devoluciones), 07 (el catálogo de la tienda), 09 (qué herramientas a cada agente) y 23 (errores entre agentes).

## Transcripción

<details>
<summary>Ver la transcripción de la locución</summary>

Texto de la locución tal como se dice en el vídeo (los nombres de fichero y de campo se leen en voz alta: «punto md» es <code>.md</code>).

**1 · Un error que no dice nada**

En el vídeo anterior dejamos el catálogo de la tienda bien escrito: cuatro herramientas con nombres claros y descripciones que dicen cuándo usar cada una. El modelo ya puede elegir bien. Pero elegir bien no basta, porque las herramientas fallan. El servicio de envíos se cae, un cliente escribe mal su número de pedido, o pide algo que la tienda no permite.

Hoy ese catálogo pasa a ser un servidor eme ce pe de la tienda, escrito en Python con el Agent SDK. Cada herramienta es una función con el decorador tool, y todas se reúnen en un servidor que corre dentro de tu propio programa. Y le añadimos una quinta herramienta, abrir devolución, porque es la que puede chocar con una regla de la tienda.

Cuando una herramienta falla, el agente tiene cuatro salidas. Puede repetir la llamada, porque el fallo era pasajero. Puede corregir lo que mandó y volver a llamar. Puede explicarle al cliente por qué no se puede. O puede parar y pasar el problema a quien corresponda. Para elegir bien, necesita saber qué ha pasado.

Mira lo que recibe con un error genérico. El servicio de envíos no responde: «no se pudo completar la operación». El número de pedido trae una almohadilla: «no se pudo completar la operación». Las zapatillas están fuera de plazo: lo mismo. Son problemas que piden respuestas distintas, y el agente ve un único mensaje.

Con eso, el agente adivina. Y suele fallar de dos maneras: reintenta una y otra vez lo que no tiene arreglo, como una devolución fuera de plazo, o le cuenta al cliente un error técnico que no entiende. La documentación de la API lo dice como consejo: en vez de un mensaje genérico, como failed, di qué ha fallado y qué debería probar Claude después.

Hoy vamos a ver cinco cosas. Cómo se marca un resultado como error, y cómo se escribe esa marca en cada capa. Los cuatro tipos de fallo y los metadatos que acompañan al error. Las reglas de negocio, con una frase pensada para el cliente. Por qué una consulta vacía no es un fallo. Y cómo un subagente se recupera solo y sube lo que no ha podido resolver.

**2 · La marca de error**

Empezamos por lo que define el protocolo. La especificación de eme ce pe, en su revisión vigente, separa dos maneras de informar de un fallo en una herramienta. Y no son intercambiables: una le llega al modelo para que se corrija, y la otra pocas veces le sirve.

La primera son los errores de protocolo: una herramienta que no existe, una petición mal formada o un error del propio servidor. Viajan como un error de JSON RPC, con su código, y no como un resultado. El cliente puede pasárselos al modelo, pero la especificación avisa de que es menos probable que se recupere con ellos.

La segunda son los errores de ejecución: la herramienta se ha ejecutado y ha fallado. La especificación pone tres ejemplos: un fallo de una API, una entrada que no es válida, como una fecha con mal formato, y un error de lógica de negocio. Estos van como un resultado normal, con el texto del error dentro y una marca: is error, a verdadero.

Y aquí la especificación es más firme: el cliente debería pasarle estos errores al modelo, para que pueda corregirse. Esa marca es la forma de decirle al agente que la llamada falló, y que el texto que la acompaña no es un dato raro, sino la explicación de un fallo. Todo lo demás del vídeo se apoya en ella.

La marca se escribe distinto según la capa, y conviene tenerlo claro. En eme ce pe es is error, todo junto y con la e mayúscula. En el Agent SDK de TypeScript, igual. En el manejador de Python, con el decorador tool, es is error con guion bajo. Y en la API de Claude, el bloque tool result también lleva is error con guion bajo.

La demo trae un programa que lo enseña sin llamar a ningún modelo. Coge un error de la tienda y lo imprime en las capas que podemos ver. Primero, el diccionario que devuelve el manejador, con is error y guion bajo. Después, lo que viaja por eme ce pe, ya con is error todo junto. A noviembre de dos mil veintiséis, ese resultado lleva además un campo result type que vale complete.

La tercera capa, el bloque tool result que recibe el modelo, no la construye tu código y no la hemos observado. En pantalla tienes un esquema nuestro, con los campos que documenta la API: el identificador de la llamada, el contenido y la marca. Y en tu programa, en el flujo de mensajes del SDK de Python, la marca llega en el bloque tool result block, en su campo is error.

Ahora la trampa. Si vienes de leer la especificación, es fácil escribir en Python la marca como en eme ce pe, todo junto. El paquete no la reconoce: solo mira la clave con guion bajo, y la otra se queda por el camino. El resultado viaja como un éxito, con el texto del fallo dentro, y el agente lo lee como un dato.

Lo hemos comprobado en el paquete instalado, leyendo su código y ejecutándolo en local: el manejador que escribe la marca a la manera de eme ce pe produce un resultado con is error a falso. No salta ningún aviso. Por eso conviene una sola función que construya los errores, y que nadie los escriba a mano.

El SDK de Python hace además tres cosas por ti. Si los argumentos no cumplen el esquema, no llama a tu función y devuelve un error de validación con la marca puesta. Si al servidor le llega una llamada a una herramienta que no tiene, devuelve otro, también marcado, cuando en el protocolo eso sería un error de JSON RPC. Y si tu función lanza una excepción sin capturar, la convierte en un resultado de error con el mensaje tal cual.

En los tres casos el bucle sigue. Pero mira qué recibe el modelo: el texto crudo de la excepción, que muchas veces es tan genérico como el error del principio. La documentación del SDK lo dice así: captura tú el error cuando el mensaje crudo no le basta a Claude para actuar, y compón el mensaje que va a leer. Eso es lo que hacemos ahora.

**3 · Cuatro tipos de fallo**

La guía de la certificación reparte los errores de herramienta en cuatro tipos. Transitorios: tiempo agotado o un servicio caído. De validación: la entrada no es válida. De negocio: la petición va contra una regla. Y de permiso: quien pregunta no tiene acceso. Ojo, la lista es de la guía. La especificación de eme ce pe no define categorías: pone ejemplos, y no nombra ni los transitorios ni los de permiso.

Cada tipo pide una reacción distinta, y en la tienda hay un caso para cada uno. El servicio de envíos no responde: es transitorio, se reintenta. El número de pedido llega con almohadilla: es de validación, el agente corrige la entrada. Las zapatillas están fuera de plazo: es de negocio, se le explica al cliente. Y el pedido es de otra cuenta: es de permiso, se para y no se da ningún detalle.

Para que el agente sepa en qué fila está, el error tiene que decírselo. La guía pide unos metadatos: el tipo, si se puede reintentar y una descripción que se entienda. Y aquí está el matiz más importante del vídeo. A noviembre de dos mil veintiséis, ni eme ce pe ni la API de Claude tienen campos para eso. Solo existe la marca de error. Los nombres de campo que usa la guía no están ni en la especificación ni en la API.

Entonces, ¿dónde van? Dentro del texto del resultado, como un JSON pequeño con nombres que elegimos nosotros. El decorador tool de Python solo reenvía el contenido y la marca; para datos estructurados aparte haría falta un servidor eme ce pe propio. Es una convención nuestra, y hay que escribirla dos veces: en el código que construye los errores y en el prompt de sistema del agente, que le explica qué significa cada campo. Si el agente no conoce la convención, solo ve un texto.

Nuestra convención tiene cuatro campos. Tipo, con uno de los cuatro valores. Reintentable, que dice si tiene sentido repetir la misma llamada tal cual. Detalle, para el agente: qué ha fallado y qué probar. Y para cliente: una frase que el agente puede decir sin traducir nada. Los construye una sola función, error, que además pone la marca con guion bajo.

Fíjate en que reintentable no lo decide quien escribe cada error: sale del tipo. Solo los transitorios se pueden repetir. Uno de validación tampoco es reintentable, y eso confunde al principio. Repetir la llamada con el mismo número con almohadilla daría el mismo error. Lo que el agente tiene que hacer es otra llamada, con la entrada corregida.

Y aquí se ve por qué los metadatos evitan reintentos inútiles. La documentación de la API avisa de que, tras un error, Claude puede volver a llamar a la herramienta, y pide que limites cuántos reintentos permite tu bucle. Un tope es la red de seguridad. Un reintentable a falso es la razón para no gastarlo: el agente sabe a la primera que repetir no sirve.

Con la convención escrita, la demo recorre los casos en local, sin modelo, llamando a las herramientas a través de un cliente eme ce pe dentro del mismo programa. Con el número de pedido con almohadilla, sale un error de validación: no reintentable, con un detalle que dice qué sobra y una pregunta para el cliente por si no está claro.

Una nota sobre esa validación. La hacemos dentro de la función, y no con un patrón en el esquema, a propósito. Con el patrón, el SDK corta la llamada antes y devuelve su propio error de validación, marcado, pero sin tipo ni frase para el cliente. El esquema dice qué clase de dato es. El formato, con su explicación, lo comprueba la herramienta.

El de permiso tiene su propio cuidado. El pedido mil cincuenta es de otro cliente. La herramienta devuelve un error de permiso, no reintentable, y su detalle le dice al agente que no dé ningún dato ni confirme que el pedido existe. La frase para el cliente es la misma que si el pedido no existiera. Así no se filtra nada.

Queda el prompt de sistema. Explica los cuatro campos y qué hacer con cada tipo. Transitorio: repite una vez como mucho y, si vuelve a fallar, usa la frase para el cliente. Validación: corrige o pregunta. Negocio y permiso: no reintentes. Ese una vez es una decisión nuestra: la documentación no da un número de reintentos, solo pide que haya un límite.

**4 · Cuando la regla dice que no**

Las reglas de negocio merecen un capítulo, porque es donde un agente sin información hace más daño. La regla de la tienda es sencilla: treinta días para devolver un artículo desde que se entrega. Una cliente compró unas zapatillas en el pedido mil treinta y ocho, se las entregaron el dos de octubre, y hoy quiere devolverlas.

Antes de seguir, una distinción que viene del vídeo siete. Comprobar devolución es una consulta: pregunta si algo se puede devolver. Si la respuesta es que no, eso no es un error. Es una respuesta válida, con su motivo y su fecha límite. La herramienta ha hecho bien su trabajo, y no lleva la marca de error.

Abrir devolución es otra cosa: es una acción. Si la regla no la permite, la acción no se hace, y eso sí es un fallo que el agente tiene que conocer. La herramienta comprueba el plazo por su cuenta y, con las zapatillas del mil treinta y ocho, devuelve un error de negocio: no reintentable, y con un detalle que dice que ha pasado el plazo.

Y con una frase para el cliente: el plazo para devolver este artículo terminó el uno de noviembre, son treinta días desde la entrega, y por eso no se puede abrir la devolución. La calcula la herramienta con las fechas del pedido. El agente no tiene que inventarse la política de la tienda ni hacer cuentas con fechas: la tiene escrita.

¿Por qué la escribe la herramienta y no el modelo? Porque la regla vive en el código de la tienda. Si mañana el plazo pasa a ser de cuarenta y cinco días, cambia una constante, y la frase cambia con ella. Si cada respuesta la redacta el modelo, cada cliente puede recibir una versión distinta de la política, y alguna, equivocada.

Lo que se espera del agente con este error es que no lo reintente, porque reintentable es falso y el prompt de sistema lo dice, y que le explique al cliente el motivo con esa frase. No lo hemos ejecutado contra Claude, así que es lo que se espera, no lo que hemos visto. Lo que no debería pasar es lo del principio: varios intentos más y un error técnico para el cliente.

**5 · Vacío no es fallo**

Ahora el error más silencioso: confundir un fallo con un resultado vacío. Una cliente pregunta cómo va la devolución del pedido mil cuarenta y tres. Estado devolución consulta la base de devoluciones, y ese pedido no tiene ninguna abierta. La consulta ha funcionado y la respuesta es: no hay devolución abierta.

Eso es un éxito, aunque esté vacío. No lleva la marca de error, y el agente puede decirle a la cliente, con seguridad, que ese pedido no tiene ninguna devolución abierta. Si lo que quería era abrir una, ese es otro paso, con otra herramienta.

Ahora el mismo pedido, el mismo día, con la base de devoluciones caída. La herramienta reintenta, no lo consigue, y devuelve un error transitorio, reintentable. Su detalle dice algo que importa mucho: no sabes si hay una devolución abierta, así que no digas que no la hay. Y la frase para el cliente le pide que pruebe de nuevo dentro de unos minutos.

Mira qué pasaría si se confunden. Un bloque que captura cualquier excepción y devuelve abierta a falso, para no romper nada. Con el mil cuarenta y tres, la respuesta acertaría por casualidad. Pero el pedido mil cuarenta y uno tiene una devolución en revisión. Con la base caída, el agente le diría a ese cliente que no tiene ninguna, y el cliente se pondría a buscar un paquete que la tienda ya tiene.

La especificación de eme ce pe tiene una regla parecida para los recursos. Un recurso que no existe no puede devolverse con un contenido vacío, porque un vacío es ambiguo: podría significar que existe y está vacío, o que no existe. Tiene que ser un error. La idea vale para tus herramientas: cuando algo falla, no lo disfraces de nada.

La regla práctica es corta. Captura las excepciones para informar mejor, nunca para devolver un resultado vacío. Un vacío dice: miré y no hay nada. Un error dice: no pude mirar. Son dos frases distintas para el cliente, y el agente solo puede elegir la buena si la herramienta no le engaña.

**6 · Reintentar dentro, subir lo que falta**

Queda el último punto: dónde se reintenta. Un fallo pasajero muchas veces se arregla solo en un segundo. No tiene sentido que suba hasta el modelo, ni mucho menos hasta un coordinador, si se puede resolver abajo, donde ocurrió. Lo que hay que subir es lo que no se ha podido resolver.

En la demo eso lo hace una función, con reintentos. Llama al servicio y, si falla por un fallo pasajero, espera y vuelve a probar, cada vez el doble: medio segundo, luego un segundo, hasta tres intentos. Solo repite los fallos pasajeros. Un error de validación, de negocio o de permiso sale a la primera, porque repetirlo da lo mismo.

La probamos con un servicio de envíos falso que falla dos veces y a la tercera responde. Buscar pedido devuelve los datos del mil cuarenta y tres sin marca de error, después de esperar medio segundo y un segundo. El agente ni se entera del fallo. Si el servicio está caído del todo, se agotan los tres intentos y sale el error transitorio, con el registro de cada intento en el detalle.

Ahora lo llevamos a varios agentes. Volvemos a la investigación de los vídeos dos y tres: por qué subieron las devoluciones en octubre. Un coordinador y un subagente de soporte que lee los tickets. Esta vez los lee de un servicio, de cuatro en cuatro: doce tickets, tres páginas. Y el servicio se corta después de la segunda.

El reintento vive en la herramienta del subagente, con la misma función: tres intentos, con sus esperas. Las dos primeras páginas llegan bien, con los tickets del doscientos uno al doscientos ocho. La tercera falla tres veces y devuelve un error transitorio que dice qué página falta y cuántas hay. El coordinador no ha tenido que enterarse de ningún reintento.

Lo que importa es qué se espera del subagente después, porque esta parte no la hemos ejecutado con Claude. Su prompt le dice que puede repetir la llamada una vez, y que si sigue fallando no insista ni invente nada. Y que termine con un informe de tres apartados. Leído: lo que cuentan los tickets, con su identificador y su fecha. Intentado: qué páginas pidió y cómo fallaron. Falta: qué páginas no pudo leer.

Así al coordinador le llega una sola flecha con tres cosas. Ocho tickets leídos, con sus fuentes. La página tres, intentada sin éxito. Y lo que falta: la página tres de tres. Nosotros sabemos que son los cuatro tickets del final de octubre; el subagente solo sabe cuál le falta. Con eso el coordinador puede decidir: esperar y repetir, seguir con lo que tiene y decirlo, o avisar a una persona. Lo que no debería hacer es rellenar el hueco.

Fíjate en las dos cosas que se evitan. Que el subagente falle entero y se pierdan los ocho tickets que sí leyó. Y que devuelva lo que leyó como si fuera todo, sin decir que faltan cuatro. La primera tira trabajo. La segunda es peor, porque el coordinador sacaría conclusiones de dos tercios de los tickets sin saberlo.

Claude Code hace algo parecido con sus propios subagentes cuando los corta un error de la API. Si un subagente en primer plano ya había escrito algo, el padre recibe esa salida parcial con una nota de que no terminó. Si estaba en segundo plano, se marca como fallido, y el mensaje final incluye su última salida para que no se pierda el trabajo parcial.

Cómo propagar los errores entre agentes, y cómo anotar en la síntesis qué partes quedaron sin cubrir, lo vemos en el vídeo veintitrés. Hoy basta con el lado de abajo: la herramienta que reintenta con espera, el subagente que no insiste de más y un informe que dice qué leyó, qué intentó y qué falta. Y recuerda que el recorrido con Claude es el esperado: no lo hemos ejecutado.

**7 · Repaso y práctica**

Cuatro ideas para llevarte. Un fallo de ejecución se devuelve como resultado, con la marca de error, y la marca se escribe distinto en cada capa. El tipo, si se puede reintentar y la frase para el cliente son una convención tuya, dentro del texto. Un vacío es una respuesta y un fallo es un error: no los mezcles. Y los fallos pasajeros se reintentan abajo; arriba sube lo leído, lo intentado y lo que falta.

Tres preguntas para comprobar que lo tienes. Una: tu herramienta de Python devuelve el fallo con la marca escrita como en eme ce pe, todo junto; ¿qué ve el agente? Dos: un número de pedido llega con letras; ¿es reintentable, y qué tiene que hacer el agente? Tres: la base de devoluciones no responde; ¿por qué tu herramienta no puede contestar que no hay ninguna devolución abierta?

La práctica. Coge una herramienta tuya que llame a un servicio externo. Escribe una función que construya sus errores con tipo, reintentable, detalle y frase para el cliente, y explica esa convención en el prompt de sistema. Provoca los cuatro tipos de fallo y un resultado vacío, y mira qué hace el agente en cada caso. Después, escribe la marca con la grafía equivocada y mira qué cambia.

En el siguiente vídeo seguimos con las herramientas, pero desde el reparto: qué herramientas le das a cada agente y cómo decidir cuál llama primero.

</details>

