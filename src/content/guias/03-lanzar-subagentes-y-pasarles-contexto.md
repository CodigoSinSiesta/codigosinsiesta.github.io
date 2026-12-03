---
title: "Vídeo 03 · Lanzar subagentes y pasarles contexto"
description: "El diseño del coordinador, en código con el Agent SDK: cómo se define un subagente, con qué herramienta y qué permiso se lanza, qué contexto le llega, cómo se lanzan dos a la vez y cómo se escribe el encargo del coordinador."
ruta: "claude-certified-architect"
orden: 3
duracion: "16 min"
video: "03-lanzar-subagentes-y-pasarles-contexto.mp4"
subtitulos: "/subtitulos/claude-certified-architect/03-lanzar-subagentes-y-pasarles-contexto.es.vtt"
---

El diseño del coordinador, en código con el Agent SDK: cómo se define un subagente, con qué herramienta y qué permiso se lanza, qué contexto le llega, cómo se lanzan dos a la vez y cómo se escribe el encargo del coordinador.

<p class="guia__nota">Dura 16 min. Los títulos de cada capítulo saltan a ese punto del vídeo.</p>

> **Sobre la demo:** `contexto.py` se ha ejecutado en local, sin API; de ahí salen las cifras y los hallazgos. `coordinador.py` no se ha ejecutado contra Claude: los lanzamientos del capítulo 5 son lo que se espera ver, no una salida observada. Los datos de la tienda son inventados.

## Resumen por capítulos

### 1 · Del diseño al código

<p><button type="button" class="ir-a" data-t="19">▶ Ir a 0:19</button></p>

- En el vídeo 02 vimos el diseño: un coordinador que reparte una investigación entre **subagentes** (agentes a los que encarga una parte del trabajo), reúne lo que encuentran y vuelve a delegar lo que falta. El caso: por qué subieron las devoluciones de la tienda en octubre. Hoy lo escribimos en Python con el **Agent SDK**, la biblioteca que trae hecho el bucle de un agente.
- **Tres subagentes bastan para el código:**
  - **Soporte** lee los tickets, para saber qué cuentan los clientes.
  - **Tallas** cuenta las devoluciones por producto, talla y motivo.
  - **Sintetizador** une lo que encuentran los otros dos en una explicación con sus fuentes.
- **Cuatro cosas que resolver:** cómo se define cada subagente; con qué herramienta los lanza el coordinador y qué permiso necesita; qué contexto le llega a cada uno (mucho menos de lo que parece); y cómo se lanzan dos a la vez. Al final, cómo se escribe el encargo del coordinador para que todo eso salga bien.

### 2 · Definir un subagente

<p><button type="button" class="ir-a" data-t="82">▶ Ir a 1:22</button></p>

- **`AgentDefinition`:** en el Agent SDK de Python, cada subagente es una definición que se le pasa al coordinador en las opciones, dentro del diccionario `agents`. La clave es el nombre del subagente; el valor, su definición.
- **Dos campos obligatorios:**
  - `description`: cuándo usar ese subagente. Claude decide a quién delegar leyendo estas descripciones, así que la de soporte no dice solo qué es: dice para qué sirve (saber qué cuentan los clientes cuando se quejan o devuelven un pedido).
  - `prompt`: el prompt de sistema del subagente, su papel y sus reglas. Al de soporte se le dice de dónde lee, que informe cada hallazgo con su fuente, su documento y su fecha, que no invente tickets ni redondee cifras, y que no ve la conversación del coordinador.
- **`tools`, el opcional que más importa:** la lista de herramientas a las que se limita el subagente. Soporte y tallas solo pueden leer y buscar (`Read`, `Grep` y `Glob`): ni editar ni ejecutar comandos. Si no pones `tools`, el subagente recibe todas las herramientas disponibles para subagentes.
- **Limitar no es aprobar.** Poner una herramienta en `tools` la deja disponible, pero no la aprueba: que el agente pueda usarla sin preguntar va por otro lado (capítulo 3).
- **Más opcionales:** el modelo, el esfuerzo, las skills, los servidores MCP (Model Context Protocol, el protocolo para conectar herramientas y datos) o un tope de vueltas propio.
- **Trampa de Python:** estos campos se escriben en camelCase, como en TypeScript: `maxTurns`, no `max_turns`. Con guion bajo, la clase lanza un `TypeError` al construirse.
- **También en ficheros:** lo mismo se puede escribir como Markdown en `.claude/agents/`. Si hay un subagente en fichero y otro en código con el mismo nombre, gana el del código.

### 3 · La herramienta que lanza y su permiso

<p><button type="button" class="ir-a" data-t="218">▶ Ir a 3:38</button></p>

- **Lanzar es pedir una herramienta.** Cuando el coordinador quiere delegar, escribe un bloque `tool_use` (la petición de una herramienta, como en el vídeo 01) con esa herramienta, el tipo de subagente (`subagent_type`) y el encargo. El modelo solo lo pide: lo ejecuta el SDK.
- **Lo que cuenta la guía de la certificación:** el coordinador lanza con `Task`, y `Task` tiene que estar en su lista de herramientas permitidas (`allowed_tools`) para que pueda lanzar subagentes.
- **Lo que dice la documentación a noviembre de 2026:**

