<!--
  Una actividad de parada (decide, traza, clasifica, explica, predice o arregla), tal como la exporta
  `actividades/exportar_web.py` del repo del curso. Corrige en el navegador y avisa con `onfin(resumen)`.
-->
<script lang="ts">
  import { untrack } from 'svelte';

  let { a, onfin } = $props();

  // decide y predice: opción elegida por pregunta; traza y arregla: línea y opción; clasifica: tarjeta → caja.
  let r = $state<Record<number, number>>({});
  let ejecutado = $state(false);
  let linea = $state<number | null>(null);
  let opcion = $state<number | null>(null);
  let sel = $state<number | null>(null);
  let puestas = $state<Record<number, string>>({});
  let comprobado = $state(false);
  let texto = $state('');
  let comparado = $state(false);
  let marcadas = $state<Record<number, boolean>>({});

  const MARCAS: Record<string, [string, string]> = {
    causa: ['Aquí empieza.', 'ok'],
    sintoma: ['Aquí se nota.', 'aviso'],
    sigue: ['Consecuencia.', 'aviso'],
    bien: ['Bien.', 'neutra'],
  };

  const preguntas = $derived(a.tipologia === 'decide' ? a.decisiones : (a.preguntas ?? []));
  const respondidas = $derived(Object.keys(r).length);
  const aciertosR = $derived(Object.keys(r).filter((i) => preguntas[+i].opciones[r[+i]].ok).length);
  const lista = $derived(a.tipologia === 'traza' ? a.causas : (a.arreglos ?? []));
  const lineaBuena = (i: number) =>
    a.tipologia === 'traza' ? a.lineas[i].tipo === 'causa' : a.fragmento.fallos.includes(i);
  const nombreCaja = (id: string) => a.cajas.find((c: { id: string }) => c.id === id)?.nombre;
  const frases = (t: string) => t.split(/[.!?]+/).filter((s) => s.trim().length > 3).length;

  // Estado de una opción para pintarla: elegida antes de corregir, buena, la mala elegida o ninguna.
  const estado = (corregido: boolean, ok: boolean, elegida: boolean) =>
    corregido ? (ok ? 'ok' : elegida ? 'no' : '') : elegida ? 'sel' : '';

  const fin = $derived.by(() => {
    switch (a.tipologia) {
      case 'decide':
        return respondidas === preguntas.length;
      case 'predice':
        return ejecutado;
      case 'traza':
      case 'arregla':
        return opcion !== null;
      case 'clasifica':
        return comprobado;
      default:
        return comparado;
    }
  });

  const resumen = $derived.by(() => {
    switch (a.tipologia) {
      case 'decide':
      case 'predice':
        return `Has acertado ${aciertosR} de ${preguntas.length}.`;
      case 'traza':
      case 'arregla': {
        const n = (linea !== null && lineaBuena(linea) ? 1 : 0) + (opcion !== null && lista[opcion].ok ? 1 : 0);
        return `Has acertado ${n} de 2.`;
      }
      case 'clasifica': {
        const n = a.tarjetas.filter((t: { caja: string }, i: number) => puestas[i] === t.caja).length;
        return `Has acertado ${n} de ${a.tarjetas.length}.`;
      }
      default:
        return `Has cubierto ${Object.values(marcadas).filter(Boolean).length} de ${a.ideas.length} ideas clave.`;
    }
  });

  // Al terminar, y cada vez que cambia el resumen después (en «explica», al marcar ideas).
  $effect(() => {
    if (!fin) return;
    const r = resumen;
    // Lo que haga quien escucha (guardar lo hecho) no es dependencia de este efecto: si lo fuera, se repetiría sin fin.
    untrack(() => onfin?.(r));
  });

  function reiniciar() {
    r = {};
    ejecutado = false;
    linea = null;
    opcion = null;
    sel = null;
    puestas = {};
    comprobado = false;
    texto = '';
    comparado = false;
    marcadas = {};
  }
</script>

