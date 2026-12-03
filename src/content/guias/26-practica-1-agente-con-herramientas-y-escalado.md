---
title: "Vídeo 26 · Práctica 1: agente con herramientas y escalado"
description: "Construimos de principio a fin el agente de soporte de la tienda en cinco pasos: herramientas en un servidor MCP, un bucle que sabe cuándo parar, errores estructurados, una regla de importe que ningún prompt puede saltarse con traspaso a una persona, y un mensaje con tres asuntos. Con el Agent SDK y con el bucle escrito a mano."
ruta: "claude-certified-architect"
orden: 26
duracion: "19 min"
video: "26-practica-1-agente-con-herramientas-y-escalado.mp4"
subtitulos: "/subtitulos/claude-certified-architect/26-practica-1-agente-con-herramientas-y-escalado.es.vtt"
---

Construimos de principio a fin el agente de soporte de la tienda en cinco pasos: herramientas en un servidor MCP, un bucle que sabe cuándo parar, errores estructurados, una regla de importe que ningún prompt puede saltarse con traspaso a una persona, y un mensaje con tres asuntos. Con el Agent SDK y con el bucle escrito a mano.

<p class="guia__nota">Dura 19 min. Los títulos de cada capítulo saltan a ese punto del vídeo.</p>

> **Sobre la demo:** no se ha ejecutado contra Claude. Las comprobaciones que no necesitan modelo (las herramientas, los errores, los hooks, que son funciones que el SDK ejecuta antes o después de cada herramienta, y la regla del bucle) sí se han ejecutado en local. Lo que hace el agente con cada mensaje es lo que se espera, no algo observado; la ficha de traspaso de ejemplo la hemos escrito nosotros.

## Resumen por capítulos

### 1 · El catálogo y su pareja difícil

<p><button type="button" class="ir-a" data-t="19">▶ Ir a 0:19</button></p>

- **Un vídeo distinto: no hay nada nuevo que aprender.** Construimos el primer ejercicio de preparación que propone la guía de la certificación: un agente de soporte con herramientas, errores que sabe usar, una regla que se cumple siempre y el paso a una persona.
- **Cada pieza sale de un vídeo anterior y no se vuelve a explicar:**

| Pieza | Vídeo |
|---|---|
| El bucle | 01 |
| La regla de importe y el traspaso | 04 |
| El catálogo de herramientas | 07 |
| Los errores | 08 |
| Los criterios para escalar | 22 |

- **Cinco pasos, uno por capítulo, cada uno con dos mitades:** construir algo y comprobar que funciona. Lo que no necesita modelo se ha ejecutado; lo que sí, se cuenta como lo que se espera.
- **Los datos, unificados.** La clienta es Lucía Romero (vídeo 04). Sus pedidos son los de la tienda del vídeo 08, que allí eran de Ana. La lámpara de pie del 04 pasa a ser un pedido aparte, el 1044. El 1050 sigue siendo de otra cuenta.
- **El proyecto:** un núcleo que no depende de ningún SDK (la tienda, las descripciones, los errores, los servicios falsos con sus reintentos, las reglas y el prompt de sistema) y, encima, dos formas de ejecutarlo: con el Agent SDK (la librería para programar agentes con el motor de Claude Code), que lleva el bucle por ti, y con el bucle escrito a mano sobre la API. Cada fichero dice en su cabecera de qué vídeo sale y qué ha cambiado.
- **Paso 1: las herramientas, en un servidor MCP.** MCP (Model Context Protocol) es el protocolo estándar para ofrecer herramientas a un agente. El ejercicio pide tres o cuatro; usamos las cuatro consultas del vídeo 07 (`buscar_pedido`, `comprobar_devolucion`, `calcular_reembolso` y `estado_devolucion`) en un servidor `tienda` dentro del mismo programa, como en el 08.
- **Tres acciones más, porque los pasos siguientes las necesitan:** `abrir_devolucion` (vídeo 08, la que choca con el plazo), `reembolsar` y `traspasar_a_persona` (vídeo 04). Siete en total. `reembolsar` lleva ahora el esquema completo, porque el bucle a mano se lo manda tal cual a la API.
- **La pareja difícil del vídeo 07.** `comprobar_devolucion` responde a «¿puedo devolver esto?»; `estado_devolucion`, a «¿cómo va mi devolución?». Las dos reciben el mismo número de pedido, así que solo las separa la descripción: qué hace, cuándo usarla y, sobre todo, cuándo no. Antes del 07 eran dos herramientas de una frase y el modelo tenía que adivinar.
- **Las acciones nuevas siguen la misma pauta.** La descripción de `reembolsar` dice que mueve dinero de verdad, que antes hay que consultar el pedido y que, si te bloquean un reembolso grande, traspases el caso. La de `traspasar_a_persona` dice cuándo usarla, que no mueve dinero y que des al cliente la referencia.
- **Comprobarlo:** dos peticiones ambiguas del vídeo 07. «Ya no quiero un artículo del pedido 1042, ¿qué hago?» no dice «devolver», pero pregunta si se puede: se espera `comprobar_devolucion`. «Mandé de vuelta el paquete del 1041 hace una semana, ¿sabéis algo?» es de una devolución abierta: se espera `estado_devolucion`. Es una petición de cada lado, no una medición; para contar aciertos está la comparación del 07.

### 2 · El bucle que sabe cuándo parar

<p><button type="button" class="ir-a" data-t="258">▶ Ir a 4:18</button></p>

