---
title: "Vídeo 28 · Práctica 3: extracción de datos"
description: "Montamos de punta a punta la canalización que convierte los tickets de la tienda en datos fiables, en cinco pasos: un esquema que no inventa, validar y reintentar, ejemplos para cada forma de documento, el lote de la noche con su plazo y la revisión por confianza. En cada paso, qué está garantizado y qué no."
ruta: "claude-certified-architect"
orden: 28
duracion: "22 min"
video: "28-practica-3-extraccion-de-datos.mp4"
subtitulos: "/subtitulos/claude-certified-architect/28-practica-3-extraccion-de-datos.es.vtt"
---

Montamos de punta a punta la canalización que convierte los tickets de la tienda en datos fiables, en cinco pasos: un esquema que no inventa, validar y reintentar, ejemplos para cada forma de documento, el lote de la noche con su plazo y la revisión por confianza. En cada paso, qué está garantizado y qué no.

<p class="guia__nota">Dura 22 min. Los títulos de cada capítulo saltan a ese punto del vídeo.</p>

> **Sobre la demo:** lo que llama a la API no se ha ejecutado contra Claude. Lo que corre en local sí, y de ahí salen las cifras. Las extracciones, los resultados del lote y el conjunto etiquetado los hemos escrito a mano nosotros; sus cifras de precisión enseñan el método y no miden ningún modelo.

## Resumen por capítulos

### 1 · Paso uno: un esquema que no inventa

<p><button type="button" class="ir-a" data-t="19">▶ Ir a 0:19</button></p>

- **Una práctica: nada nuevo que aprender.** Construimos el tercer ejercicio de preparación que propone la guía de la certificación: convertir documentos sin estructura en datos fiables y saber en cada paso qué está garantizado y qué no.
- **El caso.** Cada noche llegan tickets de la web, tickets de la tienda física escaneados y correos de clientes que cuentan su compra, y hay que registrarlos en la base de datos. La cinta tiene cinco tramos, cada uno de un vídeo:

| Tramo | Vídeo |
|---|---|
| El esquema | 17 |
| La comprobación y el reintento | 18 |
| Los ejemplos | 16 |
| El lote | 19 |
| La revisión humana | 25 |

- **La demo es el proyecto entero** y cada fichero dice en su primera línea de dónde sale y si cambia algo.
- **El esquema del vídeo 17, ampliado en el 18**, con la herramienta `registrar_ticket` marcada como `strict`. Sus decisiones: obligatorio lo que todo ticket trae (número, líneas, subtotal y total); anulable lo que puede faltar (fecha, envío y detalle de la forma de pago); y un solo campo opcional, el cupón. Anulable quiere decir que el campo siempre llega pero puede valer `null`.
- **La forma de pago es un `enum` (lista cerrada) con dos salidas:** `otro`, para una forma que el ticket dice y no está en la lista, con su texto en un campo de detalle (el vale regalo sale como `otro` con «vale regalo» en el detalle); y `no_consta`, para cuando el ticket no lo dice. Sin `otro`, el modelo tendría que meterlo a la fuerza en una forma de pago que no es.
- **Lo nuevo: juntar esquemas.** La confianza por campo del vídeo 25 tiene que viajar en la misma petición. Va como un objeto aparte, al lado de los datos, con tres números (líneas, envío y total, los campos que el 25 calibra). Así los campos del 17 y del 18 no cambian de forma y sus comprobaciones siguen valiendo.
- **Comprobar que cabe.** A noviembre de 2026, la documentación de salidas estructuradas (respuestas obligadas a cumplir un esquema JSON) pone tres límites por petición, sumados entre todos los esquemas estrictos:

| Límite | Máximo | Nuestro esquema |
|---|---|---|
| Herramientas con `strict` | 20 | 1 |
| Parámetros opcionales | 24 | 1 |
| Parámetros con tipos unión (así cuenta un anulable) | 16 | 4 |

- **No son todo.** La misma página avisa de límites internos sobre el tamaño de la gramática en que se compila el esquema: opcionales, uniones y objetos anidados se combinan, y si te pasas la API responde con un error 400 de esquema demasiado complejo. Eso solo se ve al enviarlo. Por eso la confianza va en un único objeto plano y no envolviendo cada campo.
- **El esquema no limita números:** la salida estructurada no admite mínimos ni máximos, así que la confianza podría llegar como 1,5. Se comprueba en el código; fuera de 0 a 1 cuenta como error de forma y se reintenta. Con Pydantic y `messages.parse` (vídeo 18), el SDK quita esos límites del esquema que envía, los apunta en la descripción del campo y los comprueba al leer la respuesta.
- **Aviso del vídeo 17:** con los modelos actuales, forzar la herramienta con `tool_choice` (el parámetro que dice si el modelo puede, debe o no usar herramientas) en `any` o `tool` da un error 400, también en los lotes (muchas peticiones enviadas juntas que la API procesa en diferido, vídeo 19). La petición queda en `auto`, que no garantiza la llamada. `strict` garantiza que, si el modelo llama a la herramienta, los datos cumplen el esquema; que la llame lo compruebas tú.
- **Por eso el día a día usa la otra vía:** salida estructurada con `output_config.format` y el mismo esquema. Las dos vías están en la demo y se cambian una por otra. Esta es la que va en el lote, donde una herramienta no llamada significaría esperar a otro lote para volver a pedirlo.
- **Comprobación:** con un documento al que le falta un dato, el modelo tiene que devolver `null`, no inventarlo. El ticket 2304 no trae fecha; lo esperado es `fecha: null` con el resto en su sitio. En local se comprueba la otra mitad: esa extracción cumple el esquema unido, y si la fecha fuera obligatoria no lo cumpliría (la única forma sería inventarla).
- **Lo que no se comprueba sin ejecutar** es si el modelo pone `null` de verdad. Se mira en la salida con los documentos que tienen huecos (el de sin fecha y el de «portes según albarán»). Si aparece un dato que el documento no trae, el esquema ya hizo su parte: falla el prompt, y ahí entran los ejemplos del paso tres.
- **Las mayúsculas del `enum`:** la salida estructurada no las garantiza (puede llegar «Tarjeta» aunque la lista diga «tarjeta») y la documentación pide comparar sin distinguirlas. Nuestra comprobación del 17 sí las distingue, así que un «Tarjeta» gastaría un reintento para nada. Mejor normalizar antes de comprobar.

