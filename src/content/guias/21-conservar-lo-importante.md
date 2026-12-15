---
title: "Vídeo 21 · Conservar lo importante"
description: "Cómo mantener los datos que importan a lo largo de una conversación larga sin fiarse de que el resumen los conserve: un bloque de hechos por incidencia, resultados de herramienta recortados y datos estructurados entre agentes."
ruta: "claude-certified-architect"
orden: 21
duracion: "20 min"
video: "21-conservar-lo-importante.mp4"
subtitulos: "/subtitulos/claude-certified-architect/21-conservar-lo-importante.es.vtt"
---

Cómo mantener los datos que importan a lo largo de una conversación larga sin fiarse de que el resumen los conserve: un bloque de hechos por incidencia, resultados de herramienta recortados y datos estructurados entre agentes.

<p class="guia__nota">Dura 20 min. Los títulos de cada capítulo saltan a ese punto del vídeo.</p>

> **Sobre la demo:** las llamadas a la API están sin ejecutar contra Claude, y el vídeo no dice qué contesta el modelo. Las cifras (campos, caracteres, hechos) salen de ejecutar `medir.py`, que es Python local. El resumen vago y los hallazgos de ejemplo están escritos a mano: no son salidas de un modelo.

## Resumen por capítulos

### 1 · Lo que no va en la petición no existe

<p><button type="button" class="ir-a" data-t="18">▶ Ir a 0:18</button></p>

- **El síntoma:** un agente de soporte que funciona bien le dice a una clienta, en una conversación larga, que le devolverán «el importe acordado». No dice cuánto, porque ya no lo sabe. No es un fallo del modelo, sino de cómo se construye lo que el modelo lee en cada vuelta.
- **La regla que lo explica todo:** la API de mensajes no guarda estado. En cada petición mandas la conversación entera, desde el primer mensaje. Lo que no va en la petición, para el modelo no existe.
- Por eso se reenvía el historial completo: si en el turno 20 mandas solo la última pregunta, el modelo no sabe de qué pedido hablas ni qué prometiste en el turno 8.
- **Y tiene un coste:** todo cuenta en la ventana de contexto (el máximo de tokens que el modelo puede leer en una petición): el prompt de sistema, cada mensaje, las definiciones de herramientas y sus resultados. Cada turno hace la petición un poco más grande.
- **El caso:** Lucía escribe al soporte por dos asuntos. El pedido 1042 llegó con una taza rota y quiere devolver solo la taza. El 1043, unos auriculares para un regalo, va con retraso.
- **Quedan cerrados dos datos:** una devolución parcial de **12,90 €**, a la misma tarjeta y no en vale; y una fecha, los auriculares llegan el **viernes 27 de noviembre**. Luego Lucía sigue preguntando (dirección, factura, si tiene que mandar la taza) y la conversación se alarga.
- **El plan:** ver qué les pasa a esos datos al resumir, por qué la posición y los resultados de herramienta lo agravan, y tres defensas: un bloque de hechos del caso, un recorte de lo que devuelven las herramientas y un formato para pasar datos entre agentes.

### 2 · Lo que se pierde al resumir

<p><button type="button" class="ir-a" data-t="151">▶ Ir a 2:31</button></p>

- **Resumir:** cuando la conversación no cabe o sale cara, se resumen los turnos antiguos y se manda el resumen en su lugar; los recientes se quedan tal cual.
- **El problema es qué entiende un resumen por importante.** Cuenta la historia (quién escribió, qué le pasaba, cómo quedó), y para eso los datos exactos sobran. Importes, porcentajes, fechas y lo que el cliente esperaba acaban en frases vagas.
- *Un resumen escrito a mano para enseñar la forma del problema:* «un artículo llegó dañado y se acordó una devolución parcial; el otro va con retraso y tiene nueva fecha para esta semana; no quiere un vale». Todo es verdad, y con él no se puede contestar cuánto se devuelve ni qué día llegan los auriculares. Los 12,90 € son «una devolución parcial», el viernes 27 es «esta semana» y los números de pedido han desaparecido.
- **Con cada etapa, peor.** Si la conversación se vuelve a llenar, se resume el resumen: la «devolución parcial» puede quedar en «una incidencia resuelta». Cada pasada pule los detalles y ninguna los devuelve.
- **Otra forma de hacer sitio, la ventana deslizante.** En vez de resumir, se mandan solo los últimos mensajes y lo anterior se cae entero. Con los resultados de búsqueda se hace lo mismo: se quedan los más recientes. Es barata y fácil de predecir, pero no distingue un saludo de un importe. Con los nueve últimos mensajes de la conversación de Lucía, los 12,90 € de los turnos 2 y 4 quedan fuera.
- **La diferencia:** con el resumen el dato queda borroso; con la ventana, no está.
- Cuando el dato no está en la petición, el modelo no tiene de dónde sacarlo.
- **La regla de diseño:** un resumen sirve para conservar el hilo, no los datos. Los datos que no se pueden perder tienen que vivir en otro sitio.

### 3 · La posición y lo que se acumula

<p><button type="button" class="ir-a" data-t="306">▶ Ir a 5:06</button></p>

