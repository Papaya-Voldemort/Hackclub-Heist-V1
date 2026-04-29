<script>
  const teamName = 'Script Kitties'
  const eventName = 'Hackclub Heist'

  const hackClubLinks = [
    { label: 'Our Philosophy', href: 'https://hackclub.com/philosophy' },
    { label: 'Team & Board', href: 'https://hackclub.com/team' },
    { label: 'Branding', href: 'https://hackclub.com/brand' },
    { label: 'Donate', href: 'https://hackclub.com/donate' },
    { label: 'Press Inquiries', href: 'https://hackclub.com/press' },
  ]

  const projectLinks = [
    { label: 'What is this?', href: '#about' },
    { label: 'FAQ', href: '#faq' },
  ]

  const communityLinks = [
    { label: 'Slack', href: 'https://hackclub.com/slack' },
    { label: 'Jams', href: 'https://jams.hackclub.com' },
    { label: 'Workshops', href: 'https://workshops.hackclub.com' },
    { label: 'Code of Conduct', href: 'https://hackclub.com/conduct' },
    { label: 'Community Events', href: '#events' },
  ]
</script>

<footer>
  <div class="inner">
    <div class="attribution">
      <div class="badge">
        <svg
          width="18"
          height="18"
          viewBox="0 0 24 24"
          fill="none"
          xmlns="http://www.w3.org/2000/svg"
          aria-hidden="true"
        >
          <path
            d="M12 2L14.09 8.26L21 9.27L16 14.14L17.18 21.02L12 17.77L6.82 21.02L8 14.14L3 9.27L9.91 8.26L12 2Z"
            fill="var(--accent)"
            stroke="var(--accent)"
            stroke-width="1.5"
            stroke-linejoin="round"
          />
        </svg>
        <span>A project by <a href="https://hackclub.com" class="hc-link">Hack Club</a></span>
      </div>

      <div class="team-tag">
        Built with ♥ by the <strong>{teamName}</strong>
      </div>

      <div class="event-pill">{eventName}</div>
    </div>

    <p class="blurb">
      Hack Club is a 501(c)(3) nonprofit and network of 60k+ technical high schoolers. We believe
      you learn best by building, so we're creating community and providing grants so you can make
      awesome projects. In the past few years, we've
      <a href="https://summer.hackclub.com">partnered with GitHub to run Summer of Making</a>,
      <a href="https://trail.hackclub.com">hosted the world's longest hackathon on land</a>, and
      <a href="https://www.canadahacks.ca">ran Canada's largest high school hackathon</a>.
    </p>
    <p class="blurb shipping">
      At Hack Club, kids aren't just making — they're <em>shipping</em>.
    </p>

    <div class="link-grid">
      <div class="col">
        <h3>Hack Club</h3>
        <ul>
          {#each hackClubLinks as link}
            <li><a href={link.href}>{link.label}</a></li>
          {/each}
        </ul>
      </div>

      <div class="col">
        <h3>{eventName}</h3>
        <ul>
          {#each projectLinks as link}
            <li><a href={link.href}>{link.label}</a></li>
          {/each}
        </ul>
      </div>

      <div class="col">
        <h3>Community</h3>
        <ul>
          {#each communityLinks as link}
            <li><a href={link.href}>{link.label}</a></li>
          {/each}
        </ul>
      </div>
    </div>

    <div class="bottom-bar">
      <span class="made-with">Made with ♥ by teenagers, for teenagers at Hack Club</span>
      <span class="copy">&copy; {new Date().getFullYear()} Hack Club</span>
    </div>
  </div>

  <div class="meander meander--bottom" aria-hidden="true"></div>
</footer>

<style>
  footer {
    background: var(--bg);
    color: var(--text);
    border-top: 2px solid var(--border);
    position: relative;
    font-family:
      system-ui,
      -apple-system,
      sans-serif;
  }

  .inner {
    max-width: 1100px;
    margin: 0 auto;
    padding: 3rem 2rem 2.5rem;
    display: flex;
    flex-direction: column;
    gap: 2rem;
  }

  .attribution {
    display: flex;
    align-items: center;
    gap: 1rem;
    flex-wrap: wrap;
  }

  .badge {
    display: inline-flex;
    align-items: center;
    gap: 0.45rem;
    background: var(--secondary);
    border: 1px solid var(--border);
    border-radius: 999px;
    padding: 0.3rem 0.85rem 0.3rem 0.55rem;
    font-size: 0.875rem;
    font-weight: 600;
    color: var(--text);
    box-shadow: var(--shadow);
  }

  .hc-link {
    color: var(--accent);
    font-weight: 700;
    text-decoration: none;
  }
  .hc-link:hover {
    text-decoration: underline;
  }

  .team-tag {
    font-size: 0.875rem;
    color: var(--text);
    opacity: 0.7;
  }
  .team-tag strong {
    opacity: 1;
    font-weight: 700;
  }

  .event-pill {
    margin-left: auto;
    background: var(--primary);
    color: #fff;
    font-size: 0.72rem;
    font-weight: 700;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    padding: 0.3rem 0.9rem;
    border-radius: 999px;
    box-shadow: var(--shadow);
  }

  .blurb {
    font-size: 0.9rem;
    line-height: 1.7;
    color: var(--text);
    opacity: 0.72;
    max-width: 72ch;
    margin: 0;
  }

  .blurb a {
    color: var(--primary);
    text-decoration: underline;
    text-underline-offset: 2px;
    text-decoration-color: color-mix(in srgb, var(--primary) 35%, transparent);
    transition:
      color 0.18s,
      text-decoration-color 0.18s;
  }
  .blurb a:hover {
    color: var(--accent);
    text-decoration-color: var(--accent);
  }

  .shipping {
    margin-top: -1rem;
  }
  .shipping em {
    font-style: normal;
    color: var(--accent);
    font-weight: 600;
  }

  .link-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 2rem;
    padding-top: 1.75rem;
  }

  @media (max-width: 640px) {
    .link-grid {
      grid-template-columns: 1fr 1fr;
    }
    .col:last-child {
      grid-column: span 2;
    }
  }
  @media (max-width: 400px) {
    .link-grid {
      grid-template-columns: 1fr;
    }
    .col:last-child {
      grid-column: span 1;
    }
  }

  .col h3 {
    margin: 0 0 0.85rem;
    font-size: 0.68rem;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    color: var(--accent);
    font-weight: 700;
    padding-bottom: 0.5rem;
    border-bottom: 1px solid var(--border);
  }

  .col ul {
    list-style: none;
    padding: 0;
    margin: 0;
    display: flex;
    flex-direction: column;
    gap: 0.55rem;
  }

  .col a {
    font-size: 0.875rem;
    color: var(--text);
    opacity: 0.6;
    text-decoration: none;
    transition:
      opacity 0.18s,
      color 0.18s;
    display: inline-block;
  }
  .col a:hover {
    opacity: 1;
    color: var(--primary);
  }

  .bottom-bar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 0.5rem;
    padding-top: 1.5rem;
    border-top: 1px solid var(--border);
    font-size: 0.78rem;
    color: var(--text);
    opacity: 0.45;
  }
</style>
