---
title: "Vídeo 12 · Comandos y skills"
description: "Pasar un comando antiguo a skill, configurarla con su frontmatter sabiendo qué hace de verdad cada campo, mandarla a un subagente con context: fork y decidir qué va en una skill y qué en CLAUDE.md."
ruta: "claude-certified-architect"
orden: 12
duracion: "20 min"
video: "12-comandos-y-skills.mp4"
subtitulos: "/subtitulos/claude-certified-architect/12-comandos-y-skills.es.vtt"
---

Pasar un comando antiguo a skill, configurarla con su frontmatter sabiendo qué hace de verdad cada campo, mandarla a un subagente con context: fork y decidir qué va en una skill y qué en CLAUDE.md.

<p class="guia__nota">Dura 20 min. Los títulos de cada capítulo saltan a ese punto del vídeo.</p>

> **Sobre la demo:** no hay una sesión de Claude Code grabada. Lo que el vídeo dice que se carga, se lanza o vuelve está rotulado «lo que se espera» según la documentación. Lo único ejecutado es una comprobación en local: que el frontmatter se lee como YAML, que los tests de la tienda pasan y que el script de apoyo escribe la línea del ticket.

## Resumen por capítulos

### 1 · Lo que se pega cada vez

<p><button type="button" class="ir-a" data-t="17">▶ Ir a 0:17</button></p>

- Seguimos con la tienda del vídeo 11. La norma de los céntimos ya está en el `CLAUDE.md` del proyecto (el fichero de instrucciones que Claude Code carga en cada sesión) y les llega a Ana y a Luis.
- Pero se repite otra cosa que no es una norma, sino un **procedimiento**: dar de alta una zona de envío son siempre tres pasos (añadir la tarifa, escribir su test y comprobar cómo sale el envío en el ticket). Ana lo tiene guardado en un texto y lo pega en el chat cada vez.
- **Ese texto pegado es la señal.** La documentación de Claude Code lo dice así: cuando pegas una y otra vez las mismas instrucciones, la misma lista o el mismo procedimiento de varios pasos, crea una **skill**: un procedimiento guardado con nombre que se carga cuando hace falta.
- La diferencia de fondo: `CLAUDE.md` guarda un hecho que vale siempre; una skill, un procedimiento que se usa cuando toca.
- El recorrido: pasar un comando antiguo a skill y compartirla con el equipo; configurarla campo a campo; mandarla a un **subagente** (una instancia aparte de Claude, con su propio contexto); la versión personal de Luis sin tapar la del equipo; y qué va en una skill y qué en `CLAUDE.md`.
- Qué es una skill por dentro y cómo la carga cada agente ya se contó en el curso de skills. Aquí vamos a lo que necesita quien configura Claude Code para un equipo.

### 2 · De comando a skill

<p><button type="button" class="ir-a" data-t="116">▶ Ir a 1:56</button></p>

- **El formato antiguo:** un comando propio es un fichero Markdown con instrucciones; su nombre es lo que escribes tras la barra. La guía de la certificación los coloca en dos sitios, y el sitio decide quién los tiene:

| Sitio | Quién lo tiene |
|---|---|
| `.claude/commands/` del repositorio | Todo el que clone el proyecto: viaja con git |
| `~/.claude/commands/` (tu carpeta personal) | Solo tú, en todos tus proyectos de esa máquina |

- El marcador `$ARGUMENTS` se cambia por lo que escribas detrás del comando: con `/nueva-zona baleares 990`, a Claude le llega el texto con la zona y la tarifa dentro.
- **A noviembre de 2026, la documentación dice que los comandos propios se han fusionado con las skills.** Los ficheros de `commands/` siguen funcionando, pero son el formato antiguo; para lo nuevo recomienda una skill, porque puede llevar ficheros de apoyo (un script, por ejemplo) y un comando es un fichero suelto.
- **Un detalle:** según la documentación, Claude puede lanzar esos comandos por su cuenta. El de Ana cambia código, y ella no quiere que Claude decida solo dar de alta una zona. Se arregla en el frontmatter, la cabecera de la skill (capítulo 3).
- **Pasarlo a skill es mover el fichero:** `.claude/skills/nueva-zona/SKILL.md`. El nombre de la carpeta es el nombre del comando, así que Ana sigue escribiendo `/nueva-zona`.
- **Ahora cabe un script.** En la misma carpeta, `ver-ticket.js` calcula el envío de una zona y escribe su línea del ticket. Para Canarias escribe `1 x Envío canarias  14,90 €` (salida real, ejecutada en local). El paso 3 ya no depende de que Claude lo haga a mano.
- **Si quedan los dos con el mismo nombre**, gana la skill. Aun así, borra el comando antiguo para que nadie siga editando un fichero que no se usa.
- **Para todo el equipo basta git** (lo que se espera según la documentación): la carpeta `skills/` del proyecto viaja con el repositorio. Ana hace commit, Luis se trae el cambio y `/nueva-zona` aparece en su sesión, incluso en una ya abierta, porque Claude Code vigila esa carpeta.
- **La versión personal** va en `~/.claude/skills/`: vale en todos tus proyectos de esa máquina y no viaja con ningún repositorio.

### 3 · El frontmatter de nueva zona

<p><button type="button" class="ir-a" data-t="303">▶ Ir a 5:03</button></p>

