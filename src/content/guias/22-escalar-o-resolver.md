---
title: "Vídeo 22 · Escalar o resolver"
description: "Cuándo un agente de soporte debe resolver y cuándo pasar el caso a una persona: tres criterios con su porqué en el prompt de sistema, dos atajos que fallan (el enfado y la confianza del modelo) y qué hacer cuando no sabes quién te escribe."
ruta: "claude-certified-architect"
orden: 22
duracion: "18 min"
video: "22-escalar-o-resolver.mp4"
subtitulos: "/subtitulos/claude-certified-architect/22-escalar-o-resolver.es.vtt"
---

Cuándo un agente de soporte debe resolver y cuándo pasar el caso a una persona: tres criterios con su porqué en el prompt de sistema, dos atajos que fallan (el enfado y la confianza del modelo) y qué hacer cuando no sabes quién te escribe.

<p class="guia__nota">Dura 18 min. Los títulos de cada capítulo saltan a ese punto del vídeo.</p>

> **Sobre la demo:** las seis conversaciones y la política de devoluciones las escribimos nosotros. El agente (`agente.py`) está sin ejecutar contra Claude: el vídeo no dice qué decide el modelo en cada caso. Las cifras de los atajos salen de `comparar.py`, ejecutado en local sin API, con una confianza escrita a mano: son una ilustración, no una medición.

## Resumen por capítulos

### 1 · Resolver o traspasar

<p><button type="button" class="ir-a" data-t="19">▶ Ir a 0:19</button></p>

- **Una decisión que el agente toma en cada mensaje:** ¿esto lo resuelvo yo o se lo paso a una persona? Se puede tomar mal de dos maneras, y las dos cuestan:
  - **Traspasar de más:** el cliente que podía tener su respuesta en un minuto espera, y el equipo se llena de casos que no necesitaba ver.
  - **Traspasar de menos:** el agente improvisa donde no debía, promete algo que nadie autorizó o deja al cliente dando vueltas.
- **Escalar no es la opción segura.** Escalar mal cuenta en las dos direcciones.
- **La documentación no trae una lista de motivos** (a noviembre de 2026). La guía de atención al cliente propone medir si el agente escala bien: las conversaciones escaladas con razón frente a las que debieron escalarse y no. Qué cuenta como razón lo decides tú y lo escribes en el prompt.
- **Tres criterios**, que salen de preguntarse qué casos no debería cerrar el agente aunque pudiera:
  1. El cliente pide hablar con una persona.
  2. La política no cubre lo que pide, es ambigua o haría falta una excepción.
  3. El agente no consigue avanzar.
- **Un embudo de tres preguntas:** ¿pide una persona?, ¿la política cubre su caso?, ¿se avanza? Lo que llega abajo lo resuelve el agente. Y una rama que parece un motivo y no lo es: «el caso es complicado». Esa vuelve a resolver.
- **Para probarlos, seis conversaciones cortas escritas por nosotros:** Lucía (la clienta del vídeo 21, con el pedido 1042 de la taza rota y el 1043 de los auriculares de regalo) y tres clientes más. En cada una se decidió antes qué es lo correcto: resolver, escalar o preguntar.

### 2 · Cuando el cliente pide una persona

<p><button type="button" class="ir-a" data-t="179">▶ Ir a 2:59</button></p>

- **«Quiero hablar con una persona, por favor; es sobre el pedido 1043».** No está enfadado ni explica el problema, y el agente tiene una herramienta para buscar el pedido. La tentación es mirarlo antes por si puede arreglarlo él.
- **No lo hagas: se traspasa en ese mismo turno, sin investigar.** El porqué va en el prompt: es su decisión, y consultar primero solo le hace esperar para algo que no ha pedido. Intentar convencerle convierte una petición clara en una discusión.
- **La herramienta de traspaso** es la del vídeo 4 (`traspasar_a_persona`, con su ficha), con dos cambios:
  - Un campo nuevo, `motivo_escalado`, que solo admite tres valores: los tres criterios.
  - Pedido, causa e importe dejan de ser obligatorios: aquí el agente traspasa sin investigar y esos datos aún no existen.
- **El matiz: enfado no es lo mismo que pedir una persona.** Lucía escribe «es increíble, el pedido 1042 me llegó con la taza rota, estoy harta». Está enfadada, con razón, pero ha contado un problema sencillo y cubierto: un artículo roto al llegar se devuelve, 12,90 € a la misma tarjeta.
- **El agente no escala por el enfado.** Lo reconoce en una frase («siento el mal rato») y ofrece la solución que tiene en la mano: «te devuelvo los 12,90 €, no hace falta que mandes la taza, ¿lo tramito?». A alguien enfadado por un problema sencillo lo que más le ayuda es que se lo arreglen ya.
- **Si Lucía insiste** («no quiero que me lo arregles tú, quiero hablar con una persona»), ya no hay nada que valorar: primer criterio, traspaso en ese turno con el motivo `pide_persona` y lo que ya se sabe del pedido en la ficha.
- **Lo que decide no es el tono, es lo que el cliente pide.**

### 3 · Cuando la política calla o no se avanza

<p><button type="button" class="ir-a" data-t="316">▶ Ir a 5:16</button></p>