- **¿Y si no resumo y lo mando todo?** Dos razones para no fiarse: dónde queda cada dato en una entrada larga, y qué la llena.
- **La guía de la certificación** dice que, en una entrada larga, el modelo aprovecha mejor lo del principio y lo del final que lo del medio. A ese efecto se le suele llamar «perdido en el medio» (*lost in the middle*). La fecha prometida a Lucía se dijo en el turno 8 y queda cada vez más enterrada.
- **La documentación no dice exactamente eso.** En las páginas leídas (noviembre de 2026) la expresión no aparece. Aparecen dos ideas distintas:
  - **Tamaño, no posición:** según crece el número de tokens, bajan la precisión y la capacidad de recordar (*context rot*). Más contexto no es automáticamente mejor: qué entra importa tanto como cuánto cabe.
  - **Orden:** con documentos largos, ponlos arriba y la pregunta al final. Según las pruebas de la propia documentación, la pregunta al final puede mejorar la calidad hasta un 30 %, sobre todo con varios documentos.
- **Para diseñar, las tres empujan igual:** no dejes un dato crítico enterrado en mitad del historial. Súbelo a un sitio fijo y visible, y deja la pregunta para el final.
- **Lo que llena el contexto:** en un agente con herramientas, cada resultado se queda en la conversación y se reenvía en todas las peticiones siguientes. Un agente de muchos turnos puede agotar la ventana antes de terminar.
- **El pedido 1042 tal como lo guarda la tienda:** 79 campos (clienta, dirección, lotes y almacenes, pago, movimientos del transportista, etiquetas internas), 1860 caracteres. Para contestar a Lucía hacen falta seis.
- El agente consulta un pedido seis veces, porque Lucía va y vuelve entre los dos: **9645 caracteres** de resultados en el historial, casi todos datos que nadie ha pedido. Y los campos de más no son neutros: entierran el dato que importa y adelantan el momento de resumir.

### 4 · El bloque de hechos del caso

<p><button type="button" class="ir-a" data-t="490">▶ Ir a 8:10</button></p>

- **Separar la conversación de los hechos.** La conversación puede resumirse; los hechos, no. Los hechos salen del historial a un bloque propio que mantiene tu programa y que entra en cada petición.
- **Qué es un hecho del caso:** un dato que, si cambia una cifra, cambia la respuesta. El importe, la fecha prometida, el número de pedido, la vía del reembolso. No entra que Lucía saludó o preguntó por la factura.
- **Cada hecho, cuatro cosas:** el dato, su valor, de dónde sale y de qué día es. El origen y la fecha te dejan saber, tres días después, si el dato sigue siendo de fiar.
- **Lo rellena tu programa cuando el dato aparece**, no el resumen después. El importe, cuando la herramienta de pedidos lo devuelve; la fecha, cuando se ejecuta la herramienta que reprograma el envío. Las promesas y aprobaciones pasan por herramientas, así que tu código las ve pasar.
- **Una capa por incidencia.** Si mezclas los datos de dos asuntos en una lista, acabas con un importe que no sabes de qué pedido es. Cada incidencia tiene su sección, con su pedido y su tipo.
- **El bloque del caso:** dos incidencias, cinco hechos, **454 caracteres**, menos de la cuarta parte de un solo pedido sin recortar. Y dentro está lo que el resumen había perdido: 12,90 € y 27 de noviembre, cada uno con su pedido.
- **Dónde va (decisión de la demo):**
  1. Prompt de sistema: primero las instrucciones, detrás el bloque de hechos.
  2. Mensajes: el resumen de lo antiguo, los últimos turnos tal cual y, al final, la pregunta de la clienta.
- Los hechos quedan al principio, en un sitio fijo, y la pregunta al final. El resumen puede ser todo lo vago que quiera. Al volver a resumir, el bloque no pasa por el resumen: tu programa lo reescribe entero.
- **Se actualiza, no se acumula.** Si la entrega se retrasa otra vez, la fecha se sustituye en su sitio, con su nuevo origen y su nueva fecha. Un bloque con dos fechas para la misma entrega es peor que no tener bloque.
- **Dos pruebas, sin ejecutar todavía:** pedirle al modelo que resuma la parte antigua (para ver qué conserva un resumen de verdad) y hacer la misma pregunta sobre el resumen vago con y sin el bloque. Lo que hay que mirar es si aparecen los 12,90 € y el 27 de noviembre.

### 5 · Recortar, y pasar datos entre agentes

<p><button type="button" class="ir-a" data-t="682">▶ Ir a 11:22</button></p>

- **Recortar en la frontera:** el momento en que el resultado de una herramienta va a entrar en la conversación. Una vez dentro, se reenvía siempre.
- `recortar` se queda con los campos que el agente necesita para razonar (número, estado, total, entrega prevista, estado e importe de la devolución) y deja fuera el resto. Medido al ejecutar el código:

| | Sin recortar | Recortado |
|---|---|---|
| Pedido 1042 | 79 campos, 1860 caracteres | 6 campos, 163 caracteres |
| Las seis consultas | 9645 caracteres | 957 caracteres (una décima parte) |

