---
title: "Vídeo 06 · Sesiones: reanudar, bifurcar o empezar de nuevo"
description: "Cómo reanudar una sesión con nombre en Claude Code y en el Agent SDK, cómo avisar al agente de lo que ha cambiado, cómo bifurcar para probar dos caminos y cuándo compensa empezar de nuevo con un resumen estructurado."
ruta: "claude-certified-architect"
orden: 6
duracion: "17 min"
video: "06-sesiones-reanudar-bifurcar-o-empezar-de-nuevo.mp4"
subtitulos: "/subtitulos/claude-certified-architect/06-sesiones-reanudar-bifurcar-o-empezar-de-nuevo.es.vtt"
---

Cómo reanudar una sesión con nombre en Claude Code y en el Agent SDK, cómo avisar al agente de lo que ha cambiado, cómo bifurcar para probar dos caminos y cuándo compensa empezar de nuevo con un resumen estructurado.

<p class="guia__nota">Dura 17 min. Los títulos de cada capítulo saltan a ese punto del vídeo.</p>

> **Sobre la demo:** los scripts del Agent SDK y los comandos de Claude Code del vídeo **no se han ejecutado contra Claude**. Lo que cuenta el vídeo de lo que haría el agente es el recorrido esperado. Solo se han ejecutado las partes que no llaman a la API: la comparación de huellas (`cambios.py`) y la comprobación del resumen (`empezar_de_nuevo.py --solo-prompt`).

## Resumen por capítulos

### 1 · Un trabajo que no cabe en un día

<p><button type="button" class="ir-a" data-t="20">▶ Ir a 0:20</button></p>

- **El caso:** la investigación de los vídeos 02 y 03 (por qué han subido las devoluciones de la tienda) dura varios días. Entre un día y otro alguien toca el código, llegan datos nuevos y el equipo decide cosas.
- **Tres caminos al volver:** seguir la misma conversación (reanudar), abrir una rama para probar algo sin perder lo que tenías (bifurcar) o empezar una conversación nueva con un resumen de lo que ya sabes. Los tres sirven; elegir mal sale caro.
- **Sesión:** el historial de la conversación con el agente: tu petición, cada herramienta que pidió, cada resultado que recibió y cada respuesta que dio. Claude Code y el Agent SDK (la biblioteca para programar agentes con el mismo motor que Claude Code) la guardan en disco mientras trabajas, así que puedes volver a ella tras cerrar el terminal o reiniciar tu programa.
- **Reanudar** devuelve al agente todo ese contexto: los ficheros que leyó, el análisis que hizo y las decisiones que tomó. No empieza desde cero. Es la gran ventaja, y también el riesgo.
- **La idea clave del vídeo:** la sesión guarda la conversación, no los ficheros. Lo que el agente leyó el lunes está en el historial tal como era el lunes. Si el martes alguien cambia ese fichero, la sesión no se entera.

### 2 · Reanudar una sesión con nombre

<p><button type="button" class="ir-a" data-t="117">▶ Ir a 1:57</button></p>

- **Ponle nombre** para poder encontrarla. En Claude Code, al arrancar con `-n` (o `--name`), o ya dentro con `/rename`. El nombre sale en la lista de sesiones y en el título del terminal.
- **Volver al día siguiente:** `claude --resume <nombre>`. Si una sesión se llama exactamente así, la reabre; si el nombre encaja con varias, abre el selector con ese texto escrito para que elijas tú. En la misma línea puedes pasar la primera petición del día.
- **Dos atajos:** `--continue` reabre la sesión más reciente de la carpeta en la que estás (útil si trabajas en una sola cosa). `--resume` sin nada detrás abre el selector, donde puedes buscar, ver una vista previa y renombrar.
- **Lo que confunde:** una sesión sin nombre aparece en la lista de sesiones en marcha con una etiqueta (nombre de la carpeta y dos caracteres). Esa etiqueta **no** sirve para reanudar; sí sirve el título que Claude Code genera a partir de tu primera petición. Un nombre tuyo se recuerda mejor.
- **Lo que no se guarda: las opciones de arranque.** Si el lunes abriste con un servidor MCP (un servidor que le da herramientas extra al agente; vídeo 10), una carpeta adicional o una lista de herramientas permitidas, el martes tienes que volver a pasarlas. Vuelve la conversación; la configuración del arranque, no.
- **Por código (Agent SDK de Python)** lo que cuenta es el `session_id`, el identificador de la sesión. Lo lees del `ResultMessage`, el mensaje de resultado final, que lo trae siempre, tanto si la tarea salió bien como si terminó en error. Ese identificador es lo que guardas.
- **Volver por código:** `resume=<session_id>` junto con la petición nueva. `continue_conversation=True` retoma la más reciente de la carpeta sin guardar nada. No se combinan: o la más reciente o una concreta. Si todo ocurre en el mismo programa, el cliente del SDK (`ClaudeSDKClient`) mantiene la sesión entre una pregunta y la siguiente sin que gestiones nada.

| | Claude Code | Agent SDK (Python) |
|---|---|---|
| Poner nombre | `-n` al arrancar o `/rename` | `rename_session(id, título)` |
| Reanudar | `--resume <nombre>` | `resume="<session_id>"` |
| ¿Reanuda con el nombre? | Sí, como pide la guía de la certificación | La documentación habla de un id; con nombre no lo hemos podido comprobar |
| La más reciente | `--continue` | `continue_conversation=True` |