### 2 · Paso dos: validar y reintentar

<p><button type="button" class="ir-a" data-t="360">▶ Ir a 6:00</button></p>

- **El bucle del vídeo 18.** El esquema garantiza la forma, no el sentido: un JSON puede cumplirlo y traer el subtotal en el sitio del envío. Después de extraer, el programa comprueba las cuentas y decide: aceptar, reintentar o apartar el documento porque un reintento no lo arreglaría.
- **El reintento es una petición nueva** con el documento original, la extracción que falló y los errores concretos. No sigue la conversación: empieza otra con todo delante. Tope de tres intentos en total (cifra nuestra); lo importante es que exista, para que el bucle termine siempre.
- **Una sola petición para todo:** el mismo esquema y el mismo prompt de sistema, con los ejemplos, sirven para la muestra, el lote, la extracción síncrona y el reintento. Si no, el reintento probaría un prompt distinto del que va en el lote.
- **Comprobación en local, con extracciones escritas a mano:**

| Caso | Clase | Qué pasa |
|---|---|---|
| 2291: subtotal y envío cambiados de sitio | Cuentas | Vuelve con el error; se registra en el intento 2 |
| Respuesta envuelta en un bloque de código | Forma | Se arregla en el intento 2 |
| Confianza de 1,5 | Forma | Se arregla en el intento 2 |
| Total con dos cifras bailadas tres veces seguidas | Cuentas | Al tercer intento, a la cola: «sin arreglar en 3 intentos» |
| 2336: «portes según albarán» | Falta el dato | Envío `null`; a la cola en el intento 1. Reintentar no trae un dato que no está |
| 2342: mal impreso (las líneas suman 30,40 y el subtotal dice 31,40) | Conflicto en la fuente | Se copia tal cual y se marca `conflicto_en_ticket`; a la cola sin reintentar |

- **Qué se arregla reintentando** (el ejercicio pide llevar la cuenta): de forma, 2 de 2; de cuentas, 1 de 2 (el otro agota el tope); falta el dato y conflicto en la fuente, ninguno, porque no se reintentan. Con documentos reales, esa cuenta dice dónde se gastan llamadas que no arreglan nada.
- **Un riesgo a la vista:** si en el ticket del albarán el modelo pusiera el envío a 0 en vez de `null`, las cuentas saldrían y la comprobación lo aceptaría. Ninguna regla de sumas lo ve. Lo frena el diseño del paso uno (dejar decir `null`) y lo descubriría el paso cinco, que mide el acierto campo a campo.
- **La pieza hecha:** en el SDK de Python, `messages.parse` con un modelo de Pydantic valida la respuesta y, si no pasa, lanza el error que devuelves al modelo. La demo lo incluye, con la confianza en el modelo (`Field(ge=0, le=1)`). Cubre la forma y tus validadores, nada más: decidir cuándo no se reintenta sigue siendo cosa tuya.

### 3 · Paso tres: ejemplos para cada forma

<p><button type="button" class="ir-a" data-t="580">▶ Ir a 9:40</button></p>

- **El problema contrario al del paso uno.** Allí el dato faltaba y había que dejar decir `null`. Aquí el dato está, pero con otra forma: el ticket web viene ordenado, el escaneado trae las cifras descolocadas y el correo cuenta la compra en prosa, con el número del ticket abajo, en el texto citado.
- **La técnica del vídeo 16 (*few-shot*, ejemplos resueltos en el prompt):** los ejemplos dentro de `<examples>`, cada uno en su `<example>`, con el documento, la extracción buena y una frase de por qué. Tres, uno por forma. A noviembre de 2026, la guía de prompts aconseja de tres a cinco, parecidos a tu caso y variados, para que el modelo no se quede con un patrón que no querías enseñarle.
- **Lo que enseña cada uno, en su frase de por qué:**
  - Web: cada cifra se copia tal como viene.
  - Escaneado: las cifras de cada línea van debajo de su nombre, y una letra O entre cifras es un cero.
  - Correo: el número está en el texto citado, las cifras dichas con palabras se escriben en número y la fecha del correo no es la de la compra, así que la fecha va a `null`.
- **Lo que no lleva ningún ejemplo:** razonamiento en etiquetas de pensamiento ni un campo de razonamiento en la salida (la documentación avisa de que puede provocar una negativa); sí una explicación breve, que es la frase de por qué. Y tampoco confianza: no queremos darle al modelo una cifra que copiar.
- **Los ejemplos se comprueban como cualquier dato**, porque uno con las cuentas mal enseñaría a equivocarse. El ensayo pasa los tres por el esquema del 18 y por las sumas (cumplen y cuadran) y comprueba que ningún documento de prueba está entre los ejemplos; si lo estuviera, la prueba solo mediría si el modelo sabe copiar.
- **La comprobación del paso es comparar:** tres documentos de prueba (el web sin fecha, un escaneado nuevo y un correo nuevo), cada uno extraído dos veces cambiando solo si el prompt lleva los ejemplos, y mirar qué campos no coinciden con lo esperado (número, fecha, cuántas líneas, envío, total y forma de pago).
- **Sin ejecutar contra Claude**, así que no sabemos cuántos campos fallan. Dónde esperamos que se note: en el correo, el número del texto citado y la fecha a `null` aunque haya una a la vista; en el escaneado, las cifras con letras O. Si con los ejemplos no mejora, no están enseñando lo que crees y se cambian.
- **Los ejemplos pesan:** el prompt de sistema pasa de unos 250 caracteres a casi 3000, y va en cada petición. El lote de la noche pesa 3,6 MB sin ejemplos y 6,9 MB con ellos, muy lejos del tope de 256 MB por lote, pero es una cuenta que conviene hacer antes de añadir más.

### 4 · Paso cuatro: la noche del lote

