---
title: "Vídeo 19 · Lotes"
description: "Cuándo mandar el trabajo en un lote a mitad de precio y cuándo no: montar el lote con custom_id que sirvan para algo, probar una muestra antes, reenviar solo lo que falló y calcular cada cuánto enviar."
ruta: "claude-certified-architect"
orden: 19
duracion: "17 min"
video: "19-lotes.mp4"
subtitulos: "/subtitulos/claude-certified-architect/19-lotes.es.vtt"
---

Cuándo mandar el trabajo en un lote a mitad de precio y cuándo no: montar el lote con custom_id que sirvan para algo, probar una muestra antes, reenviar solo lo que falló y calcular cada cuánto enviar.

<p class="guia__nota">Dura 17 min. Los títulos de cada capítulo saltan a ese punto del vídeo.</p>

> **Sobre la demo:** no se ha creado ningún lote ni se ha hecho ninguna llamada a Claude. Lo que se ejecuta en el vídeo corre en local: construir y comprobar las peticiones, clasificar resultados y calcular el intervalo. El fichero de resultados está escrito por nosotros, con un caso de cada tipo; no es una salida de la API.

## Resumen por capítulos

### 1 · Quién espera la respuesta

<p><button type="button" class="ir-a" data-t="18">▶ Ir a 0:18</button></p>

- Hasta ahora, una llamada por ticket y la respuesta en unos segundos. Pero la tienda recibe más de mil tickets al día por correo. ¿Hace falta registrar cada uno en el momento?
- **La pregunta que decide: ¿quién está esperando la respuesta?** El cliente del chat que pregunta por una devolución está mirando la pantalla. El revisor del vídeo 16 bloquea la fusión de un cambio mientras no responde. Los tickets del día, en cambio, basta con que estén en la base de datos mañana.
- **Message Batches API:** para el trabajo que puede esperar. Mandas muchas peticiones de una vez, se procesan por su cuenta y recoges los resultados más tarde.
- **Lo que ganas:** a noviembre de 2026, todo el uso de un lote se cobra al **50 %** del precio normal, lo que entra y lo que sale. Con la misma extracción y los mismos parámetros, solo por cambiar de carril.
- **Lo que pierdes: la prisa.** La mayoría de los lotes termina en menos de una hora, pero uno puede tardar hasta **24 horas**, y lo que no ha terminado entonces caduca. No hay latencia garantizada: las 24 horas no son una promesa de terminar, sino el momento en que lo pendiente se da por perdido.
- **La regla no es el volumen, es la latencia que necesita el flujo:**

| Síncrono (bloquea a alguien) | Lote (nadie espera) |
|---|---|
| La comprobación antes de fusionar, aunque sean dos ficheros | El registro nocturno de tickets, aunque sean miles |
| La respuesta al cliente del chat | El informe semanal de devoluciones, una auditoría, los tests nocturnos |

### 2 · La anatomía de un lote

<p><button type="button" class="ir-a" data-t="160">▶ Ir a 2:40</button></p>

- **Un lote es una lista de peticiones**, y cada una tiene dos partes: un identificador que pones tú (`custom_id`) y los `params`, que son exactamente los parámetros de una llamada normal (modelo, máximo de tokens, mensajes, salida estructurada). Nada nuevo que aprender.
- **Una sola función construye los `params`**, y la usan la llamada síncrona y el lote. La misma petición en los dos carriles; en el capítulo 4 se ve por qué importa.
- **El `custom_id` empareja cada resultado con su petición.** Los resultados no vuelven en el orden de envío, y la documentación pide usar el `custom_id` para emparejarlos. Por eso tiene que significar algo: el nuestro es el número del ticket.
- **Sus reglas:** obligatorio, único dentro del lote, de 1 a 64 caracteres, solo letras, números, guion y guion bajo. `T-2291` cumple; uno con espacios o con una barra, no. La demo comprueba el patrón al construir cada petición y que ninguno se repita al construir el lote.
- **Qué vale en un lote:** casi todo lo de una llamada normal (imágenes, herramientas, prompt de sistema, razonamiento, salidas estructuradas). **Qué no:** respuesta en *streaming* (que llegue a trozos mientras se genera), el modo rápido, `fallbacks` (un parámetro en beta que en síncrono reintenta las negativas con otro modelo) ni un máximo de cero tokens. Si una petición lleva alguno, da un error de validación.
- **El ciclo:**
  1. `batches.create` con la lista de peticiones. Responde enseguida con el identificador del lote y `processing_status` en `in_progress`. Topes: 100 000 peticiones o 256 MB por lote, lo que llegue antes. La demo: 1201 peticiones y unos 2,3 MB.
  2. `batches.retrieve` para preguntar por él (la demo, cada minuto). `processing_status` pasa a `ended` cuando terminan todas; `request_counts` dice cuántas siguen procesándose.
  3. `batches.results` para leerlo: una línea por petición, con su `custom_id` y su resultado. Se guardan **29 días** desde la creación del lote; después lo ves, pero no puedes descargarlos.
