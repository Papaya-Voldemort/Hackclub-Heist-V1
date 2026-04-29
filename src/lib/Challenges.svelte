<script>
  import Card from './Card.svelte'
  import ChallengeCards from './ChallengeCards.svelte'

  const challenges = [
    {
      name: 'Cryptography',
      content: 'Break encrypted messages, decode ciphers, and crack hashes to reveal hidden flags.',
      bg: 'linear-gradient(135deg, #c4b5fd 0%, #a78bfa 100%)',
    },
    {
      name: 'Web Exploitation',
      content:
        'Find vulnerabilities in web applications—SQL injection, XSS, and broken authentication.',
      bg: 'linear-gradient(135deg, #fdba74 0%, #f97316 100%)',
    },
    {
      name: 'Reverse Engineering',
      content: 'Disassemble binaries and analyze assembly code to extract hidden secrets.',
      bg: 'linear-gradient(135deg, #67e8f9 0%, #22d3ee 100%)',
    },
  ]

  // TODO: Update colors to match our theme
</script>

<section id="challenges">
  <div class="header">
    <span class="eyebrow">Cyber Security</span>
    <h2>Challenges</h2>
    <p class="subtitle">Complete Cyber Security CTF challenges before the event to prepare!</p>
  </div>
  <div class="cards">
    {#each challenges as challenge}
      <ChallengeCards
        title={challenge.name}
        content={challenge.content}
        bg={challenge.bg}
      />
    {/each}
  </div>
</section>

<style>
  #challenges {
    padding: 2rem 1rem; /* Add horizontal padding for mobile breathing room */
    max-width: 1200px;
    margin: 0 auto;
  }

  .header {
    text-align: center;
    margin-bottom: 2rem;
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
    padding: 0 1rem; /* Prevent text touching edges on mobile */
  }

  .cards {
    display: flex;
    flex-direction: row;
    flex-wrap: wrap; /* Allow wrapping on smaller screens */
    justify-content: center;
    align-items: stretch; /* Make cards same height in a row */
    gap: 1rem; /* Consistent spacing between cards */
    padding: 0 0.5rem;
  }

  /* Tablet: 2 cards per row */
  @media (max-width: 1024px) {
    .cards {
      gap: 0.75rem;
    }
  }

  /* Mobile: stack vertically */
  @media (max-width: 640px) {
    .cards {
      flex-direction: column;
      align-items: stretch;
      padding: 0;
    }
  }
</style>