{#snippet marca(ok: boolean, elegida: boolean, textos: [string, string, string], porQue: string)}
  <span class="nota"><strong class={ok ? 'm-ok' : 'm-no'}>{ok ? textos[0] : elegida ? textos[1] : textos[2]}</strong> {porQue}</span>
{/snippet}

{#snippet opciones(ops: any[], elegida: number | undefined | null, corregido: boolean, bloqueada: boolean, elegir: (j: number) => void, textos: [string, string, string])}
  <div class="opciones">
    {#each ops as o, j}
      <button
        type="button"
        class="op {estado(corregido, o.ok, elegida === j)}"
        disabled={bloqueada}
        onclick={() => elegir(j)}
      >
        <span>{o.texto}</span>
        {#if corregido}{@render marca(o.ok, elegida === j, textos, o.por_que)}{/if}
      </button>
    {/each}
  </div>
{/snippet}

{#snippet codigo(clicable: boolean)}
  <div class="codigo">
    <div class="codigo__fichero">{a.fragmento.fichero}</div>
    {#each a.fragmento.lineas as l, i}
      {@const n = a.fragmento.numeros ? a.fragmento.numeros[i] : a.fragmento.desde + i}
      {#if clicable}
        <button
          type="button"
          class="codigo__linea {linea === null ? '' : lineaBuena(i) ? 'ok' : linea === i ? 'no' : ''}"
          disabled={linea !== null}
          onclick={() => (linea = i)}><span class="codigo__n">{n}</span><span>{l}</span></button
        >
      {:else}
        <div class="codigo__linea"><span class="codigo__n">{n}</span><span>{l}</span></div>
      {/if}
    {/each}
  </div>
{/snippet}

{#snippet terminal(comando: string, salida: string)}
  <pre class="terminal"><span class="terminal__cmd">$ {comando}</span>
{salida}</pre>
{/snippet}

<div class="actividad">
  <p class="enunciado">{a.enunciado}</p>

  {#if a.tipologia === 'decide' || a.tipologia === 'predice'}
    {#if a.tipologia === 'predice' && a.fragmento}{@render codigo(false)}{/if}
    {#each preguntas as q, i}
      <div class="bloque">
        <p class="pregunta"><strong>{i + 1}.</strong> {q.pregunta}</p>
        {@render opciones(
          q.opciones,
          r[i],
          a.tipologia === 'decide' ? r[i] !== undefined : ejecutado,
          a.tipologia === 'decide' ? r[i] !== undefined : ejecutado,
          (j) => (r = { ...r, [i]: j }),
          a.tipologia === 'decide' ? ['Buena.', 'No.', 'Tampoco.'] : ['Sale esto.', 'Tu apuesta: no.', 'No.']
        )}
      </div>
    {/each}
    {#if a.tipologia === 'predice'}
      {#if !ejecutado}
        <button type="button" class="btn-lleno" disabled={respondidas < preguntas.length} onclick={() => (ejecutado = true)}
          >Ejecutar</button
        >
      {:else}
        {@render terminal(a.comando_visible, a.salida)}
      {/if}
    {/if}
  {:else if a.tipologia === 'traza'}
    <p class="rotulo">{a.rotulo}</p>
    <p class="actividad__paso"><strong>Paso 1:</strong> toca la línea donde empieza el fallo, no donde se nota.</p>
    <div class="opciones">
      {#each a.lineas as l, i}
        <button
          type="button"
          class="op traza {linea === null ? '' : l.tipo === 'causa' ? 'ok' : linea === i ? 'no' : ''}"
          disabled={linea !== null}
          onclick={() => (linea = i)}
        >
          <span class="traza__quien">{l.quien}</span>
          <span class="traza__cuerpo">
            <span class:mono={l.mono}>{l.texto}</span>
            {#if fin}
              <span class="nota"><strong class="m-{MARCAS[l.tipo][1]}">{MARCAS[l.tipo][0]}</strong> {l.nota}</span>
            {/if}
          </span>
        </button>
      {/each}
    </div>
    {#if linea !== null}
      <p class="actividad__paso"><strong>Paso 2:</strong> ¿cuál es la causa?</p>
      {@render opciones(a.causas, opcion, fin, fin, (j) => (opcion = j), ['La causa.', 'No.', 'Tampoco.'])}
    {/if}
  {:else if a.tipologia === 'arregla'}
    {#if !a.ocultar_salida_roto}{@render terminal('python3 comprobar.py   # antes de tu arreglo', a.salida_roto)}{/if}
    <p class="actividad__paso"><strong>Paso 1:</strong> toca la línea del fallo.</p>
    {@render codigo(true)}
    {#if linea !== null}
      <p class="nota">
        {lineaBuena(linea) ? 'Esa es: el fallo está en lo marcado en azul.' : 'No es esa. El fallo está en lo marcado en azul.'}
      </p>
      <p class="actividad__paso"><strong>Paso 2:</strong> ¿qué cambias?</p>
      {@render opciones(a.arreglos, opcion, fin, fin, (j) => (opcion = j), ['Este.', 'No.', 'Tampoco.'])}
    {/if}
    {#if opcion !== null}
      {@render terminal('python3 comprobar.py   # con tu arreglo', a.arreglos[opcion].salida)}
      {#if a.ocultar_salida_roto}{@render terminal('python3 comprobar.py   # antes de tu arreglo', a.salida_roto)}{/if}
    {/if}
  {:else if a.tipologia === 'clasifica'}
    <p class="nota">
      {sel !== null
        ? 'Ahora toca la caja donde va.'
        : Object.keys(puestas).length === a.tarjetas.length
          ? 'Todas colocadas. Pulsa Comprobar.'
          : 'Toca una tarjeta. Para sacar una de su caja, tócala otra vez.'}
    </p>
    <div class="chips">
      {#each a.tarjetas as t, i}
        {#if puestas[i] === undefined}
          <button type="button" class="chip" class:sel={sel === i} onclick={() => (sel = sel === i ? null : i)}>{t.texto}</button>
        {/if}
      {/each}
    </div>
    <div class="cajas">
      {#each a.cajas as c}
        <div class="caja" class:destino={sel !== null}>
          <button
            type="button"
            class="caja__nombre"
            disabled={sel === null || comprobado}
            onclick={() => {
              puestas = { ...puestas, [sel as number]: c.id };
              sel = null;
            }}>{c.nombre}</button
          >
          <div class="chips">
            {#each a.tarjetas as t, i}
              {#if puestas[i] === c.id}
                <button
                  type="button"
                  class="chip {comprobado ? (t.caja === c.id ? 'ok' : 'no') : ''}"
                  disabled={comprobado}
                  onclick={() => {
                    const p = { ...puestas };
                    delete p[i];
                    puestas = p;
                    sel = null;
                  }}>{t.texto}</button
                >
              {/if}
            {/each}
          </div>
        </div>
      {/each}
    </div>
    {#if !comprobado && Object.keys(puestas).length === a.tarjetas.length}
      <button type="button" class="btn-lleno" onclick={() => (comprobado = true)}>Comprobar</button>
    {/if}
    {#if comprobado}
      <div class="bloque">
        {#each a.tarjetas
          .map((t: any, i: number) => ({ ...t, bien: puestas[i] === t.caja }))
          .sort((x: any, y: any) => Number(x.bien) - Number(y.bien)) as t}
          <span class="nota"><strong class={t.bien ? 'm-ok' : 'm-no'}>{t.texto}</strong> → {nombreCaja(t.caja)}. {t.por_que}</span>
        {/each}
      </div>
    {/if}
  {:else if a.tipologia === 'explica'}
    <blockquote class="pregunta-explica">{a.pregunta}</blockquote>
    <textarea bind:value={texto} disabled={comparado} placeholder="Tu respuesta, en cuatro frases como mucho" rows="5"></textarea>
    <p class="nota">
      {#if texto.trim()}
        {frases(texto)} {frases(texto) === 1 ? 'frase' : 'frases'}{frases(texto) > 4 ? ': intenta quedarte en cuatro.' : '.'}
      {:else}
        Escribe antes de mirar las ideas clave.
      {/if}
    </p>
    {#if !comparado}
      <button type="button" class="btn-lleno" disabled={texto.trim().length < 40} onclick={() => (comparado = true)}
        >Comparar con las ideas clave</button
      >
    {:else}
      <div class="bloque">
        <p class="actividad__paso"><strong>Ideas clave.</strong> Marca las que has dicho con tus palabras.</p>
        {#each a.ideas as idea, i}
          <button type="button" class="op {marcadas[i] ? 'ok' : ''}" onclick={() => (marcadas = { ...marcadas, [i]: !marcadas[i] })}>
            <span><span class="casilla">{marcadas[i] ? '[x]' : '[ ]'}</span> {idea}</span>
          </button>
        {/each}
        <p class="actividad__paso"><strong>Malentendidos frecuentes.</strong> Si has dicho algo así, revísalo.</p>
        {#each a.malentendidos as m}
          <span class="nota"><strong class="m-aviso">{m.texto}</strong> {m.por_que}</span>
        {/each}
        <div class="modelo">
          <span class="eyebrow-p">Una respuesta posible</span>
          <span>{a.respuesta_modelo}</span>
        </div>
      </div>
    {/if}
  {/if}

  {#if fin}
    <div class="resumen">
      <strong>{resumen}</strong>
      {#if a.cierre}<span class="nota">{a.cierre}</span>{/if}
      <button type="button" class="btn-vacio" onclick={reiniciar}>Volver a empezar</button>
    </div>
  {/if}
</div>

<style>
  .actividad { display: flex; flex-direction: column; gap: 0.9rem; overflow-wrap: anywhere; }
  .enunciado { margin: 0; font-size: 1.05rem; line-height: 1.5; color: var(--color-tinta); }
  .bloque, .opciones { display: flex; flex-direction: column; gap: 0.5rem; }
  .pregunta, .actividad__paso { margin: 0; line-height: 1.45; }
  .pregunta strong { color: var(--color-cielo); }
  .rotulo, .eyebrow-p {
    margin: 0;
    font-family: var(--font-mono);
    font-size: 0.72rem;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: var(--color-warn);
  }
  .eyebrow-p { color: var(--color-cielo); }
  .nota { display: block; font-size: 0.9rem; line-height: 1.5; color: var(--color-tinta2); margin: 0; }
  .m-ok { color: var(--color-cielo); }
  .m-no, .m-aviso { color: var(--color-warn); }
  .m-neutra { color: var(--color-tinta3); }

  .op {
    display: flex;
    flex-direction: column;
    gap: 0.35rem;
    width: 100%;
    min-height: 44px;
    padding: 0.65rem 0.9rem;
    border: 1px solid var(--color-borde);
    border-radius: var(--radius-sm);
    background: transparent;
    color: var(--color-tinta);
    font: inherit;
    font-size: 0.95rem;
    line-height: 1.45;
    text-align: left;
    cursor: pointer;
    transition: border-color var(--transition-fast), background-color var(--transition-fast);
  }
  .op:hover:not(:disabled) { border-color: var(--color-cielo); }
  .op:disabled { cursor: default; }
  .op.sel { border-color: var(--color-electrico); background: var(--color-accent-soft); }
  /* la buena, en azul (como dicen las notas: «lo marcado en azul»); la mala elegida, en naranja */
  .op.ok, .chip.ok, .codigo__linea.ok {
    border-color: var(--color-cielo);
    background: color-mix(in srgb, var(--color-cielo) 14%, transparent);
  }
  .op.no, .chip.no, .codigo__linea.no { border-color: var(--color-warn-bd); background: var(--color-warn-bg); }
  .op:focus-visible, .chip:focus-visible, .codigo__linea:focus-visible, .caja__nombre:focus-visible {
    outline: 2px solid var(--color-cielo);
    outline-offset: 2px;
  }

  .traza { flex-direction: row; gap: 0.9rem; align-items: flex-start; }
  .traza__quien { font-family: var(--font-mono); font-size: 0.8rem; color: var(--color-cielo); min-width: 7.5rem; padding-top: 0.15rem; }
  .traza__cuerpo { display: flex; flex-direction: column; gap: 0.35rem; min-width: 0; }
  .mono { font-family: var(--font-mono); font-size: 0.85rem; overflow-wrap: anywhere; }
  @media (max-width: 36rem) {
    .traza { flex-direction: column; gap: 0.3rem; }
    .traza__quien { min-width: 0; padding-top: 0; }
  }

  .codigo {
    border: 1px solid var(--color-borde);
    border-radius: var(--radius-sm);
    background: var(--color-fondo-alt);
    padding: 0.4rem 0;
    overflow-x: auto;
  }
  .codigo__fichero { font-family: var(--font-mono); font-size: 0.75rem; color: var(--color-tinta3); padding: 0 0.9rem 0.3rem; }
  .codigo__linea {
    display: flex;
    width: 100%;
    min-height: 1.5em;
    padding: 1px 0.9rem;
    border: none;
    border-left: 3px solid transparent;
    background: transparent;
    color: var(--color-tinta);
    font-family: var(--font-mono);
    font-size: 0.8rem;
    line-height: 1.5;
    text-align: left;
    white-space: pre-wrap;
    overflow-wrap: anywhere;
  }
  button.codigo__linea { cursor: pointer; }
  button.codigo__linea:hover:not(:disabled) { background: var(--color-accent-soft); }
  button.codigo__linea:disabled { cursor: default; }
  .codigo__n { flex: 0 0 2.4rem; color: var(--color-tinta3); user-select: none; }

  .terminal {
    margin: 0;
    padding: 0.8rem 1rem;
    border-radius: var(--radius-sm);
    background: #050b16;
    border: 1px solid var(--color-borde);
    color: var(--color-tinta2);
    font-family: var(--font-mono);
    font-size: 0.78rem;
    line-height: 1.5;
    white-space: pre-wrap;
    overflow-wrap: anywhere;
  }
  .terminal__cmd { color: var(--color-cielo); }

  .chips { display: flex; flex-wrap: wrap; gap: 0.45rem; }
  .chip {
    min-height: 36px;
    padding: 0.5rem 0.8rem;
    border-radius: var(--radius-sm);
    text-align: left;
    border: 1px solid var(--color-borde2);
    background: transparent;
    color: var(--color-tinta);
    font: inherit;
    font-size: 0.88rem;
    cursor: pointer;
  }
  .chip.sel { border-color: var(--color-electrico); background: var(--color-accent-soft); }
  .chip:disabled { cursor: default; }
  .cajas { display: grid; grid-template-columns: repeat(auto-fit, minmax(14rem, 1fr)); gap: 0.6rem; }
  .caja {
    display: flex;
    flex-direction: column;
    gap: 0.5rem;
    min-height: 4rem;
    padding: 0.5rem 0.6rem;
    border: 1px solid var(--color-borde);
    border-radius: var(--radius-sm);
  }
  .caja.destino { border-style: dashed; border-color: var(--color-cielo); }
  .caja__nombre {
    min-height: 40px;
    padding: 0 0.4rem;
    border: none;
    border-radius: var(--radius-sm);
    background: transparent;
    color: var(--color-cielo);
    font-family: var(--font-mono);
    font-size: 0.75rem;
    letter-spacing: 0.08em;
    text-align: left;
  }
  .caja.destino .caja__nombre { background: var(--color-accent-soft); cursor: pointer; }

  .pregunta-explica {
    margin: 0;
    padding: 0.8rem 1rem;
    border-left: 3px solid var(--color-electrico);
    background: var(--color-fondo-alt);
    font-size: 1rem;
    line-height: 1.5;
  }
  textarea {
    width: 100%;
    padding: 0.7rem 0.9rem;
    border-radius: var(--radius-sm);
    border: 1px solid var(--color-borde2);
    background: var(--color-fondo-alt);
    color: var(--color-tinta);
    font: inherit;
    line-height: 1.5;
    resize: vertical;
  }
  .casilla { font-family: var(--font-mono); color: var(--color-cielo); margin-right: 0.4rem; }
  .modelo, .resumen {
    display: flex;
    flex-direction: column;
    gap: 0.4rem;
    padding: 0.8rem 1rem;
    border-radius: var(--radius-sm);
    border: 1px solid var(--color-cielo);
    background: var(--color-fondo-alt);
    line-height: 1.5;
  }
  .resumen strong { font-family: var(--font-display); font-size: 1.15rem; }

  .btn-lleno, .btn-vacio {
    align-self: flex-start;
    min-height: 44px;
    padding: 0 1.2rem;
    border-radius: var(--radius-sm);
    font: inherit;
    font-weight: 600;
    cursor: pointer;
  }
  .btn-lleno { border: none; background: var(--color-electrico); color: #fff; }
  .btn-lleno:disabled { opacity: 0.45; cursor: default; }
  .btn-vacio { border: 1px solid var(--color-borde2); background: transparent; color: var(--color-tinta); }
</style>
