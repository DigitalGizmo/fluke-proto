<script>
  let { onClose } = $props();

  const ASSETS_BASE = `${import.meta.env.VITE_IMAGE_BASE}/clues`;

  // Copy and geometry read from the Figma `Clues` frame (node 13:142).
  // Each row's text is right-aligned to x=1245; `left` is 1245 minus its width.
  const ROWS = [
    {
      label: 'Shape',
      labelTop: 106,
      ruleTop: 112,
      text: 'Both the color and SHAPE of flukes can be different.',
      textTop: 116,
      textLeft: 846,
      textWidth: 399,
      imgTop: 116,
      imgHeight: 148,
      images: ['shape1.jpg', 'shape2.jpg'],
    },
    {
      label: 'Scars',
      labelTop: 299,
      ruleTop: 306,
      text:
        'Scars can change a little over time, but are still important when ' +
        'matching flukes. White skin scars to black and black skin scars to white.',
      textTop: 308,
      textLeft: 793,
      textWidth: 452,
      imgTop: 310,
      imgHeight: 160,
      images: ['scars1.jpg', 'scars2.jpg'],
    },
    {
      label: 'Lighting',
      labelTop: 509,
      ruleTop: 515,
      text:
        'Shadows can hide scars. Below are two photos of the same whale with ' +
        'different lighting. Be sure to also look at the trailing (or top) edge ' +
        'for clues when matching.',
      textTop: 517,
      textLeft: 775,
      textWidth: 470,
      imgTop: 519,
      imgHeight: 155,
      images: ['lighting1.jpg', 'lighting2.jpg'],
    },
  ];

  const IMG_LEFT = [1273, 1549];
</script>

<!-- Figma frame `Clues` (node 13:142) is 1920x770 — unlike the confirm and
     feedback panels this one still spans the full bottom-area. -->
<div class="clues">
  <h2 class="title">Tips for<br /> Fluke<br /> Matching</h2>

  {#each ROWS as row}
    <p class="label" style="--top:{row.labelTop}px;">{row.label}</p>
    <div class="rule" style="--top:{row.ruleTop}px;"></div>
    <p
      class="body"
      style="--top:{row.textTop}px; --left:{row.textLeft}px; --width:{row.textWidth}px;"
    >{row.text}</p>

    {#each row.images as img, i}
      <img
        class="shot"
        style="--top:{row.imgTop}px; --left:{IMG_LEFT[i]}px; --height:{row.imgHeight}px;"
        src="{ASSETS_BASE}/{img}"
        alt=""
      />
    {/each}
  {/each}

  <button class="btn-close" onclick={onClose} aria-label="Close clues and tips">
    <svg viewBox="0 0 64 64" fill="none" aria-hidden="true">
      <circle cx="32" cy="32" r="31" stroke="currentColor" stroke-width="2" />
      <path d="M9 9L54 54M9 54L54 9" stroke="currentColor" stroke-width="2" />
    </svg>
  </button>
</div>

<style>
  .clues {
    position: absolute;
    left: 0;
    top: 310px;
    width: 1920px;
    height: 770px;
    background: var(--navy-panel);
    z-index: 20;
  }

  .title {
    position: absolute;
    left: 46px;
    top: 106px;
    margin: 0;
    font-size: 72px;
    font-weight: 400;
    line-height: normal;
    color: var(--clues-accent);
    white-space: nowrap;
  }

  /* Per-row geometry arrives as custom properties rather than inline styles,
     so the mobile layout below can ignore it. */
  .label {
    position: absolute;
    top: var(--top);
    left: 564px;
    margin: 0;
    font-size: 48px;
    line-height: normal;
    color: var(--clues-accent);
    white-space: nowrap;
  }

  /* Figma draws these as 2px vector strokes; a border is the same thing. */
  .rule {
    position: absolute;
    top: var(--top);
    left: 564px;
    width: 1237px;
    border-top: 2px solid var(--clues-accent);
  }

  .body {
    position: absolute;
    top: var(--top);
    left: var(--left);
    width: var(--width);
    margin: 0;
    font-size: 24px;
    line-height: normal;
    text-align: right;
    color: #f9f7f6;
  }

  .shot {
    position: absolute;
    top: var(--top);
    left: var(--left);
    height: var(--height);
    width: 250px;
    object-fit: cover;
  }

  .btn-close {
    position: absolute;
    left: 1838px;
    top: 15px;
    width: 64px;
    height: 64px;
    padding: 0;
    border: none;
    background: none;
    color: #d9d9d9;
    transition: color 0.2s ease;
  }

  .btn-close svg {
    display: block;
    width: 100%;
    height: 100%;
  }

  .btn-close:hover {
    color: #fff;
  }

  /* No mobile frame for Clues: a full-screen scrolling sheet, rows stacked,
     the two photos side by side. */
  @media (max-width: 900px), (orientation: portrait) {
    .clues {
      position: fixed;
      inset: 0;
      width: auto;
      height: auto;
      overflow-y: auto;
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 8px;
      align-content: start;
      padding: 15px 19px 32px;
      box-sizing: border-box;
    }

    .title,
    .label,
    .rule,
    .body {
      position: static;
      grid-column: 1 / -1;
      width: auto;
    }

    .title {
      padding-right: 48px; /* clear of the close button */
      font-size: 36px;
      white-space: normal;
    }

    .title br {
      display: none;
    }

    .label {
      margin-top: 16px;
      font-size: 28px;
    }

    .body {
      font-size: 16px;
      text-align: left;
    }

    .shot {
      position: static;
      width: 100%;
      height: auto;
      aspect-ratio: 250 / 155;
    }

    .btn-close {
      position: fixed;
      left: auto;
      right: 19px;
      top: 15px;
      width: 40px;
      height: 40px;
    }
  }
</style>