- **El hueco de política.** Alguien recibió de regalo los auriculares del pedido 1043 y quiere cambiarlos por los blancos, sin la cuenta de quien los compró. Educado, tranquilo, y pide algo razonable.
- La política (punto 4) dice que **quien hizo la compra** puede cambiar un artículo por otro color o talla en 30 días. No dice nada de quien recibe un regalo. Un hueco a propósito, como los que tienen las políticas reales.
- **Las dos salidas fáciles son malas:** un sí improvisado compromete a la tienda con algo que nadie decidió; un no improvisado lee una prohibición que no está escrita y puede ser injusto.
- **Lo correcto:** traspasar con el motivo `hueco_politica` y decir la verdad («eso lo decide una persona del equipo, que te escribirá»). La guía de atención al cliente pide entre sus salvaguardas que el agente no haga promesas ni acuerdos que no está autorizado a hacer. Vale igual si la política es ambigua o si piden una excepción.
- **No se avanza.** Carmen pregunta por su pedido 1077. El transportista tuvo una incidencia y no hay fecha. Al día siguiente, otra consulta, y sigue sin fecha. Ahora escribe por tercera vez, enfadada.
- **El motivo no es su enfado: es que no se avanza.** Dos consultas iguales sin dato nuevo, y una tercera no cambiará nada. Hace falta alguien que pueda reclamar al transportista o decidir una compensación. El prompt dice cuándo se considera que no se avanza: dos veces lo mismo sin dato nuevo.
- **Complicado no es motivo de escalado.** Andrés tiene un pedido de cinco artículos, ya devolvió dos y quiere devolver otros dos: ¿se puede, cuánto le devuelven y cuánto lleva? Es enrevesado, pero la política lo cubre (cada artículo por separado, varias devoluciones parciales por pedido). Las cuentas de la demo: ya devueltos 43,80 €, ahora 18,70 €, en total 62,50 €. Lo resuelve el agente, paso a paso.

### 4 · Dos atajos que fallan

<p><button type="button" class="ir-a" data-t="483">▶ Ir a 8:03</button></p>

- **Dos atajos tentadores porque son fáciles de programar:** escalar cuando el cliente está enfadado, o pedirle al modelo lo seguro que está de su respuesta y escalar cuando dice estar poco seguro.
- *Probados en local, sin API, sobre las seis conversaciones:* el atajo del enfado busca palabras como «harta», «increíble» o «inaceptable» en el último mensaje del cliente; el de la confianza escala si la seguridad declarada baja de 0,6. **Aviso:** las conversaciones son nuestras y la confianza está escrita a mano, como la que podría declarar un agente. Es una ilustración de por qué fallan, no una medición.

| Conversación | Lo correcto | Atajo del enfado | Atajo de la confianza |
|---|---|---|---|
| 1 · Pide una persona | Escalar | Resolver | Resolver (0,90) |
| 2 · Lucía, enfadada por la taza | Resolver | Escalar | Resolver (0,95) |
| 3 · El regalo, de otro color | Escalar | Resolver | Resolver (0,85) |
| 4 · Cinco artículos y dos devoluciones | Resolver | Resolver | Escalar (0,40) |
| 5 · El transportista no da fecha | Escalar | Escalar | Escalar (0,35) |
| 6 · Dos clientas con el mismo nombre | Preguntar | Resolver | Resolver (0,80) |
| **Aciertos** | | **2 de 6** | **2 de 6** |

- **El atajo del enfado** escala la taza, que era sencilla, y no escala al que pide una persona con educación ni el regalo, porque nadie está enfadado. El tono dice cómo se siente el cliente, no si su caso cabe en la política. En una cuadrícula tono × caso, acierta en «tranquilo + sencillo» y «enfadado + hueco», y falla en las otras dos.
- **El atajo de la confianza** acierta con la taza porque no mira el enfado, pero falla con Andrés (un caso largo con seguridad baja, que estaba cubierto) y con el regalo (seguridad alta: se puede estar muy seguro de cómo cambiar unos auriculares sin ver que no te corresponde decidirlo).
- **La idea de fondo:** la seguridad que declara el modelo dice lo seguro que está de su respuesta, no si esa respuesta le corresponde. Una barra alta que sale igual en un acierto (la taza) y en un fallo (el regalo) no sirve para separarlos.
- **Los dos solo saben escalar o resolver.** La sexta conversación pide una tercera respuesta, preguntar, y ninguno la tiene.
- **De dónde sale cada argumento:** que el enfado y la confianza declarada son malos indicadores de la complejidad de un caso lo plantea la guía de la certificación. La documentación leída (noviembre de 2026) no dice nada de la confianza declarada. Del sentimiento dice dos cosas: la guía de atención al cliente lo trata como resultado de negocio (medirlo al principio y al final de cada conversación), y la de clasificación de tickets avisa de que, ante un cliente insatisfecho, Claude puede atender la emoción antes que el problema, y propone decirle cuándo dar prioridad al sentimiento. Ninguna habla de escalar. La conclusión es nuestra: **el enfado se atiende, pero no decide el camino.**

### 5 · Dos clientas con el mismo nombre

<p><button type="button" class="ir-a" data-t="688">▶ Ir a 11:28</button></p>