- **En la demo, sin adivinar:** al terminar la primera sesión le ponemos título con `rename_session()`. Para volver, `list_sessions()` da las sesiones de la carpeta; buscamos la que tiene ese título y nos quedamos con su identificador. El nombre es para las personas; el identificador, para el código. (Situación a noviembre de 2026.)
- **Trampa entre las dos herramientas:** las sesiones creadas con el SDK, o con Claude Code en modo no interactivo (`claude -p`, que responde y termina sin abrir la interfaz), no salen en el selector, y `--continue` las salta. Para abrirlas en el terminal, pasa su identificador a `--resume`.

### 3 · Lo que la sesión no sabe

<p><button type="button" class="ir-a" data-t="330">▶ Ir a 5:30</button></p>

- **Lunes:** la sesión `devoluciones-tienda` lee cuatro ficheros: las devoluciones de octubre, los tickets de soporte, el cálculo del envío y la política de devoluciones. Lo que esperamos que encuentre, porque así se prepararon los datos: pedidos que pasan justo del mínimo para el envío gratis y luego devuelven lo que se añadió para llegar.
- **Esa tarde** el equipo de precios sube el mínimo de 50 a 60 euros: una línea en `tienda/envio.py`. El análisis del lunes se apoyaba justo en ese número, y en la sesión el fichero sigue con 50.
- **Si el martes reanudas sin decir nada**, el agente trabaja con un resultado de herramienta viejo que parece tan fiable como cualquier otro, y puede razonar sobre un umbral que ya no existe. No es un fallo del modelo: nadie le ha dicho que el mundo ha cambiado.
- **¿No se da cuenta solo?** A noviembre de 2026, Claude Code puede añadir una nota cuando un fichero que el agente **editó** cambia en disco. Este solo lo **leyó**, y la documentación no dice que esa nota llegue al reanudar. No cuentes con ella.
- **La solución es tuya: tu primer mensaje al reanudar dice qué ha cambiado.**

| Parte del aviso | Ejemplo del martes |
|---|---|
| Qué ficheros ya analizados han cambiado, y qué cambió en cada uno | `tienda/envio.py`: el envío gratis pasa de 50 a 60 euros |
| Qué ficheros siguen igual | las devoluciones, los tickets y la política |
| Qué hacer | Vuelve a leer solo los que han cambiado y dime qué conclusiones dependían de ellos |

- **Por qué decirle también lo que no ha cambiado:** si solo le dices «algo cambió», lo prudente para él es volver a mirarlo todo, y pierdes lo que querías ganar al reanudar. Con la lista completa relee un fichero y conserva el resto del análisis.
- **Saber qué ha cambiado sin tirar de memoria:** en la demo, al cerrar el lunes se guarda una huella (un hash SHA-256) de cada fichero analizado; el martes se compara con la de ahora. `cambios.py` se ha ejecutado en local, sin API: de cuatro ficheros, ha cambiado uno, el del envío. Con esa lista y una línea que explica el cambio se monta el aviso.
- **El script del martes** (`reanudar.py`, sin ejecutar contra Claude) busca la sesión por su nombre, monta el aviso y reanuda con él delante de la pregunta del día: con el mínimo nuevo, ¿sigue en pie el patrón del lunes?
- **Con un hook en Claude Code** (un script que Claude Code ejecuta en un momento fijo; vídeo 04), con un detalle: el texto que un hook añadió a mitad de sesión se guarda y al reanudar se repite tal cual, sin volver a ejecutar el hook, así que una fecha o un commit que metió quedan viejos. El hook `SessionStart` sí vuelve a ejecutarse al reanudar: ese es el sitio para refrescar el contexto.

### 4 · Bifurcar: dos caminos desde el mismo análisis

<p><button type="button" class="ir-a" data-t="506">▶ Ir a 8:26</button></p>

- **Martes por la tarde:** el equipo quiere rehacer el cálculo del envío para que no compense inflar pedidos. Dos ideas: mantener el envío gratis por umbral pero descontarlo del reembolso si una devolución deja el pedido por debajo, o quitar el umbral y cobrar a todos una tarifa plana baja.
- **Por qué bifurcar:** las dos parten de todo lo que el agente ya sabe. Probarlas una detrás de otra en la misma conversación hace que la primera condicione a la segunda; abrir dos sesiones nuevas obliga a analizarlo todo otra vez. Bifurcar copia la conversación hasta aquí y sigue por dos caminos.
- **Qué hace:** crea una sesión nueva que empieza con una copia del historial, con su propio identificador. La original no se toca: conserva su identificador y su historial, y puedes volver a ella. Al final tienes sesiones independientes que reanudas por separado.
- **En Claude Code:** dentro de la sesión, `/branch` (con un nombre si quieres) copia la conversación hasta ese punto, te cambia a la copia y te enseña los dos identificadores. Desde la terminal, `--fork-session` junto a `--resume` o `--continue`.
- **Por código:** `resume` con el identificador de la base, más `fork_session=True`. El identificador de la rama llega en el `ResultMessage` y es distinto del original. En la demo (sin ejecutar contra Claude) las dos ramas se lanzan a la vez, cada una con su encargo, y se les pone nombre para encontrarlas después.
- **La advertencia más importante del vídeo: bifurcar copia la conversación, no los ficheros.** La documentación del Agent SDK lo dice así: la bifurcación ramifica el historial, no el sistema de ficheros. Si una rama edita el cálculo del envío, el cambio es real para todas las sesiones que trabajan en la misma carpeta, y dos ramas que editan el mismo fichero se pisan.
- **Cómo lo evita la demo:** las ramas son de solo lectura (solo `Read`, `Glob` y `Grep`, y lo demás se deniega) y escriben su propuesta y sus tests en la respuesta. Si cada rama tiene que cambiar código, dale su propia copia del repositorio con worktrees de git: varias carpetas de trabajo del mismo repositorio, cada una en su rama.
- **Comparar las dos propuestas** como dos presupuestos: qué tests proponen, qué casos cubren y cuánto código tocan. La que gane la sigues reanudando; la otra se queda en la lista con su nombre por si hace falta.
- **Último aviso:** si reanudas la misma sesión en dos terminales a la vez, sin bifurcar, las dos escriben en el mismo historial y al volver pueden faltar mensajes de una de ellas. Para seguir dos caminos a la vez, bifurca cada uno.

