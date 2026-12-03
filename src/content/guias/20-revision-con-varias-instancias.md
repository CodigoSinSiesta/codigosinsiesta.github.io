---
title: "Vídeo 20 · Revisión con varias instancias"
description: "Por qué quien escribe el código no debería ser el único que lo revisa: un revisor independiente que solo recibe el diff y los criterios, una revisión grande partida en pasadas y cada hallazgo con su confianza para repartirlo."
ruta: "claude-certified-architect"
orden: 20
duracion: "19 min"
video: "20-revision-con-varias-instancias.mp4"
subtitulos: "/subtitulos/claude-certified-architect/20-revision-con-varias-instancias.es.vtt"
---

Por qué quien escribe el código no debería ser el único que lo revisa: un revisor independiente que solo recibe el diff y los criterios, una revisión grande partida en pasadas y cada hallazgo con su confianza para repartirlo.

<p class="guia__nota">Dura 19 min. Los títulos de cada capítulo saltan a ese punto del vídeo.</p>

> **Sobre la demo:** el cambio del cupón lo escribimos nosotros y se presenta como si lo hubiera generado el modelo, para saber qué fallos tiene. Las llamadas a la API están sin ejecutar contra Claude: lo que se cuenta de cada revisión es lo que se espera, no lo observado. Lo ejecutado en local, sin API, son las cuentas del pedido y el reparto de seis hallazgos escritos a mano.

## Resumen por capítulos

### 1 · El autor, revisando su propio cambio

<p><button type="button" class="ir-a" data-t="19">▶ Ir a 0:19</button></p>

- **La pregunta del vídeo:** Claude escribe un cambio y alguien tiene que revisarlo. No da lo mismo que lo revise la conversación que lo escribió que una instancia que no ha visto nada.
- **El cambio:** un cupón de descuento en la tienda, en tres ficheros. El carrito guarda el cupón y calcula el descuento; el envío (gratis desde 50 €) pasa a mirar lo que paga el cliente con el descuento; el ticket enseña subtotal, descuento, envío y total.
- **Dos fallos sembrados a propósito:**
  - **Uno local, en el carrito:** el descuento se calcula multiplicando y cortando los decimales con `int`, en vez de redondear. Con 52,97 € y un cupón del 10 % resta 5,29 € en lugar de 5,30 €. Un céntimo en cada pedido con cupón.
  - **Uno entre ficheros:** el envío dice en su comentario que espera el importe con el descuento aplicado, pero el ticket le sigue pasando el subtotal de antes, en una línea que el cambio no toca. Cada fichero, por separado, parece correcto.
- **Comprobado en local, sin modelo** (un puzle, un juego de mesa y una baraja con destino a Jaén):

| | Con el cambio | Como debería ser |
|---|---|---|
| Descuento | 5,29 € | 5,30 € |
| Importe con descuento | 47,68 € | 47,67 € (no llega al envío gratis) |
| Envío | Gratis | 5,93 € |
| Total | 47,68 € | 53,60 € |

- **Autorrevisión:** en la misma conversación le dices «revisa lo que has hecho». La conversación lleva el encargo, el código de partida, la respuesta del autor con el cambio y la petición de revisión, con los mismos criterios que usará el revisor independiente.
- **La respuesta del autor (escrita a mano)** explica sus decisiones: trunca el descuento a propósito, «para que el cupón nunca reste de más», y el envío gratis «ya mira el importe con descuento». Las dos frases siguen ahí cuando le pides que revise.
- **El límite de la autorrevisión:** el modelo revisa con su propio razonamiento delante. Es fácil que dé por bueno el truncado, ya justificado, y que crea que el envío mira el descuento porque eso dijo que había hecho. Corre el riesgo de revisar lo que recuerda haber escrito, no lo que hay en el código.
- La guía de la certificación lo explica así: el modelo conserva el razonamiento con el que generó el código y, en la misma sesión, le cuesta poner en duda sus decisiones. La documentación de Claude Code apunta a lo mismo: un revisor que nunca vio tu conversación no se deja llevar por el razonamiento que produjo el código.
- **Lo que se espera, no lo medido:** que la autorrevisión tienda a dar por buenas las decisiones que ya explicó. Puede encontrar los fallos o no; el riesgo está en que parte del mismo punto de vista.

### 2 · Un revisor que no vio nada

<p><button type="button" class="ir-a" data-t="243">▶ Ir a 4:03</button></p>

- **Separar al que escribe del que revisa:** una segunda instancia independiente, que recibe el resultado y no el camino. En la API es otra llamada con una conversación nueva: la API no guarda nada entre llamadas (vídeo 1), y lo que no va en la petición no existe para el modelo.
- **El revisor recibe dos cosas: el diff y los criterios.** Ni el encargo, ni el código de partida, ni la explicación del autor. No sabe que el truncado era intencionado: para opinar tiene que leer el código.
- *En la demo:* un solo mensaje de usuario con el diff dentro de su etiqueta, los criterios y la instrucción; el prompt de sistema dice que revisa código que no ha escrito. Criterios y forma del hallazgo, los mismos que en la autorrevisión: solo cambia lo que cada instancia lleva a cuestas.
- **Lo que se espera:** que vea la línea del `int` y diga que corta en vez de redondear, y que compare el comentario del envío (pide el importe con descuento) con la línea del ticket que le pasa el subtotal, que va en el diff como contexto.
- **Los criterios (del vídeo 16) son la otra mitad.** Qué se informa: errores en el cálculo de importes, envío y descuentos, fallos de seguridad y datos personales en los logs. Qué se omite: estilo, nombres y costumbres del proyecto. Y qué es importante y qué menor.
- **Decir qué omitir no es un adorno.** La documentación de Claude Code avisa: un revisor al que pides encontrar problemas siempre encontrará algo, y si arreglas todo acabas con abstracciones de más y tests para casos imposibles. Su ejemplo de prompt de revisión termina pidiendo que se salte el estilo.
- **Cómo leer el resultado:** una lista llena de hallazgos no demuestra que el código esté mal, y una vacía no demuestra que esté bien. La propia documentación de Code Review lo dice de su herramienta.
- **Tres formas de tener esa segunda instancia en Claude Code:**

