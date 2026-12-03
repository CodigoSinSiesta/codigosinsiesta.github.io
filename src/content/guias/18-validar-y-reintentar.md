---
title: "Vídeo 18 · Validar y reintentar"
description: "Cerrar el bucle de una extracción: devolverle el error al modelo con un tope, decidir antes si el reintento puede arreglar algo y diseñar campos que delaten las discrepancias. Sigue el ticket de la tienda donde lo dejó el vídeo 17."
ruta: "claude-certified-architect"
orden: 18
duracion: "20 min"
video: "18-validar-y-reintentar.mp4"
subtitulos: "/subtitulos/claude-certified-architect/18-validar-y-reintentar.es.vtt"
---

Cerrar el bucle de una extracción: devolverle el error al modelo con un tope, decidir antes si el reintento puede arreglar algo y diseñar campos que delaten las discrepancias. Sigue el ticket de la tienda donde lo dejó el vídeo 17.

<p class="guia__nota">Dura 20 min. Los títulos de cada capítulo saltan a ese punto del vídeo.</p>

> **Sobre la demo:** las llamadas a la API (`reintentar.py` y `con_pydantic.py`) no se han ejecutado contra Claude. Lo que el vídeo cuenta de ellas es lo que se espera, no una salida observada. Las extracciones y los hallazgos están escritos a mano. Lo que sí se ha ejecutado, en local y sin API, son las comprobaciones: de ahí salen todas las cifras.

## Resumen por capítulos

### 1 · Válido pero equivocado

<p><button type="button" class="ir-a" data-t="19">▶ Ir a 0:19</button></p>

- **La idea incómoda del vídeo 17:** un JSON que cumple el esquema tiene la forma correcta, y nada más. De tres extracciones del mismo ticket, las tres con todos sus campos y tipos, dos estaban mal.
- **Dos tipos de error.** De esta distinción sale todo el vídeo:

| Tipo | Ejemplos | Quién lo caza |
|---|---|---|
| De forma (sintaxis) | Una llave sin cerrar, un campo obligatorio que falta, un total escrito como texto | El esquema: `tool_use` con `strict` (los datos llegan como argumentos de una herramienta que deben cumplir su esquema) o las salidas estructuradas (la respuesta entera se ajusta a un esquema JSON) |
| De sentido | Subtotal y envío cambiados de sitio, un total con dos cifras bailadas | Una comprobación tuya que haga las cuentas |

- **La documentación no promete más.** La página de salidas estructuradas dice que con ellas no hacen falta reintentos por violaciones *del esquema*. De si los datos son los del documento no dice nada.
- **Dónde nos paramos en el 17:** la función extraía, comprobaba las cuentas y, si algo fallaba, devolvía el estado `revisar` con la lista de problemas para una persona. Hoy se cierra ese bucle.
- **Cinco cosas:** devolverle el error al modelo, con un tope; saber antes si el reintento puede arreglarlo; un esquema en el que las discrepancias salten solas; lo que ya viene hecho en los SDK; y aprender de los errores que se repiten.

### 2 · Reintentar con el error

<p><button type="button" class="ir-a" data-t="130">▶ Ir a 2:10</button></p>

- **Repetir la petición tal cual es tirar los dados.** El modelo no sabe qué hizo mal: puede repetir el error o cometer otro.
- **La alternativa es decírselo.** Tu comprobación ya sabe qué ha fallado («las líneas suman 31,40 y el subtotal dice 4,85»). Ese texto, tal cual, es la mejor pista: no «lo has hecho mal», sino qué está mal y dónde mirar.
- La documentación lo plantea así para las herramientas: cuando una falla, devuelves un `tool_result` (el bloque que lleva el resultado de una herramienta al modelo) marcado con `is_error` y un mensaje instructivo (qué ha ido mal y qué debería probar), no un simple «ha fallado». Con una extracción, la idea es la misma.
- **Un reintento lleva tres piezas, y hacen falta las tres:**
  1. El documento original entero: la corrección tiene que salir de él, no de la memoria del modelo.
  2. La extracción que falló, para que vea lo que escribió.
  3. Los errores concretos que encontró tu código.
- **Una petición nueva en cada reintento**, con un solo mensaje que lo lleva todo. La documentación describe algo parecido como el encadenado más común: borrador, revisión contra unos criterios y mejora, cada paso en una llamada aparte, para poder registrar, evaluar o desviar en cada punto. Seguir la misma conversación también se puede, pero no se ve en este vídeo.
- **El bucle:** extraes y compruebas. Si está bien, lo registras. Si falla y se puede arreglar, construyes el reintento, vuelves a extraer y **vuelves a comprobar**, porque la corrección también puede salir mal. Quien decide si hay otra vuelta es tu comprobación, no el modelo.
- **El tope.** La documentación pide limitar cuántos reintentos permite tu bucle, pero no da un número. En la demo son tres intentos en total: una decisión nuestra, no una recomendación.
- **Con el tope agotado:** el estado `revisar`, con los problemas, para una persona. La diferencia con el 17 es que ahora solo le llega lo que el reintento no supo arreglar, y con los errores ya escritos.
- **Lo que se espera (sin ejecutar contra Claude):** con el ticket T-2291 y la extracción del subtotal cambiado, escrita a mano, el reintento manda el ticket, esa extracción y el error de las líneas. Lo esperado es que la segunda extracción ponga cada número en su sitio y se acepte en el segundo intento.
- **No siempre pasará.** Reintentar con el error ayuda, pero no garantiza nada: por eso se comprueba en cada vuelta y por eso hay tope.

### 3 · Cuándo reintentar no sirve

<p><button type="button" class="ir-a" data-t="346">▶ Ir a 5:46</button></p>

