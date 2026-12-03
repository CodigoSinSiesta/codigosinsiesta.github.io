---
title: "Vídeo 07 · Una herramienta que el modelo elija bien"
description: "Cómo escribir el nombre, la descripción y el esquema de una herramienta para que el modelo la elija bien, cuándo partir una herramienta genérica o agrupar varias, cómo el prompt de sistema puede estropear la elección y qué hacer cuando el catálogo crece."
ruta: "claude-certified-architect"
orden: 7
duracion: "17 min"
video: "07-una-herramienta-que-el-modelo-elija-bien.mp4"
subtitulos: "/subtitulos/claude-certified-architect/07-una-herramienta-que-el-modelo-elija-bien.es.vtt"
---

Cómo escribir el nombre, la descripción y el esquema de una herramienta para que el modelo la elija bien, cuándo partir una herramienta genérica o agrupar varias, cómo el prompt de sistema puede estropear la elección y qué hacer cuando el catálogo crece.

<p class="guia__nota">Dura 17 min. Los títulos de cada capítulo saltan a ese punto del vídeo.</p>

> **Sobre la demo:** el revisor local (`revisar.py`) y el recorrido con las funciones de la tienda (`recorrido.py`) no llaman a la API y sí se han ejecutado: de ahí salen los avisos, el importe y la fecha. La comparación contra el modelo (`comparar.py`) **no se ha ejecutado**: el vídeo no da ninguna cifra de acierto, y lo que cuenta sobre qué herramienta elegiría el modelo es lo que cabe esperar, no algo observado.

## Resumen por capítulos

### 1 · El modelo elige leyendo

<p><button type="button" class="ir-a" data-t="19">▶ Ir a 0:19</button></p>

- **El síntoma:** el agente llama a la herramienta que no era. El cliente preguntaba cuánto le iban a devolver y el agente fue a mirar el pedido. No ha fallado el bucle: ha fallado la definición de la herramienta, que escribiste tú.
- **Lo que ve el modelo:** en cada llamada a la API le mandas la lista de herramientas, y de cada una solo ve su definición: un nombre (`name`), una descripción (`description`) y un esquema JSON con los datos de entrada (`input_schema`). No ve tu código ni tu base de datos.
- **Elige leyendo:** lee la petición, lee tus definiciones y decide cuál encaja. Si el texto es bueno, elige bien; si es pobre, adivina.
- **La descripción es lo que más pesa.** La documentación de la API dice que es, con mucha diferencia, el factor más importante en el rendimiento de una herramienta. No es un comentario para tus compañeros: es el selector con el que el modelo decide, en cada petición, si esa herramienta es la que toca. Se escribe para el modelo.
- **El recorrido:** dos herramientas que se confunden; qué lleva una buena descripción; partir o agrupar; el prompt de sistema (las instrucciones generales que recibe el modelo antes de la conversación) que estropea la elección; y catálogos grandes.

### 2 · Dos herramientas que se confunden

<p><button type="button" class="ir-a" data-t="113">▶ Ir a 1:53</button></p>

- **El catálogo de antes:** `analizar_pedido` («Analiza un pedido de la tienda.») y `analizar_devolucion` («Analiza la devolución de un pedido.»). Seis palabras cada una. Quien las escribió sabía qué hacían; el modelo no.
- **Por qué se confunden:** los dos nombres empiezan con el mismo verbo, las dos descripciones empiezan con la misma palabra y las dos hablan de un pedido. Y «analizar» puede ser leer datos, calcular algo o tomar una decisión.
- **La petición de prueba:** «Ya no quiero la lámpara del pedido 1042, ¿qué hago?». Nombra un pedido, pero quiere deshacerse de una lámpara, y no dice «devolución». Las dos descripciones encajan; la elección queda en manos de detalles que no controlas, como una palabra de la petición.
- **El fallo es silencioso:** no salta ningún error. La petición va a la herramienta equivocada, esta devuelve algo, el modelo responde con eso y el cliente recibe los datos del pedido cuando quería devolver una lámpara. Eso provocan dos descripciones ambiguas o que se solapan.
- **El segundo problema, dentro de `analizar_devolucion`:** hace tres trabajos (decir si algo se puede devolver, calcular el reembolso y decir cómo va una devolución abierta) y los elige con un parámetro `accion` de texto libre, sin explicación. El modelo tiene que inventarse qué escribir ahí.
- **Un revisor local, sin API:** `revisar.py` recorre el catálogo y avisa de lo que se ve a simple vista: nombres que empiezan igual, descripciones de una sola frase, descripciones que no dicen qué queda fuera y parámetros sin explicar. Con este catálogo de dos herramientas da nueve avisos.

### 3 · Qué lleva una buena descripción

<p><button type="button" class="ir-a" data-t="249">▶ Ir a 4:09</button></p>

- **Lo que pide la documentación de la API:** que la descripción explique qué hace la herramienta, cuándo usarla y cuándo no, qué significa cada parámetro y sus límites (por ejemplo, qué información no devuelve). Al menos tres o cuatro frases por herramienta, más si es compleja: en una frase no caben esas cuatro cosas.
- **Lo que añade la guía de la certificación:** el formato de las entradas, ejemplos de las preguntas que la disparan, los casos límite y qué queda fuera.
- **`comprobar_devolucion`, frase a frase:**