### 5 · Empezar de nuevo con un resumen

<p><button type="button" class="ir-a" data-t="667">▶ Ir a 11:07</button></p>

- **Jueves:** las devoluciones se reexportaron el miércoles con el mes completo, el equipo eligió la tarifa plana y el fichero del envío está reescrito. La sesión del lunes arrastra lecturas de datos que ya no valen, dos ramas de discusión y alguna hipótesis descartada.
- **Cuando el aviso ocupa más que lo que sigue valiendo, reanudar deja de compensar.** El agente tendría delante muchos resultados de herramienta viejos con una lista de correcciones encima, y en cada paso tendría que acordarse de qué parte ya no vale.
- **Una sesión nueva con un resumen estructurado** empieza solo con lo que sigue siendo cierto y lee los ficheros de hoy por primera vez. Ningún resultado viejo compite con uno nuevo. No le pides que olvide: le das menos cosas que olvidar.
- **La documentación va en la misma línea** (a noviembre de 2026): la página de sesiones del Agent SDK propone, para retomar trabajo en otra máquina, no depender de reanudar sino guardar resultados, decisiones y cambios y pasarlos al prompt de una sesión nueva. La guía de prompts de Claude dice que, al limpiar el contexto, a veces conviene empezar con una ventana de contexto nueva en vez de compactar (resumir la conversación para que quepa), porque el estado se recupera bien desde los ficheros.
- **El motivo de Claude Code:** si has corregido lo mismo dos veces y sigue mal, una tercera corrección solo suma intentos fallidos a una conversación que el modelo relee entera. Mejor limpiar y escribir una petición nueva con lo aprendido. `/clear` empieza con el contexto vacío y guarda la sesión anterior para reanudarla después.
- **Los seis apartados del resumen de la demo:**

| Apartado | Qué lleva |
|---|---|
| Objetivo | Qué se investiga |
| Hechos comprobados | Cada uno con su fuente y su fecha, para saber cuánto fiarse |
| Descartado | Qué se descartó y por qué, para que nadie lo vuelva a probar |
| Decisiones | Lo que ya se ha decidido |
| Qué ya no vale | Los ficheros que hay que volver a leer; es el apartado que más ayuda, porque convierte un historial confuso en una lista corta de cosas por comprobar |
| Siguiente paso | Por dónde seguir |

- **Estructurado no es por estética:** con apartados fijos, quien escribe no se deja nada y el agente sabe dónde mirar.
- **¿Quién lo escribe?** Puedes pedírselo a la sesión vieja con una petición que la reanuda y solo pide el resumen. **Revísalo tú antes de usarlo:** si arrastra un dato viejo, la sesión nueva lo hereda como cierto y sin ninguna pista de que no lo es. El resumen de la demo está escrito a mano.
- **El script del jueves** (`empezar_de_nuevo.py`) no reanuda: lee el resumen, comprueba que están los seis apartados (esa comprobación sí se ha ejecutado), monta la primera petición con el resumen dentro y lanza una consulta normal, sin `resume`, con otro nombre: `devoluciones-jueves`. La del lunes sigue ahí por si hay que consultar algo.

### 6 · Reanudar o empezar de nuevo

<p><button type="button" class="ir-a" data-t="852">▶ Ir a 14:12</button></p>

- **La pregunta no es cuánto tiempo ha pasado, sino cuánto de la conversación sigue valiendo.**

| Situación | Qué hacer | En el caso |
|---|---|---|
| El análisis sigue en pie y han cambiado pocos ficheros, que puedes nombrar en un aviso corto | Reanudar y decirle qué cambió | El martes: un fichero, una línea de explicación |
| Los resultados del historial ya no describen el mundo (datos reexportados, ficheros reescritos, decisiones que han dado la vuelta), o la conversación arrastra intentos fallidos y caminos descartados | Resumen estructurado y sesión nueva | El jueves |
| El pasado vale y lo que no sabes es cómo seguir: dos maneras desde el mismo punto | Bifurcar | El martes por la tarde |

- **Reanudar ahorra** volver a leer y a razonar lo que ya estaba bien, pero **no sale gratis:** cada petición vuelve a mandar la conversación entera.
- **Regla práctica:** antes de escribir nada, pregúntate qué ha cambiado desde la última vez. Si cabe en un párrafo, reanuda y díselo. Si no cabe, resume y empieza de nuevo.

### 7 · Repaso y práctica

<p><button type="button" class="ir-a" data-t="932">▶ Ir a 15:32</button></p>

- **Cuatro ideas:** una sesión guarda la conversación, no los ficheros. Reanudar con nombre te devuelve todo el contexto, y lo que haya cambiado se lo dices tú. Bifurcar copia la conversación para probar dos caminos, pero los ficheros son los mismos. Cuando lo viejo pesa más que lo que vale, un resumen estructurado y una sesión nueva.
- **Tres preguntas para comprobar que lo tienes:**
  1. Reanudas una sesión del viernes y sabes que alguien cambió dos de los ficheros que analizó. ¿Qué escribes en tu primer mensaje?
  2. Bifurcas para probar dos refactorizaciones y las dos ramas editan el mismo fichero. ¿Qué pasa y cómo lo evitas?
  3. ¿Qué apartado del resumen le ahorra más errores a la sesión nueva, y por qué?