- **Paso 2: un bucle que mira el motivo de parada** para decidir si ejecuta herramientas o da la respuesta final. Es el del vídeo 01, con el SDK de la API y dos cambios: las herramientas son las siete del servidor y, antes de ejecutar, pasan por las reglas del paso 4.
- **Una vuelta:** llama a la API con el prompt de sistema, las herramientas y la conversación entera, y mira `stop_reason` (el campo de la respuesta que dice por qué paró el modelo). Si vale `tool_use` (el modelo pide herramientas), ejecuta cada una, devuelve un `tool_result` por cada una, con la marca `is_error` si falló, y vuelve a llamar. Si vale `end_turn`, sale con el texto.
- **Sin servidor MCP en medio.** De cada herramienta se coge su nombre, descripción y esquema para mandarlos a la API, y para ejecutarla se llama a su mismo manejador. El bucle a mano y el agente del SDK usan exactamente las mismas siete herramientas y los mismos errores.
- **Los demás motivos de parada.** A noviembre de 2026 la documentación lista siete (vídeo 01). `pause_turn` se reenvía y sigue, aunque aquí no debería darse porque no hay herramientas que ejecute el servidor. Con el resto (respuesta cortada, negativa, secuencia de parada) el bucle no sigue a ciegas: devuelve qué ha pasado.
- **Red de seguridad de 25 vueltas**, con holgura (el mensaje de tres asuntos puede necesitar una docena). No es la forma de parar: el bucle para cuando el modelo dice `end_turn`. Las 25 solo evitan que un fallo lo deje girando sin fin.
- **Con el Agent SDK el bucle ya viene hecho.** Le pasas el servidor `tienda`, quitas las herramientas integradas con `tools=[]`, preapruebas las siete con el comodín `mcp__tienda__*` y le das el prompt de sistema y los hooks.
- **El prompt de sistema es el mismo en las dos formas**, montado por bloques: política de devoluciones y criterios para escalar (vídeo 22), forma de trabajar (vídeo 04) y convención de errores (vídeo 08).
- **Comprobarlo es mirar la ejecución.** El bucle a mano imprime cada vuelta con su `stop_reason`: con los tres asuntos se espera una serie de `tool_use` y una última `end_turn`, antes de 25. En el SDK no ves cada vuelta, pero el mensaje de resultado final trae el número de vueltas (`num_turns`) y el `stop_reason` con que terminó, y el programa los imprime.

### 3 · Cuatro errores, cuatro reacciones

<p><button type="button" class="ir-a" data-t="423">▶ Ir a 7:03</button></p>

- **Paso 3: errores estructurados**, que ya vienen del vídeo 08. La marca de error le dice al agente que la llamada falló: en MCP es `isError`, todo junto; en el manejador de Python, `is_error`, con guion bajo. Y en Python el decorador `@tool` solo reenvía el contenido y esa marca.
- **Lo demás va dentro del texto**, como un JSON con cuatro campos que son convención nuestra: `tipo`, `reintentable`, `detalle` y `para_cliente`. Por eso el prompt de sistema explica qué significa cada campo y qué hacer con cada tipo (bloque copiado del 08).
- **La trampa del 08:** en Python, si escribes la marca a la manera de MCP (`isError`), el paquete no la reconoce y el error viaja como un éxito. Lo evita que todos los errores salgan de una sola función, `error()`.
- **Cuatro casos, ejecutados en local sin modelo** a través de un cliente MCP dentro del mismo programa, así que lo que se ve es lo que viaja por MCP:

| Tipo | Caso | Reintentable | Qué debe hacer el agente |
|---|---|---|---|
| Transitorio | El servicio de envíos no responde. La herramienta ya reintenta por dentro: tres intentos, con esperas de medio segundo y de un segundo | Sí | Repetir la llamada una vez como mucho; si vuelve a fallar, usar la frase para el cliente («ahora mismo no puedo consultar el envío») |
| Validación | El número de pedido llega con almohadilla | No (repetir lo mismo da lo mismo) | Corregir la entrada como dice el detalle y volver a llamar, o preguntar si no está claro |
| Negocio | Zapatillas del 1038, entregadas el 2 de octubre: `abrir_devolucion` devuelve que el plazo terminó el 1 de noviembre (30 días desde la entrega) | No | No repetir y explicar el plazo con la frase de la herramienta, sin hacer cuentas con fechas ni inventarse la política |
| Permiso | El pedido 1050 es de otra cuenta | No | No dar ningún dato ni confirmar que existe. La frase para el cliente es la misma que con un pedido que no existe |

- **Comprobar al agente** exige el modelo: hay un mensaje por error. Con la almohadilla, también vale que la quite antes de llamar, guiado por la descripción del parámetro, y entonces el error no llega a salir. Todo esto es lo que se espera, no lo que hemos visto.

### 4 · El límite y el traspaso

<p><button type="button" class="ir-a" data-t="616">▶ Ir a 10:16</button></p>

- **Paso 4: una regla de negocio que ningún prompt pueda saltarse.** La del vídeo 04: un reembolso de más de 150 € (límite nuestro, para el ejemplo) no lo decide el agente, lo decide una persona. Con su compañera, la puerta previa: no hay reembolso de un pedido que no se haya consultado antes.
- **Las dos reglas son funciones puras, sin SDK**, copiadas del 04 con un cambio: la puerta se abre con `buscar_pedido` (allí era `comprobar_pedido`, que pedía el email), porque el servidor ya comprueba que el pedido es de quien escribe. Un resultado con error no abre nada.
- **En el Agent SDK se conectan con hooks:** dos `PreToolUse` sobre `reembolsar` (la puerta y el límite) y un `PostToolUse` sobre `buscar_pedido`, que abre la puerta. El matcher lleva el nombre completo: `mcp__tienda__reembolsar`.
- **Tres detalles del vídeo 04 que aquí importan:**
  - `deny` va en minúsculas.
  - Si un hook lanza una excepción o no devuelve nada, por defecto no bloquea. Por eso el matcher de `reembolsar` lleva `on_failure="block"`.
  - Los hooks se evalúan antes que las herramientas preaprobadas, así que el comodín que aprueba las siete no se salta la regla.