| Frase | Qué aporta |
|---|---|
| «Dice si un artículo de un pedido se puede devolver todavía.» | Qué hace |
| «Úsala cuando el cliente pregunte si puede devolver algo, o diga que quiere devolverlo o que ya no lo quiere; por ejemplo: «¿puedo devolver las zapatillas del 1043?».» | Cuándo usarla, con palabras de cliente y una pregunta de ejemplo. Ahí cabe la frase de la lámpara |
| «Devuelve se_puede (sí o no), el motivo y la fecha límite.» | Qué devuelve |
| «Si el pedido aún no se ha entregado, responde que no y explica por qué.» | Un caso límite: el pedido 1042 sigue en preparación |
| «Solo consulta: no abre la devolución ni calcula el dinero. Para el importe, usa calcular_reembolso; para una devolución ya abierta, estado_devolucion.» | La frontera, lo que más ayuda a elegir: qué no hace y cuál es la otra |

- **El formato de las entradas va en el esquema:** cada parámetro con su propia descripción. El número de pedido: cuatro cifras, sin almohadilla, con un ejemplo. El artículo: la referencia tal como sale en el pedido. Sin eso, el modelo puede mandarte «#1043» un día y el nombre del producto al siguiente.
- **`input_examples`:** campo opcional de la definición con entradas de ejemplo, que tienen que ser válidas según el esquema. `calcular_reembolso` lleva dos (un artículo y dos artículos). El orden de la documentación: primero la descripción; los ejemplos, para herramientas con entradas complejas, porque cada ejemplo ocupa contexto.
- **El nombre:** `analizar_pedido` pasa a `buscar_pedido`, que dice lo que hace (traer los datos), y su descripción cierra la puerta: no dice si algo se puede devolver ni cuánto se reembolsa. Renombrar y reescribir van juntos: un nombre nuevo con la descripción de antes deja el solape donde estaba.
- **Regla de la API para `name`:** solo letras sin acento, números, guion y guion bajo, hasta 128 caracteres. Por eso `devolucion` va sin tilde en el nombre; en la descripción escribe con todas las letras.
- **El revisor sobre el catálogo nuevo:** cuatro herramientas, entre cuatro y seis frases cada una, ningún aviso. Eso solo dice que no falta nada evidente. Que el modelo elija bien solo se sabe probándolo con peticiones (capítulo 5).

### 4 · Partir o agrupar

<p><button type="button" class="ir-a" data-t="468">▶ Ir a 7:48</button></p>

- **Herramienta genérica:** nombre amplio, entrada vaga y varias cosas distintas por dentro. El modelo no puede saber qué va a recibir, porque depende de un parámetro que nadie le ha explicado.
- **Partirla en herramientas de propósito concreto**, cada una con su contrato de entrada y de salida (lo que pide la guía de la certificación):

| Herramienta | Recibe | Devuelve |
|---|---|---|
| `comprobar_devolucion` | Pedido y artículo | Si se puede, el motivo y la fecha límite |
| `calcular_reembolso` | Pedido y lista de artículos | El importe y el desglose por artículo |
| `estado_devolucion` | Solo el pedido | Si hay una devolución abierta y en qué paso está |

- **El recorrido esperado:** el cliente pregunta si puede devolver las zapatillas del pedido 1043; lo que se espera es que el modelo pida `comprobar_devolucion`. Con los datos de la demo, la función responde que sí, hasta el 10 de diciembre. Si luego pregunta cuánto recibe, toca `calcular_reembolso`: 54,90 euros. (Las respuestas de las funciones son reales; la elección del modelo, no se ha ejecutado.)
- **El matiz: la documentación también recomienda agrupar.** A noviembre de 2026, la documentación de la API aconseja juntar operaciones relacionadas en menos herramientas: en vez de crear, revisar y fusionar una pull request por separado, una sola con un parámetro de acción. Menos herramientas y más capaces reducen la ambigüedad al elegir.
- **Nuestro criterio (la documentación no dice cuándo cada cosa):** las dos recomendaciones buscan que el modelo no dude. Una herramienta genérica le hace dudar sobre qué hace; muchas diminutas, sobre cuál coger. Mira el contrato:
  - Si al cambiar de operación cambian los datos que entran y lo que sale, son herramientas distintas: **parte**. Es el caso de las devoluciones.
  - Si los datos son los mismos y solo cambia el verbo, **agrupa** y pon el verbo en una lista cerrada (`enum`).
- **El ejemplo de agrupar:** cerrar, reabrir y escalar un ticket reciben lo mismo (número de ticket y una nota) y devuelven lo mismo (el ticket con su estado nuevo). Van en `actualizar_ticket`, con `accion` en una lista cerrada de tres valores. La diferencia con `analizar_devolucion`: allí la acción era texto libre sin explicar.
- **Ni partir ni agrupar es siempre mejor.** La pregunta que vale: con esta lista delante, ¿puede el modelo saber cuál toca y qué le va a devolver?

### 5 · El prompt de sistema también elige

<p><button type="button" class="ir-a" data-t="650">▶ Ir a 10:50</button></p>