- El **frontmatter** es la cabecera YAML entre dos líneas de tres guiones, como la de las reglas por ruta del vídeo 11. Todos los campos son opcionales; la documentación recomienda `description`: qué hace la skill y cuándo usarla.
- La guía de la certificación nombra tres campos: `context`, `allowed-tools` y `argument-hint`. A noviembre de 2026, la tabla de la documentación tiene veinte. **Un campo mal escrito no da error:** Claude Code lo ignora sin decir nada.

| Campo | Qué hace (según la documentación) | En `/nueva-zona` |
|---|---|---|
| `disable-model-invocation: true` | Solo tú puedes lanzarla; su descripción sale del contexto y no ocupa nada hasta que la llamas; si Claude intenta lanzarla sin que tú la hayas escrito, Claude Code bloquea la llamada | Sí: cambia código |
| `arguments` | Pone nombre a los argumentos, en orden; en el cuerpo se usan como `$zona` y `$tarifa` | `[zona, tarifa]` |
| `argument-hint` | Texto que sale al autocompletar, para saber qué darle y en qué orden. **No pregunta** por lo que falta | `"[zona] [tarifa-en-centimos]"` |
| `allowed-tools` | Herramientas que Claude puede usar **sin pedir permiso** durante el turno en que se lanza la skill | Leer, editar, `node --test` y el script |

- **`argument-hint` no pide nada.** La guía de la certificación lo presenta como la forma de pedir los parámetros que faltan; la documentación, a noviembre de 2026, lo describe solo como una pista al autocompletar. Sin nada detrás, la skill se ejecuta igual y los marcadores con nombre quedan vacíos (lo que se espera).
- **Si quieres que pregunte, escríbelo en las instrucciones:** «Si falta la zona o la tarifa, para y pregúntala. No inventes ninguna.» Cuidado con los marcadores por posición (con número): si no les llega argumento, no quedan vacíos, quedan escritos tal cual.
- **Un detalle de YAML** que salió al preparar la demo: la pista empieza por corchete, y en YAML un corchete abre una lista. Sin comillas, un lector de YAML corriente rechaza la cabecera. La documentación avisa de que, si el YAML no se lee, la skill carga igual pero sin ningún campo, tampoco `disable-model-invocation`. Pon la pista entre comillas.
- **Las cuatro reglas de `allowed-tools`:** `Read`, `Edit`, `Bash(node --test *)` y `Bash(node ${CLAUDE_SKILL_DIR}/ver-ticket.js *)`. La variable `${CLAUDE_SKILL_DIR}` es la carpeta de la skill, esté donde esté; así la regla coincide con el comando exacto que pide el cuerpo.
- **La diferencia más importante del vídeo: `allowed-tools` preaprueba, no restringe.** La guía de la certificación lo usa para que Claude solo pueda usar ciertas herramientas. A noviembre de 2026, la documentación dice que da permiso a las que lista y no limita cuáles hay disponibles.
- Con la skill de Ana (lo que se espera), Claude sigue teniendo todas sus herramientas: las de la lista no preguntan y las demás siguen tus reglas de permisos. Ese permiso dura solo el turno en que se lanza la skill; con el siguiente mensaje se acaba, aunque las instrucciones sigan en la conversación.
- **Para quitar herramientas,** la documentación da tres caminos: `disallowed-tools` en la propia skill (salen del juego mientras está activa, también hasta el siguiente mensaje), reglas `deny` en tus ajustes (valen siempre) o mandar el trabajo a un subagente con su propia lista `tools` (capítulo 4).
- **Aviso de seguridad de la documentación:** Claude Code aplica el `allowed-tools` de una skill de proyecto incluso en una ejecución sin interacción (vídeo 15) y en una carpeta en la que nunca has confiado. Una skill puede darse a sí misma mucho acceso: antes de ejecutar Claude Code en un repositorio ajeno, revisa el `allowed-tools` de sus skills.

### 4 · Una skill en su propio subagente

<p><button type="button" class="ir-a" data-t="598">▶ Ir a 9:58</button></p>

- **El problema:** `/mapa-importes` recorre todo el código para saber dónde se calculan, guardan o enseñan importes. Mucha lectura y mucha salida; en la conversación principal, todo eso se queda en su contexto, y Ana solo quería el resumen.
- **`context: fork`:** la skill no se ejecuta en la conversación. Claude Code arranca un subagente y le da el contenido de la skill como encargo. A la conversación vuelve solo el resultado.
- **`agent`** elige el subagente: uno integrado (como `Explore`, que la documentación describe como rápido, de solo lectura y pensado para buscar y analizar código) o uno tuyo de `.claude/agents/`. Sin `agent`, es el de propósito general.
- **Lo que no cruza** (lo que se espera): el subagente no ve tu conversación, así que la skill tiene que entenderse sola. Pese al nombre, no es el *fork* del vídeo 2, que copiaba la conversación entera. Y si la skill son pautas sin una tarea concreta, el subagente vuelve sin nada útil.
- **Con `Explore` falta algo más:** a noviembre de 2026 arranca sin tus `CLAUDE.md`, para que su contexto sea pequeño. Le entran los de las subcarpetas que lea o las reglas por ruta que coincidan, pero no el de la raíz, que es donde está la norma de los céntimos.
- **Solución de la documentación: pon en la skill todo lo que la tarea necesita.** Por eso `/mapa-importes` repite la norma en dos líneas. Está justificado: le llegaría al leer tickets o devoluciones, que la importan, pero no si solo recorre el carrito o el envío.
- **Pide de vuelta algo corto:** una tabla de veinte filas como mucho (fichero, función, qué hace con el importe y si cumple la norma) y una línea con los sitios que no la cumplen.
- **En segundo plano** (a noviembre de 2026): el subagente de una skill con `context: fork` corre en segundo plano y el resultado llega cuando termina. Para esperarlo en el mismo turno, `background: false`; también si la skill necesita una herramienta que en segundo plano no tiene.
- **`/ideas-envio`, exploratoria:** pide tres formas de ofrecer envío urgente que se diferencien de verdad, comparadas en una tabla de tres filas. Lo descartado y el razonamiento se quedan en el subagente.
- Usa un subagente propio, `lector-tienda`, con `tools: Read, Grep, Glob`. **Esto sí restringe:** en un subagente, `tools` es la lista de permitidas; lo que no está, no lo tiene. No lleva `Bash`: la documentación avisa de que, con Bash, un subagente todavía puede cambiar ficheros.
- A diferencia de `Explore`, un subagente propio carga los `CLAUDE.md` igual que la conversación principal: la norma de los céntimos le llega sola.
- **Cuándo usar `context: fork`:** la guía de la certificación da dos casos, y la tienda tiene uno de cada: skills con mucha salida (recorrer el código) y skills que exploran (buscar alternativas). En los dos, a la conversación principal solo le sirve el resultado.
- **`/nueva-zona` se queda en la conversación:** edita ficheros y Ana quiere ver cada paso. Además, lo que edita una skill en segundo plano queda fuera de los puntos de control de la sesión: `/rewind` no lo deshace; tendrías que tirar de git.

