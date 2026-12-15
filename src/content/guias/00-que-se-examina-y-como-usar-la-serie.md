---
title: "Vídeo 00 · Qué se examina y cómo usar la serie"
description: "Qué examen es Claude Certified Architect – Foundations, qué cubre y qué deja fuera, y cómo sacarle partido a la serie: en qué orden verla, la tienda que sirve de caso común, las demos y las prácticas."
ruta: "claude-certified-architect"
orden: 0
duracion: "14 min"
video: "00-que-se-examina-y-como-usar-la-serie.mp4"
subtitulos: "/subtitulos/claude-certified-architect/00-que-se-examina-y-como-usar-la-serie.es.vtt"
---

Qué examen es Claude Certified Architect – Foundations, qué cubre y qué deja fuera, y cómo sacarle partido a la serie: en qué orden verla, la tienda que sirve de caso común, las demos y las prácticas.

<p class="guia__nota">Dura 14 min. Los títulos de cada capítulo saltan a ese punto del vídeo.</p>

> **Aviso:** esta serie es independiente: no es de Anthropic y Anthropic no la respalda. Los datos del examen son de diciembre de 2026 y cambian; compruébalos en la página de la certificación antes de apuntarte.

## Resumen por capítulos

### 1 · Para quién es esta serie

<p><button type="button" class="ir-a" data-t="19">▶ Ir a 0:19</button></p>

- **Qué prepara:** la certificación Claude Certified Architect – Foundations, de Anthropic, pensada para quien diseña sistemas con Claude. Pero la serie no va solo del examen: va de las decisiones que tomas al construir con la API de Claude, el Agent SDK (la biblioteca que trae hecho el bucle de un agente), Claude Code (el agente que trabaja en tu repositorio) o MCP (Model Context Protocol, el protocolo para conectar herramientas y datos), y de por qué una opción es mejor que otra en cada caso.
- **Independiente.** Está escrita con la documentación pública y con ejemplos y preguntas propios. No hemos visto el examen: quien se presenta acepta un acuerdo de confidencialidad sobre sus preguntas, así que aquí no se cuenta qué cae.
- **Sin promesa de aprobado.** Ver los vídeos no basta: hay que construir lo que enseñan.
- **Hoy, tres cosas:** qué examen es, con sus datos; qué cubre y qué deja fuera; y cómo sacarle partido a la serie (el orden, la tienda, las demos y las prácticas).
- Si no te vas a examinar, quédate igual: casi todo lo que viene te sirve.

### 2 · El examen en datos

<p><button type="button" class="ir-a" data-t="83">▶ Ir a 1:23</button></p>

Leído en la ficha del examen, en la guía de la certificación y en sus preguntas frecuentes, a diciembre de 2026.

| Dato | Valor |
|---|---|
| Nombre y código | Claude Certified Architect – Foundations · CCAR-F |
| Preguntas | 60, de opción múltiple, planteadas sobre un escenario: una situación concreta en la que hay que elegir |
| Tiempo | 120 minutos de examen; cuenta unos 135 de asiento |
| Aprobado | 720, en una escala de 100 a 1.000 |
| Precio | 125 USD, antes de los descuentos de socio |
| Validez | 12 meses. Si renuevas a tiempo, la renovación es gratis: una evaluación sin vigilancia |
| Idioma y lugar | Inglés o japonés, con Pearson: en línea con vigilancia o en un centro de examen |
| Reglas | A libro cerrado: ni notas, ni documentación, ni traductores, ni asistentes de inteligencia artificial |

- **Experiencia recomendada:** la guía de la certificación pide llegar con más de seis meses construyendo con la API, el Agent SDK, Claude Code y MCP.
- **Quién puede presentarse** (lo que mucha gente descubre tarde). Según la ficha y las preguntas frecuentes, el examen es para personas de organizaciones de la Claude Partner Network, la red de socios de Anthropic, con su correo de empresa. Las condiciones en detalle están en otra página que no hemos podido leer: compruébalo antes de hacer planes.
- **Si no trabajas en una organización socia**, la serie te sirve igual. La guía pide decisiones de diseño que tomas cada vez que construyes con Claude, te examines o no. Los vídeos buscan que salgas sabiendo hacerlo, no solo contestarlo.
- **Qué versión de la guía:** la serie sigue la guía de la certificación 1.2, de diciembre de 2026 (comprobado el 15 de diciembre). Frente a la 1.1 no cambian los dominios, los pesos ni los escenarios. Se añaden unos pocos puntos: permisos (vídeo 11), límites de ejecución (vídeo 15) y contexto (vídeo 21). Antes de examinarte, mira qué versión está vigente.

