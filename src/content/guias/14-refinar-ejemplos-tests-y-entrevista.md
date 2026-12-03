---
title: "Vídeo 14 · Refinar: ejemplos, tests y entrevista"
description: "Cuatro técnicas para cuando Claude Code no acierta a la primera: ejemplos de entrada y salida, tests antes que el código, un caso límite con su entrada y su salida, y una entrevista antes de implementar. Y cuándo mandar varios problemas juntos o de uno en uno."
ruta: "claude-certified-architect"
orden: 14
duracion: "19 min"
video: "14-refinar-ejemplos-tests-y-entrevista.mp4"
subtitulos: "/subtitulos/claude-certified-architect/14-refinar-ejemplos-tests-y-entrevista.es.vtt"
---

Cuatro técnicas para cuando Claude Code no acierta a la primera: ejemplos de entrada y salida, tests antes que el código, un caso límite con su entrada y su salida, y una entrevista antes de implementar. Y cuándo mandar varios problemas juntos o de uno en uno.

<p class="guia__nota">Dura 19 min. Los títulos de cada capítulo saltan a ese punto del vídeo.</p>

> **Sobre la demo:** las salidas de los tests son reales, ejecutadas en la tienda. El primer intento de `importeReembolso`, la solución de referencia, las preguntas de la entrevista y `SPEC.md` los hemos escrito nosotros. `entrevista.py` no se ha ejecutado contra Claude: lo que hace Claude es lo que se espera según la documentación.

## Resumen por capítulos

### 1 · Cuando no sale a la primera

<p><button type="button" class="ir-a" data-t="19">▶ Ir a 0:19</button></p>

- Ana construye las devoluciones parciales planificadas en el vídeo 13 y aparecen tropiezos pequeños: un formato que sale distinto cada vez, una función que parece terminada y no lo está, una decisión que nadie ha tomado.
- Casi nunca es que el modelo no sepa programar. Entre las causas que lista la documentación de Claude Code, dos vienen al caso: a Claude le falta información que no puede sacar del repositorio, o dijo que había terminado porque no tenía forma de comprobar su trabajo.
- **Cada síntoma tiene su técnica:**

| Síntoma | Técnica |
|---|---|
| Una descripción da resultados distintos cada vez | Ejemplos de entrada y salida |
| Los cambios rompen cosas o parecen acabados sin estarlo | Tests escritos antes que el código |
| Falla un caso raro | Ese caso, con su entrada y su salida exactas |
| Hay decisiones que nadie ha tomado | Una entrevista |

- Y una decisión que no es de técnica: con varios problemas a la vez, ¿todos en un mensaje o de uno en uno?

### 2 · Ejemplos en vez de prosa

<p><button type="button" class="ir-a" data-t="95">▶ Ir a 1:35</button></p>

- «En el ticket, enseña los reembolsos en negativo» parece claro, pero admite tres lecturas razonables: signo menos delante, importe entre paréntesis (como en contabilidad) o la palabra «reembolso» con el importe sin signo. Si cada sesión elige una, los tickets salen distintos según el día. No es un fallo de Claude: la descripción admite varias transformaciones.
- **Un fallo de verdad** (comprobado ejecutándola): `formatoEuros(-611)` devuelve `-7,-11 €`. Divide redondeando hacia abajo y el resto conserva el signo. Nadie lo vio porque hasta ahora no había importes negativos.
- **La técnica: enseñar la transformación en vez de describirla.** Tres pares de entrada y salida: `0 → "0,00 €"`, `611 → "6,11 €"` y `-611 → "-6,11 €"`. Con esos tres ya solo cabe una lectura.
- **Por qué esos tres:** cada uno enseña algo que los otros no. El cero es el borde; el positivo, lo que ya funciona y no se puede romper; el negativo, lo nuevo. Pocos ejemplos, distintos entre sí y justo donde puede haber dudas.
- A noviembre de 2026, la guía de prompts de la plataforma de Claude dice que los ejemplos son **una de las formas más fiables** (no la única) de fijar formato, tono y estructura. Pide que se parezcan a tu caso real, que sean variados y cubran los casos límite, y que vayan dentro de etiquetas `<example>` para no confundirlos con las instrucciones.
- **Cuántos:** la guía de la certificación habla de dos o tres; la guía de prompts de la plataforma, de tres a cinco. Con tres cumples las dos. Los ejemplos en prompts a la API (lo que se llama *few-shot*: unos pocos casos resueltos dentro del prompt) se ven en el vídeo 16. En Claude Code, lo más parecido es señalar un ejemplo que ya existe («sigue el patrón de tal fichero») o adjuntarlo con `@`.
- **Mejor aún, conviértelos en tests:** los tres pares están en `negativos.test.js`. Al ejecutarlo, dos pasan y el negativo falla con el texto exacto (salida real). Ahora el ejemplo no solo dice lo que quieres: lo comprueba.

### 3 · Tests primero

<p><button type="button" class="ir-a" data-t="264">▶ Ir a 4:24</button></p>

- `importeReembolso` recibe el pedido y las líneas devueltas y dice cuánto reembolsar. Si Ana pide sin más que la implemente, Claude escribirá algo razonable, dirá que ha terminado y los fallos aparecerán de uno en uno.
- La documentación de Claude Code lo explica así: Claude para cuando el trabajo **parece** terminado. Si no tiene nada que ejecutar para saberlo, solo se guía por la apariencia, y entonces el conjunto de tests eres tú.
- **Primero la batería, después el código.** Ana pide solo los tests, cinco casos:

| Tipo de test (de la guía de la certificación) | Caso |
|---|---|
| Comportamiento esperado | Devolver una taza de dos: 1250 céntimos, sin el envío |
| Casos límite | Una línea que no está en el pedido · cero unidades · más unidades de las compradas |
| Requisito de rendimiento | Un pedido de 30 000 líneas devuelto entero, en menos de 200 ms |

