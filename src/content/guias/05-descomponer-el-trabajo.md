---
title: "Vídeo 05 · Descomponer el trabajo"
description: "Dos formas de partir un trabajo grande: una cadena fija de prompts, con la revisión de un cambio que cruza tres ficheros, y un plan que se adapta, con un encargo abierto de añadir tests. Qué dice hoy la documentación y cómo elegir."
ruta: "claude-certified-architect"
orden: 5
duracion: "17 min"
video: "05-descomponer-el-trabajo.mp4"
subtitulos: "/subtitulos/claude-certified-architect/05-descomponer-el-trabajo.es.vtt"
---

Dos formas de partir un trabajo grande: una cadena fija de prompts, con la revisión de un cambio que cruza tres ficheros, y un plan que se adapta, con un encargo abierto de añadir tests. Qué dice hoy la documentación y cómo elegir.

<p class="guia__nota">Dura 17 min. Los títulos de cada capítulo saltan a ese punto del vídeo.</p>

> **Sobre la demo:** `revision.py` no se ha ejecutado contra Claude: lo que se cuenta de cada pasada es lo que se espera que encuentre. En local, sin API, sí se han ejecutado `comprobar_tienda.py` (de ahí salen los importes) y `revision.py --prompts` (parte el cambio y monta los prompts). Los dos planes del capítulo 4 son un esquema nuestro, no una salida observada.

## Resumen por capítulos

### 1 · Dos formas de partir un trabajo

<p><button type="button" class="ir-a" data-t="17">▶ Ir a 0:17</button></p>

- **El problema:** encargos como «revisa este cambio» o «añade tests a la tienda» salen a medias. No es que el modelo no sepa hacerlos: son grandes, y un trabajo grande pedido de una vez se queda corto justo donde más importaba. Hay que partirlo; lo interesante es cómo.

| | Cadena fija de pasos (encadenar prompts) | Descomposición que se adapta |
|---|---|---|
| Qué es | Decides de antemano cuántos pasos hay, en qué orden y qué recibe cada uno. Cada paso es una llamada aparte al modelo y la salida de uno entra en el siguiente | No escribes los pasos por adelantado. El agente mira primero, decide qué hacer y cambia el plan según lo que descubre |
| Quién decide el siguiente paso | Tu código; el modelo solo hace el trabajo de cada eslabón | El modelo, como en el bucle del vídeo 01, donde ya decide en cada vuelta qué herramienta pedir |
| A favor | Previsible: sabes cuántas llamadas hará, puedes mirar cada salida intermedia y repetir la misma revisión mañana con otro cambio | Encaja cuando no sabes qué te vas a encontrar |
| En contra | No puede reaccionar a algo que nadie había previsto | No sabes de antemano cuántos pasos tendrá |

- **Ninguna es mejor siempre.** Hoy, las dos con la tienda: la revisión de un cambio que toca tres ficheros, con una cadena (una pasada por fichero y una de integración); un encargo abierto, añadir tests, con un plan que cambia a mitad; lo que dice hoy la documentación; y cómo elegir.

### 2 · Un cambio que cruza tres ficheros

<p><button type="button" class="ir-a" data-t="124">▶ Ir a 2:04</button></p>

- **El código de la tienda**, tres ficheros pequeños: el carrito guarda las líneas del pedido y calcula el subtotal y el peso; el envío calcula cuánto cuesta mandarlo (gratis a partir de 50 €, con las tarifas del vídeo 01); el ticket junta las dos cosas y saca el total.
- **El cambio**, según su mensaje: «unidades por línea en el carrito y recargo para envíos a islas». El carrito acepta unidades, el envío suma un recargo si el destino es Baleares o Canarias y el ticket enseña cuántas unidades hay de cada producto.
- **Lo que el mensaje no cuenta:** en el carrito, el subtotal pasa a devolverse con IVA, porque así se enseña en la web. Leído solo, el fichero está bien: el comentario de la función dice «con IVA» y la función hace eso.
- **El problema está en líneas que nadie ha tocado.** El envío sigue esperando el subtotal sin IVA (lo dice su comentario). Y el ticket sigue calculando el IVA sobre el subtotal del carrito, que ahora ya lo lleva.
- **Comprobado en local, sin modelo**, con dos puzles y un juego de cartas que van a Jaén (42 € sin IVA, 2,4 kg):

| | Antes del cambio | Después del cambio |
|---|---|---|
| Subtotal que da el carrito | 42,00 € (sin IVA) | 50,82 € (con IVA) |
| Envío | 6,11 € | 0,00 €: el subtotal con IVA pasa de 50 € |
| IVA | 8,82 € | 10,67 €: se cobra dos veces |
| Total | 56,93 € | 61,49 € |

- **Cada pieza, probada sola, sigue dando lo correcto:** el envío de ese pedido, con su subtotal sin IVA, sigue costando 6,11 €.
- **Dos clases de fallo.** Los **locales** se ven leyendo un fichero: un dato sin comprobar, un caso límite. Los **de integración** solo aparecen al poner dos ficheros juntos: lo que uno supone de lo que le pasa el otro. Una buena revisión tiene que encontrar las dos.
- **La forma ingenua:** los tres ficheros, el diff entero y «revisa esto» en un único prompt. El riesgo es que la atención se reparta: comenta un poco de cada fichero, no entra a fondo en ninguno, y lo que solo se ve entre ficheros se pierde. Cuantos más ficheros, más se diluye.
- **La alternativa, una cadena de pasadas:**
  1. **Una pasada local por fichero** (aquí, tres): el modelo ve ese fichero, su parte del diff y nada más, y busca lo que se encuentra dentro del fichero.
  2. **Una pasada de integración aparte:** ve los tres ficheros a la vez y lo que encontraron las pasadas locales, pero su pregunta es otra: qué supone cada fichero de lo que le pasa otro (unidades, impuestos, el contrato de cada función).