### 3 · Qué mide y qué cubre

<p><button type="button" class="ir-a" data-t="222">▶ Ir a 3:42</button></p>

- **Qué mide:** criterio. Según su guía, saber elegir entre compromisos de diseño cuando llevas a producción una solución con Claude: dónde pones una regla, cuántas herramientas le das a un agente, cuándo le pasa el caso a una persona. No es un examen de memorizar parámetros.
- **Sobre cuatro tecnologías**, que en la serie aparecen muchas veces juntas:
  - **API de Claude:** para llamar al modelo desde tu código.
  - **Agent SDK:** la biblioteca que trae hecho el bucle de un agente.
  - **Claude Code:** el agente que trabaja en tu repositorio.
  - **MCP** (Model Context Protocol): el protocolo para conectar herramientas y datos a un agente.
- **Cinco dominios, cada uno con su peso en el examen:**

| Dominio | Qué entra | Peso | Tareas | En la serie |
|---|---|---|---|---|
| 1 · Agentes y orquestación | Cómo se monta un agente y cómo se reparten el trabajo varios: el bucle, el coordinador y sus subagentes, los hooks (código tuyo que se ejecuta en momentos fijos del bucle), las sesiones | 27 % | 7 | Bloque A (01–06) |
| 2 · Herramientas y MCP | Diseño de herramientas e integración con MCP | 18 % | 5 | Bloque B (07–10) |
| 3 · Claude Code | Cómo se configura y cómo se trabaja con él | 20 % | 6 | Bloque C (11–15) |
| 4 · Prompts y salida estructurada | Prompts y respuestas con una forma fija | 20 % | 6 | Bloque D (16–20) |
| 5 · Contexto y fiabilidad | No perder lo importante en una conversación larga, saber cuándo escalar a una persona y revisar lo que hacen los agentes | 15 % | 6 | Bloque E (21–25) |
| **Total** | | **100 %** | **30** | |

- **Cada tarea de la guía** se parte en dos listas: lo que tienes que saber y lo que tienes que saber hacer. Cada vídeo cubre una tarea (a veces dos) y todos los puntos de las dos listas; antes de darlo por terminado se comprueba con una tabla, punto a punto.
- **Lo que la guía deja fuera expresamente**, para no perder tiempo:
  - Entrenar o ajustar modelos, y cómo funcionan por dentro.
  - Embeddings y bases de datos vectoriales.
  - Visión, uso de ordenador y streaming.
  - Autenticación, facturación, límites de uso y precios.
  - Desplegar un servidor MCP, la configuración de una nube concreta, comparar modelos y la tokenización.
  - De la caché de prompts basta con saber que existe.

### 4 · Seis escenarios, cuatro al azar

<p><button type="button" class="ir-a" data-t="369">▶ Ir a 6:09</button></p>

- **Escenario:** una situación de diseño que enmarca un grupo de preguntas. Según la guía, las preguntas no van sueltas: hay un banco de seis escenarios y cada examen saca cuatro al azar. Como no sabes cuáles te tocarán, hay que llevar preparados los seis.
- Los seis, contados con nuestras palabras, y el hilo de la tienda que prepara cada uno:

| | Escenario | Lo prepara |
|---|---|---|
| 1 | Un agente que atiende a clientes con peticiones poco claras, cierra él solo lo que puede y pasa a una persona lo que toca | El agente de soporte |
| 2 | Un equipo que mete Claude Code en su trabajo diario y lo deja configurado para todos | El repositorio |
| 3 | Una investigación que un agente reparte entre otros, con un informe en el que cada afirmación dice de dónde sale | La investigación de las devoluciones |
| 4 | Un agente que te acompaña en un código que no escribiste: lo recorre, te lo explica y hace el trabajo mecánico | El repositorio |
| 5 | Claude Code revisando cada cambio en la integración continua, sin nadie delante y sin ahogar al equipo en falsas alarmas | El repositorio |
| 6 | Un sistema que convierte documentos escritos de cualquier manera en datos con una forma fija, comprobados contra un esquema | Los tickets de compra |