- El test de rendimiento es de la guía de la certificación: en las páginas consultadas de la documentación hay tests primero y casos límite, pero no tests de rendimiento. El límite de 200 ms es un requisito que pone el test, no una medida.
- **El prompt termina con dos frases:** «dime qué casos límite se me han escapado» (lo propone la documentación: que busque condiciones de error, valores límite y entradas inesperadas) y «no escribas la función todavía». Ana lee los tests antes de seguir: desde ahora son la definición de terminado, y un test mal escrito se cumplirá al pie de la letra.
- **Implementar sin tocar los tests:** el prompt da el comando y prohíbe borrarlos o cambiarlos para que pasen. La guía de prompts de la plataforma lo recomienda para trabajos largos, porque quitar o editar tests esconde lo que falta o está roto.
- **Un primer intento** (escrito por nosotros, no por Claude) busca cada línea devuelta en el pedido y suma precio por unidades. La salida de los tests sí es real: **uno pasa y cuatro fallan**. La línea inexistente da un error en vez de un motivo; las cero unidades se aceptan con reembolso cero; las unidades de más reembolsan más de lo pagado; y el pedido largo se pasa del límite porque, por cada línea devuelta, recorre otra vez el pedido entero.
- **Iterar:** con el comando en el prompt, Claude ejecuta los tests, lee la salida y corrige solo. La documentación lo llama darle a Claude una comprobación: algo que devuelve pasa o falla.
- Si los tests los ejecutas tú (en otra terminal o porque falló la integración continua), **pega la salida entera**, no un resumen. «Falla lo de las unidades» obliga a adivinar; la salida dice qué test falla, qué se esperaba y qué salió. Eso es iterar compartiendo los fallos, como pide la guía de la certificación.
- **Pide pruebas:** el comando ejecutado y su salida. Según la documentación, «todo pasa» dicho sin más dice muy poco, y leer la salida es más rápido que ejecutarlo tú. La batería se puede pasar: una solución de referencia nuestra pasa los dieciséis tests de la tienda.
- **De menos a más estricto**, según la documentación: pedir la comprobación en el prompt (lo que pide la guía de la certificación), fijarla como objetivo con `/goal` (otro modelo la revisa tras cada turno) o imponerla con un hook `Stop` (un hook es un programa que Claude Code ejecuta en un momento fijo; vídeo 4).

### 4 · Un caso límite, con su entrada y su salida

<p><button type="button" class="ir-a" data-t="530">▶ Ir a 8:50</button></p>

- `sePuedeDevolver` decide si un pedido entregado sigue dentro del plazo de 30 días. Con sus dos tests funciona, pero un pedido sin entregar no tiene fecha de entrega.
- **Comprobado:** con `null`, la función lo rechaza diciendo que han pasado más de 30 días. Falso: el pedido ni ha llegado. Al restar, el nulo cuenta como cero, que para una fecha es el 1 de enero de 1970.
- «Arregla lo de los pedidos sin entregar» obliga a Claude a adivinar: ¿aceptar, rechazar, con qué motivo, lanzar un error? Cada una es una decisión que no has tomado tú.
- **La técnica: el caso como una ficha**, con esta entrada, lo que sale hoy y lo que debe salir:

| | |
|---|---|
| Entrada | `sePuedeDevolver(null, new Date('2026-11-25'))` |
| Hoy | `{ aceptada: false, motivo: 'Han pasado más de 30 días' }` |
| Debe | `{ aceptada: false, motivo: 'El pedido todavía no se ha entregado' }` |

- Va en la misma dirección que la documentación: un prompt concreto nombra el fichero, describe el síntoma y dice qué es arreglado; y para un fallo, primero un test que lo reproduzca. Ana ya lo tiene en `sin-entrega.test.js`, y hoy falla con el motivo exacto de la ficha.
- **Un límite más:** los dos tests que ya había tienen que seguir pasando. Lo habitual al arreglar un caso límite es romper el normal; con viejos y nuevos en el mismo comando, Claude ve las dos cosas.
- **Diferencia con los ejemplos del capítulo 2:** los ejemplos fijan una transformación para todas las entradas; el caso límite fija el comportamiento en un punto que nadie había pensado. Comparten la forma: una entrada concreta y la salida exacta.

### 5 · La entrevista

<p><button type="button" class="ir-a" data-t="662">▶ Ir a 11:02</button></p>

- Ana tiene que sacar el IVA desglosado en el ticket y nadie en el equipo conoce bien ese terreno; la tienda tiene tarifas de envío propias para Canarias, Ceuta y Melilla y nadie sabe si afecta al ticket. Aquí los ejemplos no sirven: Ana aún no sabe qué salida quiere.
- Si pide que lo implemente sin más, Claude decidirá por ella (si el precio lleva el impuesto, dónde se redondea, qué pasa con el envío). Decisiones razonables que nadie del equipo ha tomado y que aparecerán en una revisión o en la queja de un cliente.
- **La técnica: que Claude te entreviste.** La documentación de Claude Code la recoge como «haz primero una lluvia de ideas con Claude» y propone un prompt casi igual: entrevístame hasta que puedas escribir la especificación y después escríbela en `SPEC.md`. Ana añade: no toques el código.
- **Lo que se espera** según la documentación: preguntas de opción múltiple sobre lo que no has decidido, hasta que las respuestas formen una especificación. En el caso de Ana, preguntas como estas (ejemplo nuestro; las de verdad las escribe Claude): ¿los precios llevan el impuesto incluido? ¿Se redondea por línea o una vez sobre el total? ¿El envío entra en el desglose? ¿Es igual en Canarias, Ceuta y Melilla?
- La segunda ya está escrita en la norma de importes de la tienda: el impuesto se calcula sobre el total y se redondea una vez. Si Claude la ha leído, puede proponerla y a Ana solo le queda confirmar. Las otras no están en ninguna parte: por eso hay que preguntar.
- **Lo que no se sabe se apunta.** Ana no sabe contestar el envío ni los territorios: quedan como preguntas abiertas en vez de decidirse en silencio dentro del código. Son para quien lleva los impuestos, no para Claude.
- **El resultado, `SPEC.md`:** qué se quiere, qué se ha decidido, qué estaba ya en el repositorio, preguntas abiertas, qué queda fuera y qué significa terminado. El de la demo es nuestro, para enseñar la forma. Según la documentación, el paso siguiente es una sesión nueva que construya a partir de ese fichero, con el contexto limpio.
- **Cómo llegan las preguntas:** con la herramienta `AskUserQuestion`. Cada llamada trae de una a cuatro preguntas; cada pregunta, de dos a cuatro opciones y una cabecera de 12 caracteres como mucho. Se contesta eligiendo una opción o escribiendo tu propio texto.
- **Desde un programa, con el Agent SDK** (la biblioteca para usar Claude Code desde tu código): la pregunta llega a tu función `can_use_tool` con el nombre `AskUserQuestion`. La enseñas, recoges la respuesta y devuelves `PermissionResultAllow(updated_input=…)` con las preguntas tal cual en `questions` y las respuestas en `answers`: para el texto de cada pregunta, el `label` de la opción elegida.
- En la demo, las respuestas de Ana están preparadas. Como no sabemos el texto exacto de las preguntas, se emparejan por palabras clave; si ninguna opción encaja, Ana contesta con texto libre («No lo sé. Apúntalo en SPEC.md como pregunta abierta.»), que la documentación también admite. No se ha ejecutado contra Claude: solo se ha probado en local cómo se construyen las respuestas.
- **Dos detalles que hacen tropezar:** si restringes la lista de herramientas, incluye `AskUserQuestion` o Claude no podrá preguntar. Y hoy no está disponible en los subagentes (instancias aparte que Claude lanza con la herramienta `Agent`). Según la documentación del SDK, estas preguntas son especialmente frecuentes en el modo plan (vídeo 13).

