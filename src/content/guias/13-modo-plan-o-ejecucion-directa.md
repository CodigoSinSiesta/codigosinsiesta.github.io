---
title: "Vídeo 13 · Modo plan o ejecución directa"
description: "Cuándo pedir a Claude Code un plan antes de tocar nada y cuándo dejarle ir directo, qué hace de verdad el modo plan, cómo apartar la exploración larga en el subagente Explore y cómo se pasa de un plan aprobado a ejecutarlo."
ruta: "claude-certified-architect"
orden: 13
duracion: "19 min"
video: "13-modo-plan-o-ejecucion-directa.mp4"
subtitulos: "/subtitulos/claude-certified-architect/13-modo-plan-o-ejecucion-directa.es.vtt"
---

Cuándo pedir a Claude Code un plan antes de tocar nada y cuándo dejarle ir directo, qué hace de verdad el modo plan, cómo apartar la exploración larga en el subagente Explore y cómo se pasa de un plan aprobado a ejecutarlo.

<p class="guia__nota">Dura 19 min. Los títulos de cada capítulo saltan a ese punto del vídeo.</p>

> **Sobre la demo:** nada se ha ejecutado contra Claude. El cambio directo, el resumen de Explore y el plan de las devoluciones son **lo que se espera**, escritos por nosotros; el menú de aprobación y el diagrama de decisión son esquemas nuestros, no capturas. Lo único ejecutado, en local y sin Claude: los tests de la tienda (7 de 7, y 8 de 8 con el cambio directo) y la comprobación de que el plan trae sus secciones.

## Resumen por capítulos

### 1 · Dos encargos, el mismo día

<p><button type="button" class="ir-a" data-t="18">▶ Ir a 0:18</button></p>

- Ana tiene dos encargos. Uno pequeño: `calcularEnvio` acepta un total de compra negativo y no debería. Otro grande: **devoluciones parciales**, que el cliente devuelva solo parte del pedido y recupere su dinero.
- Los dos se pueden pedir igual. Con el primero sale bien. Con el segundo, Claude puede elegir un enfoque, cambiar media tienda y que no fuera el que Ana quería: toca deshacerlo todo.
- **Dos preguntas deciden casi siempre:**
  1. ¿Cuántos sitios toca el cambio?
  2. ¿Hay más de una forma razonable de hacerlo?
- Un sitio y una sola forma sensata: **ejecución directa**. Varios sitios o elegir entre diseños: **primero un plan**.

| Encargo | Sitios | Diseños | Decisión |
|---|---|---|---|
| Rechazar un total negativo | Una función de un fichero, con su test | Uno: se rechaza y ya está | Directo |
| Devoluciones parciales | Devoluciones y tickets, quizá envío | Dos formas razonables de guardar el reembolso | Modo plan |

- **La guía de la certificación** reserva el modo plan para tareas complejas: cambios grandes, varios enfoques válidos, decisiones de arquitectura o muchos ficheros (reorganizar un módulo, una migración que toca todo el código, elegir entre dos integraciones). La ejecución directa, para cambios sencillos y acotados, como añadir una comprobación a una función.
- **De dónde sale ese criterio:** a noviembre de 2026, la documentación de Claude Code no trae esa lista. Dice que el modo plan sirve para explorar el código antes de cambiarlo y revisar los cambios antes de que lleguen al disco, y presenta `/plan` como lo que usas antes de un cambio grande. El criterio de la guía de la certificación es coherente con eso, pero es suyo.
- **Por qué importa la segunda pregunta:** las buenas prácticas dicen que, si te importa cuál de dos enfoques razonables elige Claude, se lo digas, porque eso no lo puede leer en el código. El plan es el momento de sacar tu preferencia.

### 2 · El encargo directo

<p><button type="button" class="ir-a" data-t="179">▶ Ir a 2:59</button></p>

- Ejecución directa no es pedirlo de cualquier manera: es pedirlo bien y dejar que Claude haga el cambio de una vez, sin una fase de diseño.
- **Pedirlo bien, en tres partes** (de la documentación): el **fichero**, el **síntoma** y **qué significa arreglado**. Aquí: en `src/envio/envio.js`, `calcularEnvio` acepta un total negativo; tiene que rechazarlo con un error, como ya rechaza una zona desconocida.
- **Cómo trabajar:** primero un test que falle con -100 céntimos, después el arreglo. Arreglado: el test nuevo pasa y los siete de antes siguen pasando. Es la receta de la documentación para un fallo concreto: un test que lo reproduzca y luego el arreglo.
- **El cambio que se espera** (escrito por nosotros): una línea en la función y un test al lado. Con el cambio aplicado pasan los ocho tests; eso sí está comprobado en local.
- **Por qué aquí un plan sobra:** no hay nada que explorar (el fichero está nombrado), nada que decidir (el comportamiento está en el encargo) y deshacer una línea cuesta poco. Un plan solo añadiría una ronda de lectura y aprobación.
- Lo mismo vale para un fallo en un solo fichero con la traza delante o una condición nueva en una función que ya existe. La documentación lo dice así: un cambio rápido y localizado se hace en la conversación principal.

### 3 · Qué hace el modo plan

<p><button type="button" class="ir-a" data-t="289">▶ Ir a 4:49</button></p>

- **Una idea muy extendida y no del todo cierta:** que en el modo plan Claude no ejecuta nada. En realidad lee ficheros, busca, ejecuta comandos para explorar y escribe un plan. Lo que no hace es **editar tu código**: las ediciones esperan a que apruebes el plan.
- **Quién decide qué comandos se ejecutan mientras planifica:** si tienes el modo automático, un clasificador revisa cada comando; si no, los que no son de solo lectura te piden permiso uno a uno. El ajuste `useAutoModeDuringPlan`, activo por defecto, elige entre las dos cosas.
- El **modo automático** es, a noviembre de 2026, el modo en que arrancan las sesiones nuevas de la terminal y de VS Code: un segundo modelo revisa las acciones antes de ejecutarlas. No es el tema de hoy.
- **Cuatro maneras de entrar en el modo plan:**

