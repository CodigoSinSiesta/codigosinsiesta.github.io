---
title: "Vídeo 27 · Práctica 2: Claude Code para un equipo"
description: "Dejamos un repositorio listo para que todo el equipo trabaje con Claude Code con las mismas normas: CLAUDE.md del proyecto, reglas por ruta, una skill que trabaja aparte con las herramientas recortadas, un servidor MCP del equipo y otro personal, y tres encargos para ver cuándo compensa el modo plan. Comprobando, pieza a pieza, qué carga, cuándo y para quién."
ruta: "claude-certified-architect"
orden: 27
duracion: "21 min"
video: "27-practica-2-claude-code-para-un-equipo.mp4"
subtitulos: "/subtitulos/claude-certified-architect/27-practica-2-claude-code-para-un-equipo.es.vtt"
---

Dejamos un repositorio listo para que todo el equipo trabaje con Claude Code con las mismas normas: CLAUDE.md del proyecto, reglas por ruta, una skill que trabaja aparte con las herramientas recortadas, un servidor MCP del equipo y otro personal, y tres encargos para ver cuándo compensa el modo plan. Comprobando, pieza a pieza, qué carga, cuándo y para quién.

<p class="guia__nota">Dura 21 min. Los títulos de cada capítulo saltan a ese punto del vídeo.</p>

> **Sobre la demo:** las comprobaciones locales (`comprobar.py`, sin llamar a Claude) se han ejecutado y sus salidas son reales. Lo que pasa dentro de una sesión interactiva se cuenta según la documentación: es lo que se espera, no una sesión grabada. El programa de los encargos con el Agent SDK no se ha ejecutado contra Claude, y las soluciones de los encargos (y sus cifras de tests) las hemos escrito nosotros.

## Resumen por capítulos

### 1 · El mapa de la práctica

<p><button type="button" class="ir-a" data-t="20">▶ Ir a 0:20</button></p>

- **El caso.** Luis entra en el equipo de la tienda, clona el repositorio y abre Claude Code. Quiere que le trabaje igual que a Ana: mismas normas, mismas herramientas, mismos servidores. Y lo suyo (preferencias, pruebas) no debe llegarle a nadie más.
- **Nada nuevo: cada pieza viene de un vídeo anterior.** Normas y reglas, del 11; la skill (instrucciones empaquetadas que se lanzan como un comando) y su subagente (un agente aparte, con su propia conversación y sus herramientas), del 12; los servidores MCP (Model Context Protocol, el estándar para dar herramientas a un agente), del 10; plan o ejecución directa, del 13. Hoy van juntas en un repositorio y, sobre todo, se comprueba que cada una hace lo que dice.
- **Cinco pasos, cada uno con dos mitades (construir y comprobar):**
  1. Las normas del proyecto.
  2. Reglas que solo entran con ciertos ficheros.
  3. Una skill que trabaja aparte, con las herramientas recortadas.
  4. Un servidor MCP del equipo y otro personal.
  5. Tres encargos de distinta dificultad, para ver cuándo compensa planificar.
- **El mapa.** En la raíz, el `CLAUDE.md` del proyecto. En `.claude/`, las reglas, la skill y el subagente. Al lado, `.mcp.json` y la carpeta del servidor. Fuera del árbol, lo que no va a git: la carpeta personal de Ana, la de Luis y la configuración MCP de Luis.
- **Cada fichero dice en su primera línea de dónde viene** y si ha cambiado. Cambian tres cosas (el subagente de la skill, una frase del servidor y el número de tests de un encargo) y hay una pieza nueva, la migración del paso cinco.
- **Una reconciliación:** el vídeo 10 usaba otra rama de la tienda, con todo el código en una carpeta. Aquí su servidor se copia sobre el árbol del 11, con una carpeta por módulo. Las rutas siguen valiendo porque el servidor vive en su propia carpeta; solo se cambió una descripción que nombraba una carpeta de datos de prueba que aquí no existe.
- **La tienda arranca donde la dejó el vídeo 14:** con el cálculo del reembolso de una devolución y la función que escribe euros ya arreglados, con sus tests. Pasan 16 de 16.
- **Dos programas para comprobar:** uno local que no llama a Claude (lee las cabeceras, evalúa los patrones, arranca el servidor y pasa los tests) y otro con el Agent SDK que lanza los encargos sobre una copia de la tienda.
- **Aviso práctico:** estos ficheros son configuración de verdad. Si abres el repositorio del curso con Claude Code y tocas algo de la tienda, sus normas, reglas y skill se cargan en tu sesión. Por eso la tienda vive en una carpeta de la demo y los programas trabajan sobre una copia fuera del repositorio.

### 2 · Paso uno: las normas de todo el equipo

<p><button type="button" class="ir-a" data-t="205">▶ Ir a 3:25</button></p>

- **Construir:** un `CLAUDE.md` del proyecto (el fichero de instrucciones que Claude Code carga al arrancar) con las normas que valen para todos. Es el del vídeo 11, tal cual: importes en céntimos, textos de usted y cada módulo con sus tests al lado. Y dos `@import` (referencias que meten otro fichero en las instrucciones): los comandos del proyecto y el flujo de ramas.
- **El reparto es la mitad del paso.** En el fichero del proyecto solo va lo que vale para cualquier cambio. Cómo se escribe un test va en una regla (paso dos). Lo que solo importa a devoluciones o a tickets va en el `CLAUDE.md` de su carpeta, que entra cuando Claude toca un fichero de allí.
- **Lo que no va a git:**

| Fichero | De quién | Qué lleva |
|---|---|---|
| `~/.claude/CLAUDE.md` | Ana | Sus preferencias |
| `CLAUDE.local.md` (fuera por `.gitignore`) | Ana | La dirección de su tienda de pruebas |
| `~/.claude/CLAUDE.md` | Luis | Pasos numerados y que le diga qué ficheros va a tocar antes de cambiarlos |

