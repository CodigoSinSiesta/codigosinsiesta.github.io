---
title: "Vídeo 29 · Práctica 4: investigación multiagente"
description: "Montamos un coordinador con subagentes que investigan a la vez y entregan sus hallazgos con su procedencia, provocamos los fallos típicos (una fuente que se cae, dos fuentes que no cuadran) y comprobamos en código que el informe final lo cuenta tal cual."
ruta: "claude-certified-architect"
orden: 29
duracion: "21 min"
video: "29-practica-4-investigacion-multiagente.mp4"
subtitulos: "/subtitulos/claude-certified-architect/29-practica-4-investigacion-multiagente.es.vtt"
---

Montamos un coordinador con subagentes que investigan a la vez y entregan sus hallazgos con su procedencia, provocamos los fallos típicos (una fuente que se cae, dos fuentes que no cuadran) y comprobamos en código que el informe final lo cuenta tal cual.

<p class="guia__nota">Dura 21 min. Los títulos de cada capítulo saltan a ese punto del vídeo.</p>

> **Sobre la demo:** dos programas se ejecutan en local sin llamar a ningún modelo: el ensayo, que recorre la investigación con lo que haría el modelo escrito a mano, y el de latencia, con esperas simuladas. De ahí salen todas las cifras. El coordinador sí llama al modelo y no se ha ejecutado contra Claude: lo que hace es lo que se espera.

## Resumen por capítulos

### 1 · La investigación entera

<p><button type="button" class="ir-a" data-t="19">▶ Ir a 0:19</button></p>

- **La cuarta práctica, la última antes del repaso.** No trae ideas nuevas: una pregunta conocida (por qué subieron las devoluciones de la tienda en octubre) y todas las piezas para contestarla, juntas y funcionando a la vez: un coordinador (el agente principal) que reparte el trabajo entre subagentes (agentes con su propia conversación, sus herramientas y su encargo).
- **Cinco pasos, cada uno con dos mitades (construir y comprobar), uno por capítulo:**

| Paso | Qué se hace | Vídeo |
|---|---|---|
| 1 | Delegar en varios subagentes con el encargo escrito | 02 (reparto por fuentes), 03 (cómo lanzar y qué poner en el encargo), 09 (qué herramientas a cada uno) |
| 2 | Lanzarlos a la vez y medir cuánto se gana | 03 |
| 3 | Que cada hallazgo viaje con su fuente | 25 |
| 4 | Provocar que una fuente se caiga | 23 |
| 5 | Meter dos fuentes que no cuadran | 25 |

- **La demo es un proyecto completo,** copiado casi todo de las demos de esos vídeos y adaptado donde hacía falta. Cada fichero empieza con una línea que dice de dónde sale y qué ha cambiado. Del 09 no se copia código: se aplica su reparto de herramientas. Los datos son los de la tienda del vídeo 02, más las entradas en almacén y la ficha del proveedor del 25.

### 2 · Paso uno: delegar con el encargo escrito

<p><button type="button" class="ir-a" data-t="125">▶ Ir a 2:05</button></p>

- **El reparto del vídeo 02: un subagente por fuente.** Soporte lee los tickets; logística mira los envíos y las devoluciones que entran en el almacén; reseñas lee lo que opinan los clientes; tallas cuenta las devoluciones por producto y talla y lee la ficha técnica del proveedor. Encima, un sintetizador que escribe el informe.
- **Cada uno es un `AgentDefinition`** (vídeo 03): una descripción que le dice al coordinador cuándo usarlo, un prompt y su lista de herramientas. Los cuatro de fuente comparten un prompt corto: llama una vez a cada herramienta tuya, no repitas la que falle y devuelve su JSON tal cual.
- **Herramientas del vídeo 09, acotadas al trabajo.** Soporte no puede leer cualquier fichero: tiene `leer_tickets`, que pide un mes y nada más. Todas van en un servidor MCP (Model Context Protocol, el estándar para ofrecer herramientas a un agente) de la tienda dentro del propio programa, así que su nombre completo empieza por `mcp__tienda__`.
- **Dos herramientas solo del coordinador** (`cobertura` y `unir_hallazgos`), quitadas dos veces a los subagentes de fuente: no están en su lista y además van en su lista de prohibidas (`disallowedTools`). Si alguien amplía mañana las herramientas de un subagente, esas dos siguen fuera.
- **El sintetizador, con una lista de herramientas vacía** (como en los vídeos 02 y 03), para que solo sepa lo que le llega en el encargo. Qué hace exactamente una lista vacía no lo hemos leído en la documentación: hay que mirarlo al ejecutar el coordinador.
- **La herramienta de lanzar.** La guía de la certificación la llama `Task`; a noviembre de 2026 se llama `Agent`, y `Task` es un alias que todavía sale en la lista de herramientas del mensaje de arranque. El código acepta los dos nombres.
- **El permiso.** No hace falta poner `Agent` en `allowed_tools` para delegar: `allowed_tools` solo preaprueba, y `Agent` no pide aprobación. Va porque así lo hacen los ejemplos de la documentación. La otra entrada preaprueba las herramientas de la tienda; si un subagente propio aprovecha esa preaprobación del coordinador no lo hemos leído, y es otra cosa que mirar al ejecutar.
- **Lo que no se hereda.** Un subagente arranca con su prompt, sus herramientas y el texto del encargo, sin la conversación del coordinador. La excepción es el *fork*, un subagente que copia la conversación entera y que, a noviembre de 2026, Claude puede lanzar sin que configures nada. La demo lo prohíbe con `Agent(fork)` en `disallowed_tools`.
- **No todo pasa siempre por el coordinador.** Por defecto, un subagente puede lanzar los suyos hasta tres capas por debajo, y uno con la herramienta `SendMessage` puede escribir a otros agentes. Para una estrella pura (vídeo 02), la profundidad se fija en uno y nadie recibe esa herramienta.
- **El encargo es lo único que le llega a cada subagente,** y no lo escribes tú: lo escribe el modelo. Lo que controlas es el prompt del coordinador, que (vídeo 03) le dice qué tiene que llevar cada encargo: la pregunta, el mes, qué buscar en su fuente y que devuelva el JSON tal cual.
- **Comprobar: si el encargo es lo único que viaja, se puede revisar.** `revisar_encargo` es una comprobación de mínimos: mira que el texto traiga el mes y el formato de vuelta (y, para el sintetizador, el mes y las fichas con su fuente). No dice si el encargo es bueno; dice si le falta algo que el subagente no tiene otra forma de saber.
- **En el ensayo**, con dos encargos escritos a mano: uno completo, sin faltas; otro que dice «mira los tickets de lo que hablábamos», que para el coordinador tiene sentido y para el subagente no: le faltan el mes y el formato. El coordinador pasa por la misma comprobación cada encargo real, leído del bloque `tool_use`. Si alguna línea dice que falta el mes, el problema está en el prompt del coordinador, no en el subagente.

