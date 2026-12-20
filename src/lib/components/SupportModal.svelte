<script lang="ts">
  import { KOFI_GOAL, KOFI_URL } from '../brand';
  import { fmtNum, t } from '../i18n.svelte';

  let {
    open = $bindable(false),
    mapsMade = null,
  }: {
    open: boolean;
    mapsMade: number | null;
  } = $props();

  let dialogEl = $state<HTMLDialogElement | undefined>();

  const goal = KOFI_GOAL;
  const pct = goal ? Math.max(0, Math.min(100, goal.percent)) : 0;
  const mapsText = $derived(mapsMade !== null && mapsMade >= 3000 ? fmtNum(mapsMade) : `${fmtNum(3000)}+`);

  function close() {
    open = false;
  }

  $effect(() => {
    const el = dialogEl;
    if (!el) return;
    if (open && !el.open) {
      el.showModal();
    } else if (!open && el.open) {
      el.close();
    }
  });
</script>

{#if KOFI_URL && goal && pct < 100}
  <dialog
    bind:this={dialogEl}
    class="support-dialog"
    aria-labelledby="support-dialog-title"
    onclose={() => (open = false)}
    onclick={(e) => {
      if (e.target === dialogEl) close();
    }}
  >
    <div class="card">
      <button class="close" type="button" aria-label={t().kofiModalClose} onclick={close}>×</button>

      <h2 id="support-dialog-title">{t().kofiModalTitle}</h2>
      <p class="body">{t().kofiModalBody(mapsText, goal.year, pct, goal.targetUsd)}</p>

      <div class="progress-wrap">
        <div
          class="track"
          role="progressbar"
          aria-valuenow={pct}
          aria-valuemin={0}
          aria-valuemax={100}
          aria-label={t().kofiModalGoal(goal.year, pct, goal.targetUsd)}
        >
          <div class="fill" style={`width: ${pct}%`}></div>
        </div>
        <p class="goal-label">{t().kofiModalGoal(goal.year, pct, goal.targetUsd)}</p>
      </div>

      <div class="actions">
        <a class="btn" href={KOFI_URL} target="_blank" rel="noopener" onclick={close}>{t().kofiButton}</a>
        <button class="link dismiss" type="button" onclick={close}>{t().kofiModalDismiss}</button>
      </div>

      <p class="note">{t().kofiNote}</p>
    </div>
  </dialog>
{/if}

<style>
  .support-dialog {
    padding: 0;
    border: 0;
    background: transparent;
    color: var(--ink);
    max-width: min(30rem, calc(100vw - 2rem));
    width: 100%;
    margin: auto;
    overflow: visible;
  }

  .support-dialog::backdrop {
    background: rgb(6 11 24 / 0.72);
    backdrop-filter: blur(4px);
  }

  .card {
    position: relative;
    display: grid;
    gap: 1.15rem;
    padding: 1.85rem 1.75rem 1.6rem;
    background: var(--night-2);
    border: 1px solid var(--rule);
    border-radius: 14px;
    box-shadow: 0 24px 60px rgb(0 0 0 / 0.55);
    animation: rise 0.22s ease-out;
  }

  @keyframes rise {
    from {
      opacity: 0;
      transform: translateY(8px) scale(0.985);
    }
    to {
      opacity: 1;
      transform: none;
    }
  }

  @media (prefers-reduced-motion: reduce) {
    .card {
      animation: none;
    }
  }

  .close {
    position: absolute;
    top: 0.75rem;
    right: 0.85rem;
    width: 2.25rem;
    height: 2.25rem;
    display: grid;
    place-items: center;
    background: none;
    border: 0;
    border-radius: 999px;
    color: var(--muted);
    font-size: 1.5rem;
    line-height: 1;
    cursor: pointer;
    transition: color 0.15s, background 0.15s;
  }

  .close:hover {
    color: var(--ink);
    background: rgb(255 255 255 / 0.06);
  }

  h2 {
    font-size: clamp(1.65rem, 4vw, 2.05rem);
    color: var(--star);
    padding-right: 2rem;
  }

  .body {
    font-size: 1rem;
    line-height: 1.55;
    color: var(--ink);
  }

  .progress-wrap {
    display: grid;
    gap: 0.45rem;
  }

  .track {
    height: 0.55rem;
    border-radius: 999px;
    background: var(--night);
    border: 1px solid var(--rule);
    overflow: hidden;
  }

  .fill {
    height: 100%;
    border-radius: 999px;
    background: var(--star);
  }

  .goal-label {
    font-size: 0.88rem;
    color: var(--muted);
  }

  .actions {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 0.85rem 1.25rem;
    padding-top: 0.2rem;
  }

  .actions .btn {
    text-decoration: none;
    text-align: center;
  }

  .dismiss {
    font-size: 0.95rem;
  }

  .note {
    font-size: 0.88rem;
    color: var(--muted);
  }
</style>
