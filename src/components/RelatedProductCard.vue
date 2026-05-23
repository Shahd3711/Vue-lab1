<template>
  <div class="product-card">
    <!-- Image -->
    <div class="card-image-wrap">
      <img :src="product.image" :alt="product.name" class="card-image" />

      <!-- Discount ribbon — only when discount > 0 -->
      <span v-if="product.discount > 0" class="card-discount-badge">
        -{{ product.discount }}%
      </span>
    </div>

    <!-- Info -->
    <div class="card-body">
      <p class="card-name">{{ product.name }}</p>
      <div class="card-pricing">
        <span class="card-price-final">${{ discountedPrice }}</span>
        <!-- Strikethrough original — only when discount > 0 -->
        <span v-if="product.discount > 0" class="card-price-original">
          ${{ product.price }}
        </span>
      </div>
    </div>
  </div>
</template>

<script>
  export default {
    name: 'RelatedProductCard',
    props: {
      product: {
        type: Object,
        required: true,
      },
    },
    computed: {
      discountedPrice() {
        if (this.product.discount === 0) return this.product.price
        return (this.product.price * (1 - this.product.discount / 100)).toFixed(2)
      },
    },
  }
</script>

<style scoped>
  .product-card {
    border-radius: var(--radius-lg);
    overflow: hidden;
    background: var(--color-white);
    border: 1px solid rgba(232, 160, 176, 0.25);
    box-shadow: var(--shadow-card);
    transition:
      transform var(--transition-base),
      box-shadow var(--transition-base);
  }

  .product-card:hover {
    transform: translateY(-6px);
    box-shadow: var(--shadow-card-hover);
  }

  /* Image */
  .card-image-wrap {
    position: relative;
    height: 160px;
    background: linear-gradient(135deg, #fde8ef, #f3d9e8);
    overflow: hidden;
  }

  .card-image {
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: transform 0.4s ease;
  }

  .product-card:hover .card-image {
    transform: scale(1.06);
  }

  .card-discount-badge {
    position: absolute;
    top: 0.75rem;
    right: 0.75rem;
    padding: 0.15rem 0.6rem;
    border-radius: var(--radius-full);
    font-size: 0.72rem;
    font-weight: 600;
    background: linear-gradient(135deg, var(--color-deep-rose), var(--color-mauve));
    color: var(--color-white);
  }

  /* Body */
  .card-body {
    padding: 1rem 1.1rem 1.2rem;
  }

  .card-name {
    font-family: var(--font-display);
    font-size: 1rem;
    font-weight: 600;
    color: var(--color-text);
    margin-bottom: 0.35rem;
  }

  .card-pricing {
    display: flex;
    align-items: baseline;
    gap: 0.5rem;
  }

  .card-price-final {
    color: var(--color-deep-rose);
    font-weight: 600;
    font-size: 1.05rem;
  }

  .card-price-original {
    font-size: 0.82rem;
    color: var(--color-mauve);
    text-decoration: line-through;
    opacity: 0.7;
  }
</style>
