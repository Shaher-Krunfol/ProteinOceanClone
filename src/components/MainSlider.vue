<script setup lang="ts">
import { ref, computed } from 'vue';

interface Review {
  id: number;
  rating: number;
  date: string;
  title: string;
  comment: string;
  author: string;
  productName: string;
  productImg: string;
}

const reviews = ref<Review[]>([
  {
    id: 1,
    rating: 5,
    date: '21/11/25',
    title: 'Enerji deposu',
    comment: 'Sabahları uyanmakta zorlanıyordum, kullanmaya başladığımdan beri kendimi çok daha zinde hissediyorum. Tadı da gayet başarılı.',
    author: 'Batuhan A.',
    productName: 'GREENS & SUPERFOODS',
    productImg: '/greens.png'
  },
  {
    id: 2,
    rating: 5,
    date: '20/11/25',
    title: 'Performans artışı',
    comment: 'Kullandığımda çok garip hissediyorum ama performansımı ciddi derecede arttırıyor. Antrenman öncesi vazgeçilmezim.',
    author: 'RÜZGAR D.',
    productName: 'PRE-WORKOUT SUPREME',
    productImg: '/preworkout.png' 
  },

  {
    id: 3,
    rating: 5,
    date: '20/11/25',
    title: 'Etkili Detox',
    comment: 'Ödem atmak için birebir. Düzenli kullanımda farkı hemen hissediyorsunuz. İçimi de oldukça rahat.',
    author: 'Selin K.',
    productName: 'GREEN DETOX+',
    productImg: '/detox.png' 
  },
  {
    id: 4,
    rating: 5,
    date: '21/11/25',
    title: 'Mükemmel karışım',
    comment: 'Ben monohidrat 1 kg ile 500 Gr Creapure karıştırdım. Kreatin, spor yapılmasa bile kullanılması gereken çok önemli bir destek.',
    author: 'Av.Arb.Güçlü Ş.',
    productName: 'CREATINE',
    productImg: '/creatine.png'
  },
  {
    id: 5,
    rating: 5,
    date: '19/11/25',
    title: 'Günlük Destek',
    comment: 'Beslenmeme ek olarak alıyorum, bağışıklık sistemim için harika bir destek. Fiyat performans ürünü.',
    author: 'Elif B.',
    productName: 'MULTIVITAMIN',
    productImg: '/multivitamin.png' 
  }
]);

const currentIndex = ref(0);
const itemsPerView = 3; // 

const maxIndex = computed(() => Math.max(0, reviews.value.length - itemsPerView));
const isAtStart = computed(() => currentIndex.value === 0);
const isAtEnd = computed(() => currentIndex.value >= maxIndex.value);

const nextSlide = () => {
  if (!isAtEnd.value) currentIndex.value++;
};

const prevSlide = () => {
  if (!isAtStart.value) currentIndex.value--;
};

</script>

<template>
  <div class="slider-container container">
    
    <div class="slider-header">
      <h2 class="section-title">GERÇEK MÜŞTERİ YORUMLARI</h2>
      
      <div class="header-actions">
        <div class="total-rating">
          <span class="stars">★★★★★</span>
          <span class="count">389290 Yorum</span>
        </div>
        
        <div class="nav-arrows">
          <button class="nav-btn" :disabled="isAtStart" @click="prevSlide">
            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="15 18 9 12 15 6"></polyline></svg>
          </button>
          <button class="nav-btn" :disabled="isAtEnd" @click="nextSlide">
            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="9 18 15 12 9 6"></polyline></svg>
          </button>
        </div>
      </div>
    </div>

    <div class="slider-window">
      <div 
        class="slider-track" 
        :style="{ transform: `translateX(-${currentIndex * (100 / itemsPerView)}%)` }"
      >
        <div 
          class="review-card-wrapper" 
          v-for="review in reviews" 
          :key="review.id"
          :style="{ width: `${100 / itemsPerView}%` }"
        >
          <div class="review-card">
            <div class="review-meta">
              <span class="card-stars">
                <span v-for="n in review.rating" :key="n">★</span>
              </span>
              <span class="review-date">{{ review.date }}</span>
            </div>

            <h3 class="review-title">{{ review.title }}</h3>

            <div class="review-body">
              <div class="product-info">
                <div class="img-box">
                  <img :src="review.productImg" :alt="review.productName" />
                </div>
                <span class="prod-name">{{ review.productName }}</span>
              </div>

              <div class="comment-content">
                <p class="comment-text">{{ review.comment }}</p>
                
                <div class="read-more" v-if="review.comment.length > 100">
                  <a href="#">Daha Fazla Oku</a>
                </div>
                
                <p class="author-name">{{ review.author }}</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

  </div>
</template>

<style scoped>
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 40px 20px;
  font-family: 'Inter', sans-serif;
}

/* --- Header --- */
.slider-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  border-bottom: 1px solid #eee;
  padding-bottom: 15px;
}

.section-title {
  font-size: 20px;
  font-weight: 800;
  color: #333;
  text-transform: uppercase;
  margin: 0;
}

.header-actions {
  display: flex;
  align-items: center;
  gap: 20px;
}

.total-rating {
  display: flex;
  align-items: center;
  gap: 8px;
}
.total-rating .stars { color: #ffc107; font-size: 18px; letter-spacing: 1px; }
.total-rating .count { font-size: 14px; font-weight: 700; color: #555; text-decoration: underline; }

.nav-arrows { display: flex; gap: 10px; }
.nav-btn {
  background: none;
  border: none;
  cursor: pointer;
  padding: 5px;
  color: #333;
}
.nav-btn:disabled { color: #ccc; cursor: default; }

/* --- Slider --- */
.slider-window {
  overflow: hidden;
  width: 100%;
}

.slider-track {
  display: flex;
  transition: transform 0.4s ease-in-out;
}

.review-card-wrapper {
  flex-shrink: 0;
  padding: 0 15px; 
  box-sizing: border-box;
}

.review-card {
  background: white;
  height: 100%;
}

/* Card Content */
.review-meta {
  display: flex;
  align-items: center;
  gap: 15px;
  margin-bottom: 8px;
}

.card-stars { color: #ffc107; font-size: 18px; }
.review-date { font-size: 12px; color: #999; font-style: italic; }

.review-title {
  font-size: 16px;
  font-weight: 800;
  color: #333;
  margin: 0 0 15px 0;
}

.review-body {
  display: flex;
  gap: 15px;
  align-items: flex-start;
}

/* Product Column (Left) */
.product-info {
  width: 80px;
  flex-shrink: 0;
  display: flex;
  flex-direction: column;
}

.img-box {
  border: 1px solid #eee;
  border-radius: 4px;
  padding: 5px;
  margin-bottom: 5px;
  height: 80px;
  display: flex;
  align-items: center;
  justify-content: center;
}
.img-box img { max-width: 100%; max-height: 100%; object-fit: contain; }

.prod-name {
  font-size: 9px;
  color: #999;
  text-transform: uppercase;
  line-height: 1.2;
}

/* Comment Column (Right) */
.comment-content { flex: 1; }

.comment-text {
  font-size: 13px;
  color: #555;
  line-height: 1.4;
  margin: 0 0 10px 0;
  font-style: italic;
}

.read-more a {
  font-size: 12px;
  color: #310088;
  text-decoration: none;
  font-weight: 600;
}

.author-name {
  font-size: 13px;
  font-weight: 700;
  color: #444;
  margin-top: 8px;
}
</style>