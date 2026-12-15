---
title: "Vídeo 30 · Repaso por escenarios"
description: "El repaso final de la serie: los seis tipos de sistema que plantea la guía de la certificación, contados con la tienda, qué decisiones pide cada uno y en qué vídeo se explicaron, con preguntas abiertas propias del curso y su respuesta orientativa."
ruta: "claude-certified-architect"
orden: 30
duracion: "21 min"
video: "30-repaso-por-escenarios.mp4"
subtitulos: "/subtitulos/claude-certified-architect/30-repaso-por-escenarios.es.vtt"
---

El repaso final de la serie: los seis tipos de sistema que plantea la guía de la certificación, contados con la tienda, qué decisiones pide cada uno y en qué vídeo se explicaron, con preguntas abiertas propias del curso y su respuesta orientativa.

<p class="guia__nota">Dura 21 min. Los títulos de cada capítulo saltan a ese punto del vídeo.</p>

> **Sobre las preguntas:** son nuestras, abiertas y sin opciones. No hemos visto el examen ni sabemos cómo pregunta: sirven para comprobar que sabes razonar cada decisión. Las respuestas son orientativas. Para sacarles partido, intenta contestar antes de leer la respuesta.

## Resumen por capítulos

### 1 · Cómo funciona este repaso

<p><button type="button" class="ir-a" data-t="18">▶ Ir a 0:18</button></p>

- **El último vídeo de la serie, sin nada nuevo.** Comprueba si lo visto te sirve cuando una situación mezcla varias decisiones a la vez, que es lo que pasa al construir de verdad y es también como ordena sus preguntas la guía de la certificación.
- **Escenarios.** Según la guía, las preguntas se agrupan en escenarios: una situación de diseño que enmarca un grupo de preguntas. Describe seis y cada examen saca cuatro al azar (vídeo 00). No sabemos cuáles te tocarán ni si unos salen más que otros, así que se repasan los seis.
- **Cada escenario,** contado con nuestras palabras y con el caso de la tienda que lo prepara; después, las decisiones que pide y en qué vídeos se explicaron; y al final, preguntas abiertas.
- **La mecánica:** pregunta, cuenta atrás en pantalla, pausa y contesta en voz alta o por escrito (la diferencia entre creer que lo sabes y saberlo se nota al decirlo). Después, una respuesta corta y el vídeo al que volver.
- **El banco completo** está en la demo: seis escenarios con cuatro preguntas cada uno (24) y tres más de cierre. En el vídeo salen dos o tres por escenario; las demás, para casa.
- **La guía y la documentación de hoy no van a la par.** En las respuestas oirás «a noviembre de 2026». Los cambios que más pesan:

| Qué ha cambiado, a noviembre de 2026 | Vídeo |
|---|---|
| La herramienta que lanza subagentes (agentes que lanza otro agente, con su propia conversación), que la guía llama `Task`, hoy se llama `Agent` | 03 |
| En varios de los modelos más recientes, obligar al modelo a usar una herramienta da un error | 09 |
| Los servidores MCP (los que ofrecen herramientas a un agente con el protocolo MCP) se configuran en tres alcances, no en dos | 10 |
| En una skill, `allowed-tools` da permiso a las herramientas que lista, pero no quita las demás | 12 |
| El modo que la documentación recomienda para scripts (`--bare`) arranca sin cargar `CLAUDE.md` | 15 |

### 2 · Un agente que atiende a clientes

<p><button type="button" class="ir-a" data-t="152">▶ Ir a 2:32</button></p>

- **El escenario, con nuestras palabras:** un agente de soporte hecho con el Agent SDK (la librería para programar agentes con el motor de Claude Code). Atiende a clientes que no siempre explican bien lo que quieren, consulta y actúa sobre los sistemas de la empresa con herramientas propias servidas por MCP, y cierra él mismo todo lo que puede sin dejar de pasar a una persona lo que toca.
- **En la tienda:** el agente de soporte de Lucía y sus pedidos. La práctica del vídeo 26 lo junta todo.

| Decisión | Vídeo |
|---|---|
| El bucle y cuándo parar | 01 |
| Qué regla garantizas con código y cuál basta con pedir | 04 |
| Descripciones que separan herramientas parecidas | 07 |
| Errores que el agente pueda usar | 08 |
| Qué herramientas tiene y en qué orden las llama | 09 |
| No perder los datos del caso en una conversación larga | 21 |
| Cuándo escalar a una persona y qué hacer si no está claro quién escribe | 22 |

- **Pregunta.** La tienda decide que ningún reembolso por encima de cierto importe sale sin que lo mire una persona. ¿Dónde pones esa regla, por qué ahí y no en el prompt, y qué tiene que recibir la persona que lo revisa?
  - **Respuesta orientativa:** en un hook antes de la herramienta de reembolso (código que se ejecuta antes de cada llamada y puede bloquearla). Lee el importe y, si pasa del límite, deniega la llamada con un motivo que redirige: no lo hagas tú, pásaselo a una persona. En el prompt se cumpliría casi siempre, pero si incumplirla una vez cuesta dinero, va en código. La persona no ha visto la conversación, así que recibe una ficha: cliente, pedido, problema, importe, lo comprobado y la acción recomendada. Vídeo 04.