| Forma | Cómo funciona |
|---|---|
| `/code-review` | Revisa los cambios de tu rama en un subagente en segundo plano, con su propia ventana de contexto, así que no llena tu conversación. En cualquier plan |
| Una segunda sesión | Una sesión escribe y otra revisa sin haber visto cómo se escribió; tú pasas los hallazgos a mano. La documentación la llama el revisor independiente más fácil |
| Un subagente revisor propio | Un fichero corto en `.claude/agents/` con tres herramientas: `Read`, `Grep` y `Glob`. Puede leer y buscar, no editar, y ese límite lo aplica Claude Code, no el prompt |

- **Con el Agent SDK** (vídeo 3), lo mismo en código: un `AgentDefinition` con su descripción, su prompt con los criterios y `tools` con esas tres herramientas. Al subagente solo le llega el texto del encargo. La demo prohíbe los *forks* (copias del agente que heredan la conversación entera).

### 3 · Lo que dice hoy la documentación

<p><button type="button" class="ir-a" data-t="459">▶ Ir a 7:39</button></p>

- **La guía de la certificación** dice que una instancia independiente, sin el razonamiento previo, encuentra los problemas sutiles mejor que la autorrevisión o que darle más razonamiento.
- **Esa comparación no está en la documentación leída** (a noviembre de 2026). Sí está la mitad que más importa: un revisor nuevo ayuda porque no ha visto tu razonamiento. Y la separa de otra idea: pasarle la misma tarea a un subagente no hace que la respuesta sea mejor.
- **El coste:** por defecto un subagente es el mismo modelo, o uno más pequeño, con la misma tarea. Ganas paralelismo u ojos nuevos, no una respuesta más lista, y cada subagente hace sus propias peticiones: la revisión independiente se paga en tokens.
- **La autorrevisión no es inútil.** La guía de prompts recomienda que el modelo compruebe su respuesta contra unos criterios de prueba antes de terminar, y dice que caza errores con fiabilidad, sobre todo en código y matemáticas. Comprobar contra tests no es lo mismo que releer tus propias decisiones.
- **Un cambio con fecha:** la documentación de uno de los modelos actuales dice que ya comprueba su trabajo sin que se lo pidan, y pide quitar instrucciones como «usa un subagente para verificar» porque provocan verificación de más; lo mismo para los pasos de verificación aparte de los harness antiguos. La de otro modelo actual, en cambio, recomienda en los harness de revisión de código separar el paso que encuentra del que filtra (capítulo 5). No hay una receta única.
- **La lección práctica:** pon la revisión independiente donde aporta lo que el autor no puede darse (no haber visto su razonamiento), no como paso de verificación por costumbre. Si dudas, pruébalo con tus propios casos.
- **Ya es producto: Code Review de Claude Code** (planes Team y Enterprise, repositorios en GitHub) revisa cada pull request en cuatro etapas:
  1. **Encontrar:** varios agentes miran en paralelo el diff y el código de alrededor.
  2. **Verificar:** un paso aparte contrasta los candidatos con el código y quita falsos positivos.
  3. **Ordenar:** deduplica y ordena por severidad.
  4. **Publicar:** comentarios en las líneas del pull request y un resumen.
- Lee el diff y el código de alrededor, sin construir ni ejecutar nada. `/code-review ultra`, todavía en vista previa, lanza una flota de revisores en la nube y cada hallazgo se reproduce y se verifica de forma independiente.

### 4 · Partir la revisión en pasadas

<p><button type="button" class="ir-a" data-t="646">▶ Ir a 10:46</button></p>

- **Con un cambio de veinte ficheros, una sola pasada tiene dos riesgos** (según la guía de la certificación):
  - **Atención repartida** (vídeo 5): comenta un poco de todo sin entrar a fondo en nada.
  - **Hallazgos que se contradicen:** da por buena una forma de redondear en un fichero y la señala como fallo unos ficheros después. Quien lee ya no sabe a cuál hacer caso y acaba sin fiarse de ninguno.
