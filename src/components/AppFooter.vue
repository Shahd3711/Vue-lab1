<template>
  <footer class="site-footer">
    <p class="footer-text">{{ text }} 🌸</p>
  </footer>
</template>

<script>
  export default {
    name: 'AppFooter',
    props: {
      text: {
        type: String,
        required: true,
      },
    },
  }
</script>

<style scoped>
  .site-footer {
    margin-top: 5rem;
    padding: 2rem;
    text-align: center;
    background: linear-gradient(90deg, var(--color-blush), var(--color-cream), #e8c8d8);
    border-top: 1px solid rgba(232, 160, 176, 0.3);
  }

  .footer-text {
    font-family: var(--font-display);
    font-style: italic;
    color: var(--color-mauve);
    font-size: 0.95rem;
  }
</style>
