<script lang="ts">
  let {
    title = 'Default Title',
    content = 'Default Content',
    width = '100%',
    maxWidth = '360px',
    bg = 'white',
  }: {
    title?: string
    content?: string
    width?: string
    maxWidth?: string
    bg?: string
  } = $props()
</script>

<div class="container">
  <div class="card" style:width={maxWidth}; style:max-width={maxWidth}; style:background={bg};>
    <h2>{title}</h2>
    <p>{content}</p>
  </div>
</div>

<style>
  .container {
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .card {
    position: relative;
    display: flex;
    min-height: 180px;
    flex-direction: column;
    gap: 0.4rem;
    padding: 1.25rem 1.5rem;
    border: 1px solid #e2e8f0;
    border-radius: 10px;
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.06);
    transition:
      box-shadow 0.2s ease,
      border-color 0.2s ease,
      opacity 0.4s ease,
      transform 0.4s ease;
    box-sizing: border-box;
    flex: 1 1 300px;
    text-align: center;
    cursor: pointer;
  }

  .card:hover {
    opacity: 0.85;
    transform: translateY(-2px);
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  }

  p {
    flex: 1;
    margin: 0;
    color: black;
  }

  h2 {
    color: black;
    margin-top: 0;
    margin-bottom: 0.5rem;
  }

  @media (max-width: 640px) {
    .card {
      padding: 1rem;
      min-height: 80px;
    }

    h2 {
      font-size: 1.1rem;
    }
  }
</style>