- **Pregunta.** El servicio de envíos no responde. Esa misma tarde, otro cliente quiere devolver unas zapatillas fuera de plazo. ¿Qué tiene que devolver la herramienta en cada caso para que el agente haga cosas distintas?
  - **Respuesta orientativa:** las dos, un resultado marcado como error, pero distinto por dentro. Envíos caído es pasajero: la herramienta ya reintentó, y su detalle dice que no se sabe el estado para que el agente no afirme nada. Fuera de plazo es de negocio: no se reintenta y trae el motivo para explicárselo al cliente. La convención (tipo, reintentable y frase para el cliente) es nuestra y va dentro del texto. Vídeo 08.
- **Pregunta.** Un cliente muy enfadado pide algo que la política cubre sin problema. ¿Escalas a una persona? ¿Y si lo que pide, sin más, es hablar con una persona?
  - **Respuesta orientativa:** el enfado no es motivo para escalar. Se reconoce en una frase y se resuelve lo que la política cubre: a alguien enfadado por algo sencillo, lo que más le ayuda es que se lo arreglen ya. Si pide una persona, se le traspasa en el acto, sin intentar resolverlo antes. Los motivos para traspasar son tres: lo pide el cliente, la política no cubre el caso (o haría falta una excepción) o no se avanza. Vídeo 22.

### 3 · Un equipo que trabaja con Claude Code

<p><button type="button" class="ir-a" data-t="340">▶ Ir a 5:40</button></p>

- **El escenario, con nuestras palabras:** un equipo de desarrollo mete Claude Code en su trabajo diario y lo deja configurado para todos: instrucciones del proyecto, atajos propios para lo que se repite y el criterio de cuándo pensar un plan antes de tocar nada.
- **En la tienda:** el repositorio con Ana y Luis. La práctica del vídeo 27 lo monta entero.

| Decisión | Vídeo |
|---|---|
| Dónde va cada instrucción y qué ve cada persona; reglas que solo cargan con ciertas rutas | 11 |
| Herramientas integradas y servidores MCP | 10 |
| Comandos y skills | 12 |
| Plan o ejecución directa | 13 |
| Refinar con ejemplos, tests y entrevista | 14 |
| El contexto en sesiones largas | 24 |

- **Pregunta.** Luis dice que Claude no respeta la norma de que los importes van en céntimos; a Ana sí, en el mismo repositorio. ¿Dónde miras primero y qué puede estar pasando?
  - **Respuesta orientativa:** en qué fichero está la norma. Si Ana la escribió en su `CLAUDE.md` de usuario, el de su carpeta personal, solo le llega a ella: no viaja con git. Lo compruebas en la sesión de Luis con `/memory` o con `/context`, en la lista de ficheros cargados. Una norma de equipo va en el del proyecto. Y si es una regla por ruta, quizá Luis aún no ha abierto un fichero que la active. Vídeo 11.
- **Pregunta.** Hay una convención que solo vale para los tests, y los tests están repartidos por todas las carpetas. ¿Dónde la escribes y en qué momento la ve Claude?
  - **Respuesta orientativa:** en `.claude/rules/`, con una cabecera `paths` que cubra los tests. No se carga al arrancar: entra cuando Claude lee, escribe o edita un fichero que coincide. Si la sesión se compacta, sale, y vuelve con el siguiente test que abra. Un `CLAUDE.md` en cada carpeta te obligaría a repetirla en todas. Vídeo 11.
- **Pregunta.** Cada vez que la tienda abre una zona de envío nueva, alguien repite a mano los mismos tres pasos. ¿Qué construyes y qué decides en su configuración?
  - **Respuesta orientativa:** una skill de proyecto, que viaja con el repositorio, con su descripción, una pista para el argumento de la zona y que solo la puedas lanzar tú, porque cambia código y el momento lo decides tú. Cuidado con `allowed-tools`: a noviembre de 2026 da permiso a las herramientas que lista, pero no quita las demás. Para quitarlas está `disallowed-tools` o una regla `deny` en los ajustes. Vídeo 12.

### 4 · Una investigación con varios agentes

<p><button type="button" class="ir-a" data-t="504">▶ Ir a 8:24</button></p>

- **El escenario, con nuestras palabras:** un agente principal hecho con el Agent SDK reparte el trabajo entre otros agentes, cada uno con su especialidad, junta lo que traen y entrega un informe en el que cada afirmación dice de dónde sale.
- **En la tienda:** por qué subieron las devoluciones en octubre. La práctica es la del vídeo 29.

| Decisión | Vídeo |
|---|---|
| El reparto y sus huecos | 02 |
| Qué contexto va en cada encargo y cómo se lanza en paralelo | 03 y 05 |
| Sesiones que se reanudan o se bifurcan | 06 |
| Qué herramientas tiene cada papel | 09 |
| Errores que suben junto con lo que sí se leyó | 23 |
| La procedencia y los conflictos | 25 |

- **Pregunta.** El informe final no dice nada de las tallas y luego resulta que eran la causa. ¿Dónde buscas el fallo, en los subagentes, en el reparto o en la síntesis? ¿Y qué cambias?
  - **Respuesta orientativa:** empiezas por el reparto, comparándolo con los criterios escritos. Si nadie respondía de producto y talla, es un hueco del reparto y se cubre delegando solo eso (vídeo 02). Si alguien respondía, miras su informe. Y si el informe traía las tallas y la síntesis no, el fallo está en lo que recibió el sintetizador: un resumen en vez de los hallazgos completos con su procedencia (vídeo 03).
- **Pregunta.** La fuente de reseñas no responde. ¿Qué tiene que recibir el coordinador del subagente que la consultaba, y cómo se tiene que notar en el informe final?
  - **Respuesta orientativa:** un error con forma, no una lista vacía: qué tipo de fallo, qué se intentó y cuántas veces, lo que se llegó a leer antes de caer y qué alternativas hay. El coordinador sigue sin esa fuente, no cancela la investigación, y decide si busca en otra o reintenta más tarde. En el informe, las reseñas salen como un hueco, no como que nadie se queja. Vídeo 23.
