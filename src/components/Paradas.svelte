<!--
  Paradas del vídeo: al llegar a una mientras suena, el vídeo se para y abre la actividad.
  Un salto (capítulo, barra) no la dispara. Lo hecho se guarda en localStorage bajo `csi-paradas:<ruta>`
  (id de actividad → resumen) y esa parada ya no vuelve a parar el vídeo.
-->
<script lang="ts">
  import { onMount, tick } from 'svelte';
  import Parada from './Parada.svelte';

  let { ruta, paradas } = $props();

  // Rótulo corto de cada tipo para la fila de paradas; el nombre largo va en el diálogo.
  const VERBO: Record<string, string> = {
    decide: 'Decide',
    traza: 'Traza',
    clasifica: 'Clasifica',
    explica: 'Explica',
    predice: 'Predice',
    arregla: 'Arregla',
  };

  const CLAVE = `csi-paradas:${ruta}`;
  const CLAVE_PARAR = 'csi-paradas:parar';
  let hechas = $state<Record<string, string>>({});
  let parar = $state(true);
  let abierta = $state<any>(null);
  let dialogo: HTMLDialogElement;
  let video: HTMLVideoElement | null = null;
  // Las que el alumno ya ha visto en esta visita, aunque no las terminara: no vuelven a parar el vídeo.
  const vistas = new Set<string>();

  onMount(() => {
    try {
      hechas = JSON.parse(localStorage.getItem(CLAVE) ?? '{}');
      parar = localStorage.getItem(CLAVE_PARAR) !== 'no';
    } catch {}

    video = document.querySelector<HTMLVideoElement>('.guia__video video');
    if (!video) return;
    const v = video;
    let anterior = v.currentTime;
    const alAvanzar = () => {
      const t = v.currentTime;
      // Solo la reproducción normal cruza una parada; un salto mueve más de un par de segundos de golpe.
      if (!v.seeking && parar && t > anterior && t - anterior < 2) {
        const p = paradas.find((p: any) => anterior < p.t && t >= p.t && !hechas[p.id] && !vistas.has(p.id));
        if (p) {
          v.pause();
          void abrir(p);
        }
      }
      anterior = t;
    };
    const alSaltar = () => (anterior = v.currentTime);
    v.addEventListener('timeupdate', alAvanzar);
    v.addEventListener('seeked', alSaltar);
    return () => {
      v.removeEventListener('timeupdate', alAvanzar);
      v.removeEventListener('seeked', alSaltar);
    };
  });

  async function abrir(p: any) {
    abierta = p;
    vistas.add(p.id);
    await tick();
    if (!dialogo.open) dialogo.showModal();
    // El diálogo se reutiliza y recordaba el desplazamiento de la parada anterior.
    dialogo.scrollTop = 0;
  }

  function desdeLista(p: any) {
    video?.pause();
    void abrir(p);
  }

  function seguir() {
    dialogo.close();
    void video?.play().catch(() => {});
  }

  function terminada(resumen: string) {
    hechas = { ...hechas, [abierta.id]: resumen };
    localStorage.setItem(CLAVE, JSON.stringify(hechas));
  }

  function cambiarParar() {
    parar = !parar;
    localStorage.setItem(CLAVE_PARAR, parar ? 'si' : 'no');
  }
</script>

<section class="paradas-video" aria-label="Paradas para practicar">
  <span class="paradas__titulo">Paradas</span>
  <ol class="paradas__lista">
    {#each paradas as p}
      <li>
        <button
          type="button"
          class="paradas__item"
          class:hecha={hechas[p.id]}
          title={`${p.titulo} · ${p.nombre_tipo} · ${p.minutos} min${hechas[p.id] ? ` · ${hechas[p.id]}` : ''}`}
          onclick={() => desdeLista(p)}
        >
          <span class="paradas__t">{p.etiqueta}</span>
          {VERBO[p.tipologia]}{hechas[p.id] ? ' ✓' : ''}
        </button>
      </li>
    {/each}
  </ol>
</section>

<dialog bind:this={dialogo} class="parada-dialogo" onclose={() => (abierta = null)} aria-labelledby="parada-titulo">
  {#if abierta}
    <header class="parada-dialogo__cabecera">
      <span class="parada-dialogo__eyebrow">Parada · {abierta.nombre_tipo} · {abierta.minutos} min</span>
      <h2 id="parada-titulo">{abierta.titulo}</h2>
    </header>
    {#key abierta.id}
      <Parada a={abierta} onfin={terminada} />
    {/key}
    <footer class="parada-dialogo__pie">
      <label class="parada-dialogo__parar">
        <input type="checkbox" checked={parar} onchange={cambiarParar} />
        Parar el vídeo en cada parada
      </label>
      <button type="button" class="parada-dialogo__seguir" onclick={seguir}>Seguir con el vídeo</button>
    </footer>
  {/if}
</dialog>

<style>
  .paradas-video { display: flex; align-items: center; gap: 0.6rem; flex: none; min-width: 0; }
  .paradas__titulo {
    font-family: var(--font-mono);
    font-size: 0.72rem;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: var(--color-warn);
    flex: none;
  }
  .paradas__lista { list-style: none; margin: 0; padding: 0; display: flex; gap: 0.4rem; overflow-x: auto; }
  .paradas__item {
    min-height: 36px;
    display: flex;
    gap: 0.45rem;
    align-items: center;
    padding: 0 0.7rem;
    border: 1px dashed var(--color-borde2);
    border-radius: 999px;
    background: transparent;
    color: var(--color-tinta2);
    font: inherit;
    font-size: 0.82rem;
    white-space: nowrap;
    cursor: pointer;
    transition: border-color var(--transition-fast);
  }
  .paradas__item:hover { border-color: var(--color-cielo); color: var(--color-tinta); }
  .paradas__item:focus-visible { outline: 2px solid var(--color-cielo); outline-offset: 2px; }
  .paradas__item.hecha { border-style: solid; border-color: var(--color-cielo); }
  .paradas__t { font-family: var(--font-mono); font-size: 0.75rem; color: var(--color-warn); }

  .parada-dialogo {
    width: min(46rem, calc(100vw - 2rem));
    max-height: calc(100vh - 3rem);
    margin: auto;
    padding: 1.4rem 1.6rem;
    border: 1px solid var(--color-borde2);
    border-radius: var(--radius-md);
    background: var(--color-fondo-elev);
    color: var(--color-tinta);
    overflow-y: auto;
  }
  @media (max-width: 36rem) {
    .parada-dialogo { padding: 1.1rem 1rem; }
  }
  .parada-dialogo::backdrop { background: rgb(2 6 14 / 0.72); }
  .parada-dialogo__cabecera { margin-bottom: 0.9rem; }
  .parada-dialogo__cabecera h2 { margin: 0.3rem 0 0; font-size: 1.45rem; line-height: 1.25; }
  .parada-dialogo__eyebrow {
    font-family: var(--font-mono);
    font-size: 0.72rem;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: var(--color-warn);
  }
  .parada-dialogo__pie {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    align-items: center;
    gap: 0.75rem;
    margin-top: 1.2rem;
  }
  .parada-dialogo__parar { display: flex; gap: 0.4rem; align-items: center; font-size: 0.85rem; color: var(--color-tinta3); cursor: pointer; }
  .parada-dialogo__seguir {
    min-height: 44px;
    padding: 0 1.2rem;
    border: 1px solid var(--color-borde2);
    border-radius: var(--radius-sm);
    background: transparent;
    color: var(--color-tinta);
    font: inherit;
    cursor: pointer;
  }
  .parada-dialogo__seguir:hover { border-color: var(--color-cielo); }
</style>
