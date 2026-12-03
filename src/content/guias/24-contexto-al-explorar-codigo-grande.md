---
title: "Vídeo 24 · Contexto al explorar código grande"
description: "Cinco defensas para que lo que encuentra una exploración larga de código sobreviva a la compactación, a los subagentes y a una caída: notas en un fichero, exploradores con preguntas concretas, un resumen entre fases, estado en disco y /compact. Y qué queda de todo esto ahora que la documentación de Claude Code cuenta el problema de otra manera."
ruta: "claude-certified-architect"
orden: 24
duracion: "20 min"
video: "24-contexto-al-explorar-codigo-grande.mp4"
subtitulos: "/subtitulos/claude-certified-architect/24-contexto-al-explorar-codigo-grande.es.vtt"
---

Cinco defensas para que lo que encuentra una exploración larga de código sobreviva a la compactación, a los subagentes y a una caída: notas en un fichero, exploradores con preguntas concretas, un resumen entre fases, estado en disco y /compact. Y qué queda de todo esto ahora que la documentación de Claude Code cuenta el problema de otra manera.

<p class="guia__nota">Dura 20 min. Los títulos de cada capítulo saltan a ese punto del vídeo.</p>

> **Sobre la demo:** el coordinador (el agente principal que reparte el trabajo) está escrito con el Agent SDK y no se ha ejecutado contra Claude; lo que hacen sus exploradores es lo que se espera, no algo observado. Las cifras salen de `medir.py`, ejecutado en local y sin API. El resumen del mapa, el informe del redondeo, la respuesta degradada y las notas de ejemplo los hemos escrito nosotros. La parte de Claude Code es un esquema de mensajes, sin ejecutar.

## Resumen por capítulos

### 1 · El hallazgo enterrado

<p><button type="button" class="ir-a" data-t="20">▶ Ir a 0:20</button></p>

- **El caso.** La tienda del curso ha crecido: cupones, impuestos, almacén, transportistas, devoluciones y notificaciones. En nuestra versión de juguete, 42 módulos en 14 paquetes. Un cliente se queja de que el ticket no cuadra con el carrito.
- **El pedido** (cifras de `medir.py`, en local): tres tazas y una tetera, un cupón de 5 € y envío a la península. El carrito enseña 55,41 € con envío gratis; el ticket cobra 62,29 €. Son 5,84 € de envío y 1,04 € más en productos: 6,88 € de diferencia.
- **Por qué se entierra el hallazgo.** Para encontrar la causa, el agente busca dónde se calculan importes, abre módulos y sigue quién llama a quién. Cada búsqueda y cada lectura entran en su conversación y viajan en cada petición. Una hora después, lo importante queda debajo de capas de salida de búsqueda.
- **El síntoma, según la guía de la certificación:** en sesiones largas el modelo da respuestas poco coherentes y habla de «los patrones típicos» en lugar de las clases y funciones concretas que encontró.
- **Un ejemplo escrito por nosotros** (no una respuesta observada): preguntas dónde se redondea el total del ticket y la respuesta dice que «normalmente» se redondea en el modelo y que conviene revisar la capa de dominio. Suena razonable y no sirve. Una hora antes, el agente había dado con la función que redondea cada línea, con su fichero.
- **Qué dice la documentación.** Que la calidad baja al crecer la conversación, sí: la página de compactación de la API (compactar es sustituir la conversación por un resumen para liberar espacio) lo da como motivo para mantener pequeño el contexto activo. El *context rot* (la pérdida de calidad a medida que se llena el contexto) lo vimos en el vídeo 21. El síntoma concreto de «los patrones típicos» no lo hemos encontrado escrito en las páginas leídas.
- **Las cinco defensas del vídeo:** un fichero de notas, subagentes (agentes que lanza el principal, cada uno con su propia conversación) con preguntas concretas, un resumen entre fases, estado en disco para recuperarse de una caída y el comando `/compact`. Al final, lo que ha cambiado a noviembre de 2026.

### 2 · Notas en un fichero

<p><button type="button" class="ir-a" data-t="171">▶ Ir a 2:51</button></p>

- **Primera defensa.** Lo que el agente encuentra se apunta en `notas/hallazgos.md`: una línea por hallazgo, con fichero, función y qué hace. La conversación puede resumirse o perderse; el fichero sigue en el disco.
- **Para qué sirve, según la guía de la certificación:** conservar los hallazgos clave cuando se cruza un límite de contexto. Si la conversación se compacta o empiezas una sesión nueva, lo encontrado no depende de lo que recuerde ese resumen. Es la idea del bloque de hechos del vídeo 21.
- **La regla tiene dos mitades.** Después de cada hallazgo, apuntarlo. Antes de contestar cualquier pregunta sobre la tienda, leer las notas. Así la pregunta del redondeo se contesta con la línea que nombra función y fichero, no con «lo que suele hacerse».
- **En Claude Code** la regla va en el `CLAUDE.md` de la raíz del proyecto (el fichero de instrucciones que Claude Code carga al empezar). No describe la arquitectura: a noviembre de 2026, la guía de buenas prácticas dice que eso ya sobra porque Claude lee el repositorio. Las notas son de esta exploración, no documentación del código.
- **En el Agent SDK** (la librería para programar agentes con el mismo motor que Claude Code) la regla va en el prompt de sistema del coordinador, y el permiso de escritura se limita a la carpeta de notas: `Edit(notas/**)`, que cubre también escribir ficheros nuevos. Con el modo de permisos `dontAsk`, cualquier otra edición se deniega sin preguntar.
- **No confundas «memoria».** A noviembre de 2026 la palabra aparece en tres sitios de la documentación y ninguno es este fichero:

| | Qué es | Lo que hay que saber |
|---|---|---|
| Memoria automática de Claude Code | Notas que Claude escribe para sí mismo, en una carpeta por proyecto de tu directorio personal; se cargan al empezar cada sesión | No guarda lo que se puede sacar del código (arquitectura, rutas) y no se carga en los subagentes |
| Herramienta de memoria de la API | Herramienta estable que se ejecuta en el cliente: el modelo pide crear, leer o editar ficheros bajo `/memories` y tu aplicación ejecuta cada operación donde decida guardarla | Al activarla, la API añade al prompt de sistema una instrucción que pide asumir que el contexto se puede reiniciar en cualquier momento |
| Campo `memory` de un subagente | Un directorio propio que dura entre conversaciones, con alcance de usuario, proyecto o local. Forma parte de la memoria automática | Al activarlo, el subagente recibe leer, escribir y editar para gestionar ese directorio. Nuestros exploradores son de solo lectura: no lo llevan |

- **El fichero de notas es una cuarta cosa:** un fichero normal del proyecto que el agente lee y escribe con sus herramientas de siempre porque una línea de instrucciones se lo pide. No depende de ninguna función especial, así que funciona igual en Claude Code, en el Agent SDK o en un bucle escrito por ti.

### 3 · Exploradores con preguntas concretas

<p><button type="button" class="ir-a" data-t="369">▶ Ir a 6:09</button></p>

- **Segunda defensa:** que la lectura larga no ocurra en la conversación principal. Cada subagente lee lo que necesite en su propia conversación y al principal solo le vuelve su mensaje final. El coordinador mantiene la visión de conjunto y los subagentes cargan con el detalle (vídeo 02).
- **Fase 1, el mapa:** qué módulos tocan importes y en qué funciones. Lo que cuesta a lo bruto, medido en local:

| | Caracteres |
|---|---|
| Búsqueda amplia de palabras de importe (toca 23 de 42 módulos, 168 líneas) | 11 717 |
| Leer después esos 23 módulos enteros | 13 353 |
| Total bruto | 25 070 |
| El mapa que tiene que volver (ejemplo escrito por nosotros, 9 líneas) | 664 |

- Casi 38 veces menos. Esa diferencia se queda en el contexto del explorador, no en el del coordinador.
- **Fase 2, preguntas concretas, una por explorador:** dónde se redondean los importes a céntimos y si es igual en carrito y ticket; quién llama al cálculo del envío y con qué base; en qué orden se aplican el cupón y el IVA. No le pides a nadie que entienda la tienda: le pides que conteste una pregunta.
- **Lo concreto da valor al informe.** «Revisa los importes» invita a un repaso general de decimales. «¿Quién llama al cálculo del envío?» tiene una respuesta de dos líneas: el carrito lo llama con la base sin cupón y el ticket con la base menos el cupón. Por eso el encargo fija también el formato: diez líneas como mucho, con fichero y función, y que diga lo que no encuentre.
- **En el Agent SDK** cada explorador es un `AgentDefinition` nuestro con tres herramientas: `Read`, `Grep` y `Glob` (leer, buscar dentro y buscar por nombre). Sin escribir ni editar. No usamos Explore: la página de subagentes del SDK solo nombra como integrado al de propósito general, y no hemos podido comprobar que Explore esté disponible en una sesión del SDK.
- **El coordinador sigue coordinando:** lanza a la vez los tres exploradores de la fase 2, recibe los informes, apunta cada hallazgo y sabe qué falta. Por defecto un subagente lanzado desde el principal va en segundo plano (vídeo 03); aquí el programa le pide que espere, porque necesita los informes para la fase siguiente.
- **En Claude Code** tienes además Explore, el subagente de solo lectura del vídeo 13, con sus niveles de detalle. Puedes pedirle el mapa con un formato de vuelta corto. Ojo: Explore arranca sin tus ficheros `CLAUDE.md`, así que la regla de las notas la cumple la conversación principal, que es la que apunta y consulta.
- **Aviso de la documentación:** los informes de los subagentes vuelven a tu conversación. Muchos informes largos vuelven a llenar el contexto que querías limpio, y cada subagente gasta sus propios tokens. Pide resúmenes cortos.

### 4 · Un resumen entre fases

<p><button type="button" class="ir-a" data-t="572">▶ Ir a 9:32</button></p>

- **Tercera defensa.** Un explorador no ve la conversación del coordinador: arranca con un contexto nuevo y solo recibe el texto de su encargo (vídeo 03). Lo que se descubrió en el mapa, si no va en el encargo, el explorador de la fase 2 no lo sabe y lo vuelve a buscar.
- **Entre fase y fase, se resume.** Los hallazgos del mapa se condensan en un resumen corto que abre el encargo de cada explorador de la fase siguiente. El del envío ya sabe qué función calcula el envío y en qué fichero está, y va directo a quién la llama.
- **En la demo**, el resumen de fase lo monta el programa con los informes cortos, que ya traen el formato pedido. Cada encargo lleva, por este orden: qué investigamos, lo que ya sabemos, la pregunta de ese explorador y qué tiene que devolver.
- **El patrón tiene nombre** en la documentación de Claude Code: encadenar subagentes. Cada uno termina su parte, devuelve el resultado y Claude pasa al siguiente el contexto que importa. Lo que añade la guía de la certificación es el momento: resumir antes de lanzar la fase siguiente, en lugar de pasar las salidas enteras.
- **Precaución (vídeo 21):** un resumen conserva el hilo y puede perder los datos. Aquí los protege el formato: cada línea lleva fichero y función. Un resumen que diga «el envío se calcula en varios sitios» no le sirve a ningún explorador.

### 5 · La caída y el manifiesto

<p><button type="button" class="ir-a" data-t="673">▶ Ir a 11:13</button></p>