- **Pregunta.** Dos fuentes dan cifras distintas de devoluciones en octubre. ¿Qué necesitas saber de cada cifra antes de decir que se contradicen, y qué hace el informe si de verdad se contradicen?
  - **Respuesta orientativa:** cómo y cuándo se contó cada una. En la tienda, una contaba por fecha de solicitud y la otra por fecha de entrada en almacén, y las dos eran correctas. Por eso cada hallazgo viaja con su fuente, su fecha y su método. Si de verdad se contradicen, el informe enseña las dos y anota el conflicto: no elige una ni hace la media. Vídeo 25.

### 5 · Código ajeno e integración continua

<p><button type="button" class="ir-a" data-t="672">▶ Ir a 11:12</button></p>

- **Dos escenarios en el mismo repositorio.** El primero, con nuestras palabras: un asistente hecho con el Agent SDK que acompaña a quien programa en un código que no escribió. Lo recorre, explica cómo está montado y hace el trabajo mecánico, con las herramientas integradas de ficheros, búsqueda y terminal, y con servidores MCP.
- **En la tienda:** la tienda grande del vídeo 24, con un total del ticket que no cuadra.

| Decisión | Vídeo |
|---|---|
| Elegir la herramienta integrada para cada búsqueda o cambio; cuándo hace falta un servidor MCP | 10 |
| Explorar poco a poco y delegar la exploración | 13 y 24 |
| Notas y estado para no perder el hilo | 24 |
| Descomponer el trabajo | 03 y 05 |

- **Pregunta.** Tienes que averiguar quién llama al cálculo del envío en un código que no conoces. ¿Por dónde empiezas, y qué no haces de entrada?
  - **Respuesta orientativa:** buscas el nombre de la función dentro de los ficheros, sin leerlos enteros. Si alguno la reexporta con otro nombre, buscas también ese, o la lista se queda corta. En un código grande, pides primero un mapa o mandas la exploración a un subagente con una pregunta concreta que te devuelve un resumen. Lo que no haces es leerlo todo ni tocar nada. Vídeos 10, 13 y 24.
- **Pregunta.** La exploración se corta después del segundo explorador. ¿Qué tiene que haber dejado escrito cada uno para no empezar de cero, y qué hace el coordinador al volver?
  - **Respuesta orientativa:** cada explorador deja su informe en disco, y un manifiesto dice la pregunta, las fases y qué está hecho o pendiente. Al volver, el coordinador lo lee primero, relanza solo lo pendiente y mete en cada encargo lo que ya se encontró. El manifiesto es un patrón nuestro, no una función de Claude Code ni del Agent SDK. Vídeo 24.
- **El segundo escenario, con nuestras palabras:** Claude Code ejecutándose solo, sin nadie delante, cada vez que llega un cambio al repositorio. Revisa, sugiere pruebas y deja comentarios que el equipo pueda aplicar, sin tantas falsas alarmas que acaben ignorándolo. En la tienda, el cambio de las devoluciones parciales revisado en la integración continua.

| Decisión | Vídeo |
|---|---|
| Ejecutar sin interfaz, con una salida que cumpla un esquema, y llevar hasta allí el contexto del proyecto | 11 y 15 |
| Criterios explícitos y ejemplos | 16 |
| Un revisor que no escribió el código, y varias pasadas | 20 |
| No repetir lo que ya dijo | 15 |
| Aprender de los hallazgos que el equipo descarta | 18 |

- **Pregunta.** El revisor comenta cada bucle como un posible problema de rendimiento y el equipo ha dejado de leerlo. ¿Qué cambias en el prompt, y qué haces con esa categoría mientras lo arreglas?
  - **Respuesta orientativa:** cambias el «sé conservador» por criterios explícitos: qué se informa y qué no, con su porqué, y cada severidad con un ejemplo de código. Mientras reescribes el criterio, apagas la categoría, porque una que mete ruido hace que el equipo deje de fiarse del revisor entero. Y apuntas los descartes con su patrón, para saber qué falla y comprobar el arreglo. Vídeos 16 y 18.
- **Pregunta.** El trabajo de la integración continua no aplica las normas del `CLAUDE.md` de la tienda, las mismas que Claude respeta en el portátil de Ana. ¿Qué puede estar pasando?
  - **Respuesta orientativa:** lo primero, si el paso usa `--bare`. A noviembre de 2026, la documentación lo recomienda para scripts, y con él Claude Code arranca sin cargar `CLAUDE.md`, hooks, skills ni servidores MCP. Se lo pasas a mano con `--append-system-prompt-file`. Si no es eso, la norma puede estar en el fichero de usuario de alguien. Vídeos 15 y 11.

### 6 · Documentos que se convierten en datos

<p><button type="button" class="ir-a" data-t="914">▶ Ir a 15:14</button></p>

- **El escenario, con nuestras palabras:** un sistema que convierte documentos escritos de cualquier manera en datos con una forma fija, comprobados contra un esquema, que otros programas usan sin mirarlos. Los documentos raros no pueden romperlo ni colarse con datos inventados.
- **En la tienda:** los tickets de compra. La práctica es la del vídeo 28.

| Decisión | Vídeo |
|---|---|
| Un esquema que no obligue a inventar | 17 |
| Validar y reintentar solo cuando sirve | 18 |
| Ejemplos para formatos distintos | 16 |
| Lotes para lo que puede esperar | 19 |
| Recortar lo que entra | 21 |
| Una confianza calibrada, con revisión humana donde hace falta | 25 |

