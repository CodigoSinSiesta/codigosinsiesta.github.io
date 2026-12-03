---
title: "Vídeo 25 · Revisión humana y procedencia"
description: "Cuándo te puedes fiar de una extracción sin que la mire nadie: precisión por tipo y por campo, una confianza calibrada, una muestra estratificada y una cola de revisión ordenada. Y cómo conservar la fuente y la fecha de cada dato en una síntesis de varios agentes, con los conflictos anotados en vez de elegidos a dedo."
ruta: "claude-certified-architect"
orden: 25
duracion: "22 min"
video: "25-revision-humana-y-procedencia.mp4"
subtitulos: "/subtitulos/claude-certified-architect/25-revision-humana-y-procedencia.es.vtt"
---

Cuándo te puedes fiar de una extracción sin que la mire nadie: precisión por tipo y por campo, una confianza calibrada, una muestra estratificada y una cola de revisión ordenada. Y cómo conservar la fuente y la fecha de cada dato en una síntesis de varios agentes, con los conflictos anotados en vez de elegidos a dedo.

<p class="guia__nota">Dura 22 min. Los títulos de cada capítulo saltan a ese punto del vídeo.</p>

> **Sobre los datos:** los documentos, las extracciones y las confianzas del vídeo los hemos inventado nosotros, a mano, para enseñar el método. Ninguna cifra mide a ningún modelo. Las fichas de los subagentes también están escritas a mano, y el coordinador del Agent SDK no se ha ejecutado contra Claude: lo que hace es lo que se espera.

## Resumen por capítulos

### 1 · Una media que tapa

<p><button type="button" class="ir-a" data-t="19">▶ Ir a 0:19</button></p>

- **La pregunta.** En los vídeos 17 y 18 montamos una extracción de tickets (líneas, envío y total) con un esquema y comprobaciones. ¿Cuánto de eso puede ir directo a la contabilidad sin que lo mire nadie?
- **Dos preguntas del vídeo, con un mismo fondo** (saber de qué te puedes fiar): cuándo fiarse de lo que sale sin revisión humana y cómo medirlo; y cómo conservar de dónde sale cada dato, con su fecha, cuando un agente sintetiza lo que traen varios subagentes.
- **Para medir hace falta un conjunto etiquetado:** documentos en los que una persona ha anotado el valor correcto de cada campo. En la demo, 48: 24 tickets de la web (limpios), 14 tickets de tienda escaneados (a veces con el papel arrugado) y 10 correos de clientes que cuentan su compra con sus palabras.
- **La media engaña.** De 144 campos aciertan 134, un 93 %. La tentación es quitar la revisión. Partido por tipo: web casi 99 %, correos 90 %, escaneados 86 %. Por campo: líneas y total bien, envío 85 %.
- **Cruzando tipo y campo** aparece la celda escondida: el envío de los escaneados acierta 9 de 14, un 64 %. En el papel apenas se lee y la extracción lo completa a su manera (4,35 donde ponía 4,85).
- **Por qué la media lo tapa:** los segmentos que van bien son más y pesan más. Si automatizas mirando la media, más de uno de cada tres envíos escaneados entra mal en contabilidad y nadie lo ve.
- **La regla:** analiza la precisión por tipo de documento y por campo antes de reducir la revisión humana. Tiene que llegar cada segmento que automatices; el que no llega se sigue revisando, aunque el resto ya vaya solo.
- **En la documentación**, a noviembre de 2026: la referencia de la API para evaluaciones pide medir cada propiedad por separado y avisa de la media diluida por los casos fáciles; la guía de clasificación de tickets pide auditar que la precisión sea parecida en todos los grupos.

### 2 · Una confianza por campo, calibrada

<p><button type="button" class="ir-a" data-t="225">▶ Ir a 3:45</button></p>

- **En producción no hay etiquetas.** Hace falta una señal por documento y por campo que diga dónde mirar. La forma más directa: pedir al modelo que, junto a cada valor, declare lo seguro que está.
- **El esquema cambia así:** cada campo pasa de ser un número suelto a un objeto con `valor` y `confianza` (de 0 a 1), pedido con salida estructurada (`output_config.format`), como en el vídeo 17.
- **Detalle del esquema:** la salida estructurada no admite restricciones numéricas como `minimum` o `maximum`. El rango de 0 a 1 lo comprueba tu código al recibir la respuesta.
- **Ese número no es una probabilidad.** Que el modelo diga 0,93 no significa que acierte 93 de cada 100: es una declaración. Hay que calibrarla.
- **Calibrar** es comparar lo que el modelo declara con lo que acierta de verdad en el conjunto etiquetado. Se agrupan los campos por tramos de confianza (menos de 0,70; de 0,70 a 0,80; y así hasta 0,95 o más) y se cuenta cuántos aciertan en cada uno. Es lo que dejamos pendiente en el vídeo 20.
- **El envío, tramo a tramo:** con 0,95 o más acierta 28 de 29; entre 0,90 y 0,95 acierta 6 de 10. Declara más de un 90 % y acierta un 60 %. En nuestros datos ese tramo es todo de escaneados: el modelo está seguro y se equivoca.
- **Cómo se fija el umbral de cada campo.** Primero, una decisión nuestra: lo que pasa sin revisar tiene que acertar al menos el 95 %. Después, la regla: el umbral es el tramo más bajo a partir del cual todos los tramos llegan a ese objetivo. Lo que queda por debajo, a revisión.

| Campo | Umbral |
|---|---|
| Líneas | 0,80 |
| Total | 0,70 |
| Envío | 0,95 |

- **Un umbral por campo** porque cada campo falla a su manera: uno único sería demasiado estricto con el total y demasiado flojo con el envío.
- **Y otra vez por segmento, ahora por encima del umbral.** Aun con el umbral del envío, los escaneados aciertan 3 de 4. Ahí el modelo falla con confianza alta, así que ese segmento no se automatiza: el envío de cada ticket escaneado va a revisión, diga lo que diga la confianza.
- **Aviso de escala:** con 48 documentos cada tramo tiene pocos casos y uno solo mueve mucho el porcentaje. Para decidir de verdad hace falta un conjunto más grande, parecido a lo que llega en producción y con sus casos raros.
- **En la documentación:** las páginas públicas leídas no traen la confianza calibrada por campo. Lo más parecido: antes de fiarte de un modelo que corrige, validarlo con unas decenas de casos etiquetados por una persona. La misma idea: un número no vale hasta que lo comparas con etiquetas.

