---
title: "Vídeo 16 · Criterios explícitos y few-shot"
description: "De un revisor automático que habla demasiado a uno útil: criterios explícitos de qué se informa y qué no, severidades definidas con código, la categoría que hace ruido y ejemplos few-shot para los casos dudosos y para extraer datos de correos."
ruta: "claude-certified-architect"
orden: 16
duracion: "21 min"
video: "16-criterios-explicitos-y-few-shot.mp4"
subtitulos: "/subtitulos/claude-certified-architect/16-criterios-explicitos-y-few-shot.es.vtt"
---

De un revisor automático que habla demasiado a uno útil: criterios explícitos de qué se informa y qué no, severidades definidas con código, la categoría que hace ruido y ejemplos few-shot para los casos dudosos y para extraer datos de correos.

<p class="guia__nota">Dura 21 min. Los títulos de cada capítulo saltan a ese punto del vídeo.</p>

> **Sobre la demo:** las listas de hallazgos que se miden en el vídeo están **escritas a mano** para enseñar cómo se mide; no son respuestas del modelo. Lo ejecutado de verdad es `contar.py` (en local, sin API) y los importes con node. `revisar.py` y `fichas.py` no se han ejecutado contra Claude: lo que hacen es lo que se espera.

## Resumen por capítulos

### 1 · Un revisor que habla demasiado

<p><button type="button" class="ir-a" data-t="19">▶ Ir a 0:19</button></p>

- La tienda tiene un revisor automático: cada cambio pasa por Claude antes de fusionarse, y lo que escribe lo lee quien hizo el cambio. Su prompt cabe en una línea: «Revisa este cambio del código de la tienda y sé conservador.»
- **El cambio de hoy:** un envío urgente (7,90 € hasta 5 kg, 0,35 € por kilo de más, gratis a partir de 80 €) y un descuento del 5 % a partir de 10 unidades. Unas cuarenta líneas con **cuatro fallos puestos a propósito**.
- **Lo que esperamos del prompt vago** (lista escrita a mano): ocho comentarios. Que los nombres están en español, que el 5 es un número mágico, que se recorren las líneas dos veces, que los importes deberían ser enteros… y, en medio, uno que sí importa: el envío urgente no se redondea a céntimos (con 5,5 kg devuelve `8.075000000000001`).
- **Para medir**, `contar.py` compara los hallazgos con los cuatro fallos conocidos. Con esa lista: **8 hallazgos, acierta 1 de 4, sobran 7**.
- **Piensa en quien lo lee:** siete comentarios inútiles y uno útil, con el mismo tono. Al tercer cambio deja de leerlos, y el día que el revisor acierta nadie le hace caso. El modelo ve el fallo; lo que falta es decirle qué nos importa.
- **El plan:** primero **criterios** (qué se informa, qué se deja pasar y con qué severidad); después **ejemplos** dentro del prompt para los casos dudosos y la forma de la salida; y al final, ejemplos para sacar datos de correos.

### 2 · Qué se informa y qué se deja pasar

<p><button type="button" class="ir-a" data-t="145">▶ Ir a 2:25</button></p>

- La guía de prompts de la documentación de Claude dice que responde bien a instrucciones claras y explícitas, y propone una prueba: enseña tu prompt a un compañero que no conozca la tarea. Si se lía, Claude también. «Sé conservador» no pasa la prueba: ¿conservador con qué?
- **Un criterio explícito** dice exactamente cuándo se informa algo. No «comprueba que está bien», sino una regla: informa si un importe sale mal o si un dato personal acaba en un log.
- **Lo que se informa, por categorías,** cada una con una frase que dice qué entra: **importes** (envíos y descuentos incluidos), **seguridad** y **datos personales** (un correo o una dirección en un log). Son las cosas que pueden costarle dinero o un disgusto a un cliente.
- **Lo que se deja pasar, igual de importante:** estilo, formato y nombres, y las costumbres del proyecto. En la tienda los nombres van en español y los importes se guardan en euros redondeados a céntimos con `Math.round(x * 100) / 100`. Si es norma de la casa, se escribe y se deja de discutir.
- **Explica el porqué de cada norma,** como aconseja la documentación: Claude puede generalizar a partir de la explicación. No es lo mismo «no comentes los nombres» que «van en español porque es norma del proyecto».
- **El punto que más se malinterpreta:** la guía de la certificación dice que instrucciones como «sé prudente» o «informa solo de lo que tengas muy claro» no dan la precisión de unos criterios por categorías, y pide escribir criterios en vez de filtrar por la confianza del modelo.
- **Dos palabras:** la **precisión** es qué parte de lo que informa el revisor es un fallo de verdad; la **exhaustividad**, qué parte de los fallos de verdad llega a informar. Un revisor que no dice nada nunca se equivoca y no sirve. Hacen falta las dos.
- **El matiz de la documentación** (a noviembre de 2026, en la página de uno de los modelos actuales): frases como «sé conservador», «informa solo de lo grave» o «no seas quisquilloso» el modelo puede seguirlas al pie de la letra. Investiga, encuentra los fallos y no informa de los que quedan bajo el listón. La precisión suele subir y la exhaustividad puede caer: puedes quedarte sin ver fallos reales sin saber cuáles.
- **Por eso esa página recomienda un umbral concreto,** no una palabra como «importante». Su ejemplo: informa de cualquier fallo que pueda causar un comportamiento incorrecto, un test que falla o un resultado engañoso, y omite solo los detalles de estilo o de nombres.
- **Nuestro prompt hace las dos cosas:** categorías y un umbral concreto dentro de ellas. No pide «solo lo que tengas muy seguro». La misma página sugiere separar el paso que encuentra del que filtra; eso, en el vídeo 20.
- **Con criterios** (otra lista escrita a mano, medida igual): **6 hallazgos, acierta 4 de 4, sobran 2**. Los dos que sobran no son ruido: son casos dudosos, y se resuelven con ejemplos en el capítulo 5.

### 3 · Severidades que salen siempre igual

<p><button type="button" class="ir-a" data-t="370">▶ Ir a 6:10</button></p>

- Quien lee quiere saber también qué es urgente. Si un día un redondeo mal hecho es grave y al siguiente menor, la severidad no sirve para ordenar nada.
- **Cada nivel, con un criterio explícito y un fragmento de código:**