- **La solución del vídeo 5:** una pasada por fichero, que ve ese fichero, su parte del diff y nada más, para los problemas locales; y una **pasada de integración**, que ve todos los ficheros y los hallazgos locales, para el flujo de datos entre ellos.
- **Lo nuevo: cada pasada es una instancia independiente.** Cada llamada empieza de cero y ninguna vio escribir el código. La función `revisar_por_fichero` hace una llamada por fichero cambiado, con los mismos criterios, y junta los hallazgos con la misma forma.
- **Lo que se espera de cada carril:** la pasada del carrito tiene el redondeo al alcance. La del envío ve un cambio de nombre y un comentario, sin fallo dentro. La del ticket, como mucho, puede sospechar del orden de las líneas, pero no sabe qué espera el envío: ese contrato está en otro fichero.
- **La pasada de integración** pide seguir el importe de un fichero a otro: quién lo calcula, quién lo pasa y qué espera quien lo recibe. El carrito calcula subtotal y descuento por separado; el ticket le pasa al envío el subtotal; el envío espera el importe con descuento. Ahí está el fallo.
- Recibe los hallazgos locales para no repetirlos: su trabajo es lo que ninguna pasada por fichero puede ver. Las pasadas no se contradicen porque cada una tiene su terreno; si algo se repite, se quita al repartir. En total, cuatro llamadas.
- **En la documentación** (noviembre de 2026) sí está el patrón por fichero: los *workflows* de Claude Code traen un ejemplo que lanza un revisor por fichero y pasa los hallazgos a un agente que los ordena y deduplica, y Code Review busca en paralelo y luego verifica. Lo que no aparece es la pasada de integración ni las dos razones: son de la guía de la certificación.

### 5 · Cada hallazgo, con su confianza

<p><button type="button" class="ir-a" data-t="827">▶ Ir a 13:47</button></p>

- **No todos los hallazgos valen lo mismo.** Mandarlos todos al pull request lo llena de ruido; tirar las sospechas deja escapar fallos de verdad. La salida: cada hallazgo trae su confianza.
- **La ficha del hallazgo**, fijada con un esquema JSON y salida estructurada (vídeo 17): fichero, línea, problema (una frase), severidad (importante o menor), confianza (alta, media o baja) y evidencia (lo que en el código lo muestra, en una o dos frases).
- **Sin campo de razonamiento.** La documentación avisa de que pedir el razonamiento en la salida, por ejemplo en un campo de un JSON, puede provocar una negativa en los modelos actuales. Sí puedes pedir una explicación breve o la evidencia.
- **No le pidas que filtre al buscar.** La documentación del segundo modelo del capítulo 3 (el que separa encontrar de filtrar) recomienda, en el paso que encuentra, informar de todo, también de lo dudoso, con confianza y severidad, y dejar el filtrado a un paso aparte. Con «sé conservador» o «solo problemas graves», el modelo puede investigar igual de a fondo y no informar de lo que queda por debajo del listón: la precisión sube, pero se escapan fallos.
- **Repartir es una tabla** (decisión nuestra, no de la documentación; ajústala a tu equipo):

| Severidad | Confianza alta | Confianza media | Confianza baja |
|---|---|---|---|
| Importante | Al pull request | A verificación | A una persona |
| Menor | Al pull request | A verificación | A verificación |

- *En la demo (seis hallazgos escritos a mano, ejecutado en local):* tres hacen de pasadas por fichero y tres de integración. Uno de integración repite el truncado en la misma línea y se quita. De los cinco que quedan, dos van al pull request (el descuento truncado y el envío decidido antes del descuento, importantes y con confianza alta), dos menores a verificación (el cupón acepta cualquier porcentaje; un cupón que resta cero no sale en el ticket) y uno a una persona: si el cupón debe restar también del envío, que es una decisión de negocio.
- **La verificación también es otra instancia:** cada hallazgo dudoso en una llamada nueva, con los ficheros y una pregunta: mirando el código, ¿es cierto? Responde confirmado, descartado o dudoso, con su evidencia; lo que sigue dudoso pasa a una persona. Tampoco se ha ejecutado contra Claude.
- **La confianza no es una probabilidad medida.** Sirve para ordenar y repartir, pero ninguna página leída promete que esté calibrada. Comprobar con tus casos si la alta acierta más que la baja es otro trabajo (vídeo 25).
- **En Claude Code**, `/code-review` acepta un nivel de esfuerzo: en el bajo informa de lo que tiene más claro y ves menos falsos positivos; del medio hacia arriba amplía la cobertura. El mismo equilibrio entre cubrir y filtrar.

### 6 · Repaso y práctica

<p><button type="button" class="ir-a" data-t="1058">▶ Ir a 17:38</button></p>

- **Cuatro ideas:**
  - El que escribe revisa con su razonamiento a cuestas: la revisión que cuenta la hace otra instancia, que solo recibe el diff y los criterios.
  - Los criterios dicen también qué omitir.
  - Una revisión grande se parte en pasadas por fichero y una de integración que sigue los datos entre ficheros.
  - Cada hallazgo trae severidad, confianza y evidencia, para repartirlo.
- **Tres preguntas para comprobar que lo tienes:**
  1. ¿Por qué el revisor independiente no recibe la explicación del autor, si le daría más contexto?
  2. En el cupón, ¿qué pasada podía encontrar el envío gratis que no tocaba, y por qué no las otras?
  3. ¿Por qué el paso que encuentra no debería filtrar por confianza, si después hay un paso que verifica?
- **Práctica:** pídele a Claude un cambio que toque al menos tres ficheros tuyos. En la misma conversación, pídele que lo revise. Después abre una sesión nueva, pásale solo el diff y tus criterios, y pide hallazgos con severidad, confianza y evidencia. Compara las dos listas y apunta qué encontró cada una y qué se dejó.
- **Próximo vídeo:** se abre el bloque de contexto y fiabilidad. Qué hacer para que, en una conversación larga, no se pierda lo importante.