### 3 · La muestra y la cola

<p><button type="button" class="ir-a" data-t="430">▶ Ir a 7:10</button></p>

- **Tres caminos para cada documento nuevo:** pasa sin revisar; pasa, pero entra en una muestra que mira una persona; o va a la cola de revisión. En el lote de hoy (30 extracciones inventadas), 16 pasan y 14 van a la cola.
- **Por qué mirar lo que ya pasó los umbrales:** porque los documentos cambian y hay que seguir midiendo, y porque hay errores que ningún umbral ve, los de un tipo que no estaba en tu conjunto etiquetado.
- **Muestra aleatoria y estratificada, todos los días.** Estratificada por tipo: en vez de sacar al azar de todo el montón, sacas un número fijo de cada tipo. En la demo, dos por tipo, con una semilla fija para que se pueda repetir.
- **Por qué por estratos:** los tipos pequeños se pierden en una muestra simple. Con pocos correos, al azar puro te puede tocar ninguno durante días. Hoy el azar simple cogió dos, pero fue suerte; con estratos, cada tipo tiene su sitio asegurado.
- **Hoy no hay escaneados en la muestra, y es a propósito:** ninguno pasa sin revisar porque su envío va siempre a la cola. La muestra cubre lo que no mira nadie.
- **La muestra encuentra algo** (caso escrito a mano): un correo en el que el cliente usó un cupón y el total extraído no lo descuenta. En el conjunto no había ningún correo con cupón: es un error de un tipo nuevo. Entra en el conjunto etiquetado y la próxima calibración lo tiene en cuenta.
- **La muestra es un conjunto etiquetado que crece cada día.** Te dice cuántos errores hay en lo que pasa sin revisar, tipo por tipo, y si un estrato empieza a fallar lo ves antes que tu contabilidad.
- **Qué entra en la cola:** lo de baja confianza (un campo por debajo de su umbral), el segmento que no se automatiza (los envíos escaneados) y los documentos que se contradicen a sí mismos (un total que no cuadra con las líneas, dos fechas de compra). Es el campo de conflicto del vídeo 18, que aquí decide la ruta.
- **Cada documento entra con los campos que hay que mirar, no entero.** Quien revisa un escaneado comprueba el envío y no relee las líneas.
- **El tiempo de quien revisa es lo que escasea.** En la demo, una hora a unos cinco minutos por documento: caben 12 y la cola tiene 14. Se ordena por lo que hay en juego: el importe, y el doble si el documento se contradice (regla nuestra; la tuya puede pesar otras cosas). Arriba sale un ticket web de 58,40 € cuyo total no cuadra; esperan a mañana dos de poco importe (15,85 € y 12,30 €).
- **Lo que parece una contradicción con la documentación.** La página de evaluaciones dice que la corrección humana es la más flexible y de más calidad, pero lenta y cara, y que la evites si puedes. Habla de corregir evaluaciones mientras desarrollas un prompt, donde importan muchos casos corregidos de forma automática. Revisar en producción datos que van a contabilidad es otra cosa: la guía para reducir alucinaciones pide validar siempre la información crítica. Las dos acaban en el mismo sitio: el tiempo humano es caro y se gasta donde más falla y más cuesta.
- **El muestreo estratificado** tampoco aparece en las páginas públicas leídas. La referencia de la API para evaluaciones lo usa (de 20 a 50 casos) para leer con calma una evaluación, no en producción. Llevarlo a producción es lo que plantea la guía de la certificación.

### 4 · La fuente se pierde al resumir

<p><button type="button" class="ir-a" data-t="688">▶ Ir a 11:28</button></p>

- **Segunda mitad: la investigación del vídeo 02**, por qué subieron las devoluciones en octubre. Tres subagentes: uno cuenta las devoluciones que piden los clientes; otro, las que entran en el almacén, y lee la ficha del proveedor; el tercero, reseñas y tickets de soporte.
- **Si el paso final resume**, sale algo así (escrito a mano): «Las devoluciones subieron en octubre, hasta unas veinticinco o treinta, sobre todo por la Zapatilla Trail Sierra, que talla pequeño». Se lee bien y ha perdido casi todo: ni fichero ni día de cada dato, dos cifras mezcladas en una horquilla y una fuente que decía lo contrario (el proveedor) ha desaparecido. Nada es falso del todo, pero ya nada se puede comprobar.
- **Eso es perder la atribución:** un paso comprime los hallazgos sin conservar qué afirmación sale de qué fuente. Con varios agentes puede pasar en cada salto: el subagente resume lo que leyó, el coordinador lo que le llega y el informe al coordinador.
- **La solución: que viajen fichas, no prosa.** Cada subagente devuelve un mapa de afirmación a fuente. En la demo, cada ficha tiene siete campos:

| Campo | Qué lleva |
|---|---|
| `dato` | Una clave corta y común |
| `valor` | El valor |
| `afirmacion` | La afirmación, en una frase |
| `fuente` | El fichero |
| `extracto` | El texto tal cual, o qué registros se contaron |
| `fecha` | La del documento o la del recuento |
| `metodo` | Cómo se obtuvo |