- **Comprobar: ¿le llega a Luis lo mismo que a Ana?** Lo del proyecto (el `CLAUDE.md` con sus dos imports y la regla de estilo) es igual en las dos sesiones, porque viene del repositorio. Lo personal es distinto en cada una.
- **Los ficheros se suman, no se pisan.** Claude Code junta todos los que encuentra, de lo más general a lo más concreto, y ninguno sustituye a otro. Por eso las preferencias de Luis no deben contradecir una norma del equipo: si dos instrucciones chocan, la documentación avisa de que Claude puede quedarse con cualquiera.
- **En la sesión de Luis** (lo que se espera): `/context all` enseña, bajo «Memory files», los ficheros de instrucciones cargados al arrancar: el `CLAUDE.md` del proyecto y su fichero de usuario. Ni el local de Ana ni sus preferencias. `/memory` lista los ficheros de memoria de usuario y de proyecto, también los que aún no existen, y te deja abrirlos. Si una norma que Ana da por hecha no está en ningún fichero de esa lista, a Luis no le llega: es el fallo del vídeo 11, comprobado antes de que pase.
- **En local**, `comprobar.py` mira que cada `@import` apunta a un fichero que existe (los seis de los tres `CLAUDE.md`) y que `.gitignore` deja fuera el fichero local. Lo que no puede mirar es qué carga Claude Code: eso solo se ve en la sesión.

### 3 · Paso dos: reglas que entran por ruta

<p><button type="button" class="ir-a" data-t="357">▶ Ir a 5:57</button></p>

- **Construir:** reglas en `.claude/rules/` con patrones de ruta (`paths`) en la cabecera. Las tres son del vídeo 11: la de estilo no tiene cabecera y carga siempre; la de envío lleva el patrón de su carpeta (regla de un módulo); la de tests, el de todos los ficheros de test, estén donde estén.
- **Cuándo entran:** no al abrir la sesión. Una regla con `paths` se carga cuando Claude lee, escribe o edita un fichero que coincide, o lo mira desde la terminal con un comando que cuenta como lectura. El patrón se cuenta desde la carpeta que contiene el `.claude/` de la regla, aquí la raíz de la tienda.
- **Comprobación local** (salida real): de los 13 ficheros de código, la regla de envío coincide con 3 (el código del envío, su test y las tarifas), la de tests con los 7 ficheros de test, y 4 no hacen entrar ninguna (carrito, devoluciones, reembolso y ticket).
- **Esa tabla es orientativa:** dice qué patrones coinciden con el glob de Python, no qué carga Claude Code. Pero pilla los errores tontos: un patrón que no llega a la carpeta que creías o una cabecera mal escrita. Ese segundo es silencioso: si el YAML no se puede leer, Claude Code ignora la cabecera y carga la regla como si no tuviera `paths`, es decir, siempre.
- **Comprobación en la sesión** (lo que se espera): Luis pide leer el código del envío y entra la regla de envío; luego su test y entran envío y tests; luego el carrito y no entra ninguna. Para dejarlo registrado está el hook (código que Claude Code ejecuta cuando ocurre un evento) del vídeo 11, `InstructionsLoaded`, que apunta cada fichero de instrucciones que se carga y por qué (`load_reason`).
- **La ventaja de una regla por tipo de fichero** se ve en el paso cinco: la migración crea un test en una carpeta nueva y la regla de tests lo cubre sin tocarla. Una regla que sigue la convención, y no el árbol, vale también para el módulo de mañana.

### 4 · Paso tres: una skill que trabaja aparte

<p><button type="button" class="ir-a" data-t="490">▶ Ir a 8:10</button></p>

- **Construir:** una skill de proyecto, `/mapa-importes`, en `.claude/skills/`, que corre en un contexto aparte y con las herramientas acotadas. Es la del vídeo 12: recorre la tienda y devuelve una tabla con cada sitio donde se calcula, guarda o enseña un importe. Con `context: fork` no corre en la conversación, sino en un subagente nuevo.
- **El cambio:** en el vídeo 12 ese subagente era Explore; aquí es uno propio, `lector-tienda`, también del 12. El motivo es la segunda mitad del paso.
- **`allowed-tools` no restringe.** A noviembre de 2026, ese campo de la skill preaprueba las herramientas que lista durante el turno en que se lanza; no quita las demás.
- **Lo que sí recorta es el subagente.** El campo `agent` de la skill elige su entorno: modelo, herramientas y permisos. `lector-tienda` tiene `tools: Read, Grep, Glob`, una lista de permitidas: lo que no está, no lo tiene. Ni editar ni la terminal. Esa restricción la aplica Claude Code; no depende de que el modelo obedezca.
- **Segundo efecto del cambio:** Explore arranca sin tus `CLAUDE.md`, pero un subagente propio, según la documentación, carga todos los niveles que carga la conversación principal, también las reglas. La norma de los céntimos le llega sola; aun así va escrita en la skill, que es corta y la protege si alguien vuelve a Explore.
- **El resto no cambia.** El subagente no ve la conversación, así que la skill se entiende sola: qué recorrer, cuál es la norma y qué devolver. Por defecto corre en segundo plano y su resultado llega al terminar; con `background: false` la sesión lo espera. Desde el Agent SDK lo espera siempre.
- **Comprobación local:** `comprobar.py` lee el frontmatter (la cabecera YAML entre `---`) de la skill y del subagente y mira que solo usan campos de las tablas de la documentación, que el campo `agent` corresponde a un subagente de `.claude/agents/` y que su lista de herramientas no trae ni la terminal ni editar. Un campo mal escrito no da error: Claude Code lo ignora.
- **Comprobación en la sesión** (lo que se espera): Luis escribe `/mapa-importes src`; en su conversación aparece la llamada a la skill y, al terminar, la tabla. Las lecturas se quedan en el contexto del subagente. El programa de los encargos hace lo mismo desde el SDK y cuenta qué herramientas usa la conversación principal: debería ser la skill, sin lecturas.
- **La tabla es la entrada del paso cinco:** dice dónde se suman líneas y dónde se escriben euros. Para eso sirve una skill así: trae el resumen sin traer todo lo que leyó.

### 5 · Paso cuatro: el servidor del equipo y el tuyo