- **Pregunta.** La extracción de un ticket cumple el esquema, pero las líneas no suman el total. ¿La reintentas? ¿Y si, donde va el envío, el ticket dice «portes según albarán»?
  - **Respuesta orientativa:** si el dato está en el ticket, sí: un reintento con el documento, la extracción fallida y los errores concretos, y con un tope. Con «portes según albarán» el dato no está en el papel y no se reintenta: el envío va a `null` y se pide el albarán o pasa a una persona. Reintentar ahí puede acabar en un envío de cero que cuadra por casualidad. Vídeos 17 y 18.
- **Pregunta.** ¿Qué tickets mandas por lotes y cuáles no? Si te comprometes a registrar cada ticket en un día, ¿cada cuánto tienes que enviar el lote?
  - **Respuesta orientativa:** por lotes, lo que no espera nadie, como el registro de los tickets; lo que bloquea a alguien, como la respuesta a un cliente, en síncrono. A noviembre de 2026, un lote cuesta la mitad pero puede tardar hasta 24 horas, y entonces caduca. Con un día de compromiso no hay intervalo que lo garantice: el lote solo ya puede gastar el día entero. O alargas el compromiso, o esos tickets van en síncrono. Vídeo 19.
- **Pregunta.** La precisión global de la extracción es alta, pero el envío de los tickets escaneados falla mucho. ¿Cómo lo habrías visto antes de automatizar, y qué haces con esos tickets?
  - **Respuesta orientativa:** midiendo por tipo de documento y por campo, y cruzando las dos cosas, porque la media tapa un segmento pequeño que va mal. Ese segmento no se automatiza: el envío de los escaneados va a revisión aunque el modelo diga estar seguro, porque esa seguridad solo vale cuando la has calibrado con datos etiquetados. Y lo que pasa sin revisar se sigue midiendo con una muestra por tipo. Vídeo 25.

### 7 · Repaso y práctica

<p><button type="button" class="ir-a" data-t="1072">▶ Ir a 17:52</button></p>

- **Cuatro ideas de toda la serie:**
  - Lo que tiene que cumplirse siempre lo garantiza tu código; el prompt guía.
  - Cada agente solo sabe lo que tú le pasas.
  - Que falte un dato tiene que verse: un error con forma, un `null`, un hueco en el informe.
  - Donde la guía y la documentación no coinciden, aprende las dos cosas, cada una con su fecha.
- **Tres preguntas que cruzan escenarios:**
- **Pregunta.** El límite del reembolso, que el agente de soporte lea primero el formulario del ticket, y las cuentas de un ticket de compra. ¿Qué tienen en común y dónde vive cada uno?
  - **Respuesta orientativa:** los tres tienen que cumplirse siempre, así que ninguno se deja solo en manos del prompt. El límite, en un hook (vídeo 04). El primer paso, hecho por tu código antes del bucle o vigilado por un hook (vídeo 09). Las cuentas, en una comprobación de tu programa después de extraer (vídeo 18).
- **Pregunta.** El subagente de tallas, el revisor de la integración continua y el revisor independiente. ¿Qué saben de lo que pasó antes de que llegaran?
  - **Respuesta orientativa:** solo lo que les pasas. El subagente, lo que pone su encargo (vídeo 03). El revisor de la integración continua, lo que le das por opciones si arranca sin cargar nada (vídeo 15). El independiente, el diff y los criterios, a propósito (vídeo 20). El contexto se diseña: lo que no va en el encargo, para ellos no existe.
- **Pregunta.** Una lista vacía de reseñas, un ticket sin fecha y un envío escaneado con mucha confianza. ¿Qué error de diseño se repite en los tres?
  - **Respuesta orientativa:** que la falta de un dato no se ve. Un fallo de acceso que parece un vacío (vídeos 08 y 23). Una fecha inventada porque el esquema no admite `null` (vídeo 17). Una seguridad declarada que nadie ha calibrado (vídeo 25). La solución es la misma en los tres: que el «no lo sé» tenga su propia forma.
- **Práctica:** ejecuta el programa de repaso de la demo; te saca una pregunta al azar de cada escenario y espera tu respuesta antes de enseñarte la orientativa. Contesta por escrito, sin mirar; las que no te salgan te dicen a qué vídeos volver. Después, construye las cuatro prácticas (vídeos 26 a 29) con datos tuyos en vez de los de la tienda.
- **Aquí termina la serie.** Si te vas a examinar, comprueba antes que la guía de la certificación sigue siendo la versión 1.2, de diciembre de 2026, porque los escenarios y las tareas pueden cambiar, y repasa con la documentación de ese día: ya has visto cuánto se mueve.
- **Una serie independiente:** no es de Anthropic y Anthropic no la respalda. Está escrita con la documentación pública y con ejemplos y preguntas nuestros, sin haber visto el examen. Verla no basta para aprobar. Lo que sí deja es una costumbre: preguntarte, en cada sistema que construyas, quién decide cada cosa y qué pasa cuando algo falla.

## Código y comandos

El programa de repaso de la demo. Es Python local: no llama a la API ni necesita clave.

### Lanzar el repaso

```bash
python3 repaso.py                 # una pregunta al azar de cada escenario
python3 repaso.py --escenario 3   # solo del escenario 3
python3 repaso.py --semilla 7     # el mismo sorteo cada vez
python3 repaso.py --comprobar     # solo la comprobación y el resumen
```

Enseña la pregunta, espera tu respuesta y después la orientativa, con los vídeos a los que volver.

