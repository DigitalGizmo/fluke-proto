<script>
  import { onMount, onDestroy } from 'svelte';
  import { START_PARAGRAPHS, START_CTA } from './copy.js';

  let { onBegin } = $props();

  const ASSETS_BASE = `${import.meta.env.VITE_IMAGE_BASE}/attract`;
  // attract1-attract3 differ only by background photo (Figma nodes 121:2/6/16).
  // Each photo is inset from the top of its frame, which is what leaves the dark
  // band behind the title. Offsets are the Figma values.
  const slugs = [
    { name: 'attract1', top: '12.57%' },
    { name: 'attract2', top: '12.2%' },
    { name: 'attract3', top: '12.2%' },
  ];

  let currentIndex = $state(0);
  let intervalId;

  onMount(() => {
    intervalId = setInterval(() => {
      currentIndex = (currentIndex + 1) % slugs.length;
    }, 4000);
  });

  onDestroy(() => clearInterval(intervalId));
</script>

<!-- svelte-ignore a11y_click_events_have_key_events a11y_no_noninteractive_element_interactions -->
<div class="attract" onclick={onBegin} role="button" tabindex="0">
  <div class="bg-frame">
    {#each slugs as slug, i}
      <img
        src="{ASSETS_BASE}/{slug.name}.jpg"
        class="bg"
        class:active={i === currentIndex}
        style="--top:{slug.top};"
        alt=""
      />
    {/each}
  </div>

  <h1>Fluke Matching Game</h1>

  <div class="tap-plate">
    {#each START_PARAGRAPHS as paragraph, i}
      <p>
        {paragraph}
        {#if i === START_PARAGRAPHS.length - 1}<span class="cta">{START_CTA}</span>{/if}
      </p>
    {/each}
  </div>
</div>

<style>
  /* Figma frames attract1-3: 1920x1080, photo inset at top 43px. */
  .attract {
    position: absolute;
    inset: 0;
    background: var(--navy-deep);
    cursor: pointer;
    user-select: none;
  }

  .bg-frame {
    position: absolute;
    left: 0;
    top: 43px;
    width: 1920px;
    height: 1037px;
    overflow: hidden;
  }

  /* Per-photo top offset arrives as a custom property rather than an inline
     style, so the mobile layout below can ignore it. */
  .bg {
    position: absolute;
    top: var(--top);
    left: 0.08%;
    width: 99.92%;
    height: 100%;
    opacity: 0;
    transition: opacity 2s ease-in-out;
  }

  .bg.active {
    opacity: 1;
  }

  h1 {
    position: absolute;
    left: 364px;
    top: -3px;
    margin: 0;
    font-size: 128px;
    font-weight: 400;
    line-height: normal;
    color: #fff;
    white-space: nowrap;
  }

  /* Not in Figma: the comp's 728x138 plate held only "Tap to Begin". Now it
     holds the start copy, so it is widened (still centered, same top) and
     sized to its content. Kept in step with WebWelcome's .plate. */
  .tap-plate {
    position: absolute;
    left: 460px;
    top: 268px;
    width: 1000px;
    box-sizing: border-box;
    padding: 28px 48px;
    display: flex;
    flex-direction: column;
    gap: 20px;
    background: var(--navy-panel);
    color: #fff;
    text-align: center;
    font-size: 36px;
    line-height: normal;
    transition: background 0.2s ease;
  }

  .tap-plate p {
    margin: 0;
  }

  .cta {
    text-decoration: underline;
    white-space: nowrap;
  }

  .attract:hover .tap-plate {
    background: var(--btn-bg);
  }

  /* Mobile: same layout as WebWelcome's mobile frame — title, photo, then the
     text box full width below the photo. The whole screen still starts the game. */
  @media (max-width: 900px), (orientation: portrait) {
    .attract {
      position: relative;
      display: flex;
      flex-direction: column;
      min-height: 100dvh;
    }

    h1 {
      order: -1;
      position: static;
      padding: 15px 19px 24px;
      font-size: 36px;
      text-align: center;
      white-space: normal;
    }

    .bg-frame {
      position: relative;
      top: auto;
      width: 100%;
      height: auto;
      aspect-ratio: 402 / 217;
    }

    /* The photos still cross-fade, stacked in the frame. */
    .bg {
      top: 0;
      left: 0;
      width: 100%;
      object-fit: cover;
    }

    .tap-plate {
      position: static;
      width: auto;
      gap: 12px;
      padding: 14px 19px 15px;
      font-size: 20px;
      line-height: 24px;
    }
  }
</style>