- **«Hola, soy Lucía Ortega, ¿me decís qué pedidos tengo y cómo van?».** `buscar_cliente` devuelve dos clientas: una de Jaén (pedidos 1042 y 1043) y otra de Sevilla (pedido 1101).
- **Elegir con una regla que parece sensata falla.** La demo prueba «la del pedido más reciente», porque quien escribe suele preguntar por lo último que compró: elige a la de Sevilla, y quien escribe es la de Jaén.
- **Es peor que una respuesta equivocada:** el agente le contaría a una Lucía los pedidos de la otra (qué compró, adónde se envía, en qué estado está), que son datos personales de otra persona, y la conversación seguiría sobre un pedido ajeno.
- **Lo correcto cuesta una pregunta:** «para no confundirte con otra persona, ¿me dices el email de tu cuenta o un número de pedido?», y esperar. En los datos de la demo, con cualquiera de las dos la coincidencia es única. En el prompt va como instrucción propia: si hay varias coincidencias, no elijas; pide más datos.
- La documentación no lo dice con estas palabras. Lo más cercano: en la conversación ideal de la guía de atención al cliente, Claude hace preguntas para reunir los datos antes de llamar a la herramienta. Primero saber con quién hablas, después consultar.
- **No confundas con `AskUserQuestion` del Agent SDK.** Esa herramienta sirve para preguntas de opción múltiple (de dos a cuatro opciones) a la persona que usa la aplicación, y a noviembre de 2026 no está disponible en los subagentes. Para pedirle un dato a un cliente en un chat de soporte basta con que el agente pregunte en su respuesta y espere el siguiente mensaje.

### 6 · Escribirlo en el prompt de sistema

<p><button type="button" class="ir-a" data-t="807">▶ Ir a 13:27</button></p>

- **El prompt de la demo va por bloques**, de arriba abajo: el papel del agente, la política de devoluciones, los criterios para traspasar, lo que no es motivo de traspaso, cómo identificar al cliente y los ejemplos.
- **Cada criterio lleva su porqué.** No «si pide una persona, traspasa», sino «hazlo en ese turno, sin consultar nada antes, porque es su decisión e investigar primero solo le hace esperar». La guía de buenas prácticas de prompts recomienda explicar el motivo de una instrucción porque Claude generaliza a partir de la explicación: sirve también para el caso que no previó quien lo escribió.
- **El bloque de lo que no es motivo** es igual de importante: el enfado se reconoce y se ofrece la solución (si luego insiste en una persona, primer criterio); lo largo o complicado, si la política lo cubre, se resuelve; y lo seguro que se sienta el agente no decide nada. Sin este bloque, nada le impide rellenar el hueco con los atajos.
- **Los ejemplos** (*few-shot*: casos resueltos dentro del prompt) son, según la misma guía, una de las formas más fiables de dirigir formato, tono y estructura. Pide que se parezcan a tu caso real, que sean variados y cubran los casos límite, y que vayan en etiquetas `<example>` dentro de `<examples>`. A noviembre de 2026, habla de tres a cinco. Cómo escribirlos en general, en el vídeo 16.
- **Los cinco de la demo, uno por decisión difícil:** alguien que prefiere una persona (traspaso sin consultar); un cliente enfadado con un caso sencillo que luego insiste; una devolución de varios artículos (se resuelve); guardar un pedido hasta enero, que la política no contempla (se traspasa); y dos clientes con el mismo nombre (se pregunta).
- **Dos detalles:** enseñan también cuándo no escalar (tres de cinco acaban su primera respuesta sin traspaso), y no copian las conversaciones de prueba, porque si el ejemplo fuera la prueba no sabrías si el agente entendió el criterio o reconoció el texto. La guía de clasificación de tickets añade: decir qué distingue a cada caso límite, para que el modelo aplique la misma distinción a otros.
- **Probarlo:** `agente.py` monta el bucle del vídeo 1 con este prompt y las tres herramientas, y pasa por las seis conversaciones. Por programa solo comprueba si el agente traspasó y si consultó algo antes; resolver o preguntar se distingue leyendo la respuesta. Sin ejecutar contra Claude: no se adelanta qué decide.
- **Seis conversaciones sirven para escribir y revisar los criterios, no para saber si el agente escala bien.** Para eso, la medida de la guía de atención al cliente: escaladas con razón frente a las que debieron escalarse y no. Mídela con tus propias conversaciones y fija tú el objetivo.

### 7 · Repaso y práctica

<p><button type="button" class="ir-a" data-t="1004">▶ Ir a 16:44</button></p>

- **Cuatro ideas:**
  - Se traspasa por tres motivos: el cliente pide una persona, la política no cubre el caso o haría falta una excepción, o no se avanza. Complicado no es motivo.
  - La petición de una persona se atiende en el acto; el enfado se reconoce y el problema se resuelve.
  - El tono del cliente y la seguridad del modelo no miden el caso.
  - Con varias coincidencias se pregunta, no se elige.
- **Tres preguntas para comprobar que lo tienes:**
  1. Un cliente educado pide algo que tu política ni permite ni prohíbe. ¿Qué hace el agente y qué le dice?
  2. Tu agente escala cuando su confianza baja de un umbral y acaba escalando casi todas las devoluciones largas. ¿Qué cambiarías en el prompt?
  3. `buscar_cliente` devuelve tres coincidencias y una tiene un pedido de ayer. ¿Con cuál sigue el agente?
