---
title: "Vídeo 15 · Claude Code en CI/CD"
description: "Claude Code en la integración continua, sin nadie delante: la opción -p, un JSON validado que se convierte en comentarios del pull request, un revisor independiente, el contexto con CLAUDE.md y una segunda pasada que no repite."
ruta: "claude-certified-architect"
orden: 15
duracion: "20 min"
video: "15-claude-code-en-ci-cd.mp4"
subtitulos: "/subtitulos/claude-certified-architect/15-claude-code-en-ci-cd.es.vtt"
---

Claude Code en la integración continua, sin nadie delante: la opción -p, un JSON validado que se convierte en comentarios del pull request, un revisor independiente, el contexto con CLAUDE.md y una segunda pasada que no repite.

<p class="guia__nota">Dura 20 min. Los títulos de cada capítulo saltan a ese punto del vídeo.</p>

> **Sobre la demo:** el flujo de GitHub Actions es un ejemplo escrito para el vídeo y **no se ha ejecutado en ningún repositorio**. Las respuestas de Claude que se ven son esquemas nuestros, con la forma que describe la documentación. Lo comprobado en local: el código de la tienda, los dos fallos (con node) y nuestros scripts (filtro, comentarios y tests repetidos).

## Resumen por capítulos

### 1 · Sin nadie delante

<p><button type="button" class="ir-a" data-t="18">▶ Ir a 0:18</button></p>

- Ana abre un pull request con las devoluciones parciales. El equipo quiere que Claude Code revise cada pull request solo y que, además, proponga tests.
- Eso pasa en la **integración continua (CI/CD)**: un servidor que, con cada cambio, ejecuta trabajos sin que nadie los mire (tests, formato, construcción). Añadimos dos trabajos que llaman a Claude Code, y ahí nadie puede contestar una pregunta ni aprobar un permiso.
- **El recorrido:** llega el pull request; el trabajo de CI le pasa a Claude Code el diff, las normas del proyecto y un esquema de lo que tiene que devolver; Claude Code devuelve un JSON; un script nuestro lo convierte en comentarios en línea del pull request, cada uno en su fichero y su línea.
- **Cinco piezas:** ejecutar sin modo interactivo; sacar un JSON validado; que revise una instancia que no escribió el código; darle el contexto del proyecto; y que la segunda pasada no repita hallazgos ni tests.

### 2 · La opción pe

<p><button type="button" class="ir-a" data-t="118">▶ Ir a 1:58</button></p>

- `claude -p` (o `--print`) ejecuta Claude Code **sin modo interactivo**: hace la tarea, escribe el resultado y termina.
- **Tres detalles para un script:** sale con código 0 si todo va bien y con otro si falla, así que el trabajo de CI puede fallar con él; lee la entrada estándar (con un tope de 10 MB), así que el diff se le pasa por ahí; y como el diff le llega hecho, Claude no necesita permiso para ejecutar git.
- **El problema de fondo:** en una sesión interactiva, lo que necesita aprobación te pregunta y espera. La guía de la certificación dice que se usa `-p` para que el trabajo no se quede parado esperando una entrada.
- **Lo que precisa la documentación** a noviembre de 2026: una ejecución con `-p` sin modo de permisos arranca en el modo manual, y lo que pediría aprobación **se deniega**, salvo que una regla, un hook (un programa que Claude Code ejecuta en un momento fijo; vídeo 4) o el propio modo lo permitan. No se queda esperando, pero tampoco puede hacer nada que no le hayas dado.
- **Dale lo justo:** `--allowedTools "Read"` aprueba solo leer ficheros, y `--permission-mode dontAsk` deniega todo lo demás sin preguntar. Es la combinación que propone la documentación para un trabajo de CI cerrado.
- **Un matiz:** si tu programa hace de anfitrión de permisos (por ejemplo, una aplicación con el Agent SDK, la biblioteca para usar Claude Code desde tu código, que contesta cada petición desde una función), la ejecución sí espera su respuesta. Para que no espere existe `--permission-prompts none`: deniega lo que nadie puede contestar y quita las herramientas que preguntan a una persona.
- **Ponle un tope.** En CI nadie está mirando para cortar una ejecución que da vueltas. La guía de la certificación nombra dos opciones, y las dos valen solo con `-p`:
  - `--max-turns` limita los turnos; por defecto no tienen límite.
  - `--max-budget-usd` limita el gasto. Es una estimación, y la última respuesta puede pasarse un poco: deja margen.
- **Si salta un tope, no hay revisión:** hay un error que dice cuál ha sido (`error_max_turns` o `error_max_budget_usd`), y el trabajo tiene que fallar, no publicar una revisión vacía. Comprobado en local con respuestas escritas a mano: con cualquiera de los dos errores, nuestro script falla. No hemos ejecutado Claude Code hasta llegar a un tope.
- El paso del flujo instala Claude Code, saca el diff y llama a `claude -p` con `Read`, `dontAsk`, los dos topes, salida JSON y un esquema. Y con `--bare`, que tiene trampa (capítulo 5).

### 3 · Un JSON que un programa pueda publicar

<p><button type="button" class="ir-a" data-t="287">▶ Ir a 4:47</button></p>

- Por defecto, `-p` escribe texto, y el script necesita saber en qué fichero y línea va cada comentario. `--output-format` admite `text`, `json` y `stream-json` (emite eventos según pasan).
- Con `--output-format json` recibes un objeto con el texto de la respuesta en `result`, el `session_id`, el uso y una estimación del coste calculada en el cliente. Pero `result` sigue siendo texto libre.
- **Para fijar la forma, `--json-schema`** con un esquema. Según la documentación del Agent SDK, la salida se valida contra el esquema y, si no cuadra, se le vuelve a pedir a Claude; si tras varios intentos no lo consigue, el resultado es un error, no datos a medias.
- **Primera trampa:** el objeto validado **no va en `result`**, sino en `structured_output`. Y ese campo puede faltar: si la ejecución termina sin una salida válida (por ejemplo, porque Claude declina la petición), no viene. Compruébalo antes de usarlo.
- El script lo hace en su primera función: si la respuesta viene marcada como error (`is_error`) o sin `structured_output`, el trabajo falla y no se publica nada. **No confundas dos casos:** una lista de hallazgos vacía es válida (el código está bien); no tener respuesta, no.
- **El esquema:** cada hallazgo lleva seis campos obligatorios, y cada uno está porque el script lo usa:

| Campo | Para qué |
|---|---|
| `fichero` y `linea` | Dónde va el comentario |
| `gravedad` (`alta`, `media`, `baja`) | Encabeza el comentario |
| `que_falla` y `por_que` | El texto del comentario |
| `estado` (`nuevo`, `sigue_abierto`, `resuelto`) | La segunda pasada (capítulo 6) |

- Con los hallazgos validados, el script arma **una sola revisión** del pull request con un comentario en línea por hallazgo. Solo comenta en línea lo que cae dentro del diff; lo demás va al resumen de la revisión. El script construye la petición y el flujo la envía.
- **Un JSON que cumple el esquema está bien formado, nada más.** El esquema comprueba que hay fichero, línea y gravedad, no que el fallo exista. Qué hacer con eso, en el vídeo 17.
- **Desde Python, con el Agent SDK:** `output_format={"type": "json_schema", "schema": esquema}`; el paquete lo convierte en `--json-schema`. El resultado llega en `structured_output` del mensaje final, con la misma regla: con error o sin ese campo, es un fallo.

### 4 · Que revise quien no escribió el código

<p><button type="button" class="ir-a" data-t="469">▶ Ir a 7:49</button></p>

- Ana escribió el reembolso en una sesión larga. Pedirle a esa misma sesión que revise parece cómodo, y es justo lo que menos conviene.
- Esa sesión tiene dentro todo el razonamiento que llevó al código (por ejemplo, que bastaba comparar cada línea devuelta con lo comprado) y tiende a dar por bueno lo que ya dio por bueno al escribirlo. La guía de la certificación lo resume así: la sesión que generó el código revisa peor sus cambios que una instancia independiente.
- **La documentación de Claude Code dice lo mismo:** el comando de revisión local revisa el diff en un subagente nuevo (una instancia aparte, con su propio contexto) que nunca vio tu conversación, y una segunda sesión es el revisor independiente más fácil de conseguir. No es que otro agente sea más listo: es que no ha visto cómo pensabas.
- **En CI sale casi gratis:** cada ejecución con `-p` es una sesión nueva que solo ve el diff, las normas que le pases y los ficheros que lea. No lo rompas: nada de pasarle la conversación de Ana ni de reanudar su sesión (vídeo 6).
- **Lo que se espera que encuentre** (ejemplo nuestro; los fallos sí están comprobados con node en la tienda), dos hallazgos de gravedad alta:
  - Si la misma línea viene dos veces en la devolución, cada vez se compara sola con lo comprado: con un puzle comprado de 12,50 € se pueden reembolsar dos, 25 €.
  - Las unidades negativas no se rechazan y el reembolso sale negativo.
- Los dos fallos pasan los cuatro tests que Ana escribió primero, porque ninguno prueba esos casos.
- **Dile qué buscar:** la documentación avisa de que, si pides a un revisor que encuentre problemas, siempre encontrará algo. El prompt le pide fallos de corrección y le dice que no comente el estilo. Los criterios de la tienda salen de su `CLAUDE.md`.

### 5 · El contexto del proyecto

<p><button type="button" class="ir-a" data-t="616">▶ Ir a 10:16</button></p>

- El revisor de CI no sabe nada de la tienda: ni que los importes van en céntimos, ni cómo se escriben los tests, ni qué **fixtures** (datos de prueba compartidos) hay. La guía de la certificación dice que ese contexto va en `CLAUDE.md`: normas de tests, convenciones de fixtures y criterios de revisión. La documentación de GitHub Actions pide lo mismo: un `CLAUDE.md` en la raíz con tus criterios de revisión y tus reglas.
- **El de la tienda** tiene los comandos, la norma de los céntimos y una sección de tests: con `node:test`, sin librerías externas y con el caso en el nombre; qué test vale la pena (una regla de negocio o un caso límite que se puede romper: unidades, importes, envío) y que no se repite un caso cubierto. Los fixtures son los pedidos 1042 y 1043 de `test/fixtures/pedidos.json`. Y los criterios de revisión: importes mal calculados, casos límite sin tratar y errores que se tragan; el estilo, no.
- **Por qué esas líneas:** la regla del vídeo 11, solo lo que Claude no puede deducir del repositorio y por debajo de las 200 líneas. La documentación de GitHub Actions insiste en que sea conciso, porque Claude lo lee en cada ejecución. Sin la línea de los fixtures, cada test inventaría su pedido; sin la del test que vale la pena, llegarían tests de poco valor.
- **La trampa del capítulo, `--bare`:** a noviembre de 2026, la documentación lo recomienda en CI y en scripts. Arranca más rápido porque se salta el descubrimiento automático de hooks, skills (vídeo 12), plugins, servidores MCP (las herramientas externas del vídeo 10), la memoria automática y `CLAUDE.md`. Y avisa de que será el comportamiento por defecto de `-p` en una versión futura.
- **El problema:** sin opciones, `-p` carga `CLAUDE.md` como cualquier sesión; con `--bare`, el mecanismo que pide la guía de la certificación desaparece **sin ningún error**. El revisor arranca sin saber que los importes van en céntimos. Que `CLAUDE.md` se carga siempre en CI ya no es verdad.
- **La solución, pasarlo a mano:** `--append-system-prompt-file CLAUDE.md` añade el fichero al final del prompt de sistema. Un solo fichero, dos caminos: en las sesiones de Ana se carga solo y en CI entra por esta opción.
- **Añadir no es sustituir.** `--append-system-prompt` y su versión con fichero añaden, y conservan las indicaciones de Claude Code para usar herramientas y trabajar con seguridad. `--system-prompt`, a secas, lo sustituye todo. Para revisar código, añade. Sustituir tiene sentido si el agente ya no va a programar, y entonces lo que falte lo pones tú.
- **Por qué aceptar `--bare`:** no solo por velocidad. Sin él, `-p` ejecuta los hooks de los ajustes del proyecto y conecta sus servidores MCP aunque sea una carpeta en la que nunca has confiado, sin preguntar. En un pull request de otra persona, eso es código que no controlas. Con `--bare` decides tú qué entra: los ajustes con `--settings`, los servidores MCP con `--mcp-config` y los agentes con `--agents`.
- **Consecuencias:** `--bare` no usa la sesión de la cuenta de Claude; necesita la clave de la API en el entorno (en el flujo, de un secreto del repositorio). En Python, con `setting_sources=[]` no se cargan los ajustes del disco, y según el propio paquete `CLAUDE.md` solo entra si esa lista incluye el proyecto; por eso las normas van en el prompt de sistema.