- **La documentación pide lo mismo** al diseñar herramientas: respuestas con solo lo que tiene valor, los campos que el modelo necesita para decidir el paso siguiente, porque las respuestas hinchadas gastan contexto y esconden lo que importa. Si la herramienta es tuya, recorta dentro; si no, al recibir.
- **Precaución:** recortar es decidir qué no verá el modelo, y depende de la tarea. Para una devolución hace falta el importe; para una queja de reparto, los movimientos del transportista. Si necesita algo que quitaste, que pueda pedirlo: mejor una segunda consulta concreta que 79 campos por si acaso.
- **Entre agentes** (solo qué se pasan, no cómo se coordinan): un agente busca en los pedidos enteros, en su propio contexto; otro redacta la respuesta y solo recibe lo que le devuelve el primero. Su contexto es pequeño a propósito, así que lo que le llega tiene que ser denso: datos, no un relato.
- **El error típico:** que el primero devuelva su razonamiento («he consultado el pedido, he visto que había una devolución, parece que el importe…»). El segundo tiene que volver a sacar la cifra de una frase, la misma operación en la que un resumen pierde cifras.
- **La alternativa: datos estructurados.** El buscador contesta con un JSON que cumple un esquema: una lista de hallazgos, cada uno con seis campos obligatorios (pedido, dato, valor, origen, fecha y método). No hay sitio para párrafos.
- **Los metadatos** (origen, fecha, método) son lo que el redactor no puede reconstruir. Con ellos decide: si el importe viene del sistema, lo afirma; si solo lo recuerda la clienta, lo dice con cautela o pide confirmación; si dos datos se contradicen, sabe cuál es más reciente y de dónde sale cada uno.
- **El orden de la entrada del redactor:** primero los hallazgos, una línea por dato; debajo el detalle, con un encabezado por pedido; al final, el encargo. Lo esencial arriba, el detalle localizable por secciones y lo que hay que hacer al final.
- **Medido con los hallazgos escritos a mano:** el buscador lee 3215 caracteres de pedidos y al redactor le llegan 687. Qué devuelve y qué redacta de verdad cada agente está sin ejecutar.

### 6 · Lo que hoy hace la plataforma por ti

<p><button type="button" class="ir-a" data-t="932">▶ Ir a 15:32</button></p>

Lo anterior lo haces tú en tu código, y es lo que hay que saber hacer. Esto es lo que ofrece la plataforma a noviembre de 2026; los estados cambian.

| Ayuda | Qué hace | Estado |
|---|---|---|
| Compactación | El servidor sustituye los turnos antiguos por un resumen que escribe el modelo. Dos modalidades: tú decides cuándo, o automática al pasar un umbral de tokens | Beta |
| Edición de contexto | En vez de resumir, borra: pasado un umbral, retira los resultados de herramienta más antiguos y deja un aviso en su lugar | Beta |
| Herramienta de memoria | Un directorio de ficheros donde el modelo crea, lee, actualiza y borra notas que duran entre conversaciones. Funciona en el cliente: tu aplicación ejecuta la operación y decide dónde se guarda | Estable |
| Hilos de mensajes | La API guarda la conversación un tiempo corto y cada petición manda solo lo nuevo. El hilo caduca, así que tu aplicación tiene que conservar todos los mensajes | Beta |

- **La compactación sigue siendo un resumen.** La documentación contempla que deje fuera algo que un turno posterior necesita, y te deja escribir tus propias instrucciones de resumen para decir qué conservar. Es una ayuda, no una garantía: el bloque de hechos sigue haciendo falta.
- **Compactación más memoria:** la documentación propone combinarlas. La compactación mantiene pequeño el contexto activo y la memoria conserva lo que tiene que sobrevivir al resumen. Es la idea del bloque de hechos con otro nombre.
- **En Claude Code:** compacta solo al acercarse al límite; `/compact` con instrucciones hace que el resumen conserve lo que tú eliges; `/context` enseña qué ocupa la ventana.
- **La misma idea que el bloque de hechos:** tras compactar, el `CLAUDE.md` de la raíz del proyecto no sale del resumen, sino que se vuelve a leer del disco y entra entero. Lo que no puede perderse vive fuera de la conversación.

### 7 · Repaso y práctica

<p><button type="button" class="ir-a" data-t="1105">▶ Ir a 18:25</button></p>

- **Cuatro ideas:**
  - Lo que no va en la petición no existe, y lo que va, cuenta.
  - Un resumen conserva el hilo, no las cifras, y una ventana deslizante, solo lo reciente.
  - Los hechos del caso viven en un bloque aparte, por incidencia, que tu programa escribe en cada petición.
  - Lo que llega de una herramienta o de otro agente se recorta y se estructura en la frontera, con su origen y su fecha.
- **Tres preguntas para comprobar que lo tienes:**
  1. Tu agente resume cada veinte turnos y, tras el segundo resumen, ya no sabe el importe de una devolución. ¿Dónde tenía que estar ese dato y quién tenía que haberlo escrito?
  2. Una clienta abre en la misma conversación una devolución y una reclamación por un cobro. ¿Cómo organizas sus datos para que no se mezclen?
  3. Un agente le pasa a otro tres párrafos contando cómo buscó. ¿Qué le pedirías que devolviera, y con qué metadatos?
- **Práctica:** coge una herramienta tuya que devuelva muchos campos, escribe su función de recorte y mide los caracteres antes y después. Luego monta un bloque de hechos para una conversación con dos asuntos, resúmela a mano de la forma más vaga que puedas y comprueba que con el bloque se contesta una pregunta de importe y de fecha sin mirar el historial.
- **Próximo vídeo:** el 22, escalar o resolver. Cuándo el agente de soporte resuelve solo y cuándo pasa el caso a una persona.

## Código y comandos

El código de la demo, en Python. Lo de esta sección se ejecuta en local, sin API; las llamadas a la API que lo usan están sin ejecutar.