### 3 · Paso dos: los cuatro a la vez

<p><button type="button" class="ir-a" data-t="399">▶ Ir a 6:39</button></p>

- **Los cuatro de fuente no dependen unos de otros,** así que no deben esperar en fila. La forma que pide la guía de la certificación es que el coordinador escriba los cuatro lanzamientos en la misma respuesta.
- **Se pide en su prompt:** que los lance en la misma respuesta y espere sus cuatro informes antes de seguir. La API lo permite: por defecto, una respuesta puede traer varias llamadas a herramientas.
- **Lo que ha cambiado.** A noviembre de 2026, un subagente lanzado por el agente principal arranca por defecto en segundo plano: la llamada a `Agent` devuelve `async_launched` y el informe llega en un turno posterior. Cuando el paso siguiente necesita el informe, Claude espera y el estado es `completed`. Hoy el paralelo tiene dos piezas: varios lanzamientos en una respuesta y que corran en segundo plano.
- **Comprobarlo, de dos maneras:**
  - Del vídeo 03: el programa se queda con los mensajes del propio coordinador (los que no tienen `parent_tool_use_id`), agrupa los lanzamientos por respuesta y los cuenta. Lo esperado: una respuesta con cuatro lanzamientos y otra posterior con el sintetizador.
  - Nueva: dos hooks (funciones que el SDK ejecuta cuando ocurre un evento), `SubagentStart` y `SubagentStop`, apuntan la hora de arranque y parada de cada subagente. Al final se imprime una línea de tiempo y se mira si los cuatro se solaparon: si el último en arrancar lo hizo antes de que parara el primero. Si salen en fila, el coordinador fue en serie, aunque el prompt pidiera otra cosa.
- **Medir cuánto se gana, con honestidad:** no hay una medida hecha con un modelo. El programa de latencia simula cuatro esperas inventadas (4 s soporte, 3 s logística, 5 s reseñas, 2 s tallas) y las ejecuta primero en fila y luego a la vez con `asyncio.gather`. En serie, la suma: 14 s simulados. A la vez, la más lenta: 5 s. Esa es la forma de la mejora que describe la documentación de subagentes.
- **Con un modelo no será tan limpio:** cada subagente tarda lo que tarda, el coordinador también piensa y hay un tope de 20 subagentes a la vez por defecto. La línea de tiempo del coordinador imprime lo que sumarían uno tras otro y lo que tardaron de verdad; esa cifra solo la tendrás cuando lo ejecutes.

### 4 · Paso tres: cada hallazgo con su fuente

<p><button type="button" class="ir-a" data-t="566">▶ Ir a 9:26</button></p>

- **Fichas, no párrafos.** Si un subagente devuelve un párrafo, la fuente se pierde al resumirlo. Cada hallazgo viaja como la ficha del vídeo 25 (que amplía la del 03): el contenido (dato, valor y afirmación) por un lado y los metadatos (fichero, extracto, fecha y método) por otro.
- **El formato es nuestro, no de la plataforma.** La API trae citas, que atan cada afirmación de una respuesta a los pasajes de los documentos de esa misma petición, pero no hemos leído que sobrevivan al paso de un agente a otro. Y a noviembre de 2026 las citas no se combinan con la salida estructurada: la API devuelve un error.
- **Las fichas las escribe el código de cada herramienta, no el modelo.** Al leer los tickets, la herramienta hace una ficha por cada queja de talla, con el identificador del ticket y su texto tal cual en el extracto. El subagente solo tiene que devolverlas sin tocarlas.
- **Las cifras también llevan ficha:** tallas no dice «29» a secas, sino que en octubre se pidieron 29 devoluciones, contadas en el fichero de devoluciones por fecha de solicitud, con el día del recuento; y que 16 son de la Trail Sierra (9 de la 42 y 7 de la 43).
- **Unir sin resumir.** La función `unir` (vídeo 25) pone todas las fichas en una lista y apunta qué fuente trajo cada una. En el ensayo entran 11 y salen 11: cuatro de tickets, dos de reseñas, tres de devoluciones, una del almacén y una del proveedor. Ninguna incompleta y todas las citas están tal cual en su fichero.
- **El sintetizador** recibe las fichas completas, sin resumir. Su prompt le pide tres secciones (Establecido, Discutido y Cobertura y huecos) y que cada afirmación lleve detrás su fuente, fecha y método.
- **Comprobar la síntesis,** la parte que más se olvida. Un hook `SubagentStop` recoge el texto final del sintetizador y `comprobar_sintesis` mira cuatro cosas: que cite todos los ficheros de los que salen fichas, que estén todos los valores de cada dato discutido, que diga los huecos de la cobertura y que tenga las secciones Establecido y Discutido.
- **En el ensayo,** el informe que monta el código pasa sin problemas. El resumen del vídeo 25 («subieron hasta unas veinticinco o treinta por una zapatilla que talla pequeño») da 12 problemas: no cita ninguno de los cinco ficheros, le faltan tres de los cuatro valores en discusión, los dos huecos y las dos secciones. Suena bien y no se puede comprobar nada.
- **La comprobación no fuerza, avisa.** Si el sintetizador pierde una fuente, el informe sale igual, pero tu programa lo dice. Si no hay problemas, el texto nombra todas las fuentes, los valores discutidos y los huecos; no prueba que cada afirmación lleve su fuente correcta, y eso lo sigue mirando una persona.

### 5 · Paso cuatro: una fuente que se cae

<p><button type="button" class="ir-a" data-t="779">▶ Ir a 12:59</button></p>