- **El caso:** un ticket de muebles (T-2336, escrito por nosotros) donde el envío pone «portes según albarán» y abajo un total sin portes. El importe está en otro papel, el albarán del transportista, que el modelo no tiene.
- **Con el esquema del 17**, el envío era un número obligatorio: el modelo no puede dejarlo vacío y escribe uno (cero, o el que le parezca). Un dato inventado con el formato perfecto.
- **Reintentar ahí cambia un invento por otro.** El dato no está en el documento y, por mucho que expliques el error, el documento no va a cambiar.
- **Y algo peor:** si el modelo pone un envío de cero, subtotal más cero da justo el total sin portes. La comprobación lo acepta y registras como gratis un envío que no lo era.
- **Primer cambio al esquema: el envío pasa a ser anulable** (`["number", "null"]`), y su descripción lo dice: «null si el ticket no trae el importe». Es lo que el 17 hizo con la fecha: darle al modelo una forma honrada de decir que el dato no está. La página de alucinaciones lo respalda: su primera técnica es dar permiso explícito para decir «no lo sé».
- **El coste es pequeño:** cada campo anulable cuenta como parámetro con tipos unión, y el límite es de 16 por petición. El esquema pasa de dos a tres, y con el campo del capítulo siguiente, a cuatro.
- **La pregunta que decide: ¿el documento que le doy permite corregirlo?** En el ticket del subtotal cambiado, los dos números estaban bien impresos: era un error de colocación y de cuentas, y el documento tenía todo. En el del albarán, no.
- **El árbol de decisión** (la función `decidir` de la demo), antes de gastar el reintento:

| Pregunta | Qué se hace |
|---|---|
| ¿Error de forma o de cuentas, con el dato en el documento? | Reintentar con el error |
| ¿Falta el dato en el documento (el campo viene a `null`)? | No reintentar: pedir el documento que falta o pasar a una persona; guardar la extracción con el hueco |
| ¿Se contradice el propio documento? | Anotar el conflicto, sin reintentar (capítulo 4) |

- **Dos errores de forma que sí se reintentan:** una respuesta que no se deja leer como JSON (con salidas estructuradas no debería pasar, pero el ticket sigue teniendo sus datos) y una respuesta cortada por el límite de salida (`stop_reason`, el motivo por el que paró la respuesta, igual a `max_tokens`), que la documentación manda reintentar con un límite más alto.
- **Un reintento que no puede funcionar** cuesta una llamada, retrasa la respuesta y puede acabar en un dato inventado que encima cuadra.

### 4 · Campos que delatan las discrepancias

<p><button type="button" class="ir-a" data-t="579">▶ Ir a 9:39</button></p>

- **Que el modelo haga las cuentas mientras extrae** y deje la prueba escrita: pídeselas en el esquema.
- **Segundo cambio: `total_calculado`.** El total impreso sigue en `total`, tal cual; en `total_calculado` el modelo escribe su suma de las líneas más el envío. Quedan uno al lado del otro: si no coinciden, la discrepancia está a la vista. Si el envío es `null`, el total calculado también, porque falta un sumando.
- **Tu código los compara.** En la demo es una comprobación más detrás de las cuentas del 17. Con la extracción del total que no sumaba sale el aviso «el total calculado da 36,25 y el total dice 63,25».
- **Una discrepancia tiene dos explicaciones:**
  - El modelo leyó mal: el error está en la extracción y un reintento lo arregla.
  - El ticket está mal impreso: el error está en la fuente, y ningún reintento lo arregla. Lo único que podría hacer el modelo para que cuadre es cambiar un número bien copiado.
- **Tercer cambio: `conflicto_en_ticket`**, un booleano: verdadero si las cifras impresas se contradicen entre sí. Así el modelo copia el ticket tal cual y avisa de que no cuadra, sin elegir entre ser fiel al documento y hacer que las cuentas salgan.
- *En la demo:* el ticket T-2342, escrito por nosotros, tiene tres líneas que suman 30,40 y un subtotal impreso de 31,40. La extracción, también escrita a mano, lo copia fielmente y marca el conflicto (total calculado 35,25 frente a 36,25 impresos). `decidir` no reintenta: devuelve «conflicto en la fuente» con los dos avisos, para que una persona lo mire y, si hace falta, hable con quien emitió el ticket.
- **No creas el indicador a ciegas.** Lo rellena el modelo y puede equivocarse, o marcar un ticket que estaba bien. No decide nada solo: cambia la ruta (de reintentar a pasar a una persona), y las cuentas se siguen haciendo en tu código.
- **¿Basta con pedir en el prompt que lo compruebe todo dos veces?** Depende del modelo. La guía de prompts dice que pedir una autocomprobación contra unos criterios caza errores con fiabilidad, sobre todo en programación y matemáticas. Pero, a noviembre de 2026, la documentación de uno de los modelos actuales pide quitar esas instrucciones: ya se comprueba solo y solo añaden coste.
- **Los campos del esquema son otra cosa:** no le piden que repase, le piden un dato más que tu código puede comparar.
- **Precaución:** si quieres que justifique un conflicto, pide una explicación breve, no su razonamiento. La documentación avisa de que un campo que pide el razonamiento paso a paso puede provocar una negativa.

### 5 · Lo que hoy viene hecho

<p><button type="button" class="ir-a" data-t="786">▶ Ir a 13:06</button></p>

