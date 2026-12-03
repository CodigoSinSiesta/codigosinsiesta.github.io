---
title: "Vídeo 02 · Coordinador y subagentes"
description: "Cómo se reparte una investigación entre un coordinador y varios subagentes: por qué todo pasa por el centro, qué ve cada subagente, a quién llamar, cómo repartir sin solapes y cómo cubrir los huecos que deja la síntesis."
ruta: "claude-certified-architect"
orden: 2
duracion: "15 min"
video: "02-coordinador-y-subagentes.mp4"
subtitulos: "/subtitulos/claude-certified-architect/02-coordinador-y-subagentes.es.vtt"
---

Cómo se reparte una investigación entre un coordinador y varios subagentes: por qué todo pasa por el centro, qué ve cada subagente, a quién llamar, cómo repartir sin solapes y cómo cubrir los huecos que deja la síntesis.

<p class="guia__nota">Dura 15 min. Los títulos de cada capítulo saltan a ese punto del vídeo.</p>

> **Sobre la demo:** `reparto.py` se ha ejecutado en local, sin API; de ahí salen las cifras y el hueco de «producto y talla». `coordinador.py` no se ha ejecutado contra Claude: el recorrido de dos rondas es el que se espera, no una salida observada. Los datos de la tienda son inventados.

## Resumen por capítulos

### 1 · Una pregunta demasiado grande

<p><button type="button" class="ir-a" data-t="19">▶ Ir a 0:19</button></p>

- En el vídeo 01 escribimos un agente: un bucle que llama al modelo, ejecuta las herramientas que pide y para cuando el modelo termina. Resuelve muy bien una tarea. El problema llega cuando la tarea es una investigación entera.
- **La pregunta de hoy:** ¿por qué subieron las devoluciones de la tienda el último mes? Para contestarla hay que leer los tickets de soporte, los envíos, las reseñas y las propias devoluciones. Cada fuente tiene su forma y su volumen, y casi todo lo que se lee no acaba en la respuesta.
- **Un solo agente se llena de ruido:** su conversación acumula tickets, filas de envíos y reseñas que ya no necesita, y piensa en la causa con todo eso delante. La idea es repartir: un agente que coordina y varios **subagentes** (agentes a los que el coordinador encarga una parte) que investigan, cada uno en lo suyo.
- **Repartir no es gratis.** Cada subagente hace sus propias llamadas y gasta lo suyo, y el coordinador tiene que leer todo lo que le devuelven. Más agentes no significa mejor respuesta: significa más piezas que diseñar bien.
- **Hoy:** la forma del sistema (una estrella), qué ve cada subagente, a quién llama el coordinador, cómo reparte sin que nadie haga el trabajo de otro y qué hace cuando la síntesis se deja algo.

### 2 · La estrella

<p><button type="button" class="ir-a" data-t="110">▶ Ir a 1:50</button></p>

- **Topología en estrella:** el coordinador en el centro y los subagentes alrededor. Cada subagente recibe su encargo del coordinador y le devuelve su informe. Los subagentes no hablan entre sí: si logística encuentra algo que le interesa a reseñas, lo cuenta en su informe y el coordinador decide si se lo pasa y cómo.
- **Por qué todo pasa por el centro, tres razones:**
  1. **Lo puedes ver.** En ese sitio registras qué se encargó, a quién y qué volvió. En la demo, tu programa anota cada informe en cuanto un subagente termina, con un **hook** `SubagentStop` (una función tuya que el Agent SDK, la biblioteca que trae hecho el bucle de un agente, llama cuando un subagente acaba; los hooks se ven a fondo en el vídeo 04).
  2. **Los errores se tratan igual.** Un subagente que falla, que devuelve un informe vacío o que no llega a lanzarse deja lo mismo: una parte sin cubrir, que se vuelve a encargar. Ningún fallo se queda perdido entre dos subagentes.
  3. **Controlas la información.** El coordinador decide qué contexto le da a cada uno y qué parte de cada informe pasa a los demás. Lo que no circula no se puede filtrar ni mezclar por error.
- **La guía frente a la documentación.** Así lo plantea la guía de la certificación, y es la base. Pero a noviembre de 2026 la documentación de Claude Code y del Agent SDK dibuja una estrella con excepciones, y algunas vienen activas por defecto:

| Excepción | Qué pasa | Cómo se apaga |
|---|---|---|
| Subagentes que lanzan subagentes | Por defecto, hasta tres capas por debajo de la conversación principal: ya no es una estrella, es un árbol. En el Agent SDK, un subagente anidado en segundo plano informa directamente a la conversación principal si sobrevive al que lo lanzó | Limitar el anidado a una capa (`CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH=1`) |
| Mensajes entre agentes | Un subagente con la herramienta `SendMessage` arranca con la lista de los otros agentes con nombre de la sesión y puede escribirles | No darle esa herramienta |
| Forks | Un subagente que hereda la conversación entera (capítulo 3) | Prohibirlos (`disallowed_tools=["Agent(fork)"]`) |