- **Averías controladas** con los servicios falsos del vídeo 23: el de reseñas responde la primera página y se cuelga en la segunda; el de tickets se corta a mitad de la primera lectura; el registro de envíos funciona pero no encuentra ningún envío perdido ni dañado.
- **Lo pasajero se arregla dentro del subagente.** Los tickets se cortan, la herramienta reintenta una vez, sigue donde se quedó y termina: 12 tickets leídos, 4 con quejas de talla. El coordinador ni se entera, y no tiene por qué.
- **Lo que no se arregla sube con lo necesario para decidir.** Las reseñas llegan al tope de tres intentos y la herramienta se rinde. El coordinador no recibe un fallo genérico, sino un informe de error con cuatro campos, convención nuestra del vídeo 23 (no de la documentación):

| Campo | En este caso |
|---|---|
| `tipo` | Acceso: se agotó el tiempo esperando una página |
| `intentado` | La consulta de las reseñas de octubre, tres veces |
| `parciales` | Las dos reseñas leídas antes del fallo, como fichas con extracto y fecha (las dos de la Trail Sierra, las dos sobre la talla) |
| `alternativas` | Buscar las quejas de talla en los tickets, o reintentar más tarde |

- **Error frente a vacío válido.** El informe viaja como JSON en el resultado de la herramienta, y solo el error lleva la marca `is_error`. El registro de envíos devuelve «sin hallazgos, 30 envíos revisados»: no es un error, miró y no había nada. Si lo marcaras como error, o si las reseñas devolvieran una lista vacía, el coordinador no podría distinguir «no pude mirar» de «miré y no había».
- **El coordinador decide con el informe delante,** según las instrucciones del 23 en su prompt: ante un error, no pares ni descartes lo demás. En el ensayo, la decisión es seguir sin reseñas, anotar el hueco con las dos fichas leídas y proponer la primera alternativa. Abortar por una rama caída tiraría todo lo que ya había llegado.
- **La cobertura** la calcula una herramienta del coordinador con lo que ha llegado: la talla, bien apoyada por devoluciones (una ficha, la de las 16) y por tickets (cuatro), con nota de que las reseñas no están disponibles; el transporte, comprobado, sin casos en 30 envíos; la opinión de los clientes, un hueco, porque solo la daban las reseñas.
- **Lo parcial entra, marcado:** en el informe final, cada una de las dos reseñas leídas lleva la nota «parcial, su fuente falló». Es un indicio que no hay por qué tirar, y quien lea sabe que esa fuente no se leyó entera.
- **Contraste con fecha.** Esto es un error de herramienta dentro del subagente. Si lo que corta al subagente es un error de la propia API (por ejemplo, un límite de peticiones), a noviembre de 2026 Claude Code no le da al padre un informe con nuestros cuatro campos: en primer plano le pasa la salida parcial con una nota de que no terminó; en segundo plano, lo marca como fallido y le da su última salida.

### 6 · Paso cinco: dos fuentes que no cuadran

<p><button type="button" class="ir-a" data-t="981">▶ Ir a 16:21</button></p>

- **La función `conflictos`** busca datos con más de un valor. Salen los dos del vídeo 25, pero con la caída de las reseñas uno ha cambiado: lo interesante de hacerlo todo junto.
- **Las devoluciones de octubre: 29 frente a 24.** Tallas cuenta por fecha de solicitud; logística, por fecha de entrada en almacén. Las dos son fiables y no se contradicen: miden momentos distintos. Siete pedidas en septiembre entran en octubre y doce pedidas en octubre entran en noviembre: 29 − 12 + 7 = 24. Solo se ve porque cada ficha trae su método y su fecha.
- **La horma de la Trail Sierra, un desacuerdo de verdad.** El proveedor dice horma normal («pide tu número habitual»). Del otro lado, seis fichas dicen que talla pequeño: los cuatro tickets y las dos reseñas parciales. En el vídeo 25 eran cuatro fichas de clientes porque las reseñas se leían enteras; aquí falta la que no llegó y las dos que hay van marcadas.
- **No se elige a dedo,** ni por ser la ficha técnica ni porque los clientes sean más. El sistema anota el conflicto con los dos valores y la fuente de cada uno, y decide el coordinador entre las tres salidas del 25: explicar la diferencia, presentar las dos o pedir más datos.
- **Lo que esperamos que decida** (escrito a mano en el ensayo): con las devoluciones, explicar la diferencia; con la horma, presentar las dos y preguntar al proveedor. En el coordinador real, la decisión la toma el modelo después de llamar a `unir_hallazgos`, que le devuelve las fichas y los conflictos ya anotados por el código.
- **El informe lo separa.** En Establecido, dos cosas: 12 devoluciones pedidas en septiembre y 16 de las de octubre de la Trail Sierra, cada una con su fuente. En Discutido, cada conflicto con la decisión del coordinador y, debajo, cada valor con todas sus fichas. Al final, la cobertura con sus huecos, tal cual.
- **Lo que no dice:** ni «29 devoluciones en octubre», ni «24», ni «unas veinticinco o treinta». Dice las dos cifras, cada una con su método. Y `comprobar_sintesis` cierra el ejercicio: si el sintetizador pierde uno de los dos valores de un dato discutido, el programa lo marca.

### 7 · Repaso y práctica

<p><button type="button" class="ir-a" data-t="1152">▶ Ir a 19:12</button></p>

- **Tres ideas:**
  - En un sistema con varios agentes, lo que viaja es lo único que existe: el encargo es todo lo que sabe un subagente y las fichas, todo lo que sabe la síntesis. Los dos se pueden revisar en código, y conviene hacerlo.
  - Cada fallo tiene su sitio: lo pasajero, dentro del subagente; lo que no se arregla sube con lo intentado, lo leído y las alternativas; un vacío válido no es un error; y el informe dice lo que no se pudo mirar en vez de rellenarlo.
  - Dos cifras distintas no siempre se contradicen: mira la fecha y el método. Cuando sí se contradicen, el informe deja las dos con su fuente y decide quien tiene la visión de conjunto, el coordinador.