| Cómo | Cuándo |
|---|---|
| `Shift+Tab` hasta que la barra diga `plan mode on` | En una sesión abierta |
| `/plan <descripción>` | Entra y empieza con esa tarea |
| `claude --permission-mode plan` | Al arrancar |
| `permissions.defaultMode` a `"plan"` en `.claude/settings.json` | Para todo un proyecto |

- **Claude también puede entrar solo:** tiene una herramienta para pasar al modo plan (`EnterPlanMode`) y otra para presentar el plan (`ExitPlanMode`). Esa segunda sí pide permiso, porque presentarla es pedirte que lo apruebes.
- **Por qué merece la pena:** si Claude elige mal el diseño y lo implementa en cuatro ficheros con sus tests, deshacerlo es caro; si lo elige mal en un plan, lo corriges en un párrafo. El modo plan pone la decisión cara antes del trabajo caro.

### 4 · Explorar sin llenar la conversación

<p><button type="button" class="ir-a" data-t="416">▶ Ir a 6:56</button></p>

- Antes de planificar, Ana necesita saber dónde se calculan los importes y dónde se leen las fechas de entrega. Eso es abrir muchos ficheros, y casi todo lo leído no hará falta después.
- En la conversación principal, cada fichero abierto se queda para el resto de la sesión, porque cada petición vuelve a mandar la conversación entera.
- **Explore** es un subagente que trae Claude Code. Como vimos en el vídeo 2, un **subagente** trabaja en su propia conversación: recibe un encargo, trabaja aparte y devuelve un resultado. Explore es rápido, de solo lectura y pensado para buscar y entender código; tiene prohibidas las herramientas de escribir y editar.
- **El encargo de Ana**, antes de entrar en el modo plan: que Explore averigüe dónde se calculan o formatean importes y dónde se leen las fechas de entrega; que Claude espere su resultado y le devuelva solo un resumen corto (fichero, función y una línea por cada uno), sin editar nada.
- **Tres niveles de detalle** para Explore: `quick` (una búsqueda concreta), `medium` (equilibrado) y `very thorough` (análisis completo).
- **El resumen que se espera cabe en cuatro líneas:** los importes se calculan en el carrito y en el envío, salen de la tabla de tarifas y se escriben en euros en el ticket; las fechas solo se leen en la función que dice si un pedido aún se puede devolver.
- **Un detalle que da sorpresas:** Explore arranca sin tus `CLAUDE.md` y sin el estado de git. Solo le entran los de subcarpetas y las reglas por ruta de los ficheros que toca (vídeo 11). El de la raíz, el de los céntimos, no le llega. Por eso el encargo repite la norma, como recomienda la documentación. La conversación principal sí la tiene al leer lo que devuelve el subagente.
- **El motivo ha cambiado.** La guía de la certificación pide usar Explore en las fases de descubrimiento largas para que el contexto no se agote. A noviembre de 2026, las buenas prácticas ponen «usar subagentes para proteger la ventana de contexto» entre los consejos que ya sobran: quedarse sin contexto rara vez es hoy el problema. Los subagentes siguen sirviendo para trabajar en paralelo, apartar la salida ruidosa y tener una revisión independiente, pero cada uno gasta tokens de más. Hoy el motivo es **el ruido y el coste**.
- **Lo que no da:** un subagente nuevo tiene que reunir contexto que tu conversación ya tenía, así que a veces es más lento. Y no responde mejor: es el mismo modelo, o uno más pequeño, con la misma tarea. Da una conversación limpia, trabajo en paralelo u ojos nuevos.
- Muchas veces Claude ya manda las búsquedas amplias a Explore por su cuenta. Pedirlo tú tiene sentido cuando quieres decidir qué vuelve. Si no quieres nombrarlo, basta con «usa un subagente para investigar…».

### 5 · Planificar las devoluciones parciales

<p><button type="button" class="ir-a" data-t="641">▶ Ir a 10:41</button></p>

- Con el resumen en la mano, Ana entra en el modo plan y pide devoluciones parciales: «Haz un plan. No toques el código.»
- **Pone la decisión delante** en vez de dejar que Claude la tome a escondidas: dos diseños razonables (un movimiento nuevo del pedido o un registro aparte de reembolsos); que los compare, diga qué ficheros toca cada uno y elija con su motivo. Y una pregunta: ¿se devuelve el envío en una parcial?
- **Pide la forma del plan:** Decisión, Cambios (en orden, con fichero y función), Verificación y Fuera de alcance. Y una regla: lo que no se resuelva leyendo el código va como **decisión abierta**, sin decidirlo.
- Frente al plan que el agente reescribía en el vídeo 5, el modo plan añade dos cosas: mientras planifica, Claude no puede editar el código; y el plan no se ejecuta hasta que una persona lo aprueba.
- **Dentro del modo plan, otro subagente:** para investigar, Claude no usa Explore sino **Plan**, también de solo lectura, que reúne contexto en su propia ventana. Como Explore, arranca sin tus `CLAUDE.md`.
- Si en el modo plan Claude lanza un subagente tuyo, aunque esté definido para aceptar ediciones, sigue en modo plan. **Delegar no sirve para saltarse la planificación.**
- **La decisión que justifica todo esto:**

| Diseño | Dónde se lee lo pagado | Qué toca |
|---|---|---|
| Movimiento nuevo en el pedido | En el propio pedido | Devoluciones y tickets |
| Registro aparte de reembolsos | Cruzando pedido y registro | Lo mismo y un módulo nuevo |