- La demo pide la estrella pura con esas tres opciones. Cómo se escribe cada una, en el vídeo 03.

### 3 · Cada subagente, su propia conversación

<p><button type="button" class="ir-a" data-t="265">▶ Ir a 4:25</button></p>

- **Empieza de cero.** Cada subagente trabaja en su propia conversación. No hereda el historial del coordinador, ni los resultados de las herramientas que el coordinador ya usó, ni su prompt de sistema.
- **Pero no arranca vacío:** lleva sus propias instrucciones (las que escribiste al definirlo), los ficheros de instrucciones del proyecto como `CLAUDE.md` si se cargan, y el **encargo** que le escribe el coordinador. Ese encargo es lo único que pasa de uno a otro.
- *Con la tienda:* si el coordinador ha leído que el problema empezó a mitad de octubre, el subagente de soporte no lo sabe salvo que vaya escrito en su encargo. Es la regla de la API del vídeo 01 un nivel más arriba: lo que no está en el encargo, para el subagente no existe.
- **A la vuelta**, las llamadas a herramientas del subagente y todo lo que ha leído se quedan en su conversación. Al coordinador solo le llega el mensaje final. Esa es la ventaja: el subagente se lee todos los tickets del mes y el coordinador recibe el resumen.
- **Aviso de la documentación:** si lanzas muchos subagentes y cada uno devuelve un informe largo, la conversación del coordinador se llena igual. Por eso en la demo cada subagente lee solo su fichero y devuelve un informe breve, con cifras y ejemplos.
- **El sintetizador**, en la demo, no tiene herramientas para leer datos: solo sabe lo que el coordinador le cuenta en su encargo, es decir, los informes de los demás. Si el coordinador se deja uno fuera, no se entera. Por eso el centro de la estrella importa tanto.
- **El fork, la excepción.** A noviembre de 2026 existe un subagente que, en vez de empezar de cero, copia la conversación entera de quien lo lanza, con el mismo prompt de sistema y las mismas herramientas. En Claude Code y en el Agent SDK, Claude puede lanzarlo sin que configures nada.

| | Fork | Subagente normal |
|---|---|---|
| Para qué | Cuando cualquier otro necesitaría demasiado contexto para ser útil, o para probar varios enfoques desde el mismo punto | Un trabajo cerrado, con su encargo |
| Caché de prompts | Comparte la del padre: más barato si necesita el mismo contexto | La suya |
| ¿Aísla? | No: ve todo lo que vio quien lo lanzó | Sí: solo ve su encargo |

- **La regla de la guía sigue siendo la base:** un subagente normal no hereda nada que no le pases, y el fork es la excepción explícita. Si tu diseño depende de que un subagente no vea ciertas cosas, prohíbe los forks, como en la demo.

### 4 · A quién llamar y cómo repartir

<p><button type="button" class="ir-a" data-t="422">▶ Ir a 7:02</button></p>

- **Qué hace un coordinador, en cuatro verbos:** descompone la pregunta, delega cada parte, reúne lo que vuelve y decide. Y la primera decisión es a quién llamar: no a todos, solo a los que esta petición necesita.
- *En la demo* (`elegir()`, ejecutado en local): un pedido concreto, solo logística; una opinión sobre la mochila, solo reseñas; el porqué de las devoluciones, soporte, logística y reseñas; un saludo, nadie. Ninguna regla lanza a todos.
- **Dos capas que se combinan.** Tu código acota qué subagentes tiene disponibles el coordinador en cada petición. Dentro de eso decide el modelo, leyendo la descripción (`description`) de cada subagente. Por eso la descripción tiene que decir cuándo usarlo, no solo qué es. Así una pregunta sencilla no puede movilizar a todo el equipo.
- **Lo que avisa hoy la documentación** (noviembre de 2026): la guía de prompts dice que los modelos recientes delegan en subagentes con mucha facilidad, a veces cuando bastaba una búsqueda directa. Recomienda delegar solo trabajo grande y de verdad independiente, y usar uno si uno basta.
- **Topes que no dependen del modelo:** cuántas capas (`CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`), cuántos a la vez (`CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`) y cuánto puede gastar la consulta entera (`max_budget_usd`). Son redes de seguridad, como el tope de vueltas del vídeo 01: el buen diseño no llega a tocarlas.
- **Repartir sin solapes.** Si soporte y reseñas leen las mismas quejas, pagas dos veces, y el sintetizador recibe la misma causa contada de dos maneras, que parece el doble de importante de lo que es.
- **La forma más limpia es repartir por tipo de fuente o por subtema, sin cruces.** En la demo, cada subagente lee un fichero distinto y responde de un criterio distinto:

| Subagente | Lee | Responde de |
|---|---|---|
| Soporte | Los tickets de soporte | La atención |
| Logística | Los envíos | Los envíos |
| Reseñas | Las reseñas | La opinión |
| Tallas | Las devoluciones | Producto y talla |