| Severidad | Criterio | Fragmento |
|---|---|---|
| Alta | Con datos normales, el cliente paga o ve un importe equivocado, o un dato personal acaba donde no debe | `total += linea.precio;` (olvida multiplicar por la cantidad) |
| Media | Solo falla en un caso límite: un umbral, una lista vacía, un cero | `const media = total / lineas.length;` (con el carrito vacío divide entre 0) |
| Baja | Funciona con los datos de hoy, pero falta una comprobación que el resto del código sí hace | `return precio * (1 - pedido.cupon.porcentaje / 100);` (sin mirar si hay cupón) |

- Ninguna definición dice «grave» o «importante» a secas: dice qué tiene que pasar, y el fragmento le da al modelo algo con qué comparar.
- **Los cuatro fallos del cambio:** el envío sin redondear y el correo en el log, **alta**; el envío gratis que cobra a quien compra 80 € justos, **media**; la función que no comprueba sus entradas (sin el peso, el envío ni da un número), **baja**.
- **Code Review de Claude Code** (el servicio que revisa las pull requests de GitHub, en los planes Team y Enterprise) tiene tres niveles: *Important* (hay que arreglarlo antes de fusionar), *Nit* (menor, no bloquea) y *Pre-existing* (ya estaba antes del cambio). A noviembre de 2026 lee un fichero `REVIEW.md` en la raíz donde dices qué cuenta como *Important* en tu proyecto.
- **Diferencia con la guía de la certificación:** el ejemplo de `REVIEW.md` de la documentación define *Important* con clases de fallo (lógica incorrecta, consultas sin acotar, datos personales en logs), sin fragmentos de código por nivel. Eso lo añade la guía de la certificación, y en tu prompt puedes ponerlos. Un detalle práctico, a diciembre de 2026: el comando `/code-review`, el que lanzas en tu sesión, también sigue ese fichero, pero lee el de la rama principal del repositorio remoto, no el que estés cambiando en la tuya.

### 4 · La categoría que hace ruido

<p><button type="button" class="ir-a" data-t="518">▶ Ir a 8:38</button></p>

- Entre los comentarios que sobraban hay uno que se repite en cada cambio: «posible problema de rendimiento». En una tienda con carritos de diez líneas, casi nunca es verdad.
- **La idea que más se olvida:** una categoría con muchos falsos positivos no molesta solo en su categoría. Hace que el equipo deje de fiarse del revisor entero: quien ha descartado veinte avisos de rendimiento lee el de datos personales con la misma desgana. La categoría mala arrastra a las buenas.
- **La salida que propone la guía de la certificación: apagarla por un tiempo,** mientras reescribes su criterio. El revisor recupera la confianza con las categorías que aciertan y tú mejoras la que falla sin prisa.
- En la demo, cada categoría es un interruptor: rendimiento está escrita pero apagada, y el prompt solo incluye las encendidas. Con un criterio mejor (por ejemplo, informar solo de lo que se repite por cada pedido y no por cada línea del carrito), la vuelves a encender y mides otra vez.
- **En Code Review** (en lo consultado a noviembre de 2026) no hay un interruptor por categoría, pero sí lo mismo con palabras en `REVIEW.md`: una lista de lo que no se informa (rutas, ficheros o clases de fallo) o subir el listón en una zona («en `scripts/`, informa solo si es casi seguro y grave»).
- **Otra receta de esa página: exigir evidencia.** Que cada afirmación sobre el código lleve la cita del fichero y la línea, en vez de deducirse del nombre de una función. Nuestro formato lo pide. La razón de fondo: cada hallazgo equivocado le cuesta al autor una vuelta.

### 5 · Ejemplos para los casos dudosos

<p><button type="button" class="ir-a" data-t="637">▶ Ir a 10:37</button></p>

- **Los dos hallazgos que sobraban:** el descuento por volumen redondea hacia abajo cuando el resto del proyecto redondea al más cercano, pero el comentario dice que es a propósito (para no pasar nunca del 5 % anunciado). Y un test usa `79.999`, un importe que la tienda nunca tendría, a propósito, para probar justo por debajo del límite del envío gratis. Una regla de una línea no distingue bien lo intencionado de lo que no.
- **Few-shot:** unos pocos casos resueltos dentro del prompt. La guía de la certificación los presenta como la técnica más eficaz cuando las instrucciones detalladas no consiguen una salida coherente. La documentación es más prudente: **una de las formas más fiables** de dirigir formato, tono y estructura; y otra página dice que ejemplos de la salida funcionan mejor que instrucciones abstractas.
- **Tres ejemplos, uno por tipo de duda:** un redondeo que parece un fallo y es intencionado (puntos de fidelidad redondeados hacia abajo, con un comentario que da la regla); un test que rompe una norma a propósito; y un importe sin redondear que sí es un fallo (papel de regalo a 1,15 €: con 3 unidades da `3.4499999999999997`).
- **Anatomía de cada ejemplo:** el caso (una línea con su fichero), la decisión (se informa o no) y el porqué en una frase; si se informa, el hallazgo completo. Todos dentro de `<examples>`, cada uno en su `<example>`, para que no se confundan con las instrucciones, como recomienda la documentación.
- **El primero y el tercero forman pareja:** los dos son redondeos, uno aceptable y otro fallo. Esa pareja quita los falsos positivos sin que el revisor deje de informar de los redondeos mal hechos. Con uno solo, podría aprender que los redondeos no se comentan nunca.
- **Lo importante es el porqué.** Sin él, un ejemplo solo enseña ese caso; con él, enseña el criterio. Por eso ninguno de los ejemplos está en el cambio revisado: los puntos de fidelidad no son el descuento por volumen, pero se resuelven igual. Eso es lo que la guía de la certificación llama **generalizar**.
- **Di el alcance:** a noviembre de 2026, la documentación de uno de los modelos actuales dice que interpreta las instrucciones al pie de la letra y no extiende una instrucción de un caso a otro por su cuenta. El prompt acaba así: «Estos ejemplos son ilustrativos: aplica el mismo criterio a cualquier caso parecido.»
- **El porqué es una explicación breve, no el razonamiento del modelo.** A noviembre de 2026, la documentación avisa de que en los modelos actuales pedir el razonamiento en la salida (una sección de pensamiento o un campo «razonamiento») puede provocar una **negativa**, y unos ejemplos que enseñan razonamiento entre etiquetas de pensamiento, también. Sí puedes pedir una explicación breve o la evidencia de un resultado.
- **Cuántos:** la guía de la certificación dice de dos a cuatro, centrados en los casos ambiguos; la guía de prompts de la documentación, de tres a cinco. Tres caben en las dos. Más importante que el número: que sean **variados**, cubran casos límite y varíen lo bastante para que el modelo no copie un patrón sin querer. Puedes pedirle a Claude que evalúe tus ejemplos o que escriba más a partir de los tuyos.
- **Los ejemplos también fijan la forma de la salida:** el tercero trae el hallazgo entero en cuatro líneas (dónde, problema con evidencia, severidad y arreglo). El modelo imita la longitud, el tono y la estructura de los ejemplos, así que un ejemplo descuidado se copia igual de bien.
- **Un truco que ya no sirve:** escribir tú el principio de la respuesta del modelo (*prefill*) para fijar el formato. En los modelos actuales esa petición da error. Si un programa necesita los datos con una forma garantizada, eso no lo da un ejemplo: es el vídeo 17.
- **Con criterios y ejemplos** se espera que los dos dudosos desaparezcan y los cuatro fallos sigan. **No damos cifra porque no la hemos medido.** `revisar.py` manda el mismo cambio con los tres prompts y pasa cada respuesta por `contar.py`; la cifra de verdad sale cuando lo ejecutes.