- **El plan que se espera** (escrito por nosotros) elige el movimiento nuevo, porque lo pide el `CLAUDE.md` de `src/devoluciones/` del vídeo 11: una devolución no borra el pedido, añade un movimiento. Ese fichero sí lo ve la conversación principal en cuanto lee algo de esa carpeta.
- **Cuatro pasos en dos carpetas** (devoluciones y tickets), cada uno con sus tests. Carrito y envío no cambian. Y apunta algo que la exploración tendría que encontrar: `formatoEuros` no sabe escribir importes negativos. Con -611 céntimos escribe `-7,-11 €` (comprobado en local).
- **La decisión abierta:** las normas dicen que el envío no se devuelve salvo producto defectuoso, pero no si vale igual para una parte del pedido. ¿Y si de parcial en parcial el cliente lo acaba devolviendo todo? No está en el código: lo decide una persona.

### 6 · Revisar, aprobar y ejecutar

<p><button type="button" class="ir-a" data-t="830">▶ Ir a 13:50</button></p>

- **El menú de aprobación** tiene tres salidas: sí, con el modo automático; sí, aprobando cada edición a mano; o no, seguir planificando y decirle qué cambiar. Sin modo automático, la primera dice aceptar las ediciones automáticamente.
- **Editar el plan antes de aprobar:** con `Ctrl+G` se abre en tu editor de texto. Ana contesta la decisión abierta (en una parcial no se devuelve el envío, salvo producto defectuoso; devolverlo todo a trozos se decide aparte), guarda y aprueba.
- **Ojo con una tecla:** con el menú abierto, `Shift+Tab` **aprueba** el plan. Para salir sin aprobar, primero `Esc`. Sin el menú, `Shift+Tab` sí sale del modo plan.
- **Al aprobar,** la sesión sale del modo plan y pasa al modo de la opción elegida. Si no tenía nombre, recibe un título sacado del plan. Para volver a planificar: `Shift+Tab` o `/plan`.
- **Una cuarta salida** con el ajuste `showClearContextOnPlanAccept`: aprueba, borra el contexto de la planificación y empieza a implementar solo desde el plan. Planificar puede gastar mucho contexto; así la ejecución arranca limpia.
- **El plan queda en un fichero:** por defecto en `~/.claude/plans/`; con `plansDirectory` lo llevas al proyecto. La tienda lo guarda en `planes/`.
- **El recorrido completo, en tres tramos:** explorar con Explore antes del modo plan; planificar y aprobar en modo plan, con el subagente Plan; ejecutar en el modo que elijas. Es lo que la guía de la certificación llama combinar: modo plan para investigar y diseñar, y después ejecución directa de lo planificado.
- **Lo mismo desde un programa, con el Agent SDK** (la biblioteca para construir agentes con Claude Code desde código). El modo es la opción `permission_mode`, que acepta `"plan"`, y el cliente lo cambia a mitad de conversación con `set_permission_mode`. El programa arranca en modo normal, manda la exploración, cambia a plan y manda el encargo del plan.
- **En el SDK no hay menú:** lo que pediría permiso llega a una función tuya, `can_use_tool`. En modo plan, las ediciones de ficheros llegan ahí aunque una regla las permita. La de la demo apunta todo en un registro, deja pasar los comandos de lectura y rechaza cualquier edición del código.
- El plan llega en el campo `plan` de la entrada de `ExitPlanMode`. El programa lo guarda en un fichero y lo rechaza con «Plan recibido: lo revisa Ana.» Ana lo lee, lo edita y, si está conforme, lanza el segundo programa: una sesión nueva en `acceptEdits` (deja pasar las ediciones sin preguntar) con el plan como encargo. Antes de llamar a nada, comprueba en local que el plan trae sus secciones.
- **¿Por qué dos sesiones?** Porque cómo se aprueba `ExitPlanMode` desde Python no está escrito en las páginas consultadas; lo documentado (el modo plan, el cambio de modo y la entrada de la herramienta) basta. Los programas no se han ejecutado contra Claude: es el recorrido que se espera.
- **El extremo más grande:** para un cambio mecánico y enorme, `/batch` investiga el código, parte el trabajo en entre 5 y 30 unidades independientes, te enseña el plan y, al aprobarlo, lanza un subagente por unidad, cada uno en su propia copia del repositorio.

### 7 · Repaso y práctica

<p><button type="button" class="ir-a" data-t="1071">▶ Ir a 17:51</button></p>

- **Cuatro ideas:**
  - Un sitio y una forma sensata: directo, con fichero, síntoma y qué es arreglado.
  - Varios sitios o elegir entre diseños: primero un plan.
  - El modo plan explora y ejecuta comandos, pero no edita hasta que apruebas.
  - Explore aparta la lectura larga y devuelve solo el resumen.
- **Tres preguntas para comprobar que lo tienes:**
  1. Estás en modo plan con el menú de aprobación abierto y quieres salir sin aprobar. ¿Qué tecla pulsas?
  2. Mandas a Explore a revisar los importes y vuelve hablando de decimales. ¿Qué le faltaba a tu encargo?
  3. Un compañero te dice que uses subagentes para no quedarte sin contexto. ¿Qué le contestas hoy?
- **Práctica:** en un repositorio tuyo, escribe dos encargos: uno que harías directo y otro con dos diseños razonables. Para el segundo, pide primero a Explore un resumen corto, entra en modo plan, abre el plan con `Ctrl+G` y contesta tú las decisiones abiertas antes de aprobar.
- **Próximo vídeo:** refinar lo que hace Claude con ejemplos, con tests y con una entrevista antes de empezar.

## Código y comandos

Los encargos y programas de la demo. Ninguno se ha ejecutado contra Claude.

### `encargos/1-directo.md` · el encargo directo

Fichero, síntoma y qué significa arreglado, con el test primero.

```markdown
En `src/envio/envio.js`, `calcularEnvio` acepta un total de compra negativo y devuelve
la tarifa como si nada. Tiene que rechazarlo con un error, como rechaza una zona desconocida.

Primero escribe en `src/envio/envio.test.js` un test que falle con un total de -100 céntimos.
Después arréglalo y ejecuta `node --test`.

Arreglado es esto: el test nuevo pasa y los siete de antes siguen pasando.
```

### `directo/cambio.diff` · el cambio que se espera

Escrito por nosotros. Con él aplicado pasan 8 de 8 tests en local.