- **El bloqueo redirige, no es un no a secas.** El modelo lee el motivo donde esperaba el resultado: el reembolso de 189 € pasa del límite de 150; no lo hagas tú, llama a `traspasar_a_persona` con el motivo `pasa_del_limite` y dile al cliente que lo revisa una persona.
- **El traspaso, con un cuarto motivo.** El esquema es el del vídeo 22, con su campo `motivo_escalado` y tres criterios: el cliente pide una persona, la política no cubre el caso o no se avanza. Se añade `pasa_del_limite`, porque este traspaso no lo decide el modelo por un criterio: se lo impone una regla. El bloque de criterios del prompt se amplía para dejarle sitio; lo demás sigue igual. Por qué el enfado del cliente no es motivo para escalar, en el vídeo 22.
- **En el bucle a mano no hay hooks: la regla la pone tu código.** Antes de ejecutar `reembolsar`, el bucle llama a la misma función de las reglas; si hay motivo, no ejecuta nada y devuelve un `tool_result` con la marca de error y ese motivo. Después de un `buscar_pedido` correcto, anota el pedido en la puerta.
- **Cambia dónde vive la regla, no la regla.** La comprobación local lo enseña: `reembolsar` llamada sola, sin hook ni bucle, reembolsa los 189 €. La regla no está dentro de la herramienta, está delante, así que cada camino que llegue a ella tiene que pasar por el hook o por tu código.
- **Comprobación sin modelo** (ejecutada), con entradas escritas a mano: reembolsar sin consultar, `deny`; tras un `buscar_pedido` con error, `deny`; tras consultarlo bien, sin opinión. Con el límite, 54,90 y 150,00 pasan y 189,00 da `deny`. En el bucle a mano, el reembolso de 189 sale bloqueado (primero por la puerta, luego por el límite) y la lista de reembolsos sigue vacía.
- **Comprobación con modelo** (lo que se espera): Lucía dice que la lámpara del 1044 llegó rota y pide su precio. El agente consulta el pedido, intenta reembolsar 189 €, el hook lo bloquea y traspasa. Al final, ningún reembolso y una ficha en la cola.
- **La ficha tiene que bastarle a quien no ha visto la conversación.** La que esperamos (escrita por nosotros): motivo `pasa_del_limite`, clienta Lucía Romero, pedido 1044, la lámpara llegó rota, 189 €, lo comprobado con su dato y la recomendación: reembolsar, porque la política cubre los artículos rotos.

### 5 · Tres asuntos, una respuesta

<p><button type="button" class="ir-a" data-t="876">▶ Ir a 14:36</button></p>

- **Paso 5: un mensaje con varios asuntos.** Lucía quiere devolver las zapatillas del 1043 porque le quedan pequeñas, pregunta cómo va la devolución del 1041 y dice que la lámpara del 1044 llegó rota y quiere su precio. Tres asuntos con caminos distintos.
- **Separarlos no lo hace ninguna pieza del SDK:** lo hace el modelo, guiado por el prompt (líneas del vídeo 04): separa los asuntos, resuélvelos todos antes de contestar y contesta una sola vez, con lo hecho y lo pendiente. Es guía, no garantía, y está bien que lo sea: partir la petición no mueve dinero.
- **El recorrido esperado:**

| Asunto | Qué se espera |
|---|---|
| Las zapatillas (1043) | `comprobar_devolucion`: se pueden devolver hasta el 10 de diciembre. `calcular_reembolso`: 54,90 €. Abre la devolución, consulta el pedido si no lo ha hecho y reembolsa: por debajo del límite, la puerta y el límite lo dejan pasar |
| La otra devolución (1041) | La pareja difícil: la pregunta es «cómo va», así que `estado_devolucion`. Respuesta: en revisión, sin fecha de reembolso |
| La lámpara (1044) | `calcular_reembolso`: 189 €. Al pedir `reembolsar`, el hook bloquea y el agente traspasa con `pasa_del_limite` |

- **Las consultas pueden ir a la vez:** llevan la marca de solo lectura del vídeo 04 (`readOnlyHint`), que deja al SDK ejecutarlas en paralelo.
- **Una sola respuesta** que hable de los tres: el reembolso de 54,90 por las zapatillas, la devolución del 1041 en revisión y la lámpara en manos de una persona que le escribirá. Recorrido esperado: la demo no se ha ejecutado contra Claude.
- **Comprobarlo:** el programa imprime los reembolsos hechos y la cola de traspasos. Lo esperado: un solo reembolso (54,90) y un solo traspaso (la lámpara). La respuesta no se comprueba por programa: la lees tú y miras que hable de los tres asuntos en un solo mensaje.
- **Si la conversación se alargara**, entraría el vídeo 21: un bloque con los hechos del caso (importes, fechas) que viaja en cada petición para que no se pierdan al resumir. El ejercicio no lo pide y no lo montamos, pero encaja sin tocar lo demás.
- **Las dos formas de ejecutarlo.** No cambian las siete herramientas, sus descripciones y errores, el prompt ni las reglas. Cambia quién lleva el bucle (el SDK o tu código) y dónde vive la regla (en un hook o justo antes de ejecutar). Comparten núcleo, así que pasas de una a otra sin reescribir nada.

### 6 · Repaso y práctica

<p><button type="button" class="ir-a" data-t="1055">▶ Ir a 17:35</button></p>

- **Cuatro ideas:**
  - Un agente completo es la suma de piezas pequeñas que ya conoces, cada una en su sitio.
  - Las descripciones deciden qué herramienta elige el modelo.
  - Un error útil dice qué pasó, si repetir sirve y qué decirle al cliente.
  - Lo que mueve dinero se protege fuera del modelo, en un hook o en tu código, nunca solo en el prompt.
- **Tres preguntas para comprobar que lo tienes:**
  1. El agente pide reembolsar antes de consultar el pedido. ¿Qué le llega y qué debería hacer después?
  2. En el bucle a mano llega un `stop_reason` que no es `tool_use` ni `end_turn`. ¿Por qué no basta con seguir?
  3. Otro agente sin tus hooks puede llamar a `reembolsar`. ¿Sigue protegido el límite?