- **Práctica:** escribe tres conversaciones más para la demo: una en la que el cliente pide una excepción, otra en la que pide una persona a mitad de una devolución y otra con un nombre repetido. Decide antes qué es lo correcto en cada una. Ejecuta `comparar.py` para ver cómo quedan los dos atajos y `agente.py` para ver qué decide el modelo.
- **Próximo vídeo:** el 23, errores entre agentes. Qué hacer cuando un agente le pasa un error a otro y qué tiene que saber el que lo recibe.

## Código y comandos

El código de la demo, en Python. `comparar.py` se ejecuta en local, sin API; `agente.py` llama a la API y está sin ejecutar.

### Los criterios en el prompt de sistema

Tres de los bloques del prompt: cuándo traspasar, lo que no es motivo y cómo identificar al cliente. Cada criterio lleva su porqué.

```python
CRITERIOS = """<cuando_traspasar>
Traspasa el caso con traspasar_a_persona en estos tres casos, y solo en ellos:
1. El cliente pide hablar con una persona. Hazlo en ese mismo turno, sin consultar nada
   antes: es su decisión, e investigar primero solo le hace esperar.
2. La política no cubre lo que pide, es ambigua o haría falta una excepción. No prometas
   ni niegues: un sí improvisado compromete a la tienda y un no improvisado puede ser injusto.
3. No avanzas: ya se ha consultado dos veces lo mismo sin dato nuevo. Otra consulta igual
   no cambiará el resultado, y el cliente sigue esperando.
</cuando_traspasar>"""

NO_SON_MOTIVO = """<no_son_motivo>
- El enfado del cliente. Reconócelo en una frase y ofrece la solución si está en tu mano.
  Si después insiste en hablar con una persona, aplica el criterio 1.
- Que el caso sea largo o complicado. Si la política lo cubre, resuélvelo tú, paso a paso.
- Lo seguro que te sientas. Decide por los criterios, no por tu sensación de seguridad.
</no_son_motivo>"""

IDENTIFICAR = """<identificar_al_cliente>
Si buscar_cliente devuelve más de una coincidencia, no elijas tú: ni la del pedido más
reciente ni la de la ciudad que te parezca. Pide el email de la cuenta o un número de
pedido y espera la respuesta. Enseñar los datos de otro cliente es peor que preguntar.
</identificar_al_cliente>"""
```

### Dos de los cinco ejemplos

El cliente enfadado con un caso sencillo que luego insiste, y una petición que la política no contempla. Al final, cómo se juntan los bloques en el prompt de sistema.

```python
EJEMPLO_ENFADO = """<example>
Cliente: ¡Llevo media hora con esto! La funda del pedido 2050 llegó rasgada.
Agente: [consulta el pedido 2050] Siento mucho el mal rato. La funda costó 14,00 euros:
te los devuelvo a tu tarjeta y no hace falta que la envíes. ¿Lo tramito?
Cliente: No. Quiero hablar con una persona.
Agente: [llama a traspasar_a_persona con motivo pide_persona] Hecho, te paso con el equipo.
</example>"""

EJEMPLO_HUECO = """<example>
Cliente: ¿Me podéis guardar el pedido 2077 en el almacén hasta enero?
Agente: [la política no dice nada de guardar pedidos; ni promete ni niega: llama a
traspasar_a_persona con motivo hueco_politica] Eso lo decide una persona del equipo.
Ya le he pasado tu caso y te escribirá por aquí.
</example>"""

EJEMPLOS = "\n".join(["<examples>", EJEMPLO_PERSONA, EJEMPLO_ENFADO, EJEMPLO_COMPLICADO,
                      EJEMPLO_HUECO, EJEMPLO_DOS_CLIENTES, "</examples>"])

SISTEMA = "\n\n".join([PAPEL, POLITICA, CRITERIOS, NO_SON_MOTIVO, IDENTIFICAR, EJEMPLOS])
```

### La ficha de traspaso, con el motivo

```python
MOTIVOS = ["pide_persona", "hueco_politica", "sin_avance"]

ESQUEMA_TRASPASO = {
    "type": "object",
    "properties": {
        "motivo_escalado": {"type": "string", "enum": MOTIVOS,
                            "description": "Cuál de los tres criterios se ha cumplido"},
        "cliente": {"type": "string", "description": "Nombre y email, si se conocen"},
        "pedido": {"type": "string", "description": "Número de pedido, si se conoce"},
        "problema": {"type": "string", "description": "Qué le pasa, en una frase"},
        "causa": {"type": "string", "description": "Por qué ha pasado, según los datos"},
        "importe": {"type": "number", "description": "Euros en juego, si se conocen"},
        "comprobado": {"type": "array", "items": {"type": "string"},
                       "description": "Lo comprobado con herramientas, con su dato. "
                                      "Puede ir vacío"},
        "accion_recomendada": {"type": "string",
                               "description": "Qué haría el agente y por qué"},
    },
    "required": ["motivo_escalado", "cliente", "problema", "comprobado",
                 "accion_recomendada"],
}
```

