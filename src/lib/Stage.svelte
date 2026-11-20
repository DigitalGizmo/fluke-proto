<script>
  // The Figma comp is a fixed 1920x1080 with absolutely-positioned layers.
  // On desktop/kiosk, author at the comp's real pixel values and scale the
  // whole stage to fit the viewport — pixel-faithful to the comp.
  //
  // Below the mobile breakpoint (see app.css) a `fluid` stage stops scaling and
  // becomes an ordinary scrolling page; the screens lay themselves out from the
  // mobile frames. Attract is never fluid — it only runs unattended on a
  // landscape screen.
  //
  // `split` is the y (in comp pixels) where the screen's dark header band meets
  // the panel below. The leftover space around a scaled stage continues those
  // two colors instead of showing black bars. Null = all header color.
  let { split = null, fluid = true, children } = $props();

  const W = 1920;
  const H = 1080;

  let vw = $state(W);
  let vh = $state(H);

  let scale = $derived(Math.min(vw / W, vh / H));
  // Where `split` lands on screen, with the stage centered vertically.
  let splitY = $derived(split === null ? 0 : vh / 2 + (split - H / 2) * scale);
  let bg = $derived(
    split === null
      ? 'var(--navy-deep)'
      : `linear-gradient(var(--navy-deep) ${splitY}px, var(--navy-panel) ${splitY}px)`
  );
</script>

<svelte:window bind:innerWidth={vw} bind:innerHeight={vh} />

<div class="viewport" class:fluid style="background:{bg};">
  <div class="stage" style="--scale:{scale};">
    {@render children()}
  </div>
</div>

<style>
  .viewport {
    position: relative;
    width: 100%;
    height: 100vh;
    height: 100dvh;
    overflow: hidden;
  }

  .stage {
    position: absolute;
    top: 50%;
    left: 50%;
    width: 1920px;
    height: 1080px;
    transform: translate(-50%, -50%) scale(var(--scale));
    transform-origin: center center;
    /* Clip anything that pokes past the comp edge into the extended bands. */
    overflow: hidden;
    background: var(--navy-deep);
  }

  @media (max-width: 900px), (orientation: portrait) {
    .viewport.fluid {
      height: auto;
      overflow: visible;
    }

    .fluid .stage {
      position: relative;
      top: auto;
      left: auto;
      width: auto;
      height: auto;
      min-height: 100dvh;
      transform: none;
      overflow: visible;
    }
  }
</style>