- **Práctica:** abre una sesión con nombre sobre un proyecto tuyo y pide un análisis. Ciérrala, cambia un fichero de los que leyó y bifúrcala dos veces: en una rama reanuda sin avisar y en la otra avisando. Compara las respuestas. Después escribe el resumen con los seis apartados y empieza con él una sesión nueva.
- **Próximo vídeo:** empieza el bloque de herramientas: cómo escribir una herramienta para que el modelo la elija bien, justo cuando toca.

## Código y comandos

Los comandos de Claude Code y los scripts del Agent SDK de la demo. Ninguno se ha ejecutado contra Claude, salvo lo que se indica.

### Nombrar y reanudar en Claude Code

```bash
claude -n devoluciones-tienda          # lunes: nombre al arrancar (--name)
```

```text
/rename devoluciones-tienda            # o ya dentro de la sesión
```

```bash
claude --resume devoluciones-tienda    # martes: nombre exacto → reanuda; ambiguo → selector
claude --continue                      # la más reciente de esta carpeta (-c)
claude --resume                        # sin valor: el selector (Ctrl+R renombra)
```

### Reanudar con el aviso como primera petición

```bash
claude -r devoluciones-tienda "Ha cambiado tienda/envio.py: el envío gratis pasa de 50 a 60
euros. Lo demás sigue igual. Vuelve a leer solo ese fichero."
```

El aviso va en la misma línea que la reanudación: qué cambió, qué sigue igual y qué releer.

### Abrir en el terminal una sesión creada con el SDK

```bash
claude --resume 5b3f2c1a-8d4e-4f6b-9a7c-2e1d0f9b8a6c
```

El identificador es de ejemplo: usa el `session_id` que devolvió tu programa. Estas sesiones no salen en el selector ni en `--continue`.

### Guardar el session_id y encontrar la sesión por su título (Python)

```python
async def preguntar(prompt: str, **extra) -> str | None:
    """Lanza una consulta y devuelve el session_id del resultado (None si no llegó)."""
    session_id = None
    try:
        async for mensaje in query(prompt=prompt, options=opciones(**extra)):
            if isinstance(mensaje, ResultMessage):
                session_id = mensaje.session_id  # está siempre, también si hubo error
                print(mensaje.result if mensaje.subtype == "success" else mensaje.subtype)
    except Exception as error:
        print(f"La sesión terminó con un error: {error}")
    return session_id


def buscar_por_nombre(nombre: str) -> str | None:
    """El id de la sesión más reciente con ese título en esta carpeta, o None."""
    sesiones = [s for s in list_sessions(directory=str(DEMO)) if s.custom_title == nombre]
    if not sesiones:
        return None
    return max(sesiones, key=lambda s: s.last_modified).session_id
```

- `ResultMessage.session_id`: lo que guardas para volver.
- `list_sessions(directory=…)` y `custom_title`: traducen el nombre al identificador. El título se pone con `rename_session(session_id, titulo)`.

### Montar el aviso de lo que ha cambiado (cambios.py, sin API)

```python
def aviso(cambios: list[str]) -> str:
    """El primer mensaje al reanudar: qué cambió, qué sigue igual y qué hacer."""
    if not cambios:
        return "Desde la última vez no ha cambiado ninguno de los ficheros que analizaste."
    iguales = [r for r in ANALIZADOS if r not in cambios]
    lineas = ["Desde la última vez han cambiado ficheros que ya analizaste:"]
    lineas += [f"- {r}: {MOTIVOS.get(r, 'sin detalle')}" for r in cambios]
    lineas.append("Siguen igual: " + ", ".join(iguales) + ".")
    lineas.append("Vuelve a leer solo los que han cambiado. Si alguna conclusión")
    lineas.append("dependía de ellos, dime cuál y revísala. El resto sigue valiendo.")
    return "\n".join(lineas)
```

`cambios` sale de comparar el hash SHA-256 de cada fichero analizado con el guardado el lunes; `MOTIVOS` es lo que sabe la persona que vuelve sobre cada cambio. Esta es la salida real, en local:

```text
1 de 4 ficheros han cambiado.

Desde la última vez han cambiado ficheros que ya analizaste:
- tienda/envio.py: el envío gratis pasa de 50 a 60 euros (equipo de precios)
Siguen igual: datos/devoluciones.csv, datos/tickets.csv, tienda/devoluciones.py.
Vuelve a leer solo los que han cambiado. Si alguna conclusión
dependía de ellos, dime cuál y revísala. El resto sigue valiendo.
```

### Reanudar con el aviso delante (reanudar.py)

```python
PREGUNTA_MARTES = "Con el umbral nuevo, ¿sigue en pie el patrón que viste el lunes?"

async def main():
    session_id = await id_de_la_sesion()  # por nombre; la crea si no existe
    if session_id is None:
        print(f"No encuentro ni puedo crear la sesión «{NOMBRE}».")
        return
    cambios = cambiados(huellas_guardadas())
    prompt = aviso(cambios) + "\n\n" + PREGUNTA_MARTES
    await preguntar(prompt, resume=session_id)
```

### Bifurcar en Claude Code

```text
/branch envio-umbral                   # dentro: copia la conversación y te cambia a la copia
```

```bash
claude --resume devoluciones-tienda --fork-session   # desde la terminal: id nuevo
```

### Dos ramas a la vez, de solo lectura (bifurcar.py)

