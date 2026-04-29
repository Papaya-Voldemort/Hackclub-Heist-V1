<script>
  import { onMount } from 'svelte'

  let sentinel = $state(null)
  let isStuck = $state(false)
  let open = $state(false)

  onMount(() => {
    const observer = new IntersectionObserver(([entry]) => {
      isStuck = !entry.isIntersecting
    })

    observer.observe(sentinel)
    return () => observer.disconnect()
  })

  const sections = [
    { name: 'About', href: '#about' },
    { name: 'Prizes', href: '#prizes' },
    { name: 'Challenges', href: '#challenges' },
    { name: 'RSVP', href: '#rsvp' },
  ]
</script>

<div bind:this={sentinel} style="height: 1px; margin-top: -1px;" />

<header class:stuck={isStuck}>
  <div class="inner">
    <div class="logo">
      <a href="#top">
        <!-- <img src="" alt=""> -->
        <span>Hackclub <string>Heist</string></span>
      </a>
    </div>

    <button
      class="hamburger"
      aria-label="Toggle menu"
      aria-expanded={open}
      on:click={() => (open = !open)}
    >
      <span class:open></span>
      <span class:open></span>
      <span class:open></span>
    </button>

    <nav class:open>
      <ul>
        {#each sections as section}
          <li><a href={section.href} on:click={() => (open = false)}>{section.name}</a></li>
        {/each}
      </ul>
    </nav>
  </div>
</header>

<style>
  header {
    position: sticky;
    top: 0;
    z-index: 1000;
    padding: .5rem;
  }

  .inner {
    display: flex;
    justify-content: space-between;
    align-items: center;
    border-radius: 8px;
    padding: 0.5rem 1.5rem;
    background: transparent;
    box-shadow: 0 0 0 rgba(0, 0, 0, 0);
    transition:
      background 0.3s,
      box-shadow 0.3s;
  }

  header.stuck .inner {
    background: var(--surface);
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  }

  .logo {
    display: flex;
    align-items: center;
    width: auto;
  }

  .logo span {
    font-size: 2.5rem;
    margin: 0;
    padding: 0;
  }

  nav ul {
    display: flex;
    list-style: none;
    gap: 1rem;
    width: 100%;
    flex-wrap: nowrap;
  }

  nav ul li {
    white-space: nowrap;
  }

  nav a {
    display: inline-block;
    padding: 1rem 1.75rem;
    background-color: var(--primary);
    color: var(--surface);
    font-size: 1.25rem;
    border-radius: 3px;
    transition:
      background-color 0.2s ease-in-out,
      transform 0.2s ease-in-out;
  }

  nav a:hover {
    background-color: var(--primary-hover);
  }

  @media (prefers-reduced-motion: no-preference) {
    nav a:hover {
      transform: translateY(-2px);
    }
  }

  .hamburger {
    display: none;
    flex-direction: column;
    gap: 5px;
    background: none;
    border: none;
    cursor: pointer;
    padding: 0.5rem;
    z-index: 10;
  }

  .hamburger span {
    display: block;
    width: 28px;
    height: 3px;
    background: var(--primary);
    border-radius: 2px;
    transition: all 0.3s ease;
  }

  /* Mobile styles */
  @media (max-width: 768px) {
    .hamburger {
      display: flex;
    }

    nav {
      position: absolute;
      top: calc(100% + 0.5rem);
      right: 0;
      background: var(--surface, #fff);
      padding: 1rem;
      border-radius: 8px;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.15);
      opacity: 0;
      pointer-events: none;
      transform: translateY(-10px);
      transition: all 0.2s ease;
    }

    nav.open {
      opacity: 1;
      pointer-events: auto;
      transform: translateY(0);
    }

    nav ul {
      flex-direction: column;
      gap: 0.5rem;
    }

    nav a {
      width: 100%;
      text-align: center;
    }

    .hamburger span.open:nth-child(1) {
      transform: rotate(45deg) translate(5px, 5px);
    }
    .hamburger span.open:nth-child(2) {
      opacity: 0;
    }
    .hamburger span.open:nth-child(3) {
      transform: rotate(-45deg) translate(6px, -6px);
    }
  }
</style>