- **Todo llega junto:** según la documentación, la API construye un único prompt con las definiciones de las herramientas y tu prompt de sistema. Una instrucción tuya compite con tus descripciones.
- **El riesgo que señala la guía de la certificación:** una instrucción con palabras clave puede crear una asociación que no querías. Pensabas en un caso concreto y el modelo se queda con que cierta palabra significa cierta herramienta.
- **La trampa de la tienda:** para no aceptar devoluciones fuera de plazo, alguien añade «Ante cualquier consulta sobre una devolución, comprueba siempre la devolución antes de responder». Fíjate en las palabras: *cualquier*, *devolución*, *comprueba*, *siempre*.
- **Lo que cabe esperar** (sin ejecutar): que la frase ate «devolución» a `comprobar_devolucion` por encima de las descripciones. Quien pregunta cómo va su devolución o cuánto le devuelven acabaría también en `comprobar_devolucion`. Una frase del prompt vuelve a juntar lo que habíamos separado.
- **La corrección no es borrar la instrucción, sino decir lo que querías:** «No aceptes una devolución sin haber confirmado con comprobar_devolucion que el artículo está en plazo. Para todo lo demás, elige la herramienta por su descripción». Una condición concreta y el nombre exacto de la herramienta, en vez de una palabra clave suelta.
- **Revísalo como el código.** Cada vez que alguien toque el prompt de sistema, busca las frases tajantes (con *siempre*, *nunca*, *cualquier*) y pregúntate: ¿coincide alguna palabra con el nombre o la descripción de una herramienta? ¿Contradice lo que esa descripción dice sobre cuándo usarla? El revisor de la demo marca esas frases (en el prompt con la trampa encuentra una); decidir si pisa una descripción te toca a ti.
- **Cómo saber si ha servido: probándolo.** La demo trae diez peticiones de cliente, varias ambiguas a propósito, cada una con la herramienta que debería elegirse. `comparar.py` las lanza contra cuatro configuraciones (catálogo de antes, de después, de después con la instrucción tramposa y de después con la corregida) y cuenta cuántas veces el modelo pide, en su primera respuesta, la herramienta esperada y solo esa.
- **No hay resultado:** esa comparación no se ha ejecutado, y una cifra de acierto que no se ha medido no vale nada. Quédate con el método: un conjunto fijo de peticiones, la herramienta esperada para cada una y la misma prueba cada vez que cambies un nombre, una descripción o el prompt de sistema.

### 6 · Cuando el catálogo crece

<p><button type="button" class="ir-a" data-t="826">▶ Ir a 13:46</button></p>

- **Demasiadas herramientas:** aunque cada descripción sea buena, hay demasiadas entre las que elegir. A noviembre de 2026, la documentación dice que la capacidad del modelo para escoger la correcta empeora a partir de entre 30 y 50 herramientas disponibles.
- **Búsqueda de herramientas (tool search):** en vez de cargar todas las definiciones desde el principio, el modelo busca en tu catálogo y carga solo las que necesita. Busca en los nombres y descripciones de las herramientas y de sus parámetros: justo lo que venimos cuidando.
- **Cómo se usa:** añades la herramienta de búsqueda a la lista y marcas con `defer_loading` las que no deben cargarse de entrada. Las sigues mandando todas en cada petición, pero solo entran en el contexto cuando el modelo las encuentra. Deja sin marcar las más usadas, entre tres y cinco.
- **Cuándo merece la pena** (según la documentación): con diez herramientas o más, cuando las definiciones ocupan mucho contexto o cuando el acierto baja al añadir herramientas. Con menos de diez, o si todas se usan en todas las peticiones, la llamada normal encaja mejor. La tienda, con cuatro, no la necesita.
- **Nombres con prefijo en catálogos grandes:** pon delante el servicio o recurso al que pertenecen. Así no chocan y una sola búsqueda encuentra el grupo entero. No es el problema del principio: allí se repetía un verbo que no decía nada; aquí se repite el servicio y lo que viene detrás distingue.
- **Herramientas de un servidor MCP** (Model Context Protocol, el protocolo estándar para ofrecer herramientas a un agente desde un servidor aparte; vídeo 10): en la revisión vigente de la especificación, cada herramienta lleva nombre, esquema de entrada y una descripción que allí es opcional. Si te llega pobre o vacía, el modelo elige igual de mal. Todo lo de hoy vale para las herramientas que escribes y para las que vienen de fuera.

### 7 · Repaso y práctica

<p><button type="button" class="ir-a" data-t="949">▶ Ir a 15:49</button></p>

- **Cuatro ideas:** el modelo elige leyendo el nombre y la descripción, y la descripción es lo que más pesa. Una buena descripción dice qué hace, cuándo usarla y cuándo no, qué entra, qué devuelve y cuál es la otra. Partir o agrupar se decide mirando el contrato. Y el prompt de sistema también elige: revísalo junto con las descripciones.
- **Tres preguntas para comprobar que lo tienes:**
  1. Dos herramientas tienen descripciones de una línea y el modelo las confunde. ¿Qué dos cosas cambias primero?
  2. Una herramienta recibe un texto libre que decide entre tres trabajos distintos. ¿La partes o la dejas, y por qué?
  3. Las descripciones están bien, pero el modelo elige mal desde que alguien tocó el prompt de sistema. ¿Qué buscas en él?