```python
async def rama(base_id: str, nombre: str, encargo: str) -> str | None:
    """Una rama nueva desde la sesión base: misma historia, otro id, otro camino."""
    rama_id = await preguntar(encargo + COMUN, resume=base_id, fork_session=True)
    if rama_id:
        nombrar(rama_id, f"{NOMBRE}-{nombre}")
    return rama_id

# en main(), con base_id = await id_de_la_sesion():
tareas = [rama(base_id, nombre, encargo) for nombre, encargo in ESTRATEGIAS.items()]
ids = await asyncio.gather(*tareas)  # las dos ramas a la vez


def opciones(**extra) -> ClaudeAgentOptions:
    """Solo lectura: el agente analiza y propone, pero no edita ningún fichero."""
    return ClaudeAgentOptions(
        …                           # el modelo
        cwd=str(DEMO),
        allowed_tools=["Read", "Glob", "Grep"],
        permission_mode="dontAsk",  # lo que no está permitido, se deniega
        max_turns=12,               # red de seguridad
        **extra,
    )
```

- `resume=base_id` más `fork_session=True`: una rama con su propio identificador; la base no se toca.
- `allowed_tools` y `permission_mode="dontAsk"`: las ramas no pueden editar, así que no se pisan en la carpeta compartida.

### Empezar de nuevo en Claude Code

```bash
claude -p --resume <session-id> --output-format json "Resume lo que hemos concluido"
claude -n devoluciones-jueves "Lee resumen-devoluciones.md y empieza por «Qué ya no vale»."
```

La primera línea le pide el resumen a la sesión vieja sin abrirla; la segunda abre una sesión nueva con otro nombre. Desde dentro de la sesión vieja:

```text
/clear devoluciones-tienda             # contexto vacío; la sesión anterior se guarda con ese nombre
/rename devoluciones-jueves            # nombre para la nueva
```

### El resumen estructurado (ejemplo escrito a mano)

```markdown
# Resumen: devoluciones de octubre (jueves)

## Objetivo
Saber por qué subieron las devoluciones de la tienda en octubre y qué cambiar para que bajen.

## Hechos comprobados
- 7 de las 12 devoluciones de octubre son de pedidos entre 50 y 60 euros.
  Fuente: datos/devoluciones.csv, exportación del lunes.
- En esos pedidos se devuelve un artículo barato (calcetines, llavero, taza, pegatinas).
  Fuente: datos/devoluciones.csv, exportación del lunes.
- Dos tickets dicen que el artículo se añadió para no pagar el envío.
  Fuente: datos/tickets.csv (T-301 y T-309), lunes.

## Descartado
- Tallas, color y defectos como causa principal: son 5 de 12, repartidas por todo el mes y en
  pedidos de cualquier importe. No volver a mirarlo salvo dato nuevo.

## Decisiones
- El equipo elige la tarifa plana (rama «plana» del martes). La rama «umbral» queda aparcada.

## Qué ya no vale
- datos/devoluciones.csv: se volvió a exportar el miércoles con el mes completo. Releer.
- tienda/envio.py: reescrito el miércoles con la tarifa plana. Releer.
- Todo lo que la sesión del lunes concluyó sobre el umbral de 50 euros.

## Siguiente paso
Con los datos y el código de hoy, comprobar si el patrón de pedidos inflados se mantiene
y proponer los tests de la tarifa plana.
```

Las cifras salen de los datos inventados de la tienda de juguete.

### Abrir la sesión nueva con el resumen (empezar_de_nuevo.py, resumido)

```python
APARTADOS = ["Objetivo", "Hechos comprobados", "Descartado",
             "Decisiones", "Qué ya no vale", "Siguiente paso"]

def faltan(resumen: str) -> list[str]:
    return [a for a in APARTADOS if f"## {a}" not in resumen]

async def main():
    resumen = RESUMEN.read_text()
    if huecos := faltan(resumen):
        print("Al resumen le faltan apartados: " + ", ".join(huecos))
        return
    session_id = await preguntar(prompt_inicial(resumen))  # sin resume: sesión nueva
    if session_id:
        nombrar(session_id, "devoluciones-jueves")
```

`prompt_inicial()` pone delante del resumen tres instrucciones: si un fichero de hoy contradice el resumen, manda el fichero; empieza por releer «Qué ya no vale»; no cambies nada.

## Fuentes