<p><button type="button" class="ir-a" data-t="669">▶ Ir a 11:09</button></p>

- **Construir:** un servidor MCP del equipo, con la credencial en una variable de entorno, y otro personal de pruebas. Los dos disponibles a la vez. Es el servidor del vídeo 10, con dos herramientas: buscar los pedidos de un cliente y buscar un pedido por número.
- **El del equipo va en `.mcp.json`, en la raíz, que va a git.** Lleva el comando, el fichero del servidor y, en sus variables de entorno, `TIENDA_TOKEN`, pero no su valor: la referencia `${TIENDA_TOKEN}`. En el repositorio queda la referencia; el valor lo pone cada persona en su máquina.
- **El personal, en el alcance local.** La guía de la certificación dice que lo personal o experimental va en la configuración de usuario. A noviembre de 2026 la documentación habla de tres alcances:

| Alcance | Para quién | Dónde se guarda |
|---|---|---|
| `project` | Todo el equipo | `.mcp.json` del repositorio |
| `local` (por defecto en `claude mcp add`, sin `--scope`) | Solo tú, solo en este proyecto | `~/.claude.json`, dentro de la entrada del proyecto |
| `user` (`--scope user`) | Solo tú, en todos tus proyectos | `~/.claude.json` |

- **Lo de Luis va en local, y con otro nombre (`tienda-pruebas`).** Si se llamara `tienda`, en su máquina taparía al del equipo: gana la definición local entera, sin mezclarse con la otra.
- **Comprobación local de la credencial:** `comprobar.py` exige que en `env` y `headers` de `.mcp.json` solo haya referencias, nunca un valor escrito, y busca el token de pruebas de Luis en todos los ficheros de la tienda: no está en ninguno.
- **Después arranca los dos servidores** como los arrancaría Claude Code: el del equipo, con el comando, los argumentos y las variables de `.mcp.json`, desde la raíz de la tienda (así se comprueba que la ruta del vídeo 10 sigue valiendo); el de Luis, con su configuración. Los dos dan las mismas dos herramientas; Marta Ruiz tiene dos pedidos en el del equipo y ninguno en el de pruebas.
- **En la sesión** (lo que se espera): la primera vez que Luis abre Claude Code en el repositorio, le pide aprobación para el servidor de `.mcp.json`; en una sesión interactiva, un servidor del proyecto no se usa sin preguntar. Aprobado, `/mcp` enseña los dos, cada uno con su número de herramientas.
- **Si falta `TIENDA_TOKEN` en el entorno**, el servidor se carga igual, con el texto de la referencia sin sustituir, y Claude Code avisa en `claude mcp list` y en `/mcp`. Nuestro servidor trata ese texto como un token que falta y devuelve un error que dice qué hacer. Mira esa lista después de clonar.
- **Matiz sobre «a la vez».** La guía de la certificación dice que las herramientas de todos los servidores se descubren al conectar. A noviembre de 2026, con *tool search* activo por defecto, las herramientas MCP quedan diferidas: Claude las busca cuando las necesita. Están disponibles a la vez, en el mismo catálogo, pero no cargadas desde el principio.
- **Desde el Agent SDK no hay pregunta:** con la fuente de ajustes del proyecto activa (`setting_sources=["project"]`), el servidor de `.mcp.json` se carga sin aprobación. El programa de los encargos le pasa un Python con el paquete MCP y un token de prueba, enseña los servidores del mensaje de inicio (con su estado y su origen, `"project"`) y pregunta por los pedidos de Marta Ruiz.

### 6 · Paso cinco: tres encargos, tres modos

<p><button type="button" class="ir-a" data-t="891">▶ Ir a 14:51</button></p>

- **Construir:** tres encargos de distinta dificultad para probar el modo plan frente a la ejecución directa. El criterio es el del vídeo 13, con dos preguntas: ¿cuántos sitios toca el cambio? ¿Hay más de una forma razonable de hacerlo?
- **Qué hace el modo plan** (es fácil pensar que no ejecuta nada): Claude lee, busca y ejecuta comandos para explorar; lo que no hace es editar el código hasta que apruebas el plan. Si necesita investigar, lo manda a un subagente de solo lectura llamado Plan, no a Explore (vídeo 13).

| Encargo | Sitios | Formas razonables | Qué aporta el plan |
|---|---|---|---|
| 1 · Arreglo: `calcularEnvio` acepta un total negativo | Un fichero, nombrado | Una: el comportamiento está escrito | Nada. Nuestra solución es una línea y un test: pasan 17 de 17. El programa lo lanza en `acceptEdits` y solo deja ejecutar los tests |
| 2 · Migración a un módulo común de importes (nuevo en la práctica) | Varios | Una: el encargo lo fija todo | El alcance: la lista de sitios, que se revisa en un minuto |
| 3 · Función nueva: devoluciones parciales | Varios | Dos diseños válidos | Mucho: hay una decisión que solo puede tomar una persona |