- **Que sobrevivan a la síntesis.** En el vídeo 21 pedimos origen, fecha y método a un subagente; hoy el problema es conservarlos al juntar. El paso que une no resume ni elige: junta todas las fichas, apunta qué subagente trajo cada una y cuenta (entran 19, salen 19).
- **Cada ficha se valida antes de entrar:** sin fuente o sin fecha no entra, y se dice qué subagente la mandó así; el extracto tiene que estar tal cual en su fichero; las cifras se recuentan con los datos.
- **Cómo se pide el formato en el Agent SDK:** la definición de un subagente (`AgentDefinition`) no tiene campo para el formato de salida, así que va en su prompt. Tu programa recoge cada mapa con un hook `SubagentStop` (código que se ejecuta cuando un subagente termina), antes de que nadie lo resuma. Como ningún esquema obliga, la forma la valida tu código.
- **Las claves las fija el coordinador.** Si un subagente dice `devoluciones_octubre` y otro `retornos_del_mes`, la síntesis no puede cruzarlos. Por eso el prompt de cada subagente trae la lista de claves comunes.
- **¿Y las citas de la API?** Activas las citas en cada documento que mandas y la respuesta llega en bloques de texto con las citas que los sostienen: documento, texto exacto y posición. También hay bloques `search_result`, con su fuente, que puedes devolver desde una herramienta. Pero atan cada frase de una respuesta a los documentos de esa misma petición, y a noviembre de 2026 tienen dos límites que importan aquí:
  - **No se combinan con la salida estructurada:** citas más `output_config.format` da un error 400. Para sacar datos con su cita, la documentación propone pedir una línea por campo (`nombre: valor`) y unir en tu código cada línea con sus citas. Y avisa: la API no garantiza un valor ni una cita por campo, y un prompt que pide solo JSON puede dejarte con pocas citas o ninguna.
  - **No se reenvían:** con la versión de la API del 21 de octubre de 2026, un bloque de texto con citas en un mensaje de usuario da un 400. Hay que quitarlas y mandar solo el texto, que es justo lo que pasa al dar a otro agente una respuesta tal cual.
- **Conclusión:** el mapa que viaja entre agentes sigue siendo un dato tuyo, estructurado.

### 5 · Dos cifras y dos opiniones

<p><button type="button" class="ir-a" data-t="948">▶ Ir a 15:48</button></p>

- **Con las fichas unidas, se buscan datos con valores distintos.** En la demo salen dos conflictos que se parecen pero no son el mismo problema.
- **El primero, las devoluciones de octubre: 29 frente a 24.** Las dos fuentes son sistemas de la propia tienda. La tentación es quedarte con una o hacer la media (lo que hizo el resumen: «unas veinticinco o treinta»).
- **Las fichas enteras lo explican.** La de 29 es un recuento por fecha de solicitud; la de 24, por fecha de entrada en almacén. Una devolución pedida el 29 de octubre entra en noviembre; una pedida a finales de septiembre entra en octubre. La diferencia es de tiempo, no de datos.
- **Y se puede contar:** 7 pedidas en septiembre entran en octubre y 12 pedidas en octubre entran en noviembre. 29 − 12 + 7 = 24. Las dos cifras son correctas, y solo se ve porque cada una trae su fecha y su método.
- **Las fechas no son burocracia.** Pide a cada subagente, en cada ficha, la fecha de publicación del documento o la de recogida del dato, y cómo lo obtuvo. Una reseña lleva el día en que se escribió; la ficha del proveedor, el de su revisión; un recuento, el día en que se contó.
- **El segundo conflicto es de verdad: la horma de la Trail Sierra.** Cuatro fichas de clientes (tres reseñas y un ticket) dicen que talla pequeño; la del proveedor dice horma normal. No hay fecha ni método que lo explique.
- **Lo que no se hace es elegir a dedo:** ni quedarse con el proveedor por ser la fuente técnica ni con los clientes por ser más. El análisis termina con el conflicto anotado: los dos valores, cada uno con fuente, extracto, fecha y método.
- **Decide el coordinador, antes de la síntesis.** Tu código le pasa cada conflicto con sus fuentes y él responde con salida estructurada: explicar la diferencia, presentar las dos o pedir más datos, con una nota. Esta llamada sí lleva esquema, porque las opciones de una consulta del Agent SDK aceptan `output_format`.
- **Lo que esperamos que decida** (escrito a mano en la demo local): con las devoluciones, explicar la diferencia; con la horma, presentar las dos y preguntar al proveedor. Lo que no puede pasar es un informe con un solo valor sin decir que había otro.
- **Encaja con la guía de prompts** para investigación: verificar en varias fuentes y mantener varias hipótesis en competencia. Clientes y proveedor son dos hipótesis, y el informe no tiene por qué cerrarlas.

### 6 · Un informe que no esconde nada

<p><button type="button" class="ir-a" data-t="1136">▶ Ir a 18:56</button></p>

- **El informe lo monta tu código, con tres reglas.**
- **Primera: separar lo establecido de lo discutido.** En «Establecido» va lo que tiene una sola versión (12 devoluciones en septiembre; 16 de las de octubre son de la Trail Sierra, 9 de la talla 42 y 7 de la 43), cada frase con su fuente, fecha y método al lado. En «Discutido», cada conflicto con la decisión del coordinador y, debajo, cada valor con sus fuentes. Nada desaparece por el camino.
- **Segunda: respetar cómo presenta cada fuente su dato.** La cifra del almacén es un recuento por fecha de entrada y así se dice; no se convierte en «devoluciones de octubre», a secas. Cambiar el método de una cifra al pasarla al informe es otra forma de perder la procedencia.
- **Tercera: cada contenido en su formato.** Las cifras por semana van en una tabla (pedidas y entradas, con el método en la cabecera): de un vistazo se ve que la semana del 5 de octubre tiene 2 pedidas y 8 entradas, y que 6 de esas 8 se pidieron en septiembre. Lo que cuentan los clientes va en prosa, con sus palabras entre comillas y su fecha. En tabla perdería cómo lo dicen; las cifras en prosa no las compararía nadie.
- **La guía de prompts lo dice a su manera:** di qué formato quieres en vez de qué no quieres, y reserva las listas para elementos que de verdad van separados. En la demo no hace falta pedírselo al modelo porque el informe lo escribe el código.

### 7 · Repaso y práctica

<p><button type="button" class="ir-a" data-t="1248">▶ Ir a 20:48</button></p>

- **Cuatro ideas:**
  - Una media alta puede esconder un segmento que va mal: mide por tipo de documento y por campo antes de automatizar.
  - La confianza que declara el modelo no vale hasta que la calibras con etiquetas.
  - Lo que pasa sin revisar se sigue midiendo con una muestra estratificada.
  - En una síntesis viajan fichas con fuente, fecha y método, y los conflictos se anotan, no se eligen.