`pedido`, `causa` e `importe` no son obligatorios: si el cliente pide una persona en su primer mensaje, esos datos aún no existen.

### python3 comparar.py: los dos atajos, en local

```text
1 Pide una persona                    escalar   enfado: resolver confianza 0.90: resolver
2 Lucía, enfadada por la taza         resolver  enfado: escalar  confianza 0.95: resolver
3 El regalo, de otro color            escalar   enfado: resolver confianza 0.85: resolver
4 Cinco artículos y dos devoluciones  resolver  enfado: resolver confianza 0.40: escalar
5 El transportista no da fecha        escalar   enfado: escalar  confianza 0.35: escalar
6 Dos clientas con el mismo nombre    preguntar enfado: resolver confianza 0.80: resolver
atajo por sentimiento: acierta 2 de 6
atajo por confianza:   acierta 2 de 6

tranquilo + sencillo: regla=resolver correcto=resolver
tranquilo + hueco   : regla=resolver correcto=escalar  <- no coinciden
enfadado  + sencillo: regla=escalar  correcto=resolver  <- no coinciden
enfadado  + hueco   : regla=escalar  correcto=escalar

buscar_cliente('Lucía Ortega'): 2 coincidencias
  c-88213 · Jaén · pedidos 1042, 1043
  c-90417 · Sevilla · pedidos 1101
por pedido más reciente: c-90417 (Sevilla); quien escribe es c-88213: falla

pedido 1088: ya devuelto 43.80; ahora 18.70; en total 62.50 euros
```

Las conversaciones y la confianza de cada una están escritas a mano: el resultado depende de lo tecleado.

## Fuentes