- Hasta aquí, todo escrito a mano para ver cada pieza. A noviembre de 2026, parte viene hecha en los SDK. No está entre los puntos de la tarea de la guía de la certificación, pero conviene saber hasta dónde llega cada ayuda: ninguna llega hasta el final.
- **SDK de Python: `messages.parse()` con Pydantic.** Recibe un modelo de Pydantic (una clase de Python que describe y valida datos) en lugar de un esquema. El SDK saca el esquema, lo manda como salida estructurada, valida la respuesta y te la devuelve como objeto en `parsed_output`. Es el método que la documentación recomienda en Python.
- **Reglas que no caben en un esquema.** En la demo, el modelo del ticket lleva un `@model_validator` que llama a las mismas comprobaciones de las cuentas y, si no salen, lanza un error con el texto. Si el envío es `null` o hay conflicto, lo deja pasar, porque eso no se arregla reintentando.
- Ese error sale al leer la respuesta como `ValidationError`; su método `errors()` da el mensaje de cada fallo, que es justo el texto del reintento. Comprobado sin API: al validar a mano la extracción del total que no sumaba sale el mensaje con sus dos avisos.
- **La regla vive en tu código.** El esquema garantiza la forma; las cuentas las comprueba tu programa al leer. `parse()` te ahorra la validación y empaqueta los errores, pero el bucle, el tope y la decisión de reintentar siguen siendo tuyos.
- **Agent SDK: `output_format`.** Le pasas un esquema y el agente entrega la respuesta final a través de una herramienta interna, `StructuredOutput`. Si no cumple el esquema, recibe un `tool_result` con `is_error` y lo vuelve a intentar: el reintento con el error, hecho por el SDK.
- Si no lo consigue, el resultado final llega con el subtipo `error_max_structured_output_retries`. Y un resultado con `subtype == "success"` no basta por sí solo: comprueba también que no venga marcado como error (`is_error`) y que `structured_output` esté presente.
- **El límite:** el Agent SDK valida el esquema (tipos, obligatorios, forma). Un ticket con subtotal y envío cambiados lo cumple y pasaría sin reintento. La documentación no lo dice con estas palabras: se deduce de que valida contra el esquema y vuelve a pedir solo cuando no lo cumple.

| | Reintenta solo | Caza errores de sentido |
|---|---|---|
| Agent SDK (`output_format`) | Sí, pero solo la forma | No |
| `parse()` + Pydantic | No | Sí, si los escribes como validador |
| Tu código | Lo decides tú | Decide si el reintento sirve o si falta el dato |

### 6 · Aprender de los descartes

<p><button type="button" class="ir-a" data-t="968">▶ Ir a 16:08</button></p>

- **Otro caso:** el revisor automático de PR del vídeo 16. Cada hallazgo lleva fichero y línea, problema, severidad y arreglo propuesto. El equipo acepta unos y descarta otros.
- **Los descartes son información, pero así no sirven:** sabes que hay bastantes, no por qué. ¿Un criterio mal escrito? ¿Una categoría entera que mete ruido? ¿Un caso dudoso que falta en los ejemplos?
- **El campo `patron`:** el modelo escribe la construcción de código que le hizo marcar el hallazgo, en pocas palabras («suma de importes en coma flotante», «bucle sobre las líneas del carrito», «dato personal en un log»). No es una explicación: es una etiqueta que se puede contar.
- **El proceso:** cuando el equipo descarta un hallazgo, se apunta; cada cierto tiempo, se cuentan los descartes por patrón.
- *En la demo (doce hallazgos escritos a mano, no salidas de un modelo ni datos de un equipo real):* se descartan cinco, y cuatro de ellos son «bucle sobre las líneas del carrito». De los cinco hallazgos con ese patrón, cuatro acaban descartados.
- **Dónde actuar:** el revisor marca cada bucle sobre el carrito como posible problema de rendimiento y casi nunca lo es. Es la categoría que el vídeo 16 proponía apagar mientras se reescribe su criterio. La suma en coma flotante, que no se descarta nunca, se deja.
- **Sin el campo**, sabes que hay muchos falsos positivos; **con él**, sabes cuáles. Y puedes probar el arreglo: cambias el criterio, pasas los mismos cambios y miras si el patrón deja de salir en los descartes. Es el bucle de este vídeo a otra escala.
- **Code Review de Claude Code** (a noviembre de 2026): descartar un hallazgo es resolver su hilo en el PR (responder no basta), y si el mismo tipo de hallazgo vuelve una y otra vez propone añadir una regla al fichero `REVIEW.md`. En esas páginas no hay un campo como `patron`: la idea es de la guía de la certificación.

### 7 · Repaso y práctica

<p><button type="button" class="ir-a" data-t="1111">▶ Ir a 18:31</button></p>

- **Cuatro ideas:**
  - El esquema quita los errores de forma; los de sentido los caza tu código.
  - Si algo falla, el reintento es una petición nueva con el documento, la extracción fallida y los errores concretos, y con un tope.
  - Antes de reintentar, pregúntate si el documento permite corregirlo. Si falta el dato o la fuente se contradice, no se reintenta.
  - Campos bien elegidos (`total_calculado`, `conflicto_en_ticket`, `patron`) hacen que los problemas salten solos.
- **Tres preguntas para comprobar que lo tienes:**
  1. Un ticket trae los portes en un albarán aparte y tu esquema tiene el envío como número obligatorio. ¿Qué escribirá el modelo, y por qué reintentar puede empeorarlo?
  2. ¿Qué tres piezas lleva un buen reintento, y por qué no basta con repetir la petición?
  3. El Agent SDK reintenta solo cuando la salida no cumple el esquema. ¿Qué errores de tu extracción se le escapan?