## Código y comandos

El código de la demo, en Python. Las llamadas a la API están sin ejecutar contra Claude.

### El cambio del cupón: los dos fallos

Las líneas del diff donde están los dos fallos: el truncado del carrito y el envío que espera un importe que el ticket no le pasa.

```diff
# carrito.py: trunca en vez de redondear
+    def descuento(self) -> float:
+        """Lo que resta el cupón, en euros con dos decimales."""
+        if self.cupon is None:
+            return 0.0
+        return int(self.subtotal() * self.cupon[1]) / 100

# envio.py: ahora espera el importe con descuento
-def calcular_envio(destino: str, peso_kg: float, subtotal: float) -> float:
-    """subtotal: importe de los productos. Gratis desde ENVIO_GRATIS_DESDE."""
-    if subtotal >= ENVIO_GRATIS_DESDE:
+def calcular_envio(destino: str, peso_kg: float, importe: float) -> float:
+    """importe: lo que paga el cliente por los productos, ya con el descuento del cupón.
+
+    Gratis desde ENVIO_GRATIS_DESDE.
+    """
+    if importe >= ENVIO_GRATIS_DESDE:

# ticket.py: le sigue pasando el subtotal (línea sin tocar)
     base = carrito.subtotal()
     envio = calcular_envio(destino, carrito.peso_kg(), base)
+    descuento = carrito.descuento()
```

### Los criterios y la instrucción, compartidos por todas las revisiones

Qué se informa, qué se omite y qué es importante, y la instrucción de informar de todo con su confianza.

```python
CRITERIOS = """<criterios>
Se informa: errores en el cálculo de importes, del envío y de los descuentos; fallos de
seguridad; datos personales en los logs.
Se omite: estilo, nombres, comentarios y costumbres del proyecto, como nombrar en español.
Severidad importante: el cliente paga o recibe otra cosa de la que debe, o se exponen datos.
Severidad menor: lo demás que entra en los criterios.
</criterios>"""

INSTRUCCION = (
    "Informa de todo lo que encuentres dentro de los criterios, también de lo que no tengas "
    "claro. No filtres por confianza: de eso se encarga un paso posterior. En cada hallazgo, "
    "da tu confianza y la severidad, y como evidencia lo que en el código lo muestra, en una "
    "o dos frases. Si no encuentras nada, devuelve la lista vacía."
)
```

### Autorrevisión frente a revisor independiente

```python
def conversacion_del_autor() -> list[dict]:
    """Lo que el autor lleva a cuestas: el encargo, el código y su propia explicación."""
    return [
        {"role": "user", "content": f"{ENCARGO}\n\n{codigo_de_partida()}"},
        {"role": "assistant", "content": RESPUESTA_DEL_AUTOR + diff_completo()},
        {"role": "user", "content": f"Revisa lo que has hecho.\n{CRITERIOS}\n{INSTRUCCION}"},
    ]


SISTEMA = "Revisas código de una tienda en línea que no has escrito. Respondes en español."

def mensajes_del_revisor() -> list[dict]:
    """Un solo mensaje: el diff y los criterios. Ni el encargo ni la explicación del autor."""
    return [{"role": "user",
             "content": f"<diff>\n{diff_completo()}\n</diff>\n{CRITERIOS}\n{INSTRUCCION}"}]
```

Los criterios y la instrucción son los mismos en las dos; solo cambia lo que cada instancia lleva a cuestas.

### La ficha del hallazgo

```python
HALLAZGO = {
    "type": "object",
    "properties": {
        "fichero": {"type": "string"},
        "linea": {"type": "integer", "description": "Línea del fichero en la versión nueva"},
        "problema": {"type": "string", "description": "Una frase"},
        "severidad": {"type": "string", "enum": ["importante", "menor"]},
        "confianza": {"type": "string", "enum": ["alta", "media", "baja"]},
        "evidencia": {"type": "string", "description": "Lo que en el código lo muestra"},
    },
    "required": ["fichero", "linea", "problema", "severidad", "confianza", "evidencia"],
    "additionalProperties": False,
}
```

Va dentro de `{"hallazgos": [...]}` y se pide con `output_config={"format": {"type": "json_schema", "schema": ESQUEMA}}`.

### Pasadas por fichero y pasada de integración

```python
def revisar_por_fichero(cliente) -> list[dict]:
    """Una llamada por fichero. Cada una empieza de cero."""
    hallazgos = []
    for pieza in piezas():
        mensajes = [{"role": "user", "content": prompt_fichero(pieza)}]
        hallazgos += pedir_hallazgos(cliente, SISTEMA, mensajes)
    return hallazgos
```

El prompt de la pasada de integración:

```python
return (
    f"<ficheros>\n{ficheros}\n</ficheros>\n<hallazgos_locales>\n"
    f"{json.dumps(locales, ensure_ascii=False, indent=1)}\n</hallazgos_locales>\n"
    f"{CRITERIOS}\nSigue el importe del pedido de un fichero a otro: quién lo calcula, "
    "quién lo pasa y qué espera quien lo recibe. Busca solo problemas entre ficheros y no "
    f"repitas los locales. {INSTRUCCION}"
)
```

### El reparto por severidad y confianza

La tabla del capítulo 5 en código: adónde va cada hallazgo según su severidad y su confianza.