<p><button type="button" class="ir-a" data-t="770">▶ Ir a 12:50</button></p>

- **El volumen va en lote (vídeo 19):** los tickets de un día no los espera nadie en el momento. Esa noche, 1200 tickets y el extracto anual de un cliente empresa: 1201 peticiones, cada una con su `custom_id` (el número del ticket). Entre ellas, los casos difíciles: el del albarán, el mal impreso, el escaneado y el correo de prueba.
- **Antes, la muestra del 19:** 20 tickets en síncrono con la misma petición del lote. La documentación aconseja probar la forma de la petición con la API de mensajes antes de lanzar un lote, para no encontrarte errores de validación. Ahora la muestra juzga con la misma decisión del paso dos, así que un envío a `null` sale como «falta el dato» y no como algo ilegible.
- **Los resultados, por la mañana**, en un fichero escrito por nosotros (no por la API): 13 líneas, cada una validada con el tipo que usa el SDK para leer resultados. Vienen desordenadas, porque la documentación avisa de que el orden no está garantizado; cada decisión sale del `custom_id`, que te lleva al documento original.
- **Los cajones del 19**, con los cuatro tipos de resultado (`succeeded`, `errored`, `canceled` y `expired`):

| Resultado | Cajón |
|---|---|
| Caducado, cancelado o error del servidor por sobrecarga | Reenviar igual |
| Petición inválida (por ejemplo, una con *fallbacks*, que en un lote da error en esa petición) | Corregir antes de reenviar |
| `succeeded` con `stop_reason` (el campo que dice por qué paró el modelo) `refusal`: una negativa | Otro modelo |
| El extracto, que en nuestro fichero vuelve cortado por `max_tokens` | Partir en trozos |
| `succeeded` terminado bien | Pasa por la decisión del paso dos |

- **Lo que cambia en la práctica** es ese último cajón: en el 19 solo se miraban las cuentas. Ahora, cuatro tickets se registran; el 2304, con un total que no suma, va al reintento con el error; y aparecen dos cajones nuevos que no se reenvían y van a una persona: «falta el dato» (el del albarán) y «conflicto en la fuente» (el mal impreso).
- **El lote de reenvío:** seis peticiones, los tres que se reenvían igual y los tres trozos del extracto, cada uno con su `custom_id` (el del extracto con `-1`, `-2` y `-3`). Solo lo que falló, cada uno con su cambio.
- **La cuenta del plazo.** La tienda se comprometió a registrar todo ticket en 72 horas como mucho (compromiso suyo, del vídeo 19). Allí el peor caso era el intervalo entre lotes, más hasta 24 horas de lote (a las 24 caduca), más otras 24 de reenvío por lote: un lote al día daba 72 justas.
- **La práctica añade un tramo, la cola de revisión.** Si quien revisa pasa una vez al día, un ticket en cola puede esperar 24 horas (cifra nuestra). Con reenvío por lote, lote, reenvío y cola ya ocupan las 72: no queda intervalo. La salida es la del 19: reintentar en síncrono lo que falla, que son minutos. Entonces sale un lote cada 24 horas y el peor caso vuelve a 72.
- **Esa cuenta da por hecho que la cola se vacía cada día.** En el vídeo 25, quien revisaba tenía una hora y le cabían doce documentos. Si la cola crece más de lo que cabe, el compromiso se rompe en la cola, no en el lote. Por eso el último paso importa: decide cuánto trabajo le llega a esa persona.

### 5 · Paso cinco: revisión por confianza

<p><button type="button" class="ir-a" data-t="994">▶ Ir a 16:34</button></p>

- **El método del vídeo 25, con sus datos inventados:** 48 documentos etiquetados a mano de los tres tipos, con la confianza declarada en cada campo. Las cifras enseñan el método; no miden ningún modelo.
- **La precisión, no solo la media.** Aciertan 134 de 144 campos (93 %). Por tipo, la web da 98,6 % y el escaneado 85,7 %. Cruzando tipo y campo, el envío de los escaneados acierta 9 de 14: la media tapaba justo el tramo que va mal.
- **La confianza, calibrada.** Lo que declara el modelo no es una probabilidad hasta que la comparas con tus etiquetas. El 25 la calibra por tramos y saca un umbral por campo con un objetivo de acierto del 95 % (decisión nuestra): 0,80 para las líneas, 0,95 para el envío y 0,70 para el total. El envío de los escaneados no llega ni por encima de su umbral: ese segmento no se automatiza.
- **El reparto usa esos umbrales tal cual.** Para cada ticket que pasa la comprobación, mira la confianza de cada campo contra su umbral y si su tipo y campo están entre los que no se automatizan. El tipo no lo dice el modelo: lo sabe quien recibe el documento, por el canal por el que llegó.
- **El reparto de la noche:**

| Destino | Tickets |
|---|---|
| Registro (3) | El 2291, el del vale regalo y el 2304 (en el intento 2, tras el reintento) |
| Cola (4) | El escaneado (su envío es del segmento sin validar, aunque pase los umbrales); el correo (confianza en las líneas 0,72, por debajo de 0,80); el del albarán y el mal impreso, cada uno con su motivo |

- **La cola, por lo que hay en juego** (regla del 25: el importe, y el doble si el documento se contradice): primero el mal impreso (72,50 €), después el del albarán (67,80 €), luego el correo y el escaneado.
- **La otra mitad de la revisión:** lo que pasa sin revisar también se mira, con una muestra estratificada de unos pocos documentos de cada tipo. Es la que descubre lo que nadie esperaba, como un envío a 0 colado en el ticket del albarán. Lo que encuentre vuelve al conjunto etiquetado para recalcular los umbrales.
- **Un límite:** si quisieras que cada valor llevara la cita del trozo de documento de donde sale, las citas de la API no se combinan con la salida estructurada (error 400); la documentación remite a otra forma, vista en el vídeo 25. Aquí la procedencia es el `custom_id`: cada dato apunta a su ticket.
- **La comprobación del paso,** la que pide el ejercicio: que la precisión sea pareja por tipo y por campo. Con nuestros datos no lo es, y el reparto lo respeta: ningún envío escaneado se registra sin que lo mire alguien. Con documentos reales, repítelo con tus etiquetas antes de dejar que nada se registre solo.