- [Agent SDK · Sessions](https://code.claude.com/docs/en/agent-sdk/sessions): qué guarda una sesión, `resume`, `continue_conversation`, `fork_session`, `ResultMessage.session_id`, `ClaudeSDKClient`, `list_sessions()` y `rename_session()`, y por qué no depender de reanudar para retomar en otra máquina.
- [Claude Code · Sessions](https://code.claude.com/docs/en/sessions): nombrar con `-n` y `/rename`, `--resume` por nombre o id, opciones de arranque que no se restauran, sesiones de `-p` y del SDK fuera del selector, `/branch`, `--fork-session`, la misma sesión en dos terminales y `/clear`.
- [Claude Code · CLI reference](https://code.claude.com/docs/en/cli-reference): `-c`/`--continue`, `-r`/`--resume`, `-n`/`--name` y `--fork-session`.
- [Claude Code · Best practices](https://code.claude.com/docs/en/best-practices): limpiar tras dos correcciones fallidas y sesiones con nombre para trabajo de varios días.
- [Agent SDK · Modifying system prompts](https://code.claude.com/docs/en/agent-sdk/modifying-system-prompts): los avisos que Claude Code añade a la conversación, entre ellos la nota de fichero cambiado.
- [Claude Code · Hooks](https://code.claude.com/docs/en/hooks): el texto añadido por hooks se repite al reanudar y `SessionStart` vuelve a ejecutarse al reanudar o bifurcar.
- [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices): trabajo en varias ventanas de contexto; empezar con una ventana nueva frente a compactar.
- Paquete `claude-agent-sdk` para Python, versión 0.2.189.
- Vídeos relacionados de la serie: 02 y 03 (la investigación de las devoluciones), 04 (hooks), 07 (herramientas) y 10 (MCP).

## Transcripción

<details>
<summary>Ver la transcripción de la locución</summary>

Texto de la locución tal como se dice en el vídeo (los nombres de fichero y de campo se leen en voz alta: «punto md» es <code>.md</code>).

**1 · Un trabajo que no cabe en un día**

En los vídeos dos y tres pusimos a trabajar a un equipo de agentes en una investigación: por qué han subido las devoluciones de la tienda. Un trabajo así no se termina en una tarde. Dura varios días. Y entre un día y otro, el mundo sigue: alguien toca el código, llegan datos nuevos, el equipo decide cosas.

Hoy vamos a ver qué haces cuando vuelves a ese trabajo. Tienes tres caminos. Seguir la misma conversación donde la dejaste. Abrir una rama para probar algo sin perder lo que tenías. O empezar una conversación nueva con un resumen de lo que ya sabes. Los tres sirven, y elegir mal sale caro.

Primero, qué es una sesión. Es el historial de la conversación con el agente: tu petición, cada herramienta que pidió, cada resultado que recibió y cada respuesta que dio. Claude Code y el Agent SDK la guardan en disco mientras trabajas. Por eso puedes volver a ella después de cerrar el terminal o de reiniciar tu programa.

Volver a una sesión significa que el agente recupera todo ese contexto: los ficheros que ya leyó, el análisis que ya hizo y las decisiones que ya tomó. No tiene que empezar a mirar desde cero. Esa es la gran ventaja de reanudar. Y, como vamos a ver, también es su riesgo.

Porque hay un matiz que conviene grabarse desde el principio: la sesión guarda la conversación, no los ficheros. Lo que el agente leyó el lunes está en el historial tal como era el lunes. Si el martes alguien cambia ese fichero, la sesión no se entera. Para el agente, el fichero sigue diciendo lo que decía.

**2 · Reanudar una sesión con nombre**

Empezamos por lo más habitual: seguir mañana donde lo dejaste hoy. Para eso, la sesión se tiene que poder encontrar, y la forma más cómoda es ponerle un nombre. Nuestra investigación se va a llamar devoluciones tienda.

En Claude Code tienes dos maneras de nombrarla. Al arrancar, con la opción name, que también se escribe con una ene. O ya dentro de la sesión, con el comando rename. El nombre aparece en la lista de sesiones y en el título del terminal, y es lo que vas a usar para volver.

Al día siguiente, desde la terminal, usas la opción resume con ese nombre. Si hay una sesión que se llama exactamente así, la reabre directamente. Si el nombre encaja con varias, abre el selector de sesiones con ese texto ya escrito, para que elijas tú. Y en la misma línea puedes pasarle la primera petición del día.

Hay dos atajos más. La opción continue reabre la sesión más reciente de la carpeta en la que estás, sin nombre ni identificador. Va bien cuando trabajas en una sola cosa. Y la opción resume sin nada detrás abre el selector: una lista de sesiones donde puedes buscar, ver una vista previa y también cambiar el nombre.

Un detalle que confunde. Si no le pones nombre, la sesión aparece igualmente en la lista de sesiones en marcha con una etiqueta, hecha con el nombre de la carpeta y dos caracteres. Esa etiqueta no sirve para reanudar. Lo que sí sirve es el título que Claude Code genera a partir de tu primera petición. Aun así, un nombre elegido por ti es mucho más fácil de recordar.

Y algo que no se guarda: las opciones con las que arrancaste. Si el lunes abriste la sesión con un servidor eme ce pe, una carpeta extra o una lista de herramientas permitidas, el martes tienes que volver a pasarlas. Vuelve la conversación. La configuración del arranque, no.

Ahora, lo mismo por código, con el Agent SDK de Python. Aquí la pieza que cuenta no es el nombre, es el identificador de la sesión, el session id. Lo lees del mensaje de resultado, el result message, que lo trae siempre, tanto si la tarea salió bien como si terminó en error. Ese identificador es lo que guardas.

Para volver, se lo pasas a la opción resume junto con la petición nueva, y el agente sigue con todo el contexto anterior. Si solo quieres la sesión más reciente de la carpeta, sin guardar nada, tienes continue conversation. Las dos no se combinan: o la más reciente, o una concreta. Y si todo ocurre dentro del mismo programa, el cliente del SDK mantiene la sesión entre una pregunta y la siguiente sin que gestiones nada.

Aquí hay una diferencia que conviene conocer. La guía de la certificación habla de reanudar con el nombre de la sesión, y en Claude Code es exactamente así. Pero a noviembre de dos mil veintiséis, la documentación del SDK describe la opción resume con un identificador de sesión, no con un nombre. Que acepte un nombre desde Python no lo hemos podido comprobar.

Así que en la demo lo resolvemos sin adivinar. Al terminar la primera sesión le ponemos título con la función rename session. Y para volver, la función list sessions nos da las sesiones de la carpeta: buscamos la que tiene ese título y nos quedamos con su identificador. El nombre es para las personas. El identificador, para el código.

Y una trampa entre las dos herramientas. Las sesiones creadas con el SDK, o con Claude Code en modo no interactivo, no salen en el selector, y la opción continue las salta. Si quieres abrir en el terminal una sesión que empezó tu programa, pásale su identificador a la opción resume.

**3 · Lo que la sesión no sabe**

Volvamos a la semana de la tienda. El lunes abrimos la sesión devoluciones tienda y le pedimos que leyera cuatro ficheros: las devoluciones de octubre, los tickets de soporte, el cálculo del envío y la política de devoluciones. Lo que esperamos que encuentre, porque así hemos preparado los datos, es un patrón: pedidos que pasan justo del mínimo para el envío gratis, y luego devuelven lo que se añadió para llegar.

Esa misma tarde, alguien del equipo de precios sube ese mínimo de cincuenta a sesenta euros. Es un cambio de una línea en el fichero del envío. Pero el análisis del lunes se apoyaba justo en ese número. Y en la sesión sigue estando el fichero tal como lo leyó el agente: con cincuenta.

Si el martes reanudas sin decir nada, el agente trabaja con lo que tiene en el historial. Y lo que tiene es un resultado de herramienta viejo, que parece tan fiable como cualquier otro. Puede razonar sobre un umbral que ya no existe sin darse cuenta. No es un fallo del modelo: nadie le ha dicho que el mundo ha cambiado.

¿Y no se da cuenta solo? A noviembre de dos mil veintiséis, Claude Code puede añadir a la conversación una nota cuando un fichero que el agente editó cambia en disco. Fíjate en la palabra: editó. Este fichero lo leyó, no lo editó. Y la documentación no dice que esa nota llegue al reanudar. Así que no cuentes con ella.

La solución es sencilla, y es cosa tuya. Al reanudar, tu primer mensaje dice qué ha cambiado. Qué ficheros de los que ya analizó han cambiado, y qué cambió en cada uno. Qué ficheros siguen igual. Y una instrucción clara: vuelve a leer solo los que han cambiado, y dime qué conclusiones dependían de ellos.

¿Por qué decirle también lo que no ha cambiado? Porque si solo le dices que algo cambió, lo prudente para él es volver a mirarlo todo. Y entonces pierdes justo lo que querías ganar al reanudar: el trabajo ya hecho. Con la lista completa, vuelve a leer un fichero y conserva el resto del análisis.

Para saber qué ha cambiado no hace falta tirar de memoria. En la demo, al cerrar el lunes, guardamos una huella de cada fichero analizado. El martes la comparamos con la de ahora. De los cuatro ficheros, ha cambiado uno: el del envío. Con esa lista y una línea que explica el cambio, se monta el aviso.

Y el script del martes hace tres cosas. Busca la sesión por su nombre. Monta el aviso con los ficheros cambiados. Y reanuda con ese aviso delante de la pregunta del día: con el mínimo nuevo, ¿sigue en pie el patrón del lunes?

Si en Claude Code esto lo haces a menudo, se puede apoyar en un hook, que vimos en el vídeo cuatro. Pero con un detalle. El texto que un hook añadió a mitad de sesión se guarda, y al reanudar se repite tal cual, sin volver a ejecutar el hook: una fecha o un commit que metió quedan viejos. El hook de inicio de sesión, en cambio, sí vuelve a ejecutarse al reanudar, y ese es el sitio para refrescar el contexto.

**4 · Bifurcar: dos caminos desde el mismo análisis**

Martes por la tarde. Con el análisis al día, el equipo quiere rehacer el cálculo del envío para que no compense inflar pedidos. Hay dos ideas. Una: mantener el envío gratis por umbral, pero descontarlo del reembolso si una devolución deja el pedido por debajo. Otra: quitar el umbral y cobrar a todos una tarifa plana baja.

Las dos parten del mismo sitio: todo lo que el agente ya sabe de las devoluciones. Si las pruebas una detrás de otra en la misma conversación, la primera condiciona a la segunda. Y si abres dos sesiones nuevas, cada una tiene que volver a analizarlo todo. Lo que quieres es copiar la conversación hasta aquí y seguir por dos caminos distintos. Eso es bifurcar.

Bifurcar crea una sesión nueva que empieza con una copia del historial de la original. La copia tiene su propio identificador. La original no se toca: conserva su identificador y su historial, y puedes volver a ella cuando quieras. Al final tienes sesiones independientes, que reanudas por separado.

En Claude Code, dentro de la sesión, tienes el comando branch, con un nombre si quieres. Copia la conversación hasta ese punto, te cambia a la copia y te enseña los dos identificadores: el de la rama y el de la original. Desde la terminal, añades la opción fork session a resume o a continue.

Por código es la misma opción resume, con el identificador de la base, más fork session a verdadero. El identificador de la rama lo lees, como siempre, del result message, y es distinto del original. En la demo lanzamos las dos ramas a la vez, cada una con su encargo, y les ponemos nombre para encontrarlas después.

Y ahora, la advertencia más importante del vídeo. Bifurcar copia la conversación, no los ficheros. Si una rama edita el cálculo del envío, ese cambio es real para todas las sesiones que trabajan en la misma carpeta. Dos ramas que editan el mismo fichero se pisan el trabajo.

Por eso, en la demo, las ramas son de solo lectura: cada una escribe su propuesta y sus tests en la respuesta, sin tocar nada. Si de verdad quieres que cada rama cambie código, dale a cada una su propia copia del repositorio. Para eso están los worktrees: sesiones en paralelo, cada una en su rama de git.

Con las dos propuestas delante, comparas como compararías dos presupuestos: qué tests proponen, qué casos cubren, cuánto código tocan. La que gane la sigues reanudando su rama. La otra no estorba: se queda en la lista con su nombre, por si mañana hace falta.

Un último aviso. Si reanudas la misma sesión en dos terminales a la vez, sin bifurcar, las dos escriben en el mismo historial, y cuando vuelvas a ella pueden faltar mensajes de una de las dos. Para seguir dos caminos a la vez, la respuesta es siempre la misma: bifurca cada uno.

**5 · Empezar de nuevo con un resumen**

Jueves. Han pasado cosas. El miércoles se volvieron a exportar las devoluciones con el mes completo. El equipo eligió la tarifa plana, y el fichero del envío está reescrito. Y la sesión del lunes arrastra lecturas de datos que ya no son los de ahora, dos ramas de discusión y alguna hipótesis que se descartó.

Podrías reanudar y mandar un aviso largo: esto cambió, esto también, y esto otro. Pero cuando el aviso ocupa más que lo que sigue valiendo, reanudar deja de compensar. El agente tendría delante muchos resultados de herramienta viejos y una lista de correcciones encima. Y en cada paso tendría que acordarse de qué parte de lo que ve ya no vale.

Una sesión nueva con un resumen estructurado evita ese problema. El agente empieza solo con lo que sigue siendo cierto, escrito de forma ordenada, y lee los ficheros de hoy por primera vez. No hay un resultado viejo compitiendo con uno nuevo. Esa es la razón de fondo: no le pides que olvide, le das menos cosas que olvidar.

La documentación va en la misma línea, a noviembre de dos mil veintiséis, cada página por su motivo. La de sesiones del SDK, para retomar trabajo en otra máquina, propone no depender de reanudar: guardar los resultados, las decisiones y los cambios, y pasarlos al prompt de una sesión nueva. Y la guía de prompts dice que, al limpiar el contexto, a veces conviene empezar con una ventana nueva en lugar de compactar, porque el estado se recupera bien desde los ficheros.

Claude Code añade un motivo distinto. Si has corregido lo mismo dos veces y sigue mal, una tercera corrección solo suma intentos fallidos a una conversación que el modelo vuelve a leer entera. Mejor limpiar y escribir una petición nueva que recoja lo aprendido. El comando clear empieza con el contexto vacío y guarda la sesión anterior, que puedes reanudar después.

¿Qué lleva el resumen? En la demo, seis apartados fijos. El objetivo de la investigación. Los hechos comprobados, cada uno con su fuente y su fecha. Lo descartado y por qué, para que nadie lo vuelva a probar. Las decisiones tomadas. Lo que ya no vale, con los ficheros que hay que volver a leer. Y el siguiente paso.

Lo de estructurado no es por estética. Con apartados fijos, quien escribe el resumen no se deja nada importante, y el agente sabe dónde mirar. La fuente y la fecha de cada hecho le dicen cuánto fiarse. Y el apartado de lo que ya no vale es el que más ayuda: convierte un historial confuso en una lista corta de cosas por comprobar.

¿Quién lo escribe? Puedes pedírselo a la propia sesión vieja antes de dejarla, con una petición que reanuda y solo pide el resumen. Pero revísalo tú antes de usarlo. Si el resumen arrastra un dato viejo, la sesión nueva lo hereda como si fuera cierto, y ahora sin ninguna pista de que no lo es.

El script del jueves no reanuda nada. Lee el resumen, comprueba que están los seis apartados, monta la primera petición con el resumen dentro y lanza una consulta normal, sin resume. A la sesión nueva le damos otro nombre, devoluciones jueves. La del lunes sigue ahí, por si hay que consultar algo.

**6 · Reanudar o empezar de nuevo**

Juntemos todo en una decisión. La pregunta no es cuánto tiempo ha pasado, sino cuánto de lo que hay en la conversación sigue valiendo. Si vale casi todo, reanudar es lo mejor que tienes. Si buena parte está vieja, un resumen y una sesión nueva.

Reanuda cuando el análisis sigue en pie y han cambiado pocos ficheros, que puedes nombrar y explicar en un aviso corto. Ese fue nuestro martes: un fichero, una línea de explicación, y el resto del trabajo intacto. Reanudar ahorra volver a leer y volver a razonar lo que ya estaba bien.

Empieza de nuevo cuando los resultados de herramienta del historial ya no describen el mundo: datos reexportados, ficheros reescritos, decisiones que han dado la vuelta. También cuando la conversación arrastra intentos fallidos o caminos descartados que distraen más de lo que ayudan. Y recuerda que reanudar no sale gratis: cada petición vuelve a mandar la conversación entera. Ese fue nuestro jueves.

Y bifurca cuando el pasado vale y lo que no sabes es el futuro: dos maneras de seguir desde el mismo punto. Una regla práctica para cada vez que vuelvas a un trabajo: antes de escribir nada, pregúntate qué ha cambiado desde la última vez. Si cabe en un párrafo, reanuda y díselo. Si no cabe, resume y empieza de nuevo.

**7 · Repaso y práctica**

Cuatro ideas para llevarte. Una sesión guarda la conversación, no los ficheros. Reanudar con nombre te devuelve todo el contexto, y lo que haya cambiado se lo dices tú. Bifurcar copia la conversación para probar dos caminos, pero los ficheros siguen siendo los mismos. Y cuando lo viejo pesa más que lo que vale, un resumen estructurado y una sesión nueva.

Tres preguntas para comprobar que lo tienes. Una: reanudas una sesión del viernes y sabes que alguien cambió dos de los ficheros que analizó; ¿qué escribes en tu primer mensaje? Dos: bifurcas para probar dos refactorizaciones y las dos ramas editan el mismo fichero; ¿qué pasa y cómo lo evitas? Tres: ¿qué apartado del resumen le ahorra más errores a la sesión nueva, y por qué?

La práctica. Abre una sesión con nombre sobre un proyecto tuyo y pide un análisis. Ciérrala, cambia un fichero de los que leyó y bifúrcala dos veces: en una rama reanudas sin avisar, en la otra avisando. Compara las respuestas. Después escribe el resumen con los seis apartados y empieza con él una sesión nueva.

En el siguiente vídeo empezamos un bloque nuevo, el de las herramientas. Y lo empezamos por lo básico: cómo escribir una herramienta para que el modelo la elija bien, justo cuando toca.

</details>