```diff
--- a/src/envio/envio.js
+++ b/src/envio/envio.js
@@ -3,6 +3,7 @@
 // Coste del envío en céntimos, según la zona y el total de la compra.
 export function calcularEnvio(zona, totalCompra) {
   if (!(zona in TARIFAS)) throw new Error(`Zona desconocida: ${zona}`);
+  if (totalCompra < 0) throw new Error(`Total negativo: ${totalCompra}`);
   if (totalCompra >= GRATIS_DESDE) return 0;
   return TARIFAS[zona];
 }

--- a/src/envio/envio.test.js
+++ b/src/envio/envio.test.js
@@ -9,3 +9,7 @@
 test('envío gratis desde 50 euros', () => {
   assert.equal(calcularEnvio('canarias', 5000), 0);
 });
+
+test('un total negativo se rechaza con un error', () => {
+  assert.throws(() => calcularEnvio('peninsula', -100), /Total negativo/);
+});
```

### `encargos/2-explorar.md` · la exploración, antes del modo plan

Manda a Explore, repite la norma que no le llega y pide solo un resumen corto.

```markdown
Antes de cambiar nada, manda al subagente Explore, con nivel medium, a averiguar dos cosas
de esta tienda:

- Dónde se calculan o se formatean importes.
- Dónde se leen las fechas de entrega.

Dile que los importes van en céntimos, como enteros: Explore no lee el CLAUDE.md de la raíz.
Espera a su resultado. Devuélveme solo un resumen corto: fichero, función y una línea de qué
hace cada una. No edites ningún fichero.
```

### `encargos/3-planificar.md` · el encargo del plan

La decisión delante, la forma del plan y qué hacer con las dudas.

```markdown
Queremos devoluciones parciales: el cliente devuelve solo algunas líneas de un pedido y se le
reembolsa su importe. Haz un plan. No toques el código.

Hay dos diseños razonables: anotar el reembolso como un movimiento nuevo del pedido, o llevar
los reembolsos en un registro aparte. Compáralos, di qué ficheros toca cada uno y elige uno,
con su motivo. Responde también: ¿se devuelve el envío en una devolución parcial?

El plan lleva estas secciones: Decisión, Cambios (en orden, con fichero y función),
Verificación (los tests y `node --test`) y Fuera de alcance.

Si te queda una duda que no se resuelve leyendo el código, apúntala en el plan como decisión
abierta. No la decidas tú.
```

### `plan-esperado.md` · el plan que se espera

Escrito por nosotros, no generado por Claude. Las líneas que empiezan por «Ana:» son las que ella cambia en su editor (`Ctrl+G`) antes de aprobar.

````markdown
## Lo que ya sabemos (resumen de Explore)

- Importes: `totalCarrito` (src/carrito/carrito.js), `calcularEnvio` (src/envio/envio.js),
  `TARIFAS` (src/envio/tarifas.js) y `formatoEuros` (src/tickets/ticket.js).
  Todo en céntimos.
- Fechas de entrega: solo `sePuedeDevolver(fechaEntrega, hoy)`,
  en src/devoluciones/devoluciones.js.

## Decisión

Dos diseños razonables:

- A · Movimiento nuevo en el pedido. El pedido gana un movimiento de reembolso y lo pagado
  se lee en el propio pedido. Toca src/devoluciones/devoluciones.js y src/tickets/ticket.js.
- B · Registro aparte de reembolsos. Lo pagado sale de cruzar el pedido con el registro.
  Toca los mismos ficheros y un módulo nuevo para el registro.

Elegimos A: lo pide `src/devoluciones/CLAUDE.md` («añade un movimiento nuevo») y no abre un
segundo sitio donde mirar lo pagado.

## Cambios

1. src/devoluciones/devoluciones.js · `importeReembolso(lineas, defectuoso, envio)`: suma las
   líneas devueltas con `totalCarrito` y añade el envío solo si el producto es defectuoso.
2. src/devoluciones/devoluciones.js · `movimientoReembolso(pedido, lineas, hoy)`: comprueba el
   plazo con `sePuedeDevolver` y devuelve un movimiento nuevo. No toca las líneas del pedido.
3. src/tickets/ticket.js · `lineaReembolso(importe)`: «Reembolso  -12,50 €». Ojo:
   `formatoEuros` no sabe escribir importes negativos; se formatea el valor positivo y se pone
   el signo delante.
4. Tests al lado de cada cambio: src/devoluciones/devoluciones.test.js y
   src/tickets/ticket.test.js.

## Verificación

- Devolver una de dos tazas de 1250 céntimos: reembolso de 1250.
- La misma taza, defectuosa, con envío a la península: 1250 + 611 = 1861.
- A los 45 días: rechazo con motivo, sin movimiento.
- `node --test`: pasan los siete de antes y los nuevos.

## Fuera de alcance

- Devoluciones de pedidos enteros: ya funcionan y no se tocan.
- src/envio/: no cambia. La regla del envío está en normas/plazos-devolucion.md.

## Decisiones abiertas

- ¿Se devuelve el envío en una devolución parcial? La norma no dice si vale igual para una
  parte del pedido. ¿Y si, de parcial en parcial, el cliente acaba devolviéndolo todo?
- Ana: No, salvo producto defectuoso, como dice normas/plazos-devolucion.md. Si de parcial en
  parcial se devuelve todo el pedido, lo decidimos aparte: fuera de este cambio.
````

### `.claude/settings.json` · dónde se guardan los planes

La tienda guarda los planes en su carpeta `planes/`.

```json
{
  "plansDirectory": "./planes"
}
```

### `planificar.py` · explorar y planificar desde el Agent SDK

La parte central (recortada: sin la elección de modelo ni la función que escucha la salida). `decidir` es la función `can_use_tool`: guarda el plan que llega por `ExitPlanMode` y no lo aprueba, deja pasar los comandos de lectura y rechaza las ediciones del código. `es_lectura` y `es_codigo` son funciones auxiliares de la demo.

