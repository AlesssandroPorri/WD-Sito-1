<script>
  const { className = '' } = $props();
</script>

<nav class={className}>
  <div class="brand">A—P</div>
  <div class="links">
    <a href="#about">About</a>
    <a href="https://twitter.com/aleporri_" target="_blank" rel="noreferrer">@aleporri_</a>
  </div>
</nav>

<style>
  nav {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: var(--spacing-6, 32px);
    width: 100%;
    color: var(--color-content-primary);
    font-family: var(--font-family-1);
  }

  .brand,
  .links a {
    font-size: var(--unit-24, 24px);
    font-weight: 500;
    line-height: 1;
    letter-spacing: 0;
  }

  .links {
    display: flex;
    gap: var(--spacing-6, 32px);
    align-items: center;
  }

  .links a {
    color: var(--color-link-default);
    text-decoration: none;
    white-space: nowrap;
  }

  .links a:hover {
    color: var(--color-link-hover);
  }
</style>