- **Tres preguntas de repaso:**
  1. El coordinador lanza los cuatro subagentes en dos respuestas, de dos en dos. ¿Qué miras en tu programa para darte cuenta y qué cambias?
  2. La herramienta de envíos no encuentra nada. ¿Cómo sabe el coordinador si no hay casos o si no pudo mirar?
  3. Mañana el servicio de reseñas vuelve y se leen todas. ¿Qué cambia en la cobertura y en el conflicto de la horma?
- **Práctica:** ejecuta el ensayo y comprueba que te salen las mismas cifras. Después rompe cosas: haz que el servicio de tickets se corte tres veces, para que también falle, y mira qué pasa con la talla en la cobertura. Quita del prompt del coordinador la línea que pide el mes en cada encargo, ejecuta el coordinador y mira qué dice la revisión de encargos. Si la investigación se queda a medias, decide si reanudarla o empezar de nuevo con un resumen (vídeo 06).
- **Próximo vídeo:** el 30, el repaso: los seis escenarios de la certificación contados con la tienda, qué decisiones de la serie pide cada uno y preguntas para comprobarlo.

## Código y comandos

El código de la demo, para copiarlo. El coordinador no se ha ejecutado contra Claude.

### Cómo se ejecuta

```bash
python3 ensayo.py      # local, sin API: la investigación entera, con lo que haría el modelo escrito a mano
python3 latencia.py    # local, sin API: esperas simuladas, en serie y a la vez
```

### Los subagentes: uno por fuente, cada uno con sus herramientas

```python
SUBAGENTES = {  # nombre: (cuándo usarlo, sus herramientas)
    "soporte": ("Quejas de los clientes en los tickets de soporte.", ["leer_tickets"]),
    "logistica": ("Envíos perdidos o dañados y devoluciones que entran en el almacén.",
                  ["buscar_perdidas_y_roturas", "entradas_en_almacen"]),
    "resenas": ("Lo que dicen los clientes en las reseñas.", ["leer_resenas"]),
    "tallas": ("Devoluciones por producto y talla, y la ficha técnica del proveedor.",
               ["contar_devoluciones", "ficha_del_proveedor"]),
}
SOLO_COORDINADOR = ["mcp__tienda__cobertura", "mcp__tienda__unir_hallazgos"]

DE_FUENTE = (
    "Llama una vez a cada una de tus herramientas con lo que pida tu encargo. Ya reintentan "
    "solas, con tope: si una devuelve un error, no la vuelvas a llamar. Devuelve su JSON "
    "tal cual, sin quitar campos ni resumir las fichas.")

SINTETIZADOR = AgentDefinition(
    description="Escribe el informe final con las fichas, la cobertura y los conflictos.",
    prompt=("Solo sabes lo que viene en tu encargo. Escribe el informe con tres secciones: "
            "Establecido, Discutido y Cobertura y huecos. Cada afirmación lleva detrás "
            "[fuente · fecha · método]; si la ficha es parcial, dilo. Si un dato tiene dos "
            "valores, pon los dos con su fuente y la decisión del coordinador: no elijas. "
            "Copia la cobertura tal cual."),
    tools=[],  # no lee datos, como en los vídeos 02 y 03
    model="inherit",
)


def mcp(herramienta: str) -> str:
    return f"mcp__tienda__{herramienta}"


def agentes() -> dict[str, AgentDefinition]:
    de_fuente = {
        nombre: AgentDefinition(description=cuando, prompt=DE_FUENTE,
                                tools=[mcp(h) for h in suyas],
                                disallowedTools=SOLO_COORDINADOR, model="inherit")
        for nombre, (cuando, suyas) in SUBAGENTES.items()}
    return de_fuente | {"sintetizador": SINTETIZADOR}
```

- `disallowedTools=SOLO_COORDINADOR`: las dos herramientas del coordinador, fuera aunque alguien amplíe la lista `tools`.

### Las opciones del coordinador: sin forks, sin anidar y con los tiempos apuntados

```python
def opciones() -> ClaudeAgentOptions:
    return ClaudeAgentOptions(
        system_prompt=COORDINADOR,
        mcp_servers={"tienda": SERVIDOR},
        agents=agentes(),
        allowed_tools=["Agent", "mcp__tienda__*"],  # preaprueba lo que usan los subagentes
        disallowed_tools=["Agent(fork)"],  # sin forks: nadie hereda esta conversación
        env={"CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH": "1",  # los subagentes no lanzan otros
             "CLAUDE_AGENT_SDK_DISABLE_BUILTIN_AGENTS": "1",  # solo los nuestros
             "ENABLE_TOOL_SEARCH": "false"},  # cada uno ve sus herramientas enteras
        hooks={"SubagentStart": [HookMatcher(hooks=[al_empezar])],
               "SubagentStop": [HookMatcher(hooks=[al_terminar])]},
        setting_sources=[],
        cwd=Path(__file__).parent,
        max_turns=40,  # red de seguridad
        max_budget_usd=3.0,
    )


def lanzamientos(mensaje: AssistantMessage) -> list[tuple[str, str]]:
    """Los subagentes que el coordinador pide en este mensaje, con su encargo."""
    return [(bloque.input.get("subagent_type", "general-purpose"),
             bloque.input.get("prompt", ""))
            for bloque in mensaje.content
            if isinstance(bloque, ToolUseBlock) and bloque.name in ("Task", "Agent")]
```

- `al_empezar` y `al_terminar`: apuntan la hora de cada subagente para la línea de tiempo; `al_terminar` guarda además el texto final del sintetizador.
- `lanzamientos`: acepta `Task` y `Agent`, porque `Task` sigue siendo un alias.

### El prompt al delegar y la revisión de cada encargo

El prompt del coordinador dice qué lleva cada encargo; `revisar_encargo` comprueba esos mínimos en cada encargo real.