### 6 · Uno o todos

<p><button type="button" class="ir-a" data-t="898">▶ Ir a 14:58</button></p>

- Ana tiene cinco cosas pendientes: el formato negativo de los importes, la línea de reembolso en el ticket, el total del reembolso, una errata en el nombre de un test del carrito y la tarifa de Melilla mal copiada (pone 1209 céntimos y es 1290, la misma que Ceuta).
- **El criterio: ¿los arreglos se afectan entre sí?** Los tres primeros, sí: la línea usa el formato, y el total usa el formato y el importe del reembolso. Por separado, cada mensaje puede deshacer o contradecir lo que decidió el anterior, y Claude nunca ve el conjunto.
- **Lo que interactúa va junto**, en un solo mensaje detallado: los tres cambios, los ejemplos del formato, la línea exacta esperada, el límite de 40 caracteres de la norma del ticket y el comando para comprobarlo todo. Un cambio coherente y una sola ejecución de los tests.
- **Lo independiente, de uno en uno:** la errata y la tarifa no tienen nada que ver entre sí ni con el ticket. Cada una en su mensaje: pequeño, fácil de revisar, y si uno sale mal no arrastra al otro. El flujo de trabajo de la tienda ya pide una rama por cambio.
- Mezclarlo todo complica la revisión y un fallo en la tarifa se puede esconder entre los cambios del ticket. Partir los tres que se afectan es el problema contrario.
- A noviembre de 2026, la documentación de Claude Code no trata esta decisión: es un criterio de la guía de la certificación. Lo más parecido: si has corregido lo mismo dos veces y sigue mal, no hagas una tercera corrección; empieza de cero con `/clear` y escribe un solo prompt nuevo con lo que has aprendido.

### 7 · Repaso y práctica

<p><button type="button" class="ir-a" data-t="1024">▶ Ir a 17:04</button></p>

- **Cuatro ideas:**
  - Si una descripción da resultados distintos, enseña dos o tres pares de entrada y salida.
  - Antes de implementar, escribe los tests del comportamiento, de los casos límite y del rendimiento, e itera con los fallos reales sin tocar los tests.
  - En un terreno que no conoces, pide una entrevista y deja las decisiones en un fichero.
  - Lo que interactúa, en un mensaje; lo independiente, de uno en uno.
- **Tres preguntas para comprobar que lo tienes:**
  1. Pides ordenar los pedidos por urgencia y cada vez sale un orden distinto. ¿Qué le das a Claude?
  2. Claude dice que todos los tests pasan, pero no has visto la salida. ¿Qué le pides?
  3. Tienes que arreglar un redondeo del carrito y cambiar el texto de un botón. ¿Un mensaje o dos?
- **Práctica:** coge una función tuya con algo ambiguo. Escribe tres pares de entrada y salida y conviértelos en tests antes de pedir nada. Pide a Claude que la implemente hasta que pasen, sin tocarlos, y que te enseñe el comando y la salida. Si algo queda sin decidir, pídele primero que te entreviste.
- **Próximo vídeo:** Claude Code en la integración continua, donde estas comprobaciones tienen que funcionar sin nadie delante.

## Código y comandos

Los prompts, tests y ficheros de la demo.

### `src/tickets/ticket.js` · el fallo de los negativos

`Math.floor` redondea hacia abajo y el resto conserva el signo: `formatoEuros(-611)` devuelve `-7,-11 €`.

```js
export function formatoEuros(centimos) {
  const euros = Math.floor(centimos / 100);
  const resto = String(centimos % 100).padStart(2, '0');
  return `${euros},${resto} €`;
}
```

### `prompts/2-ejemplos.txt` · tres ejemplos en vez de una frase

```text
formatoEuros, en src/tickets/ticket.js, tiene que enseñar importes negativos:
son los reembolsos. Tiene que dar exactamente esto:

<examples>
<example>0 → "0,00 €"</example>
<example>611 → "6,11 €"</example>
<example>-611 → "-6,11 €"</example>
</examples>

Hoy formatoEuros(-611) devuelve "-7,-11 €".
```

### `src/tickets/negativos.test.js` · los ejemplos, convertidos en tests

```js
import test from 'node:test';
import assert from 'node:assert/strict';
import { formatoEuros } from './ticket.js';

// Los tres ejemplos del prompt, convertidos en tests.
test('cero céntimos se enseñan como 0,00 €', () => {
  assert.equal(formatoEuros(0), '0,00 €');
});

test('un importe positivo de 611 céntimos se enseña como 6,11 €', () => {
  assert.equal(formatoEuros(611), '6,11 €');
});

test('un reembolso de 611 céntimos se enseña como -6,11 €', () => {
  assert.equal(formatoEuros(-611), '-6,11 €');
});
```

