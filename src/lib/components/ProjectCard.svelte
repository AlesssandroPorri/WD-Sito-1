<script>
  const { title = '', year = '', image = '', href = '#' } = $props();
</script>

<a class="card" href={href}>
  <div class="media" style="background-image: url('{image}');"></div>
  <div class="meta">
    <div class="text-group">
      <span class="title">{title}</span>
      <span class="year">/ {year}</span>
    </div>
    <span class="arrow" aria-hidden="true">
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
        <path d="M7 17L17 7" />
        <path d="M7 7H17V17" />
      </svg>
    </span>
  </div>
</a>

<style>
  .card {
    display: block;
    width: 100%;
    color: var(--color-content-primary);
    text-decoration: none;
    font-family: var(--font-family-1);
  }

  .media {
    width: 100%;
    aspect-ratio: 664 / 400;
    border-radius: var(--radius-xs, 4px);
    background-color: #111;
    background-position: center;
    background-size: cover;
    background-repeat: no-repeat;
    overflow: hidden;
    transition: transform 0.3s ease, box-shadow 0.3s ease;
  }

  .meta {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: var(--spacing-2, 8px);
    margin-top: var(--spacing-2, 8px);
    font-size: var(--spacing-5, 24px);
  }

  .text-group {
    display: flex;
    gap: var(--spacing-2, 8px);
    align-items: center;
    white-space: nowrap;
  }

  .title {
    color: var(--color-content-primary);
  }

  .year {
    color: var(--color-content-secondary);
  }

  .arrow {
    display: inline-flex;
    width: 24px;
    height: 24px;
    color: var(--color-content-primary);
    flex-shrink: 0;
    opacity: 0;
    transform: translateY(4px);
    transition: opacity 0.3s ease, transform 0.3s ease;
  }

  .arrow svg {
    width: 100%;
    height: 100%;
  }

  @media (pointer: fine) {
    .card:hover .media {
      box-shadow: 0 0 0 var(--spacing-1) var(--color-link-hover);
    }

    .card:hover .arrow {
      opacity: 1;
      transform: translateY(0);
    }
  }

  /* Tablet: 768px and below */
  @media (max-width: 768px) {
    .meta {
      font-size: 18px;
      margin-top: var(--spacing-2, 8px);
    }
  }

  /* Mobile: 425px and below */
  @media (max-width: 425px) {
    .meta {
      font-size: 14px;
      margin-top: var(--spacing-1, 4px);
    }

    .arrow {
      width: 18px;
      height: 18px;
    }
  }
</style>