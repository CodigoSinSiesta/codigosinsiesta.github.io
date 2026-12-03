---
title: "Vídeo 17 · Salida estructurada con tool_use"
description: "Cómo obtener un JSON que un programa pueda leer siempre: el esquema en una herramienta, tool_choice y lo que ha cambiado, strict y las salidas estructuradas, un esquema que no obligue a inventar y por qué válido no es correcto."
ruta: "claude-certified-architect"
orden: 17
duracion: "19 min"
video: "17-salida-estructurada-con-tool-use.mp4"
subtitulos: "/subtitulos/claude-certified-architect/17-salida-estructurada-con-tool-use.es.vtt"
---

Cómo obtener un JSON que un programa pueda leer siempre: el esquema en una herramienta, tool_choice y lo que ha cambiado, strict y las salidas estructuradas, un esquema que no obligue a inventar y por qué válido no es correcto.

<p class="guia__nota">Dura 19 min. Los títulos de cada capítulo saltan a ese punto del vídeo.</p>

> **Sobre la demo:** lo único ejecutado es `comprobar.py`, en local y sin API; su salida es real. Las respuestas del modelo que se ven son esquemas, y las de `ejemplos.py` están **escritas a mano**. Los programas que llaman a la API no se han ejecutado.

## Resumen por capítulos

### 1 · Pedir un JSON no es tener un JSON

<p><button type="button" class="ir-a" data-t="20">▶ Ir a 0:20</button></p>

- Hasta ahora, lo que devolvía Claude lo leía una persona. Hoy lo lee un programa, y un programa no perdona: si espera un JSON con el total de un ticket y recibe una frase amable con el JSON dentro, se rompe.
- **El caso:** tickets de compra en texto libre, pegados en un correo o un chat. De cada uno queremos número, fecha, líneas con sus importes, envío, total y forma de pago, para guardarlos en la base de datos.
- **Pedirlo en el prompt** («responde solo con un JSON») funciona casi siempre, y ese «casi» es el problema: un día llega envuelto en un bloque de código, otro con una frase delante, otro cortado a la mitad.
- En la demo, cuatro respuestas de ese tipo escritas a mano: limpia, con bloque de código, con frase delante y cortada. Por el lector de JSON, **solo se deja leer una de cuatro** (salida real de `comprobar.py`).
- **Y aunque se lea, nadie asegura la forma.** La documentación lo dice: sin un esquema que obligue, además de errores de sintaxis puede haber campos obligatorios que faltan y tipos que cambian de una respuesta a otra (el total como número en un ticket y como texto con «€» en el siguiente).
- **El recorrido:** el JSON como esquema de una herramienta; obligar a usarla con `tool_choice`; qué ha cambiado con los modelos recientes; diseñar el esquema para que no invente; y qué errores no evita ningún esquema.

### 2 · El esquema viaja en una herramienta

<p><button type="button" class="ir-a" data-t="127">▶ Ir a 2:07</button></p>

- **La base, del vídeo 1:** cuando el modelo pide una herramienta no escribe texto libre. Rellena un bloque **`tool_use`** con el nombre de la herramienta y un objeto con los datos de entrada, que sigue un esquema escrito por ti: el **`input_schema`**.
- **Le damos la vuelta:** una herramienta que no hace nada en el mundo, `registrar_ticket`, cuyo esquema de entrada es exactamente el JSON que queremos. Cuando el modelo la llama, los datos de entrada son la extracción. La herramienta es solo el molde.
- **El esquema, en JSON Schema:** qué campos hay, de qué tipo y cuáles son obligatorios. El número es texto; las líneas, una lista (concepto, cantidad, precio por unidad e importe); subtotal, envío y total, números; y la forma de pago, un valor de una lista cerrada (un **`enum`**).
- **Las normas de formato van en la descripción de cada campo:** fecha como AAAA-MM-DD; importes en euros, con punto decimal y sin símbolo. El esquema dice que el total es un número; la descripción, cómo queremos ese número. El modelo lee las dos cosas.
- **Leer el resultado:** la llamada lleva la lista de herramientas; en la respuesta buscas el bloque de tipo `tool_use`, que trae un identificador, el nombre y el campo `input`. Ese `input` ya es un objeto con sus campos: nada que recortar ni limpiar.
- **Lo que no hacemos:** en el vídeo 1, tras un `tool_use` ejecutábamos la herramienta y devolvíamos un `tool_result`. Aquí no hay nada que ejecutar: cogemos el `input` y la conversación termina.
- **La idea central, según la guía de la certificación:** el tool use con un esquema JSON es la vía para obtener salida estructurada sin errores de sintaxis. Ni llaves sin cerrar, ni comas de más, ni frases alrededor.
- **El matiz de la documentación** (a noviembre de 2026), dos niveles: sin nada más, el modelo **suele** seguir tu esquema, pero puede devolver un tipo que no toca (un número como texto) o saltarse un campo obligatorio. **La garantía completa llega con `strict: true`** en la herramienta: la API restringe lo que el modelo puede escribir a lo que cabe en tu esquema.
- `strict` pide dos cosas: que cada objeto del esquema lleve `additionalProperties: false` (no admite campos de más) y que te ciñas a la parte de JSON Schema que admite, que no es toda.

### 3 · Tool choice: auto, any y herramienta forzada

<p><button type="button" class="ir-a" data-t="301">▶ Ir a 5:01</button></p>

- Definir la herramienta no obliga a usarla. Eso lo decide el parámetro **`tool_choice`** de la petición. Primero, tal como lo plantea la guía de la certificación:

| Valor | Qué exige | Cuándo encaja |
|---|---|---|
| `auto` (por defecto con herramientas) | Nada: herramienta o texto, decide el modelo | Un asistente de soporte. En una extracción, si el ticket le parece incompleto puede contestar con una pregunta y tu programa se queda sin datos |
| `any` | Alguna herramienta, la que él elija; texto no | Varios esquemas y no sabes qué documento llega |
| `{"type": "tool", "name": …}` | Esa herramienta, ahora | Saber qué quieres y cuándo: el primer paso de un agente |
| `none` | Ninguna herramienta | Lo contrario: que no llame a nada |

- Con `any` y con la herramienta forzada, la respuesta empieza directamente por la llamada: el modelo no escribe ninguna frase antes, aunque se lo pidas.
- **`any` para varios esquemas:** a la tienda llegan tickets y también solicitudes de devolución. Defines `registrar_ticket` y `registrar_devolucion`, cada una con su esquema, y el modelo elige el molde. Y de paso **clasifica**: el nombre de la herramienta elegida dice qué documento era, sin una llamada aparte.
- **Forzada para el orden:** un agente de devoluciones con varias herramientas (buscar el pedido, calcular el reembolso, registrar el ticket) debe extraer siempre los datos del ticket antes de nada. En la primera llamada fuerzas `registrar_ticket`; en las siguientes vuelves a `auto`.
- Todo esto vale, como se ve enseguida, solo en los modelos que admiten forzar.

### 4 · Lo que ha cambiado

<p><button type="button" class="ir-a" data-t="447">▶ Ir a 7:27</button></p>

- **La sorpresa:** a noviembre de 2026, la documentación dice que no todos los modelos admiten forzar la herramienta. Lista seis de los más recientes en los que `tool_choice` con `any` o con una herramienta concreta **devuelve un error 400**: la API rechaza la petición. `auto` y `none` siguen igual, y otros modelos sí admiten forzar. No es que `tool_choice` haya desaparecido: depende del modelo que uses.
- **Cómo se obliga entonces.** La documentación da dos caminos, según lo que buscabas al forzar:
- **Camino 1, mantener la herramienta:** que los datos cumplan el esquema te lo da `strict`, con `tool_choice` en `auto`; que llame a la herramienta se lo pides en el prompt («Registra este documento con la herramienta que corresponda»). **Cambia tu código:** `auto` no garantiza la llamada, así que compruebas que ha venido un bloque `tool_use` y, si no, lo vuelves a pedir. Antes lo aseguraba la API; ahora es una comprobación tuya de pocas líneas.
- **Varios esquemas, igual:** las dos herramientas con `strict`, `auto`, y en el prompt que registre el documento con la que corresponda. Compruebas que ha llamado a una, y el nombre sigue diciendo qué documento era.
- **Camino 2, si la herramienta solo existía para sacar un JSON** (nuestro caso): las **salidas estructuradas**. Sin herramientas: pasas el esquema en `output_config`, en el campo `format`, de tipo `json_schema`. La respuesta trae un bloque de **texto** que es un JSON válido que cumple tu esquema; lo lees con el lector de JSON de siempre. El mismo esquema del ticket, con las mismas reglas que `strict` (`additionalProperties: false` en cada objeto).
- **Extraer antes que lo demás:** ese orden ya no lo impone `tool_choice`, lo impone **tu código**. Una llamada que solo extrae, con salida estructurada; compruebas el resultado; y solo entonces arrancas lo demás. El orden no depende de lo que decida el modelo.
- **La letra pequeña, para las dos vías:** si el modelo declina responder, el **`stop_reason`** (el campo que dice por qué paró la respuesta) vale `refusal` y la salida puede no cumplir el esquema; si se corta por el límite de salida, vale `max_tokens` y el JSON puede llegar a medias. Primero miras el `stop_reason`, como en el vídeo 1, y después lees.
- **Con qué te quedas:** con el modelo mental de la guía de la certificación (el esquema viaja en una herramienta y `tool_choice` decide si el modelo puede escaparse con texto). Y para construir hoy: `strict` en la herramienta, o salida estructurada si solo quieres el JSON, con `tool_choice` en `auto` en los modelos más recientes. Es la misma idea con la garantía cambiada de sitio.

### 5 · Diseñar el esquema para que no invente

<p><button type="button" class="ir-a" data-t="639">▶ Ir a 10:39</button></p>

- **Un esquema obliga, y un modelo obligado a rellenar un campo lo rellena, aunque el dato no esté.** El segundo ticket no trae fecha. Si la fecha es un texto obligatorio, la misma garantía que buscábamos le obliga a escribir algo: una fecha cualquiera que cuadre, inventada y con el formato perfecto.
- **Dale una forma honrada de decir que no está:**
  - **Opcional:** fuera de la lista `required`; el modelo puede no escribirlo.
  - **Anulable:** sigue siendo obligatorio, pero su tipo admite texto o `null`; lo escribe siempre y, si el dato no viene, escribe `null`.
