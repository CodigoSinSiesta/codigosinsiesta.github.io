---
title: "Vídeo 23 · Errores entre agentes"
description: "Qué le cuenta un subagente a su coordinador cuando una fuente falla: distinguir no poder mirar de no encontrar nada, un informe de error con cuatro campos, reintentar lo pasajero con tope y una síntesis que diga qué está bien apoyado y dónde quedan huecos."
ruta: "claude-certified-architect"
orden: 23
duracion: "18 min"
video: "23-errores-entre-agentes.mp4"
subtitulos: "/subtitulos/claude-certified-architect/23-errores-entre-agentes.es.vtt"
---

Qué le cuenta un subagente a su coordinador cuando una fuente falla: distinguir no poder mirar de no encontrar nada, un informe de error con cuatro campos, reintentar lo pasajero con tope y una síntesis que diga qué está bien apoyado y dónde quedan huecos.

<p class="guia__nota">Dura 18 min. Los títulos de cada capítulo saltan a ese punto del vídeo.</p>

> **Sobre la demo:** el coordinador con el Agent SDK está sin ejecutar contra Claude; lo que se cuenta de él es lo que se espera. Todas las cifras y la tabla de cobertura salen de `ensayo.py`, ejecutado en local sin API, sobre datos inventados (los del vídeo 2) con fallos controlados.

## Resumen por capítulos

### 1 · Cuando las fuentes fallan

<p><button type="button" class="ir-a" data-t="18">▶ Ir a 0:18</button></p>

- **El caso de los vídeos 2 y 3:** una investigación de por qué subieron las devoluciones de la tienda en octubre. Un coordinador reparte el trabajo entre subagentes, uno por fuente, y une lo que le devuelven. Hasta ahora todas las fuentes respondían.
- **Hoy cada fuente falla a su manera:**
  - El servicio de **reseñas** tarda tanto que se agota el tiempo de espera.
  - La lectura de los **tickets** de soporte se corta a mitad.
  - La consulta de **envíos** perdidos o dañados funciona, pero no encuentra ninguno.
- Tres situaciones distintas que, mal contadas, llegan al coordinador con la misma cara.
- **Un piso más arriba que el vídeo 8:** allí, cómo marca la herramienta su fallo para que el modelo lo lea. Aquí, qué le cuenta el subagente a su coordinador y qué hace el coordinador con eso.
- **Un matiz al vídeo 2:** allí un informe que falla, uno vacío y uno que no llega se trataban igual, como un hueco que volver a cubrir. Es una buena red de seguridad, pero no todos los vacíos son huecos, y el coordinador decide mejor si sabe cuál tiene delante.

### 2 · No pude mirar, o miré y no había nada

<p><button type="button" class="ir-a" data-t="116">▶ Ir a 1:56</button></p>

- **La distinción más importante del vídeo.** Dos subagentes devuelven una lista vacía: el de reseñas porque el servicio no respondió; el de logística porque buscó envíos perdidos o dañados y no hay ninguno. Por fuera iguales, por dentro nada que ver.

| | Vacío válido (logística) | Fallo de acceso (reseñas) |
|---|---|---|
| Qué pasó | La consulta funcionó: revisó los 30 envíos de octubre y ninguno tiene pérdida o rotura, solo retrasos | No se llegó a leer lo que dicen los clientes |
| Qué puede concluir el coordinador | El tema está comprobado en esa fuente: deja de buscar por ahí | Nada sobre las reseñas |
| Qué decide | Darlo por comprobado | Reintentar más tarde, buscarlo en otra fuente o seguir sin ella y anotarlo |
| Cómo viaja | Resultado normal, con la consulta hecha y cuántos registros revisó | Marcado como error, con los campos del capítulo 3 |

- **El número de registros revisados es lo que hace creíble un vacío.** Sin él, una lista vacía no distingue entre no haber nada y no haber mirado.
- **Un vacío válido vale solo para su fuente.** En el registro de envíos no hay pérdidas ni roturas, pero entre los tickets hay uno de un paquete que llegó abierto. No se contradicen: es otra fuente. «Comprobado sin casos» quiere decir sin casos aquí, no en ningún sitio.
- **El error genérico apenas ayuda.** Un simple «ha fallado» es mejor que esconderlo, pero el coordinador no sabe si fue un tiempo agotado que se puede reintentar, si se llegó a leer algo ni qué otra cosa probar. Con eso no se decide: se adivina.
- **La documentación lo dice** (página de la API sobre resultados de herramientas, noviembre de 2026): mensajes de error instructivos; en vez de un genérico `failed`, qué salió mal y qué debería probar Claude después, para que pueda recuperarse o adaptarse sin adivinar.

### 3 · El informe de error que sube

<p><button type="button" class="ir-a" data-t="262">▶ Ir a 4:22</button></p>

- **Cuatro campos, y son nuestros.** La documentación pide decir qué falló y qué probar, pero no define ningún formato con estos nombres. Es una convención que decides tú y que el coordinador tiene que conocer.

