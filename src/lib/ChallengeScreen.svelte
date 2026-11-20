<script>
  import TailOption from './TailOption.svelte';
  import { GAME_INTRO } from './copy.js';

  // `panel` is the confirm/feedback overlay, rendered inside the option grid.
  let { challenge, disabledOptionIds, onSelect, onClues, overlayOpen = false, panel } = $props();

  const ASSETS_BASE = import.meta.env.VITE_IMAGE_BASE;

  // Copy read from the Figma challenge#1 / challenge#2 text layers.
  const GAME_TITLE = 'Fluke Matching Game';
  const GAME_SUBINTRO =
    'Try to match the fluke patterns and learn these whales’ names. ' +
    'There are four challenges. Tap the whale tail below that you think matches the tail on the left.';
  const TAP_PROMPT = '';

  // Option slots, relative to .bottom-area. Row-major, matching challenge#2 —
  // challenge#1's layers are arranged down the columns instead, but that reads
  // as a stray rearrangement rather than intent, and row-major is what the
  // existing correctOptionId values were verified against.
  const OPTION_POS = [
    { left: 1003, top: 32 },
    { left: 1430, top: 32 },
    { left: 1003, top: 269 },
    { left: 1430, top: 269 },
    { left: 1003, top: 507 },
    { left: 1430, top: 507 },
  ];
</script>

<!-- Unstyled on desktop (children position against the stage); the flowing
     column on mobile. -->
<div class="challenge">
<h1 class="game-title">{GAME_TITLE}</h1>
<p class="game-intro">{GAME_INTRO}</p>
<p class="game-subintro">{GAME_SUBINTRO}</p>
<p class="tap-prompt">{TAP_PROMPT}</p>
<button class="btn-clues" onclick={onClues}>Tips for Matching</button>

<div class="bottom-area">
  <div class="flame">
    <img src="{ASSETS_BASE}/{challenge.targetImage}" alt="The whale fluke to match" />
  </div>

  <p class="challenge-label">{challenge.title}</p>
  <p class="photo-credit">All photos courtesy of the Center for Coastal Studies under NMFS ESA-MMPA permits 16325, 633-1483, 21485, 27984</p>

  <div class="options">
    <div class="tiles">
      {#each challenge.options as option, i (option.id)}
        <TailOption
          {option}
          left={OPTION_POS[i].left}
          top={OPTION_POS[i].top}
          ruledOut={disabledOptionIds.includes(option.id)}
          inert={overlayOpen}
          {onSelect}
        />
      {/each}
    </div>
    {@render panel?.()}
  </div>
</div>
</div>

<style>
  /* Figma frame coordinates; <Stage> scales the 1920x1080 canvas to fit. */
  .game-title {
    position: absolute;
    left: 75px;
    top: 20px;
    margin: 0;
    font-size: 72px;
    font-weight: 400;
    line-height: normal;
    color: var(--text-pale);
    white-space: nowrap;
  }

  .game-intro {
    position: absolute;
    left: 75px;
    top: 116px;
    width: 874px;
    height: 170px;
    margin: 0;
    font-size: 28px;
    line-height: 36px;
    font-weight: 400;
    color: var(--text-pale);
  }

  .game-subintro {
    position: absolute;
    left: 1003px;
    top: 116px;
    width: 810px;
    height: 68px;
    margin: 0;
    font-size: 28px;
    line-height: 36px;
    color: #fff;
  }

  .tap-prompt {
    position: absolute;
    left: 1003px;
    top: 186px;
    width: 824px;
    height: 50px;
    margin: 0;
    font-size: 28px;
    line-height: normal;
    color: #fff;
  }

  .btn-clues {
    position: absolute;
    left: 1666px;
    top: 20px;
    width: 220px;
    height: 59px;
    background: var(--btn-bg);
    border: 1px solid var(--btn-border);
    border-radius: 5px;
    color: #fff;
    font-size: 24px;
    line-height: normal;
  }

  .bottom-area {
    position: absolute;
    left: 0;
    top: 310px;
    width: 1920px;
    height: 770px;
    background: var(--navy-panel);
  }

  .flame {
    position: absolute;
    left: 68px;
    top: 32px;
    width: 892px;
    height: 482px;
  }

  .flame img {
    display: block;
    width: 100%;
    height: 100%;
    object-fit: cover;
  }

  .challenge-label {
    position: absolute;
    left: 68px;
    top: 520px;
    width: 424px;
    height: 31px;
    margin: 0;
    font-size: 20px;
    line-height: normal;
    color: #fff;
    text-transform: uppercase;
    letter-spacing: 0.075em;
  }

  .photo-credit {
    position: absolute;
    left: 68px;
    top: 716px;
    height: 31px;
    margin: 0;
    font-size: 18px;
    line-height: normal;
    color: #a0bcc7;
  }

  /* Figma frame "mobile challenge" (593:11), 402 wide. */
  @media (max-width: 900px), (orientation: portrait) {
    .challenge {
      display: flex;
      flex-direction: column;
      min-height: 100dvh;
      background: var(--navy-panel);
    }

    .challenge > * {
      position: static;
      width: auto;
      height: auto;
    }

    .game-title {
      padding: 5px 19px 0;
      background: var(--navy-deep);
      font-size: 36px;
      color: #fff;
      white-space: normal;
    }

    /* The intro paragraph moves to the mobile welcome screen. */
    .game-intro,
    .tap-prompt {
      display: none;
    }

    .game-subintro {
      padding: 0 19px 8px;
      background: var(--navy-deep);
      font-size: 16px;
      line-height: normal;
    }

    /* Let the panel's children join the column directly. */
    .bottom-area {
      display: contents;
    }

    .flame {
      position: static;
      width: 100%;
      height: auto;
      aspect-ratio: 402 / 217;
    }

    .challenge-label {
      position: static;
      width: auto;
      height: auto;
      margin: 3px 19px 0;
      font-size: 14px;
    }

    /* One cell holding the tile grid, with the confirm/feedback panel stacked
       on top in the same cell — so the panel covers the tiles, and the cell
       grows if the panel's copy runs longer than the tiles are tall. */
    .options {
      display: grid;
      margin-top: 29px;
    }

    .tiles {
      grid-area: 1 / 1;
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
    }

    .btn-clues {
      order: 1;
      align-self: flex-end;
      width: 180px;
      height: 48px;
      margin: 77px 19px 0;
      font-size: 16px;
    }

    /* Not in the mobile comp, but the permit credit has to stay on the page. */
    .photo-credit {
      order: 2;
      position: static;
      height: auto;
      padding: 17px 19px;
      font-size: 12px;
    }
  }
</style>