- **Práctica:** coge dos herramientas tuyas que se parezcan y escribe diez peticiones, cada una con la herramienta que esperas. Lánzalas y cuenta. Renombra, reescribe las descripciones con sus fronteras y repite la misma prueba. Por último, añade al prompt de sistema una instrucción con una palabra clave y mira si cambia el resultado.
- **Próximo vídeo:** las herramientas por el otro lado: qué tiene que devolver una herramienta cuando falla para que el agente pueda hacer algo con ese error.

## Código y comandos

Las definiciones de la demo, en Python, con el formato de herramienta de la API de Claude.

### Antes: dos herramientas que se confunden

```python
ANALIZAR_PEDIDO = {
    "name": "analizar_pedido",
    "description": "Analiza un pedido de la tienda.",
    "input_schema": {
        "type": "object",
        "properties": {"id": {"type": "string"}},
        "required": ["id"],
    },
}

ANALIZAR_DEVOLUCION = {
    "name": "analizar_devolucion",
    "description": "Analiza la devolución de un pedido.",
    "input_schema": {
        "type": "object",
        "properties": {"id": {"type": "string"}, "accion": {"type": "string"}},
        "required": ["id"],
    },
}
```

- Mismo verbo en los dos nombres, una frase por descripción y `accion` como texto libre sin descripción.

### Después: comprobar_devolucion, con descripción completa y parámetros explicados

```python
NUMERO_PEDIDO = {
    "type": "string",
    "description": "Número de pedido: cuatro cifras, sin almohadilla. Por ejemplo, 1043.",
}

COMPROBAR_DEVOLUCION = {
    "name": "comprobar_devolucion",
    "description": (
        "Dice si un artículo de un pedido se puede devolver todavía. "
        "Úsala cuando el cliente pregunte si puede devolver algo, o diga que quiere devolverlo "
        "o que ya no lo quiere; por ejemplo: «¿puedo devolver las zapatillas del 1043?». "
        "Devuelve se_puede (sí o no), el motivo y la fecha límite. "
        "Si el pedido aún no se ha entregado, responde que no y explica por qué. "
        "Solo consulta: no abre la devolución ni calcula el dinero. Para el importe, usa "
        "calcular_reembolso; para una devolución ya abierta, estado_devolucion."
    ),
    "input_schema": {
        "type": "object",
        "properties": {
            "numero_pedido": NUMERO_PEDIDO,
            "articulo": {
                "type": "string",
                "description": "Referencia del artículo tal como sale en el pedido: ZAP-41.",
            },
        },
        "required": ["numero_pedido", "articulo"],
    },
}
```

### Después: buscar_pedido cierra la puerta a las devoluciones

```python
DESC_BUSCAR_PEDIDO = (
    "Devuelve los datos de un pedido de la tienda: artículos con su precio, importe pagado, "
    "estado y fecha de entrega. "
    "Úsala cuando pregunten qué se compró, cuánto costó, si ya ha salido o cuándo llegó; "
    "por ejemplo: «¿qué llevaba el pedido 1043?». "
    "No dice si algo se puede devolver ni cuánto se reembolsa: para eso están "
    "comprobar_devolucion y calcular_reembolso. "
    "Si el número de pedido no existe, devuelve un error que lo dice."
)
```

### Ejemplos de entrada con input_examples

```python
CALCULAR_REEMBOLSO = {
    "name": "calcular_reembolso",
    "description": DESC_CALCULAR_REEMBOLSO,
    "input_schema": {
        "type": "object",
        "properties": {
            "numero_pedido": NUMERO_PEDIDO,
            "articulos": {
                "type": "array",
                "items": {"type": "string"},
                "description": "Referencias de los artículos que se devuelven. Al menos una.",
            },
        },
        "required": ["numero_pedido", "articulos"],
    },
    "input_examples": [
        {"numero_pedido": "1043", "articulos": ["ZAP-41"]},
        {"numero_pedido": "1043", "articulos": ["ZAP-41", "CAL-07"]},
    ],
}
```

Los ejemplos tienen que ser válidos según `input_schema`.

### Agrupar: un solo verbo en una lista cerrada

```python
ACTUALIZAR_TICKET = {
    "name": "actualizar_ticket",
    "description": DESC_ACTUALIZAR_TICKET,
    "input_schema": {
        "type": "object",
        "properties": {
            "numero_ticket": {
                "type": "string",
                "description": "Número de ticket, con la T delante. Por ejemplo, T-208.",
            },
            "accion": {
                "type": "string",
                "enum": ["cerrar", "reabrir", "escalar"],
                "description": "Qué hacer con el ticket.",
            },
            "nota": {
                "type": "string",
                "description": "Una frase con el motivo. Queda en el historial del ticket.",
            },
        },
        "required": ["numero_ticket", "accion", "nota"],
    },
}
```

Las tres acciones reciben y devuelven lo mismo; por eso van juntas.

### La regla de la API para el nombre

```python
NOMBRE_VALIDO = re.compile(r"^[a-zA-Z0-9_-]{1,128}$")
```