- **Un lote enviado no se puede modificar.** Si te equivocas, lo cancelas y mandas otro; la cancelación puede tardar en hacerse efectiva.
- **Salida estructurada, no herramienta-molde.** De las dos formas de sacar un JSON del vídeo 17, aquí va la salida estructurada, con el mismo esquema del ticket; la documentación dice que funciona con lotes. Con la herramienta y `tool_choice` en `auto`, nada garantiza que el modelo la llame, y volver a pedirlo sería otro lote, quizá otro día. Además, con los modelos más recientes, forzar la herramienta con `tool_choice` da error, también en lotes.

### 3 · Herramientas dentro de un lote

<p><button type="button" class="ir-a" data-t="366">▶ Ir a 6:06</button></p>

- **La guía de la certificación dice** que dentro de una petición de un lote no se puede ejecutar una herramienta y devolverle el resultado al modelo: no hay herramientas de varios turnos.
- **Por qué:** cada petición devuelve un mensaje y ya está. En el bucle del vídeo 1, el modelo pide una herramienta, tu programa la ejecuta y le devuelve el resultado en la siguiente llamada. En un lote no hay nadie a mitad de la petición. Si la respuesta es un `tool_use` (el bloque con que el modelo pide una herramienta), la petición termina ahí.
- **Un caso de la tienda:** comprobar el precio de un ticket contra el pedido con `buscar_pedido` (la herramienta del vídeo 1). Dos salidas: hacer la consulta antes, en tu programa, y poner el resultado en el prompt; o dejarla para después del lote.
- **El matiz, a noviembre de 2026:** las **herramientas de servidor** (búsqueda web, lectura de páginas, ejecución de código y otras) sí funcionan dentro de un lote. Las ejecuta el propio servidor de Anthropic y dan las mismas vueltas que en síncrono, incluso más, antes de devolver un `pause_turn`.
- Si vuelve un `pause_turn`, el turno no ha terminado: lo continúas en otra petición, de lote o síncrona. Y una conversación de varios turnos sí puedes mandarla como historial de entrada.
- **La frase exacta:** las herramientas del servidor dan sus vueltas dentro del lote; las tuyas no se pueden ejecutar a mitad de una petición.

### 4 · Una muestra antes del lote

<p><button type="button" class="ir-a" data-t="469">▶ Ir a 7:49</button></p>

- **Los errores de forma llegan tarde.** La API valida los `params` de cada petición de forma asíncrona, y los errores llegan cuando ha terminado el lote entero. Si la petición está mal, te enteras por la mañana, con 1200 errores y un día perdido.
- **Prueba antes la forma con una llamada normal.** Lo recomienda la documentación: una llamada síncrona con los mismos `params` te dice en el acto si algo sobra o falta. Por eso los `params` salen de una sola función: lo que pruebas es exactamente lo que va al lote.
- **Y la calidad, con una muestra.** La guía de la certificación pide afinar el prompt con una muestra antes de procesar el volumen grande. En la demo: veinte tickets al azar, en síncrono, con los mismos `params`, y cada respuesta pasada por las comprobaciones del vídeo 17.
- **Un embudo:** si algo sale mal en la muestra, ajustas el prompt o el esquema y la repites. Solo cuando sale limpia, lanzas los 1200.
- **Una razón de coste:** lo que vuelve con error, cancelado o caducado no se cobra. Lo que vuelve bien hecho pero mal extraído ya lo has pagado, y además hay que repetirlo.

### 5 · Lo que falla en la noche

<p><button type="button" class="ir-a" data-t="552">▶ Ir a 9:12</button></p>

- **Cuatro tipos de resultado:** `succeeded` (ha ido bien), `errored` (ha dado error), `canceled` (cancelaste el lote) y `expired` (caducó antes de llegar al modelo). El fallo de una petición no afecta a las demás.
- **La regla de la guía: reenviar solo lo que falló, localizado por su `custom_id`.** Es correcta, pero fallar no es solo dar error.
- *En la demo:* un fichero de resultados escrito por nosotros, con ocho líneas, una de cada caso. El programa `reenviar` lee cada línea con el mismo tipo que da el SDK y la mete en un cajón. El orden del fichero no es el de envío: cada decisión sale del `custom_id`, y de ahí se recupera el documento original.
- **`errored` tiene dos casos muy distintos:**
  - **Petición inválida** (`invalid_request_error`): reenviarla igual daría el mismo error. Primero se corrige (por ejemplo, quitarle un `fallbacks`) y luego se reenvía.
  - **Error del servidor** (por ejemplo, sobrecarga): se reenvía tal cual.