| | La guía de la certificación | La documentación hoy |
|---|---|---|
| Nombre | `Task` | `Agent`, desde Claude Code 2.1.63. `Task` se sigue aceptando como alias |
| Permiso | Tiene que estar en las permitidas | No hace falta: `allowed_tools` solo preaprueba, y `Agent` no pide permiso antes de ejecutarse |
| Quitársela al coordinador | — | Ponerla en `disallowed_tools`, que la quita del todo |

- **Una rareza:** en los bloques `tool_use` aparece como `Agent`, pero en la lista de herramientas del mensaje de arranque sigue saliendo como `Task`. Si tu código quiere detectar un lanzamiento, compara con los dos nombres; es lo que hace `lanzamientos()` en la demo.
- **`allowed_tools` no da acceso a nada:** solo preaprueba. Lo que está en la lista se ejecuta sin pedir permiso; lo que no está sigue existiendo.
- **Qué hacemos:** lo mismo que los ejemplos de la documentación, poner `Agent` en `allowed_tools` junto a las de lectura. No estorba y deja claro qué esperas que use. Y si el coordinador no debe delegar nunca, no basta con quitarla de ahí: hay que ponerla en `disallowed_tools`.

### 4 · El contexto se pasa explícito

<p><button type="button" class="ir-a" data-t="348">▶ Ir a 5:48</button></p>

- **Qué recibe un subagente al arrancar:** su propio prompt de sistema (el de la definición), el encargo que el coordinador escribe en la llamada a `Agent`, las definiciones de sus herramientas y el `CLAUDE.md` del proyecto (el fichero de instrucciones del proyecto) si se cargan los ajustes del proyecto.
- **Qué no recibe:** el historial del coordinador, los resultados de sus herramientas ni su prompt de sistema. No ve lo que preguntó el usuario ni lo que encontraron los otros subagentes. Y cada lanzamiento empieza de cero: si soporte ya trabajó antes, el nuevo no sabe nada que no vaya en el encargo.
- **Lo único que pasa del padre al subagente es el texto del encargo**, según la documentación. Las rutas, los errores y las decisiones que necesite van ahí. Si el coordinador ya sabe que el producto sospechoso es la zapatilla, tallas solo lo sabrá si va escrito en su encargo.
- **El encargo lo escribe el coordinador, no tú.** Tu código no toca ese texto. Lo que controlas es el prompt del coordinador, y ahí le dices qué tiene que llevar cada encargo: el objetivo, los criterios y el fichero que le toca a cada uno.
- **El sintetizador necesita los hallazgos completos.** Con un resumen («muchas devoluciones son por la talla») no puede comprobar ni citar nada. Por eso el prompt del coordinador pide pasarle completos los hallazgos de los dos agentes, sin resumir.
- **Y con su procedencia.** Pegados como un párrafo, se pierde de dónde sale cada cosa. La solución es un formato que separa el contenido de sus metadatos: cada hallazgo lleva su fuente, los documentos concretos (un ticket, unas devoluciones), la fecha de esos documentos y, aparte, el contenido. En la demo va con etiquetas XML: un bloque `<hallazgos>` con un `<hallazgo>` por cosa encontrada. La idea viene de la guía de prompts de la documentación, que propone envolver cada documento en sus etiquetas, con la fuente y el contenido por separado; aquí se aplica al paso entre agentes.
- *Con los datos de la demo* (`contexto.py`, en local): de los 12 tickets de octubre, 4 hablan de la zapatilla, cada uno con su identificador y su fecha. Las devoluciones dan dos hallazgos, uno por talla: 9 de la 42 y 7 de la 43. Seis hallazgos, y de cada uno se sabe de dónde sale.
- **Una cifra también lleva su procedencia.** El hallazgo de las 9 devoluciones lleva los nueve identificadores y el intervalo de fechas. Así el sintetizador puede afirmar que 16 devoluciones son de la misma zapatilla y citarlas, y quien lea el informe puede abrir el ticket T208 y comprobarlo. Sin metadatos, sería una frase sin respaldo.
- **La excepción, el fork:** un subagente que hereda la conversación entera del coordinador. A noviembre de 2026, desde Claude Code 2.1.302, Claude puede lanzarlo sin que configures nada. La demo lo prohíbe (`disallowed_tools=["Agent(fork)"]`), como en el vídeo 02, para que ningún subagente vea más que su encargo.
- **Bifurcar una sesión**, como lo plantea la guía de la certificación: para probar enfoques distintos desde un mismo análisis de partida. Con el análisis de las devoluciones hecho, reanudas la sesión con `fork_session` y pruebas en una rama una explicación centrada en la horma de la zapatilla y en otra, una centrada en la tabla de tallas de la web. La original no se toca. A fondo, en el vídeo 06.

### 5 · Dos subagentes a la vez