- **El reparto se comprueba sin llamar a ningún modelo:** `solapes()` cuenta cuántos dueños tiene cada fuente y cada criterio. Si alguno tiene dos, hay un solape. En la tienda no hay ninguno. Es barato y se hace antes de gastar nada.

### 5 · El hueco y el bucle de refinamiento

<p><button type="button" class="ir-a" data-t="580">▶ Ir a 9:40</button></p>

- **El fallo contrario, el que señala la guía: descomponer demasiado estrecho.** Cada parte está bien hecha y, aun así, el reparto deja fuera un trozo del tema. Nadie se equivoca en lo suyo: el error está en lo que no era de nadie.
- *En la tienda:* la regla para los porqués lanza soporte, logística y reseñas. Parece razonable, pero nadie cuenta las devoluciones por producto y por talla.
- **Los datos (inventados):** 12 devoluciones en septiembre y 29 en octubre. De esas 29, 16 son de una misma zapatilla en dos tallas (9 de la 42 y 7 de la 43); las demás se quedan como siempre, en 13.
- **Lo que se espera de la primera ronda:** una síntesis que suena bien (algún envío tarde, quejas en los tickets, alguna reseña que dice que la zapatilla talla pequeño). Todo cierto, y la causa principal sin medir, porque nadie ha contado las devoluciones.
- **Criterios de éxito:** una lista que escribes antes de empezar y contra la que el coordinador evalúa la síntesis. En la tienda son cuatro: envíos, atención, opinión, y producto y talla. Lo que se comprueba sin leer frases lo hace tu código: un criterio está cubierto si ha vuelto, con contenido, el informe del subagente que responde de él.
- **El bucle de refinamiento.** Tras la primera ronda falta «producto y talla». El coordinador no repite toda la investigación: vuelve a delegar solo el hueco, con un encargo concreto, en el subagente que lo cubre (tallas), y le pasa al sintetizador la síntesis anterior junto con el informe nuevo. Después vuelve a evaluar:
  - Si ya no falta nada, para.
  - Si sigue faltando algo, otra ronda, con un tope de rondas como red de seguridad.
  - Si ningún subagente cubre un criterio, no insiste: para y te lo enseña, porque te falta una fuente, no otra vuelta.
- **Un informe que no llega cuenta como hueco**, falle el subagente, devuelva un informe vacío o no se lance. Todos los casos acaban en el mismo sitio: es la segunda razón de la estrella, funcionando.
- **Compruébalo antes y después:** antes, sobre el reparto que diseñaste (te habría avisado de que nadie respondía de las tallas); después, sobre lo que de verdad volvió.
- **Contraste con la documentación** (noviembre de 2026): las páginas leídas hablan poco de descomponer demasiado estrecho y mucho de lo contrario, delegar de más. Las dos cosas son ciertas: un reparto pobre deja huecos; uno inflado multiplica el coste y el tiempo. El bucle de refinamiento te deja empezar sin inflar y cubrir solo lo que falte.
- **No es pedirle al modelo que se revise.** La guía de prompts de uno de los modelos recientes desaconseja instrucciones del tipo «repasa tu respuesta» y usar subagentes para verificar el propio trabajo, porque ya se revisan solos y se paga de más. Aquí es tu código el que comprueba unos criterios fijos y delega solo lo que falta.
- **El patrón tiene respaldo:** la documentación llama autocorrección al encadenado más común (un borrador, una revisión contra criterios y una mejora). Y Claude Code aconseja dejar el ir y volver en la conversación principal, que aquí es el coordinador, mientras cada subagente hace un trabajo cerrado y devuelve un resumen.

### 6 · Repaso y práctica

<p><button type="button" class="ir-a" data-t="807">▶ Ir a 13:27</button></p>

- **Cuatro ideas para llevarte:**
  - Todo pasa por el coordinador: eso te da visibilidad, un solo trato para los errores y control de lo que circula.
  - Un subagente solo sabe lo que le encargas.
  - El coordinador elige a quién llamar según la petición, y reparte sin solapes.
  - Los huecos se buscan contra criterios escritos y se cubren delegando solo lo que falta.
- **Tres preguntas para comprobar que lo tienes:**
  1. El coordinador sabe que el problema empezó a mitad de octubre: ¿cómo se entera el subagente de soporte?
  2. El subagente de reseñas falla y no devuelve nada: ¿qué hace tu coordinador en la ronda siguiente?
  3. ¿Cuándo usarías un fork en vez de un subagente normal, y qué pierdes al hacerlo?
- **Práctica:** ejecuta en local `reparto.py` y añade un quinto criterio, por ejemplo los reembolsos. Mira qué hueco aparece y qué subagente tendrías que crear para cubrirlo sin pisar a los demás. Después, añade la comprobación del reparto antes de la primera ronda.
- **Próximo vídeo:** bajamos al código: cómo se lanzan los subagentes y qué contexto conviene pasarles en cada encargo.

## Código y comandos

El código de las ventanas de terminal del vídeo, reunido por fichero. `reparto.py` se ejecuta en local, sin API; `coordinador.py` usa el Agent SDK (paquete `claude-agent-sdk`) y no se ha ejecutado contra Claude.