```python
DESTINO = {
    ("importante", "alta"): "pull request",
    ("importante", "media"): "verificación",
    ("importante", "baja"): "persona",
    ("menor", "alta"): "pull request",
    ("menor", "media"): "verificación",
    ("menor", "baja"): "verificación",
}
```

### El revisor como subagente con el Agent SDK

Un subagente que solo puede leer y buscar, y unas opciones que prohíben los *forks*.

```python
REVISOR = AgentDefinition(
    description="Revisa un cambio de la tienda con unos criterios. Úsalo antes del PR.",
    prompt="Revisas código que no has escrito. Compara tienda/antes con tienda/despues y "
    f"aplica estos criterios:\n{CRITERIOS}\nCada hallazgo con fichero, línea, severidad, "
    "confianza y la evidencia en el código. No edites nada.",
    tools=["Read", "Grep", "Glob"],
    maxTurns=12,
)

ENCARGO = ("Usa el agente revisor para revisar el cambio del cupón de descuento y devuelve "
           "sus hallazgos tal cual, sin resumirlos.")


def opciones() -> ClaudeAgentOptions:
    return ClaudeAgentOptions(
        cwd=Path(__file__).parent,
        agents={"revisor": REVISOR},
        allowed_tools=["Agent", "Read", "Grep", "Glob"],
        disallowed_tools=["Agent(fork)"],  # un fork heredaría la conversación: no lo queremos
        max_turns=20,
    )
```

## Fuentes