- **Por qué separar las pasadas:** cada una tiene un único foco. La local no gasta atención en el resto del código; la de integración no se entretiene con los fallos locales, porque ya están encontrados y se le pide que no los repita.
- **Y una ventaja que no depende del modelo:** cada pasada es una llamada separada, así que puedes guardar su salida, mirarla y compararla. Si algo se escapa, sabes en qué eslabón buscar; y mañana, con otro cambio, la misma cadena hace la misma revisión.

### 3 · La cadena, en código

<p><button type="button" class="ir-a" data-t="347">▶ Ir a 5:47</button></p>

- **Un script de Python con el SDK de Anthropic** (`anthropic`), sin ejecutar contra Claude. Lo que no llama a la API (partir el cambio y montar los prompts) sí se ha ejecutado en local.
- **Primer eslabón, sin modelo:** `partir_cambio()` recorre los ficheros de la versión nueva, los compara con los de la anterior y saca una pieza por cada fichero que ha cambiado, con su diff y su contenido completo. Aquí, tres piezas: carrito, envío y ticket.
- **El prompt de la pasada local** lleva el mensaje del cambio, el fichero y su diff, cada cosa en su etiqueta XML (`<cambio>`, `<fichero>`, `<diff>`). La guía de buenas prácticas de la documentación recomienda envolver cada tipo de contenido en su etiqueta, porque reduce las malas interpretaciones. La instrucción es estrecha: revisa solo este fichero y, si no encuentras nada, dilo.
- **El prompt de integración** lleva los tres ficheros en una etiqueta y los hallazgos de cada pasada local en otra. Al final, la pregunta: busca solo problemas entre ficheros, no repitas los locales y, para cada problema, di qué ficheros están implicados y un pedido de ejemplo que lo muestre.
- **Cada eslabón es la misma llamada** a la API de mensajes: el modelo, el límite de salida, un prompt de sistema corto y un mensaje. Y vuelve el vídeo 01: si la respuesta no termina con `stop_reason: end_turn` (el campo que dice por qué paró el modelo; `end_turn` significa «he terminado»), la cadena se para. Un eslabón cortado a medias no debe alimentar al siguiente.
- **La función que lo junta** crea el cliente, parte el cambio, hace la pasada local de cada pieza guardando lo que encuentra y termina con la de integración: cuatro llamadas. El orden está escrito en el código; el modelo no decide qué viene después.
- **Lo que se espera de cada pasada:**

| Pasada | Qué puede encontrar |
|---|---|
| Carrito | Un fallo local: acepta unidades a cero o negativas sin comprobarlas. Como mucho, avisar de que el subtotal ha cambiado de significado, pero no ve quién lo usa |
| Envío y ticket | No pueden ver los fallos entre ficheros: a cada una le falta la otra mitad |
| Integración | La única con las tres piezas delante: que el envío compara un subtotal con IVA con un umbral pensado sin IVA, y que el ticket cobra el IVA dos veces. El pedido de ejemplo puede ser el de Jaén |

- **Un detalle práctico:** aquí los tres ficheros estaban en el cambio. Pero si un fichero que no ha cambiado usa algo que sí ha cambiado, también tiene que entrar en la pasada de integración. Si esa pasada no lo ve, no puede encontrar el fallo de la junta.

### 4 · Un encargo abierto: añade tests a la tienda

<p><button type="button" class="ir-a" data-t="518">▶ Ir a 8:38</button></p>

- **Aquí una cadena fija no sirve:** no sabemos qué ficheros importan más, qué depende de qué ni qué aparecerá al escribir el primer test.
- **Lo que sí se fija es la forma de trabajar.** Antes de escribir ningún test, el encargo pide:
  1. **Mapear la estructura:** qué ficheros hay y qué función llama a cuál.
  2. **Decidir qué importa más:** dónde un fallo le cuesta dinero al cliente o a la tienda.
  3. **Escribir un plan con prioridades** en un fichero, `PLAN.md`.
- **Y una regla más:** si descubre una dependencia o un supuesto que cambia el orden, actualiza el plan antes de seguir y apunta qué ha descubierto. Esa regla convierte una lista de tareas en un plan que se adapta; sin ella, el agente seguiría su lista aunque el terreno hubiera cambiado.
- **El mapa:** el ticket llama al carrito para el subtotal y el peso, y al envío pasándole ese subtotal. Primera versión razonable del plan: primero el envío (decide cuánto se cobra y no depende de nadie), después el carrito y al final el ticket.
- **Cómo se espera que vaya** (esquema nuestro). Para el test del umbral de envío gratis, el agente necesita saber qué subtotal le llega al envío. El comentario dice «sin IVA»; para comprobarlo, busca quién llama a la función y ve que el ticket le pasa el subtotal del carrito, que desde el cambio va con IVA. Ha aparecido una dependencia que el plan no tenía.
- **El plan cambia:** sube al primer puesto algo que no estaba, decidir qué significa el subtotal (con IVA o sin IVA), que es una decisión de negocio y la toma una persona, con un test que fije ese contrato entre el carrito y el envío. El ticket también sube, con el pedido de Jaén, que debe sumar 56,93 €.
- **El plan de partida no era malo:** era el mejor posible con lo que se sabía. Lo cambió un descubrimiento a mitad del trabajo. Una cadena fija habría seguido con el carrito y el ticket tal como estaba escrito.
- **Las tres piezas que lo hacen posible** (un agente real puede llegar al mismo sitio por otro camino): mapear antes de actuar; ordenar por impacto, no por el orden alfabético de los ficheros; y dejar el plan escrito fuera de la cabeza del agente, donde se pueda revisar y cambiar.
- **La documentación apoya la última:** para trabajos que ocupan varias ventanas de contexto, su guía de buenas prácticas propone llevar el estado en ficheros (los tests en un formato estructurado como `tests.json`, notas de progreso en texto libre y git como registro de lo hecho). Y para investigaciones complejas pide revisar con regularidad el propio enfoque y el plan.