- **Cuarta defensa.** Una exploración larga puede caerse a mitad: se corta la conexión, se cierra el portátil, muere el proceso. Si todo vivía en la conversación del coordinador, vuelves a empezar. La guía de la certificación pide diseñar la recuperación: cada agente deja su estado en un sitio conocido y el coordinador lo carga al volver.
- **Quién escribe el estado.** Cada explorador tiene su JSON en la carpeta `estado/`. Como los exploradores son de solo lectura, el estado lo escribe el programa: cuando vuelve el resultado de un subagente terminado, guarda quién era, su fase, su pregunta, la fecha y el informe.
- **El manifiesto** resume a todos: la pregunta, las fases y, por explorador, si está hecho o pendiente. Se actualiza cada vez que se guarda un informe y es lo primero que lee el coordinador al arrancar, la primera vez y después de una caída.
- **La caída simulada** (en local, sin API, con informes de ejemplo escritos por nosotros): terminan el mapa y el redondeo y el programa se cae. Al volver, el coordinador solo tiene el disco. El manifiesto dice: dos hechos (mapa y redondeo) y dos pendientes (envío y orden).
- **Relanza solo lo pendiente, y no a ciegas.** El encargo del explorador del envío lleva el resumen del mapa y lo que ya encontró el del redondeo: 1315 caracteres. No repite trabajo y se apoya en lo sabido.
- **La regla que lo hace fiable:** un explorador solo pasa a hecho cuando su informe está guardado en el disco. Si el programa cae antes, o si el subagente se va a segundo plano y su informe no llega en esa consulta, sigue pendiente. Lo peor que puede pasar es repetir un explorador; nunca dar por buena una respuesta que no tienes.
- **Aviso:** el manifiesto no es una función de Claude Code ni del Agent SDK. En las páginas leídas para el vídeo, a noviembre de 2026, la palabra no aparece. Es un patrón nuestro montado con piezas documentadas.
- **No es lo mismo que reanudar una sesión** (vídeo 06): reanudar recupera una conversación; el manifiesto recupera el trabajo repartido a partir del disco, aunque no haya ninguna conversación.
- **De dónde salen las piezas.** La guía de buenas prácticas de prompts recomienda el estado en un formato estructurado, como JSON, y las notas de progreso en texto libre; para tareas de varias ventanas de contexto propone a veces abrir una ventana nueva que lea esos ficheros en vez de compactar. Y la herramienta de memoria describe un patrón de varias sesiones: la primera prepara los ficheros (entre ellos un registro de progreso) y cada sesión siguiente empieza leyéndolos y los actualiza antes de terminar. Es la misma idea, contada para sesiones sucesivas y no para varios agentes a la vez.

### 6 · Compact, y lo que ha cambiado

<p><button type="button" class="ir-a" data-t="870">▶ Ir a 14:30</button></p>

- **Quinta defensa, la única que es un comando.** En Claude Code, `/compact` sustituye la conversación por un resumen y libera espacio. Admite instrucciones sobre qué conservar (vídeo 21).
- **Antes de compactar, mira:** `/context` enseña la ventana como una cuadrícula de colores. Si lo que pesa es la salida de búsqueda, compacta con un foco para la exploración: conservar la pregunta, cada función encontrada con su fichero y lo que queda por averiguar, y descartar la salida de las búsquedas.
- **Qué queda después de compactar:**

| Se vuelve a leer del disco | Queda resumido |
|---|---|
| El `CLAUDE.md` de la raíz | Todo lo que solo se dijo en la conversación |
| La memoria automática | Lo que añadieron los hooks (código que Claude Code ejecuta en momentos fijos de la sesión) |
| Hasta cinco ficheros que Claude leyó o editó, empezando por los modificados más recientemente | |

- **Para las notas significa esto:** la línea que manda consultarlas está en el `CLAUDE.md` de la raíz, así que vuelve siempre. El fichero de notas puede estar entre esos cinco o no, y uno muy grande vuelve solo como referencia, sin contenido. No importa: sigue en el disco y la instrucción que vuelve manda leerlo.
- **Coste:** compactar no es gratis. En una sesión larga, `/compact` es una petición grande porque lee toda la conversación para resumirla, y más si la caché ha caducado.
- **Control:** Claude Code ya compacta solo al acercarse al límite. Con `/autocompact` eliges cómo de llena se deja la ventana antes de que lo haga.
- **En el Agent SDK** también existe: se manda `/compact` como prompt en una sesión con historia. Al terminar llega un mensaje de sistema con subtipo `compact_boundary`, con los tokens que había antes (`pre_tokens`) y si fue manual o automático (`trigger`). Los subagentes compactan su propia ventana cuando se les llena.
- **Lo que ha cambiado.** El vídeo parte de una idea de la guía de la certificación: en sesiones largas el contexto se degrada, hay que gestionarlo y los subagentes sirven para protegerlo. Pero a noviembre de 2026 la guía de buenas prácticas de Claude Code tiene una tabla de consejos que ya no hacen falta, y dos son los de este vídeo:
  - «El contexto es tu principal limitación, gestiónalo con agresividad»: según la tabla, la mayoría de los modelos actuales tienen una ventana de un millón de tokens y la compactación es automática, así que quedarse sin contexto es raro. Sigue valiendo limpiar la conversación entre tareas (`/clear`): un contexto centrado da mejores respuestas y cuesta menos.
  - «Usa subagentes para proteger tu ventana de contexto»: quedarse sin contexto rara vez es hoy el problema. Los subagentes siguen siendo útiles para trabajar en paralelo, apartar la salida ruidosa y revisar de forma independiente, pero cada uno cuesta tokens. Y la fila siguiente añade que delegar la misma tarea en un subagente no da una respuesta mejor.