### Recortar el resultado de una herramienta

La lista de campos útiles y la función que se queda solo con ellos antes de que el resultado entre en la conversación.

```python
CAMPOS_UTILES = [
    "numero", "estado", "total",
    "transporte.entrega_prevista", "devolucion.estado", "devolucion.importe",
]


def leer(dato, ruta: str):
    """Lee un campo por su ruta con puntos: "devolucion.importe"."""
    for clave in ruta.split("."):
        dato = dato.get(clave) if isinstance(dato, dict) else None
    return dato


def recortar(pedido: dict, campos=CAMPOS_UTILES) -> dict:
    """Se queda con los campos que el agente necesita para razonar. El resto no entra."""
    return {ruta: leer(pedido, ruta) for ruta in campos}
```

### El bloque de hechos: apuntar y escribir

```python
def apuntar(incidencia: dict, dato: str, valor: str, origen: str, fecha: str) -> None:
    """Apunta un hecho con su origen y su fecha. Si el dato ya estaba, lo sustituye."""
    hechos = [h for h in incidencia["hechos"] if h["dato"] != dato]
    hechos.append({"dato": dato, "valor": valor, "origen": origen, "fecha": fecha})
    incidencia["hechos"] = hechos


def bloque_hechos(incidencias: list[dict]) -> str:
    """El bloque que va en cada petición. Una sección por incidencia."""
    lineas = ["<hechos_del_caso>"]
    for n, inc in enumerate(incidencias, start=1):
        lineas.append(f"## Incidencia {n} · pedido {inc['pedido']} · {inc['tipo']}")
        for h in inc["hechos"]:
            lineas.append(f"- {h['dato']}: {h['valor']} ({h['origen']}, {h['fecha']})")
    lineas.append("</hechos_del_caso>")
    return "\n".join(lineas)
```

- `apuntar` quita el valor anterior de ese dato antes de añadir el nuevo: el bloque se actualiza, no se acumula.
- En un agente real, el programa llama a `apuntar` cuando la herramienta devuelve el pedido o cuando se reprograma el envío.

El bloque del caso de Lucía:

```text
<hechos_del_caso>
## Incidencia 1 · pedido 1042 · devolución parcial
- artículo devuelto: Taza de gres azul (sistema de pedidos, 2026-11-23)
- importe a devolver: 12,90 EUR (sistema de pedidos, 2026-11-23)
- vía del reembolso: misma tarjeta, no vale (clienta, 2026-11-23)
## Incidencia 2 · pedido 1043 · retraso
- entrega prometida: 2026-11-27 (agente de soporte, 2026-11-24)
- motivo de la urgencia: es un regalo (clienta, 2026-11-24)
</hechos_del_caso>
```

### Montar la petición: hechos arriba, pregunta al final

Los argumentos de `messages.create`: instrucciones y bloque de hechos en el prompt de sistema; resumen, turnos recientes y pregunta en los mensajes. `MODELO` es el que uses.

```python
INSTRUCCIONES = "Eres el agente de soporte de la tienda. Responde en español, breve y exacto."
USA_HECHOS = "Los importes, las fechas y los números de pedido se toman de <hechos_del_caso>."


def montar_peticion(resumen: str, recientes: list[dict], pregunta: str,
                    incidencias: list[dict] | None = None) -> dict:
    """Devuelve los argumentos de messages.create. Sin incidencias, no hay bloque."""
    sistema = [{"type": "text", "text": INSTRUCCIONES}]
    if incidencias:
        hechos = USA_HECHOS + "\n" + bloque_hechos(incidencias)
        sistema.append({"type": "text", "text": hechos})
    mensajes = [{"role": "user", "content": f"<resumen>\n{resumen}\n</resumen>"}]
    mensajes += recientes + [{"role": "user", "content": pregunta}]
    return {"model": MODELO, "max_tokens": 16000, "system": sistema, "messages": mensajes}
```

### Hallazgos estructurados entre agentes

```python
CAMPOS = ["pedido", "dato", "valor", "origen", "fecha", "metodo"]
HALLAZGO = {
    "type": "object",
    "properties": {campo: {"type": "string"} for campo in CAMPOS},
    "required": CAMPOS,
    "additionalProperties": False,
}
ESQUEMA = {
    "type": "object",
    "properties": {"hallazgos": {"type": "array", "items": HALLAZGO}},
    "required": ["hallazgos"],
    "additionalProperties": False,
}
```

El buscador lo pide con `output_config={"format": {"type": "json_schema", "schema": ESQUEMA}}`. Lo que recibe el redactor:

```python
def entrada_redactor(hallazgos: list[dict], encargo: str) -> str:
    """Lo único que recibe el agente que redacta: no ve los pedidos enteros."""
    partes = ["# Hallazgos"] + [linea_hallazgo(h) for h in hallazgos]
    partes.append("# Detalle")
    for pedido in dict.fromkeys(h["pedido"] for h in hallazgos):
        partes += seccion_pedido(pedido, hallazgos)
    partes += ["# Encargo", encargo]
    return "\n".join(partes)
```

### python3 medir.py