```python
AL_DELEGAR = """
Al delegar:
- Los subagentes no ven esta conversación. En el encargo de cada uno escribe la pregunta,
  el mes (2026-10), qué tiene que buscar en su fuente y que devuelva el JSON de sus
  herramientas tal cual.
- Los cuatro de fuente no dependen entre sí: lánzalos en la misma respuesta y espera sus
  cuatro informes antes de seguir. No consultes las fuentes tú.
"""

# Lo mínimo que tiene que llevar escrito cada encargo, porque el subagente no hereda nada.
LO_QUE_LLEVA = {"el mes": ["2026-10"], "el formato de vuelta": ["JSON"]}
DEL_SINTETIZADOR = {"el mes": ["2026-10"],
                    "las fichas con su fuente": ["extracto", "fuente", "fecha"]}

def revisar_encargo(subagente: str, encargo: str) -> list[str]:
    """Lo que le falta al encargo. Es una comprobación de mínimos, no de calidad."""
    pide = DEL_SINTETIZADOR if subagente == "sintetizador" else LO_QUE_LLEVA
    return [cosa for cosa, marcas in pide.items() if not all(m in encargo for m in marcas)]
```

### Lo que sube al coordinador: tres estados y un error con cuatro campos

```python
ESTADOS = ("completo", "sin_hallazgos", "error")

def sin_hallazgos(fuente: str, consulta: str, revisados: int) -> dict:
    """La consulta funcionó, miró `revisados` registros y no hay ningún caso."""
    return {"estado": "sin_hallazgos", "fuente": fuente, "consulta": consulta,
            "revisados": revisados, "hallazgos": {}}

def error(fuente: str, tipo: str, detalle: str, intentado: dict,
          parciales: list, alternativas: list[str]) -> dict:
    """No se pudo terminar. Lo que el coordinador necesita para decidir."""
    return {"estado": "error", "fuente": fuente, "tipo": tipo, "detalle": detalle,
            "intentado": intentado,      # la consulta y cuántas veces se probó
            "parciales": parciales,      # lo que llegó antes del fallo
            "alternativas": alternativas}  # qué podría hacer el coordinador

def resultado(informe: dict) -> dict:
    """El informe como resultado de herramienta. Solo el error lleva la marca."""
    INFORMES[informe["fuente"]] = informe
    return texto(informe) | {"is_error": informe["estado"] == "error"}
```

Los nombres de los estados y de los campos son nuestros (vídeo 23). `revisados` es lo que distingue un vacío válido de no haber mirado.

## Fuentes

