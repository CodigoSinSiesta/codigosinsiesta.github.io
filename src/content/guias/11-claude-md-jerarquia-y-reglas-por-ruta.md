---
title: "Vídeo 11 · CLAUDE.md: jerarquía y reglas por ruta"
description: "Dónde puede vivir una instrucción de Claude Code y a quién le llega desde cada sitio, qué se carga al arrancar y qué bajo demanda, cómo trocear un CLAUDE.md con @import y con la carpeta rules, y cuándo usar una regla por ruta en vez de un CLAUDE.md por carpeta."
ruta: "claude-certified-architect"
orden: 11
duracion: "21 min"
video: "11-claude-md-jerarquia-y-reglas-por-ruta.mp4"
subtitulos: "/subtitulos/claude-certified-architect/11-claude-md-jerarquia-y-reglas-por-ruta.es.vtt"
---

Dónde puede vivir una instrucción de Claude Code y a quién le llega desde cada sitio, qué se carga al arrancar y qué bajo demanda, cómo trocear un CLAUDE.md con @import y con la carpeta rules, y cuándo usar una regla por ruta en vez de un CLAUDE.md por carpeta.

<p class="guia__nota">Dura 21 min. Los títulos de cada capítulo saltan a ese punto del vídeo.</p>

> **Sobre la demo:** es un árbol de ficheros (la tienda con sus `CLAUDE.md`, imports y reglas, y la carpeta personal de Ana), **no se ha abierto en Claude Code**. Lo que el vídeo dice que se carga en cada momento es lo que se espera según la documentación, no una sesión observada; los esquemas de pantalla son nuestros. Sí está comprobado que cada `@import` apunta a un fichero que existe y que hay cuatro ficheros de test en cuatro carpetas.

## Resumen por capítulos

### 1 · Dónde vive cada instrucción

<p><button type="button" class="ir-a" data-t="19">▶ Ir a 0:19</button></p>

- **El caso:** Ana lleva meses con Claude Code en la tienda y Claude siempre guarda los precios en céntimos, como enteros. Luis clona el mismo repositorio, pide un cambio parecido y Claude le escribe el precio con decimales. No es un fallo del modelo: la instrucción de los céntimos estaba en un fichero del ordenador de Ana, no en el repositorio.
- **Qué es un `CLAUDE.md`:** un fichero de texto en Markdown con las instrucciones que quieres que Claude tenga en todas las sesiones (comandos del proyecto, convenciones, lo que si no tendrías que explicar cada vez). Claude Code lo lee al empezar la sesión.
- **Los tres niveles de la guía de la certificación, más los dos que añade la documentación** (a noviembre de 2026):

| Nivel | Dónde | Para qué | A quién le llega | En la tienda |
|---|---|---|---|---|
| Usuario | `~/.claude/CLAUDE.md` | Tus preferencias, en todos tus proyectos | Solo a ti: no viaja con git | Respuestas en español y explicaciones cortas |
| Proyecto | `CLAUDE.md` en la raíz del repositorio, o `.claude/CLAUDE.md` | Normas del equipo: arquitectura, comandos, convenciones | A todo el que clone | Normas de todo el proyecto |
| Directorio | `CLAUDE.md` en una subcarpeta | Lo que solo importa ahí | A todo el que clone | Devoluciones y tickets |
| Política gestionada | Un fichero que la organización instala en cada máquina | Normas de la organización | A todos sus usuarios | — |
| Local | `CLAUDE.local.md` en la raíz del proyecto, en el `.gitignore` | Tus preferencias para ese proyecto | Solo a ti: no viaja | La dirección de la tienda de pruebas de Ana |

- **La diferencia que más problemas da:** lo del nivel de usuario (y lo local) es solo tuyo. Está en tu máquina, fuera del repositorio; un compañero que clone no lo recibe ni sabe que existe.

### 2 · Qué se carga y cuándo

<p><button type="button" class="ir-a" data-t="198">▶ Ir a 3:18</button></p>

- **No gana ninguno: los ficheros se suman.** Claude Code junta todos los que encuentra y los pone en el contexto uno detrás de otro, de lo más general a lo más concreto: primero usuario, después proyecto, y en cada carpeta el local detrás del compartido. Lo más cercano a donde trabajas es lo último que lee Claude.
- **Leerse el último no es mandar.** Si dos ficheros se contradicen, la documentación avisa de que Claude puede quedarse con cualquiera de las dos. La jerarquía sirve para repartir normas, no para corregir una con otra: si se contradicen, arregla los ficheros.
- **Al arrancar en la raíz de la tienda** se cargan el `CLAUDE.md` de ese directorio y los de los directorios por encima, cada uno con su local, más el de usuario. Aquí: las preferencias de Ana, las normas del proyecto y su fichero local.
- **Los de subcarpeta se cargan bajo demanda:** el de devoluciones entra cuando Claude lee, escribe o edita un fichero de esa carpeta. Si no la toca en toda la sesión, no ocupa contexto. El nivel de directorio no está siempre presente.
- **Depende de dónde arranques:** si Ana abre Claude Code dentro de la carpeta de devoluciones, ese fichero es el de su directorio de trabajo y entra al inicio, junto con el de la raíz, que le queda por encima. (En todo el vídeo se arranca desde la raíz.)
- **Lo que le pasó a Luis:** la norma de los céntimos estaba en el `CLAUDE.md` de usuario de Ana. En su máquina se cargaba siempre y parecía del proyecto; en la de Luis no existe.
- **Cómo comprobarlo en vez de suponerlo:**
  - `/memory` lista los ficheros de memoria de usuario y de proyecto y te deja abrirlos para editarlos. Incluye ubicaciones aunque el fichero aún no exista.
  - `/context all` enseña, bajo el título *Memory files*, los que se cargaron al arrancar. Los de subcarpeta no salen ahí; cuando entra uno, aparece en la terminal una línea `Loaded` con su ruta.
  - Si la norma no está en ninguno de los ficheros de la lista de Luis, a Luis no le llega.