Letras sin acento, números, guion bajo y guion, de 1 a 128 caracteres.

### El prompt de sistema: con la trampa y corregido

```python
SISTEMA_BASE = (
    "Eres el asistente de soporte de una tienda en línea. "
    "Responde en español, con frases cortas."
)

SISTEMA_CON_TRAMPA = SISTEMA_BASE + (
    " Ante cualquier consulta sobre una devolución, comprueba siempre la devolución "
    "antes de responder."
)

# La misma intención, dicha con su condición y con el nombre de la herramienta.
SISTEMA_CORREGIDO = SISTEMA_BASE + (
    " No aceptes una devolución sin haber confirmado con comprobar_devolucion que el "
    "artículo está en plazo. Para todo lo demás, elige la herramienta por su descripción."
)
```

### Salida del revisor local (revisar.py, sin API, resumida)

```text
== antes: 2 herramientas, 9 avisos
   aviso · analizar_pedido: empieza igual que otra herramienta
   aviso · analizar_pedido: descripción de 1 frase(s)
   aviso · analizar_pedido: no dice qué queda fuera
   aviso · analizar_pedido: el parámetro id no tiene descripción
   aviso · analizar_devolucion: empieza igual que otra herramienta
   aviso · analizar_devolucion: descripción de 1 frase(s)
   aviso · analizar_devolucion: no dice qué queda fuera
   aviso · analizar_devolucion: el parámetro id no tiene descripción
   aviso · analizar_devolucion: el parámetro accion no tiene descripción
== después: 4 herramientas, 0 avisos
== sistema con trampa: 1 frase(s) para revisar
   revisar · Ante cualquier consulta sobre una devolución, comprueba siempre la devolución antes de responder.
```

Es una lista de comprobación, no una medida de calidad: no dice si el modelo elegirá bien.

### Probar la elección: diez peticiones y cuatro configuraciones (comparar.py, sin ejecutar)

```python
PETICIONES = [
    {"texto": "Antes de decidir si me lo quedo, ¿qué llevaba exactamente el pedido 1043?",
     "antes": "analizar_pedido", "despues": "buscar_pedido"},
    {"texto": "Ya no quiero la lámpara LAM-03 del pedido 1042. ¿Qué hago?",
     "antes": "analizar_devolucion", "despues": "comprobar_devolucion"},
    # … diez en total, varias ambiguas a propósito
]

CONFIGURACIONES = [
    ("antes", CATALOGO_ANTES, SISTEMA_BASE, "antes"),
    ("después", CATALOGO_DESPUES, SISTEMA_BASE, "despues"),
    ("después, sistema con trampa", CATALOGO_DESPUES, SISTEMA_CON_TRAMPA, "despues"),
    ("después, sistema corregido", CATALOGO_DESPUES, SISTEMA_CORREGIDO, "despues"),
]
```

Para cada configuración y petición, cuenta si el modelo pide en su primera respuesta la herramienta esperada y solo esa.

## Fuentes