- Agent SDK, [Subagents](https://code.claude.com/docs/en/agent-sdk/subagents): esperar o no a los subagentes, qué heredan, los *forks* y los límites.
- Claude Code, [Subagents](https://code.claude.com/docs/en/sub-agents): la herramienta `Agent` (antes `Task`), errores de API en subagentes, anidamiento y `SendMessage`.
- Agent SDK, [Permissions](https://code.claude.com/docs/en/agent-sdk/permissions): `allowed_tools` preaprueba y comodines de herramientas MCP.
- Agent SDK, [Custom tools](https://code.claude.com/docs/en/agent-sdk/custom-tools): nombre `mcp__servidor__herramienta` y `is_error`.
- API, [Parallel tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/parallel-tool-use): varias llamadas a herramientas en una respuesta.
- API, [Citations](https://platform.claude.com/docs/en/build-with-claude/citations): citas y salida estructurada no se combinan.
- Vídeos relacionados del curso: 02 (reparto por fuentes), 03 (lanzar subagentes y el encargo), 06 (reanudar o empezar de nuevo), 09 (herramientas por agente), 23 (errores entre agentes) y 25 (procedencia y conflictos).

## Transcripción

<details>
<summary>Ver la transcripción de la locución</summary>

Texto de la locución tal como se dice en el vídeo (los nombres de fichero y de campo se leen en voz alta: «punto md» es <code>.md</code>).

**1 · La investigación entera**

Esta es la cuarta práctica de la serie, y la última antes del repaso. No trae ideas nuevas. Trae una pregunta que ya conoces, por qué subieron las devoluciones de la tienda en octubre, y todas las piezas que hemos ido construyendo para contestarla, ahora juntas y funcionando a la vez.

El ejercicio tiene cinco pasos, y cada uno tiene dos mitades: construir y comprobar. Delegar en varios subagentes con el encargo escrito. Lanzarlos a la vez y medir cuánto se gana. Hacer que cada hallazgo viaje con su fuente. Provocar que una fuente se caiga. Y meter dos fuentes que no cuadran. Los capítulos de hoy son esos cinco pasos, en ese orden.

Cada paso remite a un vídeo. El reparto por fuentes es del vídeo dos. Cómo lanzar y qué poner en el encargo, del tres. Qué herramientas le tocan a cada uno, del nueve. Los errores que suben al coordinador, del veintitrés. Y la procedencia, con los dos desacuerdos, del veinticinco. Aquí no los vuelvo a explicar: los aplicamos, y te digo dónde mirar si algo no te suena.

La demo es un proyecto completo. Casi todo se ha copiado de las demos de esos vídeos, adaptado donde hacía falta para que encaje, y cada fichero empieza con una línea que dice de dónde sale y qué ha cambiado. Del nueve no copiamos código: aplicamos su reparto de herramientas. Los datos están en una sola carpeta: los de la tienda del vídeo dos, más las entradas en almacén y la ficha del proveedor del veinticinco.

Hay tres programas. Dos se ejecutan en local y no llaman a ningún modelo: el ensayo, que recorre la investigación entera con lo que haría el modelo escrito a mano, y el de latencia, con esperas simuladas. De ahí salen todas las cifras que vas a oír. El tercero, el coordinador, sí llama al modelo, y no lo hemos ejecutado contra Claude. Cuando lo cuente, es lo que se espera que pase, no lo que hemos visto.

**2 · Paso uno: delegar con el encargo escrito**

Empezamos por el reparto, que es el del vídeo dos: un subagente por fuente. Soporte lee los tickets. Logística mira los envíos y las devoluciones que entran en el almacén. Reseñas lee lo que opinan los clientes. Y tallas cuenta las devoluciones por producto y talla, y lee la ficha técnica del proveedor. Encima de los cuatro, un sintetizador que escribe el informe.

Cada uno es una agent definition, como en el vídeo tres: una descripción que le dice al coordinador cuándo usarlo, un prompt y su lista de herramientas. Los cuatro de fuente comparten el mismo prompt, corto: llama una vez a cada herramienta tuya, no repitas la que falle, y devuelve su JSON tal cual, sin quitar campos.

Las herramientas son las del vídeo nueve aplicadas a esta investigación: cada papel, solo las suyas, y acotadas al trabajo. Soporte no tiene una herramienta para leer cualquier fichero: tiene leer tickets, que pide un mes y nada más. Todas van en un servidor de la tienda que corre dentro del propio programa, y por eso su nombre completo empieza por mcp y tienda.

Hay dos herramientas más, cobertura y unir hallazgos, que solo usa el coordinador. A los subagentes de fuente se las quitamos dos veces: no están en su lista, y además van en su lista de prohibidas. Así, si mañana alguien amplía las herramientas de un subagente, esas dos siguen fuera.

Al sintetizador le damos una lista de herramientas vacía, como en los vídeos dos y tres. La idea es que solo sepa lo que le llega en el encargo y no pueda ir a leer los datos por su cuenta. Qué hace exactamente una lista vacía no lo hemos leído en la documentación: es una de las cosas que hay que mirar al ejecutar el coordinador.

Ahora, cómo lanza el coordinador. Lo vimos en el tres, y lo repito con fecha porque aquí la guía y la documentación no coinciden. La guía llama Task a la herramienta de lanzar subagentes. A noviembre de dos mil veintiséis se llama Agent, y Task es un alias que todavía sale en la lista de herramientas del mensaje de arranque. Nuestro código acepta los dos nombres.

Y el permiso. No hace falta poner Agent en allowed tools para que el coordinador delegue: allowed tools solo preaprueba, y Agent no pide aprobación. La ponemos porque así lo hacen los ejemplos de la documentación y deja claro qué esperamos. La otra entrada preaprueba las herramientas de la tienda, que son las que usan los subagentes. Si un subagente propio aprovecha esa preaprobación del coordinador no lo hemos leído: es otra cosa que mirar al ejecutar.

Lo que no se hereda. Un subagente arranca con su prompt, sus herramientas y el texto del encargo, sin la conversación del coordinador. Hay una excepción, y conviene no olvidarla: el fork, un subagente que copia la conversación entera. A noviembre de dos mil veintiséis, Claude puede lanzarlo sin que configures nada. Por eso la demo lo prohíbe con una regla en disallowed tools.

Tampoco es verdad que todo pase siempre por el coordinador. Por defecto, un subagente puede lanzar los suyos, hasta tres capas por debajo, y un subagente con la herramienta send message puede escribir a otros agentes. Para que nuestra estrella sea pura, como en el vídeo dos, fijamos la profundidad en uno y no le damos esa herramienta a nadie.

Con eso, lo único que le llega a cada subagente de la investigación es lo que el coordinador escribe en su encargo. Ese texto no lo escribes tú: lo escribe el modelo. Lo que tú controlas es el prompt del coordinador, y el nuestro, que sale del vídeo tres, le dice qué tiene que llevar cada encargo: la pregunta, el mes, qué buscar en su fuente y que devuelva el JSON tal cual.

Y ahora la mitad de comprobar. Si el encargo es lo único que viaja, se puede revisar. Revisar encargo es una comprobación de mínimos: mira si el texto trae el mes y el formato de vuelta y, en el caso del sintetizador, el mes y las fichas con su fuente. No dice si el encargo es bueno. Dice si le falta algo que el subagente no tiene otra forma de saber.

En el ensayo la probamos con dos encargos escritos a mano. Uno trae la pregunta, el mes, qué buscar y que devuelva el JSON: no le falta nada. El otro dice: mira los tickets de lo que hablábamos. Para el coordinador tiene sentido, porque él sí sabe de qué hablaban. Para el subagente no, y la comprobación lo dice: le faltan el mes y el formato.

El coordinador hace lo mismo con los encargos de verdad. Cada vez que lanza un subagente, el programa lee el encargo del bloque tool use y lo pasa por la misma comprobación. Al ejecutarlo, hay que mirar esas líneas: si alguna dice que falta el mes, el problema está en el prompt del coordinador, no en el subagente.

**3 · Paso dos: los cuatro a la vez**

Los cuatro subagentes de fuente no dependen unos de otros. Las devoluciones no necesitan los tickets para contarse, ni las reseñas el almacén. Así que no tiene sentido que esperen en fila. La forma de lanzarlos a la vez, la que pide la guía, es que el coordinador escriba los cuatro lanzamientos en la misma respuesta.

Y eso se pide en su prompt. El nuestro dice que los cuatro de fuente no dependen entre sí, que los lance en la misma respuesta y que espere sus cuatro informes antes de seguir. La API lo permite: por defecto, una sola respuesta puede traer varias llamadas a herramientas.

Lo de esperar tiene su porqué, y es lo que ha cambiado. A noviembre de dos mil veintiséis, un subagente que lanza el agente principal arranca por defecto en segundo plano. La llamada a Agent devuelve un estado async launched y el informe llega en un turno posterior. Cuando el paso siguiente necesita el informe, Claude espera, y el estado es completed. Así que hoy el paralelo tiene dos piezas: varios lanzamientos en una respuesta, y que corran en segundo plano.

¿Cómo se comprueba? De dos maneras. La primera viene del vídeo tres: el programa se queda con los mensajes del propio coordinador, los que no tienen parent tool use id, agrupa los lanzamientos por respuesta y los cuenta. Lo que esperamos ver es una respuesta con cuatro lanzamientos y otra posterior con el sintetizador.

La segunda es nueva. Dos hooks, uno cuando arranca un subagente y otro cuando para, apuntan la hora de cada uno con un reloj del programa. Al final se imprime una línea de tiempo y se mira si los cuatro de fuente se solaparon: si el último en arrancar arrancó antes de que parara el primero. Si salen en fila, el coordinador fue en serie, aunque el prompt le pidiera otra cosa.

Falta medir cuánto se gana, y aquí hay que ser honestos. No tenemos una medida hecha con un modelo. Lo que tenemos es el programa de latencia, en local, con cuatro esperas simuladas, una por fuente: cuatro segundos para soporte, tres para logística, cinco para reseñas y dos para tallas. Son esperas inventadas, no tiempos de ningún servicio ni de ningún modelo.

Primero las ejecuta una detrás de otra, y después las cuatro a la vez, con asyncio gather. En serie, el tiempo es la suma: catorce segundos simulados. A la vez, es lo que tarda la más lenta, la de reseñas: cinco. Esa es la forma de la mejora, y es la que describe la documentación de subagentes: las tareas independientes acaban en lo que tarda la más lenta, no en la suma de todas.

Con un modelo de verdad no será tan limpio. Cada subagente tarda lo que tarda, el coordinador también piensa, y hay un tope: por defecto, veinte subagentes a la vez. Por eso la línea de tiempo del coordinador imprime también lo que sumarían uno tras otro y lo que tardaron de verdad. Esa cifra sí será una medida, pero solo la tendrás cuando lo ejecutes tú.

**4 · Paso tres: cada hallazgo con su fuente**

Tercer paso: lo que devuelve cada subagente. Si devuelve un párrafo, la fuente se pierde en cuanto alguien lo resume. Por eso cada hallazgo viaja como una ficha, la del vídeo veinticinco, que amplía la del tres. El contenido va por un lado: qué dato es, su valor y la afirmación. Y los metadatos, por otro: el fichero de donde sale, el extracto, la fecha y el método.

Una cosa importante: este formato es nuestro. No es una función de la plataforma. La API sí trae citas, que atan cada afirmación de una respuesta a los pasajes de los documentos que mandas en esa misma petición. Pero que sobrevivan al paso de un agente a otro no lo hemos leído. Y, a noviembre de dos mil veintiséis, las citas no se pueden combinar con la salida estructurada: la API devuelve un error.

En esta práctica hay una decisión que ayuda mucho: las fichas no las escribe el modelo, las escribe el código de cada herramienta. Cuando soporte lee los tickets, la herramienta hace una ficha por cada queja de talla, con el identificador del ticket en la afirmación y su texto tal cual en el extracto. El subagente solo tiene que devolverlas sin tocarlas.

Las cifras también llevan ficha. Tallas no dice veintinueve a secas: dice que en octubre se pidieron veintinueve devoluciones, contadas en el fichero de devoluciones, por fecha de solicitud, con el día en que se contó. Y que dieciséis son de la zapatilla Trail Sierra: nueve de la cuarenta y dos y siete de la cuarenta y tres.

Con los informes en la mano, toca juntar. La función unir, del vídeo veinticinco, no resume ni elige: pone todas las fichas en una lista y apunta qué fuente trajo cada una. En el ensayo entran once fichas y salen once: cuatro de tickets, dos de reseñas, tres de devoluciones, una del almacén y una del proveedor. Ninguna está incompleta, y todas las citas están tal cual en su fichero.

Ahora, el sintetizador. Recibe en su encargo las fichas completas, sin resumir, que es lo que pide el prompt del coordinador. Su propio prompt le dice que escriba tres secciones, establecido, discutido y cobertura, y que cada afirmación lleve detrás su fuente, su fecha y su método. Esa es la parte de construir. La de comprobar es la que más se olvida.

Para comprobarlo, el programa recoge el texto final del sintetizador con el hook de cuando para, y lo pasa por comprobar síntesis. Esa función mira cuatro cosas: que cite todos los ficheros de los que salen fichas, que estén todos los valores de cada dato discutido, que diga los huecos de la cobertura y que tenga las secciones de establecido y discutido.

En el ensayo la probamos con dos textos. El informe que monta el código pasa sin problemas. Y el resumen del vídeo veinticinco, el que decía que las devoluciones subieron hasta unas veinticinco o treinta por una zapatilla que talla pequeño, da doce problemas: no cita ninguno de los cinco ficheros, le faltan tres de los cuatro valores en discusión, los dos huecos y las dos secciones. Solo trae uno, que talla pequeño. Suena bien, y no se puede comprobar nada.

Fíjate en que esta comprobación no fuerza nada: solo avisa. Si el sintetizador pierde una fuente, el informe sale igual, pero tu programa lo dice. Al ejecutar el coordinador, esa es la línea que hay que mirar: problemas de la síntesis. Si sale ninguno, sabes que el texto nombra todas las fuentes, los valores en discusión y los huecos. No prueba que cada afirmación lleve su fuente correcta: eso lo sigue mirando una persona. Si sale algo, sabes qué se perdió.

**5 · Paso cuatro: una fuente que se cae**

Cuarto paso: provocar un fallo. Los servicios de la demo son los falsos del vídeo veintitrés, con sus averías controladas. El de reseñas responde la primera página y se cuelga en la segunda. El de tickets se corta a mitad de la primera lectura. Y el registro de envíos funciona, pero no encuentra ningún envío perdido ni dañado.

Lo pasajero se arregla dentro del subagente, sin molestar a nadie, como vimos en el veintitrés. Los tickets se cortan, la herramienta reintenta una vez, sigue donde se quedó y termina: doce tickets leídos, cuatro con quejas de talla. El coordinador ni se entera de que hubo un corte, y no tiene por qué.

Las reseñas no se arreglan. La herramienta reintenta dos veces, llega al tope de tres intentos y se rinde. Y aquí está la mitad de comprobar de este paso: el coordinador no recibe un fallo genérico. Recibe un informe de error con cuatro campos, que son nuestros, del vídeo veintitrés, no de la documentación: el tipo, qué se intentó, lo que se leyó antes del fallo y las alternativas.

En concreto: tipo acceso, porque se agotó el tiempo esperando una página. Se intentó la consulta de las reseñas de octubre, tres veces, y se leyeron dos. Esas dos llegan como parciales, y ahora son fichas, con su extracto y su fecha: las dos son de la Trail Sierra y las dos se quejan de la talla. Y hay dos alternativas: buscar las quejas de talla en los tickets, o reintentar más tarde.

Ese informe viaja como JSON dentro del resultado de la herramienta, y solo el error lleva la marca is error. El registro de envíos devuelve otra cosa: sin hallazgos, con treinta envíos revisados. No es un error. Es un vacío válido: miró y no había nada. Si lo marcaras como error, o si las reseñas devolvieran una lista vacía, el coordinador ya no podría distinguir entre no pude mirar y miré y no había.

El coordinador decide con el informe delante, según las instrucciones del veintitrés que lleva en su prompt: ante un error, no pares ni descartes lo demás. En el ensayo, la decisión ante reseñas es seguir sin ellas, anotar el hueco con las dos fichas leídas y proponer la primera alternativa. Las otras fuentes no se pierden: abortar por una rama caída tiraría todo lo que ya había llegado.

El hueco queda escrito en la tabla de cobertura, que calcula una herramienta del coordinador con lo que ha llegado. La talla está bien apoyada por devoluciones, con una ficha, la de las dieciséis, y por tickets, con cuatro, y dice que las reseñas no están disponibles. El transporte está comprobado, sin casos en treinta envíos. Y la opinión de los clientes es un hueco, porque solo la daban las reseñas.

¿Y las dos reseñas que sí se leyeron? Entran en la unión, pero marcadas: en el informe final, cada una lleva detrás la nota parcial, su fuente falló. Son un indicio que no hay por qué tirar, y a la vez quien lea sabe que esa fuente no se leyó entera. Es la otra mitad del paso: seguir con lo parcial y que el informe lo diga.

Un contraste con fecha. Lo que hemos montado es un error de herramienta, dentro del subagente. Si lo que corta al subagente es un error de la propia API, como un límite de peticiones, a noviembre de dos mil veintiséis Claude Code no le da al padre un informe con nuestros cuatro campos. En primer plano, le pasa la salida parcial con una nota de que no terminó. En segundo plano, lo marca como fallido y le da su última salida.

**6 · Paso cinco: dos fuentes que no cuadran**

Último paso: fuentes que no cuadran. Al unir las fichas, la función conflictos busca datos con más de un valor. En el ensayo salen dos, los mismos del vídeo veinticinco. Pero ahora, con la caída de las reseñas, uno de ellos ha cambiado, y eso es justo lo interesante de hacerlo todo junto.

El primero: las devoluciones de octubre. Tallas dice veintinueve; logística, veinticuatro. Las dos fuentes son de la propia tienda y las dos son fiables. Pero las fichas no dicen lo mismo del método: una cuenta por fecha de solicitud y la otra por fecha de entrada en almacén. No se contradicen. Miden momentos distintos de las mismas devoluciones.

Y se puede contar. Siete devoluciones pedidas en septiembre entran en el almacén en octubre, y doce pedidas en octubre entran en noviembre. Veintinueve, menos doce, más siete: veinticuatro. Las dos cifras son correctas, y solo se ve porque cada ficha trae su método y su fecha.

El segundo es un desacuerdo de verdad: la horma de la Trail Sierra. La ficha del proveedor dice horma normal, pide tu número habitual. Del otro lado hay seis fichas que dicen que talla pequeño: los cuatro tickets y las dos reseñas parciales. En el vídeo veinticinco eran cuatro fichas de clientes, porque las reseñas se leían enteras. Aquí falta la reseña que no llegó, y las dos que hay van marcadas.

Lo que no se hace es elegir a dedo. Ni quedarse con el proveedor porque es la ficha técnica, ni con los clientes porque son más. El sistema no resuelve el conflicto: lo anota, con los dos valores y la fuente de cada uno, y decide el coordinador. Su prompt le da tres salidas, las del veinticinco: explicar la diferencia, presentar las dos o pedir más datos.

En el ensayo, las decisiones van escritas a mano, porque son las que esperamos del modelo, no las que hemos visto. Con las devoluciones, explicar la diferencia: las dos valen. Con la horma, presentar las dos y preguntar al proveedor, porque falta medirla. En el coordinador, esa decisión la toma el modelo después de llamar a unir hallazgos, que le devuelve las fichas y los conflictos ya anotados por el código.

Y el informe lo separa. En establecido quedan dos cosas: que en septiembre se pidieron doce devoluciones y que dieciséis de las de octubre son de la Trail Sierra, cada una con su fuente. En discutido, cada conflicto con la decisión del coordinador y, debajo, cada valor con todas sus fichas. Y al final, la cobertura con sus huecos, copiada tal cual.

Fíjate en lo que no dice. No dice que en octubre hubo veintinueve devoluciones, ni veinticuatro, ni unas veinticinco o treinta. Dice las dos cifras, cada una con su método. Y comprobar síntesis cierra el paso: si el texto del sintetizador pierde uno de los dos valores de un dato discutido, el programa lo marca. Es la última comprobación del ejercicio.

**7 · Repaso y práctica**

Tres ideas para llevarte. La primera: en un sistema con varios agentes, lo que viaja es lo único que existe. El encargo es todo lo que sabe un subagente, y las fichas son todo lo que sabe la síntesis. Por eso los dos se pueden revisar en código, y conviene hacerlo.

La segunda: cada fallo tiene su sitio. Lo pasajero se arregla dentro del subagente. Lo que no se arregla sube con lo intentado, lo leído y las alternativas. Un vacío válido no es un error. Y el informe dice lo que no se pudo mirar, en vez de rellenarlo.

La tercera: dos cifras distintas no siempre se contradicen. Antes de anotar un conflicto, mira la fecha y el método de cada una. Y cuando sí se contradicen, el informe deja las dos con su fuente, y decide quien tiene la visión de conjunto: el coordinador, no quien escribe la síntesis.

Tres preguntas de repaso. Una: el coordinador lanza los cuatro subagentes en dos respuestas, de dos en dos. ¿Qué miras en tu programa para darte cuenta, y qué cambias? Dos: la herramienta de envíos no encuentra nada. ¿Cómo sabe el coordinador si es que no hay casos o que no pudo mirar? Tres: mañana el servicio de reseñas vuelve y se leen todas. ¿Qué cambia en la cobertura y en el conflicto de la horma?

La práctica para casa. Ejecuta el ensayo y comprueba que te salen las mismas cifras. Después rompe cosas a propósito. Haz que el servicio de tickets se corte tres veces, para que también falle, y mira qué pasa con la talla en la cobertura. Quita del prompt del coordinador la línea que pide el mes en cada encargo, ejecuta el coordinador y mira qué dice la revisión de encargos. Y si la investigación se te queda a medias, decide si reanudarla o empezar de nuevo con un resumen, como en el vídeo seis.

Y con esto terminan las prácticas. En el vídeo treinta hacemos el repaso: los seis escenarios del examen contados con la tienda, qué decisiones de la serie pide cada uno, y preguntas para comprobar que las tienes.

</details>