### 6 · Ejemplos para sacar datos de un correo

<p><button type="button" class="ir-a" data-t="952">▶ Ir a 15:52</button></p>

- **Otra tarea:** convertir cada correo de un cliente con un problema de envío en una ficha de cuatro líneas para soporte: pedido, artículo, cantidad afectada y qué ha pasado.
- **Los correos no son uniformes:** uno lo cuenta en una frase; otro va en lista con sus propios rótulos; otro es una respuesta, y el número de pedido está abajo, en nuestro correo citado. Y las cantidades vienen como las dice la gente: «un par», «media docena».
- **El fallo típico no es inventar, sino dejar vacío un dato que sí estaba:** el modelo no ve el número en la respuesta y escribe que no consta, o copia «media docena» cuando la ficha pide una cifra. La guía de la certificación pide justo esto: ejemplos con documentos de estructura distinta, para que no salgan vacíos los campos que sí estaban.
- **Tres ejemplos, uno por forma:** en una frase (media docena de vasos, dos rajados: la cantidad son las unidades afectadas, 2, no 6); en lista (el pedido rotulado como «referencia de compra»); y una respuesta con el número en el correo citado. Cada uno con su porqué en una línea.
- **El tercero resuelve una elección dudosa:** los peluches llegaron empapados y, de paso, el cliente quiere devolver una lámpara del mismo pedido. ¿Incidencia de envío o devolución? El ejemplo decide y dice por qué: la ficha es para la incidencia; la devolución tiene su trámite, se anota y se pasa a devoluciones. Es lo que la guía de la certificación llama resolver con ejemplos una petición ambigua.
- **La otra cara:** que un dato pueda estar escondido no significa sacarlo de donde sea. En un correo de prueba, el cliente no dice cuántas pinturas de dedos: la ficha tiene que decir «no consta». El prompt lo pide con todas las letras. Encontrar un dato escondido y no inventar uno que falta son problemas distintos.
- **Sobre las invenciones:** la guía de la certificación dice que los ejemplos las reducen al extraer datos. A noviembre de 2026, la página de la documentación sobre reducir invenciones no nombra los ejemplos; propone dar permiso para decir que no se sabe, pedir citas literales antes de trabajar con documentos largos y comprobar cada afirmación con una cita. Nuestro «no consta» es la primera.
- `fichas.py` manda los tres correos de prueba sin ejemplos y con ellos, y compara pedido y cantidad con lo esperado. Lo que se cuenta que puede pasar sin ejemplos (un pedido que no consta en la respuesta, una cantidad en palabras) es lo que se espera: la demo no se ha ejecutado contra Claude.

### 7 · Repaso y práctica

<p><button type="button" class="ir-a" data-t="1154">▶ Ir a 19:14</button></p>

- **Cuatro ideas:**
  - Un criterio explícito dice cuándo se informa algo; «sé conservador» no lo dice y, además, hoy puede esconderte fallos.
  - Lo que se deja pasar se escribe igual que lo que se informa, con su porqué.
  - Cada severidad lleva un criterio y un fragmento de código.
  - Los ejemplos, pocos, variados y con su porqué en una frase, resuelven los casos dudosos y fijan la forma de la salida.
- **Tres preguntas para comprobar que lo tienes:**
  1. Tu revisor acierta en seguridad, pero el equipo ha dejado de leerlo. ¿Qué miras primero y qué haces mientras lo arreglas?
  2. En tus ejemplos escribes el razonamiento completo entre etiquetas de pensamiento. ¿Qué puede pasar y qué pondrías en su lugar?
  3. Una ficha sale con el pedido sin rellenar y el número estaba en el correo citado. ¿Lo arreglas con una instrucción o con un ejemplo, y por qué?
- **Práctica:** coge un cambio real de tu código y escribe un revisor con tres categorías que se informan, una lista de lo que se omite y tres severidades con su fragmento. Apunta a mano los fallos que sabes que tiene el cambio. Mide el prompt vago y el tuyo con un recuento como el de `contar.py`. Añade tres ejemplos de casos dudosos y vuelve a medir.
- **Próximo vídeo:** salida estructurada con tool use: de un formato que pide el prompt a un JSON que cumple un esquema.

## Código y comandos

Los prompts y ficheros de la demo.

### `cambio.diff` · el envío urgente, con dos de los fallos

Sin redondeo a céntimos y con `>` donde la norma dice «a partir de 80 €». Tampoco comprueba sus entradas.

```diff
+export function gastosEnvioUrgente(subtotal, kilos) {
+  if (subtotal > LIMITE_URGENTE_GRATIS) return 0;
+  const extra = Math.max(0, kilos - 5) * EXTRA_POR_KILO;
+  return COSTE_URGENTE + extra;
+}
```

Y el correo del cliente, en un log:

```diff
+export function totalUrgente(pedido) {
+  const sinIVA = totalConCupon(pedido.lineas, pedido.cupon);
+  const envio = gastosEnvioUrgente(sinIVA, pedido.kilos);
+  console.log('urgente', pedido.email, sinIVA, envio);
+  return Math.round((aplicarIVA(sinIVA) + envio) * 100) / 100;
+}
```

### `contar.py` · medir dos listas escritas a mano

