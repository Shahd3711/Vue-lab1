<template>
  <AppHeader :store-name="storeName" :nav-links="navLinks" />

  <main :class="$style.mainContent">
    <section :class="$style.productSection">
      <div :class="$style.productImageWrap">
        <img :src="product.image" :alt="product.name" :class="$style.productImage" />

        <span
          v-if="product.badge"
          :class="[$style.productBadge, product.badge === 'NEW' && $style.badgePulse]"
          :style="badgeStyle"
        >
          {{ product.badge }}
        </span>

        <div v-if="!product.isAvailable" :class="$style.oosOverlay">
          <span :class="$style.oosLabel">{{ outOfStockLabel }}</span>
        </div>
      </div>

      <div :class="$style.productInfo">
        <h1 :class="$style.productName">{{ product.name }}</h1>

        <div :class="$style.tagList">
          <span v-for="tag in product.tags" :key="tag" :class="$style.tagPill">
            {{ tag }}
          </span>
        </div>

        <p :class="$style.productDescription">{{ product.description }}</p>

        <div :class="$style.pricing">
          <span :class="$style.priceFinal">${{ discountedPrice }}</span>
          <span v-if="product.discount > 0" :class="$style.priceOriginal">${{ product.price }}</span>
          <span v-if="product.discount > 0" :class="$style.discountChip">-{{ product.discount }}% off</span>
        </div>

        <div :class="$style.actions">
          <button :class="$style.btnBuy" :disabled="!product.isAvailable">
            {{ product.isAvailable ? buyLabel : outOfStockLabel }}
          </button>
          <button :class="$style.btnWishlist">{{ wishlistLabel }}</button>
        </div>
      </div>
    </section>

    <div :class="$style.sectionDivider">
      <span :class="$style.dividerText">{{ relatedTitle }}</span>
    </div>

    <section :class="$style.relatedGrid">
      <RelatedProductCard
        v-for="item in relatedProducts"
        :key="item.id"
        :product="item"
      />
    </section>
  </main>

  <AppFooter :text="footerText" />
</template>

<script>
import AppHeader from '@/components/AppHeader.vue'
import AppFooter from '@/components/AppFooter.vue'
import RelatedProductCard from '@/components/RelatedProductCard.vue'

export default {
  name: 'App',
  components: { AppHeader, AppFooter, RelatedProductCard },
  
  data() {
    return {
      storeName: 'Shahooda\'s Shop ᥫ᭡.',
      navLinks: ['Home', 'Shop', 'About', 'Contact'],
      buyLabel: 'Add to Bag 🛍️',
      wishlistLabel: '♡  Wishlist',
      outOfStockLabel: 'Out of Stock',
      relatedTitle: 'You might also love',
      footerText: 'Made with love & good taste',
      
      product: {
        id: 1,
        name: 'Cozy Sneakers',
        description: 'High-quality sneakers that go with everything you wear.',
        image: '/images/cozy-sneakers.jpg',
        badge: 'NEW',
        price: 120,
        discount: 20,
        tags: ['Fashion', 'Casual', 'Sport'],
        isAvailable: true,
      },
      
      relatedProducts: [
        { id: 2, name: 'Running Shoes', price: 90, discount: 10, image: '/images/running-shoes.jpg' },
        { id: 3, name: 'Casual Boots', price: 150, discount: 0, image: '/images/casual-boots.jpg' },
        { id: 4, name: 'Flip Flops', price: 30, discount: 50, image: '/images/flip-flops.jpg' },
      ],
    }
  },
  
  computed: {
    discountedPrice() {
      if (this.product.discount === 0) return this.product.price
      return (this.product.price * (1 - this.product.discount / 100)).toFixed(2)
    },
    badgeStyle() {
      return {
        background: this.product.badge === 'SALE'
          ? 'linear-gradient(135deg,#e8a0b0,#c96b85)'
          : 'linear-gradient(135deg,#c96b85,#b5839a)',
      }
    }
  },
}
</script>

<style module>
/* Import all styles from external file */
@import './App.module.css';
</style>