### 6 · La segunda pasada no repite

<p><button type="button" class="ir-a" data-t="837">▶ Ir a 13:57</button></p>

- Ana sube un commit: las unidades se acumulan por línea antes de comparar y, si se devuelve todo, se reembolsa también el envío. El trabajo se ejecuta otra vez y el nuevo revisor no sabe qué se dijo en la primera ronda: volvería a señalar las unidades negativas con otro comentario.
- **Lo que pide la guía de la certificación:** al repetir la revisión tras commits nuevos, darle los hallazgos anteriores y pedirle solo los nuevos o los que siguen sin arreglar.
- **Cómo lo hace la demo:** el script deja en cada comentario una marca invisible (un comentario HTML con id, fichero, línea y qué falla). Antes de revisar, el trabajo lee los comentarios del pull request y recoge esas marcas.
- **Esa lista va al final del prompt** con tres instrucciones: cada hallazgo anterior vuelve con su id y estado `sigue_abierto` o `resuelto`; lo que no esté en la lista va como `nuevo`; y nada de la lista vuelve como nuevo aunque haya cambiado de línea. Para eso está el campo `estado`.
- **Lo que se espera de la segunda ronda** (esquema nuestro): el de la línea repetida, resuelto; el de las unidades negativas, abierto; y dos nuevos. Uno es un fallo real del commit: el envío se reembolsa aunque queden líneas sin devolver; si del pedido 1042 se devuelve solo el puzle, salen 18,61 € en vez de 12,50 €. El otro repite lo de las unidades negativas en la misma línea que el abierto.
- **El filtro (código nuestro)** decide con el estado que devuelve el modelo, sin perder nada: solo publica lo nuevo; lo abierto ya tiene su comentario y lo resuelto no se vuelve a publicar; un nuevo en el mismo fichero y línea que algo abierto es un repetido (no se comenta, pero se apunta en el resumen); y un anterior con un id desconocido se publica como nuevo.
- **Resultado** (`probar_local.py` sobre nuestros esquemas): un comentario publicado, el del envío; uno abierto, uno resuelto y un repetido apuntado en el resumen. El trabajo de verdad lo hace la instrucción del prompt; el filtro es una red.
- **Por qué ids y no números de línea:** las líneas se mueven con cada commit. Las unidades negativas estaban en la línea 10 y ahora en la 13; comparando por línea habría parecido un hallazgo nuevo.
- **Precisión con fecha:** a diciembre de 2026, las páginas de Claude Code sobre `-p` y GitHub Actions no traen este patrón de prompt: pasar los hallazgos anteriores es diseño nuestro, siguiendo la guía de la certificación. Lo que sí existe es el servicio gestionado **Code Review**, que lo hace por su cuenta: una revisión posterior se centra en lo que cambió y resuelve sus hilos cuando juzga arreglado el problema.
- **`REVIEW.md`:** Code Review tiene su propio fichero de instrucciones, que solo se usa al revisar código. Ahí dices qué se marca y qué se salta; lo general del proyecto sigue en `CLAUDE.md`. Nuestro paso con `claude -p` no lee ese fichero: sus criterios van en el prompt.
- **Con los tests, lo mismo.** El segundo trabajo propone tests para `importeReembolso`; si no ve los que existen, propondrá otra vez cero unidades o la línea que no está en el pedido. Su prompt le pide leer primero el fichero de tests y no proponer ningún caso cubierto, aunque cambie el nombre o los datos.
- La documentación dice que Claude examina los tests existentes para seguir su estilo, su framework y sus aserciones, y que puede buscar el código no cubierto. Lo de no repetir casos es criterio de la guía de la certificación y lo ponemos nosotros en el prompt.
- **Otra red local** compara los nombres propuestos con los existentes. En nuestro esquema llegan cuatro propuestas; una se llama igual que un test que ya existe («cero unidades no reembolsan nada») y se descarta. Quedan tres. Esa red solo pilla nombres iguales: lo que de verdad evita repetidos es que Claude lea los tests antes de proponer.

### 7 · Repaso y práctica

<p><button type="button" class="ir-a" data-t="1091">▶ Ir a 18:11</button></p>

- **Cuatro ideas:**
  - `-p` ejecuta Claude Code sin modo interactivo, y lo que pediría aprobación se deniega: dale lo justo con `--allowedTools` y ponle un tope de turnos y de gasto.
  - El JSON validado va en `structured_output`, y hay que comprobar que está.
  - `CLAUDE.md` da el contexto, pero con `--bare` no se carga: pásalo con `--append-system-prompt-file`, que añade y no sustituye.
  - Revisa una instancia nueva que, en la segunda pasada, recibe los hallazgos anteriores y los tests que ya existen.
- **Tres preguntas para comprobar que lo tienes:**
  1. Tu revisión en CI empieza a proponer importes con decimales, aunque tu `CLAUDE.md` lo prohíbe. ¿Qué opción miras primero?
  2. La respuesta trae texto en `result` y no trae `structured_output`. ¿Publicas algo?
  3. Tras un commit, un hallazgo antiguo aparece tres líneas más abajo. ¿Por qué no lo identificas por su número de línea?
- **Práctica:** en un repositorio tuyo, monta un paso que ejecute `claude -p` con `--bare`, que le pase tu `CLAUDE.md` con `--append-system-prompt-file`, que solo le permita leer y que tenga un tope de turnos. Pídele hallazgos con un esquema tuyo. Ejecútalo dos veces sobre la misma rama, con un commit entre medias, pasándole en la segunda los hallazgos de la primera, y cuenta cuántos repite.
- **Próximo vídeo:** empieza el bloque de prompts y salida estructurada, con criterios explícitos y ejemplos few-shot.

## Código y comandos

Los ficheros de la demo. El flujo es un ejemplo que no se ha ejecutado en ningún repositorio.

### `.github/workflows/revision-pr.yml` · los dos trabajos del pull request