- **El arreglo es mover la línea** del fichero personal de Ana al `CLAUDE.md` del proyecto. La pregunta para decidir el sitio: ¿es una preferencia mía o una norma del equipo?
- **Si vienes de otros agentes:** a noviembre de 2026, si el repositorio tiene un `AGENTS.md`, Claude Code puede leerlo como instrucciones del proyecto. Por defecto solo lo hace cuando no hay ningún `CLAUDE.md` (ni compartido ni local) en tu directorio de trabajo ni por encima.

### 3 · Trocear con arroba import

<p><button type="button" class="ir-a" data-t="405">▶ Ir a 6:45</button></p>

- **El `CLAUDE.md` tiende a crecer.** La documentación recomienda que cada fichero se quede por debajo de 200 líneas: los largos gastan más contexto y Claude los sigue peor.
- **`@import`:** dentro de un `CLAUDE.md` escribes `@` seguido de la ruta de otro fichero. Al cargar, Claude Code expande ese fichero y lo mete en el contexto junto al que lo importa. Tú ves un fichero corto con referencias; Claude recibe el contenido completo.
- **En la tienda,** el fichero del proyecto importa `package.json` (los comandos, para no copiarlos a mano) y `docs/flujo-git.md` (ramas y commits, que ya existía). Cada norma vive en un solo sitio.
- **Tres reglas:**
  - Las rutas pueden ser relativas o absolutas, y las relativas se resuelven **desde el fichero que importa**, no desde donde abriste Claude Code.
  - Un fichero importado puede importar otros, con un máximo de cuatro saltos.
  - Si la ruta sale de tu directorio de trabajo, la primera vez Claude Code pide aprobación con un diálogo.
- **Lo que `@import` no hace: ahorrar contexto.** Los importados se cargan con el que los importa: si la raíz importa diez documentos, al arrancar entran los diez. Importar ordena y evita duplicar; el contexto es el mismo.
- **Donde da juego: combinado con el nivel de directorio.** La tienda tiene una carpeta `normas/` con tres documentos (importes, plazos de devolución y formato del ticket). El `CLAUDE.md` de devoluciones importa importes y plazos; el de tickets, importes y formato. Cada módulo trae solo lo suyo y cada norma está escrita una vez.
- **Por qué eso sí es selectivo:** no por el import, sino porque esos ficheros son de subcarpeta y se cargan bajo demanda. El import decide **qué** trae cada fichero; el nivel decide **cuándo** entra.

### 4 · La carpeta rules: un fichero por tema

<p><button type="button" class="ir-a" data-t="558">▶ Ir a 9:18</button></p>

- **`.claude/rules/`:** en vez de un `CLAUDE.md` con todo, varios ficheros Markdown, uno por tema, con un nombre que diga de qué va. Claude Code los descubre todos, también en subcarpetas de `rules/`.
- **La tienda antes de ordenarla:** un solo `CLAUDE.md` con ocho secciones (normas generales, ramas, estilo, tests, envío, devoluciones, tickets e importes), todo cargado en todas las sesiones.
- **Cómo se parte:** cada sección que es un tema por sí misma va a su fichero. Estilo, tests y envío pasan a `rules/`; ramas, devoluciones, tickets e importes ya están colocados con imports y ficheros de subcarpeta. En el `CLAUDE.md` quedan las pocas normas que valen para todo el proyecto.
- **Una regla sin nada más se comporta como el `CLAUDE.md` del proyecto:** se carga al arrancar, siempre. Lo que ganas es mantenimiento: cada tema en su fichero, cambios revisados por separado y sabes dónde buscar.
- **Frente a `@import`:** aquí no hay que apuntar a nada, basta con dejar el fichero en la carpeta. Y una regla puede llevar una condición para cargarse; un import no.
- **También en el nivel de usuario:** `~/.claude/rules/` se aplica a todos tus proyectos y se carga antes que las reglas del proyecto. Y es solo tuyo: una norma de equipo ahí tiene el mismo problema que tenía Ana.

### 5 · Reglas por ruta

<p><button type="button" class="ir-a" data-t="670">▶ Ir a 11:10</button></p>

