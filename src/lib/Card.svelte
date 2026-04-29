<script lang="ts">
  let {
    title = 'Default Title',
    content = 'Default Content',
    isActive = false,
    width = 'auto',
    maxWidth = '360px',
    onclick,
  }: {
    title?: string
    content?: string
    isActive?: boolean
    width?: string
    maxWidth?: string
    onclick?: () => void
  } = $props()

  const clickable = $derived(typeof onclick === 'function')
</script>

<div
  class="card"
  class:active={isActive}
  class:clickable
  style:width
  style:max-width={maxWidth}
  role={clickable ? 'button' : undefined}
  tabindex={clickable ? 0 : undefined}
  onclick={clickable ? onclick : undefined}
  onkeydown={clickable ? (e) => e.key === 'Enter' && onclick?.() : undefined}
>
  <h2 class="title">{title}</h2>
  <p class="content">{content}</p>
</div>

<style>
  .card {
    display: inline-flex;
    flex-direction: column;
    gap: 0.4rem;
    padding: 1.25rem 1.5rem;
    border: 1px solid #e2e8f0;
    border-radius: 10px;
    background: var(--surface);
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.06);
    transition: box-shadow 0.2s ease, border-color 0.2s ease, transform 0.15s ease;
    box-sizing: border-box;
    margin: 1rem;
  }

  .card.active {
    border-color: #3b82f6;
    box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.15);
  }

  .card.clickable {
    cursor: pointer;
    user-select: none;
  }

  .card:hover {
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
    transform: translateY(-1px);
  }

  .card.clickable:active {
    transform: translateY(0);
    box-shadow: 0 1px 3px rgba(0, 0, 0, 0.06);
  }

  .title {
    margin: 0;
    font-size: 1.2rem;
    font-weight: 600;
    color: var(--primary);
    line-height: 1.3;
  }

  .content {
    margin: 0;
    font-size: 0.875rem;
    color: #64748b;
    line-height: 1.55;
  }
</style>