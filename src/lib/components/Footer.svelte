<script>
  const { className = '' } = $props();
</script>

<footer class={className}>
  <div class="content">
    <span class="brand">POLITECNICO MILANO</span>
    <span class="dot">•</span>
    <span class="year">1863</span>
  </div>
</footer>

<style>
  footer {
    width: 100%;
    padding: var(--spacing-5, 24px) 0;
    background: var(--color-background-secondary);
  }

  .content {
    max-width: 1512px;
    margin: 0 auto;
    display: flex;
    justify-content: center;
    align-items: center;
    gap: var(--spacing-3, 12px);
    color: var(--color-content-primary);
    font-family: var(--font-family-1);
    font-size: var(--spacing-3, 12px);
    letter-spacing: var(--spacing-1, 4px);
    text-transform: uppercase;
  }

  .dot {
    color: var(--color-content-secondary);
  }

  /* Tablet: 768px and below */
  @media (max-width: 768px) {
    .content {
      gap: var(--spacing-2, 8px);
      font-size: 12px;
    }
  }

  /* Mobile: 425px and below */
  @media (max-width: 425px) {
    footer {
      padding: var(--spacing-4, 16px) 0;
    }

    .content {
      gap: var(--spacing-1, 4px);
      font-size: 10px;
    }
  }
</style>