### reparto.py · criterios, reparto y reglas

```python
# Lo que tiene que cubrir un porqué de las devoluciones: nuestros criterios de éxito.
CRITERIOS = ["envíos", "atención", "opinión", "producto y talla"]

# Reparto por tipo de fuente: cada subagente lee un fichero y responde de un criterio.
SUBAGENTES = {
    "soporte": {"fuente": "tickets.json", "cubre": ["atención"],
                "cuando": "Quejas y dudas de los clientes en los tickets de soporte."},
    "logistica": {"fuente": "envios.json", "cubre": ["envíos"],
                  "cuando": "Plazos, transportistas e incidencias de los envíos."},
    "resenas": {"fuente": "resenas.json", "cubre": ["opinión"],
                "cuando": "Lo que opinan los clientes de cada producto en las reseñas."},
    "tallas": {"fuente": "devoluciones.json", "cubre": ["producto y talla"],
               "cuando": "Devoluciones contadas por producto, talla y motivo."},
}

# Qué subagentes lanza cada tipo de petición. Ninguna regla los lanza todos.
REGLAS = [
    ("un pedido concreto", ("pedido ",), ["logistica"]),
    ("una opinión", ("opinan", "reseña"), ["resenas"]),
    ("un porqué", ("por qué",), ["soporte", "logistica", "resenas"]),
]
```

- `"cuando"`: será la `description` de cada subagente; dice cuándo usarlo.
- La regla de los porqués no incluye `tallas`: de ahí sale el hueco del capítulo 5.

### reparto.py · elegir, solapes, huecos y a quién volver a delegar

```python
def elegir(peticion: str) -> list[str]:
    """Subagentes para esta petición. Sin regla que encaje, el coordinador responde solo."""
    texto = peticion.lower()
    for _tipo, claves, nombres in REGLAS:
        if any(clave in texto for clave in claves):
            return nombres
    return []


def solapes() -> list[str]:
    """Fuentes o criterios con más de un dueño. Vacío: nadie duplica el trabajo de otro."""
    cuenta = Counter(s["fuente"] for s in SUBAGENTES.values())
    cuenta.update(c for s in SUBAGENTES.values() for c in s["cubre"])
    return [cosa for cosa, veces in cuenta.items() if veces > 1]


def huecos(informes: list[str]) -> list[str]:
    """Criterios que no cubre ningún subagente de los que han devuelto informe."""
    cubiertos = {c for nombre in informes for c in SUBAGENTES[nombre]["cubre"]}
    return [c for c in CRITERIOS if c not in cubiertos]


def para_huecos(faltan: list[str]) -> list[str]:
    """Los subagentes que cubren justo esos criterios, y ninguno más."""
    return [n for n, s in SUBAGENTES.items() if set(s["cubre"]) & set(faltan)]
```

- `solapes()`: dos dueños para una fuente o un criterio es un solape.
- `huecos()`: un criterio está cubierto si ha vuelto el informe de su subagente. Se puede llamar antes de lanzar nada, sobre el reparto, y después, sobre los informes.

### reparto.py · su salida (en local, sin API)

```text
python3 reparto.py
'¿Dónde está el pedido 2614?'                           -> ['logistica']
'¿Qué opinan los clientes de la Mochila Ruta 20?'       -> ['resenas']
'¿Por qué subieron las devoluciones el último mes?'     -> ['soporte', 'logistica', 'resenas']
'Hola, ¿a qué hora abrís?'                              -> sin subagentes
solapes: ninguno
huecos del reparto inicial: ['producto y talla']
se vuelve a delegar en: ['tallas']
huecos tras la segunda ronda: []
datos: {'por_mes': {'2026-09': 12, '2026-10': 29}, 'octubre_top': [(('Zapatilla Trail Sierra', '42'), 9), (('Zapatilla Trail Sierra', '43'), 7), (('Mochila Ruta 20', 'única'), 4)]}
```

La comprobación antes de lanzar nada ya avisa del hueco de `producto y talla`, y la segunda ronda lo cierra con `tallas`.

### coordinador.py · el prompt del coordinador y los subagentes

```python
MODELO = "…"  # el identificador del modelo que uses

COORDINADOR = (
    "Coordinas una investigación de la tienda. No lees los datos tú: delegas en tus "
    "subagentes y esperas sus informes. Lanza solo los que la pregunta necesite. "
    "Con los informes, pide la síntesis al subagente sintetizador y devuélvela tal cual."
)


def definicion(nombre: str) -> AgentDefinition:
    """Un subagente por fuente: lee solo su fichero y solo tiene la herramienta de leer."""
    s = SUBAGENTES[nombre]
    return AgentDefinition(
        description=s["cuando"],
        prompt=(f"Lees solo {DATOS / s['fuente']}. Devuelve un informe breve, con cifras "
                "y ejemplos sacados de ese fichero. No opines de lo que no está en él."),
        tools=["Read"],
        model="inherit",
    )


SINTETIZADOR = AgentDefinition(
    description="Une los informes que le pasa el coordinador en una sola explicación.",
    prompt=("Escribes la síntesis solo con los informes que vienen en tu encargo. "
            "Di qué causa pesa más, con sus cifras, y qué no sabes todavía."),
    tools=[],  # no lee datos: solo sabe lo que el coordinador le cuenta
    model="inherit",
)
```