`revisar` recoge los hallazgos anteriores, revisa el diff con `claude -p` y publica solo lo nuevo; `proponer-tests` propone tests y descarta los que ya existen. Los dos con `--bare`, `CLAUDE.md` pasado a mano, solo lectura, `dontAsk`, un tope de turnos y otro de gasto, y un esquema.

```yaml
name: Claude Code en el PR

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  revisar:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write
    env:
      ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
      GH_TOKEN: ${{ github.token }}
      PR: ${{ github.event.pull_request.number }}
      REPO: ${{ github.repository }}
    steps:
      - uses: actions/checkout@v6

      - name: Hallazgos de las rondas anteriores
        run: |
          gh api "repos/$REPO/pulls/$PR/comments" --jq '.[].body' > textos-del-pr.txt
          gh api "repos/$REPO/pulls/$PR/reviews" --jq '.[].body' >> textos-del-pr.txt
          python3 ci/hallazgos.py anteriores textos-del-pr.txt > anteriores.json

      - name: Revisar el diff con claude -p
        run: |
          curl -fsSL https://claude.ai/install.sh | bash
          export PATH="$HOME/.local/bin:$PATH"
          gh pr diff "$PR" > cambios.diff
          claude --bare -p "$(cat ci/prompt-revision.md anteriores.json)" \
            --append-system-prompt-file CLAUDE.md \
            --allowedTools "Read" --permission-mode dontAsk \
            --max-turns 15 --max-budget-usd 1.00 \
            --output-format json --json-schema "$(cat ci/esquema-hallazgos.json)" \
            < cambios.diff > salida.json

      - name: Publicar solo lo nuevo, en línea
        run: |
          SHA="${{ github.event.pull_request.head.sha }}"
          python3 ci/hallazgos.py publicar salida.json anteriores.json cambios.diff "$SHA" \
            > revision.json
          gh api --method POST "repos/$REPO/pulls/$PR/reviews" --input revision.json

  proponer-tests:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    env:
      ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
    steps:
      - uses: actions/checkout@v6

      - name: Proponer tests para el reembolso
        run: |
          curl -fsSL https://claude.ai/install.sh | bash
          export PATH="$HOME/.local/bin:$PATH"
          claude --bare -p "$(cat ci/prompt-tests.md)" \
            --append-system-prompt-file CLAUDE.md \
            --allowedTools "Read" --permission-mode dontAsk \
            --max-turns 15 --max-budget-usd 1.00 \
            --output-format json --json-schema "$(cat ci/esquema-tests.json)" \
            > propuesta.json
          python3 ci/tests_existentes.py propuesta.json src/devoluciones/reembolso.test.js
```

### `CLAUDE.md` · el contexto de la tienda

Comandos, normas, cómo se escriben los tests, qué fixtures usar y qué mirar en una revisión.

````markdown
# Tienda

Tienda de juguete del curso: carrito, envío, devoluciones y tickets.

## Comandos

- Todos los tests: `npm test` (es `node --test`).
- Un solo fichero: `node --test src/devoluciones/reembolso.test.js`.

## Normas de todo el proyecto

- Los importes van en céntimos, como enteros. Nunca decimales.
- Los textos que ve el cliente, en español y de usted.

## Tests

- Con `node:test` y `node:assert/strict`. Sin librerías externas.
- Cada módulo tiene sus tests al lado, en un `.test.js`. El nombre del test dice el caso.
- Vale la pena un test que comprueba una regla de negocio o un caso límite que puede romperse:
  unidades, importes, envío. No escribas tests de constantes ni de lo que ya cubre otro.
- Un caso, un test. Otro test con los mismos datos y la misma regla no añade nada.
- Fixtures: `test/fixtures/pedidos.json`, con los pedidos 1042 y 1043 (líneas y envío).
  Usa esos pedidos; no inventes otros dentro del test.

## Revisión de código

- Lo que importa: importes mal calculados, casos límite sin tratar, errores que se tragan.
- El estilo no se comenta en la revisión.
````

### `ci/prompt-revision.md` · el prompt del revisor

Qué buscar, qué no comentar y qué hacer con los hallazgos anteriores, que el flujo pega al final.

```markdown
Revisa el diff de este PR de la tienda. Puedes leer los ficheros del repositorio para
entender el contexto, pero no cambies nada.

Busca fallos de corrección: importes mal calculados, casos límite sin tratar, errores que
se tragan. No comentes estilo. Cada hallazgo lleva fichero, línea en la versión nueva del
fichero, gravedad, qué falla y por qué importa.

Al final tienes los hallazgos de las rondas anteriores, cada uno con su id. Puede ser una
lista vacía.

- Cada hallazgo anterior vuelve con su id y con estado "sigue_abierto" o "resuelto".
- Lo que encuentres y no esté en esa lista va con estado "nuevo" y sin id.
- No devuelvas como nuevo algo que ya está en la lista, aunque haya cambiado de línea.

Hallazgos anteriores:
```

### `ci/esquema-hallazgos.json` · la forma de la respuesta

```json
{
  "type": "object",
  "properties": {
    "hallazgos": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "id": { "type": "string" },
          "fichero": { "type": "string" },
          "linea": { "type": "integer" },
          "gravedad": { "type": "string", "enum": ["alta", "media", "baja"] },
          "estado": { "type": "string", "enum": ["nuevo", "sigue_abierto", "resuelto"] },
          "que_falla": { "type": "string" },
          "por_que": { "type": "string" }
        },
        "required": ["fichero", "linea", "gravedad", "estado", "que_falla", "por_que"],
        "additionalProperties": false
      }
    }
  },
  "required": ["hallazgos"],
  "additionalProperties": false
}
```

### `ci/hallazgos.py` · leer la salida y filtrar lo repetido

Las dos funciones clave del script. `leer_salida` falla si no hay `structured_output`; `filtrar` reparte la respuesta y solo lo de `publicar` se convierte en comentarios.

