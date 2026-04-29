<script>
  let { title, content, url, value, bg } = $props()
</script>

<div class="card" style="background: {bg}">
  <div class="badge">{value}</div>

  <div class="image-wrapper">
    <img src={url} alt={title} loading="lazy" />
  </div>

  <div class="info">
    <h3>{title}</h3>
    <p>{content}</p>
  </div>
</div>

<style>
  .card {
    position: relative;
    border-radius: 20px;
    padding: 2rem;
    height: 100%;
    /* TODO FIX TEXT ALIGMENT GOING OUT OF THE CARD */
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    transition: transform 0.2s ease, box-shadow 0.2s ease;
    overflow: hidden;
  }

  .card:hover {
    transform: translateY(-6px);
    box-shadow: 0 20px 40px rgba(0, 0, 0, 0.15);
  }

  .badge {
    position: absolute;
    top: 1rem;
    right: 1rem;
    background: rgba(255, 255, 255, 0.9);
    font-size: 0.8rem;
    font-weight: 700;
    padding: 0.3rem 0.7rem;
    border-radius: 999px;
    z-index: 3;
  }

  .image-wrapper {
    flex: 1;
    min-height: 100px;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  img {
    max-width: 100%;
    max-height: 100%;
    object-fit: contain;
    filter: drop-shadow(0 8px 16px rgba(0, 0, 0, 0.15));
    transition: transform 0.3s ease;
  }

  .card:hover img {
    transform: scale(1.05);
  }

  .info h3 {
    margin: 0;
    font-size: 1.2rem;
  }

  .info p {
    margin: 0.25rem 0;
    font-size: 0.9rem;
    color: var(--text-muted);
  }
</style>