- **Una trampa del código:** el tipo útil está en `result.error.error.type`. El `type` de fuera vale siempre `error`; si comparas ese, nunca casa y todo te parecerá un fallo del servidor. Y no compares con el texto del mensaje: la documentación avisa de que su redacción puede cambiar.
- **`expired` y `canceled`:** no llegaron al modelo, así que se reenvían sin cambios. Ninguno de los dos se cobra, igual que los `errored`.
- **`succeeded` no quiere decir que esté bien:** quiere decir que el mensaje se creó. Falta mirar por qué paró, con `stop_reason` (vídeo 1). Una negativa dentro de un lote vuelve como `succeeded` con `stop_reason` igual a `refusal`. La documentación propone reenviar las negativas a otro modelo, en otro lote o en llamadas directas, porque el mismo modelo lo normal es que vuelva a negarse.
- **Un corte:** el extracto anual de un cliente empresa (`EXT-0042`), con 300 líneas de compras, no cabe en el máximo de tokens. Lo esperado es un `succeeded` con `stop_reason` igual a `max_tokens` y el JSON a medias.
- **Partir, no subir el límite.** Subir el máximo de tokens solo ayuda si la salida cabe, y tiene un techo. La demo parte el documento en trozos de cien líneas, cada uno en su petición con su `custom_id` (`EXT-0042-1`, `-2`, `-3`) y un esquema más pequeño que pide solo las líneas. Las sumas las hace tu programa al juntar los trozos y las compara con el total del año.
- **El caso de la guía es por la entrada:** un documento que no cabe en la ventana de contexto. En síncrono da un error de petición inválida («prompt demasiado largo»); cómo llega dentro de un lote no está comprobado. La solución es la misma: partir antes de enviar.
- **Último cajón:** un `succeeded` que paró con `end_turn`, cuyo JSON cumple el esquema pero no pasa las comprobaciones de sentido (`T-2304`, un total que no suma). Eso no se arregla reenviando igual: va al reintento con el error del vídeo 18.

| Resultado | Qué se hace |
|---|---|
| `errored`, petición inválida | Corregir la petición y reenviarla |
| `errored`, error del servidor | Reenviar igual |
| `expired` o `canceled` | Reenviar igual |
| `succeeded` con `refusal` | Apartar; reenviar a otro modelo |
| `succeeded` con `max_tokens` | Partir el documento en trozos |
| `succeeded` con `end_turn`, cuentas mal | Reintento con el error (vídeo 18) |
| `succeeded` con `end_turn`, todo bien | Registrar |

- **Resultado de las ocho líneas:** una se registra, tres se reenvían igual y el extracto se convierte en tres trozos (un lote de reenvío de seis peticiones). Quedan tres aparte: una para corregir, una para otro modelo y una para el reintento con el error.

### 6 · Cada cuánto enviar

<p><button type="button" class="ir-a" data-t="835">▶ Ir a 13:55</button></p>

- **Depende del plazo prometido.** La tienda se compromete (es suyo, no de ninguna documentación) a registrar todo ticket en 72 horas como mucho.
- **La cuenta, con el peor caso:** un ticket llega justo después de un envío y espera el intervalo entero; el lote puede tardar hasta 24 horas; y si falla, el reenvío sale en cuanto se ve y puede tardar otras 24. **Intervalo + lote + reenvío ≤ compromiso.**

| Compromiso | Reenvío | Intervalo máximo | Peor caso |
|---|---|---|---|
| 72 h | Por lote | 24 h (un lote al día, de noche) | 72 h, sin una hora de sobra |
| 36 h | Por lote | No cabe: lote y reenvío ya suman 48 h | — |
| 36 h | En síncrono (minutos) | 12 h (dos lotes al día) | 36 h |

- **¿Por qué el peor caso, si casi todos acaban en menos de una hora?** Porque un compromiso es una promesa y lo habitual no lo es. La documentación avisa de que, con mucha demanda, puede caducar más de lo normal.
- La cuenta es nuestra, no de la documentación: aritmética con los dos datos que sí da (hasta 24 horas, y lo que falla hay que volver a mandarlo).

### 7 · Repaso y práctica

<p><button type="button" class="ir-a" data-t="937">▶ Ir a 15:37</button></p>

- **Cuatro ideas:**
  - El carril lo decide quién espera la respuesta. Lo que bloquea, síncrono; lo que puede esperar, lote, a mitad de coste y sin latencia garantizada.
  - El `custom_id` devuelve cada resultado a su documento: hazlo con significado.
  - Fallar no es solo dar error: mira el tipo y el `stop_reason`.
  - El intervalo se calcula con el peor caso.
- **Tres preguntas para comprobar que lo tienes:**
  1. El informe semanal de devoluciones y la respuesta al cliente del chat: ¿qué va en lote y qué no, y por qué?
  2. Un resultado vuelve como `succeeded`, pero el JSON está a medias: ¿qué miras y qué cambias antes de reenviarlo?
  3. Tu compromiso es de 48 horas y quieres reenviar por lote: ¿cada cuánto tienes que enviar?