- `COORDINADOR`: el prompt de sistema del coordinador. No lee datos: delega, espera los informes y pide la síntesis.
- Cada subagente lee solo su fichero, con la herramienta `Read`, y devuelve un informe breve.
- `tools=[]`: el sintetizador no lee datos; solo sabe lo que viene en su encargo.

### coordinador.py · las opciones: la estrella pura y el hook que anota

```python
def opciones(nombres: list[str], informes: dict[str, str]) -> ClaudeAgentOptions:
    async def anotar(entrada, _tool_use_id, _contexto):
        # Cada informe que vuelve pasa por aquí: lo vemos y, si trae algo, lo guardamos.
        texto = entrada.get("last_assistant_message") or ""
        if texto.strip():
            informes[entrada["agent_type"]] = texto
        return {}

    agentes = {n: definicion(n) for n in nombres} | {"sintetizador": SINTETIZADOR}
    return ClaudeAgentOptions(
        model=MODELO,
        system_prompt=COORDINADOR,
        agents=agentes,
        allowed_tools=["Read", "Agent"],
        disallowed_tools=["Agent(fork)"],  # sin forks: nadie hereda la conversación
        env={"CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH": "1",  # los subagentes no lanzan otros
             "CLAUDE_AGENT_SDK_DISABLE_BUILTIN_AGENTS": "1"},  # solo los nuestros
        hooks={"SubagentStop": [HookMatcher(hooks=[anotar])]},
        setting_sources=[],  # sin ajustes ni hooks del usuario
        cwd=Path(__file__).parent,
        max_budget_usd=2.0,
    )
```

- `anotar` y `SubagentStop`: cada informe con texto que vuelve queda anotado; uno vacío no cuenta.
- `disallowed_tools=["Agent(fork)"]` y `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH=1`: sin forks y una sola capa. Los subagentes no tienen `SendMessage`, así que tampoco se escriben entre ellos.
- `max_budget_usd`: tope de gasto, como red de seguridad.

### coordinador.py · el bucle de refinamiento

```python
PETICION = "¿Por qué subieron las devoluciones el último mes?"
MAX_RONDAS = 3  # red de seguridad, no la forma de parar


async def ronda(encargo: str, nombres: list[str]) -> tuple[str, dict[str, str]]:
    """Una vuelta del coordinador. Devuelve la síntesis y los informes que han llegado."""
    informes: dict[str, str] = {}
    sintesis = ""
    try:
        async for mensaje in query(prompt=encargo, options=opciones(nombres, informes)):
            if isinstance(mensaje, ResultMessage):
                sintesis = mensaje.result or ""
    except Exception as error:  # query() lanza después de entregar un resultado de error
        print(f"  la ronda terminó con un error: {error}")
    return informes.get("sintetizador") or sintesis, informes


async def main():
    nombres, encargo = elegir(PETICION), PETICION
    vistos: list[str] = []
    for numero in range(1, MAX_RONDAS + 1):
        print(f"Ronda {numero}: {nombres}")
        sintesis, informes = await ronda(encargo, nombres)
        # Un informe vacío o que no llega (error, no se lanzó) cuenta como sin cubrir.
        vistos += [n for n in informes if n in SUBAGENTES]
        faltan = huecos(vistos)
        print(f"  informes: {sorted(informes)} · sin cubrir: {faltan or 'nada'}")
        nombres = para_huecos(faltan)
        if not nombres:  # cubierto, o nadie tiene una fuente para lo que falta
            break
        encargo = (f"{PETICION}\n\nSíntesis anterior:\n{sintesis}\n\n"
                   f"Nadie ha mirado: {', '.join(faltan)}. "
                   "Delega solo eso y rehaz la síntesis con lo nuevo.")
    print(sintesis)
```

- `ronda()`: una vuelta del coordinador con los subagentes de esa ronda; devuelve la síntesis y los informes que ha anotado el hook.
- Cada ronda delega solo lo que falta y le pasa al sintetizador la síntesis anterior.
- `if not nombres`: para cuando todo está cubierto o cuando ningún subagente tiene una fuente para lo que falta.

## Fuentes

Documentación leída el 25 de noviembre de 2026:

- [Subagentes en el Agent SDK](https://code.claude.com/docs/en/agent-sdk/subagents): qué hereda un subagente, elección por `description`, forks, topes de profundidad, concurrencia y gasto, `SendMessage`.
- [Subagentes en Claude Code](https://code.claude.com/docs/en/sub-agents): contexto al arrancar, subagentes anidados, cuándo usar un subagente o la conversación principal, forks.
- [Hooks en el Agent SDK](https://code.claude.com/docs/en/agent-sdk/hooks): seguir la actividad de los subagentes con `SubagentStop`.
- [Buenas prácticas de prompts](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices): investigación y recogida de información, orquestación de subagentes y encadenado de prompts.
- El aviso sobre delegar de más y sobre la verificación excesiva sale de la guía de prompts de los modelos más recientes, en la misma sección de ingeniería de prompts de la documentación de la plataforma.

## Transcripción

<details>
<summary>Ver la transcripción de la locución</summary>

Texto de la locución tal como se dice en el vídeo (los nombres de fichero y de campo se leen en voz alta: «punto md» es <code>.md</code>).

**1 · Una pregunta demasiado grande**

En el vídeo uno escribimos un agente: un bucle que llama al modelo, ejecuta las herramientas que pide y para cuando el modelo termina. Un agente así resuelve muy bien una tarea. El problema llega cuando la tarea es una investigación entera.

La pregunta de hoy viene de la tienda: ¿por qué subieron las devoluciones el último mes? Para contestarla hay que leer los tickets de soporte, los envíos, las reseñas y las propias devoluciones. Cada fuente tiene su forma y su volumen, y casi todo lo que se lee no acaba en la respuesta.

Si un solo agente lo lee todo, su conversación se llena de tickets, de filas de envíos y de reseñas que ya no necesita. Y cuando por fin se pone a pensar en la causa, lo hace con todo ese ruido delante. La idea de hoy es repartir: un agente que coordina y varios subagentes que investigan, cada uno en lo suyo.

Ojo, repartir no es gratis. Cada subagente hace sus propias llamadas y gasta lo suyo, y el coordinador tiene que leer todo lo que le devuelven. Más agentes no significa mejor respuesta. Significa más piezas que diseñar bien.

Hoy vamos a ver cinco cosas. La forma del sistema, que es una estrella con el coordinador en el centro. Qué ve cada subagente y qué no. Cómo decide el coordinador a quién llamar. Cómo reparte para que nadie haga el trabajo de otro. Y qué hace cuando la síntesis se deja algo, que es donde suele fallar un reparto.

**2 · La estrella**

La forma básica tiene nombre: topología en estrella. En el centro está el coordinador. Alrededor, los subagentes. Cada subagente recibe su encargo del coordinador y le devuelve a él su informe. Los subagentes no hablan entre sí.

Eso significa que toda la comunicación pasa por el centro. Si el subagente de logística encuentra algo que le interesa al de reseñas, no se lo dice directamente. Se lo cuenta al coordinador en su informe, y el coordinador decide si se lo pasa a alguien y cómo.

¿Por qué hacerlo así, si parece más lento? Por tres razones. La primera es que lo puedes ver. Si todo pasa por un sitio, en ese sitio puedes registrar qué se encargó, a quién y qué volvió. En la demo, tu programa anota cada informe en cuanto un subagente termina.

La segunda razón son los errores. Un subagente puede fallar, devolver un informe vacío o no llegar a lanzarse. Si todo vuelve al coordinador, todos los fallos se tratan igual: un informe que no llega es una parte sin cubrir, y se vuelve a encargar. No hay un fallo que se quede perdido entre dos subagentes.

La tercera es el control de la información. El coordinador decide qué contexto le da a cada uno y qué parte de cada informe pasa a los demás. El subagente que lee reseñas no necesita ver los envíos de cada cliente. Y lo que no circula no se puede filtrar ni mezclar por error.

Así lo plantea la guía de la certificación, y es la base. Pero a noviembre de dos mil veintiséis, la documentación de Claude Code y del Agent SDK dibuja una estrella con excepciones. Conviene conocerlas, porque algunas vienen activas por defecto y te pueden cambiar el diseño sin que lo notes.

La primera: un subagente puede lanzar sus propios subagentes. Por defecto, hasta tres capas por debajo de la conversación principal. Eso ya no es una estrella, es un árbol. Y en el Agent SDK, un subagente anidado que corre en segundo plano informa directamente a la conversación principal si sobrevive al que lo lanzó.

La segunda: los mensajes entre agentes. Un subagente que tiene la herramienta send message arranca con la lista de los otros agentes con nombre de la sesión, y puede escribirles. La tercera excepción son los forks, y la vemos en el capítulo siguiente.

Si quieres la estrella pura, se puede pedir. Limitas el anidado a una capa, para que los subagentes no lancen otros. Apagas los forks. Y no les das la herramienta de mensajes. En la demo está hecho así. Cómo se escribe cada opción lo vemos en el vídeo tres.

**3 · Cada subagente, su propia conversación**

Ahora, qué ve un subagente. Cada uno trabaja en su propia conversación, que empieza de cero. No hereda el historial del coordinador, ni los resultados de las herramientas que el coordinador ya usó, ni su prompt de sistema.

Eso no quiere decir que arranque vacío. Lleva sus propias instrucciones, las que escribiste al definirlo, y los ficheros de instrucciones del proyecto, como el claude punto eme de, si los cargas. Y lleva el encargo que le escribe el coordinador. Ese encargo es lo único que pasa de uno a otro.

Míralo con la tienda. Si el coordinador ha leído que el problema empezó a mitad de octubre, el subagente de soporte no lo sabe. Si quieres que lo sepa, tiene que ir escrito en su encargo. Lo que no está en el encargo, para el subagente no existe. Es la misma regla de la API que vimos en el vídeo uno, un nivel más arriba.

A la vuelta pasa algo parecido. Las llamadas a herramientas del subagente y todo lo que ha leído se quedan en su conversación. Al coordinador solo le llega su mensaje final. Esa es la ventaja: el subagente puede leerse todos los tickets del mes y el coordinador solo recibe el resumen.

Con una advertencia de la propia documentación: si lanzas muchos subagentes y cada uno devuelve un informe largo, la conversación del coordinador se llena igual. Por eso en la demo cada subagente tiene una instrucción clara: lee solo su fichero y devuelve un informe breve, con cifras y ejemplos.

Nuestro sintetizador lleva esto al extremo. Lo hemos definido sin herramientas para leer datos. Solo sabe lo que el coordinador le cuenta en su encargo: los informes de los demás. Si el coordinador se deja un informe fuera, el sintetizador no se entera. Por eso el centro de la estrella importa tanto.

Ahora la excepción que anunciábamos, con fecha. A noviembre de dos mil veintiséis existen los forks: un subagente que, en vez de empezar de cero, copia la conversación entera del que lo lanza, con el mismo prompt de sistema y las mismas herramientas. En Claude Code y en el Agent SDK, Claude puede lanzarlos sin que configures nada.

¿Para qué sirve un fork? Para cuando cualquier otro subagente necesitaría demasiado contexto para ser útil, o para probar varios enfoques desde el mismo punto. Además comparte la caché de prompts del padre, así que sale más barato que un subagente nuevo cuando necesita el mismo contexto. Lo que no hace es aislar: ve todo lo que vio quien lo lanzó.

Así que la regla de la guía de la certificación sigue siendo la base: un subagente normal no hereda nada que no le pases. El fork es la excepción explícita. Si tu diseño depende de que un subagente no vea ciertas cosas, prohíbe los forks, como en la demo.

**4 · A quién llamar y cómo repartir**

Qué hace un coordinador, en cuatro verbos: descompone la pregunta, delega cada parte, reúne lo que vuelve y decide. Y una de las decisiones más importantes llega al principio: a qué subagentes llama. No a todos. Solo a los que esta petición necesita.

Piensa en cuatro peticiones a la tienda. ¿Dónde está un pedido concreto? Basta con el subagente de logística. ¿Qué opinan los clientes de la mochila? Basta con el de reseñas. ¿Por qué subieron las devoluciones? Eso sí pide varios: soporte, logística y reseñas. Y a un saludo, el coordinador responde sin delegar en nadie.

En la demo, esa elección está en una función de tu código, con reglas sencillas por tipo de petición, para que se vea. Ninguna regla lanza a todos. Pero también decide el propio modelo: lee la descripción de cada subagente y elige cuál encaja. Por eso la descripción tiene que decir cuándo usarlo, no solo qué es.

Las dos capas se combinan bien. Tu código acota qué subagentes tiene disponibles el coordinador en cada petición, y el modelo decide, dentro de eso, cuáles lanza. Así una pregunta sencilla no puede acabar movilizando a todo el equipo.

Aquí la documentación actual pone el acento en un sitio que conviene oír. A noviembre de dos mil veintiséis, la guía de prompts avisa de que los modelos recientes delegan en subagentes con mucha facilidad, a veces cuando una búsqueda directa bastaba. Y recomienda delegar solo trabajo grande y de verdad independiente, y usar uno si uno basta.

También propone poner topes que no dependan del modelo: cuántas capas de subagentes, cuántos a la vez y cuánto puede gastar la consulta entera. Son redes de seguridad, como el tope de vueltas del vídeo uno. El buen diseño es el que no llega a tocarlas.

Segunda decisión: cómo repartir. El objetivo es que dos subagentes no hagan el mismo trabajo. Si el de soporte y el de reseñas leen las mismas quejas, pagas dos veces, y el sintetizador recibe la misma causa contada de dos maneras, que parece el doble de importante de lo que es.

La forma más limpia es repartir por tipo de fuente o por subtema, sin cruces. En la demo, cada subagente lee un fichero distinto y responde de un criterio distinto: soporte, de la atención; logística, de los envíos; reseñas, de la opinión; y tallas, de qué producto y en qué talla se devuelve.

Ese reparto se puede comprobar sin llamar a ningún modelo. Una función cuenta cuántos dueños tiene cada fuente y cada criterio. Si alguno tiene dos, hay un solape. En nuestra tienda no hay ninguno. Es una comprobación barata, y se hace antes de gastar nada.

**5 · El hueco y el bucle de refinamiento**

Y ahora el fallo contrario, el que señala la guía de la certificación: descomponer demasiado estrecho. Que cada parte esté bien hecha y, aun así, el reparto deje fuera un trozo del tema. Nadie se equivoca en lo suyo. El error está en lo que no era de nadie.

Fíjate en nuestra regla para los porqués. Lanza soporte, logística y reseñas. Parece razonable: las devoluciones suelen venir de una mala atención, de un envío que falla o de un producto que no gusta. Pero en ese reparto nadie cuenta las devoluciones por producto y por talla.

Ahora mira los datos, que son inventados por nosotros. En septiembre hubo doce devoluciones. En octubre, veintinueve. De esas veintinueve, dieciséis son de una misma zapatilla en dos tallas, la cuarenta y dos y la cuarenta y tres. Las demás se quedan como siempre: trece.

Lo que se espera de la primera ronda es una síntesis que suena bien. Que algún envío llega tarde, que hay quejas en los tickets, que alguna reseña dice que la zapatilla talla pequeño. Todo cierto, y la causa principal sin medir, porque nadie ha contado las devoluciones.

Para detectarlo, el coordinador evalúa la síntesis contra una lista que escribiste antes de empezar: los criterios de éxito. En la tienda son cuatro: envíos, atención, opinión, y producto y talla. La parte que se comprueba sin leer frases la hace tu código: un criterio está cubierto si ha vuelto, con contenido, el informe del subagente que responde de él.

Tras la primera ronda falta uno: producto y talla. Ahí entra el bucle de refinamiento. El coordinador no repite toda la investigación. Vuelve a delegar solo el hueco, con un encargo concreto, en el subagente que cubre ese criterio: el de tallas. Y le pasa al sintetizador la síntesis anterior junto con el informe nuevo.

Luego vuelve a evaluar. Si ya no falta nada, para. Si sigue faltando algo, otra ronda. Y como en el vídeo uno, un tope de rondas como red de seguridad, no como forma de terminar. Si un criterio no lo cubre ningún subagente, el bucle tampoco insiste: para y te lo enseña, porque te falta una fuente, no otra vuelta.

Un detalle que hace robusto el bucle: un informe que no llega cuenta como hueco. Da igual que el subagente fallara, que devolviera un informe vacío o que el coordinador decidiera no lanzarlo. Todos los casos acaban en el mismo sitio y se tratan igual. Es la segunda razón de la estrella, funcionando.

Esta comprobación también puedes hacerla antes de lanzar nada, mirando el reparto contra los criterios. Te habría avisado de que nadie respondía de las tallas. Hazla antes y después: antes, sobre el reparto que diseñaste; después, sobre lo que de verdad volvió.

Y aquí va el contraste con la documentación, con fecha. A noviembre de dos mil veintiséis, las páginas que hemos leído hablan poco de descomponer demasiado estrecho y mucho de lo contrario: de delegar de más. Las dos cosas son ciertas. Un reparto pobre deja huecos; uno inflado multiplica el coste y el tiempo. El bucle de refinamiento te deja empezar sin inflar y cubrir solo lo que falte.

Otro matiz actual. La guía de prompts de uno de los modelos recientes pide no añadir instrucciones del tipo repasa tu respuesta, ni usar subagentes para verificar el propio trabajo, porque ya se revisan solos y se paga de más. Nuestro bucle es otra cosa: no le pide al modelo que se revise. Tu código comprueba unos criterios fijos y delega solo lo que falta.

Y el patrón tiene respaldo. La documentación llama autocorrección al encadenado más común: un borrador, una revisión contra criterios y una mejora. Es lo que hemos hecho, con subagentes. Y Claude Code aconseja dejar el ir y volver en la conversación principal, que aquí es el coordinador, mientras cada subagente hace un trabajo cerrado y devuelve un resumen.

**6 · Repaso y práctica**

Cuatro ideas para llevarte. Todo pasa por el coordinador, y eso te da visibilidad, un solo trato para los errores y control de lo que circula. Un subagente solo sabe lo que le encargas. El coordinador elige a quién llamar según la petición, y reparte sin solapes. Y los huecos se buscan contra criterios escritos y se cubren delegando solo lo que falta.

Tres preguntas para comprobar que lo tienes. Una: el coordinador sabe que el problema empezó a mitad de octubre; ¿cómo se entera el subagente de soporte? Dos: el subagente de reseñas falla y no devuelve nada; ¿qué hace tu coordinador en la ronda siguiente? Tres: ¿cuándo usarías un fork en vez de un subagente normal, y qué pierdes al hacerlo?

La práctica. Ejecuta en local el fichero del reparto y añade un quinto criterio, por ejemplo los reembolsos. Mira qué hueco aparece y qué subagente tendrías que crear para cubrirlo sin pisar a los demás. Después, añade la comprobación del reparto antes de la primera ronda.

En el siguiente vídeo bajamos al código: cómo se lanzan los subagentes y qué contexto conviene pasarles en cada encargo.

</details>