Ejecutado en local, sin API (salida recortada: sin la lista de lo que sobra con el prompt vago). Las listas son nuestras, no salidas del modelo.

```text
$ python3 contar.py
Hallazgos escritos a mano, no salidas del modelo.

Prompt vago:   8 hallazgos · acierta 1 de 4 · sobran 7
Con criterios: 6 hallazgos · acierta 4 de 4 · sobran 2
   sobra: src/carrito.js:52
   sobra: test/envio.test.js:30
```

### `prompts.py` · el prompt vago

```python
VAGO = "Revisa este cambio del código de la tienda y sé conservador."
```

### `prompts.py` · criterios, umbral, severidades y formato

Las categorías se pueden apagar sin borrarlas; rendimiento está apagada. Lo que se omite lleva su porqué, el umbral es concreto y cada severidad trae su fragmento.

```python
# Qué se informa, por categorías. Cada una se puede apagar sin borrarla.
CATEGORIAS = {
    "importes": (True, "un importe, un envío o un descuento que sale mal, sin redondear "
                       "a céntimos o como NaN"),
    "seguridad": (True, "secretos en el código, datos del cliente que llegan sin comprobar "
                        "a una consulta o a un fichero"),
    "datos personales": (True, "correos, nombres, teléfonos o direcciones en un log "
                               "o en un mensaje de error"),
    "rendimiento": (False, "apagada mientras reescribimos su criterio"),
}

# Qué se omite, aunque parezca mejorable.
SE_OMITE = """\
- Estilo, formato y nombres. Los nombres van en español: es norma del proyecto.
- La forma de guardar importes. La tienda trabaja en euros y redondea cada importe
  a céntimos con Math.round(x * 100) / 100. No propongas enteros ni librerías decimales.
- Mejoras que no cambian ningún resultado."""

# El umbral, dicho en concreto y no con palabras como «importante» o «conservador».
UMBRAL = (
    "Dentro de las categorías activas, informa de cualquier fallo que pueda dar un resultado "
    "incorrecto, un test que falla o un importe engañoso. Omite solo lo de la lista de abajo."
)

# Cada nivel, con su criterio y un fragmento de código de la tienda.
SEVERIDADES = """\
alta: con datos normales, el cliente paga o ve un importe equivocado,
  o un dato personal acaba donde no debe.
  Ejemplo: total += linea.precio;  // olvida multiplicar por la cantidad
media: solo falla en un caso límite: justo en un umbral, una lista vacía, un cero.
  Ejemplo: const media = total / lineas.length;  // con el carrito vacío divide entre 0
baja: funciona con los datos de hoy, pero falta una comprobación que el resto del código hace.
  Ejemplo: return precio * (1 - pedido.cupon.porcentaje / 100);  // sin mirar si hay cupón"""

# La forma exacta de cada hallazgo: dónde, qué problema, qué severidad y qué arreglo.
FORMATO = """\
Escribe cada hallazgo así, separado del siguiente por una línea en blanco:
Dónde: fichero:línea (la línea del fichero nuevo)
Problema: una frase, con la evidencia del código
Severidad: alta, media o baja
Arreglo: el cambio que propones
Si no hay nada que informar, responde solo: Sin hallazgos."""
```

El prompt de sistema se monta con las categorías encendidas y cada parte en su etiqueta:

```python
def informa() -> str:
    """Las categorías encendidas, como lista para el prompt."""
    activas = [f"- {nombre}: {texto}" for nombre, (encendida, texto) in CATEGORIAS.items()
               if encendida]
    return "\n".join(activas)


def prompt_criterios(con_ejemplos: bool) -> str:
    """El prompt de sistema del revisor: criterios, severidades, formato y ejemplos."""
    partes = [
        "Revisas los cambios del código de la tienda (carrito y envío) antes de fusionarlos.",
        f"<se_informa>\n{informa()}\n</se_informa>",
        UMBRAL,
        f"<se_omite>\n{SE_OMITE}\n</se_omite>",
        f"<severidades>\n{SEVERIDADES}\n</severidades>",
        f"<formato>\n{FORMATO}\n</formato>",
    ]
    if con_ejemplos:
        partes.append(EJEMPLOS_REVISION)
    return "\n\n".join(partes)
```

### `prompts.py` · los tres ejemplos de revisión

Ninguno está en el cambio revisado: se parecen, no coinciden. El primero y el tercero son la pareja de redondeos.

```text
<examples>
<example>
Código:
  src/puntos.js:12  return Math.floor(total);  // un punto por euro entero, según las bases
Decisión: no se informa. Redondea hacia abajo a propósito y el comentario da la regla.
Salida: nada.
</example>
<example>
Código:
  test/carrito.test.js:52  assert.equal(aplicarIVA(0.004), 0);  // sin redondear, a propósito
Decisión: no se informa. Es un test: rompe la norma de los céntimos para probar el redondeo.
Salida: nada.
</example>
<example>
Código:
  src/regalo.js:9  return unidades * 1.15;  // papel de regalo, 1,15 € por unidad
Decisión: se informa. No pasa por el redondeo: con 3 unidades da 3.4499999999999997.
Salida:
Dónde: src/regalo.js:9
Problema: el papel de regalo no se redondea a céntimos; con 3 unidades da 3.4499999999999997.
Severidad: alta
Arreglo: return Math.round(unidades * 1.15 * 100) / 100;
</example>
</examples>
Estos ejemplos son ilustrativos: aplica el mismo criterio a cualquier caso parecido.
```

### `REVIEW.md` · los mismos criterios para Code Review

Ejemplo nuestro, sin instalar en ningún repositorio. Va en la raíz y se lee de la rama base o de la rama por defecto, nunca de los cambios del pull request.

````markdown
# Instrucciones de revisión

## Qué es Important aquí

Reserva Important para lo que cambie un importe que paga o ve el cliente, o saque un dato personal
de donde debe: un importe sin redondear a céntimos, un umbral de envío o de descuento mal
comparado, un correo o una dirección en un log. Estilo, nombres y propuestas de refactorizar son
Nit como mucho.

## No informar

- Estilo, formato y nombres. Los nombres van en español a propósito.
- La forma de guardar importes: euros redondeados a céntimos con `Math.round(x * 100) / 100`.
- Rendimiento, mientras reescribimos ese criterio.
- Código de test que incumple a propósito una norma de producción.

## Comprobar siempre