- **Práctica:** coge el esquema de la práctica del 17 y añádele un total calculado y un indicador de conflicto. Escribe la función que decide, con las tres preguntas. Prepara tres documentos: uno bien, uno con un dato que solo está en otro papel y uno que no cuadra. Pon un tope de intentos, mira qué ruta toma cada uno y apunta cuántas llamadas has gastado.
- **Próximo vídeo:** lotes. Cómo procesar miles de tickets a mitad de precio cuando nadie está esperando la respuesta.

## Código y comandos

El código de la demo, en Python. Las comprobaciones se ejecutan en local, sin API; las llamadas a la API están sin ejecutar contra Claude.

### El esquema del 17, con tres cambios

```python
# Cambio 1. En el 17, envio era un número obligatorio: si faltaba, había que inventarlo.
campos["envio"] = {
    "type": ["number", "null"],
    "description": "Coste de envío. 0 si es gratis. null si el ticket no trae el importe",
}

# Cambio 2. La suma que hace el modelo, junto al total que trae el ticket.
campos["total_calculado"] = {
    "type": ["number", "null"],
    "description": "Líneas más envío, como vienen en el ticket, sumados por ti. "
    "null si falta el envío",
}

# Cambio 3. El propio ticket no cuadra: el error está en la fuente, no en la extracción.
campos["conflicto_en_ticket"] = {
    "type": "boolean",
    "description": "true si las cifras impresas en el ticket se contradicen entre sí",
}

ESQUEMA["required"] += ["total_calculado", "conflicto_en_ticket"]
```

Los parámetros con tipos unión pasan de 2 a 4; el límite es de 16 por petición.

### decidir: ¿puede un reintento arreglarlo?

```python
def errores_de_cuentas(ticket: dict) -> list[str]:
    """Las cuentas del vídeo 17, más el total calculado frente al total del ticket."""
    errores = errores_de_sentido(ticket)
    if ticket["total_calculado"] is None:
        return errores + ["total_calculado viene a null y el envío no"]
    calculado, declarado = centimos(ticket["total_calculado"]), centimos(ticket["total"])
    if calculado != declarado:
        errores.append(
            f"el total calculado da {en_euros(calculado)} "
            f"y el total dice {en_euros(declarado)}"
        )
    return errores


def decidir(respuesta: str) -> dict:
    """Recibe el texto que devolvió el modelo y dice qué hacer con él."""
    try:
        ticket = json.loads(respuesta)
    except json.JSONDecodeError:
        return {"accion": "reintentar", "errores": ["la respuesta no es un JSON legible"]}
    forma = cumple_esquema(ticket, ESQUEMA)
    if forma:  # forma: el documento tiene el dato, solo hay que colocarlo bien
        return {"accion": "reintentar", "errores": forma}
    if ticket["envio"] is None:  # el dato no está en el documento: reintentar no lo trae
        return {"accion": "falta el dato", "errores": ["el ticket no trae el envío"]}
    if ticket["conflicto_en_ticket"]:  # el error está en la fuente: se anota, no se reintenta
        return {"accion": "conflicto en la fuente", "errores": errores_de_cuentas(ticket)}
    cuentas = errores_de_cuentas(ticket)
    if cuentas:  # cuentas: el documento permite arreglarlas
        return {"accion": "reintentar", "errores": cuentas}
    return {"accion": "aceptar", "errores": []}
```

`errores_de_sentido`, `cumple_esquema`, `centimos` y `en_euros` vienen de la demo del vídeo 17.

### python3 decidir.py, en local

```text
BIEN         aceptar
CAMBIADOS    reintentar
             - las líneas suman 31,40 y el subtotal dice 4,85
NO_SUMA      reintentar
             - subtotal más envío da 36,25 y el total dice 63,25
             - el total calculado da 36,25 y el total dice 63,25
SIN_PORTES   falta el dato
             - el ticket no trae el envío
CERO_PORTES  aceptar
MAL_IMPRESO  conflicto en la fuente
             - las líneas suman 30,40 y el subtotal dice 31,40
             - el total calculado da 35,25 y el total dice 36,25
ilegible     reintentar
```

- Todas las extracciones están escritas a mano.
- `CERO_PORTES` es el ticket del albarán con el envío inventado a 0: las cuentas salen y se acepta. Es el riesgo del capítulo 3.

### El mensaje de reintento

La petición nueva que se manda cuando el error se puede corregir: el ticket, la extracción fallida y los errores, cada uno en su etiqueta.

```python
def mensaje_de_reintento(documento: str, fallida: str, errores: list[str]) -> str:
    """Tres piezas: el documento original, la extracción fallida y los errores concretos."""
    lista = "\n".join(f"- {error}" for error in errores)
    return (
        "Tu extracción anterior de este ticket tiene errores. Vuelve a extraerlo.\n\n"
        f"<ticket>\n{documento}</ticket>\n\n"
        f"<extraccion_anterior>\n{fallida}\n</extraccion_anterior>\n\n"
        f"<errores>\n{lista}\n</errores>\n\n"
        "Corrige lo que señalan los errores mirando el ticket. No inventes datos. "
        "Si es el propio ticket el que no cuadra, márcalo en conflicto_en_ticket."
    )
```

### El bucle con tope

```python
TOPE = 3  # intentos en total. La cifra es nuestra: la documentación pide limitarlos


def atender(documento: str, primera: str | None = None) -> dict:
    try:
        respuesta = primera or extraer(PETICION + documento)
    except RuntimeError as corte:
        return {"estado": "revisar", "intentos": 1, "problemas": [str(corte)]}
    for intento in range(1, TOPE + 1):
        decision = decidir(respuesta)
        if decision["accion"] == "aceptar":
            return {"estado": "registrado", "intentos": intento, **json.loads(respuesta)}
        if decision["accion"] != "reintentar":  # reintentar no lo arreglaría
            return {"estado": decision["accion"], "problemas": decision["errores"]}
        if intento < TOPE:
            reintento = mensaje_de_reintento(documento, respuesta, decision["errores"])
            try:
                respuesta = extraer(reintento)
            except RuntimeError as corte:
                return {"estado": "revisar", "intentos": intento + 1, "problemas": [str(corte)]}
    return {"estado": "revisar", "intentos": TOPE, "problemas": decision["errores"]}
```

