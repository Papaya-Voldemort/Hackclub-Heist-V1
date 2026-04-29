<script>
</script>

<section id="rsvp">
  <div class="content">
    <div class="text">
      <h1>So why wait?</h1>
      <span>Join us in Athens!</span>
    </div>
    <a href="#rsvp">
      <button class="primary">
        <span class="btn-text">RSVP Now</span>
        <span class="btn-arrow">></span>
      </button>
    </a>
  </div>
</section>

<style>
  section {
    margin-top: 5rem;
    padding: 5rem 1rem;
    display: flex;
    align-items: center;
    justify-content: center;
    flex-direction: column;
    width: 100%;
    background-color: var(--primary);
    position: relative;
    overflow: hidden;
  }

  .content {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 2rem;
    position: relative;
    z-index: 1;
  }

  .text {
    text-align: center;
    display: flex;
    flex-direction: column;
    gap: 0.5rem;
  }

  h1 {
    font-size: clamp(3rem, 8vw, 5.5rem);
    margin: 0;
    font-weight: 800;
    letter-spacing: -0.02em;
    color: var(--dark, #1e2d3d);
    line-height: 1;
  }

  span {
    font-size: 1.2rem;
    color: rgba(30, 45, 61, 0.7);
    letter-spacing: 0.04em;
  }

  .primary {
    font-family: inherit;
    font-size: 1rem;
    font-weight: 700;
    letter-spacing: 0.06em;
    text-transform: uppercase;
    padding: 1rem 2.5rem;
    border-radius: 100px;
    border: none;
    cursor: pointer;
    position: relative;
    display: flex;
    align-items: center;
    gap: 0.6rem;
    overflow: hidden;

    background: #fffef9;
    color: var(--primary, #6b9da8);

    box-shadow:
      0 2px 0 rgba(0,0,0,0.08),
      0 8px 24px rgba(0,0,0,0.12),
      0 0 0 1px rgba(255,255,255,0.6) inset;

    transition: transform 0.2s ease,
                box-shadow 0.2s ease,
                gap 0.2s ease;
  }

  .primary::after {
    content: '';
    position: absolute;
    inset: 0;
    transform: translateX(-100%);
    transition: transform 0.5s ease;
  }

  .primary:hover::after {
    transform: translateX(100%);
  }

  .primary:hover {
    transform: translateY(-3px) scale(1.02);
    gap: 1rem;
    box-shadow:
      0 4px 0 rgba(0,0,0,0.1),
      0 16px 40px rgba(0,0,0,0.16),
      0 0 0 1px rgba(255,255,255,0.6) inset;
  }

  .primary:active {
    transform: translateY(-1px) scale(1.01);
  }

  .btn-arrow {
    display: inline-block;
    transition: transform 0.2s ease;
  }

  .primary:hover .btn-arrow {
    transform: translateX(2px);
  }
</style>