- **En el esquema, uno de cada:** la fecha es anulable (queremos verla siempre, aunque sea un `null`, para saber que la buscó y no estaba); el cupón es opcional (casi ningún ticket lo lleva y da igual que no aparezca). Y la descripción de la fecha lo dice: «null si el ticket no la trae».
- **¿Por qué no todo opcional?** Por sentido: el total de un ticket no es opcional; si no viene, eso no es un ticket y prefieres enterarte. Y por técnica: con `strict` y con las salidas estructuradas, la API compila tu esquema en una gramática, y los opcionales y los anulables son de lo que más la complica.
- **Límites con número** (a noviembre de 2026), por petición y sumando todos los esquemas: 20 herramientas con `strict`, 24 parámetros opcionales y 16 parámetros con tipos unión (que es como cuenta un campo anulable). Regla práctica: obligatorio lo que siempre está; opcional o anulable solo lo que de verdad puede faltar.
- **Las listas cerradas:** la forma de pago es un `enum` con tarjeta, efectivo y bizum. El tercer ticket está pagado con un vale regalo: con esa lista, el modelo tiene que elegir uno de los tres, y ninguno es verdad.
- **Solución: el valor `otro` y un campo de detalle** de texto anulable. Si la forma de pago no está en la lista, marca `otro` y escribe en el detalle lo que pone el ticket («vale regalo»). Tu programa sigue con una lista cerrada y no pierdes información; con el tiempo, los detalles te dicen qué valor merece entrar en la lista.
- **Y `no_consta`, que no es lo mismo:** `otro` significa que el ticket dice cómo se pagó y no está en la lista; `no_consta`, que el ticket no lo dice. Si solo le das una salida, el modelo las mezcla.
- **Aviso de la documentación:** no se garantizan las mayúsculas de los valores de un `enum`. Compáralos sin distinguir mayúsculas y no pongas dos valores que solo se diferencien en eso.
- **El principio:** cada vez que el esquema obliga a elegir, pregúntate qué elegiría el modelo con un documento al que le falta ese dato. Si la única salida es inventar, inventará, y cumpliendo el esquema.

### 6 · Válido no es correcto

<p><button type="button" class="ir-a" data-t="855">▶ Ir a 14:15</button></p>

- **La idea más importante del vídeo:** un JSON que cumple el esquema tiene la forma correcta, y nada más. El esquema dice que el total es un número, no que sea el número que pone el ticket.
- **La demo, ejecutada** (no necesita al modelo): tres extracciones del primer ticket escritas a mano, todas con sus campos y sus tipos, pasadas por dos comprobaciones: si cumplen el esquema y si salen las cuentas.

| Extracción | Subtotal | Envío | Total | ¿Cumple el esquema? | ¿Salen las cuentas? |
|---|---|---|---|---|---|
| Bien | 31,40 | 4,85 | 36,25 | Sí | Sí |
| Valores cambiados | 4,85 | 31,40 | 36,25 | Sí | No: las líneas suman 31,40 y el subtotal dice 4,85 |
| No suma | 31,40 | 4,85 | 63,25 | Sí | No: subtotal más envío da 36,25 y el total dice 63,25 |

- **Las tres cumplen el esquema y dos están mal.** El esquema quita los errores de sintaxis y de forma; los de sentido, no: importes que no suman, valores en el campo equivocado, una fecha inventada. La documentación no promete otra cosa: habla de JSON válido, de tipos y de campos obligatorios.
- **Se cazan con código tuyo, después de la extracción.** En la demo, una función corta hace tres cuentas (cantidad por precio en cada línea, suma de líneas contra subtotal, subtotal más envío contra total) y mira que el detalle de la forma de pago solo venga con `otro`. Trabaja en **céntimos, con enteros**, para que los decimales no den errores falsos.
- **Pide datos redundantes a propósito:** el esquema pide las líneas y además subtotal y total, que se podrían calcular. Precisamente por eso se comprueban unos contra otros. En la extracción con valores cambiados, subtotal más envío daba el total correcto; lo que delató el cambio fueron las líneas.
- **Si la comprobación falla:** de momento, no dar el dato por bueno y marcarlo para revisión. Devolverle el error al modelo para que lo corrija tiene su propio vídeo, el siguiente.

### 7 · Repaso y práctica

<p><button type="button" class="ir-a" data-t="1011">▶ Ir a 16:51</button></p>

- **Cuatro ideas:**
  - Para obtener datos y no texto, el esquema viaja en una herramienta y lees el `input` del bloque `tool_use`.
  - `tool_choice` decide si el modelo puede contestar con texto: `auto` lo permite, `any` exige alguna herramienta y la forzada exige una concreta.
  - A noviembre de 2026, los modelos más recientes rechazan `any` y la forzada; la garantía se consigue con `strict` o con salidas estructuradas.
  - El esquema garantiza la forma, no el sentido.
- **Tres preguntas para comprobar que lo tienes:**
  1. Te llegan tres tipos de documento, tienes tres esquemas y no sabes cuál toca. ¿Qué valor de `tool_choice` encaja, y qué harías con un modelo que lo rechaza?
  2. Un ticket no trae fecha y en tu esquema la fecha es un texto obligatorio. ¿Qué escribirá el modelo, y cómo lo cambias?
  3. Una extracción cumple el esquema y el total no coincide con la suma de las líneas. ¿Quién tenía que haberlo detectado?
- **Práctica:** coge tres tickets o facturas tuyos de verdad, a uno de los cuales le falte algún dato. Escribe el esquema con al menos un campo anulable y un `enum` con `otro` más detalle. Extrae los tres por las dos vías (herramienta con `strict` y salida estructurada), escribe la comprobación de las cuentas y mira qué ha puesto el modelo en el dato que faltaba.
- **Próximo vídeo:** validar y reintentar: qué hacer cuando la comprobación falla, cómo devolverle el error al modelo y cuándo reintentar no sirve de nada.

## Código y comandos

Los ficheros de la demo. Los que llaman a la API no se han ejecutado; donde iba el nombre del modelo ponemos `MODELO`, un marcador para el modelo que uses.

### `tickets.py` · un ticket en texto libre, como llega

```text
Tienda Sin Siesta · ticket T-2291
Fecha: 14/11/2026
2 x Taza esmaltada        9,50    19,00
1 x Cuaderno de puntos    6,40     6,40
1 x Funda de portátil     6,00     6,00
Subtotal                          31,40
Envío                              4,85
TOTAL                             36,25
Pagado con tarjeta
```