- **La migración sale de la tabla de `/mapa-importes`.** Hoy el carrito suma precio por unidades, el reembolso hace la misma suma por su lado y la función que escribe euros vive en los tickets. El equipo quiere un módulo común con dos funciones, `sumarLineas` y `formatoEuros`; que nadie más multiplique ni escriba euros; que los tests se muevan con la función; y que no cambie ningún comportamiento.
- **El plan que esperamos para la migración** toca ocho ficheros en cinco carpetas, y uno no es código: la norma de los importes, que dice dónde vive la función de los euros. Si nadie la cambia, la norma sigue mandando a Claude al sitio viejo. Aprobado y ejecutado, con nuestra solución pasan 18 de 18 (los 17 de antes, repartidos, y uno nuevo de la suma), y el programa comprueba que fuera del módulo nuevo nadie multiplica precio ni define la función de los euros. Antes lo hacían tres ficheros.
- **La función nueva:** anotar el reembolso en el pedido y escribirlo en el ticket (el importe ya lo calcula la función del vídeo 14). Dos diseños: un movimiento nuevo en el pedido o un registro aparte de reembolsos. El encargo pide compararlos, elegir y dejar abierto lo que no se resuelva leyendo el código. El plan que esperamos elige el movimiento nuevo, porque lo pide el `CLAUDE.md` de devoluciones, y deja abierta la pregunta del envío. Ana la contesta en el plan antes de aprobarlo: no se devuelve, salvo producto defectuoso.
- **Aprobar el plan.** En una sesión, el menú de aprobación y `Ctrl+G` para editar el plan (vídeo 13). En el programa de los encargos, migración y función nueva se planifican en modo plan: el plan llega en la entrada de la herramienta `ExitPlanMode`, se guarda, se comprueba que trae sus secciones y se ejecuta en una sesión nueva, en `acceptEdits`. Al de la función nueva se le añade la respuesta de Ana.
- **Ojo con las cifras:** nuestra solución de la función nueva son dos funciones con sus tests y pasan 22 de 22. Son las cifras de nuestras soluciones (17, 18 y 22). Lo que haga Claude con cada encargo es lo que se espera, y puede escribir otros tests.
- **El plan empieza a valer lo que cuesta** cuando equivocarse al ejecutar sale más caro que una ronda de revisión.
- **Si lo que sale no es lo que querías, no repitas el encargo igual:** refínalo con lo del vídeo 14 (un ejemplo de entrada y salida, los tests primero o una entrevista antes de empezar). Llevar todo esto a la integración continua es el vídeo 15.

### 7 · Repaso y práctica

<p><button type="button" class="ir-a" data-t="1189">▶ Ir a 19:49</button></p>

- **Cuatro ideas:**
  - Lo del equipo va en el repositorio y lo de cada uno, fuera: los ficheros se suman, no se pisan.
  - Las reglas con `paths` y la skill aparte solo cuentan si las compruebas: un patrón o un campo mal escrito falla en silencio.
  - `allowed-tools` preaprueba; lo que recorta herramientas es un subagente con su lista.
  - El plan aporta en proporción a lo que hay que decidir.
- **Tres preguntas para comprobar que lo tienes:**
  1. Una compañera dice que Claude no le aplica la regla de tests en un módulo que acaba de crear. ¿Qué miras primero?
  2. Quieres que una skill que recorre el código no pueda editar nada. ¿Qué pones en su cabecera y qué no basta?
  3. Un compañero prueba un servidor MCP solo en este repositorio, con su token. ¿En qué alcance va y dónde queda el token?
- **Práctica:** en un repositorio tuyo, monta los cinco pasos: un `CLAUDE.md` con tres normas, dos reglas con `paths`, una skill con `context: fork` y un subagente de solo lectura, un servidor MCP con su token por variable y otro tuyo en alcance local. Escribe un programa que compruebe cada pieza sin llamar a Claude. Lanza tres encargos de dificultad creciente y apunta en cuál te sirvió el plan.
- **Próximo vídeo:** la tercera práctica, la extracción de datos de los tickets de la tienda, de punta a punta.

## Código y comandos

Los ficheros de configuración de la tienda, para copiarlos.

### Las normas del proyecto (CLAUDE.md)

Tres normas que valen para cualquier cambio y dos imports; lo de un módulo va en una regla o en el `CLAUDE.md` de su carpeta.

```markdown
# Tienda

Tienda de juguete del curso: carrito, envío, devoluciones y tickets.
Las normas de este fichero valen solo dentro de esta carpeta.

## Normas de todo el proyecto

- Los importes van en céntimos, como enteros. Nunca decimales.
- Los textos que ve el cliente, en español y de usted.
- Cada módulo de `src/` tiene sus tests al lado, en un `.test.js`.

## Cómo trabajamos

- Comandos disponibles: @package.json
- Ramas y commits: @docs/flujo-git.md
```

### Dos reglas por ruta (.claude/rules/)

`envio.md`, la regla de un módulo:

```markdown
---
paths:
  - "src/envio/**/*.js"
---

# Envío

- Las tarifas están en `src/envio/tarifas.js`. No se escriben importes sueltos.
- El envío es gratis desde 5000 céntimos de compra.
- Canarias, Ceuta y Melilla tienen tarifa propia: no des por hecha la península.
```

`tests.md`, la regla de todos los ficheros de test, estén donde estén:

```markdown
---
paths:
  - "**/*.test.js"
---

# Tests

- Se escriben con `node:test` y `node:assert/strict`. Sin librerías externas.
- El nombre del test dice el caso en español: «envío gratis desde 50 euros».
- Los importes de los tests, en céntimos, igual que en el código.
```

### La skill y su subagente de solo lectura

`.claude/skills/mapa-importes/SKILL.md`:

```markdown
---
description: "Resume dónde se calculan, guardan o enseñan importes en la tienda de juguete."
argument-hint: "[carpeta]"
context: fork
agent: lector-tienda
---

Recorre el código de la tienda de juguete ($ARGUMENTS si te dan una carpeta;
si no, todo `src/`) y localiza cada sitio donde se calcula, guarda o enseña un importe.

Norma de la tienda: un importe es un entero de céntimos (6,11 € se guarda como 611).
Nunca decimales.

Devuelve solo una tabla, con una fila por sitio y como mucho veinte filas:
fichero, función, qué hace con el importe y si cumple la norma.
Debajo, una línea con los sitios que no la cumplen. Nada más.
```

`.claude/agents/lector-tienda.md`:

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

- `context: fork` y `agent: lector-tienda`: la skill corre en ese subagente, cuya lista `tools` es la que de verdad recorta las herramientas.

### El servidor del equipo (.mcp.json), sin credenciales

```json
{
  "mcpServers": {
    "tienda": {
      "type": "stdio",
      "command": "${TIENDA_PYTHON:-python3}",
      "args": ["mcp/servidor_tienda.py"],
      "env": { "TIENDA_TOKEN": "${TIENDA_TOKEN}" }
    }
  }
}
```

Y la comprobación de que en `env` y `headers` solo hay referencias:

```python
def sin_credenciales(mcp):
    """En env y headers solo puede haber referencias ${VAR}, nunca un valor escrito."""
    malos = []
    for nombre, servidor in mcp["mcpServers"].items():
        for campo in ("env", "headers"):
            for clave, valor in servidor.get(campo, {}).items():
                if not re.fullmatch(r"\$\{[A-Z_]+\}", valor):
                    malos.append(f"{nombre}.{campo}.{clave}")
    return malos
```

### El servidor personal de Luis, en alcance local (esquema, sin ejecutar)

```bash
# Local (el alcance por defecto, sin --scope): solo en este proyecto y solo para él.
claude mcp add --env TIENDA_DATOS=pruebas TIENDA_TOKEN=token-de-pruebas-de-luis \
  --transport stdio tienda-pruebas -- python3 /ruta/a/tienda/mcp/servidor_tienda.py

# Ver lo que hay y en qué estado; dentro de una sesión, /mcp.
claude mcp list
claude mcp get tienda-pruebas
```

Con `--scope user` estaría en todos sus proyectos. El token es de pruebas y queda en su `~/.claude.json`, no en el repositorio.

### El encargo de la migración: el camino ya está decidido

```text
El camino ya está decidido; no hay diseño que elegir:
- Módulo nuevo `src/importes/importes.js` con dos funciones: `sumarLineas(lineas)`, que suma
  `precio * unidades` de una lista de líneas, y `formatoEuros(centimos)`, movida tal cual.
- Fuera de ese módulo nadie multiplica precio por unidades ni escribe euros:
  lo importan de ahí.
- Los tests de `formatoEuros` se mueven con ella a `src/importes/importes.test.js`, sin
  cambiarlos, y se añade uno de `sumarLineas`. `ticket.js` deja de exportar `formatoEuros`.
- No cambia ningún comportamiento.
```

Un solo camino pero muchos sitios: el plan aporta el alcance, no una elección.

## Fuentes