- **Tres preguntas para comprobar que lo tienes:**
  1. Tu extracción acierta mucho en media. ¿Qué tabla pides antes de quitar la revisión y qué haces con una celda que no llega?
  2. Dos subagentes traen cifras distintas del mismo dato. ¿Qué miras antes de llamarlo contradicción?
  3. ¿Por qué no basta con activar las citas de la API para conservar la procedencia entre agentes?
- **Práctica:** coge una extracción tuya y etiqueta a mano 30 documentos de dos tipos. Pide una confianza por campo, haz la tabla por tramos y fija un umbral por campo. Después escribe dos fichas con la misma clave y valores distintos, una contada por fecha de pedido y otra por fecha de entrega, y comprueba que tu informe enseña las dos.
- **Próximo vídeo:** el 26 abre las prácticas: un agente de la tienda de principio a fin, con sus herramientas y su lógica para escalar a una persona.

## Código y comandos

Lo que aparece en las ventanas del vídeo, para copiarlo. Los datos son inventados y el código del coordinador no se ha ejecutado contra Claude.

### Cada campo, con su valor y su confianza

```python
def con_confianza(tipo_valor, que_es):
    return {
        "type": "object",
        "properties": {
            "valor": {"type": tipo_valor, "description": que_es},
            "confianza": {
                "type": "number",
                "description": "De 0 a 1: lo seguro que estás de este valor",
            },
        },
        "required": ["valor", "confianza"],
        "additionalProperties": False,
    }
```

Sin `minimum` ni `maximum`: la salida estructurada no los admite, así que el rango lo comprueba tu código.

### El umbral de cada campo, a partir de la calibración

```python
OBJETIVO = 0.95  # decisión nuestra: acierto mínimo en lo que pasa sin revisar
TRAMOS = [0.0, 0.7, 0.8, 0.9, 0.95]  # límite inferior de cada tramo de confianza

def umbral(conjunto, campo):
    """El tramo más bajo a partir del cual todos los tramos llegan al objetivo."""
    elegido = None
    for desde, ok, n in reversed(calibracion(conjunto, campo)):
        if n and ok / n < OBJETIVO:
            break
        elegido = desde
    return elegido  # None: ningún tramo llega, el campo va siempre a revisión
```

Recorre los tramos de arriba abajo; el primero que no llega al objetivo corta, y todo lo que queda por debajo va a revisión.

### La muestra estratificada y la cola ordenada

```python
SEMILLA = 25  # muestra repetible
MINUTOS_REVISOR = 60  # lo que tiene hoy quien revisa
MINUTOS_POR_DOCUMENTO = 5

def muestra_estratificada(pasan, por_tipo=2, semilla=SEMILLA):
    azar = random.Random(semilla)
    muestra = []
    for tipo in TIPOS:
        estrato = [d for d in pasan if d["tipo"] == tipo]
        muestra += azar.sample(estrato, min(por_tipo, len(estrato)))
    return muestra

def prioridad(doc):
    """Regla nuestra: el importe en juego, y doble si el documento se contradice."""
    return doc["importe"] * (2 if doc["contradiccion"] else 1)

def ordenar_cola(cola):
    caben = MINUTOS_REVISOR // MINUTOS_POR_DOCUMENTO
    ordenada = sorted(cola, key=prioridad, reverse=True)
    return ordenada[:caben], ordenada[caben:]
```

- `muestra_estratificada`: un número fijo de cada tipo, con semilla fija para poder repetirla.
- `ordenar_cola`: devuelve lo que cabe hoy en el tiempo de quien revisa y lo que espera a mañana.

### Dos fichas del mismo dato

```python
ficha("devoluciones_octubre", 29, "En octubre se pidieron 29 devoluciones",
      "datos/devoluciones.json", "29 registros con solicitada en 2026-10",
      "2026-11-20", "recuento por fecha de solicitud")
ficha("devoluciones_octubre", 24, "En octubre entraron en el almacén 24 devoluciones",
      "datos/entradas_almacen.json", "24 registros con entrada en 2026-10",
      "2026-11-20", "recuento por fecha de entrada en almacén")
```

Escritas a mano, con las constantes del fichero sustituidas por su valor: son la forma que el coordinador pide a los subagentes. Sin el último campo, el método, parecerían una contradicción.

### Los subagentes: el formato en el prompt y el mapa recogido al terminar

```python
def definicion(nombre: str) -> AgentDefinition:
    cuando, ficheros = SUBAGENTES[nombre]
    return AgentDefinition(
        description=cuando,
        prompt=f"Lees solo {', '.join(ficheros)}. {FORMATO}{CLAVES}",
        tools=["Read"],
        model="inherit",
    )


def opciones(mapas: dict[str, str]) -> ClaudeAgentOptions:
    async def recoger(entrada, _tool_use_id, _contexto):
        # Cada mapa se guarda tal como llega, antes de que nadie lo resuma.
        mapas[entrada["agent_type"]] = entrada.get("last_assistant_message") or ""
        return {}

    return ClaudeAgentOptions(
        …
        hooks={"SubagentStop": [HookMatcher(hooks=[recoger])]},
        …
    )
```

- `{FORMATO}{CLAVES}`: el formato de las fichas y la lista de claves comunes van en el prompt, porque `AgentDefinition` no tiene campo de formato de salida.
- `SubagentStop`: guarda el último mensaje de cada subagente en cuanto termina.

### Unir sin resumir y encontrar los conflictos

```python
def unir(mapas: dict[str, list[dict]]) -> list[dict]:
    """Junta los mapas de los subagentes. No resume ni elige: solo apunta quién lo trajo."""
    fichas = [{**f, "subagente": nombre} for nombre, mapa in mapas.items() for f in mapa]
    entran = sum(len(m) for m in mapas.values())
    print(f"   entran {entran} fichas, salen {len(fichas)}")
    return fichas

def conflictos(fichas: list[dict]) -> dict[str, dict]:
    por_dato = defaultdict(lambda: defaultdict(list))
    for f in fichas:
        por_dato[f["dato"]][str(f["valor"])].append(f)
    return {dato: dict(valores) for dato, valores in por_dato.items() if len(valores) > 1}
```