- `extraer` hace una petición nueva con un solo mensaje y lanza `RuntimeError` si la respuesta paró por `refusal` o `max_tokens`.
- Agotado el tope: `revisar`, con los problemas escritos, para una persona.

### Pydantic: la regla de las cuentas como validador

```python
class Ticket(BaseModel):
    ...
    @model_validator(mode="after")
    def las_cuentas_salen(self):
        if self.envio is None or self.conflicto_en_ticket:
            return self  # no es un error que se arregle reintentando: lo decide decidir.py
        errores = errores_de_cuentas(self.model_dump())
        if errores:
            raise ValueError("; ".join(errores))
        return self
```

Con `messages.parse(..., output_format=Ticket)`, si el validador falla sale un `ValidationError`, y los mensajes de `errors()` son el texto del reintento. El bucle y el tope siguen siendo tuyos.

### El campo patrón y el recuento de descartes

```python
# El campo nuevo del hallazgo del revisor de PR (vídeo 16). Los demás campos no cambian.
PATRON = {
    "type": "string",
    "description": "La construcción de código que te hizo marcar el hallazgo, en pocas "
    "palabras. Por ejemplo: suma de importes en coma flotante",
}
```

`python3 descartes.py`, con doce hallazgos escritos a mano:

```text
bucle sobre las líneas del carrito   4 de 5 descartados  ████
redondeo del envío                   1 de 2 descartados  █
suma de importes en coma flotante    0 de 3 descartados
dato personal en un log              0 de 2 descartados

5 descartes de 12 hallazgos
4 son de «bucle sobre las líneas del carrito»
```

## Fuentes