- Cada importe nuevo pasa por el redondeo a céntimos.
- Ningún log lleva el correo, el nombre, el teléfono ni la dirección del cliente.
- Las funciones públicas nuevas comprueban sus entradas, como `gastosEnvio`.

## En `scripts/`

Informa solo si es casi seguro y grave.
````

### `revisar.py` · la llamada a la API

Sin ejecutar contra Claude; `MODELO` es un marcador nuestro para el modelo que uses. Si la respuesta no termina con `end_turn` (por ejemplo, se corta por `max_tokens`), no se da por buena.

```python
def revisar(peticion: str, sistema: str | None = None) -> str:
    """Una llamada. Devuelve el texto de la respuesta, sin los bloques de razonamiento."""
    cliente = anthropic.Anthropic()
    extra = {"system": sistema} if sistema else {}
    respuesta = cliente.messages.create(
        model=MODELO,  # el modelo que uses
        max_tokens=16000,
        messages=[{"role": "user", "content": peticion}],
        **extra,
    )
    if respuesta.stop_reason != "end_turn":
        raise RuntimeError(f"Paró por {respuesta.stop_reason}: la respuesta no es de fiar")
    return "".join(b.text for b in respuesta.content if b.type == "text")
```

### `prompts.py` · la ficha de soporte y sus ejemplos

Cuatro líneas, «no consta» si falta un dato, y tres correos de forma distinta con su porqué.

```text
Convierte el correo de un cliente sobre un problema con un envío en una ficha para
la persona de soporte. Responde solo con estas cuatro líneas:
Pedido: el número de pedido
Artículo: el artículo afectado
Cantidad: las unidades afectadas, en cifra
Qué ha pasado: una frase
Si un dato no está en el correo, escribe «no consta». No lo inventes.

<examples>
<example>
<correo>Hola, del pedido 3150 me llegó la media docena de vasos de colores,
pero dos venían rajados.</correo>
<ficha>
Pedido: 3150
Artículo: vasos de colores
Cantidad: 2
Qué ha pasado: llegaron dos vasos rajados.
</ficha>
Por qué: media docena es lo que pidió; la cantidad son las unidades afectadas.
</example>
<example>
<correo>Buenos días:
- Referencia de compra: 3301
- Producto: puzle de mil piezas
- Problema: la caja llegó abierta y faltan piezas</correo>
<ficha>
Pedido: 3301
Artículo: puzle de mil piezas
Cantidad: 1
Qué ha pasado: la caja llegó abierta y faltan piezas.
</ficha>
Por qué: el pedido viene como «referencia de compra»; es un puzle, en singular.
</example>
<example>
<correo>Sí, es ese. El par de peluches llegó empapado. Y la lámpara de noche
del mismo pedido la quiero devolver, no me convence.

> El 12 de noviembre, Atención al cliente escribió:
> ¿Nos confirma que su pedido es el 3412?</correo>
<ficha>
Pedido: 3412
Artículo: peluches
Cantidad: 2
Qué ha pasado: llegaron empapados. Pide además devolver la lámpara: a devoluciones.
</ficha>
Por qué: el número está en el correo citado. La devolución no es un problema de envío:
se anota y se pasa a devoluciones, no se mezcla en la ficha.
</example>
</examples>
Estos ejemplos son ilustrativos: busca el pedido donde esté, también en el texto citado.
```

### `correos.py` · los tres correos de prueba y lo esperado

Ninguno está entre los ejemplos. Lo esperado es lo que buscamos, no una salida del modelo.

```python
EN_UNA_FRASE = "Buenas tardes. En el pedido 4021 faltaba un par de pinceles; lo demás, bien."

EN_LISTA = """\
Pedido nº 4100
Artículo: pinturas de dedos
Incidencia: lleva diez días en reparto y no llega"""

RESPUESTA = """\
Os lo confirmo, es ese. La media docena de globos ha llegado pinchada, todos.

> El 18 de noviembre, Atención al cliente escribió:
> ¿Es el pedido 4188 el que le ha llegado mal?"""

ESPERADO = {
    "en una frase": {"Pedido": "4021", "Cantidad": "2"},
    "en lista": {"Pedido": "4100", "Cantidad": "no consta"},
    "respuesta": {"Pedido": "4188", "Cantidad": "6"},
}
```

## Fuentes