### 5 · Lo que dice hoy la documentación

<p><button type="button" class="ir-a" data-t="698">▶ Ir a 11:38</button></p>

- **Sin página propia.** A noviembre de 2026, la documentación de Claude trata el encadenado de prompts en un apartado de su guía de buenas prácticas, junto a las demás técnicas de prompts.
- **Cuándo sigue siendo útil, según ese apartado:** con el razonamiento adaptativo y la orquestación de subagentes (agentes a los que otro encarga una parte del trabajo), Claude resuelve por dentro la mayor parte del razonamiento de varios pasos. El encadenado explícito (partir una tarea en llamadas sucesivas a la API) sirve cuando necesitas **inspeccionar las salidas intermedias** o **imponer una estructura concreta**. La revisión de la tienda cumple las dos: queremos ver lo que dice cada pasada e imponer el orden.
- **Autocorrección:** el mismo apartado la nombra como el patrón de encadenado más común. Un borrador, una revisión contra unos criterios y una mejora a partir de esa revisión, cada paso en una llamada aparte que puedes registrar, evaluar o bifurcar.
- **En Claude Code, los workflows dinámicos:** scripts de JavaScript que escribe Claude y que un runtime ejecuta en segundo plano, lanzando subagentes. Uno de sus ejemplos revisa cada fichero cambiado con un revisor por fichero y pasa después todos los hallazgos a un agente que los ordena y quita los duplicados.
- **La diferencia con nuestra cadena:** esa última pasada junta y ordena lo que ya encontraron los revisores; la nuestra, además, busca lo que ningún revisor por fichero podía ver. Si usas ese patrón para revisar cambios, pídele a la pasada final también el trabajo de integración.
- **La pregunta de la tabla de esa página:** ¿quién decide qué se ejecuta después? Con subagentes, Claude, turno a turno; con un workflow, el script. Y trae ejemplos que mezclan las dos cosas, como un script que sigue corrigiendo hasta que pasa la comprobación de tipos, o hasta que dos rondas seguidas no avanzan.
- **En resumen:** lo que enseña la guía de la certificación sigue en pie (encadenar prompts existe y es útil para lo previsible). Lo que ha cambiado es dónde vive: buena parte del razonamiento de varios pasos Claude lo resuelve hoy por dentro, y lo grande y repetible, la documentación de Claude Code ya lo lleva a scripts que orquestan subagentes.

### 6 · Cuándo cada uno

<p><button type="button" class="ir-a" data-t="839">▶ Ir a 13:59</button></p>

- **La pregunta que sirve casi siempre:** ¿sabes de antemano qué pasos hay? Si los sabes y se repiten de un trabajo a otro, una cadena fija. Si dependen de lo que vayas encontrando, una descomposición que se adapta.

| | Cadena fija | Plan adaptativo |
|---|---|---|
| Caso típico | Una revisión de código: lo local de cada fichero, lo que cruza ficheros y quizá seguridad o rendimiento en pasadas propias. Cambia el código, no la forma de la revisión, y quieres comparar la de hoy con la de la semana pasada | Una investigación abierta: añadir tests a un código que no conoces, encontrar por qué falla algo en producción, entender un sistema heredado. El primer paso es mirar, y lo que veas decide el segundo |
| Cuántas llamadas | Las sabes: en la revisión de la tienda, cuatro | No lo sabes de antemano: ponle redes de seguridad, como el tope de vueltas o de gasto del vídeo 01 |

- **Muchas veces se combinan.** Dentro de un plan adaptativo, un paso puede ser una cadena: cuando el agente decide revisar un cambio, lanza la revisión por ficheros y la de integración. Y al revés: una cadena puede tener un eslabón que se repite hasta que algo pasa, como el ejemplo de la documentación que corrige hasta que la comprobación de tipos pasa.
- **En los dos casos,** cada paso que añades es una llamada más que pagar y que esperar.

### 7 · Repaso y práctica

<p><button type="button" class="ir-a" data-t="935">▶ Ir a 15:35</button></p>

- **Cuatro ideas para llevarte:**
  - Un trabajo grande hay que partirlo, y la pregunta es cómo.
  - En una cadena fija, el siguiente paso lo decide tu código; en un plan adaptativo, el modelo.
  - Una revisión grande se parte en pasadas locales por fichero y una pasada aparte entre ficheros.
  - Un encargo abierto empieza por mapear, sigue con un plan por prioridades y cambia ese plan cuando descubre algo.
- **Tres preguntas para comprobar que lo tienes:**
  1. En la revisión de la tienda, ¿por qué la pasada del envío no podía encontrar el fallo del umbral de envío gratis?
  2. ¿Qué tiene que recibir la pasada de integración, además de los ficheros cambiados?
  3. Te piden migrar una base de código que no conoces: ¿empiezas con una cadena fija o con un plan?