- [Handle tool calls](https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls): «Handling errors with is_error», mensajes de error instructivos y limitar los reintentos.
- [Structured outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs): para qué sirven, `messages.parse()` en Python, respuestas no válidas y límites de complejidad del esquema.
- [Agent SDK · Structured outputs](https://code.claude.com/docs/en/agent-sdk/structured-outputs): `output_format`, la herramienta `StructuredOutput` y el manejo de errores.
- [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices): pedir una autocomprobación y encadenar prompts.
- [Reduce hallucinations](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations): dejar que Claude diga «no lo sé».
- Las páginas de prompts de cada modelo actual, en la misma documentación: comprobarse a sí mismo y sobreverificación.
- [Code Review en Claude Code](https://code.claude.com/docs/en/code-review-pull-requests): responder a los hallazgos y descartarlos.
- Vídeos relacionados de la serie: 16 (criterios explícitos y el revisor de PR), 17 (salida estructurada con `tool_use`) y 19 (lotes).

## Transcripción

<details>
<summary>Ver la transcripción de la locución</summary>

Texto de la locución tal como se dice en el vídeo (los nombres de fichero y de campo se leen en voz alta: «punto md» es <code>.md</code>).

**1 · Válido pero equivocado**

En el vídeo anterior nos quedamos con una idea incómoda. Un JSON que cumple el esquema tiene la forma correcta, y nada más. Teníamos tres extracciones del mismo ticket de la tienda, las tres con todos sus campos y todos sus tipos, y dos de ellas estaban mal.

Vamos a ponerles nombre a los dos tipos de error, porque de esa distinción sale todo el vídeo. Los errores de sintaxis son los de forma: una llave sin cerrar, un campo obligatorio que falta, un total escrito como texto. Esos los quita el esquema, con tool use y strict o con las salidas estructuradas.

Los errores de sentido son otra cosa. El JSON es perfecto, pero dice algo que no es verdad. En el diecisiete vimos dos: el subtotal y el envío cambiados de sitio, y un total con dos cifras bailadas. Para el esquema son números en campos de tipo número. Solo los caza una comprobación tuya que haga las cuentas.

Y la documentación no promete otra cosa. A noviembre de dos mil veintiséis, la página de salidas estructuradas dice que con ellas no hacen falta reintentos por violaciones del esquema. Fíjate en el matiz: del esquema. De si los datos son los del documento no dice nada.

¿Y dónde nos paramos? En una función que extraía el ticket, pasaba la comprobación de las cuentas y, si algo fallaba, devolvía un estado: revisar, con la lista de problemas. Ahí se acababa todo, y una persona tenía que mirarlo. Hoy vamos a cerrar ese bucle.

Vamos a ver cinco cosas. Cómo devolverle el error al modelo, en una petición nueva con todo lo que necesita para corregirse, y con un tope. Cómo saber, antes de reintentar, si el reintento puede arreglar algo. Cómo diseñar el esquema para que las discrepancias salten solas. Qué parte viene ya hecha en los SDK. Y cómo aprender de los errores que se repiten.

**2 · Reintentar con el error**

Lo primero que se le ocurre a cualquiera cuando una extracción sale mal es pedirla otra vez. La misma petición, el mismo ticket, a ver si hay suerte. A veces sale bien. Pero es tirar los dados: el modelo no sabe qué hizo mal, y puede repetir el error o cometer otro distinto.

La alternativa es decírselo. Tu comprobación ya sabe exactamente qué ha fallado: las líneas suman treinta y un euros con cuarenta y el subtotal dice cuatro con ochenta y cinco. Ese texto, tal cual, es la mejor pista que tienes. No le dices que lo ha hecho mal. Le dices qué está mal y dónde mirar.

La documentación lo plantea así para las herramientas. Cuando una herramienta tuya falla, devuelves un tool result marcado con is error, y te pide que el mensaje sea instructivo: qué ha ido mal y qué debería probar el modelo, en vez de un simple ha fallado. Así tiene el contexto para corregirse sin adivinar. Con una extracción, la idea es la misma.

El reintento lleva tres piezas, y hacen falta las tres. Primera, el documento original, el ticket entero, porque la corrección tiene que salir de él y no de la memoria del modelo. Segunda, la extracción que falló, para que vea lo que escribió. Y tercera, los errores concretos que ha encontrado tu código.

En la demo es una función corta, mensaje de reintento. Pone el ticket, la extracción anterior y la lista de errores, cada cosa dentro de su etiqueta, y termina con una instrucción: corrige lo que señalan los errores mirando el ticket, y no inventes datos. Con la extracción del subtotal cambiado, el error que viaja es el de las líneas.

Un detalle de diseño. Aquí cada reintento es una petición nueva, con un solo mensaje que lo lleva todo. La documentación describe algo parecido como el encadenado más común: un borrador, una revisión contra unos criterios y una mejora, cada paso en una llamada aparte, para poder registrar, evaluar o desviar en cada punto. Seguir la misma conversación también se puede, pero tiene sus detalles y hoy no lo vemos.

Ahora, el bucle completo. Extraes y compruebas. Si está bien, lo registras. Si falla y se puede arreglar, construyes el reintento y vuelves a extraer. Y vuelves a comprobar, porque la corrección también puede salir mal. Fíjate en quién decide si se da otra vuelta: tu comprobación, no el modelo.

Ese bucle necesita un tope. La documentación lo pide expresamente: cuando devuelves un error, el modelo puede volver a intentarlo, así que limita cuántos reintentos permite tu bucle. Lo que no da es un número. En la demo son tres intentos en total, y es una decisión nuestra, no una recomendación de nadie.

¿Y qué pasa cuando se agota? Lo mismo que hacía el diecisiete al primer fallo: el estado revisar, con los problemas, para una persona. La diferencia es que ahora solo le llega lo que el reintento no ha sabido arreglar. Y le llega con los errores ya escritos, que es la mitad del trabajo de quien lo revisa.

Lo que sigue es lo que se espera, no lo que hemos visto, porque la demo no se ha ejecutado contra Claude. La primera extracción del ticket es la del subtotal cambiado, escrita a mano. El reintento manda el ticket, esa extracción y el error de las líneas. Lo esperado es que la segunda extracción ponga cada número en su sitio y la comprobación la acepte en el segundo intento.

Y no siempre pasará. Reintentar con el error ayuda, pero no garantiza nada: el modelo puede equivocarse otra vez, o en otro sitio. Por eso se comprueba en cada vuelta, y por eso hay tope. Además, hay casos en los que reintentar no puede funcionar nunca. Son los del capítulo siguiente.

**3 · Cuándo reintentar no sirve**

Llega un ticket nuevo a la tienda. Es de unos muebles: una estantería y dos cajas de almacenaje. Tiene sus líneas, su subtotal y su forma de pago. Pero donde va el envío pone portes según albarán, y abajo, un total sin portes. El importe del envío está en otro papel, el albarán del transportista, y ese papel no se lo hemos dado al modelo.

Piensa qué pasa con el esquema del diecisiete. Allí el envío era un número obligatorio. El modelo no puede dejarlo vacío, así que escribe un número. Cero, o el que le parezca razonable. Tienes un dato inventado, y con el formato perfecto.

Ahora imagina que tu comprobación lo caza y reintentas. ¿Qué te puede dar el modelo en el segundo intento? Otro número inventado. Y en el tercero, otro. El dato no está en el documento, y por mucho que le expliques el error, el documento no va a cambiar. Reintentar ahí no corrige nada: cambia un invento por otro.

Y hay algo peor. Con este ticket, si el modelo pone un envío de cero, las cuentas salen: el subtotal más cero da justo el total sin portes. La comprobación lo acepta, y has registrado como gratis un envío que no lo era. Un reintento que solo pide que las cuentas cuadren puede acabar exactamente ahí.

Por eso el esquema del diecisiete no nos vale tal cual, y este es el primer cambio respecto a aquel vídeo. El envío pasa a ser anulable: su tipo admite un número o null, y su descripción lo dice con todas las letras, null si el ticket no trae el importe. Es lo que hicimos allí con la fecha: darle al modelo una forma honrada de decir que el dato no está.

El cambio tiene un coste pequeño. Un campo anulable cuenta como parámetro con tipos unión, y la documentación pone un límite de dieciséis por petición. Con el envío, nuestro esquema pasa de dos a tres, y con otro campo que veremos enseguida, a cuatro. Muy lejos del tope. Y la página de alucinaciones lo respalda: su primera técnica es dar permiso explícito al modelo para decir que no lo sabe.

Con el null, la decisión ya no es reintentar. La función que decide, en la demo, mira el envío antes que las cuentas. Si viene a null, el resultado es falta el dato, y no se reintenta. Se pide el albarán al transportista, o se pasa a una persona que lo tenga. Y la extracción se guarda con el hueco, que es la verdad.

Compáralo con el ticket del subtotal cambiado. Allí los dos números estaban en el ticket, bien impresos. El modelo los había puesto en el campo que no era, y el documento tenía todo lo necesario para arreglarlo. Era un error de colocación y de cuentas. Aquí el documento no tiene el dato. Esa es la pregunta que decide: ¿el documento que le doy permite corregirlo?

Con eso sale un árbol de decisión en tres preguntas, y es lo que hace la función decidir de la demo. Primera: ¿es un error de forma o de cuentas, con el dato en el documento? Se reintenta con el error. Segunda: ¿falta el dato en el documento? No se reintenta: se pide el documento que falta o se pasa a una persona. Tercera: ¿se contradice el propio documento? Se anota el conflicto. Esa la vemos en el capítulo siguiente.

Entre los errores de forma hay uno que conviene tener presente: una respuesta que no se deja leer como JSON. Con las salidas estructuradas no debería pasar, pero si pasa, el ticket sigue teniendo todos sus datos, así que se reintenta. La documentación añade otro caso claro: si la respuesta se cortó por el límite de salida, con stop reason max tokens, se reintenta con un límite más alto.

Fíjate en que la decisión se toma antes de gastar el reintento, mirando qué tipo de error es. No se trata de reintentar y ver qué pasa. Un reintento que no puede funcionar cuesta una llamada, retrasa la respuesta y, como acabamos de ver, puede terminar en un dato inventado que encima cuadra.

**4 · Campos que delatan las discrepancias**

Hasta ahora, todas las cuentas las hacía tu código, después de extraer. Hay una forma de que el propio modelo las haga mientras extrae y te deje la prueba escrita: pedírselas en el esquema. Es el segundo cambio respecto al diecisiete, un campo nuevo que llamamos total calculado.

El ticket trae un total impreso, y ese sigue yendo en el campo total, tal cual. En total calculado, el modelo escribe la suma que hace él: los importes de las líneas más el envío. Los dos quedan uno al lado del otro. Si coinciden, bien. Si no, hay una discrepancia, y está a la vista sin que nadie tenga que buscarla.

Tu código los compara. En la demo es una comprobación más, detrás de las cuentas del diecisiete: el total calculado contra el total. Con la extracción del total que no sumaba, sale el aviso: el total calculado da treinta y seis con veinticinco y el total dice sesenta y tres con veinticinco. Y si el envío viene a null, el total calculado también, porque falta un sumando.

Pero una discrepancia tiene dos explicaciones. Puede que el modelo haya leído mal, y entonces el error está en la extracción y un reintento lo arregla. O puede que el ticket esté mal impreso, que sus propias cifras no cuadren. Entonces el error está en la fuente, y ningún reintento lo arregla: lo único que puede hacer el modelo para que cuadre es cambiar un número que estaba bien copiado.

Para eso es el tercer cambio: un booleano que llamamos conflicto en ticket. Verdadero si las cifras impresas en el ticket se contradicen entre sí. Con él, el modelo puede copiar el ticket tal como viene y, a la vez, avisar de que no cuadra. No tiene que elegir entre ser fiel al documento y hacer que las cuentas salgan.

En la demo hay un ticket así, escrito por nosotros. Tres líneas que suman treinta con cuarenta, y un subtotal impreso de treinta y uno con cuarenta. La extracción, también escrita a mano, lo copia fielmente: el total calculado da treinta y cinco con veinticinco, frente a los treinta y seis con veinticinco impresos, y el conflicto va marcado.

La función que decide lo ve y no reintenta. El resultado es conflicto en la fuente, con los dos avisos de las cuentas, para que una persona lo mire y, si hace falta, hable con quien emitió el ticket. Se anota y se guarda tal cual. Corregir la fuente no es trabajo de la extracción.

Un aviso sobre este indicador: no lo creas a ciegas. Lo rellena el modelo, y puede equivocarse, o marcar conflicto en un ticket que estaba bien. Por eso no decide nada por sí solo. Lo que hace es cambiar la ruta, de reintentar a pasar a una persona. Y las cuentas se siguen haciendo en tu código, con la extracción delante.

¿Y no bastaría con decirle en el prompt que lo compruebe todo dos veces? Depende del modelo. La guía de prompts dice que pedirle una autocomprobación contra unos criterios caza errores de forma fiable, sobre todo en programación y en matemáticas. Pero, a noviembre de dos mil veintiséis, la documentación de uno de los modelos actuales pide lo contrario: quitar esas instrucciones, porque ya se comprueba solo y solo añaden coste.

Los campos del esquema son otra cosa. No le piden que repase: le piden un dato más, la suma, que tu código puede comparar. Y una precaución con ellos. Si quieres que el modelo justifique un conflicto, pide una explicación breve, no su razonamiento. La documentación avisa de que un campo que pide el razonamiento paso a paso puede provocar una negativa.

**5 · Lo que hoy viene hecho**

Todo esto lo hemos escrito a mano para que se vea cada pieza. Pero, a noviembre de dos mil veintiséis, parte del trabajo viene hecha en los SDK. No está entre los puntos de la tarea de la guía, y conviene saber hasta dónde llega cada ayuda, porque ninguna llega hasta el final.

La primera está en el SDK de Python. Su método parse recibe un modelo de Pydantic en lugar de un esquema. El SDK saca de él el esquema, lo manda como salida estructurada, valida la respuesta y te la devuelve convertida en un objeto, en el campo parsed output. Es el método que la documentación recomienda en Python.

Lo interesante es que en un modelo de Pydantic puedes escribir reglas que no caben en un esquema. En la demo, el modelo del ticket lleva un validador, un model validator, que llama a las mismas comprobaciones de las cuentas. Si no salen, lanza un error con el texto de lo que falla. Si el envío viene a null o hay conflicto, lo deja pasar, porque eso no se arregla reintentando.

Ese error sale al leer la respuesta, como una excepción de Pydantic, validation error. Su método errors te da una lista con el mensaje de cada fallo, y esos mensajes son justo el texto del reintento. Lo hemos comprobado sin llamar a la API: al validar a mano la extracción del total que no sumaba, sale el mensaje del validador con sus dos avisos.

Fíjate en dónde vive esa regla: en tu código. El esquema garantiza la forma, y la regla de las cuentas la comprueba tu programa cuando lee la respuesta. El método parse te ahorra escribir la validación y te entrega los errores bien empaquetados. Pero el bucle, el tope y la decisión de si reintentar siguen siendo tuyos.

La segunda ayuda está en el Agent SDK. Si le pasas un esquema en la opción output format, el agente entrega su respuesta final a través de una herramienta interna que se llama structured output. Si lo que entrega no cumple el esquema, recibe un tool result marcado con is error y vuelve a intentarlo. Es el reintento con el error, hecho por el SDK.

Si no lo consigue, el resultado final llega con un subtipo de error que dice que se han agotado los reintentos de la salida estructurada. Y ojo, que la documentación avisa: un resultado con éxito no basta por sí solo. Hay que mirar también que no venga marcado como error y que la salida estructurada esté presente.

Ahora, el límite. Lo que valida el Agent SDK es el esquema: tipos, campos obligatorios, la forma. Un ticket con el subtotal y el envío cambiados cumple el esquema, así que pasaría sin reintento. Esto no lo dice la documentación con estas palabras. Se deduce de lo que sí dice: que valida la salida contra el esquema y vuelve a pedirla cuando no lo cumple.

Resumiendo las dos ayudas. El Agent SDK reintenta él solo, pero solo la forma. El método parse con Pydantic no reintenta, pero te avisa también de tus reglas de sentido, si las escribes como validador. Y en los dos casos, decidir si un error se arregla reintentando, o si falta el dato, sigue siendo cosa tuya.

**6 · Aprender de los descartes**

Cambiamos de caso, porque la última idea se ve mejor con otra salida. Volvemos al revisor automático de los PR de la tienda, el del vídeo dieciséis. Cada hallazgo que produce lleva su fichero y su línea, el problema, la severidad y el arreglo propuesto. Y el equipo, al leerlos, acepta unos y descarta otros.

Los descartes son información valiosa, pero así no sirven de mucho. Sabes que se descartan bastantes, pero no por qué. ¿Es un criterio mal escrito? ¿Una categoría entera que mete ruido? ¿Un caso dudoso que falta en los ejemplos? Con el hallazgo tal cual, no hay forma de agruparlos.

La solución es añadir al hallazgo un campo, que llamamos patrón. En él, el modelo escribe la construcción de código que le hizo marcarlo, en pocas palabras. Suma de importes en coma flotante. Bucle sobre las líneas del carrito. Dato personal en un log. No es una explicación larga: es una etiqueta que se puede contar.

Cuando el equipo descarta un hallazgo, se apunta. Y cada cierto tiempo se cuentan los descartes por patrón. En la demo hay doce hallazgos escritos a mano, que no son salidas de un modelo ni datos de un equipo real. Se descartan cinco, y cuatro de los cinco tienen el mismo patrón: bucle sobre las líneas del carrito. De los cinco hallazgos con ese patrón, cuatro acaban descartados.

Eso te dice dónde actuar. El revisor marca cada bucle sobre el carrito como posible problema de rendimiento, y casi nunca lo es. Es la categoría que el vídeo dieciséis proponía apagar mientras se reescribe su criterio. Y la suma en coma flotante, que en la demo no se descarta nunca, se deja como está.

Sin el campo patrón, solo sabrías que el revisor da muchos falsos positivos. Con él, sabes cuáles, y puedes probar el arreglo: cambias el criterio, vuelves a pasar los mismos cambios y miras si ese patrón deja de aparecer en los descartes. Es el bucle de este vídeo a otra escala: comprobar, ver qué falla y corregir lo que se puede corregir.

Si tu revisor es el servicio de revisión de código de Claude Code, a noviembre de dos mil veintiséis su documentación lo resuelve a su manera. Descartar un hallazgo es resolver su hilo en el PR, porque responder no basta. Y si el mismo tipo de hallazgo vuelve una y otra vez, propone añadir una regla al fichero review punto eme de. En esas páginas no hemos encontrado un campo como nuestro patrón: la idea es de la guía.

**7 · Repaso y práctica**

Cuatro ideas para llevarte. El esquema quita los errores de forma, y los de sentido los caza tu código. Cuando algo falla, el reintento es una petición nueva con el documento, la extracción fallida y los errores concretos, y con un tope. Antes de reintentar, pregúntate si el documento permite corregirlo: si falta el dato o la fuente se contradice, no se reintenta. Y unos campos bien elegidos, como total calculado, conflicto en ticket o patrón, hacen que los problemas salten solos.

Tres preguntas para comprobar que lo tienes. Una: un ticket trae los portes en un albarán aparte y tu esquema tiene el envío como número obligatorio; ¿qué va a escribir el modelo, y por qué reintentar puede empeorarlo? Dos: ¿qué tres piezas lleva un buen reintento, y por qué no basta con repetir la petición? Tres: el Agent SDK reintenta solo cuando la salida no cumple el esquema; ¿qué errores de tu extracción se le escapan?

La práctica. Coge el esquema que escribiste en la práctica del diecisiete y añádele un total calculado y un indicador de conflicto. Escribe la función que decide, con las tres preguntas. Prepara tres documentos: uno bien, uno con un dato que solo está en otro papel y uno que no cuadra. Pon un tope de intentos, mira qué ruta toma cada uno y apunta cuántas llamadas has gastado.

En el siguiente vídeo cambiamos de escala: lotes. Cómo procesar miles de tickets a mitad de precio cuando nadie está esperando la respuesta.

</details>