- Cada escenario mezcla varios dominios. El detalle, con preguntas de repaso propias, está en el vídeo 30.

### 5 · La tienda que atraviesa la serie

<p><button type="button" class="ir-a" data-t="459">▶ Ir a 7:39</button></p>

- **Un solo caso para toda la serie:** una tienda en línea, con pedidos, envíos, devoluciones y tickets. Así no aprendes un caso nuevo en cada vídeo, y una decisión que se toma en uno se nota en el siguiente.
- La tienda recorre la serie en cuatro hilos:

| Hilo | Qué es | Qué se ve con él | Vídeos |
|---|---|---|---|
| Soporte | Un agente que atiende a clientes que preguntan por sus pedidos, envíos y devoluciones. Ahí aparece Lucía, una clienta con dos pedidos y alguna queja | El bucle, las reglas que se cumplen siempre, las herramientas y sus errores, lo que no se puede perder en una conversación larga y cuándo pasar el caso a una persona | 01, 04, 07, 08, 21, 22 y 26 |
| Investigación | Por qué subieron las devoluciones en octubre. Un coordinador reparte el trabajo entre subagentes, cada uno con su fuente: tickets de soporte, pedidos y envíos, reseñas | Cómo se reparte, qué contexto se pasa, qué hacer cuando una fuente falla y cómo no perder de dónde sale cada dato | 02, 03, 06, 09, 23, 25 y 29 |
| Repositorio | El código de la tienda (carrito, envío, devoluciones y tickets), donde Ana y Luis trabajan con Claude Code | Dónde va cada instrucción, comandos y skills, cuándo planificar, cómo refinar y qué pasa cuando un cambio llega a la integración continua y lo revisa otra instancia | 05, 10 a 16, 20, 24 y 27 |
| Tickets | Tickets de compra escritos de cualquier manera, de los que hay que sacar los artículos, el envío y el total | Salida estructurada con un esquema, validar y reintentar, cuándo mandar el trabajo por lotes y qué revisa una persona | 16 a 19, 25 y 28 |

- Cada vídeo de los bloques A a E sigue uno de esos hilos, a veces dos, y las cuatro prácticas los juntan, una por hilo. No hace falta aprenderlo ahora: cuando vuelvas a ver a Lucía, a Ana o el ticket de compra, sabrás de dónde vienen.

### 6 · Cómo usar la serie

<p><button type="button" class="ir-a" data-t="579">▶ Ir a 9:39</button></p>

- **El recorrido:** 31 vídeos. Este, de presentación; cinco bloques, uno por dominio, de la A a la E; y un bloque final con cuatro prácticas y un repaso por escenarios. Las cifras salen del mapa que genera la demo de este vídeo (más abajo, en «Código y comandos»).
- **El reparto de vídeos sigue al de tareas:** el bloque A tiene seis vídeos para siete tareas; el B, cuatro para cinco; el C, el D y el E, cinco para seis. En cada bloque, un vídeo junta dos tareas porque comparten la misma decisión.
- **En orden o por dominio.** Puedes ir directo al dominio que te interese, pero estos vídeos continúan el caso del anterior y conviene verlos seguidos:
  - 02 y 03: diseñan y después programan la investigación.
  - 11 a 15: el repositorio de Ana y Luis, hasta el cambio de las devoluciones parciales revisado en la integración continua.
  - 17 a 19: el mismo ticket, de la extracción al lote.
  - 23 y 25: la investigación cuando fallan las fuentes y cuando llega la síntesis.