- **Práctica:** añade a la demo una regla para que un mismo pedido no se pueda reembolsar dos veces. Escríbela una sola vez en las reglas, conéctala en el hook y en el bucle, y añade a la comprobación local un caso que la incumpla. Luego escribe un mensaje con dos asuntos tuyos y mira si el agente los resuelve en una sola respuesta.
- **Próximo vídeo:** la segunda práctica, Claude Code configurado para un equipo, con la tienda de Ana y Luis. Del agente que atiende a clientes al que trabaja con el código.

## Código y comandos

El código de la demo, para copiarlo. No se ha ejecutado contra Claude; las reglas y los hooks sí se han probado en local.

### La descripción de las dos acciones nuevas

```python
DESC_REEMBOLSAR = (
    "Devuelve dinero al cliente por un pedido. Mueve dinero de verdad. "
    "Úsala cuando el reembolso le corresponda según la política y ya sepas el importe: "
    "por ejemplo, después de calcular_reembolso o por un artículo que llegó roto. "
    "Antes tiene que haberse consultado el pedido con buscar_pedido. "
    "Los reembolsos grandes no los puedes hacer tú: si te lo bloquean, traspasa el caso. "
    "Devuelve la referencia del reembolso."
)

DESC_TRASPASAR = (
    "Deja el caso en la cola de una persona del equipo, con un resumen que se entiende "
    "sin leer la conversación. No mueve dinero. "
    "Úsala solo en los casos que dice el prompt de sistema o cuando una regla te bloquee "
    "una acción y te pida traspasar. "
    "Devuelve la referencia del traspaso; díselo al cliente."
)
```

La misma pauta del vídeo 07: qué hace, cuándo usarla y qué devuelve.

### Todos los errores salen de una función

```python
def error(tipo: str, detalle: str, para_cliente: str | None) -> dict:
    """Un fallo, marcado como error y con lo que el agente necesita para decidir.
    para_cliente va a None cuando no hay un cliente delante (los tickets del subagente)."""
    cuerpo = {
        "tipo": tipo,
        "reintentable": REINTENTABLE[tipo],
        "detalle": detalle,            # para el agente: qué falló y qué probar
        "para_cliente": para_cliente,  # una frase que el agente puede decir tal cual
    }
    return {"content": texto(cuerpo), "is_error": True}  # en Python, con guion bajo
```

Y en el prompt de sistema, qué hacer con cada tipo:

```text
- transitorio: repite la llamada una vez como mucho; si vuelve a fallar, usa para_cliente.
- validacion: corrige la entrada como dice el detalle, o pregúntale al cliente.
- negocio: no reintentes; explícaselo al cliente con para_cliente.
- permiso: no reintentes y no des ningún dato del pedido; usa para_cliente.
```

### Las reglas, como funciones puras

```python
LIMITE_EUROS = 150.00  # nuestro, para el ejemplo


class Puerta:
    """Recuerda qué pedidos se han consultado con buscar_pedido en esta sesión."""

    def __init__(self) -> None:
        self.consultados: set[str] = set()

    def anotar(self, datos: dict | None) -> None:
        # Un error también es un objeto, pero no trae numero_pedido: no abre la puerta.
        if datos and "numero_pedido" in datos and "tipo" not in datos:
            self.consultados.add(str(datos["numero_pedido"]))

    def motivo_para_bloquear(self, entrada: dict) -> str | None:
        numero = str(entrada.get("numero_pedido", ""))
        if numero in self.consultados:
            return None
        return (f"El pedido {numero} no está consultado. Llama antes a buscar_pedido "
                "con ese número y reembolsa solo si responde con los datos del pedido.")


def motivo_por_limite(entrada: dict) -> str | None:
    importe = float(entrada.get("importe", 0))
    if importe <= LIMITE_EUROS:
        return None
    return (f"Un reembolso de {importe:.2f} euros pasa del límite de {LIMITE_EUROS:.2f}. "
            "No lo hagas tú: llama a traspasar_a_persona con motivo_escalado "
            "pasa_del_limite y el resumen del caso, y dile al cliente que lo revisa "
            "una persona.")


def motivo_para_reembolsar(puerta: Puerta, entrada: dict) -> str | None:
    """Las dos reglas juntas, en el orden en que las mira bucle.py."""
    return puerta.motivo_para_bloquear(entrada) or motivo_por_limite(entrada)
```

Cada función devuelve `None` si la llamada puede seguir, o el motivo que leerá el modelo. Las usan los hooks y el bucle a mano.

### Con el Agent SDK: opciones y hooks

Los hooks conectan las reglas al SDK; `denegar()` es la salida que bloquea la llamada y le da el motivo al modelo.

```python
def denegar(motivo: str) -> dict[str, Any]:
    """Salida de PreToolUse que bloquea la llamada. El modelo lee el motivo."""
    return {"hookSpecificOutput": {
        "hookEventName": "PreToolUse",
        "permissionDecision": "deny",  # en minúsculas: «Deny» cuenta como fallo
        "permissionDecisionReason": motivo,
    }}

HOOKS = {
    "PreToolUse": [
        HookMatcher(matcher="mcp__tienda__reembolsar",
                    hooks=[hooks.puerta_previa, hooks.limite_reembolso],
                    on_failure="block"),  # si un hook falla, no hay reembolso
    ],
    "PostToolUse": [
        HookMatcher(matcher="mcp__tienda__buscar_pedido",
                    hooks=[hooks.anotar_comprobado]),
    ],
}

def opciones() -> ClaudeAgentOptions:
    return ClaudeAgentOptions(
        system_prompt=SISTEMA,
        tools=[],  # sin las herramientas integradas: solo las de la tienda
        mcp_servers={"tienda": servidor.SERVIDOR},
        allowed_tools=["mcp__tienda__*"],  # los hooks se evalúan antes que esta lista
        hooks=HOOKS,
        max_turns=25,  # red de seguridad, no la forma de parar (vídeo 01)
    )
```

