<script setup lang="ts">
import { ref } from 'vue';

interface Product {
  id: number;
  name: string;
  description: string;
  reviews: number;
  price: number;
  image: string;
}

const products = ref<Product[]>([
  {
    id: 1,
    name: 'WRIST WRAPS',
    description: 'AĞIRLIK BİLEKLİĞİ',
    reviews: 1975,
    price: 299,
    image: '/wrist-wraps.png'
  },
  {
    id: 2,
    name: 'TERMAL KORSE',
    description: 'ÖZEL TASARIM - RAHAT VE ETKİLİ',
    reviews: 1060,
    price: 999,
    image: '/termal-korse.png'
  },
  {
    id: 3,
    name: 'PROTEIN BAR',
    description: '20G PROTEIN, ŞEKER İLAVESİZ',
    reviews: 2209,
    price: 549,
    image: '/protein-bar.png'
  },
  {
    id: 4,
    name: 'CREAM OF RICE',
    description: 'EN LEZZETLİ PİRİNÇ KREMASI',
    reviews: 9902,
    price: 329,
    image: '/cream-of-rice.png'
  },
  {
    id: 5,
    name: 'GREENS & SUPERFOODS',
    description: '21 SÜPERGIDA BİR ARADA',
    reviews: 1308,
    price: 399,
    image: '/greens.png'
  },
  {
    id: 6,
    name: 'WHEY ISOLATE',
    description: '%90 PROTEİNLİ EN SAF WHEY',
    reviews: 1623,
    price: 1399,
    image: '/whey-isolate.png'
  }
]);
</script>

<template>
  <div class="recent-products container">
    <h2 class="section-title">SON GÖRÜNTÜLENEN ÜRÜNLER</h2>
    
    <div class="product-grid">
      <div v-for="product in products" :key="product.id" class="product-card">
        <div class="image-container">
          <img :src="product.image" :alt="product.name" />
        </div>

        <div class="product-info">
          <h3 class="product-name">{{ product.name }}</h3>
          <p class="product-desc">{{ product.description }}</p>
          
          <div class="rating-row">
            <div class="stars">★★★★★</div>
            <span class="review-count">{{ product.reviews }} Yorum</span>
          </div>

          <div class="product-price">{{ product.price }} TL</div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.container {
  max-width: 1400px; 
  margin: 0 auto;
  padding: 40px 20px;
  font-family: 'Inter', sans-serif;
  background-color: white;
}

.section-title {
  text-align: center;
  font-size: 24px;
  font-weight: 800; 
  color: #000;
  margin-bottom: 40px;
  text-transform: uppercase;
  letter-spacing: -0.5px;
}

.product-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 20px;
}

@media (min-width: 768px) {
  .product-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

@media (min-width: 1200px) {
  .product-grid {
    grid-template-columns: repeat(6, 1fr);
  }
}

.product-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  cursor: pointer;
  transition: transform 0.2s;
}

.product-card:hover {
  transform: translateY(-5px);
}

.image-container {
  width: 100%;
  height: 180px;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 15px;
}

.image-container img {
  max-width: 100%;
  max-height: 100%;
  object-fit: contain;
}

.product-info {
  width: 100%;
}

.product-name {
  font-size: 16px;
  font-weight: 900;
  color: #000;
  margin: 0 0 5px 0;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.product-desc {
  font-size: 11px;
  color: #888;
  margin: 0 0 12px 0;
  text-transform: uppercase;
  font-weight: 500;
  line-height: 1.3;
  height: 30px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.rating-row {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  margin-bottom: 10px;
}

.stars {
  color: #ffc107; 
  font-size: 14px;
  letter-spacing: 1px;
}

.review-count {
  font-size: 12px;
  font-weight: 600;
  color: #000;
}

.product-price {
  font-size: 20px;
  font-weight: 800;
  color: #000;
}
</style>