- **¿Qué queda del vídeo? Casi todo, con otro motivo.** Los exploradores, porque las preguntas van en paralelo y la salida de búsqueda es ruido que no quieres arrastrar. Las notas y el manifiesto, porque una caída no es un problema de tamaño de ventana. Cambia el porqué: menos miedo a quedarte sin sitio y más cuidado con el ruido y el coste.

### 7 · Repaso y práctica

<p><button type="button" class="ir-a" data-t="1089">▶ Ir a 18:09</button></p>

- **Cuatro ideas:**
  - Lo que el agente encuentra se apunta en un fichero y se consulta antes de contestar.
  - Los subagentes exploran con preguntas concretas y devuelven informes cortos.
  - Entre fase y fase, un resumen que entra en cada encargo.
  - El estado de cada explorador va al disco, con un manifiesto que el coordinador lee al volver.
- **Tres preguntas para comprobar que lo tienes:**
  1. Tras compactar, tu agente deja de consultar las notas. ¿Dónde estaba escrita la instrucción y dónde tenía que estar?
  2. Relanzas un explorador después de una caída y repite lo que otro ya había encontrado. ¿Qué le faltaba a su encargo?
  3. Un compañero quiere activar la memoria automática para guardar los hallazgos de la exploración. ¿Por qué no le va a servir?
- **Práctica:** coge un repositorio tuyo y una pregunta que obligue a leer varios módulos. Pide un mapa a un subagente, apúntalo en un fichero de notas y lanza dos preguntas concretas con el mapa dentro del encargo. Después simula la caída: empieza de cero solo con las notas y el estado en disco, y apunta qué has tenido que repetir.
- **Próximo vídeo:** el 25, revisión humana y procedencia: cuándo tiene que mirar una persona lo que hacen los agentes y cómo no perder de dónde sale cada dato.

## Código y comandos

Lo que aparece en las ventanas del vídeo, para copiarlo. El código del Agent SDK no se ha ejecutado contra Claude.

### La regla de las notas, en el CLAUDE.md de la raíz

```markdown
# Tienda

- Los precios del catálogo van sin IVA; los importes, en euros con dos decimales.
- Exploración en curso: antes de contestar sobre la tienda, lee `notas/hallazgos.md`.
  Apunta ahí cada hallazgo en una línea: fichero, función y qué hace.
```

Una sola línea con las dos mitades de la regla: consultar antes de contestar y apuntar cada hallazgo.

### El coordinador: la regla en el prompt de sistema y escritura solo en notas/

```python
SISTEMA = (
    "Coordinas una exploración del código de la tienda. No lees el código tú: lanzas a los "
    "exploradores con el encargo exacto que te dan y esperas sus informes. Después de cada "
    "informe, apunta cada hallazgo en notas/hallazgos.md, una línea por hallazgo: fichero, "
    "función y qué hace. Antes de contestar cualquier pregunta sobre la tienda, lee "
    "notas/hallazgos.md y cita lo que encontraste, con fichero y función."
)


def opciones() -> ClaudeAgentOptions:
    return ClaudeAgentOptions(
        cwd=ex.TIENDA,
        system_prompt=SISTEMA,
        agents=EXPLORADORES,
        # Read, Grep y Glob, para los exploradores; Edit solo en notas/ (cubre también Write).
        allowed_tools=["Agent", "Read", "Grep", "Glob", "Edit(notas/**)"],
        permission_mode="dontAsk",  # lo que no está permitido arriba, se deniega
        max_turns=40,
    )
```

- `Edit(notas/**)`: la única escritura permitida. Con `dontAsk`, lo que no está en `allowed_tools` se deniega sin preguntar.

### Cada explorador, de solo lectura

```python
SOLO_LECTURA = ["Read", "Grep", "Glob"]

def explorador(nombre: str, pregunta: str) -> AgentDefinition:
    return AgentDefinition(
        description=f"Explorador «{nombre}»: {pregunta} Úsalo solo con su encargo.",
        prompt=PROMPT,
        tools=SOLO_LECTURA,
        maxTurns=15,
    )
```

Sin herramientas de escritura: por eso el estado de cada explorador lo guarda el programa, no el explorador.

### El encargo: lo que ya sabemos, la pregunta y el formato de vuelta

```python
DEVOLVER = ("Devuelve como mucho diez líneas. Cada una: fichero, función y qué hace con "
            "el importe. Si algo no lo encuentras, dilo en vez de suponerlo.")

def resumen_fase(fase: str, estado: Path = ESTADO) -> str:
    """Los informes cortos de una fase, juntos. Es lo que entra en la fase siguiente."""
    partes = [f"[{n}] {informe(n, estado).strip()}" for n in FASES[fase]]
    return "\n".join(partes)

def encargo(explorador: str, manifiesto: dict, estado: Path = ESTADO) -> str:
    """Lo único que le llega al explorador: no ve la conversación del coordinador."""
    fase = fase_de(explorador)
    anteriores = list(FASES)[: list(FASES).index(fase)]
    sabemos = [resumen_fase(f, estado) for f in anteriores]
    sabemos += [f"[{n}] {informe(n, estado).strip()}" for n in hechos(manifiesto, fase)]
    partes = [f"Investigamos esto: {PREGUNTA}"]
    if sabemos:
        partes.append("Lo que ya sabemos:\n" + "\n".join(sabemos))
    partes += [f"Tu pregunta: {FASES[fase][explorador]}", DEVOLVER]
    return "\n\n".join(partes)
```

- `sabemos`: los resúmenes de las fases anteriores y los informes que ya están hechos en la fase actual. Es lo que evita que un explorador relanzado repita trabajo.

### Un explorador solo pasa a hecho con su informe en el disco