| Campo | En el caso de las reseñas | Para qué le sirve al coordinador |
|---|---|---|
| `tipo` | `acceso`: no se pudo llegar a la fuente | La primera decisión: un fallo de acceso puede arreglarse con el tiempo, otros no (los tipos, en el vídeo 8) |
| `intentado` | La consulta (reseñas de octubre) y cuántas veces se probó: 3 | Sabe que reintentar ahora no tiene sentido y, si lo encarga más tarde, qué pedir |
| `parciales` | Lo que llegó antes del fallo: dos reseñas, las dos de la zapatilla Trail Sierra y las dos sobre la talla | No es una conclusión, pero es un indicio que no hay por qué tirar |
| `alternativas` | Buscar las quejas de talla en los tickets, o reintentar más tarde | El subagente no puede hacer la primera (solo tiene su herramienta), pero sí proponerla: la visión de conjunto la tiene el coordinador |

- **Cada campo responde a una pregunta que el coordinador se haría.** Si falta uno, tiene que suponer. Por eso la demo valida cada informe antes de usarlo: que el estado sea uno de los tres conocidos (`completo`, `sin_hallazgos`, `error`), que un error traiga sus cuatro campos y al menos una alternativa, y que un resultado sin error diga cuántos registros revisó.
- **Cómo viaja en el Agent SDK:** las herramientas de los subagentes son herramientas propias en un servidor MCP (Model Context Protocol, el protocolo para conectar herramientas a un agente) que corre dentro del programa. El manejador de Python devuelve un contenido y la marca `is_error`, y el decorador `@tool` de Python solo reenvía esas dos cosas.
- Así que el informe estructurado va **como JSON dentro del texto del resultado**. Para un campo de datos estructurados aparte, en Python haría falta un servidor MCP independiente. Y **solo el error lleva la marca:** el vacío válido vuelve como resultado normal. Marcarlo como error volvería a mezclar las dos cajas.
- **La especificación de MCP** (revisión vigente a noviembre de 2026: la del 28 de julio de 2026): los fallos al ejecutar una herramienta van en el resultado, con su marca de error. Y pide a los clientes poner un tiempo máximo a las llamadas: un tiempo agotado no es una rareza, es parte del diseño.

### 4 · Lo que el subagente arregla solo

<p><button type="button" class="ir-a" data-t="449">▶ Ir a 7:29</button></p>

- **La regla:** cada subagente se recupera solo de los fallos pasajeros (un corte de conexión, un servicio lento) y sube al coordinador únicamente lo que no puede resolver.
- **Una escalera:** intenta; si falla por algo pasajero, espera y reintenta, con una espera más larga cada vez; si tiene a mano una alternativa dentro de lo suyo, la prueba; y solo cuando se acaba todo eso, sube al coordinador con lo que intentó y lo que llegó a leer.
- **Los reintentos van en el código de la herramienta, no en las instrucciones del modelo.** La función captura solo los fallos que merece la pena repetir (tiempo agotado y conexión cortada), dobla la espera antes de cada intento nuevo y tiene un tope de tres intentos en total.
- **El tope no es un detalle.** Un subagente que reintenta sin límite deja al coordinador esperando y gasta sin avanzar. La documentación pide limitar los reintentos del bucle, pero no da un número: el tres es decisión nuestra.
- **Los tickets:** la lectura se corta después del sexto de doce. La función espera, reintenta y sigue desde el séptimo, sin tirar lo ya leído. En el segundo intento termina: informe completo, doce tickets, cuatro con quejas de talla. El corte se queda dentro del subagente.
- **Si se hubiera rendido al primer corte**, lo honesto sería subir un error con los seis primeros como parciales, y en ellos solo hay dos quejas de talla, no cuatro. El coordinador recibiría la mitad de la señal y una tarea pendiente.
- **Las reseñas:** la primera página llega; la segunda tarda demasiado. Dos reintentos desde la página que faltaba, y las tres veces se agota el tiempo. Ya no puede arreglarlo solo: sube el informe de error con sus cuatro campos.
- **¿Por qué no prueba él la alternativa de los tickets?** Porque no es suya: en el vídeo 2 las fuentes se repartieron sin solapes. La frontera de lo local es lo que el subagente puede resolver con lo que tiene; lo que necesita otra fuente o una decisión sobre el conjunto, sube.
- **En la documentación:** una de las guías de prompts por modelo trae un prompt de ejemplo para agentes que se paran antes de tiempo que pide diagnosticar obstáculos corrientes (errores, tiempos agotados, resultados vacíos) y resolverlos esperando y reintentando, o con otra herramienta u otra fuente. Es un ejemplo para ese problema, no una regla general.
- **En Claude Code** (noviembre de 2026), un subagente que no termina no vuelve en blanco:
  - Si un error de la API lo corta tras escribir algo, quien lo lanzó recibe esa salida parcial con una nota de que no terminó; si no había escrito nada, un aviso de que acabó antes de tiempo por un error de la API.
  - Si corría en segundo plano, se marca como fallido y el mensaje incluye su última salida.
  - Si llega a su tope de vueltas, devuelve su salida marcada como parcial.
  - Hay cadenas de modelos de respaldo que, ante ciertos fallos, cambian al subagente de modelo en vez de cortarlo.
  - Todo esto son errores de la API, no de tus herramientas, y la demo no los provoca.