### 6 · Repaso y práctica

<p><button type="button" class="ir-a" data-t="1200">▶ Ir a 20:00</button></p>

- **Cuatro ideas:**
  - Un esquema garantiza la forma, no el sentido: lo que puede faltar, anulable; las cuentas, en tu código.
  - Reintentar arregla la forma y las cuentas, nunca un dato que no está ni un ticket mal impreso.
  - Los ejemplos enseñan a encontrar un dato que está con otra forma, y se comprueban como cualquier dato.
  - El plazo se cuenta entero: la cola de revisión también es tiempo.
- **Tres preguntas para comprobar que lo tienes:**
  1. Juntas dos esquemas en una petición y cada uno, por separado, cumple los límites. ¿Basta con eso?
  2. Un ticket del lote sale bien de forma y de cuentas, pero el envío vale cero y el documento decía «portes según albarán». ¿Qué paso de la canalización lo puede descubrir?
  3. Tu compromiso es de 48 horas y la cola se revisa una vez al día. ¿Puedes reenviar por lote?
- **Práctica:** coge un tipo de documento tuyo que llegue con dos formas distintas. Escribe el esquema con lo que puede faltar como anulable y cuenta sus opcionales y uniones. Escribe a mano tres extracciones que fallen de maneras distintas y haz que tu canalización diga cuál reintenta y cuál aparta. Etiqueta veinte documentos para ver si la precisión es pareja por forma y por campo.
- **Próximo vídeo:** la práctica 4, la investigación de las devoluciones de la tienda con varios agentes, diseñada y depurada de punta a punta.

## Código y comandos

El código de la demo, para copiarlo. Lo que llama a la API no se ha ejecutado contra Claude.

### El esquema unido: la confianza como objeto aparte

```python
# Un objeto aparte, al lado de los datos: los campos del 17 y del 18 no cambian de forma.
CONFIANZA = {
    "type": "object",
    "description": "De 0 a 1, lo seguro que estás de cada valor en este documento",
    "properties": {c: {"type": "number", "description": QUE_ES[c]} for c in CAMPOS},
    "required": CAMPOS,
    "additionalProperties": False,
}  # sin minimum ni maximum: la salida estructurada no los admite

ESQUEMA = copy.deepcopy(ESQUEMA_18)
ESQUEMA["properties"]["confianza"] = CONFIANZA
ESQUEMA["required"].append("confianza")

HERRAMIENTA = {
    "name": "registrar_ticket",
    "description": (
        "Registra los datos de un ticket de compra de la tienda: número, fecha, líneas, "
        "importes, forma de pago y lo seguro que estás de cada valor. "
        "No inventes datos que el documento no traiga: pon null donde se pueda."
    ),
    "strict": True,
    "input_schema": ESQUEMA,
}


def confianzas_validas(ticket: dict) -> list[str]:
    """Del extraer.py del 25: el esquema no limita el rango, lo comprobamos aquí."""
    errores = []
    for campo in CAMPOS:
        c = ticket["confianza"][campo]
        if not 0 <= c <= 1:
            errores.append(f"confianza.{campo}: {c} está fuera de 0 a 1")
    return errores
```

`CAMPOS` son `articulos`, `envio` y `total`, los que calibra el vídeo 25.

### Decidir: reintentar o apartar

Sin API: separa lo que un reintento puede arreglar (forma y cuentas) de lo que no (falta el dato, conflicto en la fuente).

```python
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

### La canalización: el bucle con tope y el reparto por confianza

```python
TOPE = 3  # intentos en total. La cifra es nuestra: la documentación pide limitarlos

def procesar(documento: str, tipo: str, extraer=con_formato, primera=None) -> dict:
    """primera: una extracción ya hecha (la del lote, o una escrita a mano)."""
    fallos = []  # la clase de cada intento que falló y se reintentó
    try:
        respuesta = primera if primera is not None else extraer(INSTRUCCION + documento)
        for intento in range(1, TOPE + 1):
            juicio = juzgar(respuesta)
            fin = {"intentos": intento, "fallos": fallos, "importe": importe(respuesta)}
            if juicio["accion"] == "aceptar":
                return {**repartir(json.loads(respuesta), tipo), **fin}
            if juicio["accion"] != "reintentar":  # falta el dato o conflicto en la fuente
                return {"destino": "cola", "motivo": juicio["accion"], **fin,
                        "errores": juicio["errores"]}
            fallos.append(juicio["clase"])
            if intento < TOPE:
                reintento = mensaje_de_reintento(documento, respuesta, juicio["errores"])
                respuesta = extraer(reintento)
    except NoSirve as error:
        return {"destino": "cola", "motivo": f"no sirve: {error}", "fallos": fallos,
                "importe": 0.0}
    return {"destino": "cola", "motivo": f"sin arreglar en {TOPE} intentos", **fin,
            "errores": juicio["errores"]}


def repartir(ticket: dict, tipo: str) -> dict:
    campos = que_revisar({"tipo": tipo, "confianza": ticket["confianza"]},
                         UMBRALES, SIN_VALIDAR)
    if campos:
        return {"destino": "cola", "motivo": "campos: " + ", ".join(campos)}
    return {"destino": "registro"}
```

- `juzgar`: la decisión de arriba, más la comprobación de las confianzas y la clase del fallo (forma o cuentas).
- `mensaje_de_reintento`: una petición nueva con el documento, la extracción que falló y sus errores.
- `UMBRALES` y `SIN_VALIDAR`: salen de calibrar el conjunto etiquetado del vídeo 25.

### Los ejemplos, en el prompt de sistema

Cada ejemplo lleva el documento, la extracción buena y su frase de por qué; ninguno lleva confianza.

```python
def bloque_ejemplos() -> str:
    partes = ["<examples>"]
    for documento, extraccion, por_que in EJEMPLOS:
        datos = json.dumps(extraccion, ensure_ascii=False)
        partes.append(f"<example>\n<documento>\n{documento}</documento>\n"
                      f"<extraccion>{datos}</extraccion>\nPor qué: {por_que}\n</example>")
    partes.append("</examples>")
    partes.append("En los ejemplos no va la confianza: dila tú en cada documento, "
                  "según lo que veas en él. Los ejemplos son ilustrativos.")
    return "\n".join(partes)