Salida real, recortada:

```text
✔ cero céntimos se enseñan como 0,00 €
✔ un importe positivo de 611 céntimos se enseña como 6,11 €
✖ un reembolso de 611 céntimos se enseña como -6,11 €
ℹ pass 2
ℹ fail 1
  + '-7,-11 €'
  - '-6,11 €'
```

### `prompts/3-tests-primero.txt` · solo los tests

Comportamiento esperado, tres casos límite y un requisito de rendimiento. Pide los casos que falten y que no escriba la función.

```text
Vamos a escribir importeReembolso(pedido, lineasDevueltas) en src/devoluciones/reembolso.js.
Antes que nada, escribe solo sus tests, en src/devoluciones/reembolso.test.js:
- el caso normal: una taza de dos, sin devolver el envío;
- una línea que no está en el pedido;
- cero unidades;
- más unidades de las compradas;
- un pedido de 30000 líneas devuelto entero, en menos de 200 ms.
Los rechazos van con motivo, no con error (normas/plazos-devolucion.md).
Dime también qué casos límite se me han escapado. No escribas la función todavía.
```

### `src/devoluciones/reembolso.test.js` · la batería

```js
import test from 'node:test';
import assert from 'node:assert/strict';
import { importeReembolso } from './reembolso.js';

const pedido = {
  lineas: [
    { id: 'L1', nombre: 'Taza', precio: 1250, unidades: 2 },
    { id: 'L2', nombre: 'Camiseta', precio: 1990, unidades: 1 },
  ],
  envio: 611,
};

test('devolver una taza de dos reembolsa 1250 céntimos, sin el envío', () => {
  const r = importeReembolso(pedido, [{ id: 'L1', unidades: 1 }]);
  assert.deepEqual(r, { aceptada: true, importe: 1250 });
});

test('una línea que no está en el pedido se rechaza con motivo', () => {
  const r = importeReembolso(pedido, [{ id: 'L9', unidades: 1 }]);
  assert.deepEqual(r, { aceptada: false, motivo: 'La línea L9 no está en el pedido' });
});

test('devolver cero unidades se rechaza con motivo', () => {
  const r = importeReembolso(pedido, [{ id: 'L2', unidades: 0 }]);
  assert.deepEqual(r, { aceptada: false, motivo: 'Hay que devolver al menos una unidad' });
});

test('devolver más unidades de las compradas se rechaza con motivo', () => {
  const r = importeReembolso(pedido, [{ id: 'L2', unidades: 3 }]);
  const motivo = 'Se devuelven más unidades de las compradas';
  assert.deepEqual(r, { aceptada: false, motivo });
});

test('un pedido de 30000 líneas devuelto entero tarda menos de 200 ms', () => {
  const lineas = Array.from({ length: 30000 }, (_, i) =>
    ({ id: `L${i}`, nombre: 'Lápiz', precio: 100, unidades: 1 }));
  const devueltas = lineas.map((l) => ({ id: l.id, unidades: 1 }));
  const inicio = performance.now();
  const r = importeReembolso({ lineas, envio: 0 }, devueltas);
  assert.ok(performance.now() - inicio < 200, 'tarda 200 ms o más');
  assert.deepEqual(r, { aceptada: true, importe: 3000000 });
});
```

### `prompts/4-implementar.txt` · implementar sin tocar los tests

El comando, la prohibición de cambiar los tests y la prueba de que pasan.

```text
Ya he revisado los tests. Ahora implementa importeReembolso hasta que pase
node --test src/devoluciones/reembolso.test.js
Los tests no se tocan: no los borres ni los cambies para que pasen.
Cuando acabes, pégame el comando que has ejecutado y su salida.
```

### `src/devoluciones/reembolso.js` · el primer intento

Escrito por nosotros, no por Claude: pasa el caso normal y nada más. Con él, la salida real es 1 de 5.

```js
export function importeReembolso(pedido, lineasDevueltas) {
  let importe = 0;
  for (const devuelta of lineasDevueltas) {
    const linea = pedido.lineas.find((l) => l.id === devuelta.id);
    importe += linea.precio * devuelta.unidades;
  }
  return { aceptada: true, importe };
}
```

```text
✔ devolver una taza de dos reembolsa 1250 céntimos, sin el envío
✖ una línea que no está en el pedido se rechaza con motivo
✖ devolver cero unidades se rechaza con motivo
✖ devolver más unidades de las compradas se rechaza con motivo
✖ un pedido de 30000 líneas devuelto entero tarda menos de 200 ms
ℹ pass 1
ℹ fail 4
```

### `prompts/4b-pegar-fallos.txt` · pegar la salida entera

Cuando los tests los ejecutas tú, la salida va completa, sin resumir.

```text
Siguen fallando cuatro. Esta es la salida de node --test, sin recortar:

<pega aquí salidas/reembolso.txt>

Arréglalos sin tocar reembolso.test.js y vuelve a ejecutarlo.
```

### `prompts/5-caso-limite.txt` · el caso límite como ficha

```text
En src/devoluciones/devoluciones.js, un pedido sin entregar se rechaza
con un motivo que no es verdad. Caso exacto:

entrada: sePuedeDevolver(null, new Date('2026-11-25'))
hoy:     { aceptada: false, motivo: 'Han pasado más de 30 días' }
debe:    { aceptada: false, motivo: 'El pedido todavía no se ha entregado' }

Ya está en src/devoluciones/sin-entrega.test.js y falla. Arréglalo
sin cambiar ese test, y los dos de devoluciones.test.js siguen pasando.
```

El arreglo de referencia (nuestro) es una comprobación antes de restar las fechas:

```js
export function sePuedeDevolver(fechaEntrega, hoy) {
  if (fechaEntrega === null) {
    return { aceptada: false, motivo: 'El pedido todavía no se ha entregado' };
  }
  const dias = Math.floor((hoy - fechaEntrega) / MS_POR_DIA);
  if (dias <= DIAS_DE_PLAZO) return { aceptada: true };
  return { aceptada: false, motivo: 'Han pasado más de 30 días' };
}
```

### `prompts/6-entrevista.txt` · pedir la entrevista