### `comprobar.py` · ¿se deja leer la respuesta «a secas»?

Las cuatro respuestas están escritas a mano; la salida es real.

```text
$ python3 comprobar.py
1 · ¿Se deja leer la respuesta «a secas»?
   limpia                 sí
   con bloque de código   NO
   con frase delante      NO
   cortada                NO
   se leen 1 de 4
```

### `esquema.py` · el esquema del ticket y la herramienta que lo lleva

La fecha es anulable, el cupón opcional, la forma de pago una lista cerrada con `otro` y `no_consta`, y cada objeto con `additionalProperties: False`. La herramienta lleva `strict: True`.

```python
FORMAS_DE_PAGO = ["tarjeta", "efectivo", "bizum", "otro", "no_consta"]

LINEA = {
    "type": "object",
    "properties": {
        "concepto": {"type": "string"},
        "cantidad": {"type": "integer"},
        "precio_unidad": {"type": "number", "description": "Euros, con punto decimal"},
        "importe": {"type": "number", "description": "cantidad por precio_unidad"},
    },
    "required": ["concepto", "cantidad", "precio_unidad", "importe"],
    "additionalProperties": False,
}

ESQUEMA_TICKET = {
    "type": "object",
    "properties": {
        "numero": {"type": "string", "description": "Número de ticket, tal como viene"},
        "fecha": {
            "type": ["string", "null"],
            "description": "Fecha de compra como AAAA-MM-DD. null si el ticket no la trae",
        },
        "lineas": {"type": "array", "items": LINEA},
        "subtotal": {"type": "number", "description": "Suma de las líneas, sin el envío"},
        "envio": {"type": "number", "description": "Coste de envío. 0 si es gratis"},
        "total": {"type": "number", "description": "Euros, con punto decimal y sin símbolo"},
        "forma_pago": {
            "type": "string",
            "enum": FORMAS_DE_PAGO,
            "description": "otro: el ticket la dice y no está en la lista. "
            "no_consta: el ticket no la dice",
        },
        "forma_pago_detalle": {
            "type": ["string", "null"],
            "description": "Solo si forma_pago es otro: lo que pone el ticket. Si no, null",
        },
        "cupon": {"type": "string", "description": "Código de descuento, solo si aparece"},
    },
    "required": [
        "numero", "fecha", "lineas", "subtotal", "envio", "total",
        "forma_pago", "forma_pago_detalle",
    ],
    "additionalProperties": False,
}

HERRAMIENTA_TICKET = {
    "name": "registrar_ticket",
    "description": (
        "Registra los datos de un ticket de compra de la tienda: número, fecha, líneas, "
        "importes y forma de pago. Úsala cuando el documento sea un ticket. "
        "No inventes datos que el ticket no traiga."
    ),
    "strict": True,
    "input_schema": ESQUEMA_TICKET,
}
```

`HERRAMIENTA_DEVOLUCION` sigue el mismo patrón para las solicitudes de devolución (pedido, artículo, motivo con `otro` y su detalle, e importe reclamado anulable).

### `esquema.py` · los valores de `tool_choice`

```python
AUTO = {"type": "auto"}  # por defecto: el modelo llama a una herramienta o contesta con texto
ANY = {"type": "any"}  # tiene que llamar a alguna herramienta, la que él elija
FORZADA = {"type": "tool", "name": "registrar_ticket"}  # tiene que llamar a esta
NINGUNA = {"type": "none"}  # no puede llamar a ninguna
```

`ANY` y `FORZADA` devuelven un error 400 en los modelos que no admiten forzar; por eso las llamadas de la demo no mandan `tool_choice` y se quedan en `auto`.

### `con_herramienta.py` · la herramienta con `strict` y sin forzar

Pide la herramienta en el prompt, mira el `stop_reason`, busca el bloque `tool_use` y, si no ha venido, vuelve a pedirlo. Con varias herramientas, el nombre dice qué documento era.

```python
INSTRUCCION = (
    "Registra este documento de la tienda con la herramienta que corresponda. "
    "No contestes con texto. Si un dato no viene en el documento, no lo inventes.\n\n"
)


def extraer(documento: str, herramientas: list[dict], intentos: int = 2) -> tuple[str, dict]:
    """Devuelve el nombre de la herramienta elegida y sus datos de entrada."""
    cliente = anthropic.Anthropic()
    for _ in range(intentos):
        respuesta = cliente.messages.create(
            model=MODELO,
            max_tokens=16000,
            tools=herramientas,  # cada una lleva "strict": True
            messages=[{"role": "user", "content": INSTRUCCION + documento}],
        )
        if respuesta.stop_reason in ("refusal", "max_tokens"):
            raise RuntimeError(f"Paró por {respuesta.stop_reason}: la salida no es de fiar")
        for bloque in respuesta.content:
            if bloque.type == "tool_use":
                return bloque.name, bloque.input  # input ya es un dict, no un texto
        # Sin tool_choice se aplica auto, y auto no garantiza la llamada: se vuelve a pedir.
    raise RuntimeError("El modelo no ha llamado a ninguna herramienta")


# Varios esquemas: no sabemos qué documento llega. El nombre dice cuál era.
las_dos = [HERRAMIENTA_TICKET, HERRAMIENTA_DEVOLUCION]
nombre, datos = extraer(SOLICITUD_DEVOLUCION, las_dos)
```

### `con_formato.py` · salida estructurada, sin herramienta

El esquema va en `output_config.format`. La respuesta es un bloque de texto con JSON que cumple el esquema.