```

### Los cajones del lote

Cada resultado del lote va a un cajón según su tipo y su `stop_reason`; los que terminaron bien pasan por `decidir()`.

```python
def cajon(r: MessageBatchIndividualResponse) -> str:
    resultado = r.result
    if resultado.type == "errored":
        # El tipo del error va dentro de otro objeto error: result.error.error.type
        if resultado.error.error.type == "invalid_request_error":
            return "corregir"  # la petición está mal: reenviada igual, fallaría igual
        return "reenviar igual"  # error del servidor
    if resultado.type in ("expired", "canceled"):
        return "reenviar igual"  # no llegó al modelo
    mensaje = resultado.message  # succeeded: el mensaje se creó, falta ver por qué paró
    if mensaje.stop_reason in ("max_tokens", "model_context_window_exceeded"):
        return "partir"  # cortado: el JSON está a medias
    if mensaje.stop_reason == "refusal":
        return "otro modelo"
    if mensaje.stop_reason != "end_turn":
        return "revisar"  # pause_turn y lo demás: no es un JSON terminado
    texto = "".join(b.text for b in mensaje.content if b.type == "text")
    accion = decidir(texto)["accion"]
    if accion == "aceptar":
        return "registrar"  # y de ahí, al reparto por confianza (canalizacion.py)
    if accion == "reintentar":
        return "reintento del 18"  # forma o cuentas: se arregla con el error delante
    return accion  # «falta el dato» o «conflicto en la fuente»: a una persona