### 5 · La variante de Luis

<p><button type="button" class="ir-a" data-t="859">▶ Ir a 14:19</button></p>

- Luis quiere un paso más: apuntar cada alta en sus notas, un fichero suyo fuera del repositorio. Es una costumbre suya, no una norma de la tienda, así que no va en la skill del equipo.
- Hace su versión en `~/.claude/skills/`: copia pasos y frontmatter y añade un último paso que apunta fecha, zona y tarifa. Esa carpeta no está en ningún repositorio; Ana no la recibe nunca, se llame como se llame.
- **¿Por qué otro nombre, entonces?** No es por los compañeros, es por el propio Luis. A noviembre de 2026, si una skill personal y una de proyecto se llaman igual, gana la personal (lo que se espera): `/nueva-zona` ejecutaría la suya en su máquina.
- El día que Ana mejorase la del equipo, Luis no se enteraría y seguiría con su copia creyendo que es la de todos. Con otro nombre, `nueva-zona-luis`, tiene las dos.
- **El precio de una copia es mantenerla.** La de la demo ya va un paso por detrás: Luis la copió antes de que Ana añadiera el script del ticket.
- Mismo criterio que en el vídeo 11: lo del equipo, en el repositorio; lo tuyo, en tu carpeta personal y con un nombre que no tape lo del equipo.

### 6 · Qué va en una skill y qué no

<p><button type="button" class="ir-a" data-t="957">▶ Ir a 15:57</button></p>

- Ana tiene dos cosas escritas: que los importes van en céntimos y cómo se da de alta una zona. La diferencia entre `CLAUDE.md` y una skill está en **cuándo se cargan**:

| | `CLAUDE.md` | Skill |
|---|---|---|
| Cuándo se carga | En todas las sesiones; su contenido va en cada petición | Bajo demanda: al empezar, Claude ve como mucho nombre y descripción; el cuerpo entra al lanzarla |
| Para qué | Lo que Claude tiene que saber siempre: convenciones, comandos de build y test, reglas de «siempre» o «nunca» | Procedimientos que se lanzan por su nombre y material de consulta que hace falta a veces |
| En la tienda | La norma de los céntimos | El alta de una zona |

- La página de buenas prácticas lo resume así: los procedimientos del equipo, en skills. Un procedimiento largo en una skill no estorba cuando arreglas un fallo que no tiene nada que ver; en `CLAUDE.md`, sí.
- **Dos matices de coste:** una skill que Claude puede lanzar sola deja su descripción en todas las sesiones (poco, pero en todas; con `disable-model-invocation`, ni eso). Y cuando se lanza, su cuerpo entra en la conversación y se queda en los turnos siguientes: cuerpos cortos, porque cada línea se vuelve a pagar.
- **La pregunta para decidir**, como en el vídeo 11:
  - ¿Tiene que saberlo Claude siempre, haga lo que haga? `CLAUDE.md` o una regla.
  - ¿Es un procedimiento o material para cierta tarea? Una skill.
  - ¿Tiene que cumplirse siempre, sin excepción? Ninguna de las dos: un **hook** (un programa que Claude Code ejecuta en un momento fijo, como en el vídeo 4).
- **Cuándo dar el paso**, también de la documentación: la tercera vez que pegas el mismo procedimiento, guárdalo como skill. Si Claude falla dos veces la misma convención, va a `CLAUDE.md`.

### 7 · Repaso y práctica

<p><button type="button" class="ir-a" data-t="1090">▶ Ir a 18:10</button></p>

- **Cuatro ideas:**
  - Los comandos de `commands/` siguen funcionando, pero lo nuevo es una skill: en el proyecto si es del equipo, en tu carpeta personal si es solo tuya.
  - `allowed-tools` preaprueba, no restringe. Para quitar herramientas: `disallowed-tools`, reglas `deny` o un subagente con `tools`.
  - `context: fork` manda la skill a un subagente que no ve tu conversación.
  - Lo que vale siempre, en `CLAUDE.md`; lo que se usa a veces, en una skill.