```text
Quiero desglosar el IVA en el ticket y no lo tengo pensado.
Entrevístame hasta que puedas escribir la especificación,
y después escríbela en SPEC.md. No toques el código.
```

### `SPEC.md` · lo que puede salir de la entrevista

Escrito por nosotros como ejemplo de la forma; no lo ha generado Claude y no lleva tipos ni normas fiscales.

````markdown
# SPEC · IVA desglosado en el ticket

## Qué se quiere

Que el ticket diga, debajo del total, qué parte del total es impuesto.

## Decidido en la entrevista

- Los precios del catálogo ya llevan el impuesto incluido. El desglose se saca del total:
  no se suma nada al precio que paga el cliente.
- El impuesto se redondea una sola vez, sobre el total. Ya lo decía `normas/dinero.md`.

## Lo que ya estaba en el repositorio

- Importes en céntimos, como enteros. Para enseñarlos, `formatoEuros`.
- Ninguna línea del ticket pasa de 40 caracteres (`normas/formato-ticket.md`).

## Preguntas abiertas: no se implementan hasta tener respuesta

- ¿El envío entra en el desglose?
- ¿El desglose es igual para Canarias, Ceuta y Melilla, que ya tienen tarifa de envío propia
  en `src/envio/tarifas.js`? Lo confirma la asesoría.
- Qué tipo o tipos se aplican. No se escriben en el código hasta que los dé la asesoría.

## Fuera de alcance

- Facturas.
- Cambiar los precios del catálogo.

## Terminado significa

- Hay tests en `src/tickets/` para un ticket normal, uno de reembolso y uno de total cero.
- `node --test` pasa entero.
- Ninguna línea del ticket pasa de 40 caracteres.
````

### `entrevista.py` · contestar `AskUserQuestion` desde el Agent SDK

Sin ejecutar contra Claude. `can_use_tool` recibe las preguntas, las contesta con las respuestas preparadas de Ana y devuelve la entrada nueva; la lista `tools` incluye `AskUserQuestion` para que Claude pueda preguntar. El hook vacío lo pide la documentación del SDK para mantener abierto el canal de `can_use_tool`.

```python
async def can_use_tool(nombre, entrada, contexto):
    if nombre == "AskUserQuestion":
        respuesta = construir_respuesta(entrada)
        for pregunta in entrada.get("questions", []):
            preguntas_recibidas.append(pregunta["question"])
            print("\n" + formatear(pregunta))
            print("  Ana:", respuesta["answers"][pregunta["question"]])
        return PermissionResultAllow(updated_input=respuesta)
    if nombre in ("Read", "Glob", "Grep"):  # leer la tienda, sí: así encuentra las normas
        return PermissionResultAllow(updated_input=entrada)
    if nombre == "Write" and Path(entrada.get("file_path", "")).name == "SPEC.md":
        return PermissionResultAllow(updated_input=entrada)
    return PermissionResultDeny(message="Aquí solo se pregunta y se escribe SPEC.md.")


# Lo pide la documentación del SDK: un hook vacío mantiene abierto el canal de can_use_tool.
async def hook_vacio(entrada, tool_use_id, contexto):
    return {"continue_": True}


opciones = ClaudeAgentOptions(
    cwd=str(copia),
    tools=["Read", "Glob", "Grep", "Write", "AskUserQuestion"],
    can_use_tool=can_use_tool,
    hooks={"PreToolUse": [HookMatcher(matcher=None, hooks=[hook_vacio])]},
    max_turns=40,  # red de seguridad; por defecto no hay límite
)
```

La respuesta que devuelve tiene esta forma: las preguntas intactas y, para el texto de cada una, el `label` elegido o el texto libre de Ana.

```python
def construir_respuesta(entrada: dict) -> dict:
    """La entrada nueva de AskUserQuestion: las preguntas intactas y lo que contesta Ana."""
    preguntas = entrada.get("questions", [])
    respuestas = {p["question"]: elegir(p) for p in preguntas}
    return {"questions": preguntas, "answers": respuestas}
```

### `prompts/7-juntos.txt` · tres cambios que dependen unos de otros, en un mensaje

```text
Tres cambios del ticket de reembolso que dependen unos de otros. Hazlos juntos:
1. formatoEuros con negativos. Tiene que dar exactamente esto:
   0 → "0,00 €"  ·  611 → "6,11 €"  ·  -611 → "-6,11 €"
2. La línea de cada producto devuelto, con lineaTicket e importe negativo:
   "1 x Taza  -12,50 €"
3. Una última línea con el total de importeReembolso, también en negativo:
   "Total reembolso  -12,50 €"
Ninguna línea pasa de 40 caracteres (normas/formato-ticket.md).
Al acabar, node --test entero, y pégame el comando y la salida.
```

### `prompts/8-errata.txt` y `prompts/9-melilla.txt` · lo independiente, de uno en uno

```text
En src/carrito/carrito.test.js, el nombre del test dice «céntmos».
Cámbialo por «céntimos». Solo eso.
```

```text
En src/envio/tarifas.js, Melilla pone 1209 y su tarifa es 1290, la misma que Ceuta.
Corrígela y añade en src/envio/envio.test.js un test para Melilla.
```

## Fuentes