### 5 · Los dos extremos

<p><button type="button" class="ir-a" data-t="689">▶ Ir a 11:29</button></p>

- **Dos maneras opuestas de equivocarse con un error:** esconderlo o dejar que lo tumbe todo. Las dos parecen prudentes al escribirlas y las dos estropean la síntesis.
- **Esconder.** El subagente de reseñas captura el tiempo agotado y devuelve una lista vacía como si hubiera ido bien. La síntesis concluye que en las reseñas nadie se queja de la talla. Es falso (las dos reseñas leídas se quejan justo de eso) y peor que no saber, porque parece un dato comprobado.
  - En la demo, la validación lo caza: un vacío sin el número de registros revisados no se distingue de no haber mirado. Pero un subagente que esconde bien su error engaña a cualquier validación. La regla va en el diseño, no solo en la comprobación.
- **Abortar.** El coordinador recibe el error de reseñas y cancela toda la investigación. Parece responsable, pero ya tenía los doce tickets, los treinta envíos revisados y las devoluciones del mes. Todo eso se tira por un fallo en una sola rama.
- **El sistema no aborta solo.** Según la documentación del Agent SDK (noviembre de 2026), un error en el manejador de una herramienta no detiene el bucle del agente: vuelve como resultado de error, y Claude puede reintentar, probar otra herramienta o explicar el fallo. Si tu flujo aborta, es porque lo has escrito así.
- **Entre los dos extremos:** el error sube, visible y con contexto, y el resto sigue. El coordinador no finge que la fuente respondió ni tira lo que sí respondió: sigue con lo que tiene y deja escrito lo que le falta.

### 6 · El coordinador decide y la síntesis lo dice

<p><button type="button" class="ir-a" data-t="815">▶ Ir a 13:35</button></p>

- **Al coordinador le llegan tres informes con tres caras:** uno completo (tickets), un vacío válido (envíos) y un error estructurado (reseñas). Y un dato de partida del vídeo 2: 29 devoluciones en octubre, 16 de la zapatilla (9 en la talla 42 y 7 en la 43).
- **La decisión ante cada informe, en código** (una función pequeña, para que no dependa de cómo redacte nadie):

| Informe | Decisión |
|---|---|
| Completo | Usar sus hallazgos |
| Sin hallazgos | El tema queda comprobado en esa fuente |
| Error | Seguir sin esa fuente, anotar el hueco con lo leído antes del fallo y proponer la primera alternativa |

- En el caso, la alternativa que propone el error de reseñas (buscar las quejas de talla en los tickets) ya está cubierta: el subagente de soporte trajo cuatro. No hace falta lanzar nada más; reintentar las reseñas más tarde queda como tarea pendiente, escrita.
- **Con el Agent SDK**, el coordinador consulta esas decisiones con una herramienta más, que lee los informes tal como salieron de las herramientas de los subagentes. Sus instrucciones le piden no parar ante un error, mirar los parciales y las alternativas, y copiar la cobertura tal cual en la síntesis. Es lo que se espera: sin ejecutar contra Claude.
- **La síntesis dice qué está bien apoyado y qué no.** Al lado de cada tema va una anotación de cobertura que sale de los informes, no de la impresión que dejan, calculada fuente a fuente:

| Tema | Cobertura |
|---|---|
| Talla de la zapatilla | Bien apoyado por dos fuentes que terminaron: 16 devoluciones y 4 tickets. Nota: reseñas no disponibles |
| Pérdidas y roturas en el transporte | Comprobado: sin casos en el registro de envíos (30 revisados) |
| Opinión de los clientes en las reseñas | Hueco: la fuente no estaba disponible |

- **Lo que gana quien lee:** la conclusión principal (el problema es la talla de una zapatilla) viene con su apoyo a la vista; lo comprobado sin casos no se confunde con lo que no se pudo mirar; y el hueco está escrito. Si mañana alguien pregunta qué opinan los clientes en las reseñas, la respuesta honesta es que todavía no se sabe.
- **En la documentación** no aparece tal cual. Lo más cercano: la guía de prompts, en el apartado de investigación, pide verificar la información en varias fuentes y llevar en las notas el nivel de confianza. Las anotaciones de cobertura son una forma concreta de hacerlo, con una regla escrita en vez de una impresión.

### 7 · Repaso y práctica

<p><button type="button" class="ir-a" data-t="980">▶ Ir a 16:20</button></p>

- **Cuatro ideas:**
  - No poder mirar no es lo mismo que mirar y no encontrar nada, y el informe tiene que dejarlo claro.
  - Un error útil lleva su tipo, lo que se intentó, lo parcial y las alternativas.
  - El subagente arregla lo pasajero, con tope, y sube solo lo demás.
  - La síntesis dice qué está bien apoyado y dónde quedan huecos.