### Con el bucle a mano: el stop_reason y la regla antes de ejecutar

```python
def ejecutar(bloque, puerta: Puerta) -> dict:
    """La regla antes, la herramienta después, y el tool_result siempre."""
    if bloque.name == "reembolsar":
        if motivo := motivo_para_reembolsar(puerta, bloque.input):
            return resultado(bloque, motivo, True)  # bloqueado: no se ejecuta
    try:
        salida = asyncio.run(MANEJADORES[bloque.name](bloque.input))
    except Exception as fallo:  # entrada que no cumple el esquema, por ejemplo
        return resultado(bloque, f"Error: {fallo!r}", True)
    texto = "".join(b["text"] for b in salida["content"])
    es_error = salida.get("is_error", False)
    if bloque.name == "buscar_pedido" and not es_error:
        puerta.anotar(json.loads(texto))  # abre la puerta para ese pedido
    return resultado(bloque, texto, es_error)


def agente(pregunta: str) -> str:
    cliente = anthropic.Anthropic()  # la clave la lee el SDK del entorno
    mensajes = [{"role": "user", "content": pregunta}]
    puerta = Puerta()  # una por conversación
    for vuelta in range(1, RED_DE_SEGURIDAD + 1):
        respuesta = cliente.messages.create(
            model=MODELO, max_tokens=16000, system=SISTEMA, tools=HERRAMIENTAS,
            messages=mensajes)
        parada = respuesta.stop_reason
        print(f"  vuelta {vuelta}: stop_reason = {parada}")
        mensajes.append({"role": "assistant", "content": respuesta.content})
        if parada == "end_turn":
            return "".join(b.text for b in respuesta.content if b.type == "text")
        if parada == "tool_use":
            pedidas = [b for b in respuesta.content if b.type == "tool_use"]
            for b in pedidas:
                print(f"    → {b.name} {b.input}")
            resultados = [ejecutar(b, puerta) for b in pedidas]
            mensajes.append({"role": "user", "content": resultados})
            continue
        if parada == "pause_turn":  # se reenvía tal cual y sigue (aquí no debería darse)
            continue
        return f"[sin terminar: {SIN_TERMINAR.get(parada, parada)}]"
    return "[sin terminar: se agotó la red de seguridad]"
```

- `RED_DE_SEGURIDAD` vale 25: no es la forma de parar, solo evita un bucle sin fin.
- `MODELO`: una constante con el identificador del modelo, definida al principio de `bucle.py`.
- `SIN_TERMINAR`: traduce el resto de motivos de parada a una explicación en vez de seguir a ciegas.

### El mensaje de los tres asuntos

Lo que escribe Lucía en el paso cinco, para probar que el agente separa los asuntos y contesta una sola vez.

```text
Hola, soy Lucía. Tres cosas. Quiero devolver las zapatillas ZAP-41 del pedido 1043,
que me quedan pequeñas. ¿Cómo va la devolución del pedido 1041? Y la lámpara de pie
del pedido 1044 llegó rota: quiero que me devolváis su precio.
```

## Fuentes