<p><button type="button" class="ir-a" data-t="581">▶ Ir a 9:41</button></p>

- **Soporte y tallas no dependen el uno del otro**, así que no tiene sentido que el segundo espere al primero.
- **Dos formas de lanzarlos:** en turnos separados (lanza soporte, espera su informe y, en la respuesta siguiente, lanza tallas) o en una sola respuesta, con dos bloques `tool_use` seguidos que arrancan a la vez. La segunda es la que pide la guía para ir en paralelo.
- **Las dos piezas están documentadas:** la API permite, por defecto, que una respuesta traiga varios `tool_use` en el mismo turno; y varios subagentes pueden correr a la vez, así que las tareas independientes tardan lo que la más lenta, no la suma.
- **Cómo se consigue: pidiéndolo en el prompt del coordinador.** El de la demo dice que soporte y tallas no dependen el uno del otro, que los lance en la misma respuesta y que espere sus dos informes antes de seguir.
- **Por qué «espera»** (a noviembre de 2026): un subagente que lanza el agente principal arranca por defecto en segundo plano. La llamada a `Agent` no devuelve el informe, sino un estado `async_launched`, y el informe llega en un turno posterior. Cuando el paso siguiente lo necesita, Claude espera y el estado es `completed`; también puedes pedirle que espere.
- **Desde la definición:** `background` a verdadero hace que ese subagente vaya siempre en segundo plano. **Tope:** por defecto, 20 subagentes a la vez; con veinte corriendo, la siguiente llamada falla con un mensaje de límite alcanzado. Se cambia con una variable de entorno, como el tope de capas del vídeo 02.
- **Cómo comprobar que salieron juntos:** mirando las respuestas del coordinador. El script se queda con los mensajes que no tienen `parent_tool_use_id` (los que lo tienen vienen de dentro de un subagente), agrupa los lanzamientos por respuesta y cuenta cuántos hay en cada una.
- **Lo que se espera ver:** una primera respuesta con dos lanzamientos (soporte y tallas) y otra posterior con uno (el sintetizador). Si salen en dos respuestas de un lanzamiento cada una, el coordinador ha ido en serie y hay que revisar su prompt.

### 6 · Objetivos y criterios, no pasos

<p><button type="button" class="ir-a" data-t="728">▶ Ir a 12:08</button></p>

- **Dos maneras de escribir el prompt del coordinador:**

| | Pasos | Objetivo y criterios |
|---|---|---|
| Qué dice | Abre los tickets, cuenta los retrasos, abre las devoluciones, cuenta las que llegaron tarde, resume en tres líneas | Qué hay que conseguir y qué es un buen resultado, sin decir cómo llegar |
| Ventaja | Parece más seguro: lo controlas todo | El coordinador decide a quién lanzar y qué pedirle; los subagentes deciden cómo buscar |
| Problema | Los pasos ya traen la respuesta puesta. La causa era una zapatilla que talla pequeño, y estos pasos solo cuentan retrasos: no la verían nunca | — |
| Sirve cuando | Ya sabes lo que vas a encontrar | Investigas y no lo sabes |

- **El objetivo de la demo:** explicar por qué subieron las devoluciones, con pruebas que una persona pueda comprobar.
- **Los tres criterios:** cada afirmación cita su documento y su fecha; un caso suelto no es una tendencia, así que hay que decir cuántos casos sostienen cada causa; y hay que separar lo que dicen los datos de lo que se supone.
- **La documentación va en la misma línea**, aunque no lo dice para este caso: su guía de prompts pide definir con claridad qué es una buena respuesta en las tareas de investigación, y dice que unas instrucciones generales suelen funcionar mejor que un plan escrito paso a paso.
- **El matiz:** la misma guía recomienda pasos numerados cuando importa el orden o que no se salte ninguno. Por eso el prompt de la demo sí fija dos cosas: que el sintetizador va después de los otros dos y que recibe sus hallazgos completos. Lo que no fija es cómo investigar.

### 7 · Repaso y práctica

<p><button type="button" class="ir-a" data-t="842">▶ Ir a 14:02</button></p>

- **Cuatro ideas para llevarte:**
  - Un subagente se define con una descripción (cuándo usarlo), un prompt de sistema y las herramientas a las que se limita.
  - El coordinador lo lanza con la herramienta `Agent`, que la guía llama `Task`.
  - El subagente solo sabe lo que le pongas en el encargo: los hallazgos van completos y con su procedencia.
  - Lo que es independiente se lanza en la misma respuesta.
- **Tres preguntas para comprobar que lo tienes:**
  1. El sintetizador escribe una conclusión que no cita ningún ticket: ¿dónde buscas el fallo?
  2. Quieres que un coordinador no pueda delegar nunca: ¿basta con quitar `Agent` de `allowed_tools`?
  3. El coordinador lanza soporte, espera su informe y después lanza tallas: ¿qué cambias?