### Comprobar el banco de preguntas (ejecutado en local)

```text
$ python3 repaso.py --comprobar
Escenario 1 · 4 preguntas · vídeos 01 04 07 08 09 21 22 26
Escenario 2 · 4 preguntas · vídeos 10 11 12 13 14 24 27
Escenario 3 · 4 preguntas · vídeos 02 03 05 06 09 23 25 29
Escenario 4 · 4 preguntas · vídeos 03 05 10 13 24
Escenario 5 · 4 preguntas · vídeos 11 15 16 18 20
Escenario 6 · 4 preguntas · vídeos 16 17 18 19 21 25 28
6 escenarios · 24 preguntas · 3 de cierre · 26 vídeos citados
El banco cuadra.
```

Comprueba que cada escenario tiene sus cuatro preguntas y que cada vídeo citado existe en la serie.

## Fuentes

- Agent SDK, [Subagents](https://code.claude.com/docs/en/agent-sdk/subagents): la herramienta `Agent` (antes `Task`) y lo que recibe un subagente.
- Claude Code, [Skills](https://code.claude.com/docs/en/skills): `allowed-tools` preaprueba y no restringe; `disallowed-tools`; quién puede lanzar una skill.
- Claude Code, [MCP](https://code.claude.com/docs/en/mcp): los tres alcances, `.mcp.json` y variables.
- Claude Code, [Memory](https://code.claude.com/docs/en/memory): `CLAUDE.md` de usuario y de proyecto, reglas con `paths`, `/memory` y `/context`.
- Claude Code, [Headless](https://code.claude.com/docs/en/headless): `-p`, `--bare` y `--append-system-prompt-file`.
- Claude Code, [Permission modes](https://code.claude.com/docs/en/permission-modes): el modo plan lee y explora, pero no edita.
- Agent SDK, [Hooks](https://code.claude.com/docs/en/agent-sdk/hooks): `PreToolUse` con `permissionDecision: "deny"` y su motivo.
- API, [Batch processing](https://platform.claude.com/docs/en/build-with-claude/batch-processing): precio y caducidad de un lote.
- Toda la serie: cada respuesta orientativa remite al vídeo donde se explica.

## Transcripción

<details>
<summary>Ver la transcripción de la locución</summary>

Texto de la locución tal como se dice en el vídeo (los nombres de fichero y de campo se leen en voz alta: «punto md» es <code>.md</code>).

**1 · Cómo funciona este repaso**

Llegamos al último vídeo de la serie, y hoy no vamos a ver nada nuevo. Vamos a comprobar si lo que has visto te sirve cuando una situación mezcla varias decisiones a la vez. Es lo que pasa cuando construyes de verdad, y es también como ordena la guía de la certificación sus preguntas.

Según la guía, las preguntas se agrupan en escenarios: una situación de diseño que enmarca un grupo de preguntas. Describe seis, y cada examen saca cuatro al azar, como contamos en el vídeo cero. No sabemos cuáles te tocarán ni si unos salen más que otros, así que repasamos los seis.

Cada escenario te lo cuento con nuestras palabras y con el caso de la tienda que lo prepara. Después, qué decisiones pide y en qué vídeos se explicaron. Y al final, preguntas nuestras, abiertas, sin opciones para elegir. No sabemos cómo pregunta el examen, porque no lo hemos visto: estas preguntas son para comprobar que sabes razonar cada decisión.

La mecánica es sencilla. Lanzo la pregunta, y en pantalla aparece una cuenta atrás. Para el vídeo y contesta, mejor en voz alta o por escrito, porque la diferencia entre creer que lo sabes y saberlo se nota al decirlo. Después te doy una respuesta corta, orientativa, y el vídeo al que volver si la tuya no se parecía.

Todas las preguntas están en la demo de este vídeo, en un fichero con su respuesta y sus vídeos. Según el programa de repaso que lo lee, son seis escenarios con cuatro preguntas cada uno, veinticuatro en total, y tres más para cerrar. Aquí haremos dos o tres de cada escenario. Las demás te quedan para casa.

Una advertencia antes de empezar. La guía y la documentación de hoy no van a la par, y en las respuestas vas a oír a menudo «a noviembre de dos mil veintiséis». Hay cambios que pesan mucho en los escenarios. La herramienta que lanza subagentes, que la guía llama Task, hoy se llama Agent. Y en varios de los modelos más recientes, obligar al modelo a usar una herramienta da un error.

Más cambios. En una skill, allowed tools da permiso a las herramientas que lista, pero no quita las demás. Los servidores eme ce pe se configuran en tres alcances, no en dos. Y el modo que la documentación recomienda para scripts arranca sin cargar claude punto eme de. Los vimos en los vídeos tres, nueve, diez, doce y quince, y van a volver a salir.

**2 · Un agente que atiende a clientes**

El primer escenario es un agente de soporte, hecho con el Agent SDK. Atiende a clientes que no siempre explican bien lo que quieren, consulta y actúa sobre los sistemas de la empresa con herramientas propias servidas por eme ce pe, y tiene que cerrar él mismo todo lo que pueda, sin dejar de pasar a una persona lo que toca.

Es el agente de soporte de la tienda, el de Lucía y sus dos pedidos. Las decisiones que pide son muchas. El bucle y cuándo parar, del vídeo uno. Qué regla garantizas con código y cuál basta con pedir, del cuatro. Descripciones que separan herramientas parecidas, del siete. Y errores que el agente pueda usar, del ocho.

Además, qué herramientas tiene y en qué orden las llama, del nueve. No perder los datos del caso en una conversación larga, del veintiuno. Y cuándo escalar a una persona, y qué hacer cuando no está claro quién te escribe, del veintidós. La práctica del veintiséis lo junta todo en un solo agente.

Primera pregunta. La tienda decide que ningún reembolso por encima de cierto importe sale sin que lo mire una persona. ¿Dónde pones esa regla, por qué ahí y no en el prompt, y qué tiene que recibir la persona que lo revisa?

La regla va en un hook antes de la herramienta de reembolso. Lee el importe y, si pasa del límite, deniega la llamada con un motivo que redirige: no lo hagas tú, pásaselo a una persona. En el prompt se cumpliría casi siempre, pero si incumplirla una vez cuesta dinero, va en código. Y la persona no ha visto la conversación, así que recibe una ficha: cliente, pedido, problema, importe, lo comprobado y la acción recomendada. Es el vídeo cuatro.

Segunda. El servicio de envíos no responde. Y esa misma tarde, otro cliente quiere devolver unas zapatillas fuera de plazo. ¿Qué tiene que devolver la herramienta en cada caso para que el agente haga cosas distintas?

Las dos devuelven un resultado marcado como error, pero distinto por dentro. Envíos caído es un fallo pasajero: la herramienta ya lo reintentó, y su detalle dice que no se sabe el estado, para que el agente no afirme nada. Fuera de plazo es un error de negocio: no se reintenta, y trae el motivo para explicárselo al cliente. Esa convención de tipo, reintentable y frase para el cliente es nuestra, y va dentro del texto. Vídeo ocho.

Tercera. Un cliente muy enfadado pide algo que la política cubre sin ningún problema. ¿Escalas el caso a una persona? ¿Y qué cambia si lo que pide, sin más, es hablar con una persona?

El enfado no es motivo para escalar. Se reconoce en una frase y se resuelve lo que la política cubre: a alguien enfadado por algo sencillo, lo que más le ayuda es que se lo arreglen ya. Pero si pide una persona, se le traspasa en el acto, sin intentar resolverlo antes. Los motivos para traspasar son tres: lo pide el cliente, la política no cubre el caso o haría falta una excepción, o no se avanza. Vídeo veintidós.

**3 · Un equipo que trabaja con Claude Code**

El segundo escenario es un equipo de desarrollo que mete Claude Code en su trabajo de cada día, y tiene que dejarlo configurado para todos: las instrucciones del proyecto, atajos propios para lo que se repite y el criterio de cuándo pensar un plan antes de tocar nada. Es el repositorio de la tienda, con Ana y Luis.

Las decisiones: dónde va cada instrucción y qué ve cada persona, y las reglas que solo cargan con ciertas rutas, del vídeo once. Las herramientas integradas y los servidores eme ce pe, del diez. Comandos y skills, del doce. Plan o ejecución directa, del trece. Refinar con ejemplos, tests y entrevista, del catorce. Y el contexto en sesiones largas, del veinticuatro. La práctica del veintisiete lo monta entero.

Primera pregunta. Luis dice que Claude no respeta la norma de que los importes van en céntimos. A Ana sí se la respeta, en el mismo repositorio. ¿Dónde miras primero, y qué puede estar pasando?

Miras en qué fichero está la norma. Si Ana la escribió en su claude punto eme de de usuario, el de su carpeta personal, solo le llega a ella: no viaja con git. Lo compruebas en la sesión de Luis con el comando memory, o con el comando context, en la lista de ficheros cargados. Una norma de equipo va en el del proyecto. Y si es una regla por ruta, quizá Luis aún no ha abierto un fichero que la active. Vídeo once.

Segunda. Hay una convención que solo vale para los tests, y los tests están repartidos por todas las carpetas del repositorio. ¿Dónde la escribes, y en qué momento la ve Claude?

En la carpeta rules, dentro de punto claude, con una cabecera paths que cubra los tests. No se carga al arrancar: entra cuando Claude lee, escribe o edita un fichero que coincide con el patrón. Si la sesión se compacta, sale, y vuelve a entrar con el siguiente test que abra. Un claude punto eme de en cada carpeta te obligaría a repetirla en todas. Vídeo once.

Tercera. Cada vez que la tienda abre una zona de envío nueva, alguien repite a mano los mismos tres pasos. ¿Qué construyes para eso, y qué decides en su configuración?

Una skill de proyecto, que viaja con el repositorio. Con su descripción, una pista para el argumento de la zona, y que solo la puedas lanzar tú, porque cambia código y el momento lo decides tú. Y cuidado con allowed tools: a noviembre de dos mil veintiséis, da permiso a las herramientas que lista, pero no quita las demás. Para quitarlas está disallowed tools, o una regla deny en los ajustes. Vídeo doce.

**4 · Una investigación con varios agentes**

El tercer escenario es una investigación repartida. Un agente principal, hecho con el Agent SDK, reparte el trabajo entre otros agentes, cada uno con su especialidad, junta lo que traen y entrega un informe en el que cada afirmación dice de dónde sale. Nuestro caso: por qué subieron las devoluciones de la tienda en octubre.

Pide decidir el reparto y buscar sus huecos, del vídeo dos. Qué contexto va en cada encargo y cómo se lanza en paralelo, del tres y del cinco. Sesiones que se reanudan o se bifurcan, del seis. Qué herramientas tiene cada papel, del nueve. Errores que suben junto con lo que sí se leyó, del veintitrés. Y la procedencia y los conflictos, del veinticinco. La práctica es la del veintinueve.

Primera pregunta. El informe final no dice nada de las tallas, y luego resulta que eran la causa. ¿Dónde buscas el fallo: en los subagentes, en el reparto o en la síntesis? ¿Y qué cambias?

Empiezas por el reparto, comparándolo con los criterios escritos. Si nadie respondía de producto y talla, es un hueco del reparto, y se cubre delegando solo eso: vídeo dos. Si alguien respondía, miras su informe. Y si el informe traía las tallas y la síntesis no, el fallo está en lo que recibió el sintetizador: un resumen, en vez de los hallazgos completos con su procedencia. Vídeo tres.

Segunda. La fuente de reseñas no responde. ¿Qué tiene que recibir el coordinador del subagente que la consultaba? ¿Y cómo se tiene que notar eso en el informe final?

Un error con forma, no una lista vacía: qué tipo de fallo, qué se intentó y cuántas veces, lo que se llegó a leer antes de caer y qué alternativas hay. El coordinador sigue sin esa fuente, no cancela la investigación, y decide si busca en otra o reintenta más tarde. Y en el informe, las reseñas salen como un hueco, no como que nadie se queja. Vídeo veintitrés.

Tercera. Dos fuentes dan cifras distintas de devoluciones en octubre. ¿Qué necesitas saber de cada cifra antes de decir que se contradicen? ¿Y qué hace el informe si de verdad se contradicen?

Necesitas saber cómo y cuándo se contó cada una. En la tienda, una contaba por la fecha en que se pidió la devolución, y la otra por la fecha en que entró en el almacén. Las dos eran correctas. Por eso cada hallazgo viaja con su fuente, su fecha y su método. Y si de verdad se contradicen, el informe enseña las dos y anota el conflicto: no elige una ni hace la media. Vídeo veinticinco.

**5 · Código ajeno e integración continua**

Los dos escenarios siguientes pasan en el mismo repositorio, así que van juntos. El cuarto es un asistente, hecho con el Agent SDK, que acompaña a quien programa en un código que no escribió. Lo recorre, explica cómo está montado y hace el trabajo mecánico, con las herramientas integradas de ficheros, búsqueda y terminal, y con servidores eme ce pe.

Nuestro caso es la tienda grande del vídeo veinticuatro, con un total del ticket que no cuadra. Pide elegir la herramienta integrada para cada búsqueda o cambio, y saber cuándo hace falta un servidor eme ce pe, del diez. Explorar poco a poco y delegar la exploración, del trece y del veinticuatro. Notas y estado para no perder el hilo, del veinticuatro. Y descomponer el trabajo, del tres y del cinco.

Pregunta. Tienes que averiguar quién llama al cálculo del envío, en un código que no conoces de nada. ¿Por dónde empiezas? ¿Y qué es lo que no haces de entrada?

Empiezas buscando el nombre de la función dentro de los ficheros, sin leerlos enteros. Si alguno la reexporta con otro nombre, buscas también ese nombre, o la lista se queda corta. En un código grande, pides primero un mapa, o mandas la exploración a un subagente con una pregunta concreta, que te devuelve un resumen. Lo que no haces es leerlo todo ni tocar nada. Vídeos diez, trece y veinticuatro.

Otra del mismo escenario. La exploración se corta después del segundo explorador. ¿Qué tiene que haber dejado escrito cada uno para no empezar de cero? ¿Y qué hace el coordinador al volver?

Cada explorador deja su informe en disco, y un manifiesto dice cuál es la pregunta, qué fases hay y qué está hecho o pendiente. Al volver, el coordinador lo lee primero, relanza solo lo pendiente y mete en cada encargo lo que ya se encontró. El manifiesto es un patrón nuestro, no una función de Claude Code ni del Agent SDK. Vídeo veinticuatro.

El quinto escenario es Claude Code ejecutándose solo, sin nadie delante, cada vez que llega un cambio al repositorio. Revisa, sugiere pruebas y deja comentarios que el equipo pueda aplicar, sin tantas falsas alarmas que acaben ignorándolo. Nuestro caso es el cambio de las devoluciones parciales, revisado en la integración continua.

Pide ejecutar sin interfaz, con una salida que cumpla un esquema, y llevar hasta allí el contexto del proyecto, de los vídeos once y quince. Criterios explícitos y ejemplos, del dieciséis. Un revisor que no escribió el código, y varias pasadas, del veinte. No repetir lo que ya dijo, del quince. Y aprender de los hallazgos que el equipo descarta, del dieciocho.

Pregunta. El revisor comenta cada bucle como un posible problema de rendimiento, y el equipo ha dejado de leerlo. ¿Qué cambias en el prompt? ¿Y qué haces con esa categoría mientras lo arreglas?

Cambias el «sé conservador» por criterios explícitos: qué se informa y qué no, con su porqué, y cada severidad con un ejemplo de código. Mientras reescribes ese criterio, apagas la categoría, porque una que mete ruido hace que el equipo deje de fiarse del revisor entero. Y apuntas los descartes con su patrón, para saber qué falla y comprobar el arreglo. Vídeos dieciséis y dieciocho.

Y otra. El trabajo de la integración continua no aplica las normas del claude punto eme de de la tienda, las mismas que Claude respeta en el portátil de Ana. ¿Qué puede estar pasando?

Lo primero que miras es si el paso usa la opción bare. A noviembre de dos mil veintiséis, la documentación la recomienda para scripts, y con ella Claude Code arranca sin cargar claude punto eme de, ni hooks, ni skills, ni servidores eme ce pe. Se lo pasas a mano, con append system prompt file. Si no es eso, la norma puede estar en el fichero de usuario de alguien. Vídeos quince y once.

**6 · Documentos que se convierten en datos**

El sexto escenario es un sistema que convierte documentos escritos de cualquier manera en datos con una forma fija, comprobados contra un esquema, que otros programas van a usar sin mirarlos. Los documentos raros no pueden romperlo, ni colarse con datos inventados. Nuestro caso son los tickets de compra de la tienda.

Pide un esquema que no obligue a inventar, del diecisiete. Validar y reintentar solo cuando sirve, del dieciocho. Ejemplos para formatos distintos, del dieciséis. Lotes para lo que puede esperar, del diecinueve. Recortar lo que entra, del veintiuno. Y una confianza calibrada, con revisión humana donde hace falta, del veinticinco. La práctica es la del veintiocho.

Primera pregunta. La extracción de un ticket cumple el esquema, pero las líneas no suman el total. ¿La reintentas? ¿Y si, donde va el envío, el ticket dice «portes según albarán»?

Si el dato está en el ticket, sí: un reintento con el documento, la extracción fallida y los errores concretos, y con un tope. Pero con portes según albarán, el dato no está en el papel, y no se reintenta. El envío va a null, y se pide el albarán o pasa a una persona. Reintentar ahí puede acabar en un envío de cero que cuadra por casualidad. Vídeos diecisiete y dieciocho.

Segunda. ¿Qué tickets mandas por lotes y cuáles no? Y si te comprometes a registrar cada ticket en un día, ¿cada cuánto tienes que enviar el lote?

Por lotes, lo que no espera nadie, como el registro de los tickets; lo que bloquea a alguien, como la respuesta a un cliente, en síncrono. A noviembre de dos mil veintiséis, un lote cuesta la mitad, pero puede tardar hasta veinticuatro horas, y entonces caduca. Así que con un día de compromiso no hay intervalo que lo garantice: el lote solo ya puede gastar el día entero. O alargas el compromiso, o esos tickets van en síncrono. Vídeo diecinueve.

Tercera. La precisión global de la extracción es alta, pero el envío de los tickets escaneados falla mucho. ¿Cómo lo habrías visto antes de automatizar, y qué haces con esos tickets?

Midiendo por tipo de documento y por campo, y cruzando las dos cosas, porque la media tapa un segmento pequeño que va mal. Ese segmento no se automatiza: el envío de los escaneados va a revisión aunque el modelo diga estar seguro, porque esa seguridad solo vale cuando la has calibrado con datos etiquetados. Y lo que pasa sin revisar se sigue midiendo con una muestra por tipo. Vídeo veinticinco.

**7 · Repaso y práctica**

Cuatro ideas para llevarte de toda la serie. Lo que tiene que cumplirse siempre lo garantiza tu código, y el prompt guía. Cada agente solo sabe lo que tú le pasas. Que falte un dato tiene que verse: un error con forma, un null, un hueco en el informe. Y donde la guía y la documentación no coinciden, aprende las dos cosas, cada una con su fecha.

Tres preguntas que cruzan escenarios, con el mismo juego de antes. Una: el límite del reembolso, que el agente de soporte lea primero el formulario del ticket, y las cuentas de un ticket de compra. ¿Qué tienen en común, y dónde vive cada uno?

Los tres tienen que cumplirse siempre, así que ninguno se deja solo en manos del prompt. El límite, en un hook: vídeo cuatro. El primer paso, hecho por tu código antes del bucle o vigilado por un hook: vídeo nueve. Y las cuentas, en una comprobación de tu programa después de extraer: vídeo dieciocho.

Dos: el subagente de tallas, el revisor de la integración continua y el revisor independiente. ¿Qué saben de lo que pasó antes de que ellos llegaran?

Solo lo que les pasas. El subagente, lo que pone su encargo: vídeo tres. El revisor de la integración continua, lo que le das por opciones si arranca sin cargar nada: vídeo quince. Y el independiente, el diff y los criterios, a propósito: vídeo veinte. El contexto se diseña. Lo que no va en el encargo, para ellos no existe.

Tres: una lista vacía de reseñas, un ticket sin fecha y un envío escaneado con mucha confianza. ¿Qué error de diseño se repite en los tres casos?

Que la falta de un dato no se ve. Un fallo de acceso que parece un vacío: vídeos ocho y veintitrés. Una fecha que se inventa porque el esquema no admite null: vídeo diecisiete. Y una seguridad declarada que nadie ha calibrado: vídeo veinticinco. En los tres, la solución es la misma: que el no lo sé tenga su propia forma.

La práctica. Ejecuta el programa de repaso de la demo: te saca una pregunta al azar de cada escenario y espera tu respuesta antes de enseñarte la orientativa. Contesta por escrito, sin mirar. Las que no te salgan te dicen a qué vídeos volver. Y después, construye las cuatro prácticas, del veintiséis al veintinueve, con datos tuyos en vez de los de la tienda.

Aquí termina la serie. No hay vídeo siguiente. Si te vas a examinar, comprueba antes que la guía sigue siendo la misma versión, la uno punto dos, de diciembre de dos mil veintiséis, porque los escenarios y las tareas pueden cambiar. Y repasa con la documentación de ese día: ya has visto cuánto se mueve.

Una última cosa. Esta serie es independiente: no es de Anthropic, y Anthropic no la respalda. La hemos escrito con la documentación pública y con ejemplos y preguntas nuestros, sin haber visto el examen. Verla no basta para aprobar. Lo que sí te deja es una costumbre: preguntarte, en cada sistema que construyas, quién decide cada cosa y qué pasa cuando algo falla.

</details>