- **Tres preguntas para comprobar que lo tienes:**
  1. Un subagente devuelve cero resultados sin decir cuántos registros revisó. ¿Qué puede concluir el coordinador?
  2. El servicio de reseñas cae después de tres intentos. ¿Qué campo del informe evita que el coordinador vuelva a encargar lo mismo enseguida?
  3. ¿Por qué cancelar toda la investigación por una fuente caída es peor que seguir sin ella?
- **Práctica:** ejecuta en local el ensayo de la demo. Cambia el servicio de tickets para que se corte tres veces en vez de una y mira qué informe sube ahora, qué parciales lleva y cómo cambia la fila de la talla en la cobertura. Después añade un tema nuevo, por ejemplo los reembolsos, y decide qué fuentes lo apoyarían.
- **Próximo vídeo:** contexto al explorar código grande. Cómo no perder el hilo cuando el agente explora un código grande.

## Código y comandos

El código de la demo, en Python. Todo salvo el coordinador con el Agent SDK se ejecuta en local, sin API.

### Los tres informes y su validación

```python
ESTADOS = ("completo", "sin_hallazgos", "error")
CAMPOS_DEL_ERROR = ("tipo", "intentado", "parciales", "alternativas")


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


def validar(informe: dict) -> list[str]:
    """Problemas del informe. Vacío: el coordinador puede decidir con él."""
    problemas = []
    if informe.get("estado") not in ESTADOS:
        problemas.append(f"estado desconocido: {informe.get('estado')!r}")
    if informe.get("estado") == "error":
        problemas += [f"falta {c}" for c in CAMPOS_DEL_ERROR if c not in informe]
        if not informe.get("alternativas"):
            problemas.append("un error sin alternativas no deja decidir nada")
    elif "revisados" not in informe:
        problemas.append("sin `revisados` no se distingue un vacío válido de no haber mirado")
    return problemas
```

El informe de error de las reseñas que sale en local (`python3 ensayo.py`):

```json
{
  "estado": "error",
  "fuente": "reseñas",
  "tipo": "acceso",
  "detalle": "se agotó el tiempo esperando una página",
  "intentado": {"consulta": "reseñas de 2026-10", "intentos": 3},
  "parciales": [
    "Zapatilla Trail Sierra: Cómoda, pero talla pequeño. Pide un número más.",
    "Zapatilla Trail Sierra: Mi número de siempre y no me entra. Las anteriores me iban bien."
  ],
  "alternativas": ["buscar en los tickets las quejas de talla", "reintentar más tarde"]
}
```

### Reintentar lo pasajero, con tope

```python
PASAJEROS = (TimeoutError, ConnectionError)  # fallos que merece la pena reintentar
INTENTOS = 3     # tope: el primero y dos reintentos
ESPERA = 0.01    # segundos antes del primer reintento; se dobla en cada uno


async def con_reintentos(leer, intentos=INTENTOS, espera=ESPERA, dormir=asyncio.sleep):
    """Llama a leer() hasta que va bien o se acaba el tope.

    Devuelve (resultado, intentos hechos, último error).
    Si se acaba el tope, el resultado es None.
    """
    for intento in range(1, intentos + 1):
        try:
            return await leer(), intento, None
        except PASAJEROS as error:
            ultimo = error
            if intento < intentos:
                await dormir(espera * 2 ** (intento - 1))
    return None, intentos, ultimo
```

En la demo las esperas son de centésimas de segundo para que todo vaya rápido; en un servicio real serán mayores.

### El informe como resultado de herramienta (Agent SDK)

```python
def resultado(informe: dict) -> dict:
    """El informe como resultado de herramienta. Solo el error lleva la marca."""
    INFORMES[informe["fuente"]] = informe
    texto = json.dumps(informe, ensure_ascii=False)
    return {"content": [{"type": "text", "text": texto}],
            "is_error": informe["estado"] == "error"}


@tool("leer_resenas", "Lee las reseñas del mes. Reintenta sola si el servicio tarda.", MES)
async def leer_resenas(args):
    return mes_mal_escrito(args) or resultado(await consultar_resenas(args["mes"]))
```

`mes_mal_escrito` rechaza como error un mes que no tenga la forma `AAAA-MM`, para que un mes mal escrito no dé un vacío que parezca válido.

### Lo que decide el coordinador

```python
def decidir(informe: dict) -> str:
    """La decisión del coordinador ante un informe, según su estado."""
    if informe["estado"] == "completo":
        return "usar los hallazgos"
    if informe["estado"] == "sin_hallazgos":
        return f"tema comprobado en {informe['fuente']}: sin casos"
    parciales = len(informe["parciales"])
    return (f"seguir sin {informe['fuente']}, anotar el hueco ({parciales} leídos antes "
            f"del fallo) y proponer: {informe['alternativas'][0]}")
```

Las instrucciones del coordinador y de los subagentes:

```python
SUBAGENTE = (
    "Llama una vez a tu herramienta con el mes que te pidan. Ya reintenta sola, con tope: "
    "si devuelve un error, no la vuelvas a llamar. Devuelve su JSON tal cual, sin quitar "
    "campos. No conviertas un error en una lista vacía ni una lista vacía en un error.")

COORDINADOR = (
    "Coordinas una investigación de la tienda. No consultas las fuentes: lanza a la vez "
    "los subagentes soporte, logistica y resenas, y espera sus tres informes. "
    "Ante cada informe: completo, usa sus hallazgos; sin_hallazgos, el tema está "
    "comprobado en esa fuente y no hay casos; error, no pares ni descartes lo demás: "
    "mira sus parciales y sus alternativas y sigue con lo que tienes. "
    "Después llama a la herramienta cobertura y escribe la síntesis: la causa con sus "
    "cifras y, debajo, la cobertura por tema tal como la da la herramienta.")
```

### python3 ensayo.py: la cobertura y los dos malos diseños

```text
Cobertura:
  talla      bien apoyado: devoluciones 16, tickets 4 · sin reseñas: no disponible
  transporte comprobado · sin casos en envíos (30 revisados)
  opinión    hueco · sin reseñas: no disponible

Mal diseño 1, esconder el error:
  validar: ['sin `revisados` no se distingue un vacío válido de no haber mirado']
  talla      bien apoyado: devoluciones 16, tickets 4 · sin casos en reseñas (? revisados)
  transporte comprobado · sin casos en envíos (30 revisados)
  opinión    comprobado · sin casos en reseñas (? revisados)

Mal diseño 2, abortar:
  una fuente falló: investigación cancelada. Se pierde lo que ya había llegado: ['devoluciones', 'tickets', 'envíos']
```

Al esconder el error, la opinión de las reseñas pasa de «hueco» a «comprobado»: un dato falso que parece verificado.

## Fuentes