- **Práctica:** coge un trabajo tuyo que hagas petición a petición y que nadie espere. Escribe la función que construye los `params` y prueba veinte casos en síncrono con ella. Monta el lote con `custom_id` que digan de qué documento es cada petición. Escribe a mano un fichero de resultados con un caso de cada tipo y haz que tu programa diga qué reenviaría y con qué cambio.
- **Próximo vídeo:** revisión con varias instancias. Por qué quien escribe no debería ser el único que revisa.

## Código y comandos

El código de la demo, en Python con el SDK `anthropic`. Lo que llama a la API está sin ejecutar.

### Una sola función para los params

```python
INSTRUCCION = (
    "Extrae los datos de este documento de la tienda. "
    "Si un dato no viene en el documento, no lo inventes.\n\n"
)
PATRON_CUSTOM_ID = re.compile(r"^[a-zA-Z0-9_-]{1,64}$")  # el que pide la API para custom_id


def params(documento: str, esquema: dict = ESQUEMA_TICKET) -> MessageCreateParamsNonStreaming:
    # Salida estructurada, sin herramienta-molde y sin tool_choice
    return MessageCreateParamsNonStreaming(
        model=MODELO,
        max_tokens=16000,
        messages=[{"role": "user", "content": INSTRUCCION + documento}],
        output_config={"format": {"type": "json_schema", "schema": esquema}},
    )


def peticion(custom_id: str, documento: str, esquema: dict = ESQUEMA_TICKET) -> Request:
    if not PATRON_CUSTOM_ID.match(custom_id):
        raise ValueError(f"custom_id no válido: {custom_id!r}")
    return Request(custom_id=custom_id, params=params(documento, esquema))
```

`MODELO` es el que uses. La muestra síncrona llama a `cliente.messages.create(**params(documento))`: la petición del lote, tal cual.

### Construir, enviar, esperar y guardar el lote

```python
def construir(documentos: dict[str, str]) -> list:
    peticiones = [peticion(custom_id, doc) for custom_id, doc in documentos.items()]
    ids = [p["custom_id"] for p in peticiones]
    if len(set(ids)) != len(ids):
        raise ValueError("Hay un custom_id repetido: tiene que ser único dentro del lote")
    return peticiones


def enviar(cliente: anthropic.Anthropic, peticiones: list) -> str:
    lote = cliente.messages.batches.create(requests=peticiones)
    print(f"lote {lote.id}: {lote.processing_status}")  # recién creado: in_progress
    return lote.id


def esperar(cliente: anthropic.Anthropic, lote_id: str, cada: int = 60):
    while True:
        lote = cliente.messages.batches.retrieve(lote_id)
        if lote.processing_status == "ended":
            return lote
        print(f"{lote.processing_status}: {lote.request_counts.processing} sin terminar")
        time.sleep(cada)


def guardar(cliente: anthropic.Anthropic, lote_id: str, fichero: str) -> None:
    # Una línea por petición, con su custom_id. No vienen en el orden en que se enviaron.
    with open(fichero, "w", encoding="utf-8") as salida:
        for linea in cliente.messages.batches.results(lote_id):
            salida.write(linea.to_json(indent=None) + "\n")
```

Construir sin enviar, en local (`python3 lote.py`):

```text
1201 peticiones (tope: 100000)
2.3 MB (tope: 256 MB)
primera: custom_id=T-2291, params=['max_tokens', 'messages', 'model', 'output_config']
última:  custom_id=EXT-0042
```

### Un cajón para cada resultado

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
    try:
        texto = next(b.text for b in mensaje.content if b.type == "text")
        ticket = json.loads(texto)
        problemas = errores_de_sentido(ticket)
    except (StopIteration, json.JSONDecodeError, KeyError, TypeError):
        return "revisar"  # no se deja leer como ticket
    if problemas:
        return "reintento del 18"  # cumple el esquema, pero las cuentas no salen
    return "registrar"
```

- Cada línea del fichero se lee con `MessageBatchIndividualResponse.model_validate`, el mismo tipo que devuelve `batches.results()`.
- `stop_reason` se mira antes de `json.loads`: un mensaje cortado no se deja leer.

### Partir un documento largo

Los trozos de un documento que no cabe: cada uno en su petición, con el `custom_id` del documento más un sufijo, y un esquema que pide solo las líneas.

```python
# Para los trozos de un documento largo: solo las líneas. Las sumas, tu programa al juntar.
ESQUEMA_LINEAS = {
    "type": "object",
    "properties": {"lineas": {"type": "array", "items": LINEA}},
    "required": ["lineas"],
    "additionalProperties": False,
}


