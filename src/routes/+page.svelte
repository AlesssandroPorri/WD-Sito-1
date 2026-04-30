<script>
  import Topbar from '$lib/components/Topbar.svelte';
  import TabNav from '$lib/components/TabNav.svelte';
  import ProjectCard from '$lib/components/ProjectCard.svelte';
  import Footer from '$lib/components/Footer.svelte';
  import { projects } from '$lib/data/projects.js';
</script>

<div class="page-shell">
  <div class="hero-wrapper">
    <Topbar />

    <section class="hero-copy">
      <h1>Design Portfolio</h1>
      <p>Alessandro Porri</p>
    </section>
  </div>

  <main class="content-shell">
    <TabNav />

    <div class="card-grid">
      {#each projects as project}
        <ProjectCard {...project} />
      {/each}
    </div>

    <Footer />
  </main>
</div>

<style>
  .page-shell {
    min-height: 100vh;
    width: 100%;
    background: var(--color-background-primary);
    color: var(--color-content-primary);
  }

  .hero-wrapper,
  .content-shell {
    width: min(100%, 1512px);
    margin: 0 auto;
    padding-left: var(--spacing-10, 80px);
    padding-right: var(--spacing-10, 80px);
  }

  .hero-wrapper {
    padding-top: var(--spacing-6, 32px);
  }

  .hero-copy {
    display: flex;
    flex-direction: column;
    gap: var(--spacing-2, 8px);
    padding-top: var(--spacing-11, 160px);
    padding-bottom: var(--spacing-7, 40px);
    max-width: 893px;
  }

  h1 {
    margin: 0;
    font-family: var(--font-family-1);
    font-size: var(--spacing-9, 72px);
    line-height: 1;
    letter-spacing: 0;
  }

  p {
    margin: 0;
    font-family: var(--font-family-1);
    font-size: var(--spacing-7, 40px);
    line-height: 1;
    color: var(--color-link-hover);
  }

  .content-shell {
    display: flex;
    flex-direction: column;
    gap: var(--spacing-7, 40px);
    padding-top: 0;
    padding-bottom: var(--spacing-11, 160px);
  }

  .card-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: var(--spacing-5, 24px);
  }

  /* Tablet: 768px and below */
  @media (max-width: 768px) {
    .hero-wrapper,
    .content-shell {
      padding-left: var(--spacing-6, 32px);
      padding-right: var(--spacing-6, 32px);
    }

    .hero-wrapper {
      padding-top: var(--spacing-5, 24px);
    }

    .hero-copy {
      padding-top: var(--spacing-10, 80px);
      padding-bottom: var(--spacing-5, 24px);
    }

    h1 {
      font-size: 48px;
    }

    p {
      font-size: 28px;
    }

    .content-shell {
      gap: var(--spacing-5, 24px);
      padding-bottom: var(--spacing-10, 80px);
    }

    .card-grid {
      grid-template-columns: 1fr;
      gap: var(--spacing-5, 24px);
    }
  }

  /* Mobile: 425px and below */
  @media (max-width: 425px) {
    .hero-wrapper,
    .content-shell {
      padding-left: var(--spacing-4, 16px);
      padding-right: var(--spacing-4, 16px);
    }

    .hero-wrapper {
      padding-top: var(--spacing-4, 16px);
    }

    .hero-copy {
      padding-top: var(--spacing-6, 32px);
      padding-bottom: var(--spacing-4, 16px);
      max-width: 100%;
    }

    h1 {
      font-size: 28px;
    }

    p {
      font-size: 18px;
    }

    .content-shell {
      gap: var(--spacing-4, 16px);
      padding-bottom: var(--spacing-6, 32px);
    }

    .card-grid {
      gap: var(--spacing-4, 16px);
    }
  }

  @media (max-width: 980px) {
    .hero-wrapper,
    .content-shell {
      padding-left: var(--spacing-4, 16px);
      padding-right: var(--spacing-4, 16px);
    }

    .card-grid {
      grid-template-columns: 1fr;
    }

    h1 {
      font-size: clamp(2.5rem, 6vw, 4.25rem);
    }

    p {
      font-size: clamp(1.5rem, 3.5vw, 2.25rem);
    }
  }
</style>