- **Hay normas que solo importan con cierto tipo de fichero:** las de tests sobran mientras Claude toca el carrito y las del envío, cuando está con los tickets. Cargarlas siempre es gastar contexto.
- **Regla por ruta:** un fichero de `rules/` con una cabecera YAML (un formato de texto para datos, con `clave: valor` y listas con guion) al principio y un campo `paths` con una lista de patrones. Solo se aplica cuando Claude trabaja con ficheros que coinciden con alguno.
- **La forma exacta:** tres guiones en la primera línea; `paths:`; cada patrón en su línea, con guion delante y entre comillas; tres guiones para cerrar; y la norma en Markdown. `paths` es el único campo que Claude Code lee de esa cabecera.
- **Los patrones son globs** (comodines para elegir ficheros por extensión, por carpeta o por las dos cosas). `"**/*.test.js"` es cualquier fichero que acabe en `.test.js`, a cualquier profundidad.
- **Desde dónde se cuenta:** en una regla de proyecto, desde la carpeta que contiene el `.claude/` de la regla; en la tienda, la raíz. Por eso la regla del envío escribe la ruta tal cual: `"src/envio/**/*.js"`.
- **Cuándo se carga:** según la documentación, cuando Claude usa Read, Write o Edit sobre un fichero que coincide, o lo mira desde la terminal con un comando que cuenta como lectura. Mientras no abra ninguno, la regla está fuera del contexto.
- **El recorrido esperado** (según la documentación, no una sesión grabada):
  1. Ana arranca en la raíz. En el contexto: su fichero de usuario y sus reglas personales, el `CLAUDE.md` del proyecto con sus dos imports, su `CLAUDE.local.md` y la regla de estilo (sin `paths`). Las de tests y envío, todavía no.
  2. Claude abre `carrito.test.js`: entra la regla de tests.
  3. Abre el código del envío: entra la regla de envío.
  4. Abre `envio.test.js`: coinciden las dos y se aplican las dos. Las reglas, como los ficheros, se suman.
- **La ventaja es doble:** menos ruido (no tiene delante las normas del envío mientras arregla un ticket) y menos contexto gastado. Esa es la diferencia con el import y con las reglas sin `paths`, que ordenan pero cargan siempre.
- **Crear una regla por ruta en cuatro pasos:** decide qué ficheros necesitan la norma; escribe el patrón que los describe; crea el fichero en `rules/` con la cabecera y la norma; y pruébala pidiendo a Claude que lea un fichero que coincida. Para registrar qué reglas se cargan y cuándo, la documentación propone el hook `InstructionsLoaded` (un hook es un script que Claude Code ejecuta en un momento fijo de la sesión).
- **Dos cosas más:** una regla puede llevar varios patrones, uno por línea, y admite llaves para juntar extensiones (el ejemplo de la documentación es `"src/**/*.{ts,tsx}"`). Y si la cabecera está mal escrita y el YAML no se puede leer, Claude Code la ignora y carga la regla como si no tuviera `paths`, o sea, siempre: parece que funciona, pero has perdido la condición.

### 6 · Regla por ruta o fichero por carpeta

<p><button type="button" class="ir-a" data-t="892">▶ Ir a 14:52</button></p>

| | `CLAUDE.md` de carpeta | Regla con `paths` |
|---|---|---|
| Dónde vive | Dentro de la carpeta, junto a su código | En `.claude/rules/` de la raíz, con las demás |
| Qué la dispara | Que Claude toque cualquier fichero de esa carpeta | Que Claude toque un fichero que coincide con el patrón, esté donde esté |
| Sigue la forma de | El árbol de carpetas | La convención |
| Cuándo gana | Normas de esa carpeta y de nadie más, que mantiene el dueño del código | Convenciones por tipo de fichero que cruzan carpetas |
| En la tienda | Devoluciones | Tests |

- **Los tests son el caso claro:** hay cuatro ficheros de test en cuatro carpetas, y la norma no es de ninguna carpeta, sino de un tipo de fichero. Con `CLAUDE.md` de carpeta, o la repites en varias carpetas o la cargas cuando Claude toca código que no es un test. Con una regla por ruta, un fichero y un patrón valen para los cuatro tests de hoy y para el del módulo que se cree mañana.
- **Las devoluciones son el otro caso:** sus normas están al lado de su código, se versionan con él y las cambia quien cambia el módulo.
- **El envío queda en medio** (se hizo con regla para enseñar que un patrón también puede apuntar a una sola carpeta). Valen las dos formas; decide si prefieres todas las convenciones juntas en `rules/` o cada una junto a su código. Lo que no conviene es la misma norma en los dos sitios.
- **Después de compactar** (resumir la conversación en una sesión larga para que quepa en el contexto), a noviembre de 2026 la documentación dice:

| Tras compactar | Qué pasa |
|---|---|
| `CLAUDE.md` de la raíz del proyecto y reglas sin `paths` | Se vuelven a cargar desde disco |
| Reglas con `paths` y `CLAUDE.md` de subcarpeta | Se resumen con todo lo demás y vuelven a entrar bajo demanda, cuando Claude abra un fichero que las dispare |

- Si tras compactar parece que Claude ha olvidado la norma de tests, puede ser eso: aún no ha vuelto a abrir un test.
- **Consecuencia para el diseño:** lo que tiene que estar siempre, también tras compactar, va en el `CLAUDE.md` de la raíz o en una regla sin `paths`. Lo que solo importa con ciertos ficheros va con `paths`, sabiendo que entra y sale. Y lo que dijiste solo en la conversación no está en ningún fichero: si importa, escríbelo.
- **Un límite para todo el vídeo:** estos ficheros son contexto, no configuración que se imponga. Claude los lee e intenta seguirlos, mejor cuanto más concreta y corta es la instrucción. Lo que tiene que cumplirse pase lo que pase va en los ajustes, y eso lo aplica Claude Code.
- **Dónde va cada cosa.** La guía de la certificación distingue tres casos, y la pregunta que decide es qué pasa si Claude no hace caso:

| Lo que pides | Dónde va | En la tienda |
|---|---|---|
| Una preferencia | `CLAUDE.md` | El estilo, los nombres |
| Una prohibición | Una regla de permisos `deny`, en los ajustes | No leer el fichero de claves |
| Una acción que se ejecuta cada vez | Un hook (vídeo 04), en los ajustes | Pasar los tests después de cada edición |