```python
def guardar_si_es_informe(resultado: dict | None) -> None:
    """El resultado de la herramienta Agent: si un explorador ha terminado, a estado/."""
    if not resultado or "agentId" not in resultado:
        return  # no es el resultado de la herramienta Agent
    if resultado["status"] != "completed":  # p. ej. "async_launched", en segundo plano
        print(f"  un explorador volvió con «{resultado['status']}»: se queda pendiente")
        return
    nombre = resultado.get("agentType")
    if nombre in EXPLORADORES:
        texto = "\n".join(b["text"] for b in resultado["content"] if b["type"] == "text")
        ex.guardar_estado(nombre, texto)
```

- `status != "completed"`: si el subagente se fue a segundo plano (`async_launched`), no se marca como hecho.
- `guardar_estado`: escribe el JSON del explorador y actualiza el manifiesto.

### La misma exploración en Claude Code (esquema nuestro, sin ejecutar)

El mapa, con Explore:

```text
Usa el subagente Explore, nivel medium, para averiguar qué módulos calculan,
redondean o suman importes. Espera su resultado. Devuélveme como mucho diez
líneas: fichero, función y qué importe toca. No edites nada.
Apunta el mapa en notas/hallazgos.md.
```

Antes de compactar, qué ocupa la ventana; después, compactar con foco:

```text
/context
/compact conserva la pregunta, cada función encontrada con su fichero y lo que
queda por averiguar; descarta la salida de las búsquedas
```

## Fuentes