- [Buenas prácticas de prompts](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices): ser claro y directo, explicar el porqué, usar ejemplos, estructurar con etiquetas XML y dejar de usar respuestas rellenadas (*prefill*). En la misma sección de la documentación está la página de los modelos actuales que trata las instrucciones al pie de la letra y los revisores de código.
- [Aumentar la coherencia de la salida](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/increase-consistency): limitar la salida con ejemplos.
- [Reducir las invenciones](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations): permiso para decir que no se sabe, citas literales y comprobación con citas.
- [Negativas](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback): cómo es una negativa y por qué el razonamiento va en los bloques de pensamiento.
- [Code Review](https://code.claude.com/docs/en/code-review), [personalizar Code Review](https://code.claude.com/docs/en/code-review-customize) (`REVIEW.md`), [revisión local](https://code.claude.com/docs/en/code-review-local) (`/code-review`) y [revisiones de pull requests](https://code.claude.com/docs/en/code-review-pull-requests) (niveles de severidad).
- Vídeos relacionados de la serie: 14 (ejemplos en Claude Code), 17 (salida estructurada con tool use) y 20 (separar el paso que encuentra del que filtra).

## Transcripción

<details>
<summary>Ver la transcripción de la locución</summary>

Texto de la locución tal como se dice en el vídeo (los nombres de fichero y de campo se leen en voz alta: «punto md» es <code>.md</code>).

**1 · Un revisor que habla demasiado**

La tienda tiene un revisor automático. Cada cambio del código, antes de fusionarse, pasa por Claude, que lo lee y escribe lo que ve mal. Lo que escribe lo lee una persona, la que hizo el cambio. Y el prompt del revisor cabe en una línea: revisa este cambio del código de la tienda y sé conservador.

El cambio de hoy añade dos cosas. Un envío urgente, que cuesta siete euros con noventa hasta cinco kilos y treinta y cinco céntimos por cada kilo de más, gratis a partir de ochenta euros. Y un descuento del cinco por ciento a partir de diez unidades. Son unas cuarenta líneas nuevas, y tienen cuatro fallos que conocemos bien, porque los hemos puesto nosotros.

Lo que esperamos de ese prompt es algo así: ocho comentarios. Que los nombres están en español. Que el cinco es un número mágico. Que se recorren las líneas dos veces, posible problema de rendimiento. Que los importes deberían guardarse como enteros. Y en medio, uno que sí importa: el envío urgente no se redondea a céntimos. Con cinco kilos y medio devuelve ocho coma cero siete cinco, con una ristra de ceros y un uno al final.

Esa lista la hemos escrito a mano, para enseñar cómo se mide; no es una respuesta del modelo. Y para medir tenemos un programa pequeño, contar, que compara los hallazgos con los cuatro fallos que sabemos que hay. Con esta lista, el resultado es: ocho hallazgos, acierta uno de cuatro y sobran siete.

Piensa en quien lo lee. Siete comentarios que no sirven y uno que sí, todos con el mismo tono. Al tercer cambio, deja de leerlos. Y el día que el revisor acierta, nadie le hace caso. El problema no es que el modelo no vea el fallo: en esa lista, lo ve. Es que no le hemos dicho qué nos importa.

Hoy lo arreglamos en dos partes. Primero, criterios: qué se informa, qué se deja pasar, y con qué severidad, definida para que salga siempre igual. Después, ejemplos: unos pocos casos resueltos dentro del prompt, para los casos dudosos y para fijar la forma de la salida. Y terminamos usando ejemplos para otra cosa: sacar datos de los correos de los clientes.

**2 · Qué se informa y qué se deja pasar**

Empieza por lo que dice la guía de prompts de la documentación de Claude: responde bien a instrucciones claras y explícitas. Y propone una prueba. Enseña tu prompt a un compañero que no conozca la tarea y pídele que lo siga. Si se lía, Claude también. Una instrucción como sé conservador no pasa esa prueba. ¿Conservador con qué?

Un criterio explícito dice exactamente cuándo se informa algo. No una orden como comprueba que está bien, sino una regla: informa si un importe sale mal, o si un dato personal acaba en un log. Para el revisor, es la diferencia entre adivinar qué te importa y saberlo.

Lo escribimos por categorías. Se informa de tres. Importes, que incluye envíos y descuentos que salen mal. Seguridad. Y datos personales, como un correo o una dirección en un log. Cada categoría lleva una frase que dice qué entra en ella. Fíjate en que son las cosas que pueden costarle dinero o un disgusto a un cliente.

Y tan importante como eso: lo que se deja pasar. Estilo, formato y nombres. Y las costumbres del proyecto. En la tienda los nombres van en español, y los importes se guardan en euros y se redondean a céntimos con una función de redondeo. Un revisor que no lo sabe te propondrá en cada cambio pasar a enteros o a nombres en inglés. Si es una norma de la casa, se escribe, y se deja de discutir.

La documentación da un consejo que encaja aquí: explica el porqué de cada norma, porque Claude puede generalizar a partir de la explicación. No es lo mismo pedirle que no comente los nombres que explicarle que van en español porque es norma del proyecto. Con la explicación, el revisor sabe qué hacer también con un caso que no habías previsto.

Ahora, el punto que más se malinterpreta. La guía de la certificación dice que instrucciones generales como sé prudente, o informa solo de lo que tengas muy claro, no dan la precisión que dan unos criterios por categorías. Y pide escribir criterios en vez de filtrar por la confianza del modelo.

Antes, dos palabras. La precisión es qué parte de lo que informa el revisor es un fallo de verdad. La exhaustividad es qué parte de los fallos de verdad llega a informar. Un revisor que no dice nada nunca se equivoca, y no sirve para nada. Hacen falta las dos.

A noviembre de dos mil veintiséis, la documentación de uno de los modelos actuales lo matiza. Dice que frases como sé conservador, informa solo de lo grave o no seas quisquilloso, el modelo puede seguirlas al pie de la letra. Investiga igual, encuentra los fallos, y después no informa de los que quedan por debajo del listón que le has puesto. La precisión suele subir, y la exhaustividad puede caer.

O sea, sé conservador sí cambia algo: puedes quedarte sin ver fallos reales, y sin saber cuáles. Por eso esa página recomienda lo mismo que la guía, dicho de otra forma. Si quieres que filtre, dale un umbral concreto, no una palabra como importante. Su ejemplo: informa de cualquier fallo que pueda causar un comportamiento incorrecto, un test que falla o un resultado engañoso, y omite solo los detalles de estilo o de nombres.

Nuestro prompt hace las dos cosas: categorías, y un umbral concreto dentro de ellas. Fíjate en lo que no hace. No le pide que informe solo de lo que tenga muy seguro. Le dice qué categorías y qué listón. La misma página sugiere algo más, separar el paso que encuentra del paso que filtra, y eso lo vemos en el vídeo veinte.

Con criterios, ¿qué esperamos? Otra lista escrita a mano, medida igual. Seis hallazgos, y los cuatro fallos están: acierta cuatro de cuatro, y sobran dos. Mucho mejor. Pero mira cuáles sobran, porque no son ruido. Son dos casos dudosos, y los resolvemos con ejemplos en el capítulo cinco.

**3 · Severidades que salen siempre igual**

Saber qué se informa no basta. Quien lee quiere saber también qué es urgente. Y si un día el revisor llama grave a un importe mal redondeado y al día siguiente lo llama menor, la severidad no sirve para ordenar nada. Tiene que salir siempre igual.

La forma de conseguirlo es definir cada nivel con un criterio explícito y un fragmento de código concreto. Nosotros usamos tres. Alta: con datos normales, el cliente paga o ve un importe equivocado, o un dato personal acaba donde no debe. El ejemplo es una suma de líneas que se olvida de multiplicar por la cantidad.

Media: solo falla en un caso límite, justo en un umbral, con una lista vacía o con un cero. El ejemplo es una media que divide entre el número de líneas, y con el carrito vacío divide entre cero. Baja: funciona con los datos de hoy, pero falta una comprobación que el resto del código sí hace. El ejemplo es aplicar un cupón sin mirar si hay cupón.

Fíjate en que ninguna definición dice grave o importante, a secas. Cada una dice qué tiene que pasar para estar en ese nivel, y el fragmento le da al modelo algo con qué comparar. En nuestro cambio, los cuatro fallos caen así. El envío sin redondear y el correo en el log son de severidad alta. El envío gratis, que cobra a quien compra ochenta euros justos, es media. Y la función que no comprueba sus datos de entrada es baja: sin el peso, el envío ni siquiera da un número.

Si usas el servicio Code Review de Claude Code, que revisa las pull requests de GitHub y es de los planes Team y Enterprise, sus niveles son tres. Important, un fallo que hay que arreglar antes de fusionar. Nit, algo menor que no bloquea. Y pre existing, un fallo que ya estaba antes de ese cambio. A noviembre de dos mil veintiséis, el servicio lee un fichero en la raíz del repositorio, review punto eme de, donde dices qué cuenta como important en tu proyecto.

Hay una diferencia con la idea de la guía. El ejemplo de review punto eme de que trae la documentación define important con clases de fallo: lógica incorrecta, consultas sin acotar, datos personales en los logs. Los fragmentos de código por nivel no aparecen. Eso lo añade la guía, y en tu propio prompt puedes ponerlos. Un detalle práctico, a diciembre de dos mil veintiséis: el comando code review, el que lanzas en tu sesión, también sigue ese fichero. Pero lee el de la rama principal del repositorio remoto, no el que estés cambiando en la tuya.

**4 · La categoría que hace ruido**

Volvamos a la lista del prompt vago. Entre los comentarios que sobraban, hay uno que se repite en cada cambio: posible problema de rendimiento. Un bucle, una función llamada dos veces, una lista que se recorre otra vez. En una tienda con carritos de diez líneas, casi nunca es verdad.

Y aquí está la idea de la guía que más se olvida. Una categoría con muchos falsos positivos no molesta solo en su categoría. Hace que el equipo deje de fiarse del revisor entero. Quien ha descartado veinte avisos de rendimiento seguidos lee el de datos personales con la misma desgana, y lo descarta también. La categoría mala arrastra a las buenas.

La salida que propone la guía es apagar esa categoría por un tiempo. No para siempre: mientras reescribes su criterio. Así el revisor recupera la confianza del equipo con las categorías que aciertan, y tú mejoras la que falla sin prisa.

En nuestra demo, cada categoría es un interruptor. Rendimiento está escrita, con su frase, pero apagada, y el prompt solo incluye las encendidas. Cuando tengas un criterio mejor, por ejemplo informar solo de lo que se repite por cada pedido de la tienda y no por cada línea del carrito, la vuelves a encender y mides otra vez.

En lo que hemos leído de Code Review, a noviembre de dos mil veintiséis, no hay un interruptor por categoría. Hay lo mismo dicho con palabras. En review punto eme de, una lista de lo que no se informa, que admite rutas, ficheros y clases de fallo. O subir el listón en una zona: en la carpeta scripts, informa solo si es casi seguro y grave.

Esa misma página da otra receta contra los hallazgos equivocados: exigir evidencia. Por ejemplo, que cada afirmación sobre lo que hace el código lleve la cita del fichero y la línea, y no se deduzca del nombre de una función. Nuestro formato lo pide: cada problema, con la evidencia del código. Y la página da la razón de fondo: cada hallazgo equivocado le cuesta al autor una vuelta.

**5 · Ejemplos para los casos dudosos**

Quedaban dos hallazgos de más, y no eran ruido. Uno: el descuento por volumen redondea hacia abajo, y el resto del proyecto redondea al más cercano. Parece un fallo. Pero el comentario lo dice: es a propósito, para que el descuento nunca pase del cinco por ciento anunciado.

El otro: un test usa setenta y nueve coma novecientos noventa y nueve, un importe que la tienda nunca tendría. Rompe la norma de los céntimos, pero a propósito, para probar justo por debajo del límite del envío gratis. Los criterios no están mal escritos. Es que una regla de una línea no distingue bien lo que se hace a propósito de lo que no.

Para eso están los ejemplos, lo que se llama few shot: unos pocos casos resueltos dentro del prompt. La guía de la certificación los presenta como la técnica más eficaz cuando las instrucciones detalladas no consiguen una salida coherente. La documentación es más prudente: los llama una de las formas más fiables de dirigir el formato, el tono y la estructura. Y otra página dice que dar ejemplos de la salida funciona mejor que las instrucciones abstractas.

Escribimos tres ejemplos, uno por cada tipo de duda. Un redondeo que parece un fallo y es intencionado: unos puntos de fidelidad que se redondean hacia abajo, con un comentario que da la regla. Un test que rompe una norma del proyecto a propósito. Y un importe sin redondear que sí es un fallo: el papel de regalo, a uno con quince la unidad, que con tres unidades da tres coma cuarenta y cuatro y una ristra de nueves.

Mira la anatomía de cada ejemplo. El caso: una línea de código con su fichero. La decisión: se informa o no se informa. Y el porqué, en una frase. Si se informa, además, el hallazgo completo. Van todos dentro de una etiqueta examples, y cada uno en su etiqueta example, para que el modelo no los confunda con las instrucciones. Así lo recomienda la documentación.

El primero y el tercero forman una pareja. Los dos tocan el redondeo, y uno es aceptable y el otro es un fallo. Esa pareja es la que quita los falsos positivos sin que el revisor deje de informar de los redondeos que sí están mal. Con un solo ejemplo, el modelo podría aprender que los redondeos no se comentan nunca.

Lo importante es el porqué. Un ejemplo sin él solo enseña ese caso. Con él, enseña el criterio, y el modelo puede aplicarlo a otro caso parecido. Por eso ninguno de nuestros ejemplos está en el cambio que se revisa. Los puntos de fidelidad no son el descuento por volumen, pero se resuelven igual: un redondeo hacia abajo con su regla escrita al lado.

Eso es lo que la guía llama generalizar: aplicar el criterio a casos nuevos, en vez de casar solo los que ha visto. Y la documentación pide una cosa más. A noviembre de dos mil veintiséis, la página de uno de los modelos actuales dice que interpreta las instrucciones al pie de la letra, y que no extiende por su cuenta una instrucción de un caso a otro. Si quieres que la aplique en general, di el alcance. Nuestro prompt acaba así: estos ejemplos son ilustrativos; aplica el mismo criterio a cualquier caso parecido.

Cuidado con cómo escribes el porqué. Es una explicación breve, no el razonamiento del modelo. A noviembre de dos mil veintiséis, la documentación avisa de que en los modelos actuales pedir el razonamiento en la salida, con una sección de pensamiento o con un campo razonamiento, puede provocar una negativa. Y unos ejemplos que enseñan razonamiento entre etiquetas de pensamiento, también. Lo que sí puedes pedir es una explicación breve, o la evidencia de un resultado.

¿Cuántos ejemplos? La guía de la certificación dice de dos a cuatro, centrados en los casos ambiguos. La guía de prompts de la documentación dice de tres a cinco para los mejores resultados. Nosotros hemos puesto tres, que cabe en las dos. Y más importante que el número es que sean variados: la documentación pide que cubran casos límite y que varíen lo bastante para que el modelo no copie un patrón sin querer.

Y sugiere algo útil: pídele a Claude que evalúe tus ejemplos, si son relevantes y si son variados, o que escriba más a partir de los tuyos.

Los ejemplos hacen una segunda cosa a la vez: fijan la forma de la salida. El tercero trae el hallazgo entero, en cuatro líneas. Dónde, con el fichero y la línea. El problema, en una frase y con su evidencia. La severidad. Y el arreglo que se propone. La referencia de la API lo dice así: el modelo imita la longitud, el tono y la estructura de los ejemplos. Así que un ejemplo descuidado se copia igual de bien.

Para quien lee, la ventaja es que todos los hallazgos tienen la misma forma, cambio tras cambio. Y un truco antiguo que ya no sirve: escribir tú el principio de la respuesta del modelo para fijar el formato. En los modelos actuales esa petición da error. Si lo que necesitas es que un programa reciba los datos con una forma garantizada, eso no lo da un ejemplo, y es justo el vídeo siguiente.

Con criterios y ejemplos, ¿qué esperamos? Que esos dos hallazgos dudosos desaparezcan y que los cuatro fallos sigan. Aquí no te damos cifra, porque no la hemos medido. La demo, revisar, manda el mismo cambio con los tres prompts, el vago, el de criterios y el de criterios con ejemplos, y pasa cada respuesta por contar. La cifra de verdad sale cuando lo ejecutes.

**6 · Ejemplos para sacar datos de un correo**

Los ejemplos no son solo para revisar código. Cambiamos de tarea. A soporte de la tienda llegan correos de clientes con problemas en un envío, y queremos convertir cada uno en una ficha de cuatro líneas para la persona que lo atiende: el pedido, el artículo, la cantidad afectada y qué ha pasado.

Los correos son de todo menos uniformes. Uno lo cuenta todo en una frase. Otro va en una lista, con sus propios rótulos. Otro es una respuesta, y el número de pedido no está en lo que escribe el cliente, sino abajo, en nuestro correo anterior, que va citado. Y las cantidades vienen como las dice la gente: un par, media docena.

El fallo típico aquí no es inventar. Es dejar vacío un dato que sí estaba. El modelo lee la respuesta del cliente, no ve ningún número de pedido y escribe que no consta, cuando el número está tres líneas más abajo. O copia media docena tal cual, cuando la ficha pide una cifra. La guía de la certificación pide justo esto: ejemplos con documentos de estructura distinta, para que no salgan vacíos los campos que sí estaban.

Nuestros tres ejemplos cubren esas formas. Uno en una frase, con media docena de vasos de los que llegan rajados dos: la cantidad son las unidades afectadas, dos, no seis. Otro en lista, con el pedido rotulado como referencia de compra. Y otro que es una respuesta, con el número en el correo citado. Cada uno, con su porqué en una línea.

El tercero resuelve además una elección dudosa. El cliente cuenta que los peluches llegaron empapados y, de paso, que quiere devolver una lámpara del mismo pedido. ¿Es una incidencia de envío o una devolución? El ejemplo decide y dice por qué: la ficha es para la incidencia; la devolución tiene su propio trámite, así que se anota y se pasa a devoluciones, sin mezclarla.

Esto es lo que la guía llama resolver con ejemplos una petición ambigua: qué camino tomar cuando dos parecen válidos. Con un ejemplo así, el siguiente correo que mezcle dos cosas no obliga al modelo a adivinar. Ve un caso parecido ya resuelto, con su razón, y la aplica.

Ojo con la otra cara. Que un dato pueda estar escondido no significa que haya que sacarlo de donde sea. En el segundo correo de prueba, el cliente habla de unas pinturas de dedos y no dice cuántas. Ahí la ficha tiene que decir que no consta. El prompt lo pide con todas las letras: si un dato no está en el correo, escribe no consta, y no lo inventes. Encontrar un dato escondido y no inventar uno que falta son dos problemas distintos.

La guía de la certificación añade que los ejemplos reducen las invenciones al extraer datos. Eso es de la guía. A noviembre de dos mil veintiséis, la página de la documentación sobre cómo reducir las invenciones no nombra los ejemplos. Propone otras técnicas: dar permiso para decir que no se sabe, pedir citas literales antes de trabajar con documentos largos, y comprobar cada afirmación con una cita. Nuestro no consta es la primera de esas técnicas.

La demo, fichas, manda los tres correos de prueba, primero sin ejemplos y después con ellos, y compara el pedido y la cantidad con lo que esperamos. Sin ejemplos puede pasar lo que hemos contado: un pedido que no consta en la respuesta, una cantidad escrita en palabras. Es lo que se espera, no lo observado: la demo no se ha ejecutado contra Claude.

**7 · Repaso y práctica**

Cuatro ideas para llevarte. Un criterio explícito dice cuándo se informa algo, y sé conservador no lo dice: además, hoy puede esconderte fallos. Lo que se deja pasar se escribe igual que lo que se informa, con su porqué. Cada severidad lleva un criterio y un fragmento de código. Y los ejemplos, pocos, variados y con su porqué en una frase, resuelven los casos dudosos y fijan la forma de la salida.

Tres preguntas para comprobar que lo tienes. Una: tu revisor acierta en seguridad, pero el equipo ha dejado de leerlo; ¿qué miras primero, y qué haces mientras lo arreglas? Dos: en tus ejemplos escribes el razonamiento completo entre etiquetas de pensamiento; ¿qué puede pasar, y qué pondrías en su lugar? Tres: una ficha sale con el pedido sin rellenar y el número estaba en el correo citado; ¿lo arreglas con una instrucción o con un ejemplo, y por qué?

La práctica. Coge un cambio real de tu código y escribe un revisor con tres categorías que se informan, una lista de lo que se omite y tres severidades, cada una con su fragmento. Apunta a mano los fallos que sabes que tiene ese cambio. Mide el prompt vago y el tuyo con un recuento como el de contar. Después añade tres ejemplos de casos dudosos, y vuelve a medir.

En el siguiente vídeo, salida estructurada con tool use: pasar de un formato que pide el prompt a un JSON que cumple un esquema.

</details>