def partir(custom_id: str, documento: str, por_trozo: int = 100) -> list:
    cabecera, *resto = documento.splitlines()
    compras = [l for l in resto if l[:2].isdigit()]  # cada compra empieza por su fecha
    trozos = [compras[i:i + por_trozo] for i in range(0, len(compras), por_trozo)]
    return [peticion(f"{custom_id}-{n}", "\n".join([cabecera, *t]), ESQUEMA_LINEAS)
            for n, t in enumerate(trozos, start=1)]
```

### python3 reenviar.py, sobre los resultados escritos por nosotros

El orden en que vienen los resultados, el cajón de cada uno y el lote de reenvío que se construye (sin enviarlo).

```text
orden en el fichero: T-2330, EXT-0042, T-2291, T-2317, T-2338, T-2304, T-2325, T-2341
reenviar igual    T-2330, T-2325, T-2341
partir            EXT-0042
registrar         T-2291
corregir          T-2317
otro modelo       T-2338
reintento del 18  T-2304
lote de reenvío: 6 peticiones → T-2330, EXT-0042-1, EXT-0042-2, EXT-0042-3, T-2325, T-2341
```

### python3 frecuencia.py

La cuenta del intervalo máximo para cada compromiso, con el peor caso (cuenta nuestra, sin API).

```text
72 h, reenvío por lote: un lote cada 24 h como mucho (1 al día); peor caso 72 h
36 h, reenvío por lote: no cabe (lote y reenvío suman 48 h)
36 h, reenvío en síncrono: un lote cada 12 h como mucho (2 al día); peor caso 36 h
```

## Fuentes

- [Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing): límites, qué se puede meter en un lote, precio, `custom_id`, seguimiento, tipos de resultado, orden, cancelación, herramientas de servidor y buenas prácticas.
- [Create a Message Batch](https://platform.claude.com/docs/en/api/messages/batches/create): longitud y patrón del `custom_id`.
- [Retrieve Message Batch results](https://platform.claude.com/docs/en/api/messages/batches/results): forma de un resultado `succeeded` y de uno `errored`, y valores de `stop_reason`.
- [Refusals and fallback](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback): las negativas dentro de un lote.
- [Context windows](https://platform.claude.com/docs/en/build-with-claude/context-windows): una entrada más larga que la ventana.
- [Handling stop reasons](https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons): qué significa cada `stop_reason` y qué hacer.
- [Structured outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs): compatibilidad con lotes.
- Vídeos relacionados de la serie: 1 (el bucle y `stop_reason`), 16 (el revisor de PR), 17 (salida estructurada) y 18 (reintentar con el error).

## Transcripción

<details>
<summary>Ver la transcripción de la locución</summary>

Texto de la locución tal como se dice en el vídeo (los nombres de fichero y de campo se leen en voz alta: «punto md» es <code>.md</code>).

**1 · Quién espera la respuesta**

En los dos últimos vídeos sacamos los datos de un ticket de la tienda con salida estructurada, comprobamos que las cuentas salían y vimos qué hacer cuando no salen. Una llamada por ticket, y la respuesta en unos segundos. Funciona. Pero la tienda recibe cada día más de mil tickets por correo, y hoy la pregunta es otra: ¿hace falta que cada uno se registre en el momento?

Para decidirlo hay una sola pregunta que importa: ¿quién está esperando la respuesta? Piensa en el cliente que escribe en el chat para saber si le aceptan una devolución. Está ahí, mirando la pantalla. O en el revisor del vídeo dieciséis, que comprueba un cambio antes de fusionarlo: mientras no responde, nadie fusiona. Esas llamadas bloquean a alguien.

Ahora piensa en los tickets del día. Nadie espera a que se registren. Basta con que estén en la base de datos mañana. Ese trabajo puede esperar, y para el trabajo que puede esperar existe la Message Batches API: mandas muchas peticiones de una vez, se procesan por su cuenta, y recoges los resultados más tarde.

¿Qué ganas? Que cuesta la mitad. A noviembre de dos mil veintiséis, la documentación dice que todo el uso de un lote se cobra al cincuenta por ciento del precio normal, tanto lo que entra como lo que sale. Con la misma extracción del vídeo diecisiete y los mismos parámetros, solo por cambiar de carril.

¿Y qué pierdes? La prisa. La documentación dice que la mayoría de los lotes termina en menos de una hora. Pero un lote puede tardar hasta veinticuatro horas, y lo que no ha terminado entonces caduca. No hay ninguna latencia garantizada. Ojo con la lectura: esas veinticuatro horas no son una promesa de terminar. Son el momento en que lo pendiente se da por perdido.

Así que la regla para elegir no es el volumen, es la latencia que necesita el flujo. Lo que bloquea a alguien va en síncrono: la comprobación antes de fusionar, aunque sean dos ficheros, y la respuesta al cliente del chat. Lo que nadie espera va en lote: el registro nocturno de tickets, el informe semanal de devoluciones, una auditoría, los tests que corren de noche. Aunque sean miles.

Hoy vamos a ver cinco cosas. Cómo se monta un lote y para qué sirve el identificador de cada petición. Qué pasa con las herramientas dentro de un lote. Por qué se prueba una muestra antes de mandarlo. Qué hacer por la mañana con lo que ha fallado. Y cada cuánto enviar lotes para cumplir un plazo.

**2 · La anatomía de un lote**

Un lote es una lista de peticiones, y cada petición tiene dos partes. La primera es un identificador que pones tú, el custom ID. La segunda son los params, que son exactamente los parámetros de una llamada normal: el modelo, el máximo de tokens, los mensajes y la salida estructurada. No hay nada nuevo que aprender en la petición.

En la demo eso se nota en el código. Hay una sola función que construye los params de un ticket, y la usan las dos cosas: la llamada síncrona y el lote. Es la misma petición en los dos carriles. Más adelante veremos por qué eso importa.

¿Para qué sirve el custom ID? Para emparejar cada resultado con su petición. Los resultados de un lote no vuelven en el orden en que los mandaste, y la documentación lo dice claro: usa el custom ID para emparejarlos. Por eso tiene que significar algo. El nuestro es el número del ticket. Cuando vuelva un resultado, sabes de qué ticket es sin buscar nada más.

Y tiene reglas. Es obligatorio, no se puede repetir dentro del lote, y tiene de uno a sesenta y cuatro caracteres, solo letras, números, guion y guion bajo. El ticket dos mil doscientos noventa y uno, escrito con su letra y su guion, cumple. Un identificador con espacios o con una barra, no. En la demo, la función que construye cada petición comprueba el patrón, y el lote comprueba que ninguno se repite.

Casi todo lo que vale en una llamada normal vale en un lote: imágenes, herramientas, prompt de sistema, razonamiento y salidas estructuradas. Unas pocas cosas no. No admite respuesta en streaming, ni el modo rápido, ni fallbacks, un parámetro en beta que en síncrono reintenta las negativas con otro modelo, ni un máximo de cero tokens. Si una petición lleva alguna, la documentación dice que da un error de validación.

Crear el lote es una sola llamada, batches create, con la lista de peticiones. Responde enseguida con un identificador del lote, y su processing status vale in progress. Hay dos topes por lote: cien mil peticiones o doscientos cincuenta y seis megas, lo que llegue antes. El día de nuestra demo son mil doscientas una peticiones y unos dos coma tres megas. Cabe de sobra.

Después, a esperar. Con batches retrieve preguntas por el lote, y su processing status pasa de in progress a ended cuando han terminado todas las peticiones. Mientras tanto, request counts te dice cuántas siguen procesándose. La demo pregunta cada minuto. Y un detalle: un lote enviado no se puede modificar. Si te has equivocado, lo cancelas y mandas otro, y la cancelación puede tardar en hacerse efectiva.

Cuando acaba, lees los resultados con batches results. Llega una línea por petición, cada una con su custom ID y su resultado. Los resultados se guardan veintinueve días desde que creaste el lote. Después puedes ver el lote, pero ya no descargarlos. En la demo se guardan en un fichero, línea a línea, para tratarlos con calma.

Una decisión de diseño de esta demo. En el vídeo diecisiete vimos dos formas de sacar un JSON: la herramienta que hace de molde y la salida estructurada. Aquí usamos la segunda, con el mismo esquema del ticket. La documentación dice que las salidas estructuradas funcionan con los lotes.

¿Por qué no la herramienta? Porque con tool choice en auto nada garantiza que el modelo la llame. En síncrono, si no la llama, se lo vuelves a pedir en el acto. En un lote, volver a pedirlo es otro lote, y puede ser otro día. Además, con los modelos más recientes, forzar la herramienta con tool choice da error, y la referencia de la API dice que también en lotes.

**3 · Herramientas dentro de un lote**

La guía de la certificación dice que dentro de una petición de un lote no se puede ejecutar una herramienta y devolverle el resultado al modelo. No hay herramientas de varios turnos. Vamos a ver por qué, y luego el matiz que trae la documentación de hoy.

Cada petición del lote devuelve un mensaje, y ya está. Recuerda el bucle del vídeo uno: el modelo pide una herramienta, tu programa la ejecuta y le devuelve el resultado en la siguiente llamada. En un lote no hay nadie a mitad de la petición para ejecutar nada. Si la respuesta es un tool use, la petición ha terminado ahí, y seguir exigiría una petición nueva.

Un caso de la tienda. Imagina que, al registrar un ticket, quisieras comprobar el precio contra el pedido con buscar pedido, la herramienta del vídeo uno. Dentro del lote no puede ir y volver. Tienes dos salidas. O haces la consulta antes, en tu programa, y pones el resultado en el prompt. O la dejas para después del lote, cuando ya tienes los datos del ticket.

Ahora el matiz, con fecha. A noviembre de dos mil veintiséis, la documentación dice que las herramientas de servidor sí funcionan dentro de un lote: la búsqueda web, la lectura de páginas, la ejecución de código y otras. Esas las ejecuta el propio servidor, y dentro del lote da las mismas vueltas que en síncrono. Incluso puede dar más antes de devolverte un pause turn.

Si vuelve un pause turn, el turno no ha terminado, y lo continúas en otra petición, de lote o síncrona. Y una conversación de varios turnos sí puedes mandarla, como historial de entrada. Así que la frase exacta es esta: las herramientas del servidor dan sus vueltas dentro del lote; las tuyas no se pueden ejecutar a mitad de una petición.

**4 · Una muestra antes del lote**

Hay un detalle del lote que cambia cómo trabajas. La API valida los params de cada petición de forma asíncrona, y los errores llegan cuando ha terminado el lote entero. Si la forma de la petición está mal, no te enteras al enviarlo. Te enteras por la mañana, con mil doscientos errores y un día perdido.

Por eso la documentación recomienda probar antes la forma de la petición con una llamada normal. Una llamada síncrona con los mismos params te dice en el acto si algo sobra o falta. Y aquí se ve por qué la demo construye los params en una sola función: lo que pruebas en síncrono es exactamente lo que va al lote.

La guía de la certificación pide algo más, y es de calidad, no de forma: afinar el prompt con una muestra antes de procesar el volumen grande, para que salga bien a la primera. En la demo eso es la muestra: veinte tickets elegidos al azar, mandados en síncrono con los mismos params, y cada respuesta pasada por las comprobaciones del vídeo diecisiete.

Si algo sale mal en la muestra, ajustas el prompt o el esquema y repites la muestra. Solo cuando sale limpia, lanzas el lote. Es un embudo: veinte tickets, ajuste, y después los mil doscientos. Y hay una razón de coste. Según la documentación, lo que vuelve con error, cancelado o caducado no se cobra. Lo que vuelve bien hecho pero mal extraído, en cambio, ya lo has pagado, y además hay que repetirlo.

**5 · Lo que falla en la noche**

Es por la mañana y el lote ha terminado. Cada petición tiene su resultado, y la documentación da cuatro tipos: succeeded, que ha ido bien; errored, que ha dado un error; canceled, porque cancelaste el lote; y expired, porque caducó antes de llegar al modelo. El fallo de una petición no afecta a las demás.

La regla de la guía es reenviar solo lo que falló, localizado por su custom ID. Es correcta, pero fallar no es solo dar error. Para verlo, en la demo hay un fichero de resultados escrito por nosotros, no por la API, con ocho líneas: un resultado de cada caso. Un programa, reenviar, lee cada línea con el mismo tipo que te da el SDK y la mete en un cajón.

Fíjate primero en el orden. En el fichero, el primero es el ticket dos mil trescientos treinta y el segundo, el extracto. No es el orden en que se mandaron. Por eso cada decisión que toma el programa sale del custom ID: de ahí saca el documento original para reenviarlo.

Primer cajón, errored. Aquí hay dos casos muy distintos. Si es una petición inválida, la petición está mal: reenviarla igual daría el mismo error, así que primero se corrige. Imagina que esa petición llevaba fallbacks, que en un lote no se admite. Se lo quitas y entonces se reenvía. Si en cambio es un error del servidor, por ejemplo por sobrecarga, se reenvía tal cual.

Un detalle del código que da errores sin avisar. El tipo del error está dentro de otro objeto error: resultado, error, error, type. El de fuera vale siempre error, así que si comparas ese, nunca casa, y todo te parece un fallo del servidor. El de dentro vale invalid request error. Y no compares con el texto del mensaje: la documentación avisa de que su redacción puede cambiar.

Segundo cajón, expired y canceled. Esas peticiones no llegaron al modelo, así que se reenvían igual, sin cambios. El cancelado solo aparece si cancelaste tú el lote. Y ninguno de los dos, igual que los que dan error, se cobra.

Y ahora lo que más se olvida: succeeded no quiere decir que esté bien. Quiere decir que el mensaje se creó. Falta mirar por qué paró, con el stop reason, como en el vídeo uno. La documentación dice que una negativa dentro de un lote vuelve como succeeded, con stop reason refusal. Si solo mirases los errored, la darías por buena.

Con un ticket, una negativa sería rara, pero el programa tiene que saber dónde ponerla. Para las negativas, la documentación propone reenviarlas a otro modelo, en un lote nuevo o en llamadas directas, porque al mismo modelo lo normal es que vuelva a negarse. En la demo van a su propio cajón.

El caso más interesante es un corte. Entre los tickets de ese día llegó el extracto anual de un cliente empresa, el extracto cuarenta y dos, con trescientas líneas de compras. La salida no cabía en el máximo de tokens que pusimos. El mensaje de un succeeded trae su stop reason, y uno de sus valores posibles es max tokens. Ese es el que esperamos aquí, y con el JSON a medias.

¿Subir el límite? Solo ayuda si la salida cabe. El máximo de tokens tiene un techo, y un documento lo bastante largo no cabe por mucho que lo subas. Lo que sí funciona es partir el documento. La demo lo corta en trozos de cien líneas, y cada trozo va en su propia petición, con su propio custom ID: el del extracto, con guion uno, guion dos y guion tres.

Cada trozo pide solo sus líneas, con un esquema más pequeño. Las sumas las hace tu programa al juntar los trozos, y las compara con el total del año que trae el extracto. El sufijo del custom ID te dice de qué documento es cada trozo y en qué orden va.

El caso que plantea la guía es parecido, pero por la entrada: un documento que no cabe en la ventana de contexto. La documentación dice que, en síncrono, una entrada más larga que la ventana da un error de petición inválida, con el aviso de que el prompt es demasiado largo. Cómo llega exactamente dentro de un lote no lo hemos comprobado. La solución es la misma: partir el documento antes de enviarlo, cada trozo con su custom ID.

Último cajón. Un succeeded que paró con end turn, cuyo JSON se lee bien y cumple el esquema, pero no pasa las comprobaciones de sentido: el ticket dos mil trescientos cuatro, con un total que no suma. Eso no se arregla reenviando igual. Va al reintento del vídeo dieciocho, con el error delante.

Resultado de las ocho líneas. Una se registra tal cual, el ticket dos mil doscientos noventa y uno. Tres se reenvían igual. El extracto se convierte en tres trozos. Eso hace un lote de reenvío de seis peticiones. Y quedan tres aparte: una para corregir, una para otro modelo y una para el reintento con el error.

**6 · Cada cuánto enviar**

Falta la última pregunta: cada cuánto mandar el lote. Depende del plazo que hayas prometido. La tienda se ha puesto este compromiso, que es suyo y no viene de ninguna documentación: todo ticket recibido queda registrado en setenta y dos horas como mucho.

La cuenta se hace con el peor caso. Un ticket llega justo después de un envío, así que espera el intervalo entero hasta el siguiente. Luego el lote puede tardar hasta veinticuatro horas, que es cuando caduca. Y si ese ticket falla, el reenvío sale en cuanto se ve el fallo y puede tardar otras veinticuatro. El intervalo, más el lote, más el reenvío, tiene que caber en el compromiso.

Con setenta y dos horas sale un intervalo de veinticuatro como mucho: un lote al día, de noche. El peor caso es veinticuatro más veinticuatro más veinticuatro, justo setenta y dos. Cabe, pero sin una hora de sobra.

Ahora aprieta el compromiso a treinta y seis horas. El lote y un reenvío por lote ya suman cuarenta y ocho: no cabe, ni con un lote cada minuto. La salida es cambiar el reenvío de carril. Lo que falle se reintenta en síncrono, que son minutos. Entonces el intervalo más el lote tienen que caber en treinta y seis, y sale un lote cada doce horas como mucho. Dos al día.

¿Por qué el peor caso, si la mayoría de los lotes acaba en menos de una hora? Porque un compromiso es una promesa, y lo habitual no es una promesa. La propia documentación avisa de que, con mucha demanda, puede caducar más de lo normal. Y recuerda que esta cuenta es nuestra, no de la documentación. Es aritmética con los dos datos que sí da: el lote puede tardar hasta veinticuatro horas, y lo que falla hay que volver a mandarlo.

**7 · Repaso y práctica**

Cuatro ideas para llevarte. El carril lo decide quién espera la respuesta: lo que bloquea va en síncrono, y lo que puede esperar va en lote, a mitad de coste y sin latencia garantizada. El custom ID es lo que te devuelve cada resultado a su documento, así que hazlo con significado. Fallar no es solo dar error: mira el tipo y el stop reason. Y el intervalo se calcula con el peor caso.

Tres preguntas para comprobar que lo tienes. Una: el informe semanal de devoluciones y la respuesta al cliente del chat; ¿qué va en lote y qué no, y por qué? Dos: un resultado vuelve como succeeded, pero el JSON está a medias; ¿qué miras, y qué cambias antes de reenviarlo? Tres: tu compromiso es de cuarenta y ocho horas y quieres reenviar por lote; ¿cada cuánto tienes que enviar?

La práctica. Coge un trabajo tuyo que hagas petición a petición y que nadie espere. Escribe la función que construye los params y prueba veinte casos en síncrono con ella. Monta el lote con custom IDs que digan de qué documento es cada petición. Escribe a mano un fichero de resultados con un caso de cada tipo, y haz que tu programa diga qué reenviaría y con qué cambio.

En el siguiente vídeo hablamos de revisión con varias instancias: por qué quien escribe no debería ser el único que revisa.

</details>