- **Práctica:** coge un cambio tuyo que toque al menos tres ficheros y escribe una cadena como la de la demo: una pasada por fichero y una de integración. Antes de ejecutarla, apunta qué esperas que encuentre cada pasada; después, compáralo con lo que salió de verdad.
- **Próximo vídeo:** una sola sesión de trabajo y qué hacer con ella cuando se interrumpe: reanudarla, bifurcarla o empezar de nuevo.

## Código y comandos

El código de las ventanas de terminal del vídeo. La tienda está en dos carpetas, `tienda/antes/` y `tienda/despues/`; `revision.py` usa el paquete `anthropic`.

### tienda/despues · las líneas que chocan

```python
# carrito.py: lo que cambia
IVA = 0.21


class Carrito:
    …
    def subtotal(self) -> float:
        """Importe de los productos con IVA, como se enseña en la web."""
        base = sum(precio * u for _, precio, _, u in self.lineas)
        return round(base * (1 + IVA), 2)

# envio.py: sin tocar
def calcular_envio(destino: str, peso_kg: float, subtotal: float) -> float:
    """subtotal: importe de los productos sin IVA. Gratis desde ENVIO_GRATIS_DESDE."""
    if subtotal >= ENVIO_GRATIS_DESDE:
        return 0.0
    recargo = RECARGO_ISLAS if destino in ISLAS else 0.0
    return round(TARIFA_BASE + TARIFA_POR_KG * peso_kg + recargo, 2)

# ticket.py: sin tocar en lo que importa
def generar_ticket(carrito: Carrito, destino: str) -> list[str]:
    base = carrito.subtotal()
    iva = round(base * IVA, 2)
    envio = calcular_envio(destino, carrito.peso_kg(), base)
    …
```

- El carrito devuelve el subtotal con IVA; el envío lo sigue esperando sin IVA, como dice su comentario.
- El ticket calcula el IVA sobre un importe que ya lo lleva y le pasa ese mismo importe al envío.

### comprobar_tienda.py · el pedido de Jaén, antes y después (en local, sin modelo)

```text
python3 comprobar_tienda.py
== antes
carrito.subtotal(): 42.0
calcular_envio con 42,00 sin IVA: 6.11
…
Base: 42.00 €
IVA: 8.82 €
Envío: 6.11 €
Total: 56.93 €

== despues
carrito.subtotal(): 50.82
calcular_envio con 42,00 sin IVA: 6.11
…
Base: 50.82 €
IVA: 10.67 €
Envío: 0.00 €
Total: 61.49 €
```

El mismo pedido: sin envío y con el IVA cobrado dos veces después del cambio, aunque `calcular_envio` con su subtotal sin IVA sigue dando 6,11 €.

### revision.py · la cadena entera

```python
"""Revisar un cambio de la tienda con una cadena fija de prompts. SIN EJECUTAR contra Claude.

Una pasada por cada fichero cambiado y, al final, una pasada de integración entre ficheros.
uso: python3 revision.py             cuatro llamadas: tres por fichero y una de integración
     python3 revision.py --prompts   solo parte el cambio y monta los prompts, sin API
"""
import difflib
import sys
from pathlib import Path

TIENDA = Path(__file__).parent / "tienda"
CAMBIO = "Unidades por línea en el carrito y recargo para envíos a islas."
MODELO = "…"  # el identificador del modelo que uses
SISTEMA = "Revisas código Python de una tienda en línea. Respondes en español y vas al grano."


def partir_cambio() -> list[dict]:
    """Una pieza por fichero cambiado: su diff y su contenido nuevo."""
    piezas = []
    for nuevo in sorted((TIENDA / "despues").glob("*.py")):
        viejo = (TIENDA / "antes" / nuevo.name).read_text().splitlines()
        texto = nuevo.read_text()
        lineas = difflib.unified_diff(viejo, texto.splitlines(), f"antes/{nuevo.name}",
                                      f"despues/{nuevo.name}", lineterm="")
        diff = "\n".join(lineas)
        if diff:
            piezas.append({"fichero": nuevo.name, "diff": diff, "contenido": texto})
    return piezas


def prompt_fichero(pieza: dict) -> str:
    """Pasada local: este fichero y nada más."""
    return (
        f"<cambio>{CAMBIO}</cambio>\n"
        f'<fichero ruta="{pieza["fichero"]}">\n{pieza["contenido"]}</fichero>\n'
        f"<diff>\n{pieza['diff']}\n</diff>\n\n"
        "Revisa solo este fichero. Busca errores de lógica, casos límite y datos sin validar "
        "en lo que ha cambiado. Para cada hallazgo: línea, problema y gravedad. "
        "Si no encuentras ninguno, escribe «sin hallazgos»."
    )


def prompt_integracion(piezas: list[dict], hallazgos: dict) -> str:
    """Pasada entre ficheros: todos los ficheros y lo que encontraron las pasadas locales."""
    ficheros = "\n".join(f'<fichero ruta="{p["fichero"]}">\n{p["contenido"]}</fichero>'
                         for p in piezas)
    locales = "\n".join(f'<hallazgos fichero="{f}">\n{h}\n</hallazgos>'
                        for f, h in hallazgos.items())
    return (
        f"<cambio>{CAMBIO}</cambio>\n<ficheros>\n{ficheros}\n</ficheros>\n"
        f"<revision_por_fichero>\n{locales}\n</revision_por_fichero>\n\n"
        "Busca solo problemas entre ficheros: qué supone cada fichero de lo que le pasa otro "
        "(unidades, impuestos, contratos de funciones). No repitas los hallazgos locales. "
        "Para cada problema: ficheros implicados, qué falla y un pedido que lo muestre."
    )


def pedir(cliente, prompt: str) -> str:
    """Una llamada de la cadena. Si no termina con end_turn, la cadena se para aquí."""
    respuesta = cliente.messages.create(
        model=MODELO, max_tokens=16000, system=SISTEMA,
        messages=[{"role": "user", "content": prompt}],
    )
    if respuesta.stop_reason != "end_turn":
        raise RuntimeError(f"La pasada paró por {respuesta.stop_reason}")
    return "".join(b.text for b in respuesta.content if b.type == "text")


def revisar() -> str:
    """La cadena entera. El orden lo decide este código, no el modelo."""
    import anthropic  # aquí dentro: el modo --prompts no necesita el SDK
    cliente = anthropic.Anthropic()  # la clave la lee el SDK del entorno
    piezas, hallazgos = partir_cambio(), {}
    for pieza in piezas:  # pasadas locales, un fichero cada vez
        hallazgos[pieza["fichero"]] = pedir(cliente, prompt_fichero(pieza))
        print(f"## {pieza['fichero']}\n{hallazgos[pieza['fichero']]}\n")
    return pedir(cliente, prompt_integracion(piezas, hallazgos))  # pasada entre ficheros


def ensenar_prompts():
    """Lo que se hace en local, sin API: partir el cambio y montar los prompts."""
    piezas = partir_cambio()
    for pieza in piezas:
        print(f"===== pasada local: {pieza['fichero']}\n{prompt_fichero(pieza)}\n")
    vacios = {p["fichero"]: "(aquí van los hallazgos de su pasada local)" for p in piezas}
    print(f"===== pasada de integración\n{prompt_integracion(piezas, vacios)}")
    print(f"\n{len(piezas)} pasadas locales y 1 de integración: {len(piezas) + 1} llamadas")


if __name__ == "__main__":
    if "--prompts" in sys.argv:
        ensenar_prompts()
    else:
        print("## Integración\n" + revisar())
```