Un dato con más de un valor es un conflicto. Se anota con todas sus fichas; no se elige ninguna.

### Contar las devoluciones que cambian de mes

```python
def cruces() -> tuple[int, int]:
    """Las devoluciones que cambian de mes entre la solicitud y la entrada en almacén."""
    pedidas = {d["id"]: d["solicitada"] for d in
               json.loads((DATOS / "devoluciones.json").read_text())}
    entradas = json.loads((DATOS / "entradas_almacen.json").read_text())
    pares = [(pedidas[e["devolucion"]][5:7], e["entrada"][5:7]) for e in entradas]
    return pares.count(("09", "10")), pares.count(("10", "11"))
```

Con los datos de la demo devuelve 7 (pedidas en septiembre, entradas en octubre) y 12 (pedidas en octubre, entradas en noviembre): 29 − 12 + 7 = 24.

## Fuentes

- API, [Citations](https://platform.claude.com/docs/en/build-with-claude/citations): cómo funcionan las citas, su compatibilidad con otras funciones y cómo sacar datos estructurados con su cita.
- API, [Search results](https://platform.claude.com/docs/en/build-with-claude/search-results): bloques `search_result` devueltos desde una herramienta.
- API, [Migración a la versión 2026-10-21](https://platform.claude.com/docs/en/api/migration-2026-10-21): las citas en mensajes de usuario dan error.
- API, [Structured outputs](https://platform.claude.com/docs/en/build-with-claude/structured-outputs): límites del esquema (sin restricciones numéricas).
- API, [Develop tests](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests): principios de evaluación y cuándo usar corrección humana.
- API, [Reduce hallucinations](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations): validar la información crítica.
- API, [Ticket routing](https://platform.claude.com/docs/en/about-claude/use-case-guides/ticket-routing): auditar la precisión por grupos.
- API, [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices): controlar el formato de la respuesta y tareas de investigación.
- Agent SDK, [Subagents](https://code.claude.com/docs/en/agent-sdk/subagents) y [Hooks](https://code.claude.com/docs/en/agent-sdk/hooks): `AgentDefinition` y el hook `SubagentStop`.
- Vídeos relacionados del curso: 02 (la investigación de las devoluciones), 17 y 18 (la extracción, su esquema y el campo de conflicto), 20 (la confianza declarada) y 21 (origen, fecha y método en la salida de un subagente).

## Transcripción

<details>
<summary>Ver la transcripción de la locución</summary>

Texto de la locución tal como se dice en el vídeo (los nombres de fichero y de campo se leen en voz alta: «punto md» es <code>.md</code>).

**1 · Una media que tapa**

En los vídeos diecisiete y dieciocho montamos una extracción. De cada ticket de la tienda sacamos las líneas, el envío y el total con un esquema, y comprobamos que las cuentas salen. Funciona. Y ahora llega la pregunta de verdad: ¿cuánto de eso puede ir directo a la contabilidad sin que lo mire nadie?

Hoy hay dos preguntas que se parecen. La primera: cuándo te puedes fiar de lo que sale sin revisión humana, y cómo se mide. La segunda: cuando un agente sintetiza lo que traen varios subagentes, cómo se conserva de dónde sale cada dato, con su fecha, hasta el informe final. Las dos van de lo mismo: saber de qué te puedes fiar.

Vamos por partes. Primero, por qué una precisión media alta no basta. Después, cómo pedir y calibrar una confianza por campo. Luego, la muestra que sigue midiendo y la cola de revisión. Y en la segunda mitad, la procedencia: mapas de afirmación a fuente, conflictos, fechas y cómo se escribe el informe.

A la tienda le llegan tres tipos de documento. Tickets de la web, que vienen limpios. Tickets de la tienda física, escaneados, a veces con el papel arrugado. Y correos de clientes que cuentan su compra con sus palabras. Para medir hace falta un conjunto etiquetado: documentos en los que una persona ha anotado el valor correcto de cada campo.

En la demo, ese conjunto son cuarenta y ocho documentos: veinticuatro de la web, catorce escaneados y diez correos. Y un aviso que vale para todo el vídeo: los documentos, las extracciones y las confianzas los hemos inventado nosotros, a mano, para enseñar el método. Ninguna cifra de hoy mide a ningún modelo.

Primera medida, la global. De ciento cuarenta y cuatro campos extraídos, aciertan ciento treinta y cuatro: un noventa y tres por ciento. Suena bien. Si alguien te enseña ese número en una reunión, la tentación es decir: perfecto, quitamos la revisión.

Ahora pártelo por tipo de documento. La web acierta casi el noventa y nueve por ciento. Los correos, el noventa. Los escaneados, un ochenta y seis. Y por campo: las líneas y el total salen bien, pero el envío se queda en un ochenta y cinco.

Y ahora crúzalo: tipo y campo a la vez. Aparece una celda que la media escondía. El envío de los tickets escaneados acierta nueve de catorce, un sesenta y cuatro por ciento. En el papel escaneado, el importe del envío casi no se lee, y la extracción lo completa a su manera: cuatro con treinta y cinco donde ponía cuatro con ochenta y cinco.

¿Por qué la media lo tapa? Porque los segmentos que van bien son más y pesan más. Veinticuatro tickets de la web casi perfectos diluyen catorce escaneados con problemas. Si automatizas mirando la media, el envío de los tickets escaneados pasa a tu contabilidad con más de un error de cada tres, y nadie lo ve.

Por eso la regla es analizar la precisión por tipo de documento y por campo antes de reducir la revisión humana. No basta con que llegue la media: tiene que llegar cada segmento que vayas a automatizar. Un segmento que no llega se sigue revisando, aunque el resto ya vaya solo.

La documentación lo dice con otras palabras. A noviembre de dos mil veintiséis, la referencia de la API para evaluaciones pide medir cada propiedad por separado en vez de un número mezclado, y avisa de la media diluida por los casos fáciles. Y la guía de clasificación de tickets pide auditar que la precisión sea parecida en todos los grupos de clientes.

**2 · Una confianza por campo, calibrada**

Saber qué segmento va mal sirve con el conjunto etiquetado. Pero en producción llegan documentos nuevos, sin etiqueta. Hace falta una señal por documento, y por campo, que diga dónde mirar. La forma más directa es pedírsela al modelo: que junto a cada valor declare lo seguro que está.

En la demo, el esquema del vídeo diecisiete cambia así. Cada campo ya no es un número suelto, sino un objeto con dos cosas: el valor y la confianza, de cero a uno. Lo pedimos con salida estructurada, con output config format, igual que en el diecisiete.

Un detalle del esquema. Lo natural sería poner a la confianza un mínimo de cero y un máximo de uno. Pero la salida estructurada no admite restricciones numéricas como minimum o maximum. Así que el rango lo comprueba tu código cuando llega la respuesta.

Y ahora lo importante: ese número no es una probabilidad. Que el modelo diga cero coma noventa y tres no significa que acierte noventa y tres de cada cien. Es una declaración. En el vídeo veinte dejamos pendiente comprobar con tus propios casos si la confianza alta acierta de verdad más que la baja. Es lo que hacemos ahora.

Calibrar es comparar lo que el modelo declara con lo que acierta de verdad, usando el conjunto etiquetado. Agrupas los campos por tramos de confianza: menos de cero coma siete, de cero coma siete a cero coma ocho, y así hasta cero coma noventa y cinco o más. Y en cada tramo cuentas cuántos aciertan.

Mira el envío. Con confianza de cero coma noventa y cinco o más, acierta veintiocho de veintinueve. Pero en el tramo de cero coma nueve a cero coma noventa y cinco, acierta seis de diez. El modelo declara más de un noventa y acierta un sesenta. En nuestros datos, ese tramo es todo de tickets escaneados: el modelo está seguro y se equivoca.

Con esa tabla se fija el umbral de cada campo. Primero, una decisión nuestra: lo que pasa sin revisar tiene que acertar al menos el noventa y cinco por ciento. Luego, la regla: el umbral es el tramo más bajo a partir del cual todos los tramos llegan a ese objetivo. Lo que queda por debajo, a revisión.

Salen tres umbrales distintos. Para las líneas, cero coma ocho. Para el total, cero coma siete. Para el envío, cero coma noventa y cinco. Cada campo tiene el suyo porque cada campo falla a su manera. Un umbral único sería demasiado estricto con el total y demasiado flojo con el envío.

Y falta una comprobación, la del capítulo anterior, ahora por encima del umbral. Aun con el umbral del envío, los tickets escaneados aciertan solo tres de cuatro. El umbral no basta, porque ahí el modelo falla con confianza alta. Así que ese segmento no se automatiza: el envío de cada ticket escaneado va a revisión, diga lo que diga la confianza.

Un aviso de escala. Con cuarenta y ocho documentos, cada tramo tiene pocos casos, y uno solo mueve mucho el porcentaje. Para decidir de verdad hace falta un conjunto etiquetado más grande, que se parezca a lo que llega en producción, con sus casos raros. Aquí el tamaño está pensado para que la tabla quepa en pantalla.

Las páginas públicas que hemos leído, a noviembre de dos mil veintiséis, no traen la confianza calibrada por campo. Lo más parecido está en la referencia de la API para evaluaciones: antes de fiarte de un modelo que corrige, valídalo con unas decenas de casos que una persona ha etiquetado por su cuenta. Es la misma idea: un número no vale hasta que lo comparas con etiquetas.

**3 · La muestra y la cola**

Ya tienes reglas. Llega el lote de hoy: treinta extracciones nuevas, sin etiqueta. Cada documento sale por uno de tres caminos. Pasa sin revisar. Pasa, pero entra en una muestra que mira una persona. O va a la cola de revisión. En nuestro lote, dieciséis pasan y catorce van a la cola.

¿Por qué mirar algo que ya ha pasado los umbrales? Por dos razones. La primera: el umbral dice que eso acierta casi siempre, pero hay que seguir midiéndolo, porque los documentos cambian. La segunda: hay errores que ningún umbral ve, los de un tipo que no estaba en tu conjunto etiquetado.

Para eso sirve una muestra aleatoria de lo que pasa sin revisar, todos los días. Y estratificada por tipo de documento: en vez de sacar al azar de todo el montón, sacas un número fijo de cada tipo. En la demo, dos por tipo, con una semilla fija para que la muestra se pueda repetir.

¿Por qué por estratos? Porque los tipos pequeños se pierden en una muestra simple. Los correos son pocos, y al azar puro te puede tocar ninguno durante días. En este lote, el azar simple también ha cogido dos correos, pero ha sido suerte. Con estratos, cada tipo tiene su sitio asegurado.

Fíjate en que hoy no hay escaneados en la muestra. No es un descuido: ninguno pasa sin revisar, porque su envío va siempre a la cola. La muestra cubre lo que no mira nadie. Lo que ya revisa una persona no hace falta muestrearlo.

Y la muestra encuentra algo. Quien la revisa marca un correo en el que el cliente usó un cupón, y el total extraído no lo descuenta. En el conjunto etiquetado no había ningún correo con cupón. Es un error de un tipo nuevo. Ese correo entra en el conjunto etiquetado, y la próxima calibración ya lo tiene en cuenta.

Así, la muestra es también un conjunto etiquetado que crece cada día. Con lo que sale de ella sabes cuántos errores hay en lo que pasa sin revisar, tipo por tipo. Si un estrato empieza a fallar, lo ves antes de que lo vea tu contabilidad.

Ahora, la cola. Entra lo de baja confianza: un campo por debajo de su umbral. Entra el segmento que no se automatiza: los envíos escaneados. Y entran los documentos que se contradicen a sí mismos: un total impreso que no cuadra con las líneas, o dos fechas de compra distintas. Es el campo de conflicto del vídeo dieciocho, y aquí decide la ruta.

Cada documento entra en la cola con los campos que hay que mirar, no entero. Quien revisa un ticket escaneado comprueba el envío y no vuelve a leer las líneas. Así su tiempo rinde más.

Porque el tiempo de quien revisa es lo que escasea. En la demo, una persona tiene una hora, a unos cinco minutos por documento: caben doce. La cola tiene catorce. Así que se ordena por lo que hay en juego: el importe del ticket, y el doble si el documento se contradice. Esa regla es nuestra; la tuya puede pesar otras cosas.

Arriba del todo sale un ticket de la web de cincuenta y ocho euros con cuarenta cuyo total no cuadra con las líneas. Detrás, un escaneado con dos fechas. Y esperan a mañana dos documentos de poco importe: un escaneado de quince euros con ochenta y cinco y un ticket de la web de doce con treinta. Lo que se queda fuera es donde equivocarse cuesta menos.

Y una diferencia que conviene tener clara, porque la documentación parece decir lo contrario. A noviembre de dos mil veintiséis, la página de evaluaciones dice que la corrección humana es la más flexible y la de más calidad, pero lenta y cara, y que la evites si puedes. Ojo al contexto: habla de corregir evaluaciones, las pruebas con que mides un prompt mientras lo desarrollas.

Ahí tiene sentido: la misma página prefiere muchos casos corregidos de forma automática a pocos corregidos a mano, y una persona no da para tantos. Lo de hoy es otra cosa: revisar en producción datos que van a tu contabilidad. Para eso, la guía para reducir alucinaciones pide validar siempre la información crítica. Las dos ideas acaban en el mismo sitio: el tiempo humano es caro, y se gasta donde más falla y más cuesta.

El muestreo estratificado tampoco aparece en las páginas públicas que hemos leído. La referencia de la API para evaluaciones lo usa, de veinte a cincuenta casos estratificados, para leer con calma los casos de una evaluación. No lo aplica a producción. Llevarlo a producción, como hemos hecho hoy, es lo que plantea la guía de la certificación.

**4 · La fuente se pierde al resumir**

Segunda mitad. Volvemos a la investigación del vídeo dos: por qué subieron las devoluciones en octubre. Tres subagentes leen fuentes distintas. Uno cuenta las devoluciones que piden los clientes. Otro, las que entran en el almacén, y además lee la ficha del proveedor. Y el tercero lee las reseñas y los tickets de soporte.

Al final hay un paso que lo junta todo. Y si ese paso resume, pasa esto. Este resumen lo hemos escrito a mano, como lo escribiría un paso que comprime: las devoluciones subieron en octubre, hasta unas veinticinco o treinta, sobre todo por la Zapatilla Trail Sierra, que talla pequeño.

Se lee bien, y ha perdido casi todo. No dice de qué fichero sale cada cosa ni de qué día es cada dato. Ha mezclado dos cifras en una horquilla. Y ha desaparecido una fuente que decía lo contrario: la ficha del proveedor. Ninguna frase es falsa del todo, pero ya no hay forma de comprobar ninguna.

Eso es perder la atribución. Ocurre cuando un paso comprime los hallazgos sin conservar qué afirmación sale de qué fuente. Y en un sistema con varios agentes puede ocurrir en cada salto: el subagente resume lo que leyó, el coordinador resume lo que le llega, y el informe resume al coordinador.

La solución es que lo que viaja no sea prosa, sino fichas. Cada subagente devuelve un mapa: una lista de afirmaciones, cada una con su fuente. En la demo, la ficha tiene siete campos. El dato, una clave corta. El valor. La afirmación, en una frase. La fuente, el fichero. El extracto, el texto tal cual o qué registros se contaron. La fecha. Y el método.

En el vídeo veintiuno pedimos origen, fecha y método en la salida de un subagente. Hoy el problema es otro: que sobrevivan a la síntesis. Por eso el paso que une no resume ni elige. Junta todas las fichas, apunta qué subagente trajo cada una, y cuenta: en la demo entran diecinueve fichas y salen diecinueve.

Antes de entrar, cada ficha se valida. Si le falta la fuente o la fecha, no entra, y se dice qué subagente la mandó así. Las citas se comprueban contra su fichero: el extracto tiene que estar, tal cual, en la fuente. Y las cifras se vuelven a contar con los datos. En la demo, todo cuadra.

¿Cómo se pide ese formato a los subagentes? En el Agent SDK, la definición de un subagente no tiene un campo para el formato de salida. Así que va en su prompt: responde solo con una lista de fichas, con estos campos. Y tu programa recoge cada mapa con un hook de subagent stop, en cuanto el subagente termina, antes de que nadie lo resuma. Como ningún esquema obliga, la forma la valida tu código.

Un detalle de diseño: las claves las fija el coordinador. Si un subagente llama al dato devoluciones de octubre y otro lo llama retornos del mes, la síntesis no puede cruzarlos. Por eso, en la demo, el prompt de cada subagente trae la lista de claves comunes.

¿Y la plataforma no trae nada para esto? Algo trae, con un alcance concreto: las citas de la API. Activas las citas en cada documento que mandas, y la respuesta llega en bloques de texto, cada uno con las citas que lo sostienen: qué documento, qué texto exacto y dónde está. También hay bloques search result, con su fuente, que puedes devolver desde una herramienta.

Pero fíjate en el alcance: atan cada frase de una respuesta a los documentos de esa misma petición. Y a noviembre de dos mil veintiséis tienen dos límites que importan aquí. El primero: las citas no se combinan con la salida estructurada. Si activas las citas y pides output config format, la petición da un error cuatrocientos.

Para sacar datos con su cita, la documentación propone otra cosa: pedir una línea por campo, con el nombre, dos puntos y el valor, y unir en tu código cada línea con sus citas. Y avisa: la API no garantiza que cada campo traiga un valor ni una cita. Y un prompt que pide solo JSON puede dejarte con pocas citas o ninguna.

El segundo límite: con la versión de la API del veintiuno de octubre de dos mil veintiséis, si mandas en un mensaje de usuario un bloque de texto con citas, la petición da un cuatrocientos. Hay que quitarlas y mandar solo el texto. Y eso es justo lo que pasa si das a otro agente una respuesta tal cual, con sus citas. Así que el mapa que viaja entre agentes sigue siendo un dato tuyo, estructurado.

**5 · Dos cifras y dos opiniones**

Con las fichas unidas, el paso de síntesis busca datos con valores distintos. En la demo salen dos. Se parecen, pero no son el mismo problema, y verlo depende de lo que trae cada ficha.

El primero: las devoluciones de octubre. Un subagente dice veintinueve. Otro dice veinticuatro. Las dos fuentes son fiables: son sistemas de la propia tienda. Sin más información parece una contradicción, y la tentación es quedarte con una, o hacer la media. El resumen de antes hizo algo así: unas veinticinco o treinta.

Ahora mira las fichas enteras. La de veintinueve dice: recuento por fecha de solicitud. La de veinticuatro: recuento por fecha de entrada en almacén. Una devolución que se pide el veintinueve de octubre llega al almacén en noviembre. Una que se pidió a finales de septiembre entra en octubre. La diferencia es de tiempo, no de datos.

Y se puede contar. En la demo, siete devoluciones pedidas en septiembre entran en octubre, y doce pedidas en octubre entran en noviembre. Veintinueve, menos doce, más siete: veinticuatro. Las dos cifras son correctas. Solo se ve porque cada una trae su fecha y su método.

Por eso las fechas no son burocracia. Pide a cada subagente, en cada una de sus fichas, la fecha de publicación del documento o la de recogida del dato, y cómo lo obtuvo. En la demo, una reseña lleva el día en que se escribió, la ficha del proveedor el de su revisión, y un recuento el día en que se contó.

El segundo conflicto es de verdad: la horma de la Zapatilla Trail Sierra. Cuatro fichas de clientes, tres reseñas y un ticket, dicen que talla pequeño. Una ficha, la del proveedor, dice horma normal: pide tu número habitual. Aquí no hay fecha ni método que lo explique. Las dos fuentes dicen cosas distintas de lo mismo.

Lo que no se hace es elegir a dedo. Ni quedarse con el proveedor porque es la fuente técnica, ni con los clientes porque son más. El análisis termina con el conflicto dentro, anotado: los dos valores, cada uno con su fuente, su extracto, su fecha y su método.

Y entonces decide el coordinador, antes de la síntesis. En la demo, tu código le pasa cada conflicto con sus fuentes, y él responde con salida estructurada: explicar la diferencia, presentar las dos o pedir más datos, con una nota. Esta llamada sí lleva esquema, porque las opciones de una consulta del Agent SDK aceptan output format.

Lo que esperamos que decida, y en la demo local va escrito a mano: con las devoluciones, explicar la diferencia, porque las dos cifras valen. Con la horma, presentar las dos y preguntar al proveedor. Lo que no puede pasar es que el informe traiga un solo valor sin decir que había otro.

Esto encaja con lo que pide la guía de prompts para tareas de investigación, a noviembre de dos mil veintiséis: verificar la información en varias fuentes y mantener varias hipótesis en competencia. Que los clientes digan una cosa y el proveedor otra son dos hipótesis. El informe no tiene por qué cerrarlas.

**6 · Un informe que no esconde nada**

Con las fichas y las decisiones, el informe lo monta tu código. Primera regla: separar lo establecido de lo discutido. En establecido va lo que tiene una sola versión: doce devoluciones en septiembre, y dieciséis de las de octubre de la Trail Sierra, nueve de la cuarenta y dos y siete de la cuarenta y tres. Cada frase, con su fuente, su fecha y su método al lado.

En discutido va cada conflicto con la decisión del coordinador y, debajo, cada valor con sus fuentes. Quien lee ve que hay dos cifras de octubre y por qué, y ve que la horma está en duda y quién dice qué. Nada desaparece por el camino.

Segunda regla: respetar cómo presenta cada fuente su dato. La cifra del almacén es un recuento por fecha de entrada, y así se dice en el informe. No se convierte en devoluciones de octubre, a secas. Cambiar el método de una cifra al pasarla al informe es otra forma de perder la procedencia.

Tercera regla: cada tipo de contenido, en el formato que le conviene. Las cifras por semana van en una tabla, con dos columnas, pedidas y entradas, y el método en la cabecera. Ahí se ve de un vistazo que la semana del cinco de octubre tiene dos pedidas y ocho entradas: seis de esas ocho se pidieron en septiembre, y van llegando.

Y lo que cuentan los clientes va en prosa, con sus palabras entre comillas y la fecha de cada una: mi número de siempre y no me entra. Pasarlo a una tabla le quitaría lo que tiene de valor, que es cómo lo dicen. Y pasar las cifras a prosa haría que nadie las comparara.

La guía de prompts, a noviembre de dos mil veintiséis, lo dice a su manera: di qué formato quieres en vez de qué no quieres, y reserva las listas para elementos que de verdad van separados. En la demo no hace falta pedírselo al modelo: el informe lo monta tu código, y cada sección tiene su forma.

**7 · Repaso y práctica**

Cuatro ideas para llevarte. Una media alta puede esconder un segmento que va mal: mide por tipo de documento y por campo antes de automatizar. La confianza que declara el modelo no vale hasta que la calibras con etiquetas. Lo que pasa sin revisar se sigue midiendo con una muestra estratificada. Y en una síntesis viajan fichas con fuente, fecha y método, y los conflictos se anotan, no se eligen.

Tres preguntas para comprobar que lo tienes. Una: tu extracción acierta mucho en media; ¿qué tabla pides antes de quitar la revisión, y qué haces con una celda que no llega? Dos: dos subagentes traen cifras distintas del mismo dato; ¿qué miras antes de llamarlo contradicción? Tres: ¿por qué no basta con activar las citas de la API para conservar la procedencia entre agentes?

La práctica. Coge una extracción tuya y etiqueta a mano treinta documentos de dos tipos distintos. Pide una confianza por campo, haz la tabla por tramos y fija un umbral para cada campo. Luego escribe dos fichas con la misma clave y valores distintos, una contada por fecha de pedido y otra por fecha de entrega, y comprueba que tu informe enseña las dos.

En el vídeo veintiséis empieza la primera práctica: construimos de principio a fin un agente de la tienda, con sus herramientas y con su lógica para escalar a una persona.

</details>

