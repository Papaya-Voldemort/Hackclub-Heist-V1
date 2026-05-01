<script>
  import PrizeCard from './PrizeCard.svelte'
  import yubikey from '../assets/yubikey5.webp'
  import keyboard from '../assets/mechanicalKeyboard.webp'
  import hackbox from '../assets/hackthebox.webp'
  import raspi from '../assets/rasberrypi.webp'
  import grants from '../assets/grants.png'

  const prizes = [
    {
      title: 'YubiKey 5 NFC',
      content: 'Keep all your cat pictures locked up :)',
      url: yubikey,
      value: '~8 Hours',
      bg: 'linear-gradient(135deg, #f4e4c1 0%, #e8d5a3 100%)',
      layout: 'hero',
    },
    {
      title: 'Mechanical Keyboard',
      content: 'Click, clack!',
      url: keyboard,
      value: '~16 Hours',
      bg: 'linear-gradient(135deg, #7eb5a6 0%, #5a9a8a 100%)',
      layout: 'topRight',
    },
    {
      title: 'Hack The Box',
      content: '1 year of high quality hacking 0:',
      url: hackbox,
      value: '~13 Hours',
      bg: 'linear-gradient(135deg, #e8f5e9 0%, #c8e6c9 100%)',
      layout: 'topFarRight',
    },
    {
      title: 'Raspberry Pi Kit',
      content: 'The speediest berry in the patch!',
      url: raspi,
      value: '~10 Hours',
      bg: 'linear-gradient(135deg, #ffd6e0 0%, #ffb3c6 100%)',
      layout: 'middleRight',
    },
    {
      title: 'HCB Grants',
      content: 'Buy anything! (kind of)',
      url: grants,
      value: '~5 Hours',
      bg: 'linear-gradient(135deg, #dbeafe 0%, #bfdbfe 100%)',
      layout: 'bottom',
    },
  ]
</script>

<section id="prizes">
  <div class="container">
    <div class="header">
      <span class="eyebrow">Earn & Win</span>
      <h2>Prizes</h2>
      <p>Ship hours, earn stipends, or grab gear from the shop</p>
    </div>

    <div class="grid">
      {#each prizes as prize}
        <div class={`item ${prize.layout}`}>
          <PrizeCard {...prize} />
        </div>
      {/each}
    </div>
  </div>
</section>

<style>
  section {
    padding: 4rem 1rem;
    display: flex;
    justify-content: center;
  }

  .container {
    max-width: 1200px;
    width: 100%;
  }

  .header {
    text-align: center;
    margin-bottom: 3rem;
  }

  .eyebrow {
    font-size: 0.875rem;
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    color: var(--primary);
  }

  h2 {
    font-size: clamp(1.75rem, 4vw, 2.5rem);
    font-weight: 800;
    margin: 0.5rem 0;
  }

  .header p {
    color: var(--text-muted);
  }

  /* GRID */
  .grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    grid-auto-rows: min-content; /* Let the content define the height */
    gap: 1.5rem;
  }

  .item {
    height: 100%;
  }

  /* Layout positions */
  .hero {
    grid-column: 1 / 3;
    grid-row: 1 / 3;
  }

  .topRight {
    grid-column: 3 / 4;
    grid-row: 1 / 2;
  }

  .topFarRight {
    grid-column: 4 / 5;
    grid-row: 1 / 2;
  }

  .middleRight {
    grid-column: 3 / 5;
    grid-row: 2 / 3;
  }

  .bottom {
    grid-column: 1 / 5;
    grid-row: 3 / 4;
  }

  /* Mobile */
  @media (max-width: 640px) {
    .grid {
      grid-template-columns: 1fr;
      grid-template-rows: auto;
    }

    .item {
      grid-column: auto !important;
      grid-row: auto !important;
    }
  }
</style>