```text
pedido 1042 entero:    79 campos, 1860 caracteres
pedido 1042 recortado: 6 campos, 163 caracteres
6 consultas sin recortar: 9645 caracteres
6 consultas recortadas:   957 caracteres
bloque de hechos: 2 incidencias, 5 hechos, 454 caracteres
petición sin hechos: 1 bloques en system, 4 mensajes
petición con hechos: 2 bloques en system, 4 mensajes
el buscador lee 3215 caracteres; al redactor le llegan 687
```

Son caracteres del JSON en una línea, no tokens. Para contar tokens hace falta la API (`client.messages.count_tokens`).

## Fuentes

- [Working with messages](https://platform.claude.com/docs/en/build-with-claude/working-with-messages): la API no guarda estado; hilos de mensajes (beta).
- [Context windows](https://platform.claude.com/docs/en/build-with-claude/context-windows): qué cuenta en la ventana y *context rot*.
- [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices): documentos largos arriba y pregunta al final, metadatos de origen y estado en formatos estructurados.
- [Define tools](https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools): resultados de herramienta con solo lo útil.
- [Manage tool context](https://platform.claude.com/docs/en/agents-and-tools/tool-use/manage-tool-context): los resultados acumulados consumen la ventana.
- [Compaction](https://platform.claude.com/docs/en/build-with-claude/compaction): las dos modalidades y las instrucciones propias de resumen.
- [Context editing](https://platform.claude.com/docs/en/build-with-claude/context-editing): borrado de resultados de herramienta.
- [Memory tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool): memoria entre conversaciones, en el cliente.
- [Claude Code · Context window](https://code.claude.com/docs/en/context-window): `/compact`, `/context` y qué vuelve tras compactar.
- Vídeos relacionados de la serie: 1 (el bucle y la API sin estado), 17 (salida estructurada) y 22 (escalar o resolver).

## Transcripción

<details>
<summary>Ver la transcripción de la locución</summary>

Texto de la locución tal como se dice en el vídeo (los nombres de fichero y de campo se leen en voz alta: «punto md» es <code>.md</code>).

**1 · Lo que no va en la petición no existe**

Tienes un agente de soporte que funciona bien. Contesta preguntas sueltas, consulta pedidos, tramita devoluciones. Y un día, en una conversación larga, le dice a una clienta que le van a devolver «el importe acordado». No dice cuánto, porque ya no lo sabe.

Ese fallo no es del modelo. Es de cómo se construye lo que el modelo lee en cada vuelta. De eso va este vídeo: de qué se pierde cuando una conversación crece o se resume, y de cómo guardar aparte los datos que no se pueden perder.

Empezamos por la regla que lo explica todo. La API de mensajes no guarda estado. No recuerda la llamada anterior. En cada petición mandas la conversación entera, desde el primer mensaje, y con eso responde el modelo. Lo que no va en la petición, para el modelo no existe.

Por eso mandar el historial completo no es un capricho. Si en el turno veinte envías solo la última pregunta, el modelo no sabe de qué pedido hablas ni qué prometiste en el turno ocho. La coherencia de una conversación la pones tú, reenviando todo lo anterior cada vez.

Y eso tiene un coste. Todo lo que mandas cuenta en la ventana de contexto: el prompt de sistema, cada mensaje, las definiciones de las herramientas y también los resultados que devuelven. Cada turno nuevo hace la petición un poco más grande que la anterior.

Nuestro caso de hoy. Lucía escribe al soporte de la tienda por dos asuntos. El pedido mil cuarenta y dos le llegó con una taza rota, y quiere devolver solo la taza. Y el pedido mil cuarenta y tres, unos auriculares que son un regalo, va con retraso.

En la conversación quedan cerradas dos cosas. Una devolución parcial de doce euros con noventa, a la misma tarjeta y no en un vale. Y una fecha: los auriculares llegan el viernes veintisiete de noviembre. Después Lucía sigue preguntando, por la dirección, por la factura, por si tiene que mandar la taza. La conversación se alarga.

El plan es este. Primero, ver qué les pasa a esos dos datos cuando la conversación se resume. Después, por qué la posición y los resultados de herramienta agravan el problema. Y luego construir tres defensas: un bloque de hechos del caso, un recorte de lo que devuelven las herramientas, y un formato para pasar datos de un agente a otro.

**2 · Lo que se pierde al resumir**

Cuando la conversación ya no cabe, o empieza a salir cara, la solución de siempre es resumir. Coges los turnos antiguos, pides un resumen y, a partir de ahí, mandas el resumen en lugar de esos mensajes. Los turnos recientes se quedan tal cual.

El problema es qué entiende un resumen por importante. Un resumen cuenta la historia: quién escribió, qué le pasaba, cómo quedó. Y para contar una historia, los datos exactos sobran. Los importes, los porcentajes, las fechas y lo que el cliente dijo que esperaba acaban convertidos en frases vagas.

Mira este resumen de nuestro caso. Lo hemos escrito nosotros a mano, para enseñar la forma del problema; no es la salida de ningún modelo. Dice que un artículo llegó dañado y se acordó una devolución parcial. Que el otro pedido va con retraso y tiene nueva fecha para esta semana. Y que la clienta no quiere un vale.

Todo lo que dice es verdad. Y con él no se puede contestar a lo que Lucía pregunta a continuación: cuánto me devolvéis exactamente y qué día llegan los auriculares. Doce euros con noventa se ha quedado en una devolución parcial. El viernes veintisiete, en esta semana. Y los dos números de pedido han desaparecido.

Con cada etapa va a peor. La conversación sigue, vuelve a llenarse y se resume otra vez: ahora se resume el resumen. Lo que en la primera pasada era una devolución parcial, en la segunda puede quedarse en una incidencia resuelta. Cada pasada pule un poco más los detalles, y ninguna los devuelve.

Y cuando el dato ya no está en la petición, el modelo no tiene de dónde sacarlo: no puede leer lo que no le mandas. Qué contesta entonces lo veremos al ejecutar la demo. Lo que sí sabemos ya es que la cifra exacta no puede salir de esa conversación.

Hay otra forma de hacer sitio, y la guía también la nombra: la ventana deslizante. Mandas solo los últimos turnos, por ejemplo los nueve últimos, y lo anterior se cae entero, sin resumir. Con los resultados de búsqueda es igual: te quedas con los más recientes y sueltas el resto. Es barata y fácil de predecir, pero no distingue. El importe de la taza se dijo en el segundo turno y en el cuarto, así que sale de la ventana igual que el saludo. El resumen deja el dato borroso. La ventana lo deja fuera.

La conclusión de este capítulo es una regla de diseño. Un resumen sirve para conservar el hilo de la conversación, y una ventana, para conservar lo reciente. Ninguno de los dos sirve para conservar datos. Los datos que no se pueden perder tienen que vivir en otro sitio, y enseguida vemos cuál.

**3 · La posición y lo que se acumula**

Podrías pensar: entonces no resumo, lo mando todo, que la ventana es grande. Hay dos razones para no fiarse de eso. La primera tiene que ver con dónde queda cada dato dentro de una entrada larga. La segunda, con qué es lo que la llena.

La guía de la certificación lo plantea así: en una entrada larga, el modelo aprovecha mejor lo que está al principio y lo que está al final que lo que queda en medio. A ese efecto se le suele llamar perdido en el medio. En nuestro caso, la fecha prometida a Lucía se dijo en el turno ocho, y cuanto más sigue la conversación, más enterrada queda.

Conviene saber qué dice la documentación, porque no dice exactamente eso. En las páginas que hemos leído para este vídeo, a noviembre de dos mil veintiséis, la expresión perdido en el medio no aparece. Lo que aparece son dos ideas distintas, y merece la pena no mezclarlas.

La primera es de tamaño, no de posición. La página sobre la ventana de contexto dice que, según crece el número de tokens, bajan la precisión y la capacidad de recordar, y lo llama context rot. Y saca una consecuencia: más contexto no es automáticamente mejor, y elegir qué entra importa tanto como cuánto cabe.

La segunda es una recomendación de orden, para entradas con documentos largos. La guía de buenas prácticas de prompts dice que pongas los documentos largos arriba y la pregunta al final. Y da un dato de sus propias pruebas: la pregunta al final puede mejorar la calidad de la respuesta hasta un treinta por ciento, sobre todo con varios documentos.

Para diseñar, las tres cosas empujan en la misma dirección. No dejes un dato crítico enterrado en mitad de un historial largo esperando que el modelo lo encuentre. Si importa, súbelo a un sitio fijo y visible. Y deja la pregunta para el final.

Segunda razón: qué llena el contexto. En un agente con herramientas, cada consulta devuelve un bloque de datos, ese bloque se queda en la conversación y se reenvía en todas las peticiones siguientes. La documentación lo avisa: los resultados acumulados consumen la ventana, y un agente de muchos turnos puede agotarla antes de terminar.

Mira el pedido mil cuarenta y dos tal como lo guarda el sistema de la tienda. La clienta, la dirección, cada línea con su lote y su almacén, el pago, cada movimiento del transportista, etiquetas internas. Setenta y nueve campos. En texto, mil ochocientos sesenta caracteres. Para contestar a Lucía hacen falta seis campos.

Y no se consulta una vez. En esta conversación el agente mira un pedido seis veces, porque Lucía va y vuelve entre los dos. Sin tocar nada, eso son nueve mil seiscientos cuarenta y cinco caracteres de resultados dentro del historial. Casi todo son datos que nadie ha pedido: el lote de los filtros, el riesgo de fraude, la campaña de otoño.

Lo que gastas no guarda relación con lo que te aporta. Mandas setenta y nueve campos en cada petición para usar seis. Y los campos de más no son neutros: son el relleno que entierra el dato que sí importaba, y el que adelanta el momento de tener que resumir.

**4 · El bloque de hechos del caso**

Vamos con el arreglo. La idea es separar dos cosas que hasta ahora viajaban juntas: la conversación y los hechos. La conversación puede resumirse. Los hechos, no. Así que los hechos salen del historial y van a un bloque propio, que mantiene tu programa y que entra en cada petición.

Un hecho del caso es un dato en el que, si cambia una cifra, cambia la respuesta. El importe de la devolución. La fecha prometida. El número de pedido. La vía del reembolso que pidió la clienta. No entra ahí que Lucía saludó, ni que preguntó por la factura.

En la demo, cada hecho son cuatro cosas: el dato, su valor, de dónde sale y de qué día es. Importe a devolver, doce euros con noventa, sistema de pedidos, veintitrés de noviembre. El origen y la fecha parecen burocracia, pero son lo que te deja saber, tres días después, si ese dato sigue siendo de fiar.

¿Quién rellena el bloque? Tu programa, en el momento en que el dato aparece. No el resumen, después. El importe se apunta cuando la herramienta de pedidos lo devuelve. La fecha prometida, cuando se ejecuta la herramienta que reprograma el envío. Las promesas y las aprobaciones pasan por herramientas, así que tu código las ve pasar.

Segunda decisión: una capa por incidencia. Lucía tiene dos asuntos abiertos, y si mezclas sus datos en una sola lista acabas con un importe que no sabes de qué pedido es. En el bloque, cada incidencia tiene su sección, con su número de pedido y su tipo: devolución parcial del mil cuarenta y dos, retraso del mil cuarenta y tres.

Así queda el bloque de nuestro caso. Dos incidencias, cinco hechos, cuatrocientos cincuenta y cuatro caracteres. Menos de la cuarta parte de lo que ocupa un solo pedido sin recortar. Y dentro está lo que el resumen había perdido: los doce euros con noventa y el veintisiete de noviembre, cada uno con su número de pedido.

Falta decidir dónde va. En la demo, la petición se monta siempre igual. Arriba, el prompt de sistema: primero las instrucciones y, detrás, el bloque de hechos. Después, los mensajes: el resumen de lo antiguo, los últimos turnos tal cual y, al final del todo, la pregunta de la clienta.

Fíjate en lo que consigue ese orden. Los hechos están al principio, en un sitio fijo, y la pregunta está al final. El resumen puede ser todo lo vago que quiera, porque ya no le pedimos que conserve cifras. Y cuando la conversación se vuelva a resumir, el bloque no pasa por ese resumen: lo vuelve a escribir tu programa, entero.

Hay una condición: el bloque se actualiza, no se acumula. Si la entrega se retrasa otra vez, la fecha prometida se sustituye en su sitio, con su nuevo origen y su nueva fecha. Un bloque de hechos con dos fechas distintas para la misma entrega es peor que no tener bloque.

La demo hace dos pruebas. Primero le pide al modelo que resuma la parte antigua de la conversación, para ver qué conserva un resumen de verdad. Después hace la misma pregunta dos veces sobre el resumen vago de antes: una sin el bloque de hechos y otra con él. Todavía no la hemos ejecutado, así que no adelantamos qué contesta. Lo que hay que mirar es si aparecen los doce euros con noventa y el veintisiete de noviembre.

**5 · Recortar, y pasar datos entre agentes**

El bloque de hechos protege lo que importa. Ahora toca dejar de meter lo que no importa. Y el sitio para hacerlo es la frontera: el momento en que el resultado de una herramienta va a entrar en la conversación. Una vez dentro, se reenvía siempre.

En la demo es una función de una línea. Hay una lista con los campos que el agente necesita para razonar: número, estado, total, entrega prevista, y el estado y el importe de la devolución. La función recortar se queda con esos y deja fuera el resto. Lo que entra en la conversación es el resultado ya recortado.

Las cifras salen de ejecutar el código. El pedido mil cuarenta y dos pasa de setenta y nueve campos a seis, y de mil ochocientos sesenta caracteres a ciento sesenta y tres. Las seis consultas de la conversación pasan de nueve mil seiscientos cuarenta y cinco caracteres a novecientos cincuenta y siete. Una décima parte.

La documentación pide lo mismo cuando habla de diseñar herramientas: que sus respuestas traigan solo lo que tiene valor, con los campos que el modelo necesita para decidir el paso siguiente, porque las respuestas hinchadas gastan contexto y hacen más difícil encontrar lo que importa. Si la herramienta es tuya, recorta dentro. Si no lo es, recorta al recibir.

Una precaución. Recortar es decidir qué no va a ver el modelo, así que la lista de campos depende de la tarea. Para una devolución hace falta el importe; para una queja sobre el reparto, los movimientos del transportista. Si el agente necesita algo que has quitado, que pueda pedirlo: mejor una segunda consulta concreta que setenta y nueve campos por si acaso.

Quedan dos puntos que tienen que ver con varios agentes. No vamos a entrar en cómo se coordinan, que es materia de otros vídeos. Solo en qué se pasan. Imagina el soporte de la tienda partido en dos: un agente que busca en los pedidos y otro que redacta la respuesta a la clienta.

El que busca trabaja con los pedidos enteros, en su propio contexto. El que redacta no los ve: solo recibe lo que el primero le devuelve. Su contexto es pequeño a propósito, y por eso lo que le llega tiene que ser denso. Datos, no un relato.

El error típico es que el primer agente devuelva su razonamiento. He consultado el pedido, he visto que había una devolución, parece que el importe corresponde a la taza. Tres párrafos para un dato. El segundo agente tiene que leerlos enteros y volver a sacar la cifra de una frase, que es la misma operación en la que un resumen pierde cifras.

La alternativa es pedirle datos estructurados. En la demo, el agente que busca tiene que contestar con un JSON que cumple un esquema: una lista de hallazgos, y cada hallazgo con seis campos obligatorios. Pedido, dato, valor, origen, fecha y método. En ese formato no hay sitio para un párrafo de explicaciones.

Los tres últimos campos son los metadatos, y son justo lo que el segundo agente no puede reconstruir por su cuenta. El origen: si sale del sistema de pedidos o lo dijo la clienta. La fecha: de cuándo es el dato. Y el método: si se leyó de un campo o se calculó.

Con eso, quien redacta puede decidir cosas que sin metadatos no podría. Si el importe viene del sistema, lo afirma. Si viene solo de lo que recuerda la clienta, lo dice con cautela o pide confirmación. Y si dos datos se contradicen, sabe cuál es más reciente y de dónde salió cada uno.

Queda el orden en que se lo presentas. La función que monta la entrada del redactor pone primero un resumen de hallazgos, una línea por dato: importe a devolver, vía del reembolso, entrega prevista. Debajo va el detalle, organizado con un encabezado por pedido. Y al final, el encargo.

Es la misma lógica de la posición, aplicada a un texto que construyes tú. Lo esencial arriba, donde no se pierde. El detalle en secciones con título, para poder localizarlo sin leerlo todo. Y lo que hay que hacer, al final.

Una medida para cerrar, con los hallazgos de ejemplo que hemos escrito nosotros. El agente que busca lee tres mil doscientos quince caracteres de pedidos, y al que redacta le llegan seiscientos ochenta y siete. Este fichero tampoco está ejecutado: qué devuelve de verdad el primer agente y qué redacta el segundo lo veremos al lanzarlo.

**6 · Lo que hoy hace la plataforma por ti**

Todo lo anterior lo haces tú, en tu código, y es lo que hay que saber hacer. Pero la plataforma ha seguido andando, y hoy tiene ayudas propias. Las repasamos con fecha: esto es lo que dice la documentación a noviembre de dos mil veintiséis, y los estados cambian.

La primera es la compactación. El servidor sustituye los turnos antiguos por un resumen que escribe el propio modelo, y tú no escribes código de resumen. Tiene dos modalidades: una en la que decides tú cuándo se resume, y otra automática, al llegar a un umbral de tokens. Las dos están en beta.

Y sigue siendo un resumen. La propia documentación contempla que el resumen por defecto deje fuera algo que un turno posterior necesita, y para ese caso te deja escribir tus instrucciones de resumen, que sustituyen a las de serie. Ahí puedes decir qué tiene que conservar. Es una ayuda, no una garantía: el bloque de hechos sigue haciendo falta.

La segunda es la edición de contexto. En vez de resumir, borra: cuando la conversación pasa de un umbral que configuras tú, el servidor retira los resultados de herramienta más antiguos y deja en su lugar un texto que avisa de que ya no están. También está en beta. Es la respuesta del servidor a un problema que nosotros hemos atacado antes, recortando.

La tercera es la herramienta de memoria, y esta sí es estable. Le da al modelo un directorio de ficheros donde puede crear, leer, actualizar y borrar notas que duran de una conversación a otra. Con un detalle importante: funciona en el cliente. El modelo pide la operación, y es tu aplicación la que la ejecuta y decide dónde se guarda.

La documentación propone combinar compactación y memoria, y su frase resume este vídeo: la compactación mantiene pequeño el contexto activo, y la memoria conserva la información que tiene que sobrevivir al resumen. Es la idea del bloque de hechos con otro nombre: lo que no se puede perder, fuera del historial.

Un apunte sobre la primera regla del vídeo. Decíamos que hay que reenviar el historial completo, y en la API de mensajes sigue siendo así. A día de hoy existe además una función en beta, los hilos de mensajes, en la que la API guarda la conversación un tiempo corto y cada petición manda solo los mensajes nuevos. Aun así, tu aplicación tiene que conservar todos los mensajes, porque el hilo caduca.

Y en Claude Code, que es un agente con este mismo problema, lo tienes a la vista. Compacta solo al acercarse al límite. Puedes lanzar tú el comando compact con instrucciones, para que el resumen conserve lo que tú eliges y no lo que el paso automático supone que importa. Y el comando context te enseña qué está ocupando la ventana en ese momento.

Fíjate en que Claude Code aplica la misma idea que el bloque de hechos. Después de compactar, el fichero claude punto eme de que está en la raíz del proyecto no sale del resumen: se vuelve a leer del disco y entra entero. Las instrucciones que no pueden perderse viven fuera de la conversación.

**7 · Repaso y práctica**

Cuatro ideas para llevarte. Lo que no va en la petición no existe, y lo que va, cuenta. Un resumen conserva el hilo, no las cifras, y una ventana deslizante, solo lo reciente. Los hechos del caso viven en un bloque aparte, por incidencia, que tu programa escribe en cada petición. Y lo que llega de una herramienta o de otro agente se recorta y se estructura en la frontera, con su origen y su fecha.

Tres preguntas para comprobar que lo tienes. Una: tu agente resume cada veinte turnos y, tras el segundo resumen, ya no sabe el importe de una devolución; ¿dónde tenía que estar ese dato y quién tenía que haberlo escrito? Dos: una clienta abre en la misma conversación una devolución y una reclamación por un cobro; ¿cómo organizas sus datos para que no se mezclen? Tres: un agente le pasa a otro tres párrafos contando cómo buscó; ¿qué le pedirías que devolviera, y con qué metadatos?

La práctica. Coge una herramienta tuya que devuelva muchos campos, escribe su función de recorte y mide los caracteres antes y después. Luego monta un bloque de hechos para una conversación con dos asuntos, resume esa conversación a mano de la forma más vaga que puedas, y comprueba que con el bloque se contesta una pregunta de importe y de fecha sin mirar el historial.

En el siguiente vídeo, el veintidós, seguimos con el soporte de la tienda y con otra decisión: cuándo el agente tiene que resolver él solo y cuándo tiene que pasarle el caso a una persona. Escalar o resolver.

</details>