- Claude Code, [Context window](https://code.claude.com/docs/en/context-window): qué sobrevive a la compactación, `/compact` con foco, `/autocompact` y `/context`.
- Claude Code, [Best practices](https://code.claude.com/docs/en/best-practices): el coste de los subagentes y la tabla «What you can stop doing».
- Claude Code, [Subagents](https://code.claude.com/docs/en/sub-agents): subagentes integrados, el campo `memory`, encadenar subagentes y compactación automática.
- Claude Code, [Commands](https://code.claude.com/docs/en/commands): `/compact`, `/context`, `/autocompact` y `/clear`.
- Claude Code, [Memory](https://code.claude.com/docs/en/memory): `CLAUDE.md` frente a memoria automática.
- Claude Code, [Permissions](https://code.claude.com/docs/en/permissions): `Edit(ruta)` cubre también `Write`.
- Agent SDK, [Subagents](https://code.claude.com/docs/en/agent-sdk/subagents), [Python](https://code.claude.com/docs/en/agent-sdk/python), [Permissions](https://code.claude.com/docs/en/agent-sdk/permissions) y [Slash commands](https://code.claude.com/docs/en/agent-sdk/slash-commands): `AgentDefinition`, el resultado de la herramienta `Agent`, el modo `dontAsk` y `/compact` en el SDK.
- API, [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices): estado estructurado y notas de progreso en tareas largas.
- API, [Memory tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool): la herramienta de memoria y el patrón de varias sesiones.
- API, [Compaction](https://platform.claude.com/docs/en/build-with-claude/compaction): la calidad baja al crecer la conversación.
- Vídeos relacionados del curso: 02 y 03 (coordinador, subagentes y encargos), 06 (reanudar sesiones), 13 (Explore) y 21 (resúmenes, bloque de hechos y `/compact` con foco).

## Transcripción

<details>
<summary>Ver la transcripción de la locución</summary>

Texto de la locución tal como se dice en el vídeo (los nombres de fichero y de campo se leen en voz alta: «punto md» es <code>.md</code>).

**1 · El hallazgo enterrado**

La tienda del curso ya no son tres ficheros. El carrito, el envío y el ticket del vídeo cinco han crecido: ahora hay cupones, impuestos, almacén, transportistas, devoluciones y notificaciones. En nuestra versión de juguete, cuarenta y dos módulos repartidos en catorce paquetes. Y llega una queja de un cliente: el ticket no cuadra con lo que le enseñaba el carrito.

El caso, con un pedido. Tres tazas y una tetera, un cupón de cinco euros y envío a la península. El carrito enseña cincuenta y cinco euros con cuarenta y uno, con el envío gratis. El ticket que le llega al cliente dice sesenta y dos con veintinueve. Cobra cinco euros con ochenta y cuatro de envío, y los productos le salen un euro con cuatro más caros. Seis euros con ochenta y ocho de diferencia.

Para encontrar la causa, un agente tiene que leer mucho. Buscar dónde se calculan importes, abrir cada módulo, seguir quién llama a quién. Cada búsqueda y cada lectura entran en su conversación, y se quedan ahí, viajando en cada petición. Una hora después, el hallazgo importante está enterrado a media altura, debajo de capas y capas de salida de búsqueda.

La guía de la certificación describe lo que pasa entonces. En sesiones largas, el modelo empieza a dar respuestas poco coherentes, y a hablar de los patrones típicos en lugar de las clases y funciones concretas que encontró antes. Te lo enseñamos con un ejemplo escrito por nosotros, no con una respuesta que hayamos observado.

Tras una sesión larga, preguntas dónde se redondea el total del ticket. La respuesta degradada dice que normalmente el redondeo se hace en el modelo, y que conviene revisar la capa de dominio. Suena razonable y no sirve de nada. Una hora antes, el agente había encontrado la función que redondea cada línea del ticket, con su fichero.

¿Qué dice la documentación? Que la calidad baja cuando la conversación crece, sí lo dice: la página de compactación de la API lo da como motivo para mantener pequeño el contexto activo. Y en el vídeo veintiuno vimos el context rot. El síntoma concreto de la guía, el de los patrones típicos, no lo hemos encontrado escrito en las páginas que hemos leído.

Hoy vamos a montar cinco defensas, las que pide la guía. Un fichero de notas con los hallazgos. Subagentes que exploran con preguntas concretas. Un resumen entre fase y fase. Un estado en disco para recuperarse de una caída. Y el comando compact, cuando la salida de búsqueda llena la conversación. Al final, lo que ha cambiado, porque a noviembre de dos mil veintiséis la documentación de Claude Code cuenta este problema de otra manera.

**2 · Notas en un fichero**

La primera defensa es la más sencilla. Lo que el agente encuentra no se queda solo en la conversación: se apunta en un fichero, hallazgos punto eme de, en la carpeta notas. Una línea por hallazgo, con el fichero, la función y qué hace. La conversación puede resumirse o perderse. El fichero sigue en el disco.

Para eso sirven los ficheros de notas, según la guía: para conservar los hallazgos clave cuando se cruza un límite de contexto. Si la conversación se compacta, o si empiezas una sesión nueva, lo encontrado no depende de lo que recuerde un resumen. Es la idea del bloque de hechos del vídeo veintiuno: lo que no se puede perder vive fuera del historial.

Apuntar no basta. Hay que consultar. La regla tiene dos mitades. Después de cada hallazgo, el agente lo apunta. Y antes de contestar cualquier pregunta sobre la tienda, lee las notas. Así, la pregunta del redondeo no se contesta con lo que suele hacerse, sino con la línea que dice qué función redondea y en qué fichero está.

En Claude Code, esa regla va en el claude punto eme de de la raíz del proyecto. Es una línea: antes de contestar sobre la tienda, lee las notas, y apunta ahí cada hallazgo. Fíjate en que no describe la arquitectura. A noviembre de dos mil veintiséis, la guía de buenas prácticas dice que eso ya sobra, porque Claude lee el repositorio por su cuenta. Las notas son de esta exploración, no documentación del código.

En el Agent SDK, la misma regla va en el prompt de sistema del coordinador. Y el permiso para escribir, solo en la carpeta de notas. En la demo, el coordinador tiene permitido editar dentro de esa carpeta y en ningún otro sitio. Con el modo de permisos que elegimos, cualquier otra edición se deniega sin preguntar.

Aquí hay una confusión muy fácil, porque la palabra memoria aparece en tres sitios distintos de la documentación, y ninguno de los tres es este fichero. Conviene separarlos bien. Te los contamos como están a noviembre de dos mil veintiséis.

La primera es la memoria automática de Claude Code. Son notas que Claude escribe para sí mismo, en una carpeta por proyecto dentro de tu directorio personal, y que se cargan al empezar cada sesión. Pero no guarda lo que se puede sacar del código, como la arquitectura o las rutas de los ficheros. Y no se carga en los subagentes. Justo lo que encuentra una exploración se queda fuera.

La segunda es la herramienta de memoria de la API. Es estable y funciona en el cliente: el modelo pide crear, leer o editar ficheros bajo una carpeta llamada memories, y tu aplicación ejecuta cada operación donde decida guardarla. Cuando la activas, la API añade al prompt de sistema una instrucción que le pide asumir que su contexto se puede reiniciar en cualquier momento.

La tercera es el campo memory de un subagente. Le da un directorio propio que dura de una conversación a otra, con tres alcances: usuario, proyecto o local. Forma parte de la memoria automática, y al activarlo el subagente recibe las herramientas de leer, escribir y editar para gestionar ese directorio. Por eso nuestros exploradores no lo llevan: son de solo lectura.

Y el fichero de notas es una cuarta cosa: un fichero normal del proyecto, que el agente lee y escribe con sus herramientas de siempre, porque una línea de instrucciones se lo pide. No depende de ninguna función especial. Por eso funciona igual en Claude Code, en el Agent SDK o en un bucle escrito por ti.

**3 · Exploradores con preguntas concretas**

Segunda defensa: que la lectura larga no ocurra en la conversación principal. La exploración se reparte entre subagentes. Cada uno trabaja en su propia conversación, lee lo que necesite, y al agente principal solo le vuelve su mensaje final. Lo vimos en el vídeo dos: el coordinador mantiene la visión de conjunto, y los subagentes cargan con el detalle.

La exploración va por fases, y la primera es un mapa: qué módulos de la tienda tocan importes, y en qué funciones. Hemos medido lo que cuesta hacerlo a lo bruto. Una búsqueda amplia de palabras de importe toca veintitrés de los cuarenta y dos módulos, y devuelve ciento sesenta y ocho líneas: once mil setecientos diecisiete caracteres. Leer después esos módulos enteros son trece mil trescientos cincuenta y tres más.

Lo que el mapa tiene que devolver cabe en nueve líneas: fichero, función y qué hace con el importe. El resumen que hemos escrito nosotros como ejemplo ocupa seiscientos sesenta y cuatro caracteres. Frente a los veinticinco mil setenta de búsqueda y lectura, casi treinta y ocho veces menos. Esa diferencia es la que se queda en el contexto del explorador, y no en el del coordinador.

Después viene la segunda fase: preguntas concretas, una por explorador. Dónde se redondean los importes a céntimos, y si es igual en el carrito que en el ticket. Quién llama al cálculo del envío, y con qué importe como base. Y en qué orden se aplican el cupón y el iva. No le pides a nadie que entienda la tienda. Le pides que conteste una pregunta.

Lo concreto de la pregunta es lo que da valor al informe. Si le dices a un explorador revisa los importes, es fácil que te devuelva un repaso general de decimales. Si le preguntas quién llama al cálculo del envío, la respuesta que buscamos son dos líneas: el carrito lo llama con la base sin cupón, y el ticket, con la base menos el cupón. Por eso el encargo también fija el formato: diez líneas como mucho, con fichero y función, y que diga lo que no encuentre.

En el Agent SDK, cada explorador es un agent definition nuestro, con tres herramientas: leer ficheros, buscar dentro de ellos y buscarlos por nombre. Sin escribir ni editar. No usamos el Explore de Claude Code: la página de subagentes del SDK solo nombra como integrado al de propósito general, y que Explore esté disponible en una sesión del SDK no lo hemos podido comprobar.

El coordinador lanza a la vez los tres exploradores de la segunda fase, y sigue siendo quien coordina: recibe los informes, apunta cada hallazgo en las notas y sabe qué falta. En el vídeo tres vimos que, por defecto, un subagente lanzado desde el agente principal va en segundo plano. Aquí el programa le pide que espere los informes, porque los necesita para la fase siguiente.

En Claude Code tienes además Explore, el subagente de solo lectura que vimos en el vídeo trece, con sus niveles de detalle. El mapa se lo puedes pedir a él, con un formato de vuelta corto. Recuerda que Explore arranca sin tus ficheros claude punto eme de. La regla de las notas la cumple la conversación principal, que es la que apunta y la que consulta.

Un aviso de la documentación. Los informes de los subagentes vuelven a tu conversación. Si lanzas muchos y cada uno devuelve un informe largo, vuelves a llenar el contexto que querías mantener limpio. Y cada subagente gasta sus propios tokens mientras trabaja. Por eso la recomendación es pedir resúmenes cortos de vuelta.

**4 · Un resumen entre fases**

Tercera defensa. Un explorador no ve la conversación del coordinador. Arranca con un contexto nuevo, y lo único que le pasas es el texto de su encargo. Lo vimos en el vídeo tres. Así que lo que se descubrió en la fase del mapa, si no va en el encargo, el explorador de la segunda fase no lo sabe, y lo vuelve a buscar.

Por eso, entre fase y fase, se resume. Los hallazgos de la fase del mapa se condensan en un resumen corto, y ese resumen pasa a ser el principio del encargo de cada explorador de la fase siguiente. El explorador del envío no empieza buscando dónde se calcula: ya sabe qué función lo hace y en qué fichero está, y va directo a quién la llama.

En la demo, el resumen de una fase lo monta el programa con los informes cortos de sus exploradores, que ya vienen con el formato que pedimos. Y la función que escribe cada encargo pone, por este orden: qué investigamos, lo que ya sabemos, la pregunta de ese explorador y qué tiene que devolver.

La documentación de Claude Code tiene este patrón con nombre: encadenar subagentes. Cada uno termina su parte y devuelve el resultado, y Claude le pasa el contexto que importa al siguiente. Lo que añade la guía de la certificación es el momento: resumir antes de lanzar la fase siguiente, en lugar de pasar las salidas enteras de una fase a otra.

Y una precaución, la del vídeo veintiuno. Un resumen conserva el hilo, y puede perder los datos. Aquí los protegemos con el formato: cada línea lleva un fichero y una función, que son justo lo que no se puede dejar en vago. Un resumen de fase que diga que el envío se calcula en varios sitios no le sirve a ningún explorador.

**5 · La caída y el manifiesto**

Cuarta defensa. Una exploración larga puede caerse a mitad: se corta la conexión, alguien cierra el portátil, el proceso muere. Si todo lo encontrado vivía en la conversación del coordinador, vuelves a empezar. La guía pide diseñar la recuperación: que cada agente deje su estado en un sitio conocido, y que el coordinador lo cargue al volver.

En la demo, cada explorador tiene su fichero JSON en la carpeta estado, con su nombre. Y hay un detalle: los exploradores no pueden escribir, son de solo lectura. Quien escribe el estado es el programa. Cuando vuelve el resultado de un subagente que ha terminado, el programa saca su informe y lo guarda: quién era, su fase, su pregunta, la fecha y el informe.

Además del fichero de cada explorador, hay uno que los resume a todos: el manifiesto. Dice cuál es la pregunta, qué fases hay y, para cada explorador, si está hecho o pendiente. Se actualiza cada vez que se guarda un informe. Y es lo primero que lee el coordinador al arrancar, tanto la primera vez como después de una caída.

La caída la simulamos en local, sin llamar a ninguna API. Terminan el explorador del mapa y el del redondeo, con informes de ejemplo escritos por nosotros, y el programa se cae. Al volver, el coordinador solo tiene lo que hay en el disco. Lee el manifiesto: dos hechos, el mapa y el redondeo, y dos pendientes, el envío y el orden.

Y relanza solo lo pendiente. Pero no a ciegas: el encargo del explorador del envío lleva el resumen del mapa, y también lo que ya encontró el del redondeo. Mil trescientos quince caracteres. Así no repite trabajo hecho, y puede apoyarse en lo que ya se sabe. Es lo que pide la guía: que el coordinador cargue el manifiesto al reanudar y lo pase en los encargos.

Fíjate en la regla que lo hace fiable: un explorador solo pasa a hecho cuando su informe está guardado en el disco. Si el programa se cae antes, sigue pendiente y se relanza. Si el subagente se va a segundo plano y su informe no llega en esa consulta, tampoco se marca. Lo peor que puede pasar es repetir un explorador. Nunca dar por buena una respuesta que no tenemos.

Un aviso importante: el manifiesto no es una función de Claude Code ni del Agent SDK. En las páginas que hemos leído para este vídeo, a noviembre de dos mil veintiséis, la palabra no aparece. Es un patrón que montamos con piezas que sí están documentadas. Y reanudar una sesión, lo del vídeo seis, es otra cosa: recupera una conversación. El manifiesto recupera el trabajo repartido, aunque no tengas ninguna conversación.

Las piezas salen de dos sitios. La guía de buenas prácticas de prompts recomienda guardar el estado en un formato estructurado, como JSON, y las notas de progreso en texto libre. Por eso el estado va en JSON y los hallazgos en un fichero de texto. Y para tareas que ocupan varias ventanas de contexto, propone a veces empezar una ventana nueva que lea esos ficheros, en lugar de compactar.

La otra es el patrón de varias sesiones de la herramienta de memoria. Una primera sesión prepara los ficheros, entre ellos un registro de progreso con lo hecho y lo que falta. Cada sesión siguiente empieza leyéndolos, y antes de terminar los actualiza. Es la misma idea que el manifiesto, contada para sesiones que se suceden y no para varios agentes a la vez.

**6 · Compact, y lo que ha cambiado**

Quinta defensa, y la única que es un comando. Cuando una exploración larga ha llenado la conversación de salida de búsqueda, en Claude Code puedes compactarla tú, con el comando compact. Sustituye la conversación por un resumen y libera espacio. En el vídeo veintiuno vimos que admite instrucciones: le dices qué tiene que conservar.

Antes de compactar, mira qué está ocupando la ventana con el comando context, que la enseña como una cuadrícula de colores. Si lo que pesa es la salida de búsqueda, compacta con un foco escrito para la exploración: que conserve la pregunta, cada función encontrada con su fichero y lo que queda por averiguar, y que descarte la salida de las búsquedas.

¿Y qué queda después? Dos columnas. En una, lo que se vuelve a leer del disco: el claude punto eme de de la raíz, la memoria automática, y hasta cinco de los ficheros que Claude leyó o editó, empezando por los modificados más recientemente. En la otra, lo que queda resumido: todo lo que solo se dijo en la conversación, incluido lo que añadieron los hooks.

Mira lo que eso significa para las notas. La línea que manda consultarlas está en el claude punto eme de de la raíz, así que vuelve siempre. El fichero de notas puede volver entre esos cinco, o no: depende de cuándo se tocó, y uno muy grande vuelve solo como referencia, sin su contenido. Pero no importa, porque sigue en el disco, y la instrucción que vuelve manda leerlo.

Dos matices, de coste y de control. Compactar no es gratis: en una sesión larga, el propio comando es una petición grande, porque lee toda la conversación para resumirla, y más todavía si la caché ha caducado. Y Claude Code ya compacta solo al acercarse al límite. Con el comando autocompact eliges cómo de llena se deja la ventana antes de que lo haga.

En el Agent SDK también existe. Se manda el comando compact como prompt, en una sesión que ya tiene historia, y cuando ha compactado llega un mensaje de sistema con el subtipo compact boundary, que trae cuántos tokens había antes y si fue manual o automático. Y los subagentes compactan su propia ventana cuando se les llena.

Y ahora, lo que ha cambiado. Todo este vídeo parte de una idea de la guía de la certificación: en sesiones largas el contexto se degrada, hay que gestionarlo, y los subagentes sirven para protegerlo. Es lo que enseña la guía, y por eso lo hemos contado así. Pero a noviembre de dos mil veintiséis, la guía de buenas prácticas de Claude Code tiene una tabla de consejos que ya no hacen falta.

Dos de esos consejos son los nuestros. El primero: el contexto es tu principal limitación, gestiónalo con agresividad. Según la tabla, la mayoría de los modelos actuales tienen una ventana de un millón de tokens y la compactación ocurre sola, así que quedarse sin contexto es raro. Lo que sigue valiendo es limpiar la conversación entre tareas, porque un contexto centrado da mejores respuestas y cuesta menos.

El segundo: usa subagentes para proteger tu ventana de contexto. La tabla dice que quedarse sin contexto rara vez es el problema hoy. Los subagentes siguen siendo muy útiles para trabajar en paralelo, para apartar la salida ruidosa y para una revisión independiente, pero cada uno cuesta tokens de más. Y la fila siguiente añade algo: delegar la misma tarea en un subagente no da una respuesta mejor.

Entonces, ¿qué queda hoy de este vídeo? Casi todo, con otro motivo. Los exploradores siguen teniendo sentido, porque las tres preguntas van en paralelo y la salida de búsqueda es ruido que no quieres arrastrar. Las notas y el manifiesto también, porque una caída no es un problema de tamaño de ventana. Lo que cambia es el porqué: menos miedo a quedarte sin sitio, y más cuidado con el ruido y con el coste.

**7 · Repaso y práctica**

Cuatro ideas para llevarte. Lo que el agente encuentra se apunta en un fichero y se consulta antes de contestar, en lugar de dejarlo en la conversación. Los subagentes exploran con preguntas concretas y devuelven informes cortos. Entre fase y fase, un resumen que entra en cada encargo. Y el estado de cada explorador va al disco, con un manifiesto que el coordinador lee al volver.

Tres preguntas para comprobar que lo tienes. Una: tras compactar, tu agente deja de consultar las notas; ¿dónde estaba escrita la instrucción, y dónde tenía que estar? Dos: relanzas un explorador después de una caída y repite lo que otro ya había encontrado; ¿qué le faltaba a su encargo? Tres: un compañero quiere activar la memoria automática para guardar los hallazgos de la exploración; ¿por qué no le va a servir?

La práctica. Coge un repositorio tuyo y una pregunta que obligue a leer varios módulos. Pide un mapa a un subagente, apúntalo en un fichero de notas, y lanza dos preguntas concretas con el mapa dentro de su encargo. Luego simula la caída: empieza de cero, solo con las notas y el estado en disco, y apunta qué has tenido que repetir.

En el siguiente vídeo, el veinticinco, cerramos el bloque con dos preguntas: cuándo tiene que mirar una persona lo que hacen los agentes, y cómo no perder de dónde sale cada dato. Revisión humana y procedencia.

</details>