```

## Fuentes

- API, [Structured outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs): límites de complejidad del esquema, lo que JSON Schema no admite, mayúsculas del `enum`, cómo transforma el esquema el SDK y compatibilidad con otras funciones.
- API, [Strict tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/strict-tool-use): qué garantiza `strict`.
- API, [Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing): límites de un lote, cómo leer los resultados, buenas prácticas y el orden no garantizado.
- API, [Refusals and fallback](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback): el razonamiento en los ejemplos y las negativas dentro de un lote.
- API, [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices): cómo usar ejemplos.
- Vídeos relacionados del curso: 16 (ejemplos), 17 (el esquema y `tool_choice`), 18 (validar y reintentar), 19 (lotes y plazo) y 25 (precisión por segmento, confianza calibrada y muestra estratificada).

## Transcripción

<details>
<summary>Ver la transcripción de la locución</summary>

Texto de la locución tal como se dice en el vídeo (los nombres de fichero y de campo se leen en voz alta: «punto md» es <code>.md</code>).

**1 · Paso uno: un esquema que no inventa**

Este vídeo es una práctica. No hay nada nuevo que aprender: todo lo que vas a ver se explicó antes en la serie. Hoy construimos de punta a punta el tercer ejercicio que propone la guía de la certificación para prepararse: convertir documentos sin estructura en datos fiables, y saber en cada paso qué está garantizado y qué no.

El caso es el de la tienda. Cada noche llegan tickets de la web, tickets de la tienda física escaneados y correos de clientes que cuentan su compra, y hay que registrarlos en la base de datos. El recorrido es una cinta con cinco tramos, y cada uno viene de un vídeo: el esquema, del diecisiete; la comprobación y el reintento, del dieciocho; los ejemplos, del dieciséis; el lote, del diecinueve; y la revisión humana, del veinticinco.

La demo es el proyecto entero, y se ejecuta sola. Las piezas están copiadas de esos vídeos, sin tocar los originales, y cada fichero dice en su primera línea de dónde sale y si cambia algo. Lo que llama a la API no se ha ejecutado contra Claude. Lo que corre en local sí, y de ahí salen todas las cifras que vas a oír. Las extracciones y los resultados que se ven están escritos a mano por nosotros.

Primer paso: la herramienta de extracción y su esquema. Es el del vídeo diecisiete, con la herramienta registrar ticket marcada como strict, ampliado en el dieciocho. Solo repasamos sus decisiones. Obligatorio lo que todo ticket trae: el número, las líneas, el subtotal y el total. Anulable lo que puede faltar: la fecha, el envío y el detalle de la forma de pago. Anulable quiere decir que el campo siempre llega, pero puede valer null. Y un solo campo opcional, el cupón.

La forma de pago es una lista cerrada, un enum, con dos salidas. Otro, para la que el ticket dice y no está en la lista, con su texto en un campo de detalle. Y no consta, para la que el ticket no dice. El ticket pagado con vale regalo sale como otro, con vale regalo escrito en el detalle. Sin el valor otro, el modelo tendría que meterlo a la fuerza en una forma de pago que no es.

Lo nuevo de la práctica es juntar esquemas. El vídeo veinticinco pedía al modelo una confianza por campo, y aquí tiene que viajar en la misma petición. La pusimos como un objeto aparte, al lado de los datos, con tres números: la confianza en las líneas, en el envío y en el total, que son los tres campos que el veinticinco calibra. Así los campos del diecisiete y del dieciocho no cambian de forma, y todas sus comprobaciones siguen valiendo.

Antes de usarlo, hay que comprobar que cabe. A noviembre de dos mil veintiséis, la documentación de las salidas estructuradas pone tres límites por petición: veinte herramientas con strict, veinticuatro parámetros opcionales y dieciséis con tipos unión, que es como cuenta un campo anulable. Se suman entre todos los esquemas estrictos de la petición. Nuestro esquema unido tiene una herramienta, un opcional y cuatro uniones. Cabe con holgura.

Pero esos tres números no son todo. La misma página avisa de que hay límites internos sobre el tamaño de la gramática en que se compila el esquema, y de que los opcionales, las uniones y los objetos anidados se combinan entre sí. Si te pasas, la API responde con un error cuatrocientos que dice que el esquema es demasiado complejo. Eso no se puede contar en local: solo se ve al enviarlo. Por eso la confianza va en un único objeto plano, y no envolviendo cada campo en otro.

Otra cosa que el esquema no hace: limitar un número. La salida estructurada no admite mínimos ni máximos, así que la confianza podría llegar como uno coma cinco. Lo comprobamos en el código, y si se sale de cero a uno, cuenta como error de forma y se reintenta. Si usas Pydantic con messages parse, como en el dieciocho, el SDK quita esos límites del esquema que envía, los apunta en la descripción del campo y los comprueba al leer la respuesta.

Una advertencia del vídeo diecisiete que aquí pesa. Con los modelos actuales, forzar la herramienta con tool choice en any o en tool da un error cuatrocientos, también en los lotes. Así que la petición no lleva tool choice: queda en auto, y auto no garantiza la llamada. Strict garantiza que, si el modelo llama a la herramienta, sus datos cumplen el esquema. Que la llame lo compruebas tú, y si no llega el bloque, se vuelve a pedir.

Por eso la canalización usa para el día a día la otra vía de hoy: la salida estructurada, con output config format y el mismo esquema. Las dos vías están en la demo y se cambian una por otra. Elegimos esta porque es la que va en el lote, y en un lote, que el modelo no llamara a la herramienta significaría esperar a otro lote para volver a pedirlo.

Ahora la comprobación del paso uno: con un documento al que le falta un dato, el modelo tiene que devolver null, no inventarlo. El ticket dos mil trescientos cuatro no trae fecha. Lo que esperamos es fecha null, con el resto en su sitio. En local comprobamos la otra mitad: esa extracción cumple el esquema unido. Y si la fecha fuera obligatoria y sin null, la misma extracción no lo cumpliría: el esquema obligaría a poner una fecha, y la única forma sería inventarla.

Lo que no se puede comprobar sin ejecutar es si el modelo pone null de verdad. Eso se mira en la salida, documento a documento, con los que tienen huecos: el de sin fecha, y el de portes según albarán, que viene en el paso dos. Si en alguno aparece una fecha o un envío que el documento no trae, el esquema ya hizo su parte. Lo que falla es el prompt, y ahí entran los ejemplos del paso tres.

Y un detalle de la documentación que toca al enum. La salida estructurada no garantiza las mayúsculas de sus valores: puede llegar Tarjeta con mayúscula aunque la lista diga tarjeta. La documentación pide compararlos sin distinguir mayúsculas. Nuestra comprobación, la del diecisiete, sí las distingue, así que un Tarjeta iría a reintentar. Funciona, pero gasta una llamada para nada. Es mejor normalizarlo antes de comprobar.

**2 · Paso dos: validar y reintentar**

Segundo paso: el bucle de validación y reintento del vídeo dieciocho. Recuerda la idea: el esquema garantiza la forma, no el sentido. Un JSON puede cumplirlo y traer el subtotal en el sitio del envío. Así que después de extraer, el programa comprueba las cuentas y decide: aceptar, reintentar, o apartar el documento porque un reintento no lo arreglaría.

El reintento es una petición nueva con tres piezas: el documento original, la extracción que falló y los errores concretos que encontró la comprobación. No es seguir la conversación: es empezar otra con todo delante. Y tiene tope: tres intentos en total. Esa cifra es nuestra; lo importante es que exista, para que el bucle termine siempre.

En la práctica, el reintento usa la misma petición que todo lo demás: el mismo esquema y el mismo prompt de sistema, con los ejemplos. En el diecinueve había una sola función para la muestra y para el lote; aquí sirve también para la extracción síncrona y para el reintento. Si no, el reintento estaría probando un prompt distinto del que va en el lote.

Ahora la comprobación, con extracciones escritas a mano que pasan por la canalización. El ticket dos mil doscientos noventa y uno, con el subtotal y el envío cambiados de sitio: las cuentas no salen, vuelve con el error, y el segundo intento sale bien. Se registra en el intento dos. Lo mismo con una respuesta envuelta en un bloque de código, que no se deja leer, y con una confianza de uno coma cinco: las dos son de forma, y las dos se arreglan en el segundo intento.

Y el tope. Si el modelo devolviera tres veces seguidas el total con dos cifras bailadas, al tercer intento la canalización deja de insistir y manda el ticket a la cola de revisión, con el motivo sin arreglar en tres intentos. Ese caso también está escrito a mano. Sirve para ver que el bucle acaba aunque el error no se arregle.

Luego están los que no se reintentan. El ticket dos mil trescientos treinta y seis dice portes según albarán: el importe del envío está en otro documento que el modelo no tiene. Lo honrado es envío null, y la canalización lo manda a la cola con el motivo falta el dato, en el primer intento. Un reintento no traería un dato que no está en el documento.

El dos mil trescientos cuarenta y dos está mal impreso: sus líneas suman treinta con cuarenta y el subtotal dice treinta y uno con cuarenta. Lo que esperamos es que el modelo lo copie tal cual y lo marque en el campo conflicto en el ticket. Tampoco se reintenta: el error está en la fuente, y un reintento solo podría cambiar un número que estaba bien copiado. Va a la cola con su motivo.

El ejercicio pide además llevar la cuenta de qué se arregla reintentando. La canalización apunta la clase de cada fallo, y el ensayo los suma. Los de forma, dos de dos arreglados. Los de cuentas, uno de dos, porque el otro es el que agota el tope. Y los de falta el dato y conflicto en la fuente, ninguno, porque no se reintentan. Con documentos de verdad, esa cuenta te dice dónde se gastan llamadas que no arreglan nada.

Y un riesgo que conviene tener delante. Si en el ticket del albarán el modelo pusiera el envío a cero en vez de null, las cuentas saldrían y la comprobación lo aceptaría. Ninguna regla de sumas lo ve. Lo que lo frena es el diseño del paso uno, que deja decir null. Y lo que lo descubriría es el paso cinco, que mide el acierto campo a campo.

Si prefieres no escribir tú la validación, el dieciocho enseñó la pieza que viene hecha. En el SDK de Python, messages parse con un modelo de Pydantic valida la respuesta, y si no pasa, lanza el error que tú le devuelves al modelo. En la demo está, con la confianza añadida al modelo. Cubre la forma y lo que escribas como validador, nada más: decidir cuándo no se reintenta sigue siendo cosa tuya.

**3 · Paso tres: ejemplos para cada forma**

Tercer paso: los ejemplos. Aquí el problema es el contrario que en el paso uno. Allí el dato faltaba y había que dejar decir null. Aquí el dato está, pero con otra forma, y si el modelo no lo encuentra, sale vacío o mal. Un ticket web viene ordenado. Uno escaneado trae las cifras descolocadas. Y un correo cuenta la compra en prosa, con el número del ticket abajo, en el texto citado.

La técnica es la del vídeo dieciséis: los ejemplos dentro de una etiqueta examples, cada uno en su etiqueta example, con el documento, la extracción buena y una frase de por qué. Hay tres, uno por cada forma de documento. A noviembre de dos mil veintiséis, la guía de prompts de la documentación aconseja de tres a cinco, que se parezcan a tu caso y que sean variados, para que el modelo no se quede con un patrón que no querías enseñarle.

Lo que enseña cada ejemplo cabe en su frase de por qué. El ticket web: cada cifra se copia tal como viene. El escaneado: las cifras de cada línea van debajo de su nombre, y una letra o entre cifras es un cero. El correo: el número está en el texto citado, las cifras dichas con palabras se escriben en número, y la fecha del correo no es la de la compra, así que la fecha va a null.

Fíjate en lo que no lleva ningún ejemplo. No hay razonamiento escrito en etiquetas de pensamiento, ni un campo de razonamiento en la salida: la documentación avisa de que eso puede provocar una negativa. Lo que sí se puede pedir es una explicación breve, y eso es la frase de por qué. Y los ejemplos no traen confianza: no queremos darle al modelo una cifra que copiar. La confianza la dice él, documento a documento.

Antes de usar los ejemplos, se comprueban como cualquier dato, porque un ejemplo con las cuentas mal enseñaría a equivocarse. El ensayo pasa los tres por el esquema del dieciocho y por las sumas, y los tres cumplen y cuadran. Y comprueba que ninguno de los documentos de prueba está entre los ejemplos. Si lo estuviera, la prueba solo mediría si el modelo sabe copiar.

La comprobación del paso es comparar. Hay tres documentos de prueba, uno por forma: el ticket web sin fecha, un escaneado nuevo y un correo nuevo. Cada uno se extrae dos veces con la misma petición, cambiando solo si el prompt de sistema lleva los ejemplos. Y se mira qué campos no coinciden con lo esperado: el número, la fecha, cuántas líneas, el envío, el total y la forma de pago.

Esa comparación llama a la API y no se ha ejecutado contra Claude, así que no te puedo decir cuántos campos fallan. Lo que esperamos es dónde se nota: en el correo, el número que está en el texto citado y la fecha, que tiene que quedar a null aunque haya una fecha a la vista; y en el escaneado, las cifras con letras o. Si con los ejemplos no mejora, los ejemplos no están enseñando lo que crees, y se cambian.

Y los ejemplos pesan. Con ellos, el prompt de sistema pasa de unos doscientos cincuenta caracteres a casi tres mil, y va en cada petición. El lote de la noche pesa tres coma seis megas sin los ejemplos y seis coma nueve con ellos. Sigue muy lejos del tope de doscientos cincuenta y seis megas por lote, pero es una cuenta que conviene hacer antes de añadir más ejemplos.

**4 · Paso cuatro: la noche del lote**

Cuarto paso: el volumen. Los tickets de un día no los espera nadie en el momento, así que van en lote, como en el vídeo diecinueve. Esa noche hay mil doscientos tickets y el extracto anual de un cliente empresa: mil doscientas una peticiones, cada una con su custom ID, que es el número del ticket. Entre ellos van los casos difíciles de la práctica: el del albarán, el mal impreso, el escaneado y el correo de prueba.

Antes de lanzarlo, la muestra del diecinueve: veinte tickets en síncrono con la misma petición del lote. La documentación aconseja probar la forma de la petición con la API de mensajes antes de lanzar el lote, para no encontrarte errores de validación. En la práctica, la muestra juzga cada respuesta con la misma decisión del paso dos, así que un envío a null sale como falta el dato, y no como algo que no se deja leer.

Por la mañana llegan los resultados. Para enseñarlos hay un fichero escrito por nosotros, no por la API, con trece líneas, cada una validada con el tipo que usa el SDK para leer los resultados. Vienen desordenadas, porque la documentación avisa de que el orden no está garantizado. Por eso cada decisión sale del custom ID, que te lleva de vuelta al documento original.

Los cajones son los del diecinueve, con sus cuatro tipos de resultado: succeeded, errored, canceled y expired. El caducado, el cancelado y el error del servidor por sobrecarga se reenvían igual. La petición inválida, por ejemplo una que llevaba fallbacks, que en un lote da error en esa petición, se corrige antes. Una negativa llega como succeeded con stop reason refusal, y va a otro modelo. Y el extracto, que en nuestro fichero vuelve cortado por max tokens, se parte en trozos.

Lo que cambia en la práctica es el cajón de los succeeded que terminaron bien. En el diecinueve, ahí solo se miraban las cuentas. Ahora pasan por la misma decisión del paso dos. Cuatro tickets se registran. El dos mil trescientos cuatro, con un total que no suma, va al reintento con el error. Y aparecen dos cajones nuevos: falta el dato, para el del albarán, y conflicto en la fuente, para el mal impreso. Esos dos no se reenvían: van a una persona.

El lote de reenvío sale de seis peticiones: los tres que se reenvían igual y los tres trozos del extracto, cada trozo con su propio custom ID, el del extracto con guion uno, guion dos y guion tres. Solo lo que falló, y cada uno con el cambio que le toca. El resto de la noche ya tiene destino.

Falta la cuenta del plazo. La tienda se comprometió a registrar todo ticket en setenta y dos horas como mucho; el compromiso es suyo, del vídeo diecinueve. Allí la cuenta era el intervalo entre lotes, más hasta veinticuatro horas de lote, porque a las veinticuatro caduca, más otras veinticuatro de reenvío por lote. Daba un lote al día, con el peor caso en setenta y dos justas.

Pero la práctica tiene un tramo más: la cola de revisión. Si quien revisa pasa una vez al día, un ticket que entra en la cola puede esperar veinticuatro horas; esa cifra es nuestra. Con el reenvío por lote, el lote, el reenvío y la cola ya ocupan las setenta y dos horas: no queda ni un minuto de intervalo. La salida es la del diecinueve: lo que falla se reintenta en síncrono, que son minutos. Entonces sale un lote cada veinticuatro horas, y el peor caso vuelve a setenta y dos.

Y mira lo que esa cuenta da por hecho: que la cola se vacía cada día. En el vídeo veinticinco, quien revisaba tenía una hora y le cabían doce documentos; lo que no cabía esperaba a mañana. Si la cola crece más de lo que cabe, el compromiso se rompe en la cola, no en el lote. Por eso el último paso importa tanto: decide cuánto trabajo le llega a esa persona.

**5 · Paso cinco: revisión por confianza**

Quinto paso: qué se registra solo y qué mira una persona. Es el método del vídeo veinticinco, con sus datos, que están inventados por nosotros: cuarenta y ocho documentos etiquetados a mano, de los tres tipos, con la confianza que declaró el modelo en cada campo. Las cifras que vas a oír enseñan el método. No miden ningún modelo.

Primero, la precisión, y no solo la media. En el conjunto aciertan ciento treinta y cuatro campos de ciento cuarenta y cuatro: un noventa y tres por ciento. Parece bien. Pero por tipo, la web da noventa y ocho coma seis, y el escaneado, ochenta y cinco coma siete. Y si cruzas tipo y campo, el envío de los escaneados acierta nueve de catorce. La media tapaba justo el tramo que va mal.

Después, la confianza. Lo que declara el modelo no es una probabilidad hasta que la comparas con tus etiquetas. El veinticinco la calibra por tramos y saca un umbral por campo, con un objetivo de acierto del noventa y cinco por ciento que es decisión nuestra: cero coma ocho para las líneas, cero coma noventa y cinco para el envío y cero coma siete para el total. Y el envío de los escaneados no llega al objetivo ni por encima de su umbral: ese segmento no se automatiza.

La canalización usa esos umbrales tal cual. Para cada ticket que pasa la comprobación, mira la confianza de cada campo contra el umbral de su campo, y mira si su tipo y su campo están entre los que no se automatizan. El tipo no lo dice el modelo: lo sabe quien recibe el documento, por el canal por el que llegó. La calibración y este reparto son método nuestro, del vídeo veinticinco.

Y el reparto de la noche. Al registro van tres: el dos mil doscientos noventa y uno, el del vale regalo, y el dos mil trescientos cuatro, que entra en el segundo intento, después del reintento con el error. A la cola van cuatro. El escaneado, aunque su confianza pasa los umbrales, porque su envío es del segmento sin validar. El correo, porque su confianza en las líneas, cero coma setenta y dos, no llega al cero coma ocho. Y el del albarán y el mal impreso, cada uno con su motivo.

La cola se ordena por lo que hay en juego, con la regla del veinticinco: el importe del ticket, y el doble si el documento se contradice. Primero el mal impreso, con setenta y dos con cincuenta; después el del albarán, con sesenta y siete con ochenta; luego el correo y el escaneado. Quien revisa empieza por donde un error pesa más.

Falta la otra mitad de la revisión. Lo que pasa sin revisar también se mira, con una muestra estratificada, unos pocos documentos de cada tipo, como en el veinticinco. Esa muestra es la que descubre los errores que nadie esperaba, como un envío a cero colado en el ticket del albarán. Y lo que encuentre vuelve al conjunto etiquetado, para recalcular los umbrales.

Un límite, para que no te sorprenda. Si quisieras que cada valor llevara la cita del trozo del documento de donde sale, las citas de la API no se combinan con la salida estructurada: la documentación dice que la petición da un error cuatrocientos, y remite a otra forma de hacerlo, que vimos en el vídeo veinticinco. En esta práctica, la procedencia es el custom ID: cada dato apunta a su ticket.

La comprobación de este paso es la que pide el ejercicio: mirar que la precisión sea pareja por tipo de documento y por campo. Con nuestros datos no lo es, y el reparto lo respeta: ningún envío escaneado se registra sin que lo mire alguien. Cuando la canalización trabaje con documentos de verdad, esto es lo que hay que repetir con tus etiquetas, antes de dejar que nada se registre solo.

**6 · Repaso y práctica**

Cuatro ideas para llevarte. Un esquema garantiza la forma, no el sentido: lo que puede faltar, anulable, y las cuentas, en tu código. Reintentar arregla la forma y las cuentas, nunca un dato que no está ni un ticket mal impreso. Los ejemplos enseñan a encontrar un dato que está con otra forma, y se comprueban como cualquier dato. Y el plazo se cuenta entero: la cola de revisión también es tiempo.

Tres preguntas para comprobar que lo tienes. Una: juntas dos esquemas en una petición y cada uno, por separado, cumple los límites; ¿basta con eso? Dos: un ticket del lote sale bien de forma y de cuentas, pero el envío vale cero y el documento decía portes según albarán; ¿qué paso de la canalización lo puede descubrir? Tres: tu compromiso es de cuarenta y ocho horas y la cola se revisa una vez al día; ¿puedes reenviar por lote?

La práctica. Coge un tipo de documento tuyo que llegue con dos formas distintas. Escribe el esquema con lo que puede faltar como anulable, y cuenta sus opcionales y sus uniones. Escribe a mano tres extracciones que fallen de maneras distintas y haz que tu canalización diga cuál reintenta y cuál aparta. Y etiqueta veinte documentos para ver si la precisión es pareja por forma y por campo.

En el vídeo veintinueve, la práctica cuatro: la investigación de las devoluciones de la tienda con varios agentes, diseñada y depurada de punta a punta.

</details>