```python
class SinSalida(Exception):
    """claude -p terminó sin un JSON validado: el trabajo tiene que fallar."""


def leer_salida(salida: dict) -> dict:
    """El JSON validado va en structured_output, no en result. Y puede faltar."""
    if salida.get("is_error") or salida.get("structured_output") is None:
        raise SinSalida(f"sin structured_output (subtype: {salida.get('subtype')})")
    return salida["structured_output"]


def repetido(hallazgo: dict, otros: list[dict]) -> bool:
    """Mismo fichero y misma línea que uno que sigue abierto: es el mismo hallazgo."""
    return any(
        o["fichero"] == hallazgo["fichero"] and o["linea"] == hallazgo["linea"] for o in otros
    )


def filtrar(previos: list[dict], hallazgos: list[dict]) -> dict:
    """Reparte la respuesta en grupos. Solo «publicar» se convierte en comentarios."""
    ids = {p["id"] for p in previos}
    # Un anterior que no conocemos (o sin id) se trata como nuevo: así no se pierde.
    hallazgos = [h if h["estado"] == "nuevo" or h.get("id") in ids
                 else {**h, "estado": "nuevo"} for h in hallazgos]
    grupos = {"publicar": [], "siguen_abiertos": [], "resueltos": [], "repetidos": []}
    abiertos = [h for h in hallazgos if h["estado"] == "sigue_abierto"]
    for h in hallazgos:
        if h["estado"] == "resuelto":
            grupos["resueltos"].append(h)
        elif h["estado"] == "sigue_abierto":
            grupos["siguen_abiertos"].append(h)
        elif repetido(h, abiertos):
            grupos["repetidos"].append(h)
        else:
            grupos["publicar"].append(h)
    contestados = {h.get("id") for h in hallazgos}
    grupos["sin_respuesta"] = [p for p in previos if p["id"] not in contestados]
    return grupos
```

Cada comentario publicado lleva al final una marca invisible con la que la siguiente ronda recoge los hallazgos anteriores:

```text
<!-- hallazgo {"id": "r1-2", "fichero": "src/devoluciones/reembolso.js", "linea": 10, "que_falla": "Las unidades negativas no se rechazan"} -->
```

### `ci/prompt-tests.md` · proponer tests sin repetir

```markdown
Propón tests para importeReembolso, en src/devoluciones/reembolso.js.
No escribas ningún fichero.

Antes, lee los tests que ya existen en src/devoluciones/reembolso.test.js. No propongas
ningún caso que ya esté cubierto ahí, aunque le pongas otro nombre o cambies los datos.

Sigue las normas de tests y usa los fixtures que dice el CLAUDE.md. Para cada test: nombre,
qué comprueba, por qué vale la pena y qué fixture usa. Si no hay nada valioso que añadir,
devuelve la lista vacía.
```

### `revisar_sdk.py` · lo mismo con el Agent SDK

Sin ejecutar contra Claude, y sin la elección de modelo. Sin ajustes del disco (y por tanto sin `CLAUDE.md`), las normas van añadidas al prompt de sistema; el esquema, en `output_format`.

```python
def opciones() -> ClaudeAgentOptions:
    esquema = json.loads((TIENDA / "ci/esquema-hallazgos.json").read_text(encoding="utf-8"))
    normas = (TIENDA / "CLAUDE.md").read_text(encoding="utf-8")
    return ClaudeAgentOptions(
        cwd=TIENDA,
        setting_sources=[],  # sin ajustes del disco, y por tanto sin CLAUDE.md
        system_prompt={"type": "preset", "preset": "claude_code", "append": normas},
        allowed_tools=["Read"],
        permission_mode="dontAsk",
        max_turns=10,
        output_format={"type": "json_schema", "schema": esquema},
    )


def validar(resultado: ResultMessage | None) -> dict:
    """Sin structured_output, o con is_error, no hay revisión: es un fallo."""
    if resultado is None:
        raise RuntimeError("la sesión terminó sin mensaje de resultado")
    if resultado.is_error or resultado.structured_output is None:
        raise RuntimeError(f"sin structured_output (subtype: {resultado.subtype})")
    return resultado.structured_output
```

## Fuentes