```python
async def decidir(herramienta, entrada, contexto):
    registro.append({"herramienta": herramienta, "entrada": entrada})
    if herramienta == "ExitPlanMode":
        plan.update(entrada)
        return PermissionResultDeny(message="Plan recibido: lo revisa Ana.", interrupt=True)
    if herramienta == "Bash" and es_lectura(entrada.get("command", "")):
        return PermissionResultAllow()
    if herramienta in ("Edit", "Write") and es_codigo(entrada["file_path"], CARPETA):
        return PermissionResultDeny(message="El código espera a que se apruebe el plan.")
    if herramienta in ("Edit", "Write"):
        return PermissionResultAllow()  # p. ej., el fichero del plan, fuera de src/
    return PermissionResultDeny(message="Aquí no hay nadie: apúntalo como decisión abierta.")


async def main():
    opciones = ClaudeAgentOptions(
        cwd=str(CARPETA),
        setting_sources=["project"],  # carga los CLAUDE.md y .claude/ de la tienda
        permission_mode="default",
        can_use_tool=decidir,
        max_turns=40,
        env=ESTADO,  # para hasta_el_final()
    )
    async with ClaudeSDKClient(options=opciones) as cliente:
        await cliente.query(leer("encargos/2-explorar.md"))
        await escuchar(cliente, "explorar")

        await cliente.set_permission_mode("plan")
        await cliente.query(leer("encargos/3-planificar.md"))
        await escuchar(cliente, "planificar")
```

### `ejecutar.py` · ejecutar el plan revisado en una sesión nueva

Modo `acceptEdits` y el plan como encargo, detrás de `encargos/4-ejecutar.md`. Durante la ejecución solo se permite, además de editar, `node --test`.

```python
async def solo_tests(herramienta, entrada, contexto):
    # En acceptEdits las ediciones ya pasan solas; aquí llega lo demás.
    if herramienta == "Bash" and entrada.get("command", "").startswith("node --test"):
        return PermissionResultAllow()
    return PermissionResultDeny(message="Durante la ejecución solo se permite node --test.")


async def ejecutar(plan: str):
    carpeta = preparar_tienda("tienda-video13-ejecucion")
    opciones = ClaudeAgentOptions(
        cwd=str(carpeta),
        setting_sources=["project"],
        permission_mode="acceptEdits",
        can_use_tool=solo_tests,
        max_turns=60,
        env=ESTADO,  # para hasta_el_final()
    )
    async with ClaudeSDKClient(options=opciones) as cliente:
        await cliente.query(leer("encargos/4-ejecutar.md") + plan)
```

### `encargos/4-ejecutar.md` · lo que va delante del plan

```markdown
Implementa el plan que va debajo. Ya está revisado y aprobado: no cambies el diseño.
Si algo del plan no encaja con el código, para y explícalo en vez de improvisar.
Al terminar, ejecuta `node --test` y enseña la salida.
```

## Fuentes

