<script>
  import OverlayPanel from './OverlayPanel.svelte';

  // Figma frame challenge1-opt1 (node 572:177). Tapping a tile no longer decides
  // anything — it asks the user to commit to a yes/no, and that answer is what
  // gets judged.
  let { image, onAnswer } = $props();
</script>

<OverlayPanel {image}>
  {#snippet children()}
    <!-- On mobile the target sits above the panel, not to its left. -->
    <p class="question">
      <span class="desktop">Is this the same whale as the whale to the left?</span>
      <span class="mobile">Is this the same whale as the whale above?</span>
    </p>

    <div class="actions">
      <button onclick={() => onAnswer(true)}>Yes, this is the whale</button>
      <button onclick={() => onAnswer(false)}>No, not this whale</button>
    </div>
  {/snippet}
</OverlayPanel>

<style>
  .question {
    margin: 0;
    width: 808px;
    font-size: 38px;
    line-height: normal;
    text-align: center;
    color: #fff;
  }

  .actions {
    display: flex;
    gap: 162px; /* Figma: buttons at x=119 and x=531, each 250 wide */
    margin-top: 32px;
  }

  .actions button {
    width: 250px;
    height: 59px;
    padding: 0;
    background: var(--btn-light);
    border: 1px solid var(--btn-border);
    border-radius: 5px;
    color: var(--btn-light-text);
    font-size: 24px;
    line-height: normal;
  }

  .mobile {
    display: none;
  }

  /* Figma frame "mobile challenge-opt1" (594:56). */
  @media (max-width: 900px), (orientation: portrait) {
    .desktop {
      display: none;
    }

    .mobile {
      display: inline;
    }

    .question {
      width: auto;
      font-size: 16px;
    }

    .actions {
      gap: 18px;
      margin-top: 14px;
    }

    .actions button {
      width: 180px;
      height: 42px;
      font-size: 16px;
    }
  }
</style>
