<script>
  const { className = '', active = 'Music' } = $props();
</script>

<div class={className}>
  <button class="pill {active === 'Music' ? 'active' : ''}" type="button">Music</button>
  <button class="pill {active === 'Gaming' ? 'active' : ''}" type="button">Gaming</button>
</div>

<style>
  div {
    display: flex;
    gap: var(--spacing-5, 24px);
    align-items: center;
  }

  .pill {
    border: none;
    padding: var(--spacing-2, 8px) var(--spacing-4, 16px);
    border-radius: var(--radius-full, 999px);
    background: transparent;
    color: var(--color-content-primary);
    font-family: var(--font-family-1);
    font-weight: 500;
    font-size: var(--spacing-5, 24px);
    cursor: pointer;
    transition: background-color 180ms ease, color 180ms ease;
  }

  .pill.active {
    background: var(--color-filter-background-selected);
    color: var(--color-filter-content-selected);
  }

  .pill:hover {
    color: var(--color-link-hover);
  }
</style>