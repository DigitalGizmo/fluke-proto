<script>
  // Shared shell for the confirm and feedback panels. Both are 951x770 sitting
  // over the option grid only (Figma frames challenge1-opt1 / -correct /
  // -incorrect), so the target fluke stays visible on the left for comparison.
  //
  // The fluke sits at fixed Figma coordinates, but everything below it is a
  // centered flex column rather than absolutely positioned: the feedback copy
  // runs from one short line ("Sorry, this is NOT the same whale.") to whale
  // #3's four-line story, and absolute tops would collide at the long end.
  let { image, highlight = null, children } = $props();

  const ASSETS_BASE = import.meta.env.VITE_IMAGE_BASE;

  // Highlight coordinates are authored in the desktop flame's pixels; turning
  // them into percentages of that box lets the same ring track the image when
  // it shrinks to mobile width.
  const FLAME_W = 880;
  const FLAME_H = 480;
  let ring = $derived(
    highlight && {
      left: ((highlight.left - 34) / FLAME_W) * 100,
      top: ((highlight.top - 30) / FLAME_H) * 100,
      size: (highlight.size / FLAME_W) * 100,
    }
  );
</script>

<div class="panel">
  <div class="flame">
    <img src="{ASSETS_BASE}/{image}" alt="" />

    {#if ring}
      <!-- Orange ring calling out the marking the whale is named for. -->
      <svg
        class="ring"
        style="left:{ring.left}%; top:{ring.top}%; width:{ring.size}%;"
        viewBox="0 0 110 110"
        fill="none"
        aria-hidden="true"
      >
        <circle cx="55" cy="55" r="52.5" stroke="var(--highlight)" stroke-width="5" />
      </svg>
    {/if}
  </div>

  <div class="body">
    {@render children()}
  </div>
</div>

<style>
  /* Positioned against ChallengeScreen's bottom-area (which starts at y=310),
     not the stage. */
  .panel {
    position: absolute;
    left: 984px;
    top: 0;
    width: 940px;
    height: 770px;
    background: #3f697d;
    border: 1px solid var(--panel-border);
    box-sizing: border-box;
    z-index: 10;
  }

  /* top matches the target fluke's (ChallengeScreen .flame) so the two sit level. */
  .flame {
    position: absolute;
    left: 24px;
    top: 49px;
    width: 880px;
    height: 480px;
  }

  .flame img {
    display: block;
    width: 100%;
    height: 100%;
    object-fit: cover;
  }

  .ring {
    position: absolute;
    display: block;
    aspect-ratio: 1;
  }

  .body {
    position: absolute;
    left: 0;
    top: 522px; /* follows the fluke down by the same 17px */
    width: 951px;
    height: 248px;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: flex-start;
    padding-top: 1em;
    box-sizing: border-box;
  }

  /* Figma frame "mobile challenge-opt1" (594:56): the panel shares
     ChallengeScreen's .options cell with the tiles and sits on top of them. */
  @media (max-width: 900px), (orientation: portrait) {
    .panel {
      position: relative;
      left: auto;
      top: auto;
      width: auto;
      height: auto;
      grid-area: 1 / 1;
      background: var(--panel);
    }

    .flame {
      position: relative;
      left: auto;
      top: auto;
      width: 100%;
      height: auto;
      aspect-ratio: 402 / 217;
    }

    .body {
      position: static;
      width: auto;
      height: auto;
      padding: 10px 11px 28px;
    }
  }
</style>