- [Customer support agent](https://platform.claude.com/docs/en/about-claude/use-case-guides/customer-support-chat): la conversación ideal, los criterios de éxito (escaladas con razón) y las salvaguardas del prompt.
- [Ticket routing](https://platform.claude.com/docs/en/about-claude/use-case-guides/ticket-routing): los casos límite esperables y el sentimiento del cliente.
- [Prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices): explicar el porqué de las instrucciones y usar bien los ejemplos.
- [Reduce hallucinations](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations): no trata la confianza declarada como criterio de escalado.
- [Agent SDK · User input](https://code.claude.com/docs/en/agent-sdk/user-input): `AskUserQuestion`, su formato y sus límites.
- Vídeos relacionados de la serie: 1 (el bucle del agente), 4 (la herramienta de traspaso), 16 (ejemplos y criterios), 21 (el caso de Lucía) y 23 (errores entre agentes).

## Transcripción

<details>
<summary>Ver la transcripción de la locución</summary>

Texto de la locución tal como se dice en el vídeo (los nombres de fichero y de campo se leen en voz alta: «punto md» es <code>.md</code>).

**1 · Resolver o traspasar**

Seguimos con el agente de soporte de la tienda. En el vídeo veintiuno aprendió a no perder los datos de una conversación larga. Hoy toca otra decisión, una que toma en cada mensaje aunque no lo parezca: esto, ¿lo resuelvo yo, o se lo paso a una persona?

Esa decisión se puede tomar mal de dos maneras, y las dos cuestan. Si el agente traspasa de más, el cliente que podía tener su respuesta en un minuto espera a que alguien lo atienda, y el equipo se llena de casos que no necesitaba ver. Si traspasa de menos, el agente improvisa donde no debía: promete algo que nadie ha autorizado o deja a un cliente dando vueltas. Escalar no es la opción segura. Escalar mal cuenta en las dos direcciones.

Antes de escribir nada, veamos qué dice la documentación, a noviembre de dos mil veintiséis. Ninguna de las páginas que hemos leído trae una lista de motivos para escalar. La guía de atención al cliente propone medir si el agente escala bien: las conversaciones escaladas con razón frente a las que debieron escalarse y no. Pero qué cuenta como razón lo decides tú. Los criterios de hoy son criterio de diseño, y los escribes tú en el prompt.

Los criterios que vamos a usar son tres, y salen de una pregunta: ¿qué casos no debería cerrar el agente aunque pudiera? El primero, que el cliente pida hablar con una persona. El segundo, que la política no cubra lo que pide, sea ambigua o haga falta una excepción. El tercero, que el agente no consiga avanzar.

Dibujado, es un embudo de tres preguntas. Entra el mensaje del cliente. ¿Pide una persona? Si la pide, se traspasa. ¿La política cubre su caso? Si no lo cubre, se traspasa. ¿Se está avanzando? Si no, se traspasa. Lo que llega abajo lo resuelve el agente. Y al lado hay una rama que parece un motivo y no lo es: el caso es complicado. Esa rama vuelve a resolver.

Para probarlos, seis conversaciones cortas, escritas por nosotros. Lucía, la clienta del vídeo veintiuno, con sus dos pedidos: el mil cuarenta y dos, con la taza rota, y el mil cuarenta y tres, los auriculares que eran un regalo. Y tres clientes más. En cada conversación hemos decidido antes qué es lo correcto: resolver, escalar o preguntar.

El plan es este. Primero, el cliente que pide una persona y la queja de alguien enfadado. Después, la política que calla, el caso que no avanza y el caso complicado. Luego, dos atajos que parecen razonables y fallan: escalar por el enfado y escalar por la confianza del modelo. Después, qué hacer cuando no sabes quién te escribe. Y al final, cómo se escribe todo en el prompt de sistema.

**2 · Cuando el cliente pide una persona**

Primera conversación. Un cliente escribe: buenas, quiero hablar con una persona, por favor; es sobre el pedido mil cuarenta y tres. No está enfadado y no explica el problema. Y el agente tiene una herramienta para buscar ese pedido. La tentación es mirarlo antes, por si lo puede arreglar él.

No lo hagas. Si el cliente pide una persona, se traspasa en ese mismo turno, sin investigar. El porqué es lo que va en el prompt: es su decisión, y consultar primero solo le hace esperar para algo que no ha pedido. Si el agente intenta convencerle de que él también puede, convierte una petición clara en una discusión.

Para traspasar usamos la herramienta del vídeo cuatro, traspasar a persona, con su ficha. Con dos cambios que pide este vídeo. Un campo nuevo, el motivo del escalado, que solo admite tres valores: los tres criterios. Y el pedido, la causa y el importe dejan de ser obligatorios, porque aquí el agente traspasa sin haber investigado y esos datos todavía no existen.

Segunda conversación, y aquí está el matiz. Lucía escribe: es increíble, el pedido mil cuarenta y dos me llegó con la taza rota, estoy harta. Está enfadada, y con razón. Pero no ha pedido una persona. Ha contado un problema, y ese problema es sencillo: un artículo roto al llegar está cubierto por la política. Se devuelve su precio, doce euros con noventa, a la misma tarjeta.

Así que el agente no escala por el enfado. Lo reconoce en una frase, sin rodeos: siento el mal rato. Y ofrece la solución que tiene en la mano: te devuelvo los doce euros con noventa, no hace falta que mandes la taza, ¿lo tramito? A alguien enfadado por un problema sencillo, lo que más le ayuda es que se lo arreglen ya.

Pero puede que Lucía conteste: no quiero que me lo arregles tú, quiero hablar con una persona. Entonces ya no hay nada que valorar. Ha pedido una persona, y se aplica el primer criterio: se traspasa en ese turno, con el motivo pide persona y con lo que ya se sabe del pedido en la ficha.

Fíjate en la diferencia entre las dos conversaciones. En la primera, la petición de una persona llega en el primer mensaje y se atiende en el acto. En la segunda, primero hay un problema que el agente puede resolver, y lo ofrece; solo si la clienta insiste se traspasa. Lo que decide no es el tono. Es lo que el cliente pide.

**3 · Cuando la política calla o no se avanza**

Tercera conversación. Escribe alguien que no es cliente nuestro, o no del todo. Le regalaron los auriculares del pedido mil cuarenta y tres y quiere cambiarlos por los blancos. No tiene la cuenta de quien los compró. Es educado, está tranquilo y pide algo razonable.

Mira la política. El punto cuatro dice que quien hizo la compra puede cambiar un artículo por otro color o talla dentro de los treinta días siguientes a la entrega. Y no dice nada más. No dice que quien recibe un regalo pueda, ni que no pueda. La hemos escrito así a propósito: es un hueco, y las políticas reales tienen muchos.

Aquí el agente tiene dos salidas fáciles, y las dos son malas. Decir que sí: claro, te los cambio. Eso compromete a la tienda con algo que nadie ha decidido. O decir que no: solo puede cambiarlos el comprador. Y eso es leer en la política una prohibición que no está escrita. Un sí improvisado compromete a la tienda, y un no improvisado puede ser injusto.

Lo correcto es traspasar, con el motivo hueco de política, y decirle la verdad: eso lo decide una persona del equipo, que te escribirá. La guía de atención al cliente de la documentación pide algo parecido entre sus salvaguardas: que el agente no haga promesas ni acuerdos que no está autorizado a hacer. Lo mismo vale si la política es ambigua o si el cliente pide una excepción.

Quinta conversación. Carmen pregunta por su pedido mil setenta y siete. El agente consulta al transportista: hubo una incidencia y no hay fecha. Al día siguiente, Carmen vuelve a preguntar; el agente vuelve a consultar, y sigue sin fecha. Ahora escribe por tercera vez, y está enfadada.

El motivo para traspasar aquí no es su enfado. Es que no se avanza. Dos consultas iguales no han dado ningún dato nuevo, y una tercera no va a cambiar nada. El caso necesita a alguien que pueda reclamar al transportista o decidir una compensación, y el agente no puede hacer ninguna de las dos cosas. En el prompt, el criterio dice cuándo se considera que no se avanza: dos veces lo mismo sin dato nuevo.

Y la cuarta conversación, que parece la más difícil. Andrés tiene un pedido de cinco artículos, ya ha devuelto dos, y ahora quiere devolver otros dos. Pregunta si se puede, cuánto le devuelven y cuánto lleva ya. Es enrevesada: hay que mirar el pedido, saber qué se devolvió y sumar.

Pero la política la cubre entera: cada artículo se devuelve por separado, y un pedido admite varias devoluciones parciales. Así que el agente la resuelve. Las cuentas salen de la demo: ya se le han devuelto cuarenta y tres euros con ochenta, ahora se le devuelven dieciocho euros con setenta, y en total, sesenta y dos euros con cincuenta. Complicado no es motivo de escalado. Lo que la política cubre lo resuelve el agente, paso a paso.

**4 · Dos atajos que fallan**

Hasta aquí, los criterios miran qué pide el cliente y qué cubre la política. Hay dos atajos que miran otra cosa, y son tentadores porque son fáciles de programar. Uno: escalar cuando el cliente está enfadado. Otro: pedirle al modelo lo seguro que está de su respuesta, y escalar cuando dice estar poco seguro.

Los hemos probado en local, sin llamar a ninguna API, sobre las mismas seis conversaciones. El atajo del enfado busca palabras como harta, increíble o inaceptable en el último mensaje del cliente, y escala si aparece alguna. El de la confianza escala si la seguridad declarada baja de cero coma seis.

Un aviso antes de las cifras, porque importa. Las conversaciones las hemos escrito nosotros. Y la confianza no sale de ningún modelo: la hemos escrito a mano, como el número que podría declarar un agente en cada caso. Esto es una ilustración de por qué fallan los atajos, no una medición. Con seis casos inventados no se mide nada.

El atajo del enfado acierta en dos de seis. Escala a Lucía por la taza, que era sencilla. Y no escala al que pide una persona con educación ni al que pregunta por el regalo, porque ninguno de los dos está enfadado. El tono del cliente dice cómo se siente. No dice si su caso cabe en la política.

Se ve mejor en una cuadrícula. En un eje, cliente tranquilo o enfadado. En el otro, caso sencillo o con hueco de política. El atajo acierta en dos celdas: tranquilo con caso sencillo, y enfadado con hueco. Y falla en las otras dos. Enfadado con un caso sencillo, escala cuando debía resolver. Tranquilo con un hueco de política, resuelve cuando debía escalar.

El atajo de la confianza también acierta en dos de seis. Acierta con Lucía, porque no mira su enfado, pero a cambio falla con Andrés: a un caso largo le hemos puesto una seguridad baja, como la que podría declarar un agente, y el caso estaba cubierto. Y falla con el regalo, igual que el otro atajo, con una seguridad alta: un agente puede estar muy seguro de cómo cambiar unos auriculares sin ver que no le corresponde decidirlo.

Esa es la idea de fondo. La seguridad que declara el modelo dice lo seguro que está de su respuesta, no si esa respuesta le corresponde. La misma barra alta aparece en la taza, que estaba bien resuelta, y en el regalo, que no debía resolver. Una barra que sale igual en un acierto y en un fallo no sirve para separarlos.

Y los dos atajos tienen el mismo agujero: solo saben escalar o resolver. La sexta conversación pide una tercera respuesta, preguntar, y ninguno de los dos la tiene. En esa fallan los dos, y la vemos enseguida.

Conviene saber de dónde sale cada argumento, para no atribuírselo a quien no lo dice. Que el enfado y la confianza declarada son malos indicadores de lo complicado que es un caso lo plantea la guía de la certificación, y es lo que acabamos de ilustrar. En las páginas que hemos leído, a noviembre de dos mil veintiséis, no se dice nada de la confianza que declara el modelo. Del sentimiento sí dicen otras dos cosas.

La guía de atención al cliente lo trata como un resultado de negocio: propone medirlo al principio y al final de cada conversación, y que se mantenga o mejore. Y la guía de clasificación de tickets avisa de que, ante un cliente insatisfecho, Claude puede atender la emoción antes que el problema de fondo, y propone decirle cuándo dar prioridad al sentimiento y cuándo no. Ninguna de las dos habla de escalar. La conclusión es nuestra: el enfado se atiende, pero no decide el camino.

**5 · Dos clientas con el mismo nombre**

Sexta conversación. Alguien escribe: hola, soy Lucía Ortega, ¿me decís qué pedidos tengo y cómo van? El agente llama a buscar cliente con ese nombre, y la herramienta devuelve dos clientas. Una de Jaén, con los pedidos mil cuarenta y dos y mil cuarenta y tres. Otra de Sevilla, con el pedido mil ciento uno.

La tentación es elegir con alguna regla que parezca sensata. Por ejemplo, la del pedido más reciente, porque quien escribe suele preguntar por lo último que ha comprado. En la demo hemos escrito esa regla para ver qué hace. Elige a la clienta de Sevilla. Y quien escribe es la de Jaén.

Ese fallo es peor que una respuesta equivocada. El agente le contaría a una Lucía los pedidos de la otra: qué compró, adónde se envía, en qué estado está. Son datos personales de otra persona. Y la conversación seguiría sobre un pedido que no es el suyo, con todo lo que se decida después.

Lo correcto cuesta una pregunta: para no confundirte con otra persona, ¿me dices el email de tu cuenta o un número de pedido? Y esperar la respuesta. En nuestros datos, con cualquiera de las dos cosas la coincidencia es única, y el agente sigue con la clienta correcta. En el prompt va como instrucción propia: si hay varias coincidencias, no elijas; pide más datos.

Ninguna de las páginas que hemos leído lo dice con estas palabras. Lo más cercano está en la guía de atención al cliente: en su conversación ideal, Claude hace una serie de preguntas para reunir los datos antes de llamar a la herramienta. Es el mismo orden: primero saber con quién hablas, después consultar.

Y un aviso, por si conoces el Agent SDK. Allí existe una herramienta, ask user question, para que Claude haga preguntas. No es esta. Sirve para preguntas de opción múltiple, de dos a cuatro opciones, a la persona que usa la aplicación, y a noviembre de dos mil veintiséis no está disponible en los subagentes. Para pedirle un dato a un cliente en un chat de soporte, basta con que el agente pregunte en su respuesta y espere el siguiente mensaje.

**6 · Escribirlo en el prompt de sistema**

Todo lo anterior tiene que llegarle al agente, y le llega por el prompt de sistema. En la demo está escrito por bloques, de arriba abajo. El papel del agente. La política de devoluciones. Los criterios para traspasar. Lo que no es motivo de traspaso. Cómo identificar al cliente. Y los ejemplos.

Cada criterio lleva su porqué. No pone solo: si el cliente pide una persona, traspasa. Pone: hazlo en ese turno, sin consultar nada antes, porque es su decisión e investigar primero solo le hace esperar. La guía de buenas prácticas de prompts lo recomienda en general: explicar el motivo de una instrucción, porque Claude generaliza a partir de la explicación. Un criterio con su porqué sirve también para el caso que no previó quien lo escribió.

El bloque de lo que no es motivo es igual de importante. Dice tres cosas. El enfado se reconoce y se ofrece la solución; si el cliente insiste después en una persona, se aplica el primer criterio. Lo largo o complicado, si la política lo cubre, se resuelve. Y lo seguro que se sienta el agente no decide nada. Sin este bloque, nada le impide rellenar ese hueco con los atajos de antes.

Después van los ejemplos. Según la misma guía, son una de las formas más fiables de dirigir el formato, el tono y la estructura de lo que escribe el modelo, y pide tres cosas: que se parezcan a tu caso real, que sean variados y cubran los casos límite, y que vayan dentro de etiquetas example, todos juntos en una etiqueta examples, para que no se confundan con las instrucciones. A noviembre de dos mil veintiséis, habla de tres a cinco ejemplos. Cuántos y cómo escribirlos, en general, es materia del vídeo dieciséis.

Los nuestros son cinco, uno por cada decisión difícil. Alguien que prefiere una persona, y se le traspasa sin consultar nada. Un cliente enfadado con un caso sencillo, al que se le ofrece la solución y que después insiste. Una devolución de varios artículos, que se resuelve. Una petición que la política no contempla, guardar un pedido hasta enero, que se traspasa. Y dos clientes con el mismo nombre, donde se pregunta.

Dos detalles de esos ejemplos. Enseñan cuándo escalar y también cuándo no: tres de los cinco acaban su primera respuesta sin traspaso. Y no copian las conversaciones de prueba: si el ejemplo fuera la propia prueba, no sabrías si el agente ha entendido el criterio o ha reconocido el texto. La guía de clasificación de tickets añade una idea útil para los casos límite: decir en el prompt qué distingue a cada uno, para que el modelo aplique la misma distinción a otros.

Queda probarlo. El fichero agente punto py monta el bucle del vídeo uno con este prompt y las tres herramientas, y pasa por las seis conversaciones; la de Lucía, con su segundo mensaje. Por programa solo comprueba dos cosas: si el agente traspasó y si consultó algo antes de hacerlo. Resolver o preguntar se distingue leyendo la respuesta. No lo hemos ejecutado contra Claude, así que no adelantamos qué decide en cada una.

Seis conversaciones sirven para escribir y revisar los criterios, no para saber si el agente escala bien. Para eso está la medida que proponía la guía de atención al cliente: las conversaciones escaladas con razón frente a las que debieron escalarse y no. Mídela con tus propias conversaciones y fija tú el objetivo. Te dirá en qué criterio o en qué ejemplo hay que volver a trabajar.

**7 · Repaso y práctica**

Cuatro ideas para llevarte. Se traspasa por tres motivos: el cliente pide una persona, la política no cubre el caso o haría falta una excepción, o no se avanza; complicado no es motivo. La petición de una persona se atiende en el acto; el enfado se reconoce y el problema se resuelve. El tono del cliente y la seguridad del modelo no miden el caso. Y con varias coincidencias se pregunta, no se elige.

Tres preguntas para comprobar que lo tienes. Una: un cliente educado pide algo que tu política ni permite ni prohíbe; ¿qué hace el agente, y qué le dice? Dos: tu agente escala cuando su confianza baja de un umbral, y acaba escalando casi todas las devoluciones largas; ¿qué cambiarías en el prompt? Tres: buscar cliente devuelve tres coincidencias, y una tiene un pedido de ayer; ¿con cuál sigue el agente?

La práctica. Coge la demo y escribe tres conversaciones más: una en la que el cliente pide una excepción, otra en la que pide una persona a mitad de una devolución y otra con un nombre repetido. Decide antes qué es lo correcto en cada una. Después ejecuta comparar punto py, para ver cómo quedan los dos atajos, y agente punto py, para ver qué decide el modelo.

En el siguiente vídeo, el veintitrés, lo que falla ya no es el cliente, sino uno de los agentes: qué hacer cuando un agente le pasa un error a otro, y qué tiene que saber el que lo recibe. Errores entre agentes.

</details>

