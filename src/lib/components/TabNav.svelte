<script>
  const { className = '' } = $props();
  let selected = $state('Music');

  /** @param {string} value */
  function toggleTab(value) {
    selected = selected === value ? '' : value;
  }
</script>

<div class={className}>
  <button class="pill {selected === 'Music' ? 'active' : ''}" onclick={() => toggleTab('Music')} type="button">Music</button>
  <button class="pill {selected === 'Gaming' ? 'active' : ''}" onclick={() => toggleTab('Gaming')} type="button">Gaming</button>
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
    transition: color 0.3s ease, background-color 0.3s ease;
  }

  .pill.active {
    background: var(--color-filter-background-selected);
    color: var(--color-filter-content-selected);
  }

  .pill:hover {
    color: var(--color-content-primary);
    background: var(--color-filter-background-hover);
  }

  /* Tablet: 768px and below */
  @media (max-width: 768px) {
    div {
      gap: var(--spacing-4, 16px);
    }

    .pill {
      padding: var(--spacing-2, 8px) var(--spacing-4, 16px);
      font-size: 18px;
    }
  }

  /* Mobile: 425px and below */
  @media (max-width: 425px) {
    div {
      gap: var(--spacing-2, 8px);
    }

    .pill {
      padding: var(--spacing-1, 4px) var(--spacing-2, 8px);
      font-size: 14px;
    }
  }
</style>