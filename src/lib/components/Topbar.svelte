<script>
  const { className = '' } = $props();

  function toggleTheme() {
    const html = document.documentElement;
    const currentTheme = html.getAttribute('data-theme');
    const newTheme = currentTheme === 'light' ? 'dark' : 'light';
    html.setAttribute('data-theme', newTheme);
    localStorage.setItem('theme', newTheme);
  }
</script>

<nav class={className}>
  <button class="brand" onclick={toggleTheme} type="button">A—P</button>
  <div class="links">
    <a href="#about">About</a>
    <a href="https://instagram.com/aleporri_" target="_blank" rel="noreferrer">@aleporri_</a>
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

  .brand {
    border: none;
    background: transparent;
    color: var(--color-content-primary);
    cursor: pointer;
    padding: 0;
    transition: color 0.3s ease, transform 0.3s ease;
  }

  .brand:hover {
    color: var(--color-link-hover);
    transform: scale(1.05);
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
    transition: color 0.3s ease, background-color 0.3s ease;
  }

  .links a:hover {
    color: var(--color-link-hover);
  }

  /* Tablet: 768px and below */
  @media (max-width: 768px) {
    nav {
      gap: var(--spacing-4, 16px);
    }

    .brand,
    .links a {
      font-size: 18px;
    }

    .links {
      gap: var(--spacing-4, 16px);
    }
  }

  /* Mobile: 425px and below */
  @media (max-width: 425px) {
    nav {
      flex-direction: column;
      align-items: flex-start;
      gap: var(--spacing-4, 16px);
    }

    .brand,
    .links a {
      font-size: 14px;
    }

    .links {
      gap: var(--spacing-2, 8px);
      flex-wrap: wrap;
    }
  }
</style>