```python
PETICION = (
    "Extrae los datos de este ticket de la tienda. "
    "Si un dato no viene en el ticket, no lo inventes.\n\n"
)


def extraer(ticket: str) -> dict:
    cliente = anthropic.Anthropic()
    respuesta = cliente.messages.create(
        model=MODELO,
        max_tokens=16000,
        messages=[{"role": "user", "content": PETICION + ticket}],
        output_config={"format": {"type": "json_schema", "schema": ESQUEMA_TICKET}},
    )
    if respuesta.stop_reason in ("refusal", "max_tokens"):
        raise RuntimeError(f"Paró por {respuesta.stop_reason}: la salida no es de fiar")
    texto = next(b.text for b in respuesta.content if b.type == "text")
    return json.loads(texto)
```

### `flujo.py` · el orden lo pone el código

Primero extraer, después comprobar lo que el esquema no ve y solo entonces seguir.

```python
def atender(documento: str) -> dict:
    ticket = extraer(documento)  # paso 1: siempre, y siempre el primero
    problemas = errores_de_sentido(ticket)  # paso 2: lo que el esquema no ve
    if problemas:
        return {"estado": "revisar", "problemas": problemas}
    return siguiente_paso(ticket)  # paso 3: solo con datos comprobados
```

### `comprobar.py` · las cuentas que el esquema no ve

Código tuyo, después de la extracción. Trabaja en céntimos, con enteros.

```python
def centimos(euros: float) -> int:
    return round(euros * 100)


def en_euros(cent: int) -> str:
    return f"{cent // 100},{cent % 100:02d}"


def errores_de_sentido(ticket: dict) -> list[str]:
    """Lo que el esquema no ve: que las cuentas salgan. Trabaja en céntimos, con enteros."""
    errores = []
    for linea in ticket["lineas"]:
        esperado = linea["cantidad"] * centimos(linea["precio_unidad"])
        if esperado != centimos(linea["importe"]):
            errores.append(f"{linea['concepto']}: cantidad por precio no da el importe")
    suma = sum(centimos(linea["importe"]) for linea in ticket["lineas"])
    if suma != centimos(ticket["subtotal"]):
        errores.append(
            f"las líneas suman {en_euros(suma)} y el subtotal dice "
            f"{en_euros(centimos(ticket['subtotal']))}"
        )
    debido = centimos(ticket["subtotal"]) + centimos(ticket["envio"])
    if debido != centimos(ticket["total"]):
        errores.append(
            f"subtotal más envío da {en_euros(debido)} y el total dice "
            f"{en_euros(centimos(ticket['total']))}"
        )
    if (ticket["forma_pago"] == "otro") != (ticket["forma_pago_detalle"] is not None):
        errores.append("forma_pago y forma_pago_detalle no casan")
    return errores
```

Salida real con las tres extracciones del primer ticket, escritas a mano (recortada):

```text
2 · ¿Cumple el esquema? ¿Salen las cuentas?
   BIEN       esquema: cumple
              cuentas: salen
   CAMBIADOS  esquema: cumple
              cuentas: NO SALEN
              - las líneas suman 31,40 y el subtotal dice 4,85
   NO_SUMA    esquema: cumple
              cuentas: NO SALEN
              - subtotal más envío da 36,25 y el total dice 63,25
```

## Fuentes