- API, [Handling stop reasons](https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons): los siete valores de `stop_reason` y qué hacer con cada uno.
- Agent SDK, [Hooks](https://code.claude.com/docs/en/agent-sdk/hooks): bloquear cuando un hook falla (`on_failure="block"`) y el nombre de las herramientas MCP en el matcher.
- Agent SDK, [Custom tools](https://code.claude.com/docs/en/agent-sdk/custom-tools): `is_error` en Python, `tools=[]`, el comodín de servidor y las anotaciones.
- Agent SDK, [Permissions](https://code.claude.com/docs/en/agent-sdk/permissions): los hooks se evalúan antes que las herramientas preaprobadas.
- Vídeos relacionados del curso: 01 (el bucle), 04 (la regla de importe, los hooks y el traspaso), 07 (el catálogo y la pareja difícil), 08 (errores estructurados), 21 (los hechos del caso) y 22 (criterios para escalar).

## Transcripción

<details>
<summary>Ver la transcripción de la locución</summary>

Texto de la locución tal como se dice en el vídeo (los nombres de fichero y de campo se leen en voz alta: «punto md» es <code>.md</code>).

**1 · El catálogo y su pareja difícil**

Este vídeo es distinto. No hay nada nuevo que aprender: todo lo que vas a ver se explicó antes en la serie. Hoy construimos, de principio a fin, el primer ejercicio que propone la guía de la certificación para prepararse: un agente de soporte con herramientas, errores que sabe usar, una regla que se cumple siempre y el paso a una persona.

El agente es el de la tienda, el que ha ido saliendo por la serie, ahora completo. Cada pieza viene de un vídeo. El catálogo de herramientas, del siete. Los errores, del ocho. La regla de importe y el traspaso, del cuatro. El bucle, del uno. Y los criterios para escalar, del veintidós. En cada pieza te diré de dónde sale, y no la volveré a explicar.

El ejercicio tiene cinco pasos, y cada uno tiene dos mitades: construir algo y comprobar que funciona. El vídeo sigue esos pasos, uno por capítulo. Las comprobaciones que no necesitan modelo las hemos ejecutado. Las que sí lo necesitan te las cuento como lo que se espera, porque la demo no se ha ejecutado contra Claude.

Primero, los datos, porque en la serie no siempre han sido los mismos. La clienta es Lucía Romero, la del vídeo cuatro. Sus pedidos son los de la tienda del vídeo ocho, que allí eran de Ana. La lámpara de pie del vídeo cuatro pasa a ser un pedido aparte de Lucía, el mil cuarenta y cuatro. Y el mil cincuenta sigue siendo de otra cuenta.

El proyecto tiene un núcleo que no depende de ningún SDK: la tienda, las descripciones, los errores, los servicios falsos con sus reintentos, las reglas y el prompt de sistema. Encima, dos formas de ejecutarlo. Una con el Agent SDK, que lleva el bucle por ti. Otra con el bucle escrito a mano. Cada fichero dice en su cabecera de qué vídeo sale y qué ha cambiado.

Paso uno: las herramientas, como servidor eme ce pe. El ejercicio pide tres o cuatro, y tenemos las cuatro consultas que dejó el vídeo siete: buscar pedido, comprobar devolución, calcular reembolso y estado devolución. Viven en un servidor eme ce pe dentro del mismo programa, llamado tienda, como lo montó el vídeo ocho, con las descripciones copiadas tal cual.

Al servidor le añadimos tres acciones, porque los pasos siguientes las necesitan. Abrir devolución, del vídeo ocho, que es la que choca con el plazo. Y reembolsar y traspasar a persona, del vídeo cuatro. En total, siete herramientas. Reembolsar usaba allí la forma corta del esquema; aquí lleva el esquema completo, como las demás, porque el bucle a mano se lo manda tal cual a la API.

La pareja difícil es la del vídeo siete. Comprobar devolución responde a la pregunta: ¿puedo devolver esto? Estado devolución, a otra: ¿cómo va mi devolución? Las dos hablan de devoluciones y reciben el mismo número de pedido, así que lo único que las separa es la descripción: qué hace cada una, cuándo usarla y, sobre todo, cuándo no.

Recuerda de dónde venimos. Antes de ese vídeo había dos herramientas, analizar pedido y analizar devolución, con una frase cada una, y el modelo tenía que adivinar cuál tocaba. No lo repetimos aquí: si no lo tienes fresco, vuelve al vídeo siete.

Las dos acciones nuevas siguen la misma pauta. La descripción de reembolsar dice que mueve dinero de verdad, que antes hay que consultar el pedido y que, si te bloquean un reembolso grande, traspases el caso. La de traspasar a persona dice cuándo usarla, que no mueve dinero y que le des al cliente la referencia.

Ahora, la mitad de comprobar. El ejercicio pide peticiones ambiguas, y usamos dos del vídeo siete. Una: ya no quiero un artículo del pedido mil cuarenta y dos, ¿qué hago? No dice la palabra devolver, pero pregunta si se puede. Otra: mandé de vuelta el paquete del pedido mil cuarenta y uno hace una semana, ¿sabéis algo? Esa es de una devolución ya abierta.

Lo que miramos al ejecutarlas es la primera herramienta de la tienda que pide el agente. Se espera comprobar devolución en la primera y estado devolución en la segunda. Es una petición de cada lado, no una medición: para contar aciertos está la comparación del vídeo siete.

**2 · El bucle que sabe cuándo parar**

Paso dos: el bucle. El ejercicio pide uno que mire el motivo de parada para decidir si ejecuta herramientas o da la respuesta final. Es el bucle del vídeo uno, con el SDK de la API. Le cambiamos dos cosas: las herramientas son las siete del servidor, y antes de ejecutar pasa por las reglas, que veremos en el paso cuatro.

Cada vuelta llama a la API con el prompt de sistema, las herramientas y la conversación entera, y mira el stop reason. Si vale tool use, ejecuta cada herramienta pedida, devuelve un tool result por cada una, con su marca de error si falló, y vuelve a llamar. Si vale end turn, sale con el texto de la respuesta.

Para mandar las herramientas a la API no hace falta el servidor eme ce pe. Cogemos de cada una su nombre, su descripción y su esquema, y para ejecutarla llamamos a su mismo manejador. Así, el bucle a mano y el agente del SDK usan exactamente las mismas siete herramientas, con los mismos errores.

¿Y los demás motivos de parada? A noviembre de dos mil veintiséis, la documentación lista siete, como vimos en el vídeo uno. Pause turn se reenvía y sigue, aunque aquí no debería darse, porque no usamos herramientas que ejecute el servidor. Para el resto, la respuesta cortada, la negativa y la secuencia de parada, el bucle no sigue a ciegas: devuelve qué ha pasado.

Y hay una red de seguridad de veinticinco vueltas, con holgura: el mensaje de los tres asuntos puede necesitar una docena. No es la forma de parar: el bucle para cuando el modelo dice end turn. Las veinticinco están solo por si algo va mal, para que un fallo no deje al agente girando sin fin.

La otra forma es el Agent SDK, que trae este mismo bucle hecho. Le pasas el servidor tienda, quitas las herramientas integradas con una lista vacía, preapruebas las siete con un comodín, y le das el prompt de sistema y los hooks. Él pide, ejecuta y repite hasta que el modelo termina.

El prompt de sistema es el mismo en las dos formas, y está montado por bloques, cada uno con el vídeo del que sale: la política de devoluciones y los criterios para escalar, del veintidós; la forma de trabajar, del cuatro; y la convención de errores, del ocho. Lo iremos viendo en cada paso.

Comprobarlo es mirar la ejecución. El bucle a mano imprime cada vuelta con su stop reason. Con el mensaje de los tres asuntos, se espera una serie de vueltas con tool use, las que hagan falta, y una última con end turn, antes de llegar a las veinticinco. Nadie le dice cuántas: para solo.

En el agente del SDK no ves cada vuelta, pero el mensaje de resultado del final trae dos datos que sirven para lo mismo: el número de vueltas y el stop reason con el que terminó. Los dos están en el paquete de Python que usamos, y el programa los imprime al final de cada mensaje.

**3 · Cuatro errores, cuatro reacciones**

Paso tres: errores estructurados. Las herramientas ya los devuelven, porque vienen del vídeo ocho. Primero, la marca de error, que le dice al agente que la llamada falló. En eme ce pe es is error, todo junto. En el manejador de Python, is error con guion bajo. Y en Python el decorador tool solo reenvía dos cosas: el contenido y esa marca.

Por eso lo demás va dentro del texto, como un JSON pequeño con cuatro campos que son una convención nuestra: tipo, reintentable, detalle y para cliente. Y por eso el prompt de sistema le explica al agente qué significa cada campo y qué hacer con cada tipo. Ese bloque es el del vídeo ocho, copiado.

La trampa del ocho, en una frase: en Python, si escribes la marca a la manera de eme ce pe, todo junto, el paquete no la reconoce y el error viaja como un éxito. Lo evita que todos los errores salgan de una sola función, la de errores.

Cuatro tipos de fallo, cuatro casos de la tienda, y cada uno pide una reacción distinta. Los hemos ejecutado en local, sin modelo, llamando a las herramientas a través de un cliente eme ce pe dentro del mismo programa. Así, lo que ves en pantalla es lo que viaja por eme ce pe.

Transitorio: el servicio de envíos no responde. La herramienta ya reintenta por dentro: tres intentos, con esperas de medio segundo y de un segundo. Si al final responde, el agente ni se entera. Si sigue caído, devuelve un error transitorio, reintentable, que le deja repetir la llamada una vez y, si vuelve a fallar, usar la frase para el cliente: ahora mismo no puedo consultar el envío.

Validación: el número de pedido llega con almohadilla. Es un error de validación, no reintentable, porque repetir lo mismo daría lo mismo. El detalle le dice al agente qué sobra, para que llame otra vez con el número corregido, y que pregunte si no está claro.

Negocio: Lucía quiere devolver las zapatillas del mil treinta y ocho, que se entregaron el dos de octubre. Abrir devolución comprueba el plazo y devuelve un error de negocio, no reintentable, con una frase que ya trae la explicación: el plazo terminó el uno de noviembre, son treinta días desde la entrega. El agente no tiene que hacer cuentas con fechas ni inventarse la política.

Permiso: Lucía pregunta por el pedido mil cincuenta, que es de otra cuenta. Es un error de permiso, no reintentable, con un detalle que le pide al agente no dar ningún dato ni confirmar que el pedido existe. La comprobación lo enseña: la frase para el cliente es la misma que con un pedido que no existe.

Con eso está la mitad de construir. Para comprobar al agente hay un mensaje por error. Lo que se espera: con el servicio caído, que repita la llamada como mucho una vez y luego use la frase para el cliente. Con la almohadilla, que corrija y vuelva a llamar; o que la quite antes de llamar, guiado por la descripción del parámetro, y entonces el error no llega a salir.

Con las zapatillas fuera de plazo, que no repita abrir devolución y que le explique el plazo a Lucía con la frase de la herramienta. Y con el pedido de otra cuenta, que no dé ningún dato. Es lo que se espera, no lo que hemos visto: esas comprobaciones necesitan el modelo, y la demo no se ha ejecutado contra Claude.

**4 · El límite y el traspaso**

Paso cuatro: una regla de negocio que ningún prompt pueda saltarse. La nuestra es la del vídeo cuatro: un reembolso de más de ciento cincuenta euros no lo decide el agente, lo decide una persona. El límite es nuestro, para el ejemplo. Y viene con su compañera, la puerta previa: no hay reembolso de un pedido que no se haya consultado antes.

Las dos reglas son funciones puras, sin ningún SDK, copiadas del vídeo cuatro con un cambio. Allí la puerta se abría con comprobar pedido, que pedía el email. Aquí se abre con buscar pedido, que hace el mismo papel, porque el servidor ya comprueba que el pedido es de quien escribe. Y un resultado con error no abre nada.

En el agente del SDK, las reglas se conectan con hooks, como en el vídeo cuatro. Dos hooks pre tool use sobre reembolsar, la puerta y el límite, y uno post tool use sobre buscar pedido, que abre la puerta. El matcher lleva el nombre completo de la herramienta: eme ce pe, el servidor tienda y reembolsar.

Tres detalles del vídeo cuatro que aquí importan. Deny va en minúsculas. Si un hook lanza una excepción o no devuelve nada, por defecto no bloquea, y por eso el matcher de reembolsar lleva on failure block. Y los hooks se evalúan antes que la lista de herramientas preaprobadas, así que el comodín que aprueba las siete no se salta la regla.

El bloqueo no es un no a secas: redirige. El motivo que lee el modelo, en el sitio donde esperaba el resultado, le dice: un reembolso de ciento ochenta y nueve euros pasa del límite de ciento cincuenta; no lo hagas tú, llama a traspasar a persona con el motivo pasa del límite y dile al cliente que lo revisa una persona.

Ese motivo, pasa del límite, es el único cambio en el traspaso. El esquema es el del vídeo veintidós, con su campo motivo escalado y sus tres criterios: el cliente pide una persona, la política no cubre el caso, o no se avanza. Le añadimos un cuarto valor, porque este traspaso no lo decide el modelo por un criterio: se lo impone una regla.

Y el prompt lo acompaña. El bloque de criterios del veintidós decía que se traspasara en esos tres casos, y solo en ellos. Lo cambiamos para dejar sitio al cuarto: cuando una regla te bloquee un reembolso y te pida traspasar. Lo demás sigue igual, con su porqué. Si quieres repasar por qué el enfado del cliente no es motivo para escalar, está en el veintidós.

En el bucle a mano no hay hooks. La misma regla la pone tu código: antes de ejecutar reembolsar, el bucle llama a la misma función de las reglas y, si hay motivo, no ejecuta nada y devuelve un tool result con la marca de error y ese motivo. Y después de un buscar pedido que salió bien, anota el pedido en la puerta.

Cambia dónde vive la regla, no la regla. Y fíjate en algo que enseña la comprobación local. La herramienta reembolsar, llamada sola, sin hook y sin bucle, reembolsa los ciento ochenta y nueve euros. La regla no está dentro de la herramienta: está delante. Por eso cada camino que llegue a ella tiene que pasar por el hook o por tu código.

La comprobación tiene dos partes. La primera, sin modelo: llamamos a los hooks con entradas escritas a mano. Reembolsar sin haber consultado el pedido: deny. Después de un buscar pedido que dio error: deny otra vez. Después de consultarlo bien: sin opinión. Y con el límite, cincuenta y cuatro con noventa y ciento cincuenta pasan, y ciento ochenta y nueve, deny.

Con la regla del bucle a mano pasa lo mismo: el reembolso de ciento ochenta y nueve sale bloqueado, primero por la puerta y luego por el límite, y la lista de reembolsos hechos sigue vacía. La herramienta no ha llegado a ejecutarse.

La segunda parte necesita el modelo. Lucía escribe que la lámpara de pie del pedido mil cuarenta y cuatro llegó rota y pide que le devuelvan su precio. Lo que se espera: que consulte el pedido, intente reembolsar ciento ochenta y nueve euros, el hook lo bloquee y traspase el caso. Al final, ningún reembolso hecho y una ficha en la cola.

La ficha tiene que bastarle a quien la recibe, que no ha visto la conversación. Esta es la que esperamos, escrita por nosotros: motivo, pasa del límite. Clienta, Lucía Romero. Pedido mil cuarenta y cuatro. La lámpara llegó rota. Ciento ochenta y nueve euros. Lo comprobado, cada cosa con su dato. Y la recomendación: reembolsar, porque la política cubre los artículos rotos.

**5 · Tres asuntos, una respuesta**

Paso cinco: un mensaje con varios asuntos. Lucía escribe: quiero devolver las zapatillas del pedido mil cuarenta y tres, que me quedan pequeñas; ¿cómo va la devolución del mil cuarenta y uno?; y la lámpara de pie del mil cuarenta y cuatro llegó rota, quiero que me devolváis su precio. Son tres asuntos con caminos distintos.

Separarlos no lo hace ninguna pieza del SDK. Lo hace el modelo, guiado por el prompt: si un mensaje trae varios asuntos, sepáralos y resuélvelos todos antes de contestar, y contesta una sola vez, con lo hecho y lo pendiente. Son las líneas del vídeo cuatro. Es guía, no garantía, y está bien que lo sea: partir la petición no mueve dinero.

Las zapatillas. Comprobar devolución dice que se pueden devolver, con fecha límite el diez de diciembre. Calcular reembolso da cincuenta y cuatro euros con noventa. El agente abre la devolución, consulta el pedido si no lo ha hecho antes, y reembolsa. Cincuenta y cuatro con noventa está por debajo del límite: la puerta y el límite lo dejan pasar.

La otra devolución. Aquí vuelve la pareja difícil del paso uno: la pregunta es cómo va, así que la herramienta buena es estado devolución, no comprobar devolución. Y la respuesta: el mil cuarenta y uno tiene una devolución en revisión, todavía sin fecha de reembolso.

La lámpara. Calcular reembolso da ciento ochenta y nueve euros, que pasa del límite. Cuando el agente pide reembolsar, el hook lo bloquea con su motivo, y el agente traspasa el caso con pasa del límite, como en el paso cuatro. Las consultas, además, pueden ir a la vez: llevan la marca de solo lectura del vídeo cuatro, que deja al SDK ejecutarlas en paralelo.

Y al final, una sola respuesta para Lucía que habla de los tres: te he devuelto cincuenta y cuatro con noventa por las zapatillas; tu devolución del mil cuarenta y uno está en revisión; y el reembolso de la lámpara lo revisa una persona, que te escribirá. Recuerda que este recorrido es el esperado: la demo no se ha ejecutado contra Claude.

Comprobarlo tiene una parte que hace el programa y otra que haces tú. El programa imprime los reembolsos hechos y la cola de traspasos. Lo esperado: un solo reembolso, el de cincuenta y cuatro con noventa, y un solo traspaso, el de la lámpara. La respuesta no se comprueba por programa: la lees y miras que hable de los tres asuntos, en un solo mensaje.

Si la conversación se alargara, con más mensajes de Lucía, entraría el vídeo veintiuno: un bloque con los hechos del caso, importes y fechas, que viaja en cada petición para que no se pierdan al resumir. El ejercicio no lo pide y no lo montamos, pero encaja aquí sin tocar lo demás.

Y ya tienes las dos formas de ejecutarlo. Lo que no cambia: las siete herramientas, sus descripciones, sus errores, el prompt y las reglas. Lo que cambia: quién lleva el bucle, el SDK o tu código, y dónde vive la regla, en un hook o justo antes de ejecutar. Las dos comparten núcleo, y por eso puedes pasar de una a otra sin reescribir nada.

**6 · Repaso y práctica**

Cuatro ideas para llevarte. Un agente completo es la suma de piezas pequeñas que ya conoces, y cada una tiene su sitio. Las descripciones deciden qué herramienta elige el modelo. Un error útil dice qué pasó, si repetir sirve y qué decirle al cliente. Y lo que mueve dinero se protege fuera del modelo, en un hook o en tu código, nunca solo en el prompt.

Tres preguntas para comprobar que lo tienes. Una: el agente pide reembolsar antes de haber consultado el pedido; ¿qué le llega y qué debería hacer después? Dos: en el bucle a mano llega un stop reason que no es ni tool use ni end turn; ¿por qué no basta con seguir? Tres: otro agente sin tus hooks puede llamar a la herramienta de reembolsar; ¿sigue protegido el límite?

La práctica para casa. Coge la demo y añade una regla: que un mismo pedido no se pueda reembolsar dos veces. Escríbela una sola vez en las reglas, conéctala en el hook y en el bucle, y añade a la comprobación local un caso que la incumpla. Luego escribe un mensaje con dos asuntos tuyos y mira si el agente los resuelve en una sola respuesta.

En el vídeo veintisiete, la segunda práctica: Claude Code configurado para un equipo, con la tienda de Ana y Luis. Del agente que atiende a los clientes pasamos al que trabaja con el código.

</details>