- **Todos los vídeos de A a E tienen la misma forma:** la idea y la decisión que hay que tomar; el caso de la tienda donde esa decisión importa; la demo, con el código o los ficheros que lo hacen; y unas preguntas de repaso propias con una práctica para casa.
- **Las demos.** Cada vídeo tiene su carpeta `demo/` con un `LEEME.md` que dice qué es cada cosa, qué se ejecuta en local sin clave y qué necesita tu clave de la API. Suelen ser Python con dos paquetes: `anthropic` (el SDK de la API) y `claude-agent-sdk` (el Agent SDK). Lo de Claude Code suele ser un árbol de ficheros de configuración.
- **De dónde sale cada salida.** Cuando un vídeo enseña lo que devuelve un agente, dice de dónde sale. Algunas demos se han ejecutado contra otro modelo compatible con la API, para comprobar que el código funciona: eso comprueba el código, no cómo se comporta Claude, y nunca se presenta como una respuesta de Claude. Lo que no se ha ejecutado se cuenta como lo que se espera.
- **La guía y la documentación no van a la par**, porque el producto sigue cambiando. Cada vídeo enseña lo que examina la guía y, cuando la documentación ha cambiado, lo dice con su fecha: así sabes qué te piden y qué te vas a encontrar al construir.
- **Un ejemplo.** Cada respuesta de la API trae un `stop_reason`, el motivo por el que el modelo dejó de escribir. La guía trabaja el bucle de un agente con dos (el modelo pide una herramienta, o ha terminado); a noviembre de 2026, la documentación lista siete. Y la herramienta con la que un agente lanza subagentes (otros agentes a los que encarga una parte del trabajo), que la guía llama `Task`, hoy se llama `Agent`. Lo ves en los vídeos 01 y 03.
- **Las prácticas.** La guía recomienda prepararse construyendo lo que examina y propone cuatro ejercicios. La serie los hace de punta a punta con la tienda: 26, el agente de soporte con su escalado; 27, Claude Code para un equipo; 28, la extracción de datos; 29, la investigación con varios agentes. El 30 repasa los seis escenarios con preguntas abiertas, propias.

### 7 · Por dónde seguir

<p><button type="button" class="ir-a" data-t="764">▶ Ir a 12:44</button></p>

- **Resumiendo:** un examen de criterio, no de memoria, sobre cuatro tecnologías y cinco dominios. La serie los recorre en orden, con la misma tienda de principio a fin.
- **Si te vas a examinar,** comprueba antes quién puede presentarse y qué versión de la guía está vigente. Si no, quédate con las decisiones: son las mismas.
- **Para empezar:** prepara el entorno de las demos y, si las tienes, ejecuta el mapa de la serie: dice qué vídeos cubren cada dominio y qué hilo de la tienda sigue cada uno. Tenlo a mano para saltar de un vídeo a otro.
- **Próximo vídeo:** la pieza más pequeña de todas, el bucle agéntico. Cómo una llamada a la API se convierte en un agente, y cuándo tiene que parar.

## Código y comandos

La preparación del entorno que piden las demos y la salida del mapa de la serie, para copiarlas.

### Preparar el entorno para las demos

```bash
python3 -m venv .venv
.venv/bin/pip install anthropic claude-agent-sdk
```

Un entorno de Python con los dos paquetes de la serie: `anthropic` (el SDK de la API) y `claude-agent-sdk` (el Agent SDK). La clave de la API va en la variable de entorno `ANTHROPIC_API_KEY`: ningún script la lleva escrita, la lee el SDK. Para los vídeos del bloque C y los que configuran un repositorio (10 a 15 y 24) hace falta además Claude Code instalado. Las demos que no llaman a ningún modelo se ejecutan sin clave.

### mapa.py · el mapa de la serie (en local, sin API)