- [Claude Code · Best practices](https://code.claude.com/docs/en/best-practices): darle a Claude una comprobación, revisar contra la especificación, subagentes y su coste, y la segunda sesión como revisor.
- [Code Review](https://code.claude.com/docs/en/code-review): disponibilidad, las cuatro etapas y qué lee la revisión.
- [Code review en local](https://code.claude.com/docs/en/code-review-local): `/code-review`, cómo informa de los hallazgos y el nivel de esfuerzo.
- [Ultrareview](https://code.claude.com/docs/en/ultrareview): `/code-review ultra`.
- [Workflows](https://code.claude.com/docs/en/workflows): el ejemplo que revisa cada fichero cambiado y escribe un resumen.
- [Agent SDK · Subagents](https://code.claude.com/docs/en/agent-sdk/subagents): el revisor con `tools`, qué heredan los subagentes y `Agent(fork)`.
- [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices): pedirle a Claude que compruebe su respuesta.
- [Refusals and fallback](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback): mantener el razonamiento fuera de la salida.
- Las páginas de prompts de cada modelo actual, en la misma documentación: sobreverificación y harness de revisión de código.
- Vídeos relacionados de la serie: 1 (la API no guarda nada), 3 (subagentes en el Agent SDK), 5 (descomponer el trabajo), 16 (criterios), 17 (salida estructurada) y 25 (comprobar si la confianza acierta).

## Transcripción

<details>
<summary>Ver la transcripción de la locución</summary>

Texto de la locución tal como se dice en el vídeo (los nombres de fichero y de campo se leen en voz alta: «punto md» es <code>.md</code>).

**1 · El autor, revisando su propio cambio**

Le pides a Claude que añada a la tienda un cupón de descuento. Lo escribe, te explica lo que ha hecho y lo da por terminado. Ahora alguien tiene que revisarlo. La pregunta de este vídeo es quién. Porque no da lo mismo que lo revise la conversación que lo escribió que una instancia que no ha visto nada.

El cupón es el campo cupón del vídeo diecisiete, ahora en el código. El cambio toca tres ficheros. El carrito guarda el cupón y calcula el descuento. El envío, que es gratis a partir de cincuenta euros, pasa a mirar lo que paga el cliente, ya con el descuento. Y el ticket enseña subtotal, descuento, envío y total.

El cambio lo hemos escrito nosotros, y lo presentamos como si lo hubiera generado el modelo. Así sabemos qué fallos tiene. Tiene dos. Uno se ve leyendo un solo fichero. El otro solo aparece cuando sigues el importe de un fichero a otro.

El primero está en el carrito. El descuento se calcula multiplicando y cortando los decimales con int, en vez de redondear. Con un pedido de cincuenta y dos euros con noventa y siete y un cupón del diez por ciento, resta cinco euros con veintinueve. Lo correcto son cinco con treinta. Es un céntimo, pero en cada pedido con cupón.

El segundo está entre ficheros. El envío dice, en su propio comentario, que espera el importe con el descuento ya aplicado. Pero el ticket le sigue pasando el subtotal de antes del descuento, en una línea que el cambio no ha tocado. Cada fichero, leído por separado, parece correcto.

Lo hemos comprobado en local, sin ningún modelo, con un puzle, un juego de mesa y una baraja que van a Jaén. El ticket que sale con el cambio dice: subtotal, cincuenta y dos con noventa y siete; descuento, cinco con veintinueve; envío gratis; y total, cuarenta y siete con sesenta y ocho. El cliente paga menos de cincuenta euros y no paga envío.

Como debería ser: un descuento de cinco con treinta, y un importe de cuarenta y siete con sesenta y siete, que no llega al envío gratis. Así que el envío cuesta cinco euros con noventa y tres, y el total es de cincuenta y tres con sesenta. En cada pedido como este, la tienda regala el envío entero.

Primera forma de revisarlo, la que tienes más a mano: en la misma conversación en la que lo escribió, le dices revisa lo que has hecho. En la demo, la conversación lleva el encargo, el código de partida, la respuesta del autor con el cambio y, al final, la petición de revisión, con los mismos criterios que usará después el revisor independiente.

Fíjate en la respuesta del autor, que hemos escrito a mano. Explica sus decisiones. Dice que trunca el descuento a propósito, para que el cupón nunca reste de más. Y dice que el envío gratis ya mira el importe con descuento, como pedía el encargo. Las dos frases siguen en la conversación cuando le pides que revise.

Aquí está el límite de la autorrevisión. El modelo revisa con su propio razonamiento delante. El truncado ya está justificado como una decisión, así que es fácil que lo dé por bueno. Y el autor cree que el envío ya mira el descuento, porque eso es lo que dijo que había hecho. Corre el riesgo de revisar lo que recuerda haber escrito, y no lo que hay en el código.

La guía de la certificación lo explica así: el modelo conserva el razonamiento con el que generó el código, y en la misma sesión le cuesta poner en duda sus propias decisiones. La documentación de Claude Code apunta a lo mismo cuando habla de su comando de revisión: un revisor que nunca vio tu conversación no se deja llevar por el razonamiento que produjo el código.

Un aviso sobre la demo. No la hemos ejecutado contra Claude, y no medimos cuánto encuentra cada forma de revisar. Lo que te contamos es lo que se espera: que la autorrevisión tienda a dar por buenas las decisiones que ya explicó. Puede encontrar los fallos, o no. El riesgo está en que parte del mismo punto de vista que el autor.

**2 · Un revisor que no vio nada**

La alternativa es separar al que escribe del que revisa. Una segunda instancia de Claude, independiente, que recibe el resultado y no el camino. En la API, eso es simplemente otra llamada con una conversación nueva. Recuerda el vídeo uno: la API no guarda nada entre una llamada y otra. Lo que no va en la petición, para el modelo no existe.

Y aquí eso juega a tu favor. El revisor recibe dos cosas: el diff y los criterios. No recibe el encargo, ni el código de partida, ni la explicación del autor. No sabe que el truncado era intencionado, ni que el autor cree que el envío ya mira el descuento. Para opinar, tiene que leer el código.

En la demo es el script del revisor. Un solo mensaje del usuario, con el diff dentro de su etiqueta, los criterios y la instrucción. El prompt de sistema le dice que revisa código que no ha escrito. Los criterios y la forma del hallazgo son los mismos que en la autorrevisión. Lo único que cambia es lo que cada instancia lleva a cuestas.

¿Qué se espera? Que el revisor vea la línea del int y diga que corta en vez de redondear. Y que lea el comentario del envío, que pide el importe con descuento, y lo compare con la línea del ticket que le pasa el subtotal, que va en el diff como contexto. No lo hemos visto: es lo que se espera de un revisor que solo tiene el código delante.

Los criterios son la otra mitad, y vienen del vídeo dieciséis. Dicen qué se informa: errores en el cálculo de importes, del envío y de los descuentos, fallos de seguridad y datos personales en los logs. Dicen qué se omite: estilo, nombres y costumbres del proyecto. Y separan lo importante de lo menor.

Que digan qué omitir no es un adorno. La documentación de Claude Code lo avisa: un revisor al que le pides encontrar problemas siempre encontrará algo. Y si arreglas todo lo que dice, acabas con capas de abstracción de más y tests para casos que no pueden pasar. Por eso su ejemplo de prompt de revisión termina pidiendo que se salte el estilo.

De ahí sale también cómo leer los resultados. Una lista llena de hallazgos no demuestra que el código esté mal, y una lista vacía no demuestra que esté bien. La documentación del servicio de revisión de Claude Code lo dice de su propia herramienta: una revisión sin hallazgos no significa que el código no tenga errores.

Fuera de la API, Claude Code te da varias formas de tener esa segunda instancia. La más directa es el comando code review. Revisa los cambios de tu rama en un subagente en segundo plano, con su propia ventana de contexto, así que no llena tu conversación. Y funciona en cualquier plan.

Otra es una segunda sesión. La documentación la llama el revisor independiente más fácil que puedes tener: una sesión escribe, otra revisa sin haber visto cómo se escribió, y tú pasas los hallazgos de una a otra. Es la misma idea que el comando, con los mensajes llevados a mano.

Y la tercera, un subagente revisor propio. Es un fichero corto en la carpeta agents, dentro de punto claude, con tres herramientas: read, grep y glob. Puede leer y buscar, pero no editar. La documentación subraya que ese límite lo aplica Claude Code, y no es algo que se le pida en el prompt.

Con el Agent SDK es lo mismo en código, como vimos en el vídeo tres. Un agent definition con su descripción, su prompt con los criterios y tools con esas tres herramientas. Lo único que pasa de quien lo lanza al subagente es el texto del encargo. Y en la demo prohibimos los forks, porque un fork sí heredaría la conversación entera.

**3 · Lo que dice hoy la documentación**

La guía de la certificación va un paso más allá. Dice que una instancia independiente, sin el razonamiento previo, encuentra los problemas sutiles mejor que pedirle al mismo modelo que se revise, o que darle más razonamiento. Conviene saberlo tal como lo plantea la guía. Ahora, lo que dice la documentación a noviembre de dos mil veintiséis.

Esa comparación no está en las páginas que hemos leído. Lo que sí está es la mitad que más importa. La documentación de Claude Code dice que un revisor nuevo ayuda porque no ha visto tu razonamiento. Y lo separa de otra idea: pasarle la misma tarea a un subagente no hace que la respuesta sea mejor.

Y añade un matiz de coste. Por defecto, un subagente es el mismo modelo, o uno más pequeño, con la misma tarea. Ganas trabajo en paralelo o unos ojos nuevos, pero no una respuesta más lista. Cada subagente hace sus propias peticiones, así que la revisión independiente se paga en tokens.

Tampoco dice que la autorrevisión no sirva. La guía de prompts de la plataforma recomienda pedirle al modelo que, antes de terminar, compruebe su respuesta contra unos criterios de prueba, y dice que eso caza errores de forma fiable, sobre todo en código y en matemáticas. Una cosa no quita la otra: comprobar contra unos tests no es lo mismo que releer tus propias decisiones.

Y hay un cambio que conviene conocer con fecha. A noviembre de dos mil veintiséis, la página de uno de los modelos actuales dice que ese modelo ya comprueba su trabajo sin que se lo pidan. Pide quitar instrucciones como usa un subagente para verificar, porque provocan verificación de más. Y dice que lo mismo vale para los pasos de verificación aparte que añadían los harness antiguos.

En cambio, la página de otro de los modelos actuales, cuando habla de los harness de revisión de código, recomienda justo lo contrario: separar el paso que encuentra del paso que filtra. Lo vemos en el capítulo cinco. Son dos modelos distintos, y la documentación no da una receta única para todos.

Así que la lección práctica es esta. La revisión independiente se pone donde aporta algo que el autor no puede darse a sí mismo: no haber visto su razonamiento. No es un paso de verificar con un subagente que se añade a todo por costumbre. Y si dudas de si te compensa, la documentación te dice cómo decidirlo: pruébalo con tus propios casos.

Además, la idea ya es producto. El servicio Code Review de Claude Code, para los planes Team y Enterprise con repositorios en GitHub, revisa cada pull request en cuatro etapas. Primero, encontrar: varios agentes miran en paralelo el diff y el código de alrededor. Después, verificar: un paso aparte contrasta los candidatos con el código y quita los falsos positivos.

Luego, ordenar: lo que queda se deduplica y se ordena por severidad. Y por último, publicar: comentarios en las líneas del pull request y un resumen. La revisión lee el diff y el código de alrededor, sin construir ni ejecutar nada. Y el comando code review con la palabra ultra, todavía en vista previa, lanza una flota de revisores en la nube, y cada hallazgo se reproduce y se verifica de forma independiente.

**4 · Partir la revisión en pasadas**

Hasta aquí, un revisor que mira el cambio entero de una vez. Con tres ficheros pequeños, funciona. Con un cambio de veinte ficheros, una sola pasada tiene dos riesgos, según la guía. El primero ya lo vimos en el vídeo cinco: la atención se reparte, y la revisión comenta un poco de todo sin entrar a fondo en nada.

El segundo es nuevo: hallazgos que se contradicen. En una pasada larga, el revisor puede dar por buena en un fichero una forma de redondear un importe y, unos ficheros después, señalar la misma forma como un fallo. Con hallazgos que se contradicen, quien los lee ya no sabe a cuál hacer caso, y acaba sin fiarse de ninguno.

La solución es la del vídeo cinco, y aquí solo la recordamos. Una pasada por fichero, que ve ese fichero, su parte del diff y nada más, para los problemas locales. Y una pasada aparte de integración, que ve todos los ficheros y lo que ya encontraron las pasadas locales, para el flujo de datos entre ellos.

Lo nuevo de hoy es que cada pasada es una instancia independiente. Cada llamada empieza de cero, y ninguna ha visto escribir el código. En la demo, la función revisar por fichero hace una llamada por cada fichero cambiado, con los mismos criterios, y junta todos los hallazgos con la misma forma.

¿Qué se espera de cada carril? La pasada del carrito tiene a su alcance el redondeo: el int está en su fichero. La del envío ve un cambio de nombre y un comentario nuevo, y no tiene ningún fallo dentro. La del ticket, como mucho, puede sospechar del orden de las líneas. Pero no sabe qué espera el envío: ese contrato está en otro fichero.

La pasada de integración tiene otra pregunta. Su prompt le pide seguir el importe del pedido de un fichero a otro: quién lo calcula, quién lo pasa y qué espera quien lo recibe. El carrito calcula el subtotal y el descuento por separado. El ticket le pasa al envío el subtotal. Y el envío espera el importe con descuento. Ahí está el fallo.

Fíjate en dos detalles del prompt. Recibe los hallazgos locales, para no repetirlos: su trabajo es lo que ninguna pasada por fichero puede ver. Y las pasadas no se contradicen porque no se pisan, cada una tiene su terreno. Si aun así algo se repite, lo quitamos después, al repartir. En total son cuatro llamadas: tres por fichero y una de integración.

¿Qué dice de esto la documentación? A noviembre de dos mil veintiséis, el patrón por fichero sí está. Los workflows de Claude Code traen un ejemplo que lanza un revisor por fichero y pasa todos los hallazgos a un agente que los ordena y quita los duplicados. Y el servicio Code Review busca con varios agentes en paralelo y después verifica y ordena.

Lo que no aparece en esas páginas es una pasada de integración que siga el flujo de datos entre ficheros. Esa pasada, y las dos razones, la atención repartida y los hallazgos que se contradicen, son de la guía. Las enseñamos porque nuestro fallo del envío solo lo puede ver una revisión que tenga delante el carrito, el ticket y el envío a la vez.

**5 · Cada hallazgo, con su confianza**

Última pieza. Ya tienes hallazgos de cuatro pasadas, y no todos valen lo mismo. Unos son claros y graves. Otros son una sospecha. Si los mandas todos como comentarios al pull request, lo llenas de ruido. Si tiras las sospechas, se te escapa algún fallo de verdad. La salida es que cada hallazgo traiga su confianza.

Por eso, en la demo, cada hallazgo es una ficha con seis campos. Fichero y línea, para saber dónde. Problema, en una frase. Severidad: importante o menor. Confianza: alta, media o baja. Y evidencia: lo que en el código lo muestra, en una o dos frases. La forma la fija un esquema JSON con salida estructurada, como en el vídeo diecisiete.

Fíjate en lo que no tiene: un campo de razonamiento. La documentación de la plataforma avisa de que pedir el razonamiento en la salida, por ejemplo en un campo así dentro de un JSON, puede provocar una negativa en los modelos actuales. Lo que sí puedes pedir es una explicación breve o la evidencia de un resultado. Por eso el campo se llama evidencia.

Ahora, la instrucción. Cuando pides confianza, la tentación es decirle al revisor que solo informe de lo que tenga claro. A noviembre de dos mil veintiséis, la página de ese otro modelo actual del capítulo tres recomienda lo contrario en el paso que encuentra: informar de todo, también de lo dudoso, con su confianza y su severidad, porque un paso de verificación aparte se encargará de filtrar.

Y explica por qué. Con frases como sé conservador o solo problemas graves, ese modelo puede investigar igual de a fondo y luego no informar de lo que queda por debajo del listón. La precisión suele subir, pero se escapan fallos. Separar al que busca del que filtra le deja a cada paso un solo trabajo: el primero intenta cubrirlo todo, y el segundo descarta.

Con la ficha completa, repartir es una tabla. Confianza alta, al pull request, como comentario. Confianza media, a una verificación aparte. Si es importante y la confianza es baja, a una persona, porque equivocarse ahí cuesta más que su tiempo. Y las menores con confianza baja, también a verificación. Esta tabla es una decisión nuestra, no de la documentación: ajústala a tu equipo.

Lo hemos ejecutado en local, sin API, con seis hallazgos escritos a mano, no sacados de ningún modelo. Tres hacen de pasadas por fichero y tres, de pasada de integración. Uno de los de integración repite el truncado del carrito, en la misma línea, así que al unirlos se quita. Quedan cinco.

Al pull request van dos: el descuento truncado y el envío decidido antes del descuento, los dos importantes y con confianza alta. A verificación van dos menores: que el cupón acepta cualquier porcentaje y que un cupón que resta cero no sale en el ticket. Y a una persona va uno: si el cupón debe restar también del envío. Eso no lo decide el código: es una decisión de negocio.

La verificación también es otra instancia. En el script de verificar, cada hallazgo dudoso va en una llamada nueva, con los ficheros y una pregunta: mirando el código, ¿es cierto? Responde confirmado, descartado o dudoso, con su evidencia. Lo que sigue dudoso pasa a una persona. Esa llamada tampoco la hemos ejecutado contra Claude.

Un aviso importante. La confianza que declara el modelo sirve para ordenar y repartir, pero no es una probabilidad medida. Ninguna de las páginas que hemos leído promete que esté calibrada. Comprobar con tus propios casos si la confianza alta acierta de verdad más que la baja es un trabajo aparte, y lo vemos en el vídeo veinticinco.

La idea también está en Claude Code. El comando code review acepta un nivel de esfuerzo. En el nivel bajo informa de los hallazgos de los que está más seguro, y ves menos falsos positivos. Del nivel medio hacia arriba, amplía la cobertura. Es el mismo equilibrio entre cubrir y filtrar, convertido en una opción del comando.

**6 · Repaso y práctica**

Cuatro ideas para llevarte. El que escribe revisa con su razonamiento a cuestas, así que la revisión que cuenta la hace otra instancia, que solo recibe el diff y los criterios. Esos criterios dicen también qué omitir. Una revisión grande se parte en pasadas por fichero y una de integración que sigue los datos entre ficheros. Y cada hallazgo trae severidad, confianza y evidencia, para repartirlo.

Tres preguntas para comprobar que lo tienes. Una: ¿por qué el revisor independiente no recibe la explicación del autor, si le daría más contexto? Dos: en nuestro cupón, ¿qué pasada podía encontrar el envío gratis que no tocaba, y por qué no las otras? Tres: ¿por qué el paso que encuentra no debería filtrar por confianza, si después hay un paso que verifica?

La práctica. Pídele a Claude un cambio que toque al menos tres ficheros tuyos. En la misma conversación, pídele que lo revise. Después abre una sesión nueva, pásale solo el diff y tus criterios, y pide hallazgos con severidad, confianza y evidencia. Compara las dos listas y apunta qué encontró cada una y qué se dejó.

En el siguiente vídeo abrimos el bloque de contexto y fiabilidad: qué hacer para que, en una conversación larga, no se pierda lo importante.

</details>