- [Buenas prácticas de Claude Code](https://code.claude.com/docs/en/best-practices): darle a Claude una comprobación, prompts concretos con fichero y síntoma, dejar que Claude te entreviste, pedir pruebas y empezar de cero tras dos correcciones.
- [Flujos de trabajo habituales](https://code.claude.com/docs/en/common-workflows): corregir un fallo con un test que lo reproduzca y trabajar con tests.
- [Buenas prácticas de prompts de la plataforma de Claude](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices): ejemplos dentro de etiquetas `<example>`, cuántos y cómo elegirlos, y tests escritos antes de un trabajo largo.
- [Referencia de herramientas](https://code.claude.com/docs/en/tools-reference): `AskUserQuestion`.
- [Entrada del usuario en el Agent SDK](https://code.claude.com/docs/en/agent-sdk/user-input): cómo llegan las preguntas a `can_use_tool` y cómo se devuelven `questions` y `answers`.
- Vídeos relacionados de la serie: 4 (hooks), 13 (modo plan), 15 (Claude Code en CI/CD) y 16 (few-shot en prompts a la API).

## Transcripción

<details>
<summary>Ver la transcripción de la locución</summary>

Texto de la locución tal como se dice en el vídeo (los nombres de fichero y de campo se leen en voz alta: «punto md» es <code>.md</code>).

**1 · Cuando no sale a la primera**

En el vídeo trece, Ana planificó con Claude Code las devoluciones parciales con reembolso de la tienda. Ahora toca construirlas. Y empiezan los tropiezos pequeños: un formato que sale distinto cada vez, una función que parece terminada y no lo está, una decisión que nadie ha tomado.

Casi nunca es que el modelo no sepa programar. La documentación de Claude Code lista las causas habituales cuando una sesión no sale como esperabas, y dos de ellas vienen al caso. Una: a Claude le falta información que no puede sacar del repositorio. Otra: dijo que había terminado porque no tenía forma de comprobar su propio trabajo.

Para cada tropiezo hay una técnica, y la clave es reconocer el síntoma. Si una descripción da resultados distintos cada vez, ejemplos de entrada y salida. Si los cambios rompen cosas o parecen acabados sin estarlo, tests escritos antes que el código. Si hay decisiones que nadie ha tomado, una entrevista. Y si falla un caso raro, ese caso concreto, con su entrada y su salida.

Y queda una pregunta que no es de técnica, sino de cómo mandar el trabajo. Cuando tienes varios problemas a la vez, ¿los das todos en un mensaje o vas de uno en uno? Vamos a recorrer las cuatro técnicas con la tienda delante, y terminamos con esa decisión.

**2 · Ejemplos en vez de prosa**

Primer tropiezo. Ana le pide a Claude: en el ticket, enseña los reembolsos en negativo. Parece una frase clara. Pero en negativo se puede leer de varias maneras. Con un signo menos delante. Con el importe entre paréntesis, como en contabilidad. O con la palabra reembolso y el importe sin signo.

Las tres lecturas son razonables. Y ese es el problema: si una sesión elige una y la siguiente elige otra, los tickets salen distintos según el día. No es un fallo de Claude. Es que la descripción admite varias transformaciones, y Claude tiene que escoger una.

Además, en la tienda hay un fallo de verdad. La función formato euros convierte céntimos en el texto del ticket. Lo hemos comprobado ejecutándola: con menos seiscientos once céntimos devuelve menos siete, coma, menos once euros. Divide redondeando hacia abajo, y el resto de la división conserva el signo. Nadie lo había visto porque hasta ahora no había importes negativos.

La técnica es dejar de describir la transformación y enseñarla. Ana escribe tres pares de entrada y salida. Cero céntimos dan cero coma cero cero euros. Seiscientos once dan seis con once. Y menos seiscientos once dan menos seis con once. Con esos tres, ya solo cabe una lectura: el signo menos delante, una sola vez, y el resto igual que siempre.

¿Por qué esos tres y no otros? Porque cada uno enseña algo que los otros no. El cero es el borde. El positivo es lo que ya funciona y no se puede romper. El negativo es lo nuevo. Cuando elijas ejemplos, busca eso: pocos, distintos entre sí, y que cubran justo donde puede haber dudas.

A noviembre de dos mil veintiséis, la guía de prompts de la plataforma de Claude dice que los ejemplos son una de las formas más fiables de fijar el formato, el tono y la estructura de la respuesta. Una de las más fiables, no la única. Y pide tres cosas: que se parezcan a tu caso real, que sean variados y cubran los casos límite, y que vayan dentro de etiquetas example, para no confundirlos con las instrucciones.

Sobre cuántos, las cifras no coinciden. La guía de la certificación habla de dos o tres ejemplos. La guía de la plataforma recomienda de tres a cinco. Con tres cumples las dos. Los ejemplos en prompts a la API los veremos en el vídeo dieciséis. En las páginas de Claude Code lo más parecido es señalar un ejemplo que ya existe en el código, sigue el patrón de tal fichero, o adjuntar ese fichero con arroba.

Y un paso más que merece la pena: convertir los ejemplos en tests. Los tres pares ya son tres comprobaciones. Ana los tiene en el fichero de tests de negativos. Al ejecutarlo, dos pasan y el negativo falla con el texto exacto que hemos visto. Ahora el ejemplo no solo le dice a Claude lo que quieres: lo comprueba. Y eso nos lleva a la segunda técnica.

**3 · Tests primero**

La siguiente pieza es importe reembolso. Recibe el pedido y las líneas que el cliente devuelve, y dice cuánto hay que reembolsar. Es una función con muchas formas de equivocarse. Si Ana pide sin más que la implemente, Claude escribirá algo razonable y dirá que ha terminado. Y los fallos los irá descubriendo Ana, de uno en uno.

La documentación de Claude Code lo explica así. Claude para cuando el trabajo parece terminado. Si no tiene nada que ejecutar para saber si de verdad lo está, solo puede guiarse por la apariencia. Y entonces, dice la página, el conjunto de tests eres tú: cada error se queda ahí hasta que te das cuenta.

La técnica es escribir primero la batería y después el código. Ana pide solo los tests, sin la función. Cinco casos. El normal: devolver una taza de dos, sin devolver el envío, como dicen las normas de la tienda. Una línea que no está en el pedido. Cero unidades. Más unidades de las compradas. Y un pedido de treinta mil líneas devuelto entero, que tiene que calcularse en menos de doscientos milisegundos.

Fíjate en que hay tres tipos de test, que son los que pide la guía de la certificación. El comportamiento esperado, que es el caso normal. Los casos límite, que son los tres del medio. Y un requisito de rendimiento, convertido en algo que pasa o falla. Ese último es de la guía: en las páginas de la documentación que hemos leído hay tests primero y casos límite, pero no tests de rendimiento.

El prompt termina con dos frases. Una: dime qué casos límite se me han escapado. La documentación de Claude Code propone justo eso, pedirle que busque condiciones de error, valores en el límite y entradas inesperadas que hayas pasado por alto. La otra: no escribas la función todavía. Y Ana lee los tests antes de seguir, porque desde ahora son la definición de terminado. Un test mal escrito se va a cumplir al pie de la letra.

Ahora sí, a implementar. El prompt da el comando que hay que ejecutar y pone una condición: los tests no se tocan, ni se borran ni se cambian para que pasen. La guía de prompts de la plataforma lo recomienda para trabajos largos: escribir los tests antes de empezar y dejar claro que quitarlos o editarlos es inaceptable, porque así se esconde lo que falta o lo que está roto.

Supón que el primer intento queda así. Ojo: lo hemos escrito nosotros para el ejemplo, no es de Claude. Busca cada línea devuelta en el pedido y suma precio por unidades. El caso normal funciona. Lo que sí es real es la salida de los tests, porque la hemos ejecutado en la tienda: uno pasa y cuatro fallan.

Cada fallo dice algo concreto. La línea que no está en el pedido da un error en vez de un motivo, porque intenta leer el precio de algo que no existe. Las cero unidades se aceptan con un reembolso de cero. Las unidades de más se aceptan y se reembolsa más de lo que se pagó. Y el pedido largo se pasa mucho del límite, porque por cada línea devuelta recorre otra vez el pedido entero.

Aquí empieza la iteración. En Claude Code, con el comando en el prompt, Claude ejecuta los tests él mismo, lee la salida y corrige. La documentación lo llama darle a Claude una comprobación: algo que devuelve pasa o falla. Con eso, cierra el bucle solo. Cambia, ejecuta, lee el fallo, corrige y vuelve a ejecutar, sin que tú tengas que mirar.

Y cuando los tests los ejecutas tú, en otra terminal o porque ha fallado la integración continua, lo que le das a Claude es la salida, entera. No un resumen. Decir falla lo de las unidades obliga a Claude a adivinar. La salida dice qué test falla, qué se esperaba y qué ha salido. Eso es iterar compartiendo los fallos, que es lo que pide la guía.

Y al final, pide pruebas. El prompt pide el comando ejecutado y su salida. La documentación avisa de que todo pasa, dicho sin más, dice muy poco, y que leer la salida es más rápido que volver a ejecutarlo tú. Por cierto, hemos comprobado que esta batería se puede pasar: una solución de referencia nuestra pasa los dieciséis tests de la tienda.

Esa comprobación se puede exigir con más o menos fuerza. La documentación las ordena de menos a más estricta. En el prompt, como ha hecho Ana. Como objetivo, con el comando goal, que otro modelo revisa después de cada turno. O con un hook stop, que impone Claude Code; los hooks son del vídeo cuatro. La guía pide la primera.

**4 · Un caso límite, con su entrada y su salida**

Otro tipo de tropiezo: algo que funciona en general y falla en un caso concreto. La función se puede devolver decide si un pedido entregado sigue dentro del plazo de treinta días. Con los dos tests que tiene, funciona. Pero un pedido que todavía no se ha entregado no tiene fecha de entrega.

Lo hemos comprobado. Sin fecha, con un valor nulo, la función lo rechaza diciendo que han pasado más de treinta días. No es verdad: no ha pasado ningún día, el pedido ni siquiera ha llegado. Al restar, el nulo cuenta como cero, que para una fecha es el uno de enero de mil novecientos setenta.

La corrección en prosa sería algo así: arregla lo de los pedidos sin entregar. Y Claude tendría que adivinar qué quieres. ¿Aceptar la devolución? ¿Rechazarla? ¿Con qué motivo? ¿Lanzar un error? Cada una de esas es una decisión, y no la has tomado tú.

La técnica es dar el caso como una ficha: con esta entrada, esta salida. Entrada: nulo y la fecha de hoy. Lo que sale hoy: un rechazo con un motivo falso. Lo que tiene que salir: un rechazo con el motivo el pedido todavía no se ha entregado. Tres líneas, sin nada que interpretar.

La documentación de Claude Code va en la misma dirección. Un prompt concreto nombra el fichero, describe el síntoma y dice qué significa arreglado, y eso suele ahorrar una ronda de correcciones. Su ejemplo para un fallo es escribir un test que lo reproduzca y que falle, y después arreglarlo. Ana ya lo tiene: el caso está en el fichero de tests sin entrega, y hoy falla con el motivo exacto que dice la ficha.

El prompt añade un límite: los dos tests que ya había tienen que seguir pasando. Lo más habitual al arreglar un caso límite es romper el caso normal. Con los tests nuevos y los viejos en el mismo comando, Claude ve las dos cosas a la vez.

¿Y en qué se diferencia de los ejemplos del capítulo dos? Los ejemplos fijan una transformación para todas las entradas: cómo se escribe cualquier importe. El caso límite fija el comportamiento en un punto que nadie había pensado. Las dos técnicas comparten la forma: una entrada concreta y la salida exacta que esperas.

**5 · La entrevista**

La siguiente tarea es de otro tipo. Ana tiene que sacar el IVA desglosado en el ticket, y en el equipo nadie conoce bien ese terreno. La tienda ya tiene tarifas de envío propias para Canarias, Ceuta y Melilla, y nadie sabe si eso afecta también al ticket. Aquí los ejemplos no sirven: Ana no sabe todavía qué salida quiere.

Si le pide a Claude que lo implemente sin más, Claude decidirá por ella. Si los precios llevan el impuesto dentro, dónde se redondea, qué pasa con el envío. Cada decisión será razonable, y ninguna la habrá tomado el equipo. Aparecerán más tarde, en una revisión de código o en la queja de un cliente.

La técnica es pedirle a Claude que te entreviste. La documentación de Claude Code la recoge con este nombre: haz una lluvia de ideas con Claude primero. Y propone un prompt casi igual al de Ana: entrevístame hasta que puedas escribir la especificación, y después escríbela en spec punto eme de. Ana añade una frase: no toques el código.

Lo que se espera, según la documentación, es que Claude vuelva con preguntas de opción múltiple sobre lo que no has decidido, y que siga preguntando hasta que las respuestas formen una especificación. En el caso de Ana, preguntas como estas. ¿Los precios del catálogo llevan ya el impuesto incluido? ¿Se redondea en cada línea o una vez sobre el total? ¿El envío entra en el desglose? ¿Es igual en Canarias, Ceuta y Melilla? Son un ejemplo nuestro: las de verdad las escribe Claude.

Fíjate en la segunda. La norma de importes de la tienda ya lo dice: el impuesto se calcula al final, sobre el total, y se redondea una sola vez. Si Claude la ha leído, puede proponerlo como opción, y a Ana solo le queda confirmarlo. Las otras tres no están escritas en ninguna parte. Por eso hacía falta preguntar.

Y hay dos que Ana no sabe contestar: el envío y los territorios. La entrevista también sirve para eso. Lo que no se sabe queda escrito como pregunta abierta, en vez de decidirse en silencio dentro del código. En este vídeo no las contestamos: son para quien lleva los impuestos en la tienda, no para Claude.

El resultado es spec punto eme de. Qué se quiere, qué se ha decidido, qué estaba ya en el repositorio, las preguntas abiertas, qué queda fuera y qué significa terminado. El nuestro lo hemos escrito nosotros para enseñar la forma. El paso siguiente, según la documentación, es empezar una sesión nueva que construya a partir de ese fichero, con el contexto limpio y una definición de terminado por escrito.

En Claude Code, las preguntas llegan con una herramienta, ask user question. Cada llamada trae de una a cuatro preguntas, y cada pregunta, de dos a cuatro opciones y una cabecera corta, de doce caracteres como mucho. Se contesta eligiendo una opción, o escribiendo tu propio texto.

Lo mismo se puede hacer desde un programa, con el Agent SDK. La pregunta llega a la función can use tool, con el nombre de herramienta ask user question. Tu programa la enseña, recoge la respuesta y devuelve permission result allow con updated input. Dentro van las preguntas tal como llegaron, en questions, y las respuestas, en answers: para el texto de cada pregunta, el label de la opción elegida.

En nuestra demo, las respuestas de Ana están preparadas de antemano. Como las preguntas las escribe Claude, no sabemos su texto exacto. Cada respuesta se empareja por palabras clave, y si ninguna opción encaja, Ana contesta con texto libre, que la documentación también admite. Así es como le llega a Claude un no lo sé, apúntalo como pregunta abierta. Esta parte no se ha ejecutado contra Claude: solo hemos probado en local cómo se construyen las respuestas.

Dos detalles que hacen tropezar. Si restringes la lista de herramientas, tienes que incluir ask user question, o Claude no podrá preguntar. Y hoy esa herramienta no está disponible en los subagentes que se lanzan con la herramienta Agent. Además, la documentación del SDK dice que estas preguntas son especialmente frecuentes en el modo plan, que es justo lo que vimos en el vídeo trece.

**6 · Uno o todos**

Queda la última decisión, que no va de cómo describir un problema, sino de cómo mandarlo. Ana tiene cinco cosas pendientes. El formato negativo de los importes. La línea de reembolso en el ticket. El total del reembolso. Una errata en el nombre de un test del carrito. Y la tarifa de Melilla mal copiada: pone mil doscientos nueve céntimos, y es mil doscientos noventa, la misma que Ceuta.

El criterio es una pregunta: ¿los arreglos se afectan entre sí? Los tres primeros, sí. La línea de reembolso usa el formato. El total usa el formato y el importe del reembolso. Si arreglas el formato en un mensaje, la línea en otro y el total en un tercero, cada mensaje puede deshacer o contradecir lo que decidió el anterior, y Claude nunca ve el conjunto.

Así que van juntos, en un solo mensaje detallado. Los tres cambios. Los ejemplos del formato. La línea exacta que se espera. El límite de cuarenta caracteres que pone la norma del ticket. Y el comando para comprobarlo todo al final. Un mensaje, un cambio coherente y una sola ejecución de los tests que lo verifica entero.

Los otros dos no tienen nada que ver ni entre ellos ni con el ticket. La errata es una palabra en el nombre de un test. La tarifa es un número en el fichero de tarifas, más un test para que no vuelva. Cada uno va en su propio mensaje: pequeño, fácil de revisar, y si uno sale mal, no arrastra al otro. Además, el flujo de trabajo de la tienda ya pide una rama por cambio.

Si los metes en el mensaje del ticket, el cambio mezcla cosas que no van juntas, la revisión cuesta más, y un fallo en la tarifa se puede esconder entre los cambios del ticket. Y si partes los tres que se afectan, tienes el problema contrario. La regla corta: lo que interactúa, junto; lo que es independiente, de uno en uno.

A noviembre de dos mil veintiséis, la documentación de Claude Code no trata esta decisión: es un criterio de la guía de la certificación. Lo más parecido que dice es esto. Si has corregido lo mismo dos veces y sigue mal, no hagas una tercera corrección. Empieza de cero con el comando clear y escribe un solo prompt nuevo que recoja lo que has aprendido.

**7 · Repaso y práctica**

Cuatro ideas para llevarte. Si una descripción da resultados distintos, enseña dos o tres pares de entrada y salida. Antes de implementar, escribe los tests del comportamiento, de los casos límite y del rendimiento, e itera con los fallos reales sin tocar los tests. En un terreno que no conoces, pide una entrevista y deja las decisiones en un fichero. Y lo que interactúa va en un mensaje; lo independiente, de uno en uno.

Tres preguntas para comprobar que lo tienes. Una: pides ordenar los pedidos por urgencia, y cada vez sale un orden distinto; ¿qué le das a Claude? Dos: Claude dice que todos los tests pasan, pero no has visto la salida; ¿qué le pides? Tres: tienes que arreglar un redondeo del carrito y cambiar el texto de un botón; ¿un mensaje o dos?

La práctica. Coge una función tuya que tenga algo ambiguo. Escribe tres pares de entrada y salida y conviértelos en tests antes de pedir nada. Después pide a Claude que la implemente hasta que pasen, sin tocarlos, y que te enseñe el comando y la salida. Y si algo queda sin decidir, pídele primero que te entreviste.

En el siguiente vídeo, Claude Code sin nadie delante: lo llevamos a la integración continua, donde las comprobaciones de hoy tienen que funcionar sin que nadie mire.

</details>