- **En la tienda, la regla y el hook caben en el mismo `settings.json`**, dentro de `.claude`, que viaja con el repositorio. Si los tests fallan tras una edición, Claude recibe el error.
- **Un matiz:** la regla `Read(./.env)` frena las herramientas de ficheros de Claude Code, no a un programa que abra el fichero por su cuenta.

### 7 · Repaso y práctica

<p><button type="button" class="ir-a" data-t="1141">▶ Ir a 19:01</button></p>

- **Cinco ideas:** las instrucciones viven en niveles, y lo del nivel de usuario no viaja con el repositorio. Los ficheros se suman: ninguno sustituye a otro. `@import` y las reglas sin `paths` ordenan, pero cargan siempre. Una regla con `paths` carga solo cuando Claude abre un fichero que coincide, igual que un `CLAUDE.md` de subcarpeta carga solo al tocar su carpeta. Y lo que hay que imponer va en los ajustes: una prohibición, en una regla de permisos; lo que se ejecuta cada vez, en un hook.
- **Tres preguntas para comprobar que lo tienes:**
  1. Una compañera nueva dice que Claude no respeta una norma que a ti siempre te ha respetado. ¿Qué miras primero?
  2. Tienes una convención para las plantillas de correo, repartidas por cuatro módulos. ¿Fichero por carpeta o regla por ruta?
  3. Partes tu `CLAUDE.md` en cinco ficheros con `@import`. ¿Cuánto contexto has ahorrado?
- **Práctica:** coge un repositorio tuyo con un `CLAUDE.md` largo. Saca un tema a un fichero de `.claude/rules/` y ponle una cabecera con `paths` para que cargue solo con los ficheros que le tocan. Abre una sesión, mira con `/context` qué hay al arrancar y pide a Claude que lea un fichero que coincida con el patrón y otro que no.
- **Próximo vídeo:** comandos y skills, las piezas de la configuración de Claude Code que no están siempre en el contexto y entran cuando las llamas.

## Código y comandos

Los ficheros de la tienda de la demo. Las rutas son relativas a la raíz del repositorio de la tienda.

### La norma que solo tenía Ana (~/.claude/CLAUDE.md, el día del fallo)

```markdown
# Preferencias de Ana

- Respóndeme en español.
- Prefiero las explicaciones cortas, con un ejemplo.
- En la tienda, los importes van en céntimos, como enteros. Nunca decimales.
```

La tercera línea es una norma del equipo en un fichero personal. El arreglo es moverla al `CLAUDE.md` del proyecto.

### El CLAUDE.md del proyecto, ya ordenado

```markdown
# Tienda

Tienda de juguete del curso: carrito, envío, devoluciones y tickets.

## Normas de todo el proyecto

- Los importes van en céntimos, como enteros. Nunca decimales.
- Los textos que ve el cliente, en español y de usted.
- Cada módulo de `src/` tiene sus tests al lado, en un `.test.js`.

## Cómo trabajamos

- Comandos disponibles: @package.json
- Ramas y commits: @docs/flujo-git.md
```

### Lo personal de Ana para este proyecto (CLAUDE.local.md, fuera de git)

```markdown
# Solo para mí, en la tienda

- Mi tienda de pruebas está en http://localhost:4010.
- Para probar a mano uso el pedido 1042.
```

El `.gitignore` de la tienda incluye `CLAUDE.local.md`.

### CLAUDE.md de subcarpeta con imports (src/devoluciones/CLAUDE.md)

```text
tienda/
├── normas/
│   ├── dinero.md
│   ├── plazos-devolucion.md
│   └── formato-ticket.md
└── src/
    ├── devoluciones/CLAUDE.md   → importa normas/dinero.md y normas/plazos-devolucion.md
    └── tickets/CLAUDE.md        → importa normas/dinero.md y normas/formato-ticket.md
```

El de devoluciones dice: «Una devolución no borra el pedido: añade un movimiento nuevo», y debajo una línea `Importes: @…` y otra `Plazos: @…` con la ruta de cada norma. Esas rutas son relativas a la carpeta del propio `CLAUDE.md`, así que suben dos niveles (de `src/devoluciones/` a la raíz) antes de entrar en `normas/`.

### Una regla sin cabecera: se carga siempre (.claude/rules/estilo.md)

```markdown
# Estilo del código

- Módulos ES: `import` y `export`, nunca `require`.
- Funciones pequeñas y con nombre en español: `calcularEnvio`, no `calc`.
- Sin dependencias externas: solo la biblioteca estándar de Node.
```

### Una regla por tipo de fichero (.claude/rules/tests.md)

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

### Una regla para una carpeta (.claude/rules/envio.md)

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

El patrón se cuenta desde la carpeta que contiene `.claude/`, aquí la raíz de la tienda.

### Lo que se impone: una regla y un hook (.claude/settings.json)

```json
{
  "permissions": {
    "deny": ["Read(./.env)"]
  },
  "hooks": {
    "PostToolUse": [{
      "matcher": "Edit|Write",
      "hooks": [{ "type": "command", "command": "npm test 1>&2 || exit 2" }]
    }]
  }
}
```

- `deny`: Claude Code no deja que sus herramientas de ficheros lean `.env`.
- `PostToolUse` con `Edit|Write`: el hook salta después de cada edición.
- `1>&2 || exit 2`: si los tests fallan, su salida va al canal de errores y el hook sale con 2, que es lo que hace que Claude reciba el error. Comprobado en local: con un test roto, el comando sale con 2. No lo hemos ejecutado dentro de una sesión de Claude Code.

### Comprobar qué se ha cargado

```text
/memory        # ficheros de memoria de usuario y de proyecto; permite abrirlos
/context all   # «Memory files»: lo que se cargó al arrancar
```

## Fuentes

- [Claude Code · Memory](https://code.claude.com/docs/en/memory): niveles, orden de carga, carga bajo demanda de los `CLAUDE.md` de subcarpeta, `@import`, `.claude/rules/`, la cabecera `paths`, `CLAUDE.local.md`, `AGENTS.md` y el hook `InstructionsLoaded`.
- [Claude Code · Context window](https://code.claude.com/docs/en/context-window): qué sobrevive a la compactación.
- [Claude Code · Large codebases](https://code.claude.com/docs/en/large-codebases): `CLAUDE.md` por directorio frente a reglas por ruta.
- [Claude Code · Commands](https://code.claude.com/docs/en/commands): `/memory` y `/context`.
- [Claude Code · Permissions](https://code.claude.com/docs/en/permissions): reglas `deny` y qué herramientas frena una regla `Read`.
- [Claude Code · Hooks](https://code.claude.com/docs/en/hooks): `PostToolUse` y el código de salida 2.
- Vídeos relacionados de la serie: 04 (hooks: lo que tiene que cumplirse siempre) y 12 (comandos y skills).

## Transcripción

<details>
<summary>Ver la transcripción de la locución</summary>

Texto de la locución tal como se dice en el vídeo (los nombres de fichero y de campo se leen en voz alta: «punto md» es <code>.md</code>).

**1 · Dónde vive cada instrucción**

Ana lleva meses trabajando en la tienda con Claude Code. Cada vez que Claude toca un precio, lo guarda en céntimos, como un número entero. Llega Luis al equipo, clona el mismo repositorio, pide un cambio parecido, y Claude le escribe el precio con decimales. El mismo código, la misma herramienta y un resultado distinto.

No es un fallo del modelo. La instrucción de los céntimos no estaba en el repositorio. Estaba en un fichero del ordenador de Ana. Para entender por qué pasa esto hay que saber dónde puede vivir una instrucción de Claude Code, y a quién le llega desde cada sitio.

Hoy vamos a ver cuatro cosas. Los niveles donde se guardan las instrucciones y qué se carga de cada uno. Cómo trocear un fichero que ha crecido demasiado, con arroba import y con la carpeta rules. Cómo hacer que una regla entre solo cuando Claude toca ciertos ficheros. Y cuándo conviene esa regla en vez de un fichero por carpeta.

Empezamos por el fichero. Un claude punto eme de es un fichero de texto, en markdown, con las instrucciones que quieres que Claude tenga en todas las sesiones: los comandos del proyecto, las convenciones, todo lo que si no tendrías que explicar cada vez. Claude Code lo lee al empezar la sesión.

Ese fichero puede estar en varios sitios, y cada sitio tiene un alcance distinto. La guía de la certificación los ordena en tres niveles: usuario, proyecto y directorio. Vamos uno por uno, con la tienda delante.

El nivel de usuario es un claude punto eme de dentro de la carpeta punto claude de tu carpeta personal. Sirve para tus preferencias, y vale para todos tus proyectos. Ana tiene ahí que quiere las respuestas en español y las explicaciones cortas. Eso la acompaña en la tienda y en cualquier otro repositorio que abra.

El nivel de proyecto es un claude punto eme de en la raíz del repositorio, o dentro de su carpeta punto claude. Las dos ubicaciones valen. Ahí van las normas del equipo: la arquitectura, los comandos, las convenciones. Ese fichero se sube al repositorio, así que le llega a todo el que lo clone.

Y el nivel de directorio es un claude punto eme de dentro de una subcarpeta del proyecto. En la tienda hay uno en la carpeta de devoluciones y otro en la de tickets, cada uno con lo que solo importa ahí. También viajan con el repositorio, porque son ficheros del proyecto como cualquier otro.

La diferencia que más problemas da está entre el primer nivel y los otros dos. Lo que escribes en el nivel de usuario es solo tuyo. Está en tu máquina, fuera de cualquier repositorio, y no viaja con git. Un compañero que clone el proyecto no lo recibe, ni sabe que existe.

A noviembre de dos mil veintiséis, la documentación lista dos sitios más. Uno es la política gestionada: un fichero que la organización instala en cada máquina y que vale para todos sus usuarios. El otro es claude punto local punto eme de, en la raíz del proyecto: tus preferencias personales para ese proyecto en concreto. Se añade al gitignore, así que tampoco viaja. Ana guarda ahí la dirección de su tienda de pruebas.

**2 · Qué se carga y cuándo**

Con varios ficheros repartidos, la primera duda es cuál gana. Y la respuesta es que no gana ninguno. Los ficheros se suman. Claude Code junta todos los que encuentra y los pone en el contexto, uno detrás de otro. Ninguno sustituye a otro.

Lo que sí hay es un orden. Van de lo más general a lo más concreto: primero lo de usuario, después lo de proyecto, y dentro de cada carpeta el fichero local va detrás del compartido. Así, lo más cercano a donde trabajas es lo último que lee Claude.

Pero que se lea el último no quiere decir que mande. Si dos ficheros dicen cosas contrarias, la documentación avisa de que Claude puede quedarse con cualquiera de las dos. Por eso la jerarquía no sirve para corregir una norma con otra. Sirve para repartirlas. Si dos se contradicen, lo que hay que arreglar son los ficheros.

Ahora, el cuándo. Supón que Ana abre Claude Code en la raíz de la tienda. Al arrancar se cargan los claude punto eme de de ese directorio y de los que tiene por encima, cada uno con su fichero local. Y también el de usuario. En nuestro caso entran las preferencias de Ana, las normas del proyecto y su fichero local.

Los de las subcarpetas no entran al arrancar. Se cargan bajo demanda: el de devoluciones entra cuando Claude lee, escribe o edita un fichero de la carpeta de devoluciones. Si en toda la sesión no toca esa carpeta, ese fichero no ocupa contexto. Es un matiz que cambia cómo se piensa el nivel de directorio: no está siempre presente.

Y depende de dónde arranques. Si Ana abre Claude Code dentro de la carpeta de devoluciones, ese fichero ya no es de una subcarpeta. Es el de su directorio de trabajo, y se carga al inicio, junto con el de la raíz, que le queda por encima. En todo el vídeo vamos a suponer que se arranca desde la raíz de la tienda.

Con esto ya se entiende lo que le pasó a Luis. La norma de los céntimos estaba en el claude punto eme de de usuario de Ana. En su máquina se cargaba en todas las sesiones, así que parecía una norma del proyecto. En la máquina de Luis ese fichero no existe. No había nada que cargar.

¿Cómo se comprueba, en vez de suponerlo? Con dos comandos. El comando memory lista los ficheros de memoria de usuario y de proyecto, y te deja abrirlos para editarlos. Y el comando context, seguido de la palabra all, enseña bajo el título Memory files los que se han cargado al arrancar. Si la norma no está en ninguno de los ficheros de la lista de Luis, a Luis no le llega.

Dos detalles para no leer mal esas listas. La del comando memory incluye ubicaciones de usuario y de proyecto aunque el fichero todavía no exista. Y los claude punto eme de de subcarpeta no salen en Memory files, porque no se cargan al arrancar. Cuando entra uno, aparece en la terminal una línea Loaded con su ruta.

El arreglo es mover la línea. Sale del fichero personal de Ana y entra en el claude punto eme de del proyecto, que se sube al repositorio. Desde ese momento le llega a Luis y a cualquiera que venga después. La pregunta para decidir el sitio es siempre la misma: ¿esto es una preferencia mía o una norma del equipo?

Un apunte para quien viene de otros agentes. A noviembre de dos mil veintiséis, si tu repositorio ya tiene un fichero agents punto eme de, Claude Code puede leerlo como instrucciones del proyecto. Por defecto lo hace solo cuando no hay ningún claude punto eme de, ni compartido ni local, en tu directorio de trabajo ni por encima. Si hay uno, lee ese.

**3 · Trocear con arroba import**

El claude punto eme de de un proyecto tiende a crecer. Cada norma nueva es una línea más, y al cabo de un año nadie lo lee entero. La documentación recomienda que cada fichero se quede por debajo de las doscientas líneas, porque los ficheros largos gastan más contexto y Claude los sigue peor.

La primera herramienta para ordenarlo es arroba import. Dentro de un claude punto eme de escribes una arroba seguida de la ruta de otro fichero. Al cargar, Claude Code expande ese fichero y lo mete en el contexto junto al que lo importa. Tú ves un fichero corto con referencias. Claude recibe el contenido completo.

En la tienda, el fichero del proyecto importa dos cosas. El fichero donde están los comandos, para no copiarlos a mano. Y un documento con el flujo de ramas y commits, que ya existía en la carpeta de documentación. Así la norma vive en un solo sitio, y el claude punto eme de solo apunta a ella.

Tres reglas que conviene saber. Las rutas pueden ser relativas o absolutas, y las relativas se resuelven desde el fichero que importa, no desde donde has abierto Claude Code. Un fichero importado puede importar otros, con un máximo de cuatro saltos. Y si la ruta sale fuera de tu directorio de trabajo, la primera vez Claude Code te enseña un diálogo para que lo apruebes.

Y una cosa que arroba import no hace: ahorrar contexto. Los ficheros importados se cargan junto con el que los importa. Si tu claude punto eme de de la raíz importa diez documentos, al arrancar entran los diez. Importar ordena el fichero y evita duplicar normas. El contexto que ocupa es el mismo.

Donde arroba import da más juego es al combinarlo con el nivel de directorio. La tienda tiene una carpeta de normas con tres documentos: el de importes, el de plazos de devolución y el del formato del ticket. Ningún módulo necesita los tres.

El claude punto eme de de devoluciones importa dos: importes y plazos. El de tickets importa otros dos: importes y formato. Cada módulo trae solo las normas que le tocan. Y cada norma está escrita una sola vez, aunque la usen dos módulos.

Fíjate en por qué eso sí es selectivo. No es por el import. Es porque esos dos ficheros son de subcarpeta y se cargan bajo demanda. Cuando Claude trabaja en devoluciones, entra su fichero con sus dos imports, y el formato del ticket no aparece en el contexto. El import decide qué trae cada fichero. El nivel decide cuándo entra.

**4 · La carpeta rules: un fichero por tema**

La segunda herramienta es la carpeta rules, dentro de punto claude. En vez de un claude punto eme de único con todo, pones varios ficheros markdown, uno por tema, con un nombre que diga de qué va. Claude Code los descubre todos, también los que estén en subcarpetas de rules.

Vamos a hacerlo con la tienda. Antes de ordenarla tenía un solo claude punto eme de con ocho secciones: las normas generales, las ramas, el estilo, los tests, el envío, las devoluciones, los tickets y los importes. Todo cargado en todas las sesiones, se tocara lo que se tocara.

Para partirlo, se coge cada sección que es un tema por sí misma y se lleva a su fichero. El estilo del código pasa a un fichero de estilo dentro de rules. Los tests, a otro. El envío, a otro. Las ramas, las devoluciones, los tickets y los importes ya los hemos visto colocados, con imports y ficheros de subcarpeta. En el claude punto eme de se quedan las normas que valen para todo el proyecto, que son pocas.

Una regla así, sin nada más, se comporta como el claude punto eme de del proyecto: se carga al arrancar, en todas las sesiones. Lo que ganas es mantenimiento. Cada tema tiene su fichero, los cambios se revisan por separado, y quien busca la norma de estilo sabe dónde está.

¿Y en qué se diferencia de arroba import? En que aquí no hay que apuntar a nada. Con import, el claude punto eme de tiene que nombrar cada fichero. Con rules, basta con dejar el fichero en la carpeta. Y, como vamos a ver ahora, una regla puede llevar una condición para cargarse. Un import no.

Esta carpeta también existe en el nivel de usuario. Las reglas que pongas en la carpeta rules de tu punto claude personal se aplican a todos tus proyectos, y se cargan antes que las del proyecto. Y vale lo mismo que antes: son solo tuyas. Una norma de equipo en esa carpeta tiene el mismo problema que tenía Ana.

**5 · Reglas por ruta**

Hasta aquí, todo lo que hemos partido se sigue cargando al arrancar, salvo los ficheros de subcarpeta. Y hay normas que solo importan con cierto tipo de fichero. Las de los tests no hacen falta mientras Claude toca el carrito. Las del envío sobran cuando está con los tickets. Cargarlas siempre es gastar contexto en instrucciones que no vienen al caso.

Para eso están las reglas por ruta. Es un fichero de rules como los anteriores, con una cabecera YAML al principio. La cabecera tiene un campo, paths, con una lista de patrones. Es una regla condicional: solo se aplica cuando Claude trabaja con ficheros que coinciden con alguno de esos patrones.

Mira la forma exacta, porque es fácil equivocarse. Tres guiones en la primera línea. Debajo, paths y dos puntos. Debajo, cada patrón en su línea, con un guion delante y entre comillas. Y otros tres guiones para cerrar. Después viene la regla, en markdown normal. Paths es el único campo que Claude Code lee de esa cabecera.

Los patrones son de tipo glob: comodines para elegir ficheros por extensión, por carpeta o por las dos cosas. El nuestro dice: cualquier fichero que termine en punto test punto jota ese, esté en la carpeta que esté. Los dos asteriscos del principio son los que hacen que valga a cualquier profundidad.

¿Desde dónde se cuenta el patrón? En una regla de proyecto, desde la carpeta que contiene el punto claude donde está la regla. En la tienda, la raíz del repositorio. Por eso la segunda regla, la del envío, escribe la ruta de su carpeta tal cual: todo fichero punto jota ese que cuelgue de la carpeta de envío.

¿Y cuándo se carga? Según la documentación, cuando Claude usa la herramienta de leer, la de escribir o la de editar sobre un fichero que coincide. También cuando lo mira desde la terminal con un comando que cuenta como lectura. Mientras Claude no abra ningún fichero que coincida, la regla está fuera del contexto.

Vamos a recorrerlo con la tienda. Y ojo: esto es lo que se espera según la documentación, no una sesión grabada. Ana arranca en la raíz. En el contexto están su fichero de usuario y sus reglas personales, el fichero del proyecto con sus dos imports, su fichero local y la regla de estilo, que no tiene paths. Las reglas de tests y de envío, todavía no.

Pide un cambio en el carrito, y Claude abre el test del carrito. Ese fichero termina en punto test punto jota ese: entra la regla de tests. Después abre el código del envío: entra la regla de envío. Y si abre el test del envío, coinciden las dos, y las dos se aplican. Las reglas, igual que los ficheros, se suman.

La ventaja es doble. Menos ruido: Claude no tiene delante las normas del envío mientras arregla un ticket. Y menos contexto gastado: lo que no se carga no ocupa tokens. Esa es la diferencia con el import y con las reglas sin paths, que ordenan pero cargan siempre.

Crear una regla por ruta son cuatro pasos. Uno: decide qué ficheros necesitan la norma. Dos: escribe el patrón que los describe. Tres: crea el fichero en rules, con la cabecera arriba y la norma debajo. Y cuatro: pruébala, pidiendo a Claude que lea un fichero que coincida. Para dejar registrado qué reglas se cargan y cuándo, la documentación propone un hook, Instructions Loaded.

Dos cosas más sobre los patrones. Una regla puede llevar varios, uno por línea, y admite llaves para juntar varias extensiones en un solo patrón. Y un aviso: si la cabecera está mal escrita y el YAML no se puede leer, Claude Code la ignora y carga la regla como si no tuviera paths. O sea, siempre. Parece que funciona, pero has perdido la condición.

**6 · Regla por ruta o fichero por carpeta**

Ahora tenemos dos formas de dar instrucciones para una parte del código: un claude punto eme de dentro de la carpeta, o una regla por ruta en rules. Las dos pueden cargarse bajo demanda. ¿Cuál se usa cuándo?

Se diferencian en dónde vive el fichero y en qué lo dispara. El claude punto eme de vive dentro de la carpeta, al lado de su código, y entra cuando Claude toca cualquier fichero de esa carpeta. La regla vive en el punto claude de la raíz, con todas las demás, y entra cuando Claude toca un fichero que coincide con su patrón, esté donde esté.

Los tests de la tienda son el caso claro. Cada módulo tiene su test al lado: hay cuatro ficheros de test en cuatro carpetas distintas. Pero la norma de tests no es de ninguna de esas carpetas: es de un tipo de fichero. Y un claude punto eme de de carpeta entra con cualquier fichero de su carpeta, sea un test o no. Así que, la pongas donde la pongas, o la repites en varias carpetas, o la cargas cuando Claude toca código que no es un test.

Con una regla por ruta es un solo fichero y un solo patrón. Vale para los cuatro tests de hoy y para el del módulo que se cree mañana, sin tocar nada. Cuando una convención va por tipo de fichero y cruza carpetas, la herramienta es la regla por ruta. Un fichero por carpeta sigue la forma del árbol. Una regla sigue la forma de la convención.

¿Y cuándo gana el fichero por carpeta? Cuando las normas son de esa carpeta y de nadie más, y las mantiene quien es dueño de ese código. Las devoluciones de la tienda son eso: sus normas están al lado de su código, se versionan con él y las cambia quien cambia el módulo.

El envío queda en medio, y por eso lo hemos hecho con una regla: para enseñar que un patrón también puede apuntar a una sola carpeta. Ahí valen las dos formas. Lo que decide es si prefieres tener todas las convenciones juntas en rules, o cada una junto a su código. Lo que no conviene es tener la misma norma en los dos sitios.

Queda una cosa que afecta a las dos, y que corrige la idea de que estas instrucciones están siempre presentes. En una sesión larga, Claude Code compacta: resume la conversación para que quepa en el contexto. A noviembre de dos mil veintiséis, la documentación dice que después de compactar se vuelven a cargar desde disco el claude punto eme de de la raíz del proyecto y las reglas sin paths.

Las reglas con paths y los claude punto eme de de subcarpeta, no. Se resumen con todo lo demás, y vuelven a entrar bajo demanda, la próxima vez que Claude abra un fichero que las dispare. Si después de compactar parece que Claude ha olvidado la norma de los tests, puede ser justo eso: todavía no ha vuelto a abrir un test.

La consecuencia para el diseño es sencilla. Lo que tiene que estar siempre, también después de compactar, va en el claude punto eme de de la raíz o en una regla sin paths. Lo que solo importa con ciertos ficheros va con paths, sabiendo que entra y sale. Y lo que dijiste solo en la conversación no está en ningún fichero: si importa, escríbelo.

Y un límite que vale para todo el vídeo. Estos ficheros son contexto, no configuración que se imponga. Claude los lee e intenta seguirlos, y lo hace mejor cuanto más concreta y más corta es la instrucción. Si algo tiene que cumplirse siempre, pase lo que pase, un fichero de instrucciones no es su sitio. Su sitio es la configuración, que aplica Claude Code y no depende del modelo.

Entonces, ¿dónde va cada cosa? La guía pide distinguir tres casos. Una preferencia, como el estilo o los nombres, va en claude punto eme de. Una prohibición, como no leer el fichero de claves, va en una regla de permisos de tipo deny, en los ajustes. Y algo que tiene que ejecutarse cada vez, como pasar los tests después de cada edición, va en un hook. La pregunta que decide es qué pasa si Claude no hace caso. Si no pasa nada grave, te vale una instrucción.

En la tienda, la regla y el hook caben en el mismo fichero: settings punto json, dentro de la carpeta punto claude, que viaja con el repositorio. Arriba, la regla deny, con el fichero punto env, donde están las claves. Debajo, el hook: después de cada edición se pasan los tests y, si fallan, Claude recibe el error. Un matiz: esa regla frena a las herramientas de ficheros de Claude Code, pero no a un programa que abra el fichero por su cuenta.

**7 · Repaso y práctica**

Cinco ideas para llevarte. Las instrucciones viven en niveles, y lo del nivel de usuario no viaja con el repositorio. Los ficheros se suman: ninguno sustituye a otro. Arroba import y las reglas sin paths ordenan, pero cargan siempre. Y una regla con paths carga solo cuando Claude abre un fichero que coincide, igual que un claude punto eme de de subcarpeta carga solo al tocar su carpeta. Y lo que hay que imponer no va en estos ficheros: una prohibición va en una regla de permisos, y lo que se ejecuta cada vez, en un hook.

Tres preguntas para comprobar que lo tienes. Una: una compañera nueva dice que Claude no respeta una norma que a ti siempre te ha respetado; ¿qué miras primero? Dos: tienes una convención para las plantillas de correo, que están repartidas por cuatro módulos; ¿fichero por carpeta o regla por ruta? Tres: partes tu claude punto eme de en cinco ficheros con arroba import; ¿cuánto contexto has ahorrado?

La práctica. Coge un repositorio tuyo con un claude punto eme de largo. Saca un tema a un fichero dentro de rules. Ponle una cabecera con paths, para que cargue solo con los ficheros que le tocan. Abre una sesión, mira con el comando context qué hay al arrancar, y pide a Claude que lea un fichero que coincida con el patrón y otro que no.

En el siguiente vídeo seguimos con la configuración de Claude Code: comandos y skills, las piezas que no están siempre en el contexto y entran cuando las llamas.

</details>