- **Práctica:** copia el fichero de envíos del vídeo 02 y añade un tercer investigador, el de logística, con su descripción, su prompt y solo herramientas de lectura. Pide en el prompt del coordinador que lance los tres en la misma respuesta, y comprueba con `lanzamientos()` que de verdad salen juntos.
- **Próximo vídeo:** de pedir a imponer: cómo hacer que una regla se cumpla siempre, con hooks y puertas, decida lo que decida el modelo.

## Código y comandos

El código de las ventanas de terminal del vídeo, reunido por fichero. Usa el paquete `claude-agent-sdk`; `contexto.py` se ejecuta en local, sin API.

### agentes.py · los tres subagentes

```python
from claude_agent_sdk import AgentDefinition

SOLO_LECTURA = ["Read", "Grep", "Glob"]

SOPORTE = AgentDefinition(
    description="Lee los tickets de soporte de la tienda. Úsalo para saber qué cuentan "
    "los clientes cuando se quejan o devuelven un pedido.",
    prompt="Investigas los tickets de soporte de datos/tickets.json. No ves la conversación "
    "del coordinador: todo lo que necesitas viene en su encargo. Informa cada hallazgo con "
    "su fuente, su documento y su fecha. No inventes tickets ni redondees cifras.",
    tools=SOLO_LECTURA,
    maxTurns=8,
)

TALLAS = AgentDefinition(
    description="Cuenta las devoluciones por producto, talla y motivo. Úsalo para saber "
    "qué se devuelve y por qué, con cifras.",
    prompt="Investigas las devoluciones de datos/devoluciones.json. No ves la conversación "
    "del coordinador. Informa cada cifra con los identificadores que la sostienen y sus "
    "fechas.",
    tools=SOLO_LECTURA,
    maxTurns=8,
)

SINTETIZADOR = AgentDefinition(
    description="Une hallazgos de otros agentes en una explicación con sus fuentes. "
    "Úsalo al final, cuando ya hay hallazgos que unir.",
    prompt="Solo sabes lo que viene en tu encargo: hallazgos con fuente, documento y fecha. "
    "Escribe la explicación citando el documento de cada afirmación. Si dos hallazgos no "
    "encajan, dilo.",
    tools=[],  # no lee datos, como en el vídeo 02: trabaja solo con lo que le pasan
    maxTurns=4,
)

AGENTES = {"soporte": SOPORTE, "tallas": TALLAS, "sintetizador": SINTETIZADOR}
```

- `description`: cuándo usar cada subagente; `prompt`: su papel y sus reglas.
- `tools=SOLO_LECTURA`: leer y buscar, nada más.
- `maxTurns`, en camelCase: con `max_turns`, la clase lanza `TypeError`.

### prompts.py · el prompt del coordinador (y el contraejemplo)

```python
PASOS = """\
1. Abre datos/tickets.json.
2. Cuenta los tickets que hablan de retrasos en la entrega.
3. Abre datos/devoluciones.json y cuenta las que tienen motivo «llegó tarde».
4. Escribe un resumen de tres líneas."""

OBJETIVOS = f"""\
Coordinas una investigación de la tienda con tres subagentes: soporte, tallas y sintetizador.

Objetivo: explicar por qué subieron las devoluciones en octubre de 2026, con pruebas que
una persona pueda comprobar.

Criterios de calidad:
- Cada afirmación cita su documento (ticket o devolución) y su fecha.
- Un caso suelto no es una tendencia: di cuántos casos sostienen cada causa.
- Separa lo que dicen los datos de lo que supones.

Al delegar:
- soporte lee datos/tickets.json y tallas lee datos/devoluciones.json.
- Los subagentes no ven esta conversación. En el encargo de cada uno pon el objetivo,
  los criterios y el fichero que le toca.
- soporte y tallas no dependen el uno del otro: lánzalos en la misma respuesta y espera
  sus dos informes antes de seguir.
- Al sintetizador pásale completos los hallazgos de los dos, sin resumir, así:
{FORMATO}"""
```

- `PASOS` es el contraejemplo: no se usa en ninguna llamada.
- `OBJETIVOS` es el que se usa: objetivo, criterios de calidad y, en «Al delegar», qué lleva cada encargo, el lanzamiento en paralelo y el formato de los hallazgos (`FORMATO`, de `contexto.py`).

### contexto.py · los hallazgos, con contenido y metadatos aparte

```python
@dataclass
class Hallazgo:
    contenido: str  # lo que se ha encontrado
    fuente: str  # de qué sistema sale: tickets de soporte, devoluciones...
    documento: str  # los registros concretos: un ticket, unas devoluciones
    fecha: str  # la fecha de esos registros


def a_xml(h: Hallazgo, indice: int) -> str:
    return (
        f'<hallazgo indice="{indice}">\n'
        f"  <fuente>{h.fuente}</fuente>\n"
        f"  <documento>{h.documento}</documento>\n"
        f"  <fecha>{h.fecha}</fecha>\n"
        f"  <contenido>{h.contenido}</contenido>\n"
        "</hallazgo>"
    )


def bloque_hallazgos(hallazgos: list[Hallazgo]) -> str:
    cuerpo = "\n".join(a_xml(h, i) for i, h in enumerate(hallazgos, start=1))
    return f"<hallazgos>\n{cuerpo}\n</hallazgos>"


# El formato que el coordinador pide a los subagentes y que usa al pasar hallazgos.
EJEMPLO = Hallazgo("lo encontrado", "tickets de soporte", "ticket T000", "2026-10-01")
FORMATO = a_xml(EJEMPLO, 1)
```