- **Tres preguntas para comprobar que lo tienes:**
  1. Alguien lanza sin argumentos una skill que tiene `argument-hint`. ¿Qué pasa, y qué tendrías que haber escrito para que pregunte?
  2. Una skill con `context: fork` y `agent: Explore` devuelve resultados que ignoran una norma del `CLAUDE.md` de la raíz. ¿Por qué, y cómo lo arreglas?
  3. Un compañero tiene una skill personal con el mismo nombre que una del equipo. ¿A quién afecta?
- **Práctica:** convierte el texto que más pegas en el chat en una skill de proyecto, con `description` y, si cambia cosas, `disable-model-invocation`. Ponle `argument-hint` y escribe en el cuerpo qué hacer si falta un argumento. Después haz otra que recorra tu código con `context: fork` y mira qué vuelve a la conversación.
- **Próximo vídeo:** cuándo pedirle a Claude Code que planifique antes de tocar nada y cuándo dejarle ir directo.

## Código y comandos

Los ficheros de la demo, tal como salen en el vídeo.

### `.claude/commands/nueva-zona.md` · el comando antiguo

El formato antiguo: un fichero suelto. `$ARGUMENTS` se cambia por lo que escribas tras `/nueva-zona`.

```markdown
Da de alta una zona de envío nueva en la tienda de juguete: $ARGUMENTS
(primero la zona y después la tarifa en céntimos).

1. Añade la zona a `TARIFAS` en `src/envio/tarifas.js`.
2. Añade su test en `src/envio/envio.test.js`.
3. Ejecuta `node --test src/envio/envio.test.js` hasta que pase.
4. Enseña cómo sale el envío de esa zona en una línea del ticket.
```

### `.claude/skills/nueva-zona/SKILL.md` · la skill que lo sustituye

Solo la lanzas tú, con argumentos con nombre, una pista entre comillas y cuatro herramientas preaprobadas. El cuerpo dice qué hacer si falta un argumento.

```markdown
---
description: "Da de alta una zona de envío en la tienda de juguete: tarifa, test y ticket."
argument-hint: "[zona] [tarifa-en-centimos]"
arguments: [zona, tarifa]
disable-model-invocation: true
allowed-tools:
  - Read
  - Edit
  - Bash(node --test *)
  - Bash(node ${CLAUDE_SKILL_DIR}/ver-ticket.js *)
---

Da de alta la zona de envío «$zona» con una tarifa de $tarifa céntimos.

Si falta la zona o la tarifa, para y pregúntala. No inventes ninguna.

1. Añade la zona y su tarifa a `TARIFAS` en `src/envio/tarifas.js`.
2. Añade un test para la zona nueva en `src/envio/envio.test.js`.
3. Ejecuta `node --test src/envio/envio.test.js` y corrige hasta que pase.
4. Ejecuta `node ${CLAUDE_SKILL_DIR}/ver-ticket.js $zona` y enseña la línea.
```

### `.claude/skills/nueva-zona/ver-ticket.js` · el script de apoyo

La parte que calcula el envío de una zona (con una compra de 25 €, por debajo del mínimo del envío gratis) y escribe su línea del ticket. Arriba importa `calcularEnvio` y `lineaTicket` del código de la tienda.

```js
const zona = process.argv[2];
if (!zona) {
  console.error('Falta la zona. Uso: node ver-ticket.js <zona>');
  process.exit(1);
}

// Una compra por debajo del mínimo, para que el envío no salga gratis.
const coste = calcularEnvio(zona, 2500);
console.log(lineaTicket(1, `Envío ${zona}`, coste));
```

```text
$ node ver-ticket.js canarias
1 x Envío canarias  14,90 €
```

### `.claude/skills/mapa-importes/SKILL.md` · recorrer el código en un subagente

Con `context: fork` y `agent: Explore`. Lleva la norma de los céntimos dentro porque `Explore` no carga el `CLAUDE.md` de la raíz, y pide de vuelta una tabla corta.

```markdown
---
description: "Resume dónde se calculan, guardan o enseñan importes en la tienda de juguete."
argument-hint: "[carpeta]"
context: fork
agent: Explore
---

Recorre el código de la tienda de juguete ($ARGUMENTS si te dan una carpeta;
si no, todo `src/`) y localiza cada sitio donde se calcula, guarda o enseña un importe.

Norma de la tienda, que no siempre te llega por otro lado: un importe es un entero
de céntimos (6,11 € se guarda como 611). Nunca decimales.

Devuelve solo una tabla, con una fila por sitio y como mucho veinte filas:
fichero, función, qué hace con el importe y si cumple la norma.
Debajo, una línea con los sitios que no la cumplen. Nada más.
```

### `.claude/skills/ideas-envio/SKILL.md` · explorar alternativas

La skill exploratoria: lo descartado se queda en el subagente `lector-tienda`.

```markdown
---
description: "Compara tres formas de ofrecer envío urgente en la tienda de juguete."
context: fork
agent: lector-tienda
---

Lee `src/envio/` y `src/tickets/` de la tienda de juguete. Piensa tres formas
distintas de ofrecer envío urgente: que se diferencien de verdad, no en un detalle.

Devuelve solo una tabla de tres filas, una por idea, con estas columnas:
idea, qué cambia en el código, qué paga el cliente y el mayor riesgo.
No devuelvas las ideas que descartes ni el razonamiento intermedio.
```

### `.claude/agents/lector-tienda.md` · un subagente de solo lectura

`tools` sí restringe: solo leer, buscar texto y buscar ficheros. Sin `Bash`.