- [Definir herramientas](https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools): los cuatro valores de `tool_choice`, cómo forzar una herramienta y qué modelos no lo admiten.
- [Errores de la API](https://platform.claude.com/docs/en/api/errors): el error 400 cuando un modelo no admite forzar la herramienta.
- [Uso estricto de herramientas](https://platform.claude.com/docs/en/agents-and-tools/tool-use/strict-tool-use): `strict: true`, qué garantiza y qué pasa sin él.
- [Salidas estructuradas](https://platform.claude.com/docs/en/build-with-claude/structured-outputs): `output_config.format`, salidas no válidas y límites de complejidad del esquema.
- [Gestionar las llamadas a herramientas](https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls): los campos del bloque `tool_use`.
- [Visión general del uso de herramientas](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview): `auto` por defecto.
- Vídeos relacionados de la serie: 1 (el bucle con `tool_use`, `tool_result` y `stop_reason`), 15 (un JSON validado en CI) y 18 (validar y reintentar).

## Transcripción

<details>
<summary>Ver la transcripción de la locución</summary>

Texto de la locución tal como se dice en el vídeo (los nombres de fichero y de campo se leen en voz alta: «punto md» es <code>.md</code>).

**1 · Pedir un JSON no es tener un JSON**

Hasta ahora, lo que Claude nos devolvía lo leía una persona. Hoy lo va a leer un programa. Y un programa no perdona. Si espera un JSON con el total de un ticket y recibe una frase amable con el JSON dentro, se rompe.

El caso de hoy es la tienda. Los clientes nos mandan tickets de compra en texto libre, pegados en un correo o en un chat. De cada uno queremos sacar el número, la fecha, las líneas con sus importes, el envío, el total y la forma de pago, para guardarlo todo en la base de datos.

Lo primero que se le ocurre a cualquiera es pedirlo en el prompt: extrae los datos y responde solo con un JSON. Funciona casi siempre, y ese casi es el problema. Un día la respuesta llega envuelta en un bloque de código. Otro día trae una frase delante. Otro se corta a la mitad. Y tu programa falla al leerla.

En la demo hay cuatro respuestas de ese tipo, escritas por nosotros: una limpia, una con bloque de código, una con frase delante y una cortada. Las pasamos por el lector de JSON, y de las cuatro solo se deja leer una. Para una persona, las cuatro dicen lo mismo. Para el programa, tres son un error.

Y aunque se deje leer, nadie te asegura la forma. La documentación lo dice sin rodeos: sin un esquema que obligue, además de errores de sintaxis puedes encontrarte campos obligatorios que faltan y tipos que cambian de una respuesta a otra. El total como número en un ticket, y como texto con el símbolo del euro en el siguiente.

Hoy vamos a ver cinco cosas. Cómo convertir el JSON que quieres en el esquema de una herramienta. Cómo se obliga al modelo a usarla, con tool choice. Qué ha cambiado en eso con los modelos más recientes. Cómo se diseña el esquema para que el modelo no invente lo que falta. Y qué errores no evita ningún esquema.

**2 · El esquema viaja en una herramienta**

La idea es sencilla, y la base la conoces del primer vídeo. Cuando el modelo pide una herramienta no escribe texto libre. Rellena un bloque de tipo tool use, con el nombre de la herramienta y un objeto con los datos de entrada. Y ese objeto sigue un esquema que has escrito tú, el input schema.

Pues le damos la vuelta. Definimos una herramienta que no hace nada en el mundo. Se llama registrar ticket, y su esquema de entrada es exactamente el JSON que queremos obtener. Cuando el modelo la llama, los datos de entrada de esa llamada son nuestra extracción. La herramienta es solo el molde.

El esquema se escribe en JSON Schema. Dice qué campos hay, de qué tipo es cada uno y cuáles son obligatorios. El número del ticket es un texto. Las líneas son una lista, y cada línea tiene concepto, cantidad, precio por unidad e importe. Subtotal, envío y total son números. Y la forma de pago es un valor de una lista cerrada, un enum.

Cada campo puede llevar además una descripción, y ahí van las normas de formato. La fecha, con el año, el mes y el día, en ese orden. Los importes, en euros, con punto decimal y sin símbolo. El esquema dice que el total es un número. La descripción dice cómo queremos ese número. El modelo lee las dos cosas.

Ahora, leer el resultado. La llamada es la de siempre, con la lista de herramientas. En la respuesta recorres los bloques de contenido y buscas el de tipo tool use. Dentro hay tres cosas: un identificador, el nombre de la herramienta y el campo input. Ese input ya es un objeto con sus campos, no un texto. No hay nada que recortar ni que limpiar.

Fíjate en lo que no hacemos. En el primer vídeo, después de un tool use ejecutábamos la herramienta y devolvíamos un tool result para que el modelo siguiera. Aquí no hay nada que ejecutar. Lo que queríamos era el input, así que lo cogemos y la conversación termina ahí.

Esta es la idea central de la tarea, tal como la plantea la guía de la certificación: el tool use con un esquema JSON es la vía para obtener una salida estructurada sin errores de sintaxis. Se acabaron las llaves sin cerrar, las comas de más y las frases alrededor. Los datos te llegan ya separados en campos.

Con un matiz que conviene conocer. A noviembre de dos mil veintiséis, la documentación distingue dos niveles. Sin nada más, el modelo suele seguir tu esquema, pero puede devolver un tipo que no toca, por ejemplo un número escrito como texto, o saltarse un campo obligatorio. La garantía completa llega con un campo de la herramienta que se llama strict.

Con strict activado, la API restringe lo que el modelo puede escribir a lo que cabe en tu esquema. Los tipos son los que dijiste y los campos obligatorios están. A cambio te pide dos cosas. Que cada objeto del esquema lleve additional properties en falso, es decir, que no admita campos de más. Y que te ciñas a la parte de JSON Schema que admite, que no es toda.

**3 · Tool choice: auto, any y herramienta forzada**

Queda un cabo suelto. Hemos definido la herramienta, pero ¿quién dice que el modelo la va a usar? Por defecto, nadie. De eso se encarga un parámetro de la petición que se llama tool choice. Tiene tres valores que hay que saber distinguir. Te los cuento primero como los plantea la guía de la certificación, y después vemos qué ha cambiado.

El primero es auto, y es el valor por defecto cuando mandas herramientas. El modelo decide: puede llamar a una herramienta o puede contestar con texto. Para un asistente de soporte es justo lo que quieres. Para una extracción, no. Si el ticket le parece incompleto, puede contestarte con una pregunta, y tu programa se queda sin datos.

El segundo es any. Significa: tienes que llamar a alguna herramienta, la que tú elijas, pero texto no. Y el tercero es forzar una herramienta concreta por su nombre: tienes que llamar a esta. En los dos casos la respuesta empieza directamente por la llamada. El modelo no escribe ninguna frase antes, aunque se lo pidas.

¿Cuándo se usa cada uno? Any encaja cuando tienes varios esquemas y no sabes qué documento te va a llegar. A la tienda le escriben con tickets, pero también con solicitudes de devolución. Defines dos herramientas, registrar ticket y registrar devolución, cada una con su esquema, y pides any. El modelo mira el documento, elige el molde que corresponde y lo rellena. Sea lo que sea, sale estructurado.

Y de paso te hace la clasificación. El nombre de la herramienta que ha elegido te dice qué tipo de documento era. Tu programa mira ese nombre y manda los datos a un sitio o a otro, sin una llamada aparte para clasificar.

Forzar una herramienta concreta encaja cuando sabes qué quieres y, sobre todo, cuándo lo quieres. Piensa en un agente de devoluciones con varias herramientas: buscar el pedido, calcular el reembolso y registrar el ticket. Quieres que lo primero que haga, siempre, sea extraer los datos del ticket, antes de cualquier otro paso. En esa primera llamada fuerzas registrar ticket. En las siguientes vuelves a auto, y el agente sigue ya con los datos delante.

Resumen de los tres. Auto: herramienta o texto, decide el modelo. Any: una herramienta seguro, y él elige cuál. Herramienta forzada: esa herramienta y ahora. Existe además un cuarto valor, none, que es lo contrario: el modelo no puede llamar a ninguna. Todo esto vale, como vamos a ver enseguida, en los modelos que admiten forzar.

**4 · Lo que ha cambiado**

Lo anterior es lo que plantea la guía de la certificación. Pero si hoy lo escribes tal cual contra un modelo reciente, te llevas una sorpresa. A noviembre de dos mil veintiséis, la documentación dice que no todos los modelos admiten forzar la herramienta.

En concreto, lista seis modelos, de los más recientes, en los que tool choice con any o con una herramienta concreta devuelve un error cuatrocientos. La API rechaza la petición. Auto y none siguen funcionando igual, y otros modelos sí admiten forzar. Así que no es que tool choice haya desaparecido. Es que depende del modelo que uses.

¿Y entonces cómo se obliga? La documentación da dos caminos, según lo que buscabas al forzar. El primero mantiene la herramienta. Que los datos cumplan el esquema te lo da strict, que ya hemos visto, con tool choice en auto. Y que el modelo llame a la herramienta se lo pides en el prompt, con una frase clara: registra este documento con la herramienta.

Con una diferencia que cambia tu código. Auto no garantiza la llamada. Así que después de cada respuesta compruebas que ha venido un bloque tool use, y si no ha venido, lo vuelves a pedir. Antes eso te lo aseguraba la API. Ahora es una comprobación tuya, de muy pocas líneas.

El caso de los varios esquemas se resuelve igual. Mandas las dos herramientas, las dos con strict, dejas auto y le dices en el prompt que registre el documento con la que corresponda. Compruebas que ha llamado a una, y el nombre te sigue diciendo qué documento era.

El segundo camino es para cuando la herramienta solo existía para sacar un JSON, que es justo nuestro caso. Para eso hay hoy una función propia, las salidas estructuradas. No defines ninguna herramienta. Pasas el esquema en un parámetro de la petición, output config, dentro de un campo que se llama format, y dices que es de tipo JSON Schema.

La respuesta ya no trae un bloque tool use. Trae un bloque de texto, y ese texto es un JSON válido que cumple tu esquema. Lo lees con el lector de JSON de siempre, y esta vez sí se deja leer. Es el mismo esquema del ticket, sin tocarlo, y con las mismas reglas que strict: additional properties en falso en cada objeto.

¿Y lo de extraer antes de los pasos siguientes? Ese orden ya no lo impones con tool choice. Lo impone tu código. Primero haces una llamada que solo extrae, con salida estructurada. Compruebas el resultado. Y solo entonces arrancas lo demás, con los datos ya en la mano. El orden no depende de lo que decida el modelo, porque no se lo has dejado decidir.

Dos avisos que valen para las dos vías, porque la garantía tiene letra pequeña. Si el modelo declina responder, el stop reason vale refusal y la salida puede no cumplir el esquema. Y si la respuesta se corta por el límite de salida, el stop reason vale max tokens y el JSON puede llegar a medias. Así que primero miras el stop reason, como en el primer vídeo, y después lees.

Entonces, ¿con qué te quedas? Con el modelo mental de la guía: el esquema viaja en una herramienta, y tool choice decide si el modelo puede escaparse con texto. Y para construir hoy: strict en la herramienta, o salida estructurada si solo quieres el JSON, y tool choice en auto con los modelos más recientes. No se contradicen. Es la misma idea con la garantía cambiada de sitio.

**5 · Diseñar el esquema para que no invente**

Ya sabemos obtener un JSON que cumple el esquema. Ahora viene la parte de diseño, que es donde se nota la experiencia. Porque un esquema obliga, y un modelo obligado a rellenar un campo lo rellena. Aunque el dato no esté.

Segundo ticket de la demo. Es como el primero, pero no trae fecha. Si en el esquema la fecha es un texto obligatorio, el modelo no puede dejarla en blanco: la misma garantía que buscábamos le obliga a escribir algo. Y lo que escriba tendrá muy buena pinta: una fecha cualquiera que cuadre. Tienes un dato inventado, y además con el formato perfecto.

La solución es darle al modelo una forma honrada de decir que el dato no está. Hay dos. La primera es hacer el campo opcional: lo dejas fuera de la lista required, y el modelo puede no escribirlo. La segunda es hacerlo anulable: el campo sigue siendo obligatorio, pero su tipo admite un texto o null. El modelo lo escribe siempre, y cuando el dato no viene, escribe null.

En nuestro esquema hay uno de cada. La fecha es anulable. Queremos verla siempre, aunque sea para ver un null, porque así sabemos que el modelo la buscó y no estaba. El cupón de descuento es opcional: la mayoría de los tickets no lo llevan, y nos da igual que el campo no aparezca. Y la descripción de la fecha lo dice con todas las letras: null si el ticket no la trae.

¿Y por qué no hacerlo todo opcional, por si acaso? Por dos razones. La primera es de sentido: el total de un ticket no es opcional. Si no viene, eso no es un ticket, y prefieres enterarte. La segunda es técnica. Con strict y con las salidas estructuradas, la API compila tu esquema en una gramática, y los campos opcionales y los anulables son de lo que más la complica.

Por eso hay límites, y a noviembre de dos mil veintiséis la documentación los da con número. Por petición, veinte herramientas con strict, veinticuatro parámetros opcionales y dieciséis parámetros con tipos unión, que es como cuenta un campo anulable. Se suman entre todos los esquemas de la petición. La regla práctica: obligatorio lo que siempre está, y opcional o anulable solo lo que de verdad puede faltar.

Segundo problema de diseño: las listas cerradas. La forma de pago es un enum, con tarjeta, efectivo y bizum. Un enum es estupendo para tu programa, porque sabe exactamente qué valores puede recibir. Pero el tercer ticket de la demo está pagado con un vale regalo. Con esa lista, el modelo está obligado a elegir uno de los tres, y ninguno es verdad.

La salida es añadir a la lista el valor otro, y a su lado un campo de detalle, de texto y anulable. Cuando la forma de pago no está en la lista, el modelo marca otro y escribe en el detalle lo que pone el ticket: vale regalo. Tu programa sigue teniendo una lista cerrada, y tú no pierdes la información. Con el tiempo, mirando los detalles, sabrás qué valor merece entrar en la lista.

Y un valor más, que se confunde con el anterior: no consta. Otro significa que el ticket dice cómo se pagó y no está en mi lista. No consta significa que el ticket no lo dice. Son dos situaciones distintas, y si solo le das una salida, el modelo las mezcla.

Un detalle práctico sobre los enum, que avisa la propia documentación: no garantiza las mayúsculas de sus valores. Así que compáralos sin distinguir mayúsculas de minúsculas, y no pongas en la lista dos valores que solo se diferencien en eso.

El principio detrás de las dos soluciones es el mismo. Cada vez que el esquema obliga al modelo a elegir, pregúntate qué elegiría con un documento al que le falta ese dato. Si la única salida que le dejas es inventar, inventará. Y lo hará cumpliendo el esquema.

**6 · Válido no es correcto**

Y con esto llegamos a la idea más importante del vídeo. Un JSON que cumple el esquema es un JSON con la forma correcta, y nada más. El esquema dice que el total es un número. No dice que sea el número que pone en el ticket.

Vamos a verlo con la demo, y esta parte sí está ejecutada, porque no necesita al modelo. Hemos escrito a mano tres extracciones del primer ticket, las tres con todos sus campos y todos sus tipos. Y las pasamos por dos comprobaciones: si cumplen el esquema, y si salen las cuentas.

La primera está bien. Las líneas suman treinta y un euros con cuarenta, que es el subtotal. Más cuatro con ochenta y cinco de envío, da treinta y seis con veinticinco, que es el total. Cumple el esquema y las cuentas salen.

La segunda tiene los valores en el campo que no es. El subtotal dice cuatro con ochenta y cinco, y el envío dice treinta y uno con cuarenta. Están cambiados. Para el esquema es perfecta: son dos números en dos campos de tipo número. Pero las líneas suman treinta y uno con cuarenta, y el subtotal dice otra cosa.

La tercera tiene un total que no suma: sesenta y tres con veinticinco, con dos cifras bailadas. También cumple el esquema. Y el subtotal más el envío dan treinta y seis con veinticinco, no eso.

Tres extracciones. Las tres cumplen el esquema, y dos están mal. Ese es el resultado que hay que recordar. El esquema quita los errores de sintaxis y de forma. Los de sentido, no: importes que no suman, valores en el campo equivocado, una fecha inventada. Y la documentación no promete otra cosa. Habla de JSON válido, de tipos y de campos obligatorios.

¿Cómo se cazan entonces? Con código tuyo, después de la extracción. En la demo es una función corta que hace tres cuentas: cantidad por precio en cada línea, la suma de las líneas contra el subtotal, y subtotal más envío contra el total. De paso mira que el detalle de la forma de pago solo venga cuando la forma de pago es otro. Trabaja en céntimos, con números enteros, para que los decimales no den errores falsos.

Y hay una decisión de diseño que ayuda a cazarlos: pedir datos redundantes a propósito. Nuestro esquema pide las líneas y además el subtotal y el total, que se podrían calcular. Precisamente por eso se pueden comprobar unos contra otros. En la segunda extracción, subtotal más envío daba el total correcto. Lo que delató el cambio fueron las líneas.

¿Y qué haces cuando la comprobación falla? De momento, no dar el dato por bueno y marcarlo para revisión. Lo interesante es el paso siguiente, devolverle el error al modelo para que lo corrija, y eso tiene su propio vídeo.

**7 · Repaso y práctica**

Cuatro ideas para llevarte. Para obtener datos y no texto, el esquema viaja en una herramienta, y lees el input del bloque tool use. Tool choice decide si el modelo puede contestar con texto: auto lo permite, any exige alguna herramienta y la forzada exige una concreta. A noviembre de dos mil veintiséis, los modelos más recientes rechazan any y la forzada, y la garantía se consigue con strict o con salidas estructuradas. Y el esquema garantiza la forma, no el sentido.

Tres preguntas para comprobar que lo tienes. Una: te llegan tres tipos de documento, tienes tres esquemas y no sabes cuál toca; ¿qué valor de tool choice encaja, y qué harías con un modelo que lo rechaza? Dos: un ticket no trae fecha y en tu esquema la fecha es un texto obligatorio; ¿qué va a escribir el modelo, y cómo lo cambias? Tres: una extracción cumple el esquema y el total no coincide con la suma de las líneas; ¿quién tenía que haberlo detectado?

La práctica. Coge tres tickets o facturas tuyos, de verdad, y que a uno le falte algún dato. Escribe el esquema con al menos un campo anulable y un enum con otro más detalle. Extrae los tres por las dos vías: herramienta con strict y salida estructurada. Escribe la comprobación de las cuentas. Y mira qué ha puesto el modelo en el dato que faltaba.

En el siguiente vídeo cerramos el círculo: validar y reintentar. Qué hacer cuando la comprobación falla, cómo devolverle el error al modelo, y cuándo reintentar no sirve de nada.

</details>

