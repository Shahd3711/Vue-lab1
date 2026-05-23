<template>
  <header class="site-header">
    <div class="header-inner">
      <div class="brand">
        <span class="brand-icon">🌸</span>
        <span class="brand-name">{{ storeName }}</span>
      </div>
      <nav class="nav">
        <a v-for="link in navLinks" :key="link" href="#" class="nav-link">
          {{ link }}
        </a>
      </nav>
    </div>
  </header>
</template>

<script>
  export default {
    name: 'AppHeader',
    props: {
      storeName: {
        type: String,
        required: true,
      },
      navLinks: {
        type: Array,
        required: true,
      },
    },
  }
</script>

<style scoped>
  .site-header {
    background: linear-gradient(90deg, var(--color-blush) 0%, var(--color-cream) 60%, #e8c8d8 100%);
    border-bottom: 1px solid rgba(232, 160, 176, 0.3);
    padding: 1rem 2rem;
  }

  .header-inner {
    max-width: 960px;
    margin: 0 auto;
    display: flex;
    align-items: center;
    justify-content: space-between;
  }

  .brand {
    display: flex;
    align-items: center;
    gap: 0.5rem;
  }

  .brand-icon {
    font-size: 1.5rem;
  }

  .brand-name {
    font-family: var(--font-display);
    font-size: 1.4rem;
    font-weight: 700;
    color: var(--color-plum);
    letter-spacing: 0.02em;
  }

  .nav {
    display: flex;
    gap: 1.5rem;
  }

  .nav-link {
    font-size: 0.9rem;
    font-weight: 500;
    color: var(--color-mauve);
    transition: color var(--transition-base);
  }

  .nav-link:hover {
    color: var(--color-deep-rose);
  }
</style>