```markdown
---
name: lector-tienda
description: "Lee el código de la tienda de juguete sin cambiar nada."
tools: Read, Grep, Glob
---

Lees el código de la tienda de juguete y respondes a lo que te pidan sobre él.
No cambias ningún fichero. Si una propuesta necesita código, lo describes en
una frase: no lo escribes entero.
```

### `~/.claude/skills/nueva-zona-luis/SKILL.md` · la variante personal

Otro nombre para no tapar la del equipo. Va un paso por detrás: no tiene el script del ticket.

```markdown
---
description: "Variante de Luis de /nueva-zona en la tienda de juguete: además, la apunta."
argument-hint: "[zona] [tarifa-en-centimos]"
arguments: [zona, tarifa]
disable-model-invocation: true
allowed-tools:
  - Read
  - Edit
  - Bash(node --test *)
---

Da de alta la zona de envío «$zona» con una tarifa de $tarifa céntimos.

Si falta la zona o la tarifa, para y pregúntala. No inventes ninguna.

1. Añade la zona y su tarifa a `TARIFAS` en `src/envio/tarifas.js`.
2. Añade un test para la zona nueva en `src/envio/envio.test.js`.
3. Ejecuta `node --test src/envio/envio.test.js` y corrige hasta que pase.
4. Apunta al final de `~/notas/tienda.md` la fecha de hoy, la zona y la tarifa.
```

## Fuentes