```text
python3 mapa.py

Bloque A · dominio 1 · Agentes y orquestación · 27 % · 7 tareas · 6 vídeos (1 con dos tareas)
  01  El bucle agéntico                                1.1        soporte
  02  Coordinador y subagentes                         1.2        investigación
  03  Lanzar subagentes y pasarles contexto            1.3        investigación
  04  Que se cumpla: hooks y puertas                   1.4 y 1.5  soporte
  05  Descomponer el trabajo                           1.6        repositorio
  06  Sesiones: reanudar, bifurcar o empezar de nuevo  1.7        investigación

Bloque B · dominio 2 · Herramientas y MCP · 18 % · 5 tareas · 4 vídeos (1 con dos tareas)
  07  Una herramienta que el modelo elija bien         2.1        soporte
  08  Errores que el agente puede usar                 2.2        soporte
  09  Qué herramientas a cada agente                   2.3        investigación
  10  MCP en Claude Code y las herramientas integradas 2.4 y 2.5  repositorio

Bloque C · dominio 3 · Claude Code · 20 % · 6 tareas · 5 vídeos (1 con dos tareas)
  11  CLAUDE.md: jerarquía y reglas por ruta           3.1 y 3.3  repositorio
  12  Comandos y skills                                3.2        repositorio
  13  Modo plan o ejecución directa                    3.4        repositorio
  14  Refinar: ejemplos, tests y entrevista            3.5        repositorio
  15  Claude Code en CI/CD                             3.6        repositorio

Bloque D · dominio 4 · Prompts y salida estructurada · 20 % · 6 tareas · 5 vídeos (1 con dos tareas)
  16  Criterios explícitos y few-shot                  4.1 y 4.2  repositorio, tickets
  17  Salida estructurada con tool_use                 4.3        tickets
  18  Validar y reintentar                             4.4        tickets
  19  Lotes                                            4.5        tickets
  20  Revisión con varias instancias                   4.6        repositorio

Bloque E · dominio 5 · Contexto y fiabilidad · 15 % · 6 tareas · 5 vídeos (1 con dos tareas)
  21  Conservar lo importante                          5.1        soporte
  22  Escalar o resolver                               5.2        soporte
  23  Errores entre agentes                            5.3        investigación
  24  Contexto al explorar código grande               5.4        repositorio
  25  Revisión humana y procedencia                    5.5 y 5.6  investigación, tickets

Bloque F · prácticas y repaso · 5 vídeos
  26  Práctica 1: agente con herramientas y escalado
  27  Práctica 2: Claude Code para un equipo
  28  Práctica 3: extracción de datos
  29  Práctica 4: investigación multiagente
  30  Repaso por escenarios
…
31 vídeos · 5 dominios · 30 tareas · 4 hilos · 6 escenarios
El mapa cuadra.
```

- Cada línea de vídeo: número, título, tareas de la guía que cubre y hilo de la tienda que sigue.
- `(1 con dos tareas)`: en cada bloque, un vídeo junta dos tareas porque comparten la misma decisión.
- `El mapa cuadra.`: el script comprueba que los pesos suman cien y que cada una de las treinta tareas sale en exactamente un vídeo.

## Fuentes

Datos del examen, leídos el 15 de diciembre de 2026:

- [Ficha de Claude Certified Architect – Foundations](https://anthropic-partners.skilljar.com/claude-certified-architect-foundations-certification): formato, tiempo, aprobado, precio, validez, idiomas y quién puede presentarse. Desde ahí se enlaza la guía de la certificación.
- [Preguntas frecuentes de las certificaciones](https://anthropic-partners.skilljar.com/page/faq-certifications).
- [Tabla de guías de las certificaciones de socios](https://anthropic-partners.skilljar.com/page/partner-certifications#sj-cert-table-section): qué versión de la guía está vigente. Para esta certificación, la 1.2.

El ejemplo de guía frente a documentación:

- [Motivos de parada](https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons): los siete valores de `stop_reason` (vídeo 01).
- [Subagentes en el Agent SDK](https://code.claude.com/docs/en/agent-sdk/subagents): la herramienta `Agent`, antes `Task` (vídeo 03).

## Transcripción

<details>
<summary>Ver la transcripción de la locución</summary>

Texto de la locución tal como se dice en el vídeo (los nombres de fichero y de campo se leen en voz alta: «punto md» es <code>.md</code>).

**1 · Para quién es esta serie**

Esta serie prepara una certificación de Anthropic para quien diseña sistemas con Claude: Claude Certified Architect, Foundations. Pero no va solo de un examen. Va de las decisiones que tomas cuando construyes con la API de Claude, con el Agent SDK, con Claude Code o con eme ce pe, y de por qué una opción es mejor que otra en cada caso.

Antes de nada, una aclaración. Esta serie es independiente: no es de Anthropic, y Anthropic no la respalda. La escribimos con la documentación pública y con ejemplos y preguntas nuestros. No hemos visto el examen. Quien se presenta acepta un acuerdo de confidencialidad sobre sus preguntas, así que aquí no vas a oír qué cae. Y no te prometemos el aprobado: verla no basta, hay que construir.

Hoy vamos a ver tres cosas. Qué examen es, con sus datos. Qué cubre y qué deja fuera. Y cómo sacarle partido a la serie: en qué orden verla, qué es la tienda que aparece en todos los vídeos y qué hacer con las demos y con las prácticas. Si no te vas a examinar, quédate igual, porque casi todo lo que viene te sirve.

**2 · El examen en datos**

Empezamos por la ficha. Todo lo que viene ahora está leído en la ficha del examen, en su guía y en sus preguntas frecuentes, a diciembre de dos mil veintiséis. Son datos que cambian, así que antes de apuntarte, vuelve a mirarlos en la página de la certificación.

El nombre completo es Claude Certified Architect, Foundations, y su código, ce ce a erre efe. Son sesenta preguntas de opción múltiple, planteadas sobre un escenario: te cuentan una situación concreta y tienes que elegir la mejor decisión.

Tienes ciento veinte minutos de examen, y hay que contar unos ciento treinta y cinco minutos de asiento. El resultado va en una escala de cien a mil, y se aprueba con setecientos veinte.

El precio es de ciento veinticinco dólares, antes de los descuentos de socio. La certificación vale doce meses, y si la renuevas a tiempo, la renovación es gratis: una evaluación sin vigilancia. Se hace en inglés o en japonés, con Pearson, en línea con vigilancia o en un centro de examen.

Y es a libro cerrado. Ni notas, ni documentación, ni traductores, ni asistentes de inteligencia artificial. Lo que no tengas en la cabeza no lo tienes. La guía recomienda llegar con más de seis meses de experiencia construyendo con la API, el Agent SDK, Claude Code y eme ce pe.

Ahora, lo que mucha gente descubre tarde: quién puede presentarse. Según la ficha y las preguntas frecuentes, a noviembre de dos mil veintiséis el examen es para personas de organizaciones de la Claude Partner Network, la red de socios de Anthropic, con su correo de empresa. Las condiciones en detalle están en otra página que no hemos podido leer, así que compruébalo tú antes de hacer planes.

Si no trabajas en una organización socia, la serie te sirve igual. Lo que pide la guía son decisiones de diseño que tomas cada vez que construyes con Claude, te examines o no. Los vídeos están pensados para que salgas sabiendo hacerlo, no solo sabiendo contestarlo.

Un último dato, que importa porque el material cambia. La serie sigue la guía de la certificación en su versión uno punto dos, de diciembre de dos mil veintiséis. Frente a la anterior no cambian ni los dominios, ni los pesos, ni los escenarios. Se añaden unos pocos puntos, sobre permisos, límites de ejecución y contexto, y los verás en los vídeos once, quince y veintiuno. Antes de examinarte, mira tú también qué versión está vigente.

**3 · Qué mide y qué cubre**

¿Qué mide este examen? Según su guía, criterio: saber elegir entre compromisos de diseño cuando llevas a producción una solución con Claude. Es el tipo de decisión que recorre toda la serie. Dónde pones una regla, cuántas herramientas le das a un agente, cuándo le pasa el caso a una persona. No es un examen de memorizar parámetros.

Y ese criterio se mide sobre cuatro tecnologías. La API de Claude, para llamar al modelo desde tu código. El Agent SDK, que trae hecho el bucle de un agente. Claude Code, el agente que trabaja en tu repositorio. Y eme ce pe, el protocolo para conectar herramientas y datos. Las cuatro aparecen en la serie, y muchas veces juntas.

El contenido se ordena en cinco dominios, cada uno con su peso en el examen. El primero, y el que más pesa, con un veintisiete por ciento, es cómo se monta un agente y cómo se reparten el trabajo varios: el bucle, el coordinador y sus subagentes, los hooks y las sesiones. Tiene siete tareas.

El segundo, con un dieciocho por ciento y cinco tareas, es el diseño de herramientas y su integración con eme ce pe. El tercero, con un veinte por ciento y seis tareas, es cómo se configura Claude Code y cómo se trabaja con él. El cuarto, también con un veinte por ciento y seis tareas, son los prompts y la salida estructurada.

Y el quinto, con un quince por ciento y seis tareas, es la gestión del contexto y la fiabilidad: no perder lo importante en una conversación larga, saber cuándo escalar a una persona y revisar lo que hacen los agentes. En total, treinta tareas, y los cinco pesos suman cien.

Cada tarea de la guía se parte en dos listas: lo que tienes que saber y lo que tienes que saber hacer. Cada vídeo de la serie cubre una tarea, a veces dos, y todos los puntos de las dos listas de las suyas. Antes de dar un vídeo por terminado, lo comprobamos con una tabla, punto a punto.

Hay cosas que la guía deja fuera expresamente, y conviene saberlo para no perder tiempo. Nada de entrenar ni de ajustar modelos, ni de cómo funcionan por dentro. Nada de embeddings ni de bases de datos vectoriales. Ni visión, ni uso de ordenador, ni streaming.

Tampoco entran la autenticación, la facturación, los límites de uso ni los precios. Ni cómo desplegar un servidor eme ce pe, ni la configuración de una nube concreta, ni comparar modelos, ni la tokenización. Y de la caché de prompts, basta con saber que existe.

**4 · Seis escenarios, cuatro al azar**

Según la guía, las preguntas no van sueltas. Se agrupan en escenarios: una situación de diseño que enmarca un grupo de preguntas. La guía describe un banco de seis, y cada examen saca cuatro al azar. No sabes cuáles te van a tocar, así que hay que llevar preparados los seis.

Te los cuento con nuestras palabras, uno por frase, y con el hilo de la tienda que los prepara. El primero es un agente que atiende a clientes con peticiones poco claras y cierra él solo todo lo que puede, sin dejar de pasar a una persona lo que toca. Lo prepara el agente de soporte de la tienda.

El segundo, un equipo que mete Claude Code en su trabajo diario y lo deja configurado para todos. El tercero, una investigación que un agente reparte entre otros, con un informe en el que cada afirmación dice de dónde sale. Al segundo lo prepara el repositorio de la tienda; al tercero, la investigación de las devoluciones.

El cuarto, un agente que te acompaña en un código que no escribiste: lo recorre, te lo explica y hace el trabajo mecánico. El quinto, Claude Code revisando cada cambio en la integración continua, sin nadie delante y sin ahogar al equipo en falsas alarmas. A los dos los prepara el repositorio.

Y el sexto, un sistema que convierte documentos escritos de cualquier manera en datos con una forma fija, comprobados contra un esquema. Lo preparan los tickets de compra de la tienda. Cada escenario mezcla varios dominios. El detalle, con preguntas nuestras para repasar, está en el último vídeo, el treinta.

**5 · La tienda que atraviesa la serie**

Y ahora, la tienda. Todos los ejemplos de la serie salen de la misma tienda en línea, con pedidos, envíos, devoluciones y tickets. Así no tienes que aprender un caso nuevo en cada vídeo, y una decisión que tomamos en un vídeo se nota en el siguiente. La tienda recorre la serie en cuatro hilos.

El primero es el agente de soporte. Atiende a clientes que preguntan por sus pedidos, sus envíos y sus devoluciones. Con él vemos el bucle, las reglas que se cumplen siempre, las herramientas y sus errores, lo que no se puede perder en una conversación larga y cuándo pasar el caso a una persona. Ahí conocerás a Lucía, una clienta con dos pedidos y alguna queja.

El segundo hilo es una investigación: por qué subieron las devoluciones de la tienda en octubre. Un coordinador reparte el trabajo entre subagentes, cada uno con su fuente: los tickets de soporte, los pedidos y envíos, y las reseñas. Con ella vemos cómo se reparte, qué contexto se pasa, qué hacer cuando una fuente falla y cómo no perder de dónde sale cada dato.

El tercero es el código de la tienda, un repositorio con el carrito, el envío, las devoluciones y los tickets. Ahí trabajan Ana y Luis, del equipo, con Claude Code: dónde va cada instrucción, comandos y skills, cuándo planificar, cómo refinar lo que hace, y qué pasa cuando un cambio llega a la integración continua y lo revisa otra instancia.

Y el cuarto son los tickets de compra. La tienda los recibe escritos de cualquier manera y tiene que sacar de ellos los artículos, el envío y el total. Con ellos vemos la salida estructurada con un esquema, cómo validar y reintentar, cuándo mandar el trabajo por lotes y qué tiene que revisar una persona.

Cada vídeo de los bloques A a E sigue uno de esos hilos, a veces dos, y las cuatro prácticas los juntan, una por hilo. No hace falta que te lo aprendas ahora. Cuando vuelvas a ver a Lucía, a Ana o el ticket de compra, sabrás de dónde vienen.

**6 · Cómo usar la serie**

Vamos con el recorrido. Según el mapa que genera la demo de este vídeo, la serie tiene treinta y un vídeos. Este, de presentación. Después, cinco bloques, uno por dominio, de la A a la E. Y un último bloque con cuatro prácticas y un repaso por escenarios.

El reparto de vídeos sigue al de tareas. El bloque A tiene seis vídeos para siete tareas; el B, cuatro para cinco; y el C, el D y el E, cinco vídeos para seis tareas cada uno. En cada bloque hay un vídeo que junta dos tareas, porque comparten la misma decisión.

Puedes verla en orden, o ir directo al dominio que te interese. Pero hay vídeos que continúan el caso del anterior y conviene ver seguidos. El dos y el tres, que diseñan y después programan la investigación. Del once al quince, el repositorio de Ana y Luis, hasta el cambio de las devoluciones parciales revisado en la integración continua. Del diecisiete al diecinueve, el mismo ticket, de la extracción al lote. Y el veintitrés con el veinticinco, la investigación cuando fallan las fuentes y cuando llega la síntesis.

Los vídeos de los bloques A a E tienen la misma forma. Primero, la idea y la decisión que hay que tomar. Después, el caso de la tienda donde esa decisión importa. Luego, la demo: el código o los ficheros que lo hacen. Y al final, unas preguntas de repaso nuestras y una práctica para hacer en casa.

Las demos están en la carpeta demo de cada vídeo, con un fichero LEEME que dice qué es cada cosa. Suelen ser Python, con dos paquetes, el SDK de la API y el del Agent SDK. Lo que va de Claude Code suele ser un árbol de ficheros de configuración. Y el LEEME te dice qué se ejecuta en local, sin clave, y qué necesita tu clave de la API.

Una advertencia sobre las salidas. Cuando enseñamos lo que devuelve un agente, decimos de dónde sale. Algunas demos las hemos ejecutado contra otro modelo compatible con la API, para comprobar que el código funciona. Eso comprueba el código, no cómo se comporta Claude, y nunca lo presentamos como una respuesta de Claude. Lo que no se ha ejecutado se cuenta como lo que se espera.

Y otra cosa que vas a oír a menudo. La guía de la certificación y la documentación de hoy no van a la par, porque el producto sigue cambiando. Cada vídeo enseña lo que examina la guía y, cuando la documentación ha cambiado, te lo dice con su fecha. Así sabes qué te piden y qué te vas a encontrar cuando construyas.

Un ejemplo. La guía trabaja el bucle de un agente con dos motivos de parada: el modelo pide una herramienta, o ha terminado. A noviembre de dos mil veintiséis, la documentación lista siete. Y la herramienta que lanza subagentes, que la guía llama Task, hoy la documentación la llama Agent. Lo verás en los vídeos uno y tres.

Y las prácticas. La guía recomienda prepararse construyendo lo que examina, y propone cuatro ejercicios. La serie los hace de punta a punta con la tienda, en los vídeos del veintiséis al veintinueve: el agente de soporte con su escalado, Claude Code para un equipo, la extracción de datos y la investigación con varios agentes. Y el treinta repasa los seis escenarios con preguntas abiertas, nuestras.

**7 · Por dónde seguir**

Resumiendo. Es un examen de criterio, no de memoria, sobre cuatro tecnologías y cinco dominios, y la serie los recorre en orden, con la misma tienda de principio a fin. Si te vas a examinar, comprueba antes quién puede presentarse y qué versión de la guía está vigente. Si no, quédate con las decisiones: son las mismas.

Para empezar, prepara el entorno que cuenta el LEEME de este vídeo. Si tienes las demos, ejecuta el mapa de la serie: te dice qué vídeos cubren cada dominio y qué hilo de la tienda sigue cada uno. Tenlo a mano para volver a él cuando quieras saltar de un vídeo a otro.

En el siguiente vídeo, el uno, empezamos por la pieza más pequeña de todas: el bucle agéntico. Cómo una llamada a la API se convierte en un agente, y cuándo tiene que parar.

</details>