- [Modos de permisos](https://code.claude.com/docs/en/permission-modes): modos disponibles, cómo arranca una sesión, cómo cambiar de modo, analizar antes de editar con el modo plan, revisar y aprobar un plan, y el modo plan por defecto.
- [Flujos de trabajo habituales](https://code.claude.com/docs/en/common-workflows): planificar antes de editar y delegar la investigación en subagentes.
- [Subagentes](https://code.claude.com/docs/en/sub-agents): Explore y Plan, subagentes en modo plan, cuándo usar un subagente o la conversación principal, y qué cargan al arrancar.
- [Buenas prácticas](https://code.claude.com/docs/en/best-practices): pedir con fichero, síntoma y criterio; lo que cuestan los subagentes; lo que ya no hace falta hacer.
- [Comandos](https://code.claude.com/docs/en/commands): `/plan` y `/batch`.
- [Referencia de herramientas](https://code.claude.com/docs/en/tools-reference): `EnterPlanMode` y `ExitPlanMode`.
- [Referencia de ajustes](https://code.claude.com/docs/en/settings-reference): `useAutoModeDuringPlan`, `plansDirectory` y `showClearContextOnPlanAccept`.
- Agent SDK: [permisos](https://code.claude.com/docs/en/agent-sdk/permissions) (el modo `plan`), [referencia de Python](https://code.claude.com/docs/en/agent-sdk/python) (`ClaudeSDKClient` y la entrada de `ExitPlanMode`), [entrada del usuario](https://code.claude.com/docs/en/agent-sdk/user-input) (`can_use_tool`) y [subagentes](https://code.claude.com/docs/en/agent-sdk/subagents).
- Vídeos relacionados de la serie: 2 (subagentes), 5 (un agente que reescribe su plan) y 11 (`CLAUDE.md` por carpeta y reglas por ruta).

## Transcripción

<details>
<summary>Ver la transcripción de la locución</summary>

Texto de la locución tal como se dice en el vídeo (los nombres de fichero y de campo se leen en voz alta: «punto md» es <code>.md</code>).

**1 · Dos encargos, el mismo día**

Lunes en la tienda. Ana tiene dos encargos para Claude Code. El primero es pequeño: la función que calcula el envío acepta un total de compra negativo, y no debería. El segundo es grande: la tienda quiere devoluciones parciales, que el cliente pueda devolver solo una parte del pedido y recibir su dinero.

Los dos se pueden pedir igual: escribes lo que quieres y Claude se pone a trabajar. Con el primero, eso sale bien. Con el segundo, Ana ya sabe lo que puede pasar. Claude elige un enfoque, cambia media tienda, y el enfoque no era el que ella quería. Toca deshacerlo todo y empezar otra vez.

Hoy vamos a ver cuatro cosas. Cuándo pedir un plan antes de que Claude toque nada, y cuándo dejarle ir directo. Qué hace exactamente el modo plan. Cómo apartar una exploración larga en un subagente, Explore, para que no llene la conversación. Y cómo se pasa de un plan aprobado a ejecutarlo.

Empezamos por la decisión. Hay dos preguntas que la resuelven casi siempre. La primera: ¿cuántos sitios toca el cambio? La segunda: ¿hay más de una forma razonable de hacerlo? Si toca un sitio y solo hay una forma sensata, vas directo. Si toca varios sitios, o hay que elegir entre diseños, primero un plan.

Colocamos los dos encargos. El del envío es una comprobación en una función de un solo fichero, con su test al lado. No hay nada que decidir: un total negativo se rechaza y ya está. Ejecución directa. Las devoluciones parciales tocan devoluciones y tickets, quizá también el envío, y hay dos diseños razonables para guardar el reembolso. Modo plan.

La guía de la certificación lo resume así. El modo plan es para tareas complejas: cambios grandes, varios enfoques válidos, decisiones de arquitectura o muchos ficheros a la vez. Por ejemplo, reorganizar un módulo, migrar algo que se usa en todo el código, o elegir entre dos formas de integrar algo cuando cada una tiene necesidades distintas. La ejecución directa es para cambios sencillos y bien acotados, como añadir una comprobación a una función.

Un matiz sobre de dónde sale ese criterio. A noviembre de dos mil veintiséis, la documentación de Claude Code no trae esa lista. Dice para qué sirve el modo plan: explorar el código antes de cambiarlo, y revisar los cambios antes de que lleguen al disco. Y presenta el comando plan como lo que usas antes de un cambio grande. El criterio de la guía es coherente con eso, pero es de la guía.

Y hay una frase de las buenas prácticas que explica por qué importa la segunda pregunta. Si te importa cuál de dos enfoques razonables elige Claude, díselo, porque eso no lo puede leer en el código. Cuando hay dos diseños, la preferencia está en tu cabeza. El plan es el momento de sacarla.

**2 · El encargo directo**

Empezamos por el fácil. Ejecución directa no significa pedirlo de cualquier manera. Significa pedirlo bien y dejar que Claude haga el cambio de una vez, sin una fase de diseño antes.

Pedirlo bien tiene tres partes, y vienen de la documentación: el fichero, el síntoma y qué significa arreglado. Ana escribe: en el fichero del envío, la función que lo calcula acepta un total negativo y devuelve la tarifa como si nada. Tiene que rechazarlo con un error, como ya rechaza una zona desconocida.

Y añade cómo trabajar. Primero, un test que falle con un total de menos cien céntimos. Después, el arreglo. Y arreglado es esto: el test nuevo pasa y los siete de antes siguen pasando. Es la misma receta que propone la documentación para un fallo concreto: escribe un test que lo reproduzca y luego arréglalo.

El cambio que se espera es este. Una línea en la función: si el total es menor que cero, lanza un error. Y un test nuevo al lado. Con el cambio aplicado pasan los ocho tests, y eso sí lo hemos comprobado en local. Lo que haga Claude en una sesión de verdad es lo que se espera, no algo que hayamos visto.

Fíjate en por qué aquí un plan sobra. No hay nada que explorar, porque el fichero está nombrado. No hay nada que decidir, porque el comportamiento está escrito en el encargo. Y si sale mal, deshacer una línea cuesta poco. Un plan solo añadiría una ronda de lectura y de aprobación a algo que ya está claro.

Lo mismo vale para otros casos de este tamaño. Un fallo en un solo fichero, con la traza del error delante. Una condición nueva en una función que ya existe. Cuando entiendes el cambio y sabes dónde acaba, vas directo. La documentación lo dice a su manera: un cambio rápido y localizado se hace en la conversación principal.

**3 · Qué hace el modo plan**

Pasamos al encargo grande. Antes de usarlo, conviene saber qué hace exactamente el modo plan, porque hay una idea muy extendida que no es del todo cierta: que en el modo plan Claude no ejecuta nada.

Lo que hace es esto. Claude lee ficheros, busca, ejecuta comandos para explorar y escribe un plan. Lo que no hace es editar tu código. Las ediciones se quedan bloqueadas hasta que apruebas el plan. Así que el modo plan sí ejecuta cosas. Lo que espera a tu aprobación son los cambios.

¿Y quién decide qué comandos se ejecutan mientras planifica? Depende de la sesión. Si tienes disponible el modo automático, un clasificador revisa cada comando y lo deja pasar o lo bloquea. Si no lo tienes, los comandos que no son de solo lectura te piden permiso, uno a uno. Un ajuste, use auto mode during plan, activo por defecto, elige entre las dos cosas.

Ese clasificador viene del modo automático. A noviembre de dos mil veintiséis, es el modo en que arrancan las sesiones nuevas de la terminal y de VS Code: un segundo modelo revisa las acciones antes de que se ejecuten. No es el tema de hoy. Aquí solo importa una cosa: al modo plan hay que entrar.

Se entra de cuatro maneras. Con Shift más Tab, que va cambiando de modo hasta que la barra de estado dice plan mode on. Con el comando plan delante de un mensaje, que entra y empieza con esa tarea. Al arrancar, con la opción permission mode y el valor plan. Y para todo un proyecto, con default mode a plan en los ajustes del proyecto.

Claude también puede entrar por su cuenta. Tiene una herramienta para pasar al modo plan y diseñar antes de escribir código. Y cuando el plan está listo, lo presenta con otra herramienta, exit plan mode. Esa segunda sí pide permiso, porque presentarla es pedirte que apruebes el plan.

¿Por qué merece la pena? Por lo que cuesta equivocarse. Si Claude elige mal el diseño de las devoluciones y lo implementa en cuatro ficheros con sus tests, deshacerlo es caro. Si lo elige mal en un plan, lo corriges en un párrafo. El modo plan pone la decisión cara antes del trabajo caro, cuando cambiarla todavía es barato.

**4 · Explorar sin llenar la conversación**

Antes de planificar, Ana necesita saber dos cosas de la tienda: dónde se calculan los importes y dónde se leen las fechas de entrega. Para averiguarlo hay que abrir muchos ficheros, y casi todo lo que se lea no va a hacer falta después.

Si esa lectura la hace la conversación principal, cada fichero abierto se queda en ella, y se queda para el resto de la sesión, porque cada petición vuelve a mandar la conversación entera. Lo que interesa es otra cosa: que alguien lea todo eso aparte y vuelva solo con lo que importa.

Para eso está Explore, un subagente que trae Claude Code. En el vídeo dos vimos que cada subagente trabaja en su propia conversación: recibe un encargo, trabaja aparte y devuelve un resultado. Explore es rápido, de solo lectura y está pensado para buscar y entender código. Las herramientas de escribir y de editar las tiene prohibidas.

Ana lo pide antes de entrar en el modo plan. Manda a Explore a averiguar dónde se calculan o se formatean importes, y dónde se leen las fechas de entrega. Que espere su resultado y le devuelva solo un resumen corto, con fichero, función y una línea para cada una. Y nada de editar.

Claude le pasa el encargo a Explore y le indica un nivel de detalle. Hay tres: quick, para una búsqueda concreta; medium, para una exploración equilibrada; y very thorough, para un análisis completo. Explore lee lo que haga falta en su propio contexto, y a la conversación de Ana solo vuelve el resumen.

El resumen que se espera cabe en cuatro líneas. Los importes se calculan en el carrito y en el envío, salen de la tabla de tarifas y se escriben en euros en el ticket. Las fechas de entrega solo se leen en un sitio: la función que dice si un pedido todavía se puede devolver. Todo lo demás que leyó Explore se queda fuera.

Un detalle que da sorpresas. Explore arranca sin tus ficheros claude punto eme de y sin el estado de git, para ir rápido y gastar poco. Solo le entran los de las subcarpetas y las reglas por ruta de los ficheros que toca, lo que vimos en el vídeo once. El de la raíz de la tienda, el de los céntimos, no le llega.

Por eso el encargo de Ana repite la norma: los importes van en céntimos, como enteros. Es lo que recomienda la documentación. La conversación principal sí tiene tu claude punto eme de cuando lee lo que devuelve el subagente, así que la mayoría de las normas no hace falta repetirlas. La que tenga que llegar al subagente, va en el encargo.

Esto es lo que pide la guía: usar Explore en las fases de descubrimiento largas de una tarea de varias fases, para que la conversación principal no se llene. La guía da como motivo que el contexto no se agote. A noviembre de dos mil veintiséis, la documentación de buenas prácticas ha cambiado ese motivo.

En su lista de consejos que ya sobran está usar subagentes para proteger la ventana de contexto. Dice que quedarse sin contexto rara vez es el problema hoy. Los subagentes siguen sirviendo para trabajar en paralelo, para apartar la salida ruidosa y para una revisión independiente, pero cada uno gasta tokens de más. El motivo de hoy para usar Explore es el ruido y el coste.

Y conviene no esperar de él lo que no da. Un subagente nuevo tiene que reunir contexto que tu conversación ya tenía, así que a veces es más lento que hacerlo tú. Y no da una respuesta más lista: es el mismo modelo, o uno más pequeño, con la misma tarea. Lo que te da es una conversación limpia, trabajo en paralelo u ojos nuevos.

Muchas veces no tendrás que pedirlo: Claude ya manda por su cuenta las búsquedas amplias a Explore. Pedirlo tú tiene sentido cuando sabes que viene una fase larga de descubrimiento y quieres decidir qué vuelve, como aquí, un resumen corto con fichero y función. Y si no quieres nombrar el subagente, basta con decir: usa un subagente para investigar tal cosa.

**5 · Planificar las devoluciones parciales**

Con el resumen en la mano, Ana entra en el modo plan y escribe el encargo. Queremos devoluciones parciales: el cliente devuelve algunas líneas de un pedido y se le reembolsa su importe. Haz un plan, sin tocar el código.

Y le pone delante la decisión, en vez de dejar que la tome a escondidas. Hay dos diseños razonables. Uno: anotar el reembolso como un movimiento nuevo del pedido. Otro: llevar los reembolsos en un registro aparte. Que los compare, diga qué ficheros toca cada uno y elija uno con su motivo. Y una pregunta más: ¿se devuelve el envío si solo se devuelve una parte?

Pide además la forma del plan: la decisión, los cambios en orden con fichero y función, cómo se verifica y qué queda fuera. Y una regla: si queda una duda que no se resuelve leyendo el código, que la apunte como decisión abierta, sin decidirla. Eso es lo que Ana tendrá que contestar antes de aprobar.

En el vídeo cinco vimos a un agente escribir su plan y cambiarlo cuando descubría algo. El modo plan añade dos cosas a esa idea. Mientras planifica, Claude no puede editar el código. Y el plan no se ejecuta hasta que una persona lo aprueba.

Para investigar lo que el plan necesita, dentro del modo plan Claude no usa Explore. Usa otro subagente de solo lectura, que se llama Plan. Su trabajo es reunir contexto para planificar, y lo hace en su propia ventana, mientras la conversación principal sigue sin editar nada. Como Explore, arranca sin tus claude punto eme de.

Y si dentro del modo plan Claude lanza un subagente tuyo, aunque esté definido para aceptar ediciones, ese subagente sigue en modo plan. Delegar no sirve para saltarse la planificación.

Aquí está la decisión que justifica todo esto. Con un movimiento nuevo, el pedido guarda su propio reembolso y lo pagado se lee en el pedido; toca devoluciones y tickets. Con un registro aparte, lo pagado sale de cruzar el pedido con el registro, y además hace falta un módulo nuevo. Los dos funcionan. No son iguales.

El plan que se espera elige el primero, y da el motivo: lo pide el claude punto eme de de devoluciones, el del vídeo once, que dice que una devolución no borra el pedido, sino que añade un movimiento nuevo. Ese fichero sí lo ve la conversación principal en cuanto lee algo de esa carpeta.

Los cambios van en cuatro pasos y en dos carpetas, devoluciones y tickets, cada una con sus tests. El carrito no cambia: su suma se reutiliza para el importe devuelto. El envío tampoco. Y el plan apunta algo que la exploración tendría que encontrar: la función que escribe euros no sabe con importes negativos. Con menos seiscientos once céntimos, escribe menos siete, coma, menos once.

En las decisiones abiertas queda la pregunta del envío. Las normas de la tienda dicen que los gastos de envío no se devuelven, salvo producto defectuoso. Pero no dicen si eso vale igual para una parte del pedido. ¿Y si, de parcial en parcial, el cliente acaba devolviéndolo todo? Eso no está en el código: lo decide una persona.

**6 · Revisar, aprobar y ejecutar**

Cuando el plan está listo, Claude lo presenta y pregunta cómo seguir. El menú tiene tres salidas. Sí, y usar el modo automático. Sí, aprobando cada edición a mano. O no, seguir planificando, y le dices qué cambiar. Si el modo automático no está disponible, la primera salida lo que dice es aceptar las ediciones automáticamente.

Antes de elegir, Ana quiere tocar el plan. Con Control más G, el plan se abre en su editor de texto y lo cambia directamente. Contesta la decisión abierta: en una parcial no se devuelve el envío, salvo producto defectuoso, y el caso de devolverlo todo a trozos se decide aparte. Guarda, y ahora sí, aprueba.

Ojo con una tecla. Con el menú abierto, Shift más Tab no te saca del modo plan: aprueba el plan. Para salir sin aprobar, primero Escape. Sin el menú abierto, Shift más Tab sí sale del modo plan, como siempre.

Al aprobar, la sesión sale del modo plan y pasa al modo que dice la opción elegida, así que Claude empieza a editar. De paso, la sesión recibe un título sacado del plan, si no tenía nombre. Para volver a planificar más adelante, otra vez Shift más Tab o el comando plan.

Hay una cuarta salida, que se activa con un ajuste: show clear context on plan accept. Añade una primera opción que aprueba el plan, borra el contexto de la planificación y empieza a implementar solo desde el plan. Planificar puede gastar mucho contexto, y así la ejecución arranca limpia, con lo decidido y nada más.

¿Y dónde queda el plan? En un fichero. Por defecto, en la carpeta plans, dentro de la carpeta punto claude de tu carpeta personal. Con el ajuste plans directory lo llevas a una carpeta del proyecto. La tienda de la demo lo guarda en una carpeta que se llama planes, en su raíz.

Este es el recorrido completo, en tres tramos. Explorar, con Explore, antes del modo plan. Planificar y aprobar, en modo plan, con el subagente Plan para investigar. Y ejecutar, en el modo que elijas al aprobar. Es lo que pide la guía cuando habla de combinar: el modo plan para investigar y diseñar, y después la ejecución directa de lo planificado.

Lo mismo se puede hacer desde un programa, con el Agent SDK. El modo de permisos es una opción, permission mode, que acepta el valor plan. Y el cliente puede cambiarlo a mitad de conversación con set permission mode. En la demo, el programa que planifica arranca en el modo normal, manda el encargo de exploración, cambia a plan y manda el encargo del plan.

En el SDK no hay un menú. Lo que pediría permiso llega a una función tuya, can use tool. En el modo plan, las ediciones con las herramientas de ficheros llegan ahí aunque una regla las permita. La nuestra lo apunta todo en un registro, deja pasar los comandos de lectura y rechaza cualquier edición del código.

El plan llega en la entrada de la herramienta exit plan mode, en un campo que se llama plan. Nuestro programa lo guarda en un fichero y no lo aprueba: lo rechaza con un mensaje, plan recibido, lo revisa Ana. Ana lo lee, lo edita y, si está conforme, lanza el segundo programa.

El segundo programa abre una sesión nueva, en modo accept edits, que deja pasar las ediciones sin preguntar, y le da el plan como encargo: impleméntalo, no cambies el diseño y, si algo no encaja, para y dilo. Es la misma idea que aprobar y borrar el contexto. Y antes de llamar a nada, comprueba en local que el plan trae sus cuatro secciones.

¿Por qué dos sesiones, y no aprobar desde el programa? Porque cómo se aprueba exit plan mode desde Python no está escrito en las páginas que hemos leído. Lo que sí está documentado es el modo plan, el cambio de modo y la entrada de la herramienta, y con eso basta. Nada de esto se ha ejecutado contra Claude: es el recorrido que se espera.

Y un apunte para el extremo más grande. Si el cambio es mecánico y enorme, Claude Code trae el comando batch. Investiga el código, parte el trabajo en entre cinco y treinta unidades independientes, te enseña el plan y, cuando lo apruebas, lanza un subagente por unidad, cada uno en su propia copia del repositorio.

**7 · Repaso y práctica**

Cuatro ideas para llevarte. Si el cambio toca un sitio y solo hay una forma sensata, ve directo, con el fichero, el síntoma y qué es arreglado. Si toca varios sitios o hay que elegir entre diseños, primero un plan. El modo plan explora y ejecuta comandos, pero no edita hasta que apruebas. Y Explore aparta la lectura larga y te devuelve solo el resumen.

Tres preguntas para comprobar que lo tienes. Una: estás en el modo plan, con el menú de aprobación abierto, y quieres salir sin aprobar; ¿qué tecla pulsas? Dos: mandas a Explore a revisar los importes y vuelve hablando de decimales; ¿qué le faltaba a tu encargo? Tres: un compañero te dice que use subagentes para no quedarse sin contexto; ¿qué le contestas hoy?

La práctica. Coge un repositorio tuyo y escribe dos encargos: uno que harías directo y otro con dos diseños razonables. Para el segundo, pide primero a Explore un resumen corto, entra en el modo plan, abre el plan con Control más G y contesta tú las decisiones abiertas antes de aprobar.

En el siguiente vídeo seguimos afinando lo que hace Claude: cómo refinarlo con ejemplos, con tests y con una entrevista antes de empezar.

</details>