Cada hallazgo separa el contenido de su fuente, sus documentos y su fecha.

### contexto.py · su salida (en local, sin API, recortada)

```text
python3 contexto.py
Tickets de octubre: 12; de la zapatilla: 4
Hallazgos para el sintetizador: 6

<hallazgos>
<hallazgo indice="1">
  <fuente>tickets de soporte</fuente>
  <documento>ticket T202</documento>
  <fecha>2026-10-05</fecha>
  <contenido>Pedí la Trail Sierra en mi número de siempre y me queda pequeña. ¿Puedo cambiarla?</contenido>
</hallazgo>
…
<hallazgo indice="5">
  <fuente>devoluciones</fuente>
  <documento>devoluciones D029, D032, D027, D028, D030, D026, D033, D031, D034</documento>
  <fecha>2026-10-05 a 2026-10-29</fecha>
  <contenido>9 devoluciones de la Zapatilla Trail Sierra, talla 42. Motivo: talla</contenido>
</hallazgo>
…
</hallazgos>
```

- Los hallazgos salen de los datos en local, no de ningún subagente.
- El hallazgo 5 no dice solo «9»: lleva los nueve identificadores y el intervalo de fechas.

### coordinador.py · opciones, detectar lanzamientos y contarlos por respuesta

```python
def opciones() -> ClaudeAgentOptions:
    return ClaudeAgentOptions(
        cwd=Path(__file__).parent,
        system_prompt=OBJETIVOS,
        agents=AGENTES,
        # Agent no pide permiso: funciona sin listarla. Se lista como en los ejemplos
        # de la documentación; las otras tres son las que usan los subagentes.
        allowed_tools=["Agent", "Read", "Grep", "Glob"],
        disallowed_tools=["Agent(fork)"],  # sin forks: ninguno hereda esta conversación
        max_turns=20,
    )


def lanzamientos(mensaje: AssistantMessage) -> list[str]:
    """Los subagentes que el coordinador pide en este mensaje."""
    return [
        bloque.input.get("subagent_type", "general-purpose")
        for bloque in mensaje.content
        if isinstance(bloque, ToolUseBlock) and bloque.name in ("Task", "Agent")
    ]


async def main() -> None:
    lanzados: dict[str, list[str]] = defaultdict(list)
    try:
        async for mensaje in query(prompt=PREGUNTA, options=opciones()):
            if isinstance(mensaje, AssistantMessage) and mensaje.parent_tool_use_id is None:
                if nuevos := lanzamientos(mensaje):
                    lanzados[mensaje.message_id or mensaje.uuid or "?"] += nuevos
            if isinstance(mensaje, ResultMessage):
                print(mensaje.result if mensaje.subtype == "success" else mensaje.subtype)
    except Exception as error:
        # query() lanza una excepción después de entregar un resultado de error.
        print(f"La sesión terminó con un error: {error}")
    por_respuesta(lanzados)
```

- `agents=AGENTES`: los tres subagentes, por nombre.
- `bloque.name in ("Task", "Agent")`: compara con los dos nombres de la herramienta.
- `parent_tool_use_id is None`: solo los mensajes del coordinador, no los de dentro de un subagente.
- `por_respuesta()` agrupa por `message_id` e imprime cuántos lanzamientos hay en cada respuesta. Lo esperado: dos en la primera (soporte y tallas) y uno después (el sintetizador).

## Fuentes

Documentación leída el 25 de noviembre de 2026:

- [Subagentes en el Agent SDK](https://code.claude.com/docs/en/agent-sdk/subagents): `AgentDefinition`, la herramienta `Agent`, qué hereda un subagente, `async_launched`, `background`, forks, límites y cómo detectar un lanzamiento con `Task` o `Agent`.
- [Permisos en el Agent SDK](https://code.claude.com/docs/en/agent-sdk/permissions): `allowed_tools` solo preaprueba, `Agent` no pide permiso y `disallowed_tools`.
- [Referencia del Agent SDK de Python](https://code.claude.com/docs/en/agent-sdk/python): `AgentDefinition` en camelCase, entrada y salida de la herramienta `Agent` y `fork_session`.
- [Subagentes en Claude Code](https://code.claude.com/docs/en/sub-agents): bifurcar la conversación actual.
- [Varias herramientas en paralelo](https://platform.claude.com/docs/en/agents-and-tools/tool-use/parallel-tool-use): varios `tool_use` en una respuesta.
- [Buenas prácticas de prompts](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices): ser claro y directo, prompts con documentos largos, tareas de investigación e instrucciones generales frente a pasos prescritos.

## Transcripción

<details>
<summary>Ver la transcripción de la locución</summary>

Texto de la locución tal como se dice en el vídeo (los nombres de fichero y de campo se leen en voz alta: «punto md» es <code>.md</code>).

**1 · Del diseño al código**

En el vídeo dos vimos el diseño: un coordinador que reparte una investigación entre subagentes, reúne lo que encuentran y vuelve a delegar lo que falta. El caso era el de la tienda, que quiere saber por qué subieron las devoluciones en octubre. Hoy escribimos ese diseño en código, con el Agent SDK de Python.

Para el código nos basta con tres subagentes. El de soporte lee los tickets, para saber qué cuentan los clientes. El de tallas cuenta las devoluciones por producto, talla y motivo. Y el sintetizador une lo que encuentran los otros dos en una explicación con sus fuentes. Los datos son los mismos del vídeo dos, inventados por nosotros.

Para que esto funcione hay que resolver cuatro cosas, y son las de hoy. Cómo se define cada subagente. Con qué herramienta los lanza el coordinador y qué permiso necesita. Qué contexto le llega a cada uno, que es mucho menos de lo que parece. Y cómo se lanzan dos a la vez. Al final veremos cómo se escribe el encargo del coordinador para que todo eso salga bien.

**2 · Definir un subagente**

Empezamos por la definición. En el Agent SDK de Python, cada subagente es un agent definition, y se le pasa al coordinador en las opciones, dentro de un diccionario llamado agents. La clave es el nombre del subagente, y el valor, su definición.

Una definición tiene dos campos obligatorios. El primero es description, y sirve para que el coordinador sepa cuándo usar ese subagente. Como vimos en el vídeo dos, Claude decide a quién delegar leyendo esas descripciones. Por eso la del agente de soporte no dice solo qué es. Dice para qué sirve: saber qué cuentan los clientes cuando se quejan o devuelven un pedido.

El segundo obligatorio es prompt, que es el prompt de sistema del subagente: su papel y sus reglas. Al de soporte le decimos de dónde lee, que informe cada hallazgo con su fuente, su documento y su fecha, y que no invente tickets ni redondee cifras. Y le recordamos algo que veremos enseguida: no ve la conversación del coordinador.

Después vienen los opcionales. El que más importa aquí es tools, la lista de herramientas a las que se limita el subagente. Los de soporte y tallas solo pueden leer y buscar: read, grep y glob. No pueden editar ni ejecutar comandos. Si no pones tools, el subagente recibe todas las herramientas que hay disponibles para subagentes.

Ojo con un matiz que la documentación deja escrito: poner una herramienta en tools la deja disponible, pero no la aprueba. Limitar lo que un agente puede usar y aprobar que lo use sin preguntar son dos cosas distintas. La aprobación va por otro lado, y la vemos en el capítulo siguiente.

Hay más campos opcionales: el modelo, el esfuerzo, las skills, los servidores MCP o un tope de vueltas propio. Y un detalle que da errores tontos en Python. Estos campos se escriben en camel case, igual que en TypeScript: max turns va junto, con la te mayúscula. Si lo escribes con guion bajo, la clase lanza un type error al construirse.

Una nota más. Lo mismo se puede escribir fuera del código, como ficheros markdown en la carpeta agents, dentro de punto claude. Si hay un subagente en fichero y otro en código con el mismo nombre, gana el del código. Hoy nos quedamos con el código.

**3 · La herramienta que lanza y su permiso**

Con los subagentes definidos, el coordinador necesita una forma de lanzarlos, y es una herramienta más. Cuando quiere delegar, escribe un bloque tool use con esa herramienta, el tipo de subagente que quiere y el encargo. Como vimos en el vídeo uno, el modelo solo lo pide: lo ejecuta el SDK.

La guía de la certificación llama Task a esa herramienta, y dice que tiene que estar entre las herramientas permitidas del coordinador para que pueda lanzar subagentes. Conviene saberlo tal cual lo cuenta: el coordinador lanza con Task, y Task va en la lista de allowed tools.

Ahora, lo que ha cambiado. A noviembre de dos mil veintiséis, la herramienta se llama Agent. Se renombró en la versión dos punto uno punto sesenta y tres de Claude Code, y el nombre Task se sigue aceptando como alias. Hay una rareza: en los bloques tool use aparece como Agent, pero en la lista de herramientas del mensaje de arranque sigue saliendo como Task.

Por eso, si tu código quiere detectar que el coordinador ha lanzado un subagente, compara el nombre con los dos valores. Es lo que hace nuestra función lanzamientos: recorre los bloques de la respuesta, se queda con los que se llaman Task o Agent y, de cada uno, apunta el subagent type.

Lo segundo que ha cambiado es el permiso. Hoy, allowed tools no da acceso a nada. Solo preaprueba: lo que está en esa lista se ejecuta sin pedir permiso, y lo que no está sigue existiendo. Y Agent es de las herramientas que no piden permiso antes de ejecutarse, así que el coordinador puede lanzar subagentes aunque no la pongas en la lista.

Entonces, ¿qué hacemos? Lo mismo que los ejemplos de la documentación: la ponemos igualmente, junto a las de lectura. No estorba y deja claro qué esperas que use. Y si lo que quieres es que el coordinador no pueda delegar nunca, no basta con quitarla de allowed tools. Hay que ponerla en disallowed tools, que la quita del todo.

Resumiendo, con fecha. La guía cuenta que la herramienta es Task y que va en la lista de permitidas. Lo que dice la documentación a noviembre de dos mil veintiséis es que la herramienta se llama Agent, que está disponible sin listarla y que, para quitársela al coordinador, se usa la lista de prohibidas.

**4 · El contexto se pasa explícito**

En el vídeo dos vimos la regla: un subagente no hereda la conversación del coordinador. Hoy la vemos desde el código. Al arrancar recibe su propio prompt de sistema, el de la definición, y el encargo que el coordinador escribe en la llamada a Agent. También las definiciones de sus herramientas y el claude punto eme de del proyecto, si se cargan los ajustes del proyecto.

Lo que no recibe es el historial del coordinador, los resultados de sus herramientas ni su prompt de sistema. No ve lo que preguntó el usuario ni lo que encontraron los otros subagentes. Y cada lanzamiento nuevo empieza de cero: si el agente de soporte ya trabajó antes, el nuevo no sabe nada que no le pongas en el encargo.

La documentación lo dice sin rodeos: lo único que pasa del padre al subagente es el texto del encargo. Así que las rutas, los errores y las decisiones que necesite van ahí dentro. Si el coordinador ya sabe que el producto sospechoso es la zapatilla, el subagente de tallas solo lo sabrá si va escrito en su encargo.

Esto tiene una consecuencia que no es obvia. El encargo del subagente lo escribe el coordinador, no tú: tu código no toca ese texto. Lo que sí controlas es el prompt del coordinador, y ahí le dices qué tiene que llevar cada encargo: el objetivo, los criterios y el fichero que le toca a cada uno.

El caso más delicado es el sintetizador, porque trabaja con lo que encontraron los otros. Si el coordinador le pasa un resumen, algo como «muchas devoluciones son por la talla», el sintetizador no puede comprobar nada ni citar nada. Por eso nuestro prompt pide pasarle completos los hallazgos de los dos agentes, sin resumir.

Y completos no basta. Si los pegas como un párrafo, se pierde de dónde sale cada cosa. La solución es un formato que separa el contenido de sus metadatos. Cada hallazgo lleva su fuente, los documentos concretos, que pueden ser un ticket o unas devoluciones, la fecha de esos documentos y, aparte, el contenido.

En la demo lo escribimos con etiquetas: un bloque de hallazgos y, dentro, un hallazgo por cada cosa encontrada. La idea viene de la guía de prompts de la documentación, que propone envolver cada documento en sus etiquetas, con la fuente y el contenido por separado. Allí lo cuenta para prompts con varios documentos. Aquí aplicamos lo mismo al paso entre agentes.

Con los datos de la demo, sacados en local y sin llamar a ningún modelo, queda así. De los doce tickets de octubre, cuatro hablan de la zapatilla, y cada uno va con su identificador y su fecha. Las devoluciones dan dos hallazgos, uno por talla: nueve de la cuarenta y dos y siete de la cuarenta y tres. Son seis hallazgos, y de cada uno se sabe de dónde sale.

Fíjate en que una cifra también lleva su procedencia. El hallazgo de las nueve devoluciones no dice solo nueve: lleva los nueve identificadores y el intervalo de fechas. Así el sintetizador puede afirmar que dieciséis devoluciones son de la misma zapatilla y citarlas, y quien lea el informe puede abrir el ticket doscientos ocho y comprobarlo. Sin metadatos, sería una frase sin respaldo.

Hay una excepción a todo esto, y también la vimos en el vídeo dos: el fork, un subagente que hereda la conversación entera del coordinador. A noviembre de dos mil veintiséis, desde la versión dos punto uno punto trescientos dos de Claude Code, Claude puede lanzarlo sin que configures nada. En nuestra demo lo prohibimos, como en el vídeo dos, para que ningún subagente vea más que su encargo.

La guía de la certificación lo plantea con sesiones: bifurcar una sesión para probar enfoques distintos desde un mismo análisis de partida. Con el análisis de las devoluciones ya hecho, reanudas la sesión con fork session y pruebas en una rama una explicación centrada en la horma de la zapatilla, y en otra, una centrada en la tabla de tallas de la web. La original no se toca. Eso lo vemos a fondo en el vídeo seis.

**5 · Dos subagentes a la vez**

En nuestro caso, los agentes de soporte y de tallas no dependen el uno del otro. Ninguno necesita nada del otro para empezar. Así que no tiene sentido que el segundo espere a que termine el primero.

Hay dos formas de lanzarlos. En turnos separados: el coordinador lanza soporte, espera su informe y, en la respuesta siguiente, lanza tallas. O en una sola respuesta: el coordinador escribe dos bloques tool use seguidos, uno para cada subagente, y los dos arrancan a la vez. Esa segunda forma es la que pide la guía para ir en paralelo.

Las dos piezas están documentadas, cada una en su página. La API permite que una respuesta traiga varios bloques tool use en el mismo turno, y lo hace por defecto. Y la página de subagentes explica que varios pueden correr a la vez, así que las tareas independientes tardan lo que la más lenta, no la suma de todas.

¿Cómo se consigue? Pidiéndolo en el prompt del coordinador. El nuestro dice que soporte y tallas no dependen el uno del otro, que los lance en la misma respuesta y que espere sus dos informes antes de seguir. Lo de esperar tiene su razón, y es lo que ha cambiado.

A noviembre de dos mil veintiséis, un subagente que lanza el agente principal arranca por defecto en segundo plano. La llamada a Agent no devuelve el informe: devuelve un estado async launched, y el informe llega en un turno posterior. Cuando el siguiente paso necesita ese informe, Claude espera, y entonces el estado es completed. También puedes pedirle que espere, como hacemos aquí.

También se puede fijar desde la definición: si pones background a verdadero, ese subagente va siempre en segundo plano. Y hay un tope. Por defecto, veinte subagentes a la vez. Si ya hay veinte corriendo, la siguiente llamada falla con un mensaje de límite alcanzado. Se cambia con una variable de entorno, igual que el tope de capas que vimos en el vídeo dos.

¿Cómo compruebas que de verdad salieron juntos? Mirando las respuestas del coordinador. Nuestro script se queda con los mensajes del coordinador, los que no tienen parent tool use id, porque los que lo tienen vienen de dentro de un subagente. Después agrupa los lanzamientos por respuesta y cuenta cuántos hay en cada una.

Lo que esperamos ver, porque esta demo no se ha ejecutado contra Claude, es una primera respuesta con dos lanzamientos, soporte y tallas, y otra posterior con uno, el sintetizador. Si salen en dos respuestas de un lanzamiento cada una, el coordinador ha ido en serie, y hay que revisar su prompt.

**6 · Objetivos y criterios, no pasos**

Queda el prompt del coordinador. Hay dos maneras de escribirlo. Una es darle pasos: abre los tickets, cuenta los que hablan de retrasos en la entrega, abre las devoluciones, cuenta las que llegaron tarde y escribe un resumen de tres líneas. Parece más seguro, porque lo controlas todo.

El problema es que esos pasos ya traen la respuesta puesta. En el vídeo dos vimos que la causa principal era una zapatilla que talla pequeño, y estos pasos no la verían nunca, porque solo cuentan retrasos. El subagente no puede adaptarse: hace lo que le dicen, aunque los datos apunten a otra parte. Los pasos sirven si ya sabes lo que vas a encontrar, y en una investigación no lo sabes.

La otra manera es darle un objetivo y unos criterios de calidad. El objetivo dice qué hay que conseguir: explicar por qué subieron las devoluciones, con pruebas que una persona pueda comprobar. Los criterios dicen qué es un buen resultado, sin decir cómo llegar a él.

Los nuestros son tres. Cada afirmación cita su documento y su fecha. Un caso suelto no es una tendencia, así que hay que decir cuántos casos sostienen cada causa. Y hay que separar lo que dicen los datos de lo que se supone. Con eso, el coordinador decide a quién lanzar y qué pedirle, y los subagentes deciden cómo buscar.

La documentación va en la misma línea, aunque no lo dice para este caso concreto. Su guía de prompts pide, en las tareas de investigación, definir con claridad qué es una respuesta buena. Y, hablando del razonamiento, dice que unas instrucciones generales suelen funcionar mejor que un plan escrito paso a paso.

Con un matiz que conviene no perder. La misma guía recomienda pasos numerados cuando importa el orden o que no se salte ninguno. Por eso nuestro prompt sí fija dos cosas: que el sintetizador va después de los otros dos, y que recibe sus hallazgos completos. Lo que no fija es cómo investigar.

**7 · Repaso y práctica**

Cuatro ideas para llevarte. Un subagente se define con una descripción, que dice cuándo usarlo, un prompt de sistema y las herramientas a las que se limita. El coordinador lo lanza con la herramienta Agent, que la guía llama Task. El subagente solo sabe lo que le pongas en el encargo, así que los hallazgos van completos y con su procedencia. Y lo que es independiente se lanza en la misma respuesta.

Tres preguntas para comprobar que lo tienes. Una: el sintetizador escribe una conclusión que no cita ningún ticket; ¿dónde buscas el fallo? Dos: quieres que un coordinador no pueda delegar nunca; ¿basta con quitar Agent de allowed tools? Tres: el coordinador lanza soporte, espera su informe y después lanza tallas; ¿qué cambias?

La práctica. Copia el fichero de envíos del vídeo dos y añade un tercer investigador, el de logística, con su descripción, su prompt y solo herramientas de lectura. Pide en el prompt del coordinador que lance los tres en la misma respuesta. Y comprueba con la función de lanzamientos que de verdad salen juntos.

En el siguiente vídeo pasamos de pedir a imponer: cómo hacer que una regla se cumpla siempre, con hooks y puertas, decida lo que decida el modelo.

</details>