- [Define tools](https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools): campos de una herramienta, regla del `name`, buenas prácticas de la descripción, agrupar operaciones relacionadas, prefijos en los nombres, `input_examples` y cómo se monta el prompt con las herramientas.
- [Tool search tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool): `defer_loading`, cuándo usarla y el umbral de 30 a 50 herramientas.
- [Manage tool context](https://platform.claude.com/docs/en/agents-and-tools/tool-use/manage-tool-context): búsqueda de herramientas a partir de diez.
- [MCP · Versioning](https://modelcontextprotocol.io/specification/versioning) y [MCP · Tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools): revisión vigente de la especificación y campos de una herramienta.
- Vídeos relacionados de la serie: 01 (el bucle y la lista de herramientas), 08 (errores de herramienta) y 10 (MCP).

## Transcripción

<details>
<summary>Ver la transcripción de la locución</summary>

Texto de la locución tal como se dice en el vídeo (los nombres de fichero y de campo se leen en voz alta: «punto md» es <code>.md</code>).

**1 · El modelo elige leyendo**

Ya tienes un agente con herramientas. Funciona, y un día ves en los registros que ha llamado a la que no era. El cliente preguntaba cuánto le iban a devolver, y el agente fue a mirar el pedido. No ha fallado el bucle. Ha fallado algo que escribiste tú: la definición de la herramienta.

Recuerda lo que vimos en el primer vídeo. En cada llamada le mandas al modelo la lista de herramientas, y de cada una ve lo que tú hayas escrito en su definición: un nombre, una descripción y un esquema con los datos de entrada. No ve tu código, no ve tu base de datos y no sabe qué hay detrás.

Así que el modelo elige leyendo. Lee la petición del cliente, lee tus definiciones y decide cuál encaja. Si el texto que le das es bueno, elige bien. Si es pobre, adivina. Y de las tres piezas, la que más pesa es la descripción: la documentación de la API dice que es, con mucha diferencia, el factor más importante en el rendimiento de una herramienta.

Por eso conviene cambiar la forma de mirarla. La descripción no es un comentario para tus compañeros. Es el texto con el que el modelo decide, en cada petición, si esta herramienta es la que toca. Funciona como un selector, y se escribe pensando en quien la va a leer, que es el modelo.

Hoy vamos a ver cinco cosas. Dos herramientas de la tienda que se confunden, y por qué. Qué tiene que llevar una buena descripción. Cuándo conviene partir una herramienta en varias y cuándo agrupar varias en una. Cómo el prompt de sistema puede estropear una elección que estaba bien. Y qué hacer cuando el catálogo crece.

**2 · Dos herramientas que se confunden**

Nuestra tienda tiene un asistente de soporte con dos herramientas. Una se llama analizar pedido, y su descripción dice: analiza un pedido de la tienda. La otra se llama analizar devolución, y dice: analiza la devolución de un pedido. Seis palabras cada una. Quien las escribió sabía perfectamente qué hacía cada una. El modelo no.

Mira lo que tiene delante el modelo. Dos nombres que empiezan con el mismo verbo. Dos descripciones que empiezan con la misma palabra, y las dos hablan de un pedido. Y analizar puede querer decir casi cualquier cosa: ¿leer los datos?, ¿calcular algo?, ¿tomar una decisión?

Ahora llega un cliente y escribe: ya no quiero la lámpara del pedido mil cuarenta y dos, ¿qué hago? ¿Cuál toca? El cliente nombra un pedido, pero lo que quiere es deshacerse de una lámpara, y no ha dicho la palabra devolución. Las dos descripciones encajan con la frase. Con una descripción mínima, entre dos herramientas parecidas, el modelo no tiene con qué distinguir. La elección queda en manos de detalles que tú no controlas, como una palabra de la petición.

Y el resultado no es un error que salte. Es peor: la petición se va a la herramienta equivocada y todo sigue adelante. La herramienta devuelve algo, el modelo responde con lo que tiene, y el cliente recibe los datos de su pedido cuando lo que quería era devolver una lámpara. Eso es lo que provocan dos descripciones ambiguas o que se solapan: peticiones que acaban donde no deben, sin ningún aviso.

Hay un segundo problema, escondido en analizar devolución. Por dentro hace tres trabajos distintos: decir si algo se puede devolver, calcular cuánto dinero se reembolsa y decir cómo va una devolución abierta. Para elegir entre los tres tiene un parámetro que se llama acción, de texto libre y sin ninguna explicación. El modelo tiene que inventarse qué escribir ahí.

En la demo hay un revisor pequeño, que no llama a la API. Recorre el catálogo y avisa de lo que se ve a simple vista: nombres que empiezan igual, descripciones de una sola frase, descripciones que no dicen qué queda fuera y parámetros sin explicar. Con este catálogo de dos herramientas da nueve avisos.

**3 · Qué lleva una buena descripción**

Vamos a arreglarlo, empezando por la descripción. La documentación de la API pide que explique cuatro cosas. Qué hace la herramienta. Cuándo hay que usarla, y cuándo no. Qué significa cada parámetro. Y sus límites: por ejemplo, qué información no devuelve.

Y da una medida: al menos tres o cuatro frases por herramienta, y más si es compleja. No es por escribir mucho. Es que en una sola frase no caben esas cuatro cosas.

La guía de la certificación lo concreta un poco más, y conviene tener su lista en la cabeza. Una buena descripción lleva el formato de las entradas, ejemplos de las preguntas que la disparan, los casos límite y qué queda fuera. Vamos a ver las cuatro cosas en una herramienta nuestra.

Esta es comprobar devolución, una de las herramientas nuevas. Su primera frase dice qué hace: dice si un artículo de un pedido se puede devolver todavía. La segunda dice cuándo usarla, con las palabras que usa un cliente de verdad: cuando pregunte si puede devolver algo, o diga que ya no lo quiere. Y con una pregunta de ejemplo: ¿puedo devolver las zapatillas? Ahí cabe la frase de la lámpara, que antes podía caer en cualquiera de las dos.

La tercera frase dice qué devuelve: si se puede o no, el motivo y la fecha límite. La cuarta es un caso límite: si el pedido aún no se ha entregado, responde que no y explica por qué. Es justo lo que le pasa al pedido mil cuarenta y dos, el de la lámpara, que sigue en preparación. Sin esa frase, el modelo no sabe qué esperar de un pedido que no ha salido del almacén.

Y las últimas frases marcan la frontera, que es lo que más ayuda a elegir. Solo consulta: no abre la devolución ni calcula el dinero. Para el importe, usa calcular reembolso. Para una devolución ya abierta, estado devolución. La descripción no solo dice cuándo usar esta herramienta. Dice cuál es la otra cuando esta no toca.

Falta el formato de las entradas, y eso va en el esquema. Cada parámetro lleva su propia descripción. El número de pedido: cuatro cifras, sin almohadilla, con un ejemplo. El artículo: la referencia tal como sale en el pedido. Si no lo escribes, el modelo puede mandarte el número con almohadilla un día y el nombre del producto al siguiente.

Para las entradas más complicadas hay una ayuda más. La definición admite un campo opcional, input examples: una lista de entradas de ejemplo, que tienen que ser válidas según el esquema. En calcular reembolso hay dos, una con un artículo y otra con dos. La documentación pone el orden claro: primero la descripción, y los ejemplos para herramientas con entradas complejas. Cada ejemplo ocupa sitio en el contexto.

Queda el nombre. Analizar no decía nada, así que analizar pedido pasa a llamarse buscar pedido, que dice lo que hace: traer los datos. Y su descripción también cierra la puerta: no dice si algo se puede devolver ni cuánto se reembolsa. Renombrar y reescribir van juntos. Un nombre nuevo con la descripción de antes deja el solape donde estaba.

Un detalle práctico sobre los nombres. La API solo admite letras sin acento, números, guion y guion bajo, hasta ciento veintiocho caracteres. Por eso devolución va sin tilde en el nombre. En la descripción sí puedes escribir con todas las letras.

Pasamos el revisor al catálogo nuevo: cuatro herramientas, entre cuatro y seis frases en cada descripción, y ningún aviso. Ojo con lo que eso significa. El revisor comprueba que no falta nada evidente. Que el modelo elija bien solo se sabe probándolo con peticiones, y a eso llegamos dentro de un momento.

**4 · Partir o agrupar**

Volvemos a analizar devolución, la herramienta que hacía tres trabajos. Es lo que se llama una herramienta genérica: un nombre amplio, una entrada vaga, y por dentro varias cosas distintas. El modelo no puede saber qué va a recibir, porque depende de un parámetro que nadie le ha explicado.

La guía de la certificación pide saber partirla: convertir una herramienta genérica en varias de propósito concreto, cada una con su contrato de entrada y de salida. En la tienda salen tres. La primera ya la conoces: comprobar devolución recibe un pedido y un artículo, y devuelve si se puede, el motivo y la fecha límite.

Calcular reembolso recibe un pedido y una lista de artículos, y devuelve el importe y el desglose. Y estado devolución recibe solo el pedido, y devuelve si hay una devolución abierta y en qué paso está. Tres entradas distintas, tres salidas distintas y tres momentos distintos de la conversación.

Con el contrato claro, el recorrido se puede seguir. El cliente pregunta si puede devolver las zapatillas del pedido mil cuarenta y tres. Lo que se espera es que el modelo pida comprobar devolución. Con los datos de la demo, la función responde que sí, hasta el diez de diciembre. Si después pregunta cuánto recibe, toca calcular reembolso: cincuenta y cuatro euros con noventa.

Y ahora el matiz, porque aquí la documentación mira hacia el otro lado. A noviembre de dos mil veintiséis, la documentación de la API recomienda agrupar las operaciones relacionadas en menos herramientas. Su ejemplo: en vez de una herramienta para crear una pull request, otra para revisarla y otra para fusionarla, una sola con un parámetro que dice la acción. Y da el motivo: menos herramientas, y más capaces, reducen la ambigüedad al elegir.

¿Se contradicen? La documentación no dice cuándo hacer una cosa y cuándo la otra, así que el criterio que viene ahora es nuestro. Las dos recomendaciones buscan lo mismo: que el modelo no dude. Una herramienta genérica le hace dudar sobre qué hace. Muchas herramientas diminutas le hacen dudar sobre cuál coger.

La prueba que te proponemos es mirar el contrato. Si al cambiar de operación cambian los datos que entran y lo que sale, son herramientas distintas: parte. Es el caso de las devoluciones. Si los datos son los mismos y solo cambia el verbo, agrupa, y pon el verbo en una lista cerrada de valores.

En la tienda, el ejemplo de agrupar son los tickets. Cerrar, reabrir y escalar un ticket reciben lo mismo, el número de ticket y una nota, y devuelven lo mismo, el ticket con su estado nuevo. Van en una sola herramienta, actualizar ticket, con la acción en una lista cerrada de tres valores. La diferencia con analizar devolución es justo esa: allí la acción era texto libre y nadie la explicaba.

Lo que no vale es quedarse con una regla. Ni partir es siempre mejor, ni agrupar es siempre mejor. Vale la pregunta: con esta lista delante, ¿puede el modelo saber cuál toca y qué le va a devolver?

**5 · El prompt de sistema también elige**

Ya tenemos buenos nombres y buenas descripciones. Y todavía se puede estropear desde otro sitio: el prompt de sistema. Tiene sentido si piensas en cómo llega todo al modelo. Según la documentación, la API construye un único prompt con las definiciones de las herramientas y con tu prompt de sistema. El modelo lo lee todo junto.

Así que una instrucción tuya compite con tus descripciones. Y aquí está el riesgo que señala la guía de la certificación: una instrucción escrita con palabras clave puede crear una asociación que no querías. Tú pensabas en un caso concreto, y el modelo se queda con que cierta palabra significa cierta herramienta.

Un ejemplo de la tienda. Alguien del equipo quiere que no se acepten devoluciones fuera de plazo, y añade al prompt de sistema: ante cualquier consulta sobre una devolución, comprueba siempre la devolución antes de responder. La intención es buena. Pero mira las palabras: cualquier, devolución, comprueba, siempre.

Lo que cabe esperar es que esa frase ate la palabra devolución a comprobar devolución, por encima de lo que digan las descripciones. Un cliente pregunta cómo va su devolución, y en vez de estado devolución sale comprobar devolución. Otro pregunta cuánto le devuelven, y lo mismo. Habíamos separado tres herramientas con cuidado, y una frase del prompt las vuelve a juntar.

La corrección no es borrar la instrucción. Es decir lo que de verdad querías: no aceptes una devolución sin haber confirmado, con comprobar devolución, que el artículo está en plazo; para todo lo demás, elige la herramienta por su descripción. Ahora la frase tiene una condición concreta y nombra la herramienta exacta, en vez de dejar suelta una palabra clave.

Y esto se revisa igual que se revisa el código. Cada vez que alguien toque el prompt de sistema, busca las frases tajantes, las que llevan siempre, nunca o cualquier, y hazte dos preguntas. ¿Coincide alguna de sus palabras con el nombre o con la descripción de una herramienta? ¿Y contradice lo que esa descripción dice sobre cuándo usarla? El revisor de la demo marca esas frases: en el prompt con la trampa encuentra una. Decidir si pisa una descripción te toca a ti.

¿Y cómo sabes si todo esto ha servido? Probándolo. La demo trae diez peticiones de cliente, varias ambiguas a propósito, cada una con la herramienta que debería elegirse. Las lanza contra cuatro configuraciones: el catálogo de antes, el de después, el de después con la instrucción tramposa y el de después con la corregida. En cada una cuenta cuántas veces el modelo pide, en su primera respuesta, la herramienta esperada y solo esa.

No te voy a dar el resultado, porque en este vídeo la comparación no está ejecutada, y una cifra de acierto que no hemos medido no vale nada. Quédate con el método: un conjunto fijo de peticiones, la herramienta esperada para cada una y la misma prueba cada vez que cambies un nombre, una descripción o el prompt de sistema.

**6 · Cuando el catálogo crece**

Hasta aquí, cuatro herramientas. Un agente real acaba teniendo muchas más, y entonces aparece otro problema: aunque cada descripción sea buena, hay demasiadas entre las que elegir. A noviembre de dos mil veintiséis, la documentación dice que la capacidad del modelo para escoger la herramienta correcta empeora cuando pasas de entre treinta y cincuenta herramientas disponibles.

Para eso hay una pieza que conviene conocer: la búsqueda de herramientas, tool search. En lugar de cargar todas las definiciones desde el principio, el modelo busca en tu catálogo y carga solo las que necesita. Y busca justo en lo que venimos cuidando: los nombres y las descripciones de las herramientas, y los nombres y las descripciones de sus parámetros.

Se usa así. Añades la herramienta de búsqueda a la lista, y marcas con defer loading las herramientas que no deben cargarse de entrada. Las sigues mandando todas en cada petición, pero solo entran en el contexto cuando el modelo las encuentra. La documentación aconseja dejar sin marcar las que más se usan, entre tres y cinco.

¿Cuándo merece la pena? La documentación la recomienda cuando tienes diez herramientas o más, cuando las definiciones ocupan mucho contexto o cuando ves que el acierto baja al añadir herramientas. Con menos de diez, o si todas se usan en todas las peticiones, la llamada normal encaja mejor. Nuestra tienda, con cuatro, no la necesita.

Con catálogos grandes, además, los nombres ganan peso. La documentación recomienda ponerles delante el servicio o el recurso al que pertenecen. Así no chocan entre sí, y una sola búsqueda encuentra el grupo entero. No es lo mismo que nos pasaba al principio: allí se repetía un verbo que no decía nada, y aquí se repite el servicio y lo que viene detrás distingue.

Y una nota para quien recibe las herramientas de un servidor MCP. En la versión vigente de la especificación, cada herramienta lleva un nombre, un esquema de entrada y una descripción, que allí es opcional. Si un servidor te la da pobre o vacía, el modelo elige igual de mal. Todo lo de hoy vale lo mismo para las herramientas que escribes tú y para las que vienen de fuera.

**7 · Repaso y práctica**

Cuatro ideas para llevarte. El modelo elige leyendo el nombre y la descripción, y la descripción es lo que más pesa. Una buena descripción dice qué hace la herramienta, cuándo usarla y cuándo no, qué entra, qué devuelve y cuál es la otra. Partir o agrupar se decide mirando el contrato. Y el prompt de sistema también elige: revísalo junto con las descripciones.

Tres preguntas para comprobar que lo tienes. Una: dos herramientas tienen descripciones de una línea y el modelo las confunde; ¿qué dos cosas cambias primero? Dos: una herramienta recibe un texto libre que decide entre tres trabajos distintos; ¿la partes o la dejas, y por qué? Tres: las descripciones están bien, pero el modelo elige mal desde que alguien tocó el prompt de sistema; ¿qué buscas en él?

La práctica. Coge dos herramientas tuyas que se parezcan y escribe diez peticiones, cada una con la herramienta que esperas. Lánzalas y cuenta. Después renombra, reescribe las descripciones con sus fronteras y repite la misma prueba. Y para terminar, añade al prompt de sistema una instrucción con una palabra clave y mira si cambia el resultado.

En el siguiente vídeo seguimos con las herramientas, pero por el otro lado: qué tiene que devolver una herramienta cuando falla, para que el agente pueda hacer algo con ese error.

</details>