- Claude Code, [Memory](https://code.claude.com/docs/en/memory): dónde poner cada `CLAUDE.md`, cómo se cargan, reglas por ruta y `/memory`.
- Claude Code, [Skills](https://code.claude.com/docs/en/skills): campos del frontmatter, `allowed-tools` y skills que corren en un subagente.
- Claude Code, [Subagents](https://code.claude.com/docs/en/sub-agents): subagentes integrados, el campo `tools` y qué cargan al arrancar.
- Claude Code, [MCP](https://code.claude.com/docs/en/mcp): servidores stdio, alcances, precedencia, variables en `.mcp.json` y *tool search*.
- Claude Code, [Permission modes](https://code.claude.com/docs/en/permission-modes): el modo plan y cómo aprobar un plan.
- Claude Code, [Hooks](https://code.claude.com/docs/en/hooks): el evento `InstructionsLoaded`.
- Agent SDK, [Slash commands](https://code.claude.com/docs/en/agent-sdk/slash-commands), [MCP](https://code.claude.com/docs/en/agent-sdk/mcp) y [Python](https://code.claude.com/docs/en/agent-sdk/python): skills desde el SDK, servidores de `.mcp.json` y la herramienta `ExitPlanMode`.
- Vídeos relacionados del curso: 10 (servidores MCP), 11 (`CLAUDE.md` y reglas), 12 (skills y subagentes), 13 (plan o ejecución directa), 14 (refinar encargos) y 15 (integración continua).

## Transcripción

<details>
<summary>Ver la transcripción de la locución</summary>

Texto de la locución tal como se dice en el vídeo (los nombres de fichero y de campo se leen en voz alta: «punto md» es <code>.md</code>).

**1 · El mapa de la práctica**

Luis acaba de entrar en el equipo de la tienda. Clona el repositorio, abre Claude Code y quiere que le trabaje igual que a Ana: con las mismas normas, las mismas herramientas y los mismos servidores. Y que lo suyo, sus preferencias y sus pruebas, no le llegue a nadie más. Esa es la práctica de hoy: dejar un repositorio listo para un equipo.

No hay nada nuevo. Cada pieza la construimos en un vídeo anterior: las normas y las reglas en el once, la skill en el doce, los servidores eme ce pe en el diez, y el plan frente a la ejecución directa en el trece. Hoy las juntamos en un solo repositorio y, sobre todo, comprobamos que cada una hace lo que dice.

El ejercicio tiene cinco pasos, y cada uno tiene dos mitades: construir y comprobar. Uno, las normas del proyecto. Dos, las reglas que solo entran con ciertos ficheros. Tres, una skill que trabaja aparte, con las herramientas recortadas. Cuatro, un servidor eme ce pe del equipo y otro personal. Y cinco, tres encargos de distinta dificultad, para ver cuándo compensa planificar.

Este es el mapa. En la raíz, el claude punto eme de del proyecto y sus normas, del vídeo once. En la carpeta punto claude, las reglas, también del once, y la skill y el subagente, del doce. Al lado, punto eme ce pe punto json y la carpeta del servidor, del diez. Y fuera del árbol, lo que no va a git: la carpeta personal de Ana, la de Luis y la configuración eme ce pe de Luis.

Cada fichero está copiado de la demo de su vídeo, sin tocar el original, y lleva en su primera línea de dónde viene y si ha cambiado algo. Han cambiado tres cosas, que veremos en su paso: el subagente de la skill, una frase del servidor y el número de tests de un encargo. Y hay una pieza nueva, la migración del paso cinco.

Hay que reconciliar una cosa. El vídeo diez usaba otra rama de la tienda, con todo el código en una sola carpeta. Aquí su servidor se copia sobre el árbol del vídeo once, que tiene una carpeta por módulo. Las rutas siguen valiendo, porque el servidor vive en su propia carpeta, en la raíz. Solo una descripción nombraba una carpeta de datos de prueba que aquí no existe, y la hemos cambiado.

Y la tienda arranca donde la dejó el vídeo catorce: con el cálculo del reembolso de una devolución y la función que escribe euros ya arreglados, cada uno con sus tests. En total, dieciséis tests, y pasan todos.

Para comprobar hay dos programas. Uno es local y no llama a Claude: lee las cabeceras, evalúa los patrones, arranca el servidor y pasa los tests. El otro usa el Agent SDK y lanza los encargos sobre una copia de la tienda. Lo que pasa dentro de una sesión interactiva lo contamos según la documentación: es lo que se espera, no una sesión grabada.

Y un aviso práctico antes de empezar. Estos ficheros son configuración de verdad. Si abres el repositorio del curso con Claude Code y tocas algo de la tienda, sus normas, sus reglas y su skill se cargan en tu sesión. Por eso la tienda vive en una carpeta de la demo, y los dos programas trabajan sobre una copia fuera del repositorio.

**2 · Paso uno: las normas de todo el equipo**

Paso uno: un claude punto eme de del proyecto con las normas de código y de tests que valen para todos. Es el del vídeo once, tal cual. Tres normas: los importes en céntimos, los textos de usted y cada módulo con sus tests al lado. Y dos arroba import, uno para los comandos del proyecto y otro para el flujo de ramas.

Fíjate en el reparto, porque es la mitad del paso. En el fichero del proyecto solo va lo que vale para cualquier cambio. Cómo se escribe un test va en una regla, que vemos en el paso dos. Y lo que solo importa a devoluciones o a tickets va en el claude punto eme de de su carpeta, que entra cuando Claude toca un fichero de allí.

Ahora, lo que no va a git. Ana tiene su claude punto eme de de usuario, con sus preferencias, y su claude punto local punto eme de, con la dirección de su tienda de pruebas, que el gitignore deja fuera. Luis tiene el suyo de usuario, con otras preferencias: los pasos numerados, y que Claude le diga qué ficheros va a tocar antes de cambiarlos.

La comprobación de este paso es una pregunta: ¿le llega a Luis lo mismo que a Ana? Pon las dos sesiones lado a lado. Arriba, lo del proyecto: el claude punto eme de con sus dos imports y la regla de estilo. Es igual en las dos columnas, porque viene del repositorio. Abajo, lo personal, y ahí cada columna es distinta.

Los ficheros no se pisan: se suman. Claude Code junta todos los que encuentra, de lo más general a lo más concreto, y ninguno sustituye a otro. Por eso las preferencias de Luis no deben contradecir una norma del equipo: si dos instrucciones chocan, la documentación avisa de que Claude puede quedarse con cualquiera de las dos.

¿Cómo lo ve Luis en su sesión? Con el comando context, seguido de la palabra all. Bajo el título Memory files salen los ficheros de instrucciones que se han cargado al arrancar. Lo que se espera en la suya: el claude punto eme de del proyecto y su fichero de usuario. Ni el fichero local de Ana ni sus preferencias, que están en otra máquina.

Y el comando memory lista los ficheros de memoria de usuario y de proyecto, también los que todavía no existen, y te deja abrirlos para editarlos. Si una norma que Ana da por hecha no está en ningún fichero de la lista de Luis, a Luis no le llega. Es justo el fallo del vídeo once, ahora comprobado antes de que pase.

La parte local la hace el programa de comprobación. Mira que cada arroba import apunta a un fichero que existe, los seis de los tres claude punto eme de, y que el gitignore deja fuera el fichero local. Lo que no puede mirar es qué carga Claude Code: eso solo se ve en la sesión.

**3 · Paso dos: reglas que entran por ruta**

Paso dos: reglas en la carpeta rules, dentro de punto claude, con patrones de ruta en la cabecera, para distintas zonas del código. Las tres son del vídeo once. La de estilo no tiene cabecera y carga siempre. La de envío lleva el patrón de su carpeta: es la regla de un módulo. Y la de tests lleva el patrón de todos los ficheros de test, estén donde estén.

Recuerda cuándo entran. No al abrir la sesión: una regla con paths se carga cuando Claude lee, escribe o edita un fichero que coincide, o cuando lo mira desde la terminal con un comando que cuenta como lectura. Y el patrón se cuenta desde la carpeta que contiene el punto claude de la regla, que aquí es la raíz de la tienda.

Primera comprobación, en local. El programa recorre los ficheros de código de la tienda, trece en total, y evalúa cada patrón contra cada uno. La regla de envío coincide con tres: el código del envío, su test y las tarifas. La de tests, con los siete ficheros de test. Y cuatro no hacen entrar ninguna: el carrito, las devoluciones, el reembolso y el ticket.

Esa tabla no dice qué carga Claude Code: dice qué patrones coinciden, con el glob de Python, y es orientativa. Pero pilla los errores tontos: un patrón que no llega a la carpeta que creías, o una cabecera mal escrita. Ese segundo error es silencioso: si el YAML no se puede leer, Claude Code ignora la cabecera y carga la regla como si no tuviera paths. O sea, siempre.

Segunda comprobación, en la sesión. Luis le pide a Claude que lea el código del envío: entra la regla de envío. Después, su test: entran las dos, envío y tests. Y el carrito: ninguna de las dos. Es lo que se espera según la documentación. Para dejarlo registrado está el hook del vídeo once, instructions loaded, que apunta cada fichero de instrucciones que se carga y por qué.

Y la ventaja de una regla por tipo de fichero se ve en el paso cinco. La migración crea un test nuevo, en una carpeta nueva. La regla de tests lo cubre sin tocarla, y el programa lo comprueba después de aplicar nuestra solución. Una regla que sigue la convención, y no el árbol, vale también para el módulo de mañana.

**4 · Paso tres: una skill que trabaja aparte**

Paso tres: una skill de proyecto, en la carpeta skills dentro de punto claude, que corre en un contexto aparte y con las herramientas acotadas. Es mapa importes, del vídeo doce: recorre la tienda y devuelve una tabla con cada sitio donde se calcula, se guarda o se enseña un importe. Con context fork, la skill no corre en la conversación, sino en un subagente nuevo.

En el vídeo doce, ese subagente era Explore. En la práctica lo cambiamos por uno propio, lector tienda, también del doce. El motivo es la segunda mitad del paso: las herramientas acotadas. Y aquí vuelve la diferencia entre la guía y la documentación. A noviembre de dos mil veintiséis, allowed tools no restringe: preaprueba las herramientas que lista, durante el turno en que se lanza la skill.

Lo que sí recorta es el subagente. El campo agent de la skill elige su entorno: el modelo, las herramientas y los permisos. Lector tienda tiene un campo tools con tres: leer, buscar texto y buscar ficheros. Es una lista de permitidas: lo que no está, el subagente no lo tiene. Ni editar ni la terminal. Esa restricción la aplica Claude Code, no depende de que el modelo obedezca.

El cambio tiene un segundo efecto. Explore arranca sin tus claude punto eme de. Un subagente propio no: según la documentación, carga todos los niveles que carga la conversación principal, también las reglas del proyecto. Así que a lector tienda la norma de los céntimos le llega sola. La dejamos escrita también dentro de la skill: es corta y la protege si alguien vuelve a Explore.

El resto no cambia. El subagente no ve la conversación, así que la skill tiene que entenderse sola, y lo hace: dice qué recorrer, cuál es la norma y qué devolver. Por defecto corre en segundo plano y su resultado llega cuando termina; con background a false, la sesión lo espera. Y desde el Agent SDK lo espera siempre.

Comprobación local. El programa lee el frontmatter de la skill y el del subagente, y mira tres cosas: que solo usan campos de las tablas de la documentación, que el nombre del campo agent corresponde a un subagente de la carpeta agents, y que su lista de herramientas no trae ni la terminal ni editar. Un campo mal escrito no da error: Claude Code lo ignora. Por eso merece la pena mirarlo.

Comprobación en la sesión. Luis escribe barra mapa importes y la carpeta src. Lo que se espera: en su conversación aparece la llamada a la skill y, al terminar, la tabla. Las lecturas de los ficheros se quedan en el contexto del subagente. El programa de los encargos hace lo mismo desde el SDK, y cuenta qué herramientas usa la conversación principal: debería ser la skill, sin lecturas.

Esa tabla no es un adorno: es la entrada del paso cinco. Dice dónde se suman líneas y dónde se escriben euros, y la migración sale de ahí. Para eso sirve una skill así: trae el resumen a la conversación sin traer todo lo que leyó para hacerlo.

**5 · Paso cuatro: el servidor del equipo y el tuyo**

Paso cuatro: un servidor eme ce pe del equipo, con la credencial sacada de una variable de entorno, y otro personal, de pruebas. Y comprobar que los dos están disponibles a la vez. Las piezas son del vídeo diez: el servidor de la tienda, con dos herramientas, una que busca los pedidos de un cliente y otra que busca un pedido por su número.

El del equipo va en punto eme ce pe punto json, en la raíz, que va a git. Lleva el comando, el fichero del servidor y, entre sus variables de entorno, tienda token. Pero no su valor: la referencia a la variable, entre llaves, con el dólar delante. En el repositorio queda la referencia; el valor lo pone cada persona en su máquina.

El personal es la copia de pruebas de Luis. La guía dice que lo personal o experimental va en la configuración de usuario. A noviembre de dos mil veintiséis, la documentación habla de tres alcances. Lo de Luis, que es solo para este proyecto, va en el alcance local, el que se usa con claude eme ce pe add sin la opción scope. Con scope user, sería para todos sus proyectos.

El alcance local y el de usuario se guardan en el mismo fichero: punto claude punto json, en la carpeta personal de Luis. El local, dentro de la entrada de este proyecto. Y le ha puesto otro nombre, tienda pruebas. Si se llamara tienda, en su máquina taparía al del equipo, porque gana la definición local, entera, sin mezclarse con la otra.

Comprobación local, primero de la credencial. El programa lee punto eme ce pe punto json y exige que en las variables de entorno y en las cabeceras solo haya referencias, nunca un valor escrito. Y busca el token de pruebas de Luis en todos los ficheros de la tienda: no está en ninguno. La credencial no entra en el repositorio.

Después arranca los dos servidores como los arrancaría Claude Code. El del equipo, con el comando, los argumentos y las variables de punto eme ce pe punto json, desde la raíz de la tienda; así se comprueba que la ruta del vídeo diez sigue valiendo. El de Luis, con su configuración. Los dos dan las mismas dos herramientas. Marta Ruiz tiene dos pedidos en el del equipo y ninguno en el de pruebas.

Comprobación en la sesión. La primera vez que Luis abre Claude Code en el repositorio, le pide aprobación para el servidor de punto eme ce pe punto json: en una sesión interactiva, un servidor del proyecto no se usa sin preguntar. Cuando lo aprueba, el comando eme ce pe enseña los dos, el del equipo y el suyo, cada uno con su número de herramientas.

¿Y si a Luis le falta tienda token en su entorno? El servidor se carga igual, con el texto de la referencia sin sustituir, y Claude Code avisa en la lista de servidores y en el comando eme ce pe. Nuestro servidor trata ese texto como un token que falta, y devuelve un error que dice qué hacer. Mira esa lista después de clonar.

Y un matiz sobre lo de a la vez. La guía dice que las herramientas de todos los servidores se descubren al conectar. A noviembre de dos mil veintiséis, con tool search, que está activo por defecto, las herramientas eme ce pe quedan diferidas: Claude las busca cuando las necesita. Las de los dos servidores están disponibles a la vez, en el mismo catálogo. Lo que no están es cargadas desde el principio.

Desde el Agent SDK no hay pregunta: con la fuente de ajustes del proyecto activa, el servidor de punto eme ce pe punto json se carga sin aprobación. El programa de los encargos le pasa un Python con el paquete eme ce pe y un token de prueba, enseña los servidores que trae el mensaje de inicio, con su estado y de dónde viene cada uno, y pregunta por los pedidos de Marta Ruiz.

**6 · Paso cinco: tres encargos, tres modos**

Paso cinco: probar el modo plan frente a la ejecución directa con tres encargos de distinta dificultad. Un arreglo en un solo fichero, una migración que toca varios y una función nueva con más de un diseño válido. El criterio es el del vídeo trece, con dos preguntas: ¿cuántos sitios toca el cambio? ¿Y hay más de una forma razonable de hacerlo?

Antes, qué hace el modo plan, porque es fácil pensar que no ejecuta nada. Claude lee, busca y ejecuta comandos para explorar; lo que no hace es editar el código hasta que apruebas el plan. Y si necesita investigar, lo manda a un subagente de solo lectura que se llama Plan, no a Explore. Lo vimos con calma en el vídeo trece.

Encargo uno, el directo. Es el del vídeo trece: la función que calcula el envío acepta un total negativo, y tiene que rechazarlo. Lleva el fichero, el síntoma y qué es arreglado: un test nuevo que falle primero, y que sigan pasando los dieciséis de antes. Ese número es lo único que cambia en la copia, porque la tienda de la práctica tiene más tests que la del trece.

Aquí el plan sobra. No hay nada que explorar, porque el fichero está nombrado. No hay nada que decidir, porque el comportamiento está escrito. Y deshacerlo cuesta poco. Nuestra solución es una línea y un test, y pasan diecisiete de diecisiete. El programa de los encargos lo lanza en modo accept edits, y solo le deja ejecutar los tests.

Encargo dos, la migración. Es nuevo en la práctica, y sale de la tabla de mapa importes. Hoy cada módulo hace sus cuentas: el carrito suma precio por unidades, el reembolso hace la misma suma por su lado, y la función que escribe euros vive en los tickets. El equipo quiere un solo sitio para todo eso: un módulo común de importes.

Lo importante es que no hay diseño que elegir. El encargo lo fija todo: el módulo, sus dos funciones, sumar líneas y formato euros, que nadie más multiplique ni escriba euros, que los tests se muevan con la función y que no cambie ningún comportamiento. Un solo camino. Por la segunda pregunta, iría directo. Por la primera, toca varios sitios.

Aquí el plan aporta otra cosa: no una elección, sino el alcance. En modo plan, Claude busca cada sitio antes de tocar nada, y tú revisas la lista en un minuto. El plan que esperamos toca ocho ficheros en cinco carpetas. Y uno no es código: la norma de los importes, que dice dónde vive la función de los euros. Si nadie la cambia, la norma sigue mandando a Claude al sitio viejo.

Revisado el alcance, se aprueba y se ejecuta. Con nuestra solución pasan dieciocho de dieciocho: los diecisiete de antes, ahora repartidos, y uno nuevo de la suma. Y el programa comprueba la regla del encargo: fuera del módulo nuevo, ningún fichero multiplica precio ni define la función de los euros. Antes lo hacían tres.

Encargo tres, la función nueva. Es el del vídeo trece: devoluciones parciales. El importe ya lo calcula la función del vídeo catorce; falta anotar el reembolso en el pedido y escribirlo en el ticket. Hay dos diseños razonables: un movimiento nuevo en el pedido, o un registro aparte de reembolsos. El encargo pide compararlos, elegir uno y dejar abierto lo que no se resuelva leyendo el código.

Este es el caso en que el plan vale lo que cuesta. Los dos diseños funcionan, y la preferencia está en la cabeza de quien decide. El plan que esperamos elige el movimiento nuevo, porque lo pide el claude punto eme de de devoluciones, y deja abierta la pregunta del envío. Ana la contesta en el plan antes de aprobarlo: no se devuelve, salvo producto defectuoso.

En una sesión, eso es el menú de aprobación, y Control más G para editar el plan, como en el vídeo trece. En el programa de los encargos, la migración y la función nueva se planifican en modo plan: el plan llega en la entrada de la herramienta exit plan mode, se guarda, se comprueba que trae sus secciones y se ejecuta en una sesión nueva, en accept edits. Al de la función nueva le añade la respuesta de Ana.

Nuestra solución de la función nueva son dos funciones, una en devoluciones y otra en tickets, con sus tests. Pasan veintidós de veintidós. Y ojo con esas cifras: son las de nuestras soluciones. Lo que haga Claude con cada encargo es lo que se espera, no algo que hayamos visto, y puede escribir otros tests.

Entonces, ¿en cuáles aporta el plan? En el arreglo, en nada: todo estaba dicho. En la migración, poco y barato: una lista de sitios que se revisa en un minuto, y que encuentra una norma que nadie había mirado. En la función nueva, mucho: había una decisión que solo podía tomar una persona. El plan empieza a valer lo que cuesta cuando equivocarse al ejecutar sale más caro que una ronda de revisión.

Y si lo que sale no es lo que querías, no repitas el encargo igual. Refínalo con lo del vídeo catorce: un ejemplo de entrada y salida, los tests primero o una entrevista antes de empezar. Aquí los tests ya hacen de comprobación. Lo siguiente sería llevar todo esto a la integración continua, que es el vídeo quince.

**7 · Repaso y práctica**

Cuatro ideas para llevarte. Lo del equipo va en el repositorio, y lo de cada uno, fuera: los ficheros se suman, no se pisan. Las reglas con paths y la skill aparte solo cuentan si las compruebas: un patrón o un campo mal escrito falla en silencio. Allowed tools preaprueba; lo que recorta herramientas es un subagente con su lista. Y el plan aporta en proporción a lo que hay que decidir.

Tres preguntas para comprobar que lo tienes. Una: una compañera dice que Claude no le aplica la regla de tests en un módulo que acaba de crear; ¿qué miras primero? Dos: quieres que una skill que recorre el código no pueda editar nada; ¿qué pones en su cabecera, y qué no basta? Tres: un compañero prueba un servidor eme ce pe solo en este repositorio, con su token; ¿en qué alcance va, y dónde queda el token?

La práctica. Coge un repositorio tuyo y monta los cinco pasos: un claude punto eme de con tres normas, dos reglas con paths, una skill con context fork y un subagente de solo lectura, un servidor eme ce pe con su token por variable y otro tuyo en alcance local. Escribe un programa que compruebe cada pieza sin llamar a Claude. Y lanza tres encargos de dificultad creciente: apunta en cuál te sirvió el plan.

En el siguiente vídeo, el veintiocho, la tercera práctica: la extracción de datos de los tickets de la tienda, de punta a punta.

</details>