- [Handle tool calls](https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls): «Handling errors with is_error», mensajes instructivos y limitar los reintentos del bucle.
- [Agent SDK · Custom tools](https://code.claude.com/docs/en/agent-sdk/custom-tools): un error del manejador no detiene el bucle, y qué reenvía el `@tool` de Python.
- [MCP · Versioning](https://modelcontextprotocol.io/specification/versioning) y [MCP · Tools (2026-07-28)](https://modelcontextprotocol.io/specification/2026-07-28/server/tools): manejo de errores y tiempo máximo de las llamadas.
- [Claude Code · Subagents](https://code.claude.com/docs/en/sub-agents): errores de la API en subagentes y `maxTurns`.
- [Agent SDK · Subagents](https://code.claude.com/docs/en/agent-sdk/subagents): `AgentDefinition` y qué hereda un subagente.
- [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices): investigación y recogida de información.
- Las páginas de prompts de cada modelo actual, en la misma documentación: el ejemplo para agentes que se paran antes de tiempo.
- Vídeos relacionados de la serie: 2 y 3 (coordinador y subagentes), 8 (errores que el agente puede usar) y 24 (contexto al explorar código grande).

## Transcripción

<details>
<summary>Ver la transcripción de la locución</summary>

Texto de la locución tal como se dice en el vídeo (los nombres de fichero y de campo se leen en voz alta: «punto md» es <code>.md</code>).

**1 · Cuando las fuentes fallan**

En los vídeos dos y tres montamos una investigación para la tienda: por qué subieron las devoluciones en octubre. Un coordinador reparte el trabajo entre subagentes, uno por fuente, y luego une lo que le devuelven. Todo iba bien porque todas las fuentes respondían. Hoy vamos a ver qué pasa cuando no.

Esta vez cada fuente falla a su manera. El servicio de reseñas tarda tanto que se agota el tiempo de espera. La lectura de los tickets de soporte se corta a mitad. Y la consulta de envíos perdidos o dañados funciona perfectamente, pero no encuentra ninguno. Tres situaciones distintas que, mal contadas, pueden llegar al coordinador con la misma cara.

En el vídeo ocho, el de los errores que el agente puede usar, vimos el lado de la herramienta: cómo marca su fallo para que el modelo lo lea. Hoy subimos un piso. La pregunta es qué le cuenta el subagente a su coordinador cuando algo falla, y qué hace el coordinador con eso.

Y un matiz respecto al vídeo dos. Allí dijimos que un informe que falla, uno vacío y uno que no llega se tratan igual: como un hueco que hay que volver a cubrir. Es una buena red de seguridad. Hoy la afinamos, porque no todos los vacíos son huecos, y el coordinador decide mejor si sabe cuál tiene delante.

Vamos a ver cinco cosas. La diferencia entre no poder mirar y mirar sin encontrar nada. Qué lleva un buen informe de error. Qué arregla el subagente por su cuenta y qué sube. Los dos extremos que hay que evitar. Y cómo deja constancia la síntesis de lo que quedó sin cubrir.

**2 · No pude mirar, o miré y no había nada**

Empezamos por la distinción más importante del vídeo. Imagina que dos subagentes le devuelven al coordinador una lista vacía. El de reseñas, porque el servicio no respondió a tiempo. El de logística, porque buscó envíos perdidos o dañados en octubre y no hay ninguno. Por fuera, las dos cajas son iguales. Por dentro, no se parecen en nada.

La de logística es un vacío válido. La consulta funcionó: revisó los treinta envíos de octubre del registro y ninguno tiene una incidencia de pérdida o de rotura. Solo hay retrasos. Eso también es un hallazgo: el coordinador puede dar el tema por comprobado en esa fuente y dejar de buscar por ahí.

La de reseñas es un fallo de acceso. No sabemos nada de lo que dicen los clientes, porque no llegamos a leerlo. Aquí el coordinador tiene que decidir otra cosa: si lo vuelve a intentar más tarde, si busca lo mismo en otra fuente o si sigue sin ella y lo anota. Lo que no puede hacer es concluir nada sobre las reseñas.

¿Cómo se separan en el código? Con dos formas de respuesta distintas. El vacío válido es un resultado normal, que dice qué consulta se hizo y cuántos registros revisó. Ese número es lo que lo hace creíble: sin él, una lista vacía no distingue entre no haber nada y no haber mirado. El fallo va marcado como error, con lo que vemos en el capítulo siguiente.

Ojo con el alcance de un vacío válido: vale para la fuente que miraste. En el registro de envíos no hay pérdidas ni roturas. Pero entre los tickets de soporte hay uno de un paquete que llegó abierto. Eso no contradice al registro: es otra fuente, y se mira aparte. Comprobado sin casos quiere decir sin casos aquí, no en ningún sitio.

Y ahora el error genérico. Supón que el subagente de reseñas no devuelve una lista vacía, sino un simple «ha fallado». Es mejor que esconderlo, pero no mucho. El coordinador sabe que algo fue mal y nada más. No sabe si fue un tiempo agotado que se puede reintentar, si se llegó a leer algo, ni qué otra cosa podría probar. Con eso no se decide: se adivina.

La documentación lo dice con claridad. A noviembre de dos mil veintiséis, la página de la API sobre los resultados de herramientas pide mensajes de error instructivos: en vez de un error genérico como failed, decir qué salió mal y qué debería probar Claude después. Así tiene el contexto que necesita para recuperarse o adaptarse sin adivinar.

**3 · El informe de error que sube**

Si un error genérico no basta, ¿qué tiene que llevar el informe? Proponemos cuatro campos. Y lo decimos desde el principio: estos cuatro campos son nuestros. La documentación pide mensajes que digan qué falló y qué probar, pero no define ningún formato con estos nombres. Es una convención que decides tú, y que el coordinador tiene que conocer.

El primer campo es el tipo de fallo. En nuestro caso, acceso: no se pudo llegar a la fuente. Sirve para la primera decisión del coordinador, porque un fallo de acceso puede arreglarse solo con el tiempo, y otros no. Los tipos de error de una herramienta, y cuáles merecen otro intento, son del vídeo ocho; aquí los damos por sabidos.

El segundo, qué se intentó: la consulta exacta, las reseñas de octubre, y cuántas veces se probó, tres. Con eso el coordinador sabe que reintentar ahora mismo no tiene sentido, porque el subagente ya lo hizo. Y si decide volver a encargarlo más tarde, sabe exactamente qué pedir.

El tercero, los resultados parciales: lo que llegó antes del fallo. El servicio de reseñas respondió la primera página antes de colgarse, y en ella había dos reseñas. Las dos son de la zapatilla Trail Sierra y las dos hablan de la talla. No es una conclusión, porque no sabemos qué decían las demás. Pero es un indicio que no hay por qué tirar.

Y el cuarto, las alternativas: qué podría hacer el coordinador en su lugar. Aquí hay dos. Buscar las quejas de talla en los tickets, o reintentar más tarde. El subagente de reseñas no puede hacer la primera, porque solo tiene su herramienta. Pero sí puede proponerla. Quien tiene la visión de conjunto es el coordinador.

Fíjate en que cada campo responde a una pregunta que el coordinador se haría. Si falta uno, el coordinador tiene que suponer. Por eso, antes de usar un informe, la demo lo valida: comprueba que el estado es uno de los tres que conocemos, y que un error trae sus cuatro campos y al menos una alternativa.

¿Cómo viaja todo esto en el Agent SDK? Las herramientas de los subagentes son herramientas propias, en un servidor MCP que corre dentro del programa. El manejador de Python devuelve un contenido y una marca de error, is error. Y aquí hay una limitación que condiciona el diseño: el decorador de Python solo reenvía esas dos cosas, el contenido y la marca.

Así que el informe estructurado va como JSON dentro del texto del resultado. Si quisieras un campo de datos estructurados aparte, en Python necesitarías un servidor MCP independiente. Y solo el error lleva la marca: el vacío válido de logística vuelve como resultado normal. Si marcaras el vacío como error, volverías a mezclar las dos cajas.

Un contraste con fecha. A noviembre de dos mil veintiséis, la revisión vigente de la especificación de MCP es la del veintiocho de julio de dos mil veintiséis. Los fallos al ejecutar una herramienta siguen yendo en el resultado, con su marca de error, que es el tema del vídeo ocho. Y un detalle que importa hoy: la especificación pide a los clientes poner un tiempo máximo a las llamadas a herramientas. Un tiempo agotado no es una rareza; es parte del diseño.

**4 · Lo que el subagente arregla solo**

Ahora, quién arregla qué. La regla es sencilla de decir: cada subagente se recupera solo de los fallos pasajeros, y sube al coordinador únicamente lo que no puede resolver. Un corte de conexión o un servicio lento suelen arreglarse esperando un poco. Para eso no hace falta molestar a nadie.

Piensa en una escalera. Primer peldaño: intenta. Si falla por algo pasajero, espera. Luego reintenta, con una espera un poco más larga cada vez. Si tiene a mano una alternativa dentro de lo suyo, la prueba. Y solo cuando se acaba todo eso, sube al coordinador, con lo que intentó y con lo que llegó a leer.

En la demo, los reintentos están en el código de la herramienta, no en las instrucciones del modelo. Una función llama a la fuente, captura solo los fallos que merece la pena repetir, el tiempo agotado y la conexión cortada, y espera antes de cada intento nuevo el doble que la vez anterior. Y tiene un tope: tres intentos en total.

El tope no es un detalle. Un subagente que reintenta sin límite deja al coordinador esperando y gasta sin avanzar. La página de la API sobre resultados de herramientas lo avisa: cuando devuelves un error, Claude puede volver a llamar a la herramienta, así que limita cuántos reintentos permite tu bucle. La documentación no da un número. El nuestro, tres, es una decisión nuestra.

Mira los tickets. La lectura se corta después del sexto de los doce. La función espera, lo vuelve a intentar y sigue desde el séptimo, sin empezar de cero, porque lo ya leído no se tira. En el segundo intento termina. El coordinador recibe un informe completo: doce tickets, cuatro de ellos con quejas de talla. El corte se quedó dentro del subagente, que es donde debía quedarse.

¿Y si se hubiera rendido en el primer corte? Lo honesto habría sido subir un error con esos seis tickets como resultados parciales, y en ellos solo hay dos quejas de talla, no cuatro. El coordinador habría recibido la mitad de la señal y una tarea pendiente. Por eso lo pasajero se reintenta antes de subir nada.

Las reseñas son el otro caso. La primera página llega; la segunda tarda más de lo que estamos dispuestos a esperar. El subagente reintenta dos veces, desde la página que faltaba. Las tres veces se agota el tiempo. Ya no es un fallo que pueda arreglar solo, así que sube el informe de error, con sus cuatro campos.

¿Y por qué no prueba él la alternativa de los tickets? Porque no es suya. En el vídeo dos repartimos las fuentes sin solapes, y el subagente de reseñas solo tiene su herramienta. Esa es la frontera de lo local: lo que el subagente puede resolver con lo que tiene. Lo que necesita otra fuente, o una decisión sobre el conjunto, sube.

La documentación apoya la idea, con un matiz que conviene saber. Una de las guías de prompts por modelo trae un prompt de ejemplo para agentes que se paran antes de tiempo. Pide diagnosticar los obstáculos corrientes, como errores, tiempos agotados o resultados vacíos, y resolverlos esperando y reintentando, o usando otra herramienta u otra fuente. Es un ejemplo para ese problema, no una regla general, pero apunta en la misma dirección.

Y otro contraste con fecha. A noviembre de dos mil veintiséis, en Claude Code, si un error de la API corta a un subagente que ya había escrito algo, quien lo lanzó recibe esa salida parcial con una nota de que no terminó. Si no había escrito nada, o solo había llamado a herramientas, recibe un aviso de que el agente acabó antes de tiempo por un error de la API.

Si corría en segundo plano, se marca como fallido, y el mensaje que llega incluye su última salida, para no perder el trabajo parcial. Y un subagente que llega a su tope de vueltas devuelve su salida marcada como parcial. O sea: un subagente que no termina no vuelve en blanco. Existen también cadenas de modelos de respaldo, que ante ciertos fallos cambian al subagente de modelo en vez de cortarlo. Todo esto son errores de la API, no de tus herramientas, y la demo no los provoca.

**5 · Los dos extremos**

Hay dos maneras de equivocarse con un error, y van en direcciones opuestas. Una es esconderlo. La otra es dejar que lo tumbe todo. Las dos parecen prudentes cuando las escribes, y las dos estropean la síntesis. Vamos a verlas con el mismo fallo, el de las reseñas.

Primer carril: esconder. El subagente de reseñas captura el tiempo agotado y devuelve una lista vacía, como si hubiera ido bien. Quizá para no ensuciar el resultado, o porque así lo hacía un ejemplo. El coordinador recibe un éxito sin quejas. Y la síntesis concluye, con toda tranquilidad, que en las reseñas nadie se queja de la talla.

Esa frase es falsa. Las dos reseñas que sí se leyeron se quejan precisamente de la talla. Y es peor que no saber, porque parece un dato comprobado. En la demo, la validación lo caza: un vacío que no dice cuántos registros revisó no se distingue de no haber mirado. Pero un subagente que esconde bien su error engaña a cualquier validación. Por eso la regla va en el diseño, no solo en la comprobación.

Segundo carril: abortar. El coordinador recibe el error de reseñas y cancela toda la investigación. Parece responsable: si falta una fuente, mejor no decir nada. Pero en ese momento ya tenía los doce tickets, los treinta envíos revisados y las devoluciones del mes. Todo eso se tira por un fallo en una sola rama.

Aquí el contraste con fecha desmonta una idea muy extendida. A noviembre de dos mil veintiséis, la documentación del Agent SDK dice que un error en el manejador de una herramienta no detiene el bucle del agente. Vuelve como resultado de error, y Claude puede reintentar, probar otra herramienta o explicar el fallo. El sistema no aborta por sí solo. Si tu flujo aborta, es porque lo has escrito así.

Entre los dos extremos está lo que hemos construido: el error sube, visible y con contexto, y el resto de la investigación sigue. El coordinador no finge que la fuente respondió, ni tira lo que sí respondió. Sigue con lo que tiene y deja escrito lo que le falta.

**6 · El coordinador decide y la síntesis lo dice**

Volvamos al centro de la estrella. Al coordinador le llegan tres informes, cada uno con una cara distinta: uno completo, el de tickets; un vacío válido, el de envíos; y un error estructurado, el de reseñas. Además tiene un dato de partida del vídeo dos: veintinueve devoluciones en octubre, dieciséis de ellas de la zapatilla, nueve en la cuarenta y dos y siete en la cuarenta y tres.

La decisión ante cada informe la hemos escrito en código, en una función pequeña, para que no dependa de cómo redacte nadie. Completo: usar sus hallazgos. Sin hallazgos: el tema queda comprobado en esa fuente. Error: seguir sin esa fuente, anotar el hueco con lo que se leyó antes del fallo y proponer la primera alternativa.

En nuestro caso, la alternativa que propone el error de reseñas, buscar las quejas de talla en los tickets, ya está cubierta: el subagente de soporte trajo cuatro. Así que no hace falta lanzar nada más ahora. Reintentar las reseñas más tarde queda como tarea pendiente, escrita y no olvidada.

En la demo con el Agent SDK, el coordinador consulta esas decisiones con una herramienta más, que lee los informes tal como salieron de las herramientas de los subagentes. Sus instrucciones le piden no parar ante un error, mirar los parciales y las alternativas, y copiar la cobertura tal cual en la síntesis. Eso es lo que se espera: la demo no se ha ejecutado contra Claude.

Y llegamos al último paso: la síntesis tiene que decir qué está bien apoyado y qué no. No basta con una conclusión redonda. Al lado de cada tema va una anotación de cobertura, que sale de los informes y no de la impresión que dejan. Nuestra función la calcula fuente a fuente.

Primer tema: la talla de la zapatilla. Bien apoyado, por dos fuentes que terminaron: dieciséis devoluciones y cuatro tickets. Con una nota: las reseñas no estaban disponibles. Segundo tema: pérdidas y roturas en el transporte. Comprobado, sin casos en el registro de envíos, con treinta envíos revisados. Tercero: la opinión de los clientes en las reseñas. Hueco, porque la fuente no estaba disponible.

Fíjate en lo que gana quien lee. La conclusión principal, que el problema es la talla de una zapatilla, viene con su apoyo a la vista. Lo comprobado sin casos no se confunde con lo que no se pudo mirar. Y el hueco está escrito: si mañana alguien pregunta qué opinan los clientes en las reseñas, la respuesta honesta es que todavía no lo sabemos.

Esto, tal cual, no aparece en la documentación. Lo más cercano está en la guía de prompts, en el apartado de investigación: pide verificar la información en varias fuentes y llevar en las notas el nivel de confianza. Las anotaciones de cobertura son una forma concreta de hacerlo, con una regla escrita en vez de una impresión.

**7 · Repaso y práctica**

Cuatro ideas para llevarte. No poder mirar no es lo mismo que mirar y no encontrar nada, y el informe tiene que dejarlo claro. Un error útil lleva su tipo, lo que se intentó, lo parcial y las alternativas. El subagente arregla lo pasajero, con tope, y sube solo lo demás. Y la síntesis dice qué está bien apoyado y dónde quedan huecos.

Tres preguntas para comprobar que lo tienes. Una: un subagente devuelve cero resultados sin decir cuántos registros revisó; ¿qué puede concluir el coordinador? Dos: el servicio de reseñas cae después de tres intentos; ¿qué campo del informe evita que el coordinador vuelva a encargar lo mismo enseguida? Tres: ¿por qué cancelar toda la investigación por una fuente caída es peor que seguir sin ella?

La práctica. Ejecuta en local el ensayo de la demo. Cambia el servicio de tickets para que se corte tres veces en vez de una, y mira qué informe sube ahora, qué parciales lleva y cómo cambia la fila de la talla en la cobertura. Después añade un tema nuevo, por ejemplo los reembolsos, y decide qué fuentes lo apoyarían.

En el siguiente vídeo cambiamos de escenario: cómo no perder el hilo cuando el agente explora un código grande. Contexto al explorar código grande.

</details>