- [Skills](https://code.claude.com/docs/en/skills): comandos fusionados con las skills, dónde viven, qué nombre gana, tabla del frontmatter, sustituciones de argumentos, `allowed-tools`, `disable-model-invocation` y `context: fork`.
- [Subagentes](https://code.claude.com/docs/en/sub-agents): subagentes integrados como `Explore`, el campo `tools`, primer y segundo plano, y qué cargan al arrancar.
- [Visión general de las funciones](https://code.claude.com/docs/en/features-overview): `CLAUDE.md` frente a skills y el coste de contexto de cada una.
- [Buenas prácticas](https://code.claude.com/docs/en/best-practices): los procedimientos del equipo, en skills.
- [Skills en el Agent SDK](https://code.claude.com/docs/en/agent-sdk/skills): carga de `.claude/commands/` y `~/.claude/commands/`.
- [Permisos](https://code.claude.com/docs/en/permissions): reglas `deny` y comodines en las reglas de Bash.
- Vídeos relacionados de la serie: 2 (el *fork* de una sesión), 4 (hooks), 11 (`CLAUDE.md` y reglas por ruta) y 15 (Claude Code sin interacción).

## Transcripción

<details>
<summary>Ver la transcripción de la locución</summary>

Texto de la locución tal como se dice en el vídeo (los nombres de fichero y de campo se leen en voz alta: «punto md» es <code>.md</code>).

**1 · Lo que se pega cada vez**

En el vídeo once dejamos la tienda ordenada. La norma de los céntimos está en el claude punto eme de del proyecto, y les llega a Ana y a Luis. Pero hay otra cosa que se repite, y no es una norma. Es un procedimiento: cada vez que la tienda empieza a enviar a una zona nueva, hay que hacer los mismos pasos.

Son tres pasos. Añadir la tarifa de la zona en el fichero de tarifas del envío. Escribir su test al lado. Y comprobar cómo sale ese envío en el ticket del cliente. Ana se los ha explicado a Claude tantas veces que los tiene guardados en un texto, y lo pega en el chat cada vez.

Ese texto pegado es la señal. La documentación de Claude Code lo dice así: cuando pegas una y otra vez las mismas instrucciones, la misma lista o el mismo procedimiento de varios pasos, crea una skill. Y separa lo que va en claude punto eme de: un hecho que vale siempre. Un procedimiento se usa cuando toca.

Hoy vamos a ver cinco cosas. Cómo pasar un comando antiguo a skill, y dónde guardarla para que la tenga todo el equipo. Cómo se configura con su frontmatter, campo a campo. Cómo mandar una skill a un subagente aparte para que no llene la conversación. Cómo hace Luis su propia versión sin tapar la del equipo. Y qué va en una skill y qué en claude punto eme de.

Qué es una skill por dentro, y cómo la carga cada agente, ya lo contamos en el curso de skills. Aquí vamos a lo que necesita quien configura Claude Code para un equipo. Y un aviso para todo el vídeo: lo que digamos que se carga o se ejecuta es lo que se espera según la documentación, no una sesión grabada.

**2 · De comando a skill**

Antes de las skills, Claude Code tenía comandos propios. Un comando es un fichero markdown con instrucciones, y el nombre del fichero es lo que escribes después de la barra. La guía de la certificación los coloca en dos sitios, y el sitio decide quién los tiene.

Los comandos de proyecto van en la carpeta commands, dentro del punto claude del repositorio. Como están en el repositorio, viajan con git: quien clone la tienda, los tiene. Los comandos de usuario van en la carpeta commands del punto claude de tu carpeta personal. Esos son solo tuyos: están en tu máquina y valen en todos tus proyectos.

Ana tenía su procedimiento como comando de proyecto: un fichero llamado nueva zona, punto eme de, en la carpeta commands. Dentro van los pasos y un marcador, arguments, que Claude Code cambia por lo que escribas detrás del comando. Si Ana escribe barra nueva zona, Baleares, novecientos noventa, a Claude le llega el texto con la zona y la tarifa dentro.

A noviembre de dos mil veintiséis, la documentación dice que los comandos propios se han fusionado con las skills. Los ficheros de la carpeta commands siguen funcionando. Pero son el formato antiguo, y para lo nuevo recomienda una skill. La razón que da: una skill puede llevar ficheros de apoyo, como un script, y un comando es un fichero suelto.

Hay un detalle del comando de Ana que conviene saber. Según la documentación, Claude puede lanzar esos comandos por su cuenta, sin que tú los escribas. El de Ana cambia el código de la tienda, y ella no quiere que Claude decida solo dar de alta una zona. Eso lo arreglaremos en el frontmatter.

Pasarlo a skill es mover el fichero. Se crea la carpeta skills, dentro de punto claude, y en ella una carpeta con el nombre del comando: nueva zona. El fichero antiguo entra ahí y pasa a llamarse skill punto eme de, en mayúsculas. El nombre de la carpeta es el nombre del comando, así que Ana sigue escribiendo barra nueva zona.

Y ahora sí cabe el script. Ana añade en la misma carpeta un programa pequeño que calcula el envío de una zona y escribe cómo sale en el ticket. Para Canarias escribe: una unidad, envío a Canarias, catorce euros con noventa. El tercer paso del procedimiento ya no depende de que Claude lo haga a mano.

Si durante el cambio quedaran los dos, el comando y la skill con el mismo nombre, la documentación es clara: gana la skill. Aun así, lo limpio es borrar el comando antiguo, para que nadie siga editando un fichero que ya no se usa.

Para que la tenga todo el equipo no hace falta nada más que git. La carpeta skills del proyecto viaja con el repositorio, igual que viajaban los comandos. Ana hace commit, Luis se trae el cambio, y barra nueva zona aparece en su sesión. Incluso en una que ya tenga abierta: Claude Code vigila esa carpeta y recoge los cambios sin reiniciar.

Y la versión personal va donde iban los comandos de usuario: en la carpeta skills del punto claude de tu carpeta personal. Vale para todos tus proyectos en esa máquina, y no viaja con ningún repositorio. Volveremos a ella con Luis, al final del vídeo.

**3 · El frontmatter de nueva zona**

Una skill es markdown con una cabecera YAML arriba, entre dos líneas de tres guiones: el frontmatter. Es la misma idea que la cabecera de las reglas por ruta del vídeo once. Todos los campos son opcionales, pero la documentación recomienda uno: description, que le dice a Claude qué hace la skill y cuándo usarla.

La guía de la certificación nombra tres campos: context, allowed tools y argument hint. A noviembre de dos mil veintiséis, la tabla de la documentación tiene veinte. Vemos los tres de la guía y los que los acompañan en la tienda. Y un aviso: un campo mal escrito no da error. Claude Code lo ignora sin decir nada.

Empezamos por quién la lanza. Por defecto, una skill la puedes lanzar tú, y la puede lanzar Claude cuando la ve útil. Con disable model invocation a true, solo tú. La documentación lo recomienda para lo que tiene efectos, o cuando quieres decidir tú el momento. Dar de alta una zona cambia el código, así que Ana la marca así.

Ese campo tiene otro efecto. Una skill normal deja su descripción en el contexto de cada sesión, para que Claude sepa que existe. Con disable model invocation, la descripción sale del contexto, y la skill no ocupa nada hasta que la llamas. Y si Claude intenta lanzarla sin que tú la hayas escrito en tu mensaje, Claude Code bloquea la llamada.

Ahora, los argumentos. Ana quiere escribir la zona y la tarifa detrás del nombre. El campo arguments les pone nombre: zona y tarifa, en ese orden. En el cuerpo de la skill escribe el marcador zona y el marcador tarifa, cada uno con un dólar delante, y Claude Code pone en su sitio lo que Ana haya escrito.

El que nombra la guía es argument hint. Es el texto que sale al autocompletar, cuando Ana empieza a escribir barra nueva zona: entre corchetes, zona, y entre corchetes, tarifa en céntimos. Sirve para que quien la lanza sepa qué tiene que darle y en qué orden.

Lo que argument hint no hace es preguntar. La guía lo presenta como la forma de pedir los parámetros que faltan. A noviembre de dos mil veintiséis, la documentación lo describe solo como una pista al autocompletar. Si Ana escribe barra nueva zona sin nada detrás, la skill se ejecuta igual, y los marcadores con nombre quedan vacíos.

Por eso, justo después del encargo, el cuerpo dice: si falta la zona o la tarifa, para y pregúntala, no inventes ninguna. Si quieres que una skill pida lo que falta, eso se escribe en sus instrucciones. Y cuidado con los marcadores por posición, los que van con un número: si no les llega argumento, no quedan vacíos. Quedan escritos tal cual.

Un detalle de YAML que nos ha salido al preparar la demo. La pista empieza por un corchete, y en YAML un corchete abre una lista. Sin comillas, un lector de YAML corriente rechaza nuestra cabecera. Y la documentación avisa: si el YAML no se lee, la skill carga igual, pero sin ningún campo, tampoco disable model invocation. Con comillas no hay duda. Por eso la pista va entre ellas.

El tercer campo de la guía es allowed tools. Durante el alta, Claude va a leer ficheros, editar dos y ejecutar los tests. Según cómo tenga Ana sus permisos, eso pueden ser varias preguntas antes de cada paso. Con allowed tools, la skill lista las herramientas que Claude puede usar sin preguntar.

La de Ana lista cuatro cosas. Leer ficheros y editarlos. Ejecutar node con la opción test, con lo que venga detrás. Y ejecutar el script de su carpeta. Para la ruta del script usa una variable, claude skill dir, que Claude Code cambia por la carpeta de la skill, esté donde esté. Así la regla coincide con el comando exacto que pide el cuerpo.

Y aquí está la diferencia más importante entre la guía y la documentación en este vídeo. La guía usa allowed tools para restringir: que durante la skill Claude solo pueda usar ciertas herramientas. A noviembre de dos mil veintiséis, la documentación dice otra cosa: allowed tools da permiso a las herramientas que lista, y no restringe cuáles hay disponibles.

Con la skill de Ana, Claude sigue teniendo todas sus herramientas. Las de la lista no preguntan. Las demás siguen las reglas de siempre: si piden permiso, lo piden. Y ese permiso dura poco: solo el turno en que se lanza la skill. Cuando Ana manda su siguiente mensaje, se acaba, aunque las instrucciones de la skill sigan en la conversación.

Si lo que quieres es quitar herramientas, la documentación da tres caminos. En la propia skill, disallowed tools: las herramientas que lista salen del juego mientras la skill está activa, también hasta el siguiente mensaje. En tus ajustes, reglas deny, que valen siempre. Y mandar el trabajo a un subagente con su propia lista de herramientas, que vemos en el capítulo siguiente.

Un aviso de seguridad que da la propia documentación. Claude Code aplica el allowed tools de una skill de proyecto incluso en una ejecución sin interacción, de las que veremos en el vídeo quince, y en una carpeta en la que nunca has confiado. Una skill puede darse a sí misma mucho acceso. Antes de ejecutar Claude Code en un repositorio ajeno, revisa el allowed tools de sus skills.

**4 · Una skill en su propio subagente**

La segunda skill de la tienda es otra cosa. Antes de tocar algo que maneja dinero, Ana quiere saber dónde se calculan, se guardan o se enseñan importes en todo el código. Eso es leer muchos ficheros y producir mucha salida. Si lo hace la conversación principal, todo eso se queda en su contexto, y Ana solo quería el resumen.

Para eso está context fork. Con context a fork, la skill no se ejecuta en la conversación. Claude Code arranca un subagente nuevo y le da el contenido de la skill como encargo. El subagente lee lo que haga falta en su propio contexto, y a la conversación de Ana vuelve solo el resultado.

El campo agent elige qué subagente. Puede ser uno de los integrados, como Explore, o uno tuyo de la carpeta agents. Sin agent, es el de propósito general. Ana elige Explore, que la documentación describe como un agente rápido y de solo lectura, pensado para buscar y analizar código.

Ahora, lo que no cruza. El subagente no ve tu conversación, así que la skill tiene que entenderse sola. La documentación avisa de que, pese al nombre, esto no es el fork del vídeo dos, el que copiaba la conversación entera. Y de otra cosa: si la skill son unas pautas sin una tarea concreta, el subagente vuelve sin nada útil.

Con Explore falta algo más. A noviembre de dos mil veintiséis, Explore arranca sin tus claude punto eme de, para que su contexto sea pequeño. Si lee ficheros de una carpeta con su propio claude punto eme de, o que coinciden con una regla por ruta, esos sí le entran. El de la raíz, no. Y en el de la raíz está la norma de los céntimos.

La documentación da la solución: pon en la skill todo lo que la tarea necesita. Por eso mapa importes lleva la norma dentro, en dos líneas: un importe es un entero de céntimos, nunca decimales. Es repetir una norma, sí. Pero está justificado: le llegaría por los ficheros de tickets y de devoluciones, que la importan, pero no si solo recorre el carrito o el envío. No se puede contar con ella.

Y lo que pide de vuelta es corto a propósito: una tabla de veinte filas como mucho, con el fichero, la función, qué hace con el importe y si cumple la norma, y una línea con los sitios que no la cumplen. Todo lo que el subagente lea por el camino se queda en su contexto.

Otro detalle de hoy. A noviembre de dos mil veintiséis, el subagente de una skill con context fork corre en segundo plano: Ana sigue trabajando, y el resultado llega a la conversación cuando termina. Para esperarlo en el mismo turno, background a false. En segundo plano tiene menos herramientas: si la skill necesita una que falta, también background a false.

La tercera skill es exploratoria. Ana y Luis quieren ofrecer envío urgente y no saben cómo. Ideas envío pide tres formas que se diferencien de verdad, y que vuelvan comparadas en una tabla de tres filas. Las ideas descartadas y el razonamiento se quedan en el subagente. A la conversación solo llega la comparación.

Esta no usa Explore. Usa un subagente propio de la tienda, lector tienda, definido en la carpeta agents, dentro de punto claude. Su cabecera tiene un campo tools con tres herramientas: leer, buscar texto y buscar ficheros. Y eso sí restringe. Según la documentación, tools es la lista de las permitidas: lo que no está en ella, el subagente no lo tiene.

Fíjate en lo que no lleva: Bash. La documentación pone el ejemplo de un subagente con leer, buscar y Bash, y avisa de que, con Bash, todavía puede cambiar ficheros. Lector tienda solo puede mirar. Y una diferencia con Explore: un subagente propio carga los claude punto eme de igual que la conversación principal, así que la norma de los céntimos le llega sola.

¿Cuándo usar context fork, entonces? La guía da dos casos, y la tienda tiene uno de cada. Las skills que sueltan mucha salida, como recorrer el código. Y las que exploran, como buscar alternativas. En las dos, lo que pasa por el camino no le sirve a la conversación principal: solo le sirve el resultado.

Nueva zona, en cambio, se queda en la conversación. Edita ficheros, y Ana quiere ver cada paso. Además, la documentación avisa de que lo que edita una skill en segundo plano queda fuera de los puntos de control de la sesión: el comando rewind no lo deshace. Para eso tendrías que tirar de git.

**5 · La variante de Luis**

Luis usa barra nueva zona como todos, pero quiere un paso más: apuntar cada alta en sus notas, un fichero suyo, fuera del repositorio. Eso no es del equipo. Ana no quiere ese paso en la skill compartida, y tiene razón: es una costumbre de Luis, no una norma de la tienda.

Luis hace su versión en su carpeta personal: la carpeta skills, dentro del punto claude de su carpeta de usuario. Copia los pasos y el frontmatter de la del equipo, y añade un último paso que apunta la fecha, la zona y la tarifa en sus notas. Esa carpeta no está en ningún repositorio. Ana no la recibe nunca, la llame Luis como la llame.

Entonces, ¿por qué la guía pide otro nombre? No es por los compañeros. Es por el propio Luis. A noviembre de dos mil veintiséis, cuando una skill personal y una de proyecto se llaman igual, la documentación dice que gana la personal. Si Luis la hubiera llamado nueva zona, en su máquina barra nueva zona ejecutaría la suya.

Y el día que Ana mejorara la del equipo, Luis no se enteraría. Seguiría ejecutando su copia, convencido de que es la de todos. Con otro nombre, nueva zona luis, tiene las dos: la del equipo, con todos sus cambios, y la suya, cuando la quiera.

El precio de una copia es que hay que mantenerla. De hecho, la de la demo ya va un paso por detrás: Luis la copió antes de que Ana añadiera el script del ticket, y no lo tiene. Es el mismo criterio del vídeo once, ahora con skills. Lo del equipo, en el repositorio. Lo tuyo, en tu carpeta personal, y con un nombre que no tape lo del equipo.

**6 · Qué va en una skill y qué no**

Queda la decisión de fondo. Ana tiene dos cosas escritas: que los importes van en céntimos, y cómo se da de alta una zona. ¿Las dos en claude punto eme de? ¿Las dos en skills? La documentación tiene una tabla que los compara, y la diferencia está en cuándo se cargan.

Claude punto eme de se carga en todas las sesiones, y su contenido va en cada petición. Sirve para lo que Claude tiene que saber siempre: las convenciones, los comandos para construir y probar, las reglas de haz siempre esto o nunca hagas aquello. La norma de los céntimos es eso. Vale para cualquier cambio, en cualquier fichero.

Una skill se carga bajo demanda. Al empezar la sesión, Claude ve como mucho su nombre y su descripción, y el cuerpo entra cuando se lanza. Sirve para material de consulta que hace falta a veces, y para procedimientos que se lanzan por su nombre. Dar de alta una zona pasa de vez en cuando. No tiene sentido que ocupe contexto en cada sesión.

La página de buenas prácticas lo resume en una línea: los procedimientos del equipo, en skills. Y explica por qué pesan menos: un procedimiento largo guardado en una skill no estorba cuando estás arreglando un fallo que no tiene nada que ver. En claude punto eme de, sí.

Dos matices de coste. Una skill que Claude puede lanzar sola deja su descripción en todas las sesiones: poco, pero en todas. Con disable model invocation, ni eso. Y cuando una skill se lanza, su cuerpo entra en la conversación y se queda en los turnos siguientes. Por eso la documentación pide cuerpos cortos: cada línea se vuelve a pagar.

Con esto, la pregunta para decidir se parece a la del vídeo once. ¿Tiene que saberlo Claude siempre, haga lo que haga? Claude punto eme de, o una regla. ¿Es un procedimiento, o material que solo hace falta para cierta tarea? Una skill. Y si tiene que cumplirse siempre, sin excepción, ninguna de las dos: eso es trabajo de un hook.

Y una pista de cuándo dar el paso, también de la documentación. La tercera vez que pegas en el chat el mismo procedimiento, guárdalo como skill. Si Claude se equivoca dos veces con la misma convención, eso va a claude punto eme de.

**7 · Repaso y práctica**

Cuatro ideas para llevarte. Los comandos de la carpeta commands siguen funcionando, pero lo nuevo es una skill: en el proyecto si es del equipo, en tu carpeta personal si es solo tuya. Allowed tools preaprueba, no restringe; para quitar herramientas están disallowed tools, las reglas deny o un subagente con tools. Context fork manda la skill a un subagente que no ve tu conversación. Y lo que vale siempre va en claude punto eme de; lo que se usa a veces, en una skill.

Tres preguntas para comprobar que lo tienes. Una: alguien lanza sin argumentos una skill que tiene argument hint; ¿qué pasa, y qué tendrías que haber escrito para que pregunte? Dos: una skill con context fork y agent Explore devuelve resultados que ignoran una norma del claude punto eme de de la raíz; ¿por qué, y cómo lo arreglas? Tres: un compañero tiene una skill personal con el mismo nombre que una del equipo; ¿a quién afecta?

La práctica. Busca el texto que más veces pegas en el chat de Claude Code y conviértelo en una skill de proyecto, con su description y, si cambia cosas, con disable model invocation. Ponle argument hint y escribe en el cuerpo qué hacer si falta un argumento. Después haz otra que recorra tu código con context fork, y mira qué vuelve a la conversación.

En el siguiente vídeo, el trece, seguimos con Claude Code: cuándo pedirle que planifique antes de tocar nada, y cuándo dejarle ir directo.

</details>

