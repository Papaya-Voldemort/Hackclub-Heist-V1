<script>
  const ctaButtons = [
    { text: 'RSVP Now', style: 'primary' },
    { text: 'View Challenges', style: 'secondary' },
  ]
</script>

<section>
  <div class="hero">
    <h1>Take a step into the past</h1>
    <p>Learn cybersecurity by actually hacking things.</p>

    <div class="actions">
      {#each ctaButtons as button}
        <button class={button.style}>{button.text}</button>
      {/each}
    </div>
  </div>
</section>

<style>
  .hero {
    width: 98%;
    height: 60vh;
    /* background: linear-gradient(207deg, var(--primary), var(--secondary)); */
    background-image: url('src/assets/Hero.png');
    border-radius: 12px;

    /* Alignment of inside elements */
    display: flex;
    justify-content: center;
    align-items: center;
    flex-direction: column;
    position: relative;
  }

  .hero::before {
    content: '';
    position: absolute;
    inset: 0;
    background: linear-gradient(
      to bottom,
      rgba(44, 62, 80, 0.7) 0%,
      rgba(44, 62, 80, 0.3) 50%,
      rgba(44, 62, 80, 0.6) 100%
    );
    border-radius: 12px;
    z-index: 1;
  }

  .hero > * {
    position: relative;
    z-index: 2; /* Bring content above overlay */
  }

  section {
    display: flex;
    justify-content: center;
    align-items: center;
  }

  h1 {
    font-size: clamp(2rem, 5vw, 3.5rem);
    font-weight: 800;
    color: white;
    letter-spacing: -0.02em;
    line-height: 1.1;

    text-shadow: 0 2px 8px rgba(0, 0, 0, 0.3);
  }

  p {
    font-size: clamp(1rem, 2vw, 1.25rem);
    color: rgba(255, 255, 255, 0.85);
    max-width: 40ch;
    line-height: 1.5;
    font-weight: 500;
  }

  .actions {
    display: flex;
    gap: 0.75rem;
    flex-wrap: wrap;
    justify-content: center;
    margin-top: 0.5rem;
  }

  button {
    font-family: inherit;
    font-size: 1rem;
    font-weight: 600;
    padding: 0.75rem 1.5rem;
    border-radius: 8px;
    border: none !important;
    cursor: pointer;
    transition: all 0.2s ease;
  }

  .primary {
    background: var(--primary);
    color: white;
    backdrop-filter: blur(10px);
    border: 1px solid rgba(107, 142, 159, 0.2);
  }

  .primary:hover {
    background: rgba(107, 142, 159, 0.25);
    transform: translateY(-2px);
  }

  .secondary {
    background: var(--surface);
    color: var(--text);
    backdrop-filter: blur(10px);
    border: 1px solid rgba(255, 255, 255, 0.2);
  }

  .secondary:hover {
    background: rgba(255, 255, 255, 0.25);
    transform: translateY(-2px);
  }

  button:active {
    transform: translateY(0);
  }
</style>