- [Ejecutar Claude Code desde programas (`-p`)](https://code.claude.com/docs/en/headless): código de salida, entrada estándar, `--bare`, `--output-format`, `--json-schema`, `structured_output`, `--allowedTools`, `dontAsk` y `--permission-prompts none`.
- [Referencia de la línea de comandos](https://code.claude.com/docs/en/cli-reference): todas las opciones usadas en el flujo.
- [Modos de permisos](https://code.claude.com/docs/en/permission-modes): con qué modo arranca una sesión y qué pasa con lo denegado en `claude -p` y en el Agent SDK.
- [Salidas estructuradas en el Agent SDK](https://code.claude.com/docs/en/agent-sdk/structured-outputs): `output_format`, `structured_output`, reintentos y errores.
- [Buenas prácticas](https://code.claude.com/docs/en/best-practices): `CLAUDE.md` corto, comprobaciones, revisores independientes y ejecutar Claude desde un script.
- [GitHub Actions](https://code.claude.com/docs/en/github-actions) y [GitLab CI/CD](https://code.claude.com/docs/en/gitlab-ci-cd): normas del proyecto en `CLAUDE.md` e instalación en el trabajo.
- [Code Review](https://code.claude.com/docs/en/code-review), [personalizarlo](https://code.claude.com/docs/en/code-review-customize) (`REVIEW.md`), [revisiones de pull requests](https://code.claude.com/docs/en/code-review-pull-requests) y [revisión local](https://code.claude.com/docs/en/code-review-local): qué cubre una revisión posterior y el revisor en un subagente nuevo.
- [Flujos de trabajo habituales](https://code.claude.com/docs/en/common-workflows) (trabajar con tests) y [memoria](https://code.claude.com/docs/en/memory) (tamaño de `CLAUDE.md`).
- Vídeos relacionados de la serie: 6 (continuar o no una sesión), 11 (`CLAUDE.md`), 12 (`allowed-tools` en ejecuciones sin interacción) y 17 (un JSON bien formado no es un hallazgo cierto).

## Transcripción

<details>
<summary>Ver la transcripción de la locución</summary>

Texto de la locución tal como se dice en el vídeo (los nombres de fichero y de campo se leen en voz alta: «punto md» es <code>.md</code>).

**1 · Sin nadie delante**

En los últimos vídeos, Ana ha trabajado con Claude Code en la tienda: planificó las devoluciones parciales con reembolso, las refinó con tests y ahora abre un pull request. Hasta aquí, siempre había alguien delante de la terminal. Hoy no. El equipo quiere que cada pull request lo revise Claude Code solo, y que además proponga tests.

Eso pasa en la integración continua, ce i ce de: un servidor que, con cada cambio, ejecuta trabajos sin que nadie los mire. Pasa los tests, comprueba el formato, construye. Vamos a añadir dos trabajos más, que llaman a Claude Code. Y ahí nadie puede contestar una pregunta ni aprobar un permiso.

Este es el recorrido. Llega el pull request. El trabajo de ce i le pasa el diff a Claude Code, junto con las normas del proyecto y un esquema de lo que tiene que devolver. Claude Code devuelve un JSON. Un script nuestro lo lee y lo convierte en comentarios en línea del pull request, cada uno en el fichero y la línea que toca.

Hoy vamos a ver cinco piezas de ese recorrido. Cómo se ejecuta Claude Code sin modo interactivo. Cómo se saca un JSON validado que un programa pueda publicar. Por qué conviene que revise una instancia que no escribió el código. Cómo se le da el contexto del proyecto. Y cómo se consigue que la segunda pasada no repita hallazgos ni tests.

Una advertencia antes de empezar. El flujo que vas a ver es un ejemplo escrito para el vídeo y no se ha ejecutado en ningún repositorio. Las respuestas de Claude que salen en pantalla son esquemas nuestros, con la forma que describe la documentación. Lo que sí se ha comprobado es el código de la tienda y el de nuestros scripts.

**2 · La opción pe**

Normalmente, Claude Code es una conversación en la terminal: tú escribes, él responde, tú vuelves a escribir. Para un trabajo de ce i eso no sirve. Por eso existe la opción pe, que también se puede escribir print. Se añade a cualquier comando claude y lo ejecuta sin modo interactivo: hace la tarea, escribe el resultado y termina.

Para un script, tres detalles importan. Sale con código cero si todo va bien y con otro si falla, así que el trabajo de ce i puede fallar con él. Lee la entrada estándar, con un tope de diez megabytes, así que el diff se le pasa por ahí. Y, como el diff le llega ya hecho, Claude no necesita permiso para ejecutar git.

Ahora, el problema de fondo. En una sesión interactiva, cuando Claude quiere hacer algo que necesita aprobación, como editar un fichero o ejecutar un comando, te pregunta y espera. En ce i no hay nadie para contestar. La guía de la certificación lo plantea así: se usa la opción pe para que el trabajo no se quede parado esperando una entrada.

A noviembre de dos mil veintiséis, la documentación precisa qué pasa con esas peticiones. Una ejecución con la opción pe, sin modo de permisos, arranca en el modo manual. Lo que pediría aprobación no se pregunta: se deniega, salvo que una regla, un hook o el propio modo lo permitan. No se queda esperando, pero tampoco puede hacer nada que no le hayas dado.

Así que hay que darle lo justo. Con allowed tools le das la lista de herramientas que se aprueban solas. Nuestro revisor solo necesita leer ficheros del repositorio, así que le damos Read y nada más. Y con permission mode dont ask, todo lo demás se deniega sin preguntar. La documentación propone justo esa combinación para un trabajo de ce i cerrado.

Queda un matiz que conviene conocer. Si tu programa hace de anfitrión de permisos, por ejemplo una aplicación con el Agent SDK que contesta cada petición desde una función, la ejecución sí espera esa respuesta. Para que no espere, existe permission prompts none: deniega lo que nadie puede contestar y quita las herramientas que preguntan a una persona.

Falta ponerle un tope. En ce i nadie está mirando para cortar una ejecución que da vueltas. La guía nombra dos opciones, y las dos valen solo con la opción pe. Max turns limita los turnos, que por defecto no tienen límite. Y max budget u ese de limita el gasto. Es una estimación y la última respuesta puede pasarse un poco, así que deja margen. Si salta un tope, no hay revisión: hay un error que dice cuál ha sido, y el trabajo tiene que fallar, no publicar una revisión vacía.

Con todo eso, este es el paso del flujo de GitHub Actions de la demo. Instala Claude Code, saca el diff del pull request y llama a claude con la opción pe. Lleva allowed tools con Read, el modo dont ask, los dos topes, la salida en JSON y un esquema. Y una opción, bare, que dejamos para el capítulo cinco, porque tiene trampa.

**3 · Un JSON que un programa pueda publicar**

Por defecto, la opción pe escribe texto. Para una persona está bien, pero nuestro script necesita saber en qué fichero y en qué línea va cada comentario, y eso no se saca de un párrafo. La opción output format admite tres valores: texto, que es el de siempre, JSON y stream JSON, que va emitiendo eventos según pasan.

Con output format JSON recibes un solo objeto. Lleva el texto de la respuesta en el campo result, el session id, el uso, y una estimación del coste calculada en el cliente. Es útil, pero result sigue siendo texto libre: Claude puede escribir los hallazgos como le parezca, y tu script volvería a tener que interpretar frases.

Para fijar la forma se añade JSON schema, con un esquema que la salida tiene que cumplir. La documentación del Agent SDK cuenta cómo funciona: la salida se valida contra el esquema y, si no cuadra, se le vuelve a pedir a Claude. Si tras varios intentos no lo consigue, el resultado es un error, no unos datos a medias.

Y aquí está la primera trampa. El objeto validado no va en result. A noviembre de dos mil veintiséis, la documentación lo pone en otro campo, structured output. Y ese campo puede faltar: si la ejecución termina sin una salida válida, por ejemplo porque Claude declina la petición, la respuesta no lo trae. Antes de usarlo, hay que comprobar que está.

Nuestro script lo hace en su primera función. Si la respuesta viene marcada como error, o no trae structured output, el trabajo falla y no se publica nada. Ojo con no confundir dos casos: una lista de hallazgos vacía es una respuesta válida, el código está bien. Lo que no es válido es no tener respuesta.

Ahora, el esquema. Cada hallazgo lleva seis campos obligatorios, y cada uno está ahí porque el script que publica lo usa. Fichero y línea dicen dónde va el comentario. La gravedad, alta, media o baja, encabeza el comentario. Qué falla y por qué forman su texto. Y el estado sirve para la segunda pasada, que veremos en el capítulo seis.

Con los hallazgos ya validados, el script construye una sola revisión del pull request, con un comentario en línea por hallazgo. Solo comenta en línea lo que cae dentro del diff. Si un hallazgo apunta a una línea que el pull request no toca, va al resumen de la revisión. El script construye la petición, y el flujo la envía.

Un aviso que no hay que perder de vista. Un JSON que cumple el esquema está bien formado, nada más. El esquema comprueba que hay fichero, línea y gravedad, no que el fallo exista. Un hallazgo puede tener la forma perfecta y estar equivocado. Qué hacer con eso lo vemos en el vídeo diecisiete.

Lo mismo se puede hacer desde Python, con el Agent SDK. Pasas output format con el tipo JSON schema y tu esquema, y el paquete lo convierte en la opción JSON schema de la línea de comandos. El resultado llega en el mensaje final, en su campo structured output. Y la regla es la misma: si viene marcado como error o sin ese campo, es un fallo.

**4 · Que revise quien no escribió el código**

Ana escribió el reembolso con Claude Code en una sesión larga: el plan, los tests primero, los ajustes. Al final, lo cómodo sería pedirle a esa misma sesión que revise lo que ha hecho. Ya conoce el código, ya sabe qué se buscaba. Parece la revisora ideal, y es justo la que menos conviene.

Esa sesión tiene dentro todo el razonamiento que llevó al código. Decidió, por ejemplo, que bastaba con comparar cada línea devuelta con lo que se compró. Al revisar, lee el código con esa misma idea en la cabeza, y tiende a dar por bueno lo que ya dio por bueno al escribirlo. La guía lo resume así: la sesión que generó el código revisa peor sus propios cambios que una instancia independiente.

La documentación de Claude Code dice lo mismo con otras palabras. El comando de revisión local revisa el diff en un subagente nuevo, que nunca vio tu conversación, y por eso no le arrastra el razonamiento que produjo el código. Y añade que una segunda sesión es el revisor independiente más fácil de conseguir. No es que otro agente sea más listo: es que no ha visto cómo pensabas.

En ce i esto sale casi gratis. Cada ejecución con la opción pe es una sesión nueva, que solo ve el diff, las normas que le pases y los ficheros que lea. Lo que no hay que hacer es romperlo: nada de pasarle la conversación de Ana ni de reanudar su sesión. En el vídeo seis vimos qué hace cada forma de continuar una sesión; aquí no toca ninguna.

¿Y qué puede ver ese revisor que Ana no vio? En nuestro ejemplo, esperamos dos hallazgos de gravedad alta. Uno: si la misma línea viene dos veces en la devolución, cada vez se compara sola con lo comprado. Con un puzle comprado, de doce euros con cincuenta, se pueden reembolsar dos: veinticinco euros. Dos: las unidades negativas no se rechazan, y el reembolso sale negativo.

Los dos fallos pasan los cuatro tests que Ana escribió primero, porque ninguno prueba esos casos. Esto no lo hemos visto en una ejecución de Claude: es lo que se espera que encuentre, y los dos fallos sí están comprobados en la tienda. Es justo lo que se le escapa a quien escribió el código con una idea fija de cómo se devuelve un pedido.

Una cosa más sobre el revisor. La documentación avisa de que, si le pides a un revisor que encuentre problemas, siempre encontrará algo. Por eso nuestro prompt le dice qué buscar, fallos de corrección, y qué no comentar, el estilo. Y los criterios de la tienda los saca de su claude punto eme de, que es lo siguiente.

**5 · El contexto del proyecto**

El revisor de ce i no sabe nada de la tienda. No sabe que los importes van en céntimos, ni cómo se escriben los tests, ni qué fixtures hay. La guía dice que la forma de darle ese contexto es claude punto eme de: normas de tests, convenciones de fixtures y criterios de revisión. Y la documentación de GitHub Actions dice lo mismo: crea un claude punto eme de en la raíz del repositorio con tus criterios de revisión y tus reglas.

Este es el de la tienda. Tiene los comandos, la norma de los céntimos y una sección de tests. Dice que se escriben con node test, sin librerías externas, y que el nombre del test dice el caso. Dice qué hace que un test valga la pena: una regla de negocio o un caso límite que se puede romper, como unidades, importes o envío. Y que no se repite un caso ya cubierto.

Y dice qué fixtures hay: un fichero de pedidos, con los pedidos mil cuarenta y dos y mil cuarenta y tres, y que se usen esos en vez de inventar otros dentro de cada test. Al final, los criterios de revisión: importes mal calculados, casos límite sin tratar y errores que se tragan. El estilo, no.

¿Por qué esas líneas y no otras? Por la regla que ya vimos en el vídeo once: solo lo que Claude no puede deducir del repositorio, y por debajo de las doscientas líneas. La documentación de GitHub Actions insiste: mantenlo conciso, porque Claude lo lee en cada ejecución. Sin la línea de los fixtures, cada test inventaría su pedido. Sin la del test que vale la pena, llegarían tests de poco valor.

Ahora, la trampa del capítulo. A noviembre de dos mil veintiséis, la documentación recomienda añadir la opción bare en ce i y en los scripts. Arranca más rápido porque se salta el descubrimiento automático de hooks, skills, plugins, servidores MCP, la memoria automática y claude punto eme de. Y avisa de que será el comportamiento por defecto de la opción pe en una versión futura.

¿Ves el problema? Sin opciones, la opción pe carga claude punto eme de como cualquier sesión. Pero con bare, el mecanismo que pide la guía desaparece, y sin ningún error. El revisor arranca sin saber que los importes van en céntimos, y nadie se entera. Que claude punto eme de se carga siempre en ce i ya no es verdad.

La solución es pasarlo a mano. Append system prompt file añade un fichero al final del prompt de sistema, y en nuestro paso le pasamos el mismo claude punto eme de. Un solo fichero, dos caminos: en las sesiones de Ana se carga solo, y en ce i entra por esta opción. Fíjate en el nombre. Append añade, y conserva las indicaciones de Claude Code para usar herramientas y trabajar con seguridad. System prompt, a secas, lo sustituye todo. Para revisar código, añade. Sustituir tiene sentido si el agente ya no va a programar, y entonces lo que falte lo pones tú.

¿Y por qué aceptar bare, si obliga a esto? Por algo más que la velocidad. Sin bare, una ejecución con la opción pe ejecuta los hooks de los ajustes del proyecto y conecta los servidores MCP del repositorio, aunque sea una carpeta en la que nunca has confiado, y sin preguntar. En un pull request de otra persona, eso es código que no controlas. Con bare decides tú qué entra: los ajustes, los servidores MCP o los agentes se pasan a mano, cada uno con su opción.

Una consecuencia práctica: bare no usa la sesión de la cuenta de Claude. Necesita la clave de la API en el entorno, que en el flujo sale de un secreto del repositorio. Y la versión en Python sigue la misma idea. Con setting sources vacío no se cargan los ajustes del disco, y según el propio paquete claude punto eme de solo entra si esa lista incluye el proyecto. Así que las normas se le pasan en el prompt de sistema.

**6 · La segunda pasada no repite**

Ana lee los dos comentarios y sube un commit. Ahora las unidades se acumulan por línea antes de comparar, y de paso, si se devuelve todo, se reembolsa también el envío. El pull request cambia y el trabajo se ejecuta otra vez. Sin hacer nada más, el nuevo revisor no sabe qué se dijo en la primera ronda. Volvería a señalar las unidades negativas, con otro comentario, y el pull request se llenaría de repetidos.

La guía pide lo siguiente: al repetir la revisión tras commits nuevos, darle los hallazgos anteriores y pedirle solo los nuevos o los que siguen sin arreglar. Para eso, nuestro script dejó en cada comentario una marca que no se ve, con el identificador, el fichero, la línea y qué falla. Antes de revisar, el trabajo lee los comentarios del pull request y recoge esas marcas.

Esa lista va pegada al final del prompt, con tres instrucciones. Cada hallazgo anterior vuelve con su identificador y con un estado: sigue abierto o resuelto. Lo que encuentre y no esté en la lista va como nuevo. Y nada que ya esté en la lista vuelve como nuevo, aunque haya cambiado de línea. Por eso el esquema tiene el campo estado.

Lo que se espera de la segunda ronda, en nuestro esquema, es esto. El de la línea repetida, resuelto. El de las unidades negativas, sigue abierto. Y dos nuevos. Uno es un fallo real del commit: el envío se reembolsa aunque queden líneas sin devolver. Si del pedido mil cuarenta y dos se devuelve solo el puzle, salen dieciocho euros con sesenta y uno en vez de doce con cincuenta. El otro es otra vez lo de las unidades negativas, en la misma línea que el que sigue abierto.

Aquí entra el filtro, que es código nuestro. Decide con el estado que devuelve el modelo, pero no deja que se pierda nada. Solo se publica lo nuevo. Lo que sigue abierto ya tiene su comentario, y lo resuelto no se vuelve a publicar. Un nuevo en el mismo fichero y la misma línea que algo abierto se trata como repetido: no se comenta, pero se apunta en el resumen. Y un anterior con un identificador que no conocemos se publica como nuevo.

Resultado de la segunda ronda: un comentario publicado, el del envío. Uno sigue abierto, uno resuelto y uno repetido, que queda apuntado en el resumen. Es una red sencilla: el trabajo de verdad lo hace la instrucción del prompt. Fíjate en por qué se usan identificadores y no números de línea. Las líneas se mueven con cada commit: las unidades negativas estaban en la línea diez y ahora están en la trece. Comparando por línea, habría parecido un hallazgo nuevo.

Y una precisión con fecha. A diciembre de dos mil veintiséis, la documentación de la opción pe y de GitHub Actions no trae este patrón: pasar los hallazgos anteriores es diseño nuestro, siguiendo la guía. El servicio gestionado Code Review sí lo hace por su cuenta: se centra en lo que cambió desde la revisión anterior. Y tiene su propio fichero de instrucciones, review punto eme de, que solo se usa al revisar código: ahí dices qué se marca y qué se salta. Lo general del proyecto sigue en claude punto eme de. Nuestro paso no lee ese fichero: sus criterios van en el prompt.

Con los tests pasa lo mismo. El segundo trabajo propone tests para importe reembolso. Si no ve los que ya existen, lo normal es que proponga otra vez cero unidades, o una línea que no está en el pedido. Por eso su prompt le pide leer primero el fichero de tests existente, y no proponer ningún caso que ya esté cubierto, aunque le cambie el nombre o los datos.

La documentación habla de los tests existentes de otra forma: dice que Claude los examina para seguir su estilo, su framework y sus aserciones, y que puede buscar el código que no está cubierto. Lo de no repetir casos no lo dice con esas palabras: es el criterio de la guía, y lo ponemos nosotros en el prompt.

El claude punto eme de completa el encargo: con qué se escriben los tests, qué test vale la pena y qué fixtures usar. Y detrás va otra red local, que compara los nombres propuestos con los existentes. En nuestro esquema llegan cuatro propuestas: una se llama igual que un test que ya existe, cero unidades no reembolsan nada, y se descarta. Quedan tres nuevas.

Esa red solo pilla nombres iguales. Un caso repetido con otro nombre pasaría. Lo que de verdad evita los repetidos es que Claude lea los tests antes de proponer. El script solo está para que, si se le escapa uno con el mismo nombre, no llegue al pull request.

**7 · Repaso y práctica**

Cuatro ideas para llevarte. La opción pe ejecuta Claude Code sin modo interactivo, y hoy lo que pediría aprobación se deniega, así que dale lo justo con allowed tools y ponle un tope de turnos y de gasto. El JSON validado va en structured output, y hay que comprobar que está. Claude punto eme de da el contexto, pero con bare no se carga: pásalo con append system prompt file. Y revisa una instancia nueva, que en la segunda pasada recibe los hallazgos anteriores y los tests que ya existen.

Tres preguntas para comprobar que lo tienes. Una: tu revisión en ce i empieza a proponer importes con decimales, aunque tu claude punto eme de lo prohíbe; ¿qué opción miras primero? Dos: la respuesta trae texto en result y no trae structured output; ¿publicas algo? Tres: tras un commit, un hallazgo antiguo aparece tres líneas más abajo; ¿por qué no lo identificas por su número de línea?

La práctica. En un repositorio tuyo, monta un paso que ejecute claude con la opción pe y bare, que le pase tu claude punto eme de con append system prompt file, que solo le permita leer y que tenga un tope de turnos. Pídele hallazgos con un esquema tuyo. Ejecútalo dos veces sobre la misma rama, con un commit entre medias, pasándole en la segunda los hallazgos de la primera. Y cuenta cuántos repite.

En el siguiente vídeo, el dieciséis, abrimos un bloque nuevo: prompts y salida estructurada. Empezamos por los criterios explícitos y los ejemplos few shot.

</details>