- `partir_cambio()`: el primer eslabón no usa el modelo.
- `prompt_fichero()` y `prompt_integracion()`: cada tipo de contenido en su etiqueta XML; la pasada de integración recibe los ficheros y los hallazgos locales, y se le pide no repetirlos.
- `pedir()`: si una pasada no termina con `end_turn`, la cadena se para.
- `revisar()`: tres pasadas locales y una de integración, en el orden que fija el código. `python3 revision.py --prompts` solo parte el cambio y enseña los prompts, sin API.

### encargo-abierto.md · el encargo para el agente

```text
Añade tests a la tienda de tienda/despues/. Antes de escribir ninguno:
1. Mapea la estructura: qué ficheros hay y qué función llama a cuál.
2. Decide qué importa más: dónde un fallo cuesta dinero al cliente o a la tienda.
3. Escribe el plan en PLAN.md, por prioridad, con una línea de por qué.
Después trabaja punto a punto y marca en PLAN.md lo que termines.
Si descubres una dependencia o un supuesto que cambia el orden, actualiza
PLAN.md antes de seguir y apunta qué descubriste.
```

Un encargo para Claude Code o el Agent SDK. Fija la forma de trabajar, no los pasos; la última regla es la que hace que el plan se adapte.

### PLAN.md · primera y segunda versión (esquema nuestro)

```text
# Primera versión
1. envio.py    umbral de envío gratis, tarifa por peso, recargo de islas
               por qué: decide cuánto se cobra y no depende de nadie
2. carrito.py  subtotal y peso con unidades
3. ticket.py   el total del ticket

# Segunda versión, tras el descubrimiento
1. NUEVO  contrato de subtotal: ¿con IVA o sin IVA? Lo decide una persona.
          test de contrato entre carrito y envío
2. SUBE   ticket.py: el pedido de 42,00 € a Jaén suma 56,93 €
3.        envio.py: umbral, tarifa e islas
4.        carrito.py: unidades a cero o negativas
descubierto: ticket depende de lo que signifique subtotal; probar envío solo no lo ve
```

No son una salida observada: es el plan que se espera, antes y después de descubrir que el ticket le pasa al envío un subtotal con IVA.

## Fuentes

Documentación leída el 25 de noviembre de 2026:

- [Buenas prácticas de prompts](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices): encadenar prompts complejos, estructurar con etiquetas XML, trabajos que ocupan varias ventanas de contexto, gestión del estado e investigación.
- [Introducción a la ingeniería de prompts](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview): todas las técnicas, encadenado incluido, están en la guía de buenas prácticas.
- [Workflows en Claude Code](https://code.claude.com/docs/en/workflows): qué es un workflow dinámico, cuándo usarlo y los ejemplos de revisar cada fichero cambiado y de corregir hasta que pase una comprobación.
- [Subagentes en Claude Code](https://code.claude.com/docs/en/sub-agents): encadenar subagentes.
- [Motivos de parada](https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons): `stop_reason` y `end_turn`, del vídeo 01.

## Transcripción

<details>
<summary>Ver la transcripción de la locución</summary>

Texto de la locución tal como se dice en el vídeo (los nombres de fichero y de campo se leen en voz alta: «punto md» es <code>.md</code>).

**1 · Dos formas de partir un trabajo**

Hay encargos que le das a un agente y salen a medias. Revisa este cambio. Añade tests a la tienda. No es que el modelo no sepa hacerlos. Es que son grandes, y un trabajo grande pedido de una vez se queda corto justo donde más importaba. La solución es partirlo. Lo interesante es cómo.

Hay dos formas. La primera es una cadena fija de pasos. Tú decides de antemano cuántos pasos hay, en qué orden van y qué recibe cada uno. Cada paso es una llamada aparte al modelo, y la salida de uno entra en el siguiente. A esto se le llama encadenar prompts.

La segunda es una descomposición que se adapta. No escribes los pasos por adelantado. El agente mira primero, decide qué hacer y cambia el plan según lo que va descubriendo. Los pasos salen por el camino, y algunos no los habrías previsto nunca.

La diferencia de fondo está en quién decide el siguiente paso. En el vídeo uno vimos que, dentro del bucle, el modelo decide en cada vuelta qué herramienta pedir. Eso ya es descomponer sobre la marcha. En una cadena fija, el siguiente paso lo decide tu código, y el modelo solo hace el trabajo de cada eslabón.

Ninguna de las dos es mejor siempre. La cadena es previsible: sabes cuántas llamadas hará, puedes mirar cada salida intermedia y repetir la misma revisión mañana con otro cambio. El plan adaptativo encaja cuando no sabes qué te vas a encontrar, porque una cadena fija no puede reaccionar a algo que nadie había previsto.

Hoy vamos a ver las dos con la tienda. Primero, la revisión de un cambio que toca tres ficheros, hecha con una cadena: una pasada por fichero y una pasada de integración. Después, un encargo abierto, añadir tests, con un plan que cambia a mitad. Luego, lo que dice hoy la documentación. Y al final, cómo elegir.

**2 · Un cambio que cruza tres ficheros**

El caso es el código de la tienda, con tres ficheros pequeños. El carrito guarda las líneas del pedido y calcula el subtotal y el peso. El envío calcula cuánto cuesta mandarlo, con las tarifas del vídeo uno: gratis a partir de cincuenta euros. Y el ticket junta las dos cosas y saca el total.

Llega un cambio. Su mensaje dice: unidades por línea en el carrito y recargo para envíos a islas. Toca los tres ficheros. El carrito acepta unidades. El envío suma un recargo si el destino es Baleares o Canarias. Y el ticket enseña cuántas unidades hay de cada producto.

Pero el cambio hace algo más que el mensaje no cuenta. En el carrito, el subtotal pasa a devolverse con iva, porque así se enseña en la web. Leído solo, el fichero del carrito está bien. El comentario de la función dice con iva, y la función hace exactamente eso.

El problema está en los otros dos ficheros, en líneas que nadie ha tocado. El envío sigue esperando el subtotal sin iva: lo dice su propio comentario. Y el ticket sigue calculando el iva sobre el subtotal del carrito, como hacía antes. Solo que ahora lo calcula sobre un importe que ya lo lleva.

Lo hemos comprobado en local, sin ningún modelo, con un pedido de dos puzles y un juego de cartas que va a Jaén. Son cuarenta y dos euros sin iva y dos kilos cuatrocientos. Antes del cambio, el ticket sumaba cincuenta y seis euros con noventa y tres, con seis euros con once de envío.

Después del cambio, el mismo pedido suma sesenta y un euros con cuarenta y nueve. El subtotal con iva pasa de cincuenta, así que el envío sale gratis, y el iva se cobra dos veces. Y lo curioso es que cada pieza, probada sola, sigue dando lo correcto: el envío de ese pedido, con su subtotal sin iva, sigue costando seis euros con once.

Esto es lo que hace difícil revisar un cambio grande. Hay dos clases de fallo. Los locales se ven leyendo un fichero: un dato sin comprobar, un caso límite. Los de integración solo aparecen al poner dos ficheros juntos: lo que uno supone de lo que le pasa el otro. Una buena revisión tiene que encontrar las dos clases.

La forma ingenua es pegarlo todo en un único prompt: los tres ficheros, el diff entero y una orden, revisa esto. El riesgo es que la atención se reparta. La revisión comenta un poco de cada fichero, no entra a fondo en ninguno, y lo que solo se ve entre ficheros se pierde entre todo lo demás. Cuantos más ficheros, más se diluye.

La alternativa es partir la revisión en una cadena de pasadas. Primero, una pasada local por cada fichero: el modelo ve ese fichero, su parte del diff y nada más. Ahí busca lo que se puede encontrar dentro del fichero. Con tres ficheros cambiados, son tres pasadas.

Después, una pasada aparte de integración. Esta sí ve los tres ficheros a la vez, junto con lo que encontraron las pasadas locales. Pero su pregunta es otra. No qué falla dentro de cada fichero, sino qué supone cada uno de lo que le pasa otro: unidades, impuestos, el contrato de cada función.

¿Por qué separar las pasadas en vez de pedir las dos cosas en un solo prompt? Porque cada pasada tiene un único foco. La local no gasta atención en el resto del código. La de integración no se entretiene con los fallos locales, porque ya están encontrados y se le pide que no los repita. Cada llamada hace un trabajo pequeño y bien delimitado.

Y hay otra ventaja que no depende del modelo. Cada pasada es una llamada separada, así que puedes guardar su salida, mirarla y compararla. Si algo se escapa, sabes en qué eslabón buscar. Y mañana, con otro cambio, la misma cadena hace la misma revisión.

**3 · La cadena, en código**

Vamos al código. Es un script de Python con el SDK de Anthropic, y no lo hemos ejecutado contra Claude. Lo que no llama a la API sí lo hemos ejecutado en local: partir el cambio y montar los prompts. Lo que te cuente de cada pasada es lo que se espera que encuentre, no una salida que hayamos visto.

El primer eslabón no usa el modelo. La función partir cambio recorre los ficheros de la versión nueva, los compara con los de la anterior y saca una pieza por cada fichero que ha cambiado, con su diff y su contenido completo. Aquí salen tres piezas: carrito, envío y ticket.

El prompt de la pasada local lleva el mensaje del cambio, ese fichero y su diff, cada cosa dentro de su propia etiqueta XML. La guía de buenas prácticas de la documentación recomienda envolver cada tipo de contenido en su etiqueta, porque reduce las malas interpretaciones. Y la instrucción es estrecha: revisa solo este fichero, y si no encuentras nada, dilo.

El prompt de integración lleva los tres ficheros dentro de una etiqueta, y los hallazgos de cada pasada local en otra. Al final va la pregunta: busca solo problemas entre ficheros, no repitas los locales, y para cada problema di qué ficheros están implicados y un pedido de ejemplo que lo muestre.

Cada eslabón es la misma llamada a la API de mensajes: el modelo, el límite de salida, un prompt de sistema corto y un mensaje. Y aquí vuelve lo que vimos en el vídeo uno. Si la respuesta no termina con stop reason end turn, la cadena se para. Un eslabón cortado a medias no debe alimentar al siguiente.

La función que lo junta todo es corta. Crea el cliente, parte el cambio, hace la pasada local de cada pieza guardando lo que encuentra y termina con la pasada de integración. Tres pasadas locales y una de integración: cuatro llamadas. Fíjate en que el orden está escrito en el código. El modelo no decide qué viene después.

¿Qué se espera que encuentre cada pasada? La del carrito tiene un fallo local a su alcance: acepta unidades a cero o negativas sin comprobarlas. Como mucho, puede avisar de que el subtotal ha cambiado de significado, pero no ve quién lo usa. Las pasadas del envío y del ticket, cada una con su fichero, no pueden ver los fallos entre ficheros: les falta la otra mitad.

La pasada de integración es la única que tiene delante las tres piezas. Lo que se espera es que encuentre los dos fallos: que el envío compara un subtotal con iva con un umbral pensado sin iva, y que el ticket cobra el iva dos veces. Y el pedido de ejemplo que le pedimos en el prompt puede ser justo el que comprobamos en local.

Un detalle práctico. Aquí los tres ficheros estaban en el cambio. Pero si un fichero que no ha cambiado usa algo que sí ha cambiado, también tiene que entrar en la pasada de integración. Si esa pasada no lo ve, no puede encontrar el fallo que hay en la junta.

**4 · Un encargo abierto: añade tests a la tienda**

Segundo caso. Le pedimos a un agente: añade tests a la tienda. Aquí una cadena fija no sirve, porque no sabemos de antemano qué pasos hay. No sabemos qué ficheros importan más, ni qué depende de qué, ni qué nos vamos a encontrar al escribir el primer test.

Lo que sí podemos fijar es la forma de trabajar. El encargo pide tres cosas antes de escribir ningún test. Mapear la estructura: qué ficheros hay y qué función llama a cuál. Decidir qué importa más: dónde un fallo le cuesta dinero al cliente o a la tienda. Y escribir un plan con prioridades en un fichero, plan punto eme de.

Y una regla más: si descubre una dependencia o un supuesto que cambia el orden, actualiza el plan antes de seguir y apunta qué ha descubierto. Esa regla es la que convierte una lista de tareas en un plan que se adapta. Sin ella, el agente seguiría su lista aunque el terreno hubiera cambiado.

El mapa de la tienda es pequeño. El ticket llama al carrito para el subtotal y el peso, y llama al envío pasándole ese subtotal. Con eso, una primera versión razonable del plan sería esta: primero el envío, porque decide cuánto se cobra y no depende de nadie; después el carrito; y al final el ticket.

Así es como se espera que vaya. El agente empieza por el envío. Para escribir el test del umbral de envío gratis necesita saber qué subtotal le llega. El comentario de la función dice sin iva. Para comprobarlo, busca quién la llama, y ve que el ticket le pasa el subtotal del carrito, que desde el cambio va con iva. Ha aparecido una dependencia que el plan no tenía.

Entonces el plan debería cambiar. Sube al primer puesto algo que no estaba: decidir qué significa el subtotal, con iva o sin iva, que es una decisión de negocio y la toma una persona, y un test que fije ese contrato entre el carrito y el envío. El ticket también sube, con el pedido de Jaén, que debe sumar cincuenta y seis euros con noventa y tres.

Fíjate en lo que ha pasado. El plan de partida no era malo: era el mejor posible con lo que se sabía. Lo que lo cambió fue un descubrimiento a mitad del trabajo. Una cadena fija habría seguido con el carrito y el ticket tal como estaba escrito. Un plan adaptativo cambia de orden cuando el trabajo se lo pide.

Todo esto es un esquema nuestro: un agente real puede llegar al mismo sitio por otro camino. Lo importante son las tres piezas que lo hacen posible. Mapear antes de actuar. Ordenar por impacto, no por el orden alfabético de los ficheros. Y dejar el plan escrito fuera de la cabeza del agente, donde se pueda revisar y cambiar.

Esa última pieza la apoya la documentación. Para trabajos que ocupan varias ventanas de contexto, su guía de buenas prácticas propone llevar el estado en ficheros: los tests en un formato estructurado, como un tests punto json, notas de progreso en texto libre y git como registro de lo hecho. Y para investigaciones complejas pide revisar con regularidad el propio enfoque y el plan.

**5 · Lo que dice hoy la documentación**

Ahora, lo que ha cambiado. A noviembre de dos mil veintiséis, la documentación de Claude no le dedica una página propia al encadenado de prompts. Lo trata en un apartado de su guía de buenas prácticas, junto a las demás técnicas para escribir prompts.

Ese apartado dice que, con el razonamiento adaptativo y la orquestación de subagentes, Claude resuelve por dentro la mayor parte del razonamiento de varios pasos. Y que el encadenado explícito, partir una tarea en llamadas sucesivas a la API, sigue siendo útil cuando necesitas inspeccionar las salidas intermedias o imponer una estructura concreta.

Nuestra revisión cumple las dos condiciones: queremos ver lo que dice cada pasada y queremos imponer el orden, primero lo local y después la integración. El mismo apartado nombra como patrón de encadenado más común la autocorrección: un borrador, una revisión contra unos criterios y una mejora a partir de esa revisión. Cada paso, una llamada aparte, que puedes registrar, evaluar o bifurcar.

En Claude Code hay además algo muy cercano a nuestra cadena: los workflows dinámicos. Son scripts de JavaScript que escribe Claude y que un runtime ejecuta en segundo plano, lanzando subagentes. Uno de sus ejemplos es revisar cada fichero cambiado con un revisor por fichero, y pasar después todos los hallazgos a un agente que los ordena y quita los duplicados.

Fíjate en la diferencia. Esa última pasada junta y ordena lo que ya encontraron los revisores. La nuestra, además, busca lo que ningún revisor por fichero podía ver. Si usas ese patrón para revisar cambios, merece la pena pedirle a la pasada final también el trabajo de integración.

La misma página tiene una tabla que resume la idea de este vídeo. Pregunta quién decide qué se ejecuta después. Con subagentes, Claude, turno a turno. Con un workflow, el script. Y trae ejemplos que mezclan las dos cosas, como un script que sigue corrigiendo hasta que pasa la comprobación de tipos, o hasta que dos rondas seguidas no avanzan.

Así que lo que enseña la guía sigue en pie: encadenar prompts existe y es útil para lo que es previsible. Lo que ha cambiado es dónde vive. Buena parte del razonamiento de varios pasos Claude lo resuelve hoy por dentro. Y lo grande y repetible, la documentación de Claude Code ya lo lleva a scripts que orquestan subagentes.

**6 · Cuándo cada uno**

Para elegir, una pregunta sirve casi siempre: ¿sabes de antemano qué pasos hay? Si los sabes, y además se repiten de un trabajo a otro, una cadena fija. Si los pasos dependen de lo que vayas encontrando, una descomposición que se adapta.

Una revisión de código es el caso típico de cadena. Los aspectos que miras son siempre los mismos: lo local de cada fichero, lo que cruza ficheros, y quizá la seguridad o el rendimiento en pasadas propias. Cambia el código, pero no la forma de la revisión. Y quieres poder comparar la revisión de hoy con la de la semana pasada.

Una investigación abierta es el caso típico del plan adaptativo. Añadir tests a un código que no conoces, encontrar por qué falla algo en producción, entender un sistema heredado. El primer paso es mirar, y lo que veas decide el segundo. Meterlo en una cadena fija es adivinar los pasos antes de saber nada.

Y muchas veces se combinan. Dentro de un plan adaptativo, un paso puede ser una cadena: cuando el agente decide revisar un cambio, lanza la revisión por ficheros y la de integración. Y al revés: una cadena puede tener un eslabón que se repite hasta que algo pasa, como el ejemplo de la documentación que corrige hasta que la comprobación de tipos pasa.

Lo que cuesta cada uno también cuenta. En la cadena sabes cuántas llamadas habrá: en nuestro caso, cuatro. En un plan adaptativo no lo sabes de antemano, así que conviene ponerle redes de seguridad, como el tope de vueltas o de gasto del vídeo uno. Y en los dos casos, cada paso que añades es una llamada más que pagar y que esperar.

**7 · Repaso y práctica**

Cuatro ideas para llevarte. Un trabajo grande hay que partirlo, y la pregunta es cómo. En una cadena fija el siguiente paso lo decide tu código; en un plan adaptativo, el modelo. Una revisión grande se parte en pasadas locales por fichero y una pasada aparte entre ficheros. Y un encargo abierto empieza por mapear, sigue con un plan por prioridades y cambia ese plan cuando descubre algo.

Tres preguntas para comprobar que lo tienes. Una: en nuestra revisión, ¿por qué la pasada del envío no podía encontrar el fallo del umbral de envío gratis? Dos: ¿qué tiene que recibir la pasada de integración, además de los ficheros cambiados? Tres: te piden migrar una base de código que no conoces; ¿empiezas con una cadena fija o con un plan?

La práctica. Coge un cambio tuyo que toque al menos tres ficheros y escribe una cadena como la nuestra: una pasada por fichero y una de integración. Antes de ejecutarla, apunta qué esperas que encuentre cada pasada. Después, compara lo que esperabas con lo que salió de verdad.

En el siguiente vídeo nos quedamos con una sola sesión de trabajo y vemos qué hacer con ella cuando se interrumpe: reanudarla, bifurcarla o empezar de nuevo.

</details>

