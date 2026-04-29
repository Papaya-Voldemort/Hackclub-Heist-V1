<script lang="ts">
  import Card from './Card.svelte'
</script>

<section id="about">
  <div class="container">
    <div class="header">
      <span class="eyebrow">The Pipeline</span>
      <h2>Hack Your Way to Athens</h2>
      <p class="subtitle">
        Put in the work, finish cybersecurity modules, ship real projects and we'll fly you out to a
        <strong>3-day CTF Hackathon in Athens, Greece</strong>
      </p>
    </div>

    <div class="cards-wrapper">
      <!-- SVG dotted path overlay -->
      <svg class="travel-line" viewBox="0 0 1000 600" preserveAspectRatio="none" aria-hidden="true">
        <path
          d="M 150 80 Q 500 80 500 300 Q 500 520 150 520"
          fill="none"
          stroke="var(--primary, #6366f1)"
          stroke-width="3"
          stroke-dasharray="8 8"
          stroke-linecap="round"
          opacity="0.5"
        />
      </svg>

      <div class="cards">
        <Card
          title="Learn"
          content="Work through cybersecurity modules at whatever pace fits your life. About 15 hours of hands-on training, no prior experience needed."
        />
        <Card
          title="Ship"
          content="Log 25 hours of real coding projects to lock in your ticket. Everything at the event (food, housing, activities, etc) is fully covered."
        />
        <Card
          title="Fly"
          content="Every hour past the minimum earns you a flight stipend (~$7.50/hr), or you can cash it out for prizes and hardware in the shop."
        />
      </div>
    </div>
  </div>
</section>

<style>
  section {
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 4rem 1rem;
  }

  .container {
    width: 100%;
    max-width: 1200px;
  }

  .header {
    text-align: center;
    margin-bottom: 3rem;
  }

  .eyebrow {
    display: inline-block;
    font-size: 0.875rem;
    font-weight: 600;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    color: var(--primary);
    margin-bottom: 0.75rem;
  }

  h2 {
    font-size: clamp(1.75rem, 4vw, 2.5rem);
    font-weight: 800;
    color: var(--text);
    margin: 0 0 1rem 0;
    line-height: 1.2;
  }

  .subtitle {
    font-size: clamp(1rem, 2vw, 1.125rem);
    color: var(--text-muted);
    max-width: 55ch;
    margin: 0 auto;
    line-height: 1.6;
  }

  .cards-wrapper {
    position: relative;
    width: 100%;
    overflow: hidden;
  }

  .travel-line {
    position: absolute;
    top: 0;
    left: 0;
    width: 125%;
    height: 100%;
    pointer-events: none;
    z-index: 0;
  }

  .cards {
    position: relative;
    z-index: 1;
    display: grid;
    grid-template-columns: 1fr 60px 1fr;
    grid-template-rows: auto 80px auto 80px auto;
    gap: 0;
    width: 100%;
    max-width: 900px;
    margin: 0 auto;
    align-items: start;
  }

  .cards > :global(:nth-child(1)) {
    grid-row: 1;
    grid-column: 1;
    justify-self: start;
  }

  .cards > :global(:nth-child(2)) {
    grid-row: 3;
    grid-column: 3;
    justify-self: end;
  }

  .cards > :global(:nth-child(3)) {
    grid-row: 5;
    grid-column: 1;
    justify-self: start;
  }

  .cards > :global(*) {
    width: 100%;
    max-width: 380px;
    padding: 2rem;
    transform: scale(1.05);
    transform-origin: center;
  }

  @media (max-width: 768px) {
    .travel-line {
      display: none;
    }

    .cards {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 1.5rem;
      max-width: 100%;
    }

    .cards > :global(*) {
      width: 100%;
      max-width: 100%;
      transform: none;
    }
  }
</style>