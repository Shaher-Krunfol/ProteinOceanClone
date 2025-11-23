<script setup lang="ts">
import { ref, computed } from 'vue';

interface CartItem {
  id: string;
  name: string;
  variant: string;
  size: string;
  price: number;
  quantity: number;
  img: string;
}

interface BestsellerItem {
  id: number;
  name: string;
  variant: string;
  size: string;
  price: number;
  img: string;
}

const freeShippingLimit = 150;
const giftLimit = 1500;
const isBestsellersOpen = ref(false);

const cartItems = ref<CartItem[]>([
  {
    id: '1',
    name: 'WHEY PROTEIN',
    variant: 'Birthday Cake',
    size: '400g',
    price: 799,
    quantity: 1,
    img: '/ProductPics/birthday-400g.png' 
  },
  {
    id: '2',
    name: 'WHEY PROTEIN',
    variant: 'Çikolata',
    size: '1.6kg',
    price: 2299,
    quantity: 1,
    img: '/ProductPics/cikolata-1.6kg.png'
  }
]);

const bestsellers = ref<BestsellerItem[]>([
  { 
    id: 101, 
    name: 'WHEY PROTEIN', 
    variant: 'Çikolata', 
    size: '400g', 
    price: 799, 
    img: '/ProductPics/cikolata-400g.png' 
  },
  { 
    id: 102, 
    name: 'WHEY PROTEIN', 
    variant: 'Birthday Cake', 
    size: '1.6kg', 
    price: 2299, 
    img: '/ProductPics/birthday-1.6kg.png' 
  },
  { 
    id: 103, 
    name: 'WHEY PROTEIN', 
    variant: 'Çikolata', 
    size: 'Paket (2x1.6kg)', 
    price: 3999, 
    img: '/ProductPics/cikolata-pack.png' 
  },
]);

const cartTotal = computed(() => {
  return cartItems.value.reduce((total, item) => total + (item.price * item.quantity), 0);
});

const remainingForGift = computed(() => {
  const remaining = giftLimit - cartTotal.value;
  return remaining > 0 ? remaining : 0;
});

const progressPercentage = computed(() => {
  const pct = (cartTotal.value / giftLimit) * 100;
  return pct > 100 ? 100 : pct;
});

const increaseQty = (item: CartItem) => item.quantity++;
const decreaseQty = (item: CartItem) => {
  if (item.quantity > 1) item.quantity--;
};
const removeItem = (id: string) => {
  cartItems.value = cartItems.value.filter(i => i.id !== id);
};
const toggleBestsellers = () => {
  isBestsellersOpen.value = !isBestsellersOpen.value;
};

const addToCart = (product: BestsellerItem) => {
  const existingItem = cartItems.value.find(
    item => item.name === product.name && item.variant === product.variant && item.size === product.size
  );

  if (existingItem) {
    existingItem.quantity++;
  } else {
    cartItems.value.push({
      id: Date.now().toString(), 
      name: product.name,
      variant: product.variant,
      size: product.size,
      price: product.price,
      quantity: 1,
      img: product.img
    });
  }
};
</script>

<template>
  <div class="cart-container">
    
    <h1 class="cart-title">SEPETİM ({{ cartItems.length }})</h1>

    <div class="progress-wrapper">
      <div class="progress-info">
        Hediye seçimi için <span class="highlight">{{ remainingForGift.toFixed(2) }} TL kaldı!</span> (Paketler Hariç)
      </div>

      <div class="progress-track-container">
        <div class="progress-track">
          <div class="progress-fill" :style="{ width: progressPercentage + '%' }"></div>
        </div>

        <div class="marker truck-marker" style="left: 10%;">
          <span class="marker-label top">150 TL</span>
          <div class="icon-circle truck" :class="{ active: cartTotal >= freeShippingLimit }">
            <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="1" y="3" width="15" height="13"></rect><polygon points="16 8 20 8 23 11 23 16 16 16 16 8"></polygon><circle cx="5.5" cy="18.5" r="2.5"></circle><circle cx="18.5" cy="18.5" r="2.5"></circle></svg>
          </div>
          <span class="marker-label bottom">Ücretsiz Kargo</span>
        </div>

        <div class="marker gift-marker" style="right: 0;">
          <span class="marker-label top">1500TL</span>
          <div class="icon-circle gift" :class="{ active: cartTotal >= giftLimit }">
            <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 12 20 22 4 22 4 12"></polyline><rect x="2" y="7" width="20" height="5"></rect><line x1="12" y1="22" x2="12" y2="7"></line><path d="M12 7H7.5a2.5 2.5 0 0 1 0-5C11 2 12 7 12 7z"></path><path d="M12 7h4.5a2.5 2.5 0 0 0 0-5C13 2 12 7 12 7z"></path></svg>
          </div>
          <span class="marker-label bottom">Hediyenizi Seçiniz</span>
        </div>
      </div>
    </div>

    <div class="cart-items">
      <div v-for="item in cartItems" :key="item.id" class="cart-item-card">
        <div class="item-img">
          <img :src="item.img" :alt="item.name" />
        </div>
        
        <div class="item-content">
          <div class="item-header">
            <h3 class="item-name">{{ item.name }}</h3>
            <span class="item-price">{{ item.price }} TL</span>
          </div>
          
          <div class="item-variants">
            <p>{{ item.variant }}</p>
            <p>{{ item.size }}</p>
          </div>

          <div class="item-controls">
            <div class="qty-wrapper">
              <button class="qty-btn trash" @click="removeItem(item.id)" v-if="item.quantity === 1">
                <svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="#333" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="3 6 5 6 21 6"></polyline><path d="M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6m3 0V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2"></path></svg>
              </button>
              <button class="qty-btn minus" @click="decreaseQty(item)" v-else>-</button>
              
              <span class="qty-val">{{ item.quantity }}</span>
              
              <button class="qty-btn plus" @click="increaseQty(item)">+</button>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="bestsellers-wrapper">
      <div class="bestsellers-toggle" @click="toggleBestsellers">
        <span>EN ÇOK SATANLAR</span>
        <svg 
          :class="{ rotated: isBestsellersOpen }"
          xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="none" stroke="#000" stroke-width="2" viewBox="0 0 24 24"
        >
          <polyline points="6 9 12 15 18 9"></polyline>
        </svg>
      </div>
      
      <div class="bestsellers-content" v-if="isBestsellersOpen">
        <div class="bs-item" v-for="prod in bestsellers" :key="prod.id">
          <img :src="prod.img" :alt="prod.name" class="bs-img" />
          <div class="bs-info">
            <div class="bs-name">{{ prod.name }} - {{ prod.variant }}</div>
            <div class="bs-size">{{ prod.size }}</div>
            <div class="bs-price">{{ prod.price }} TL</div>
          </div>
          <button class="bs-add" @click="addToCart(prod)">+</button>
        </div>
      </div>
    </div>

    <div class="cart-footer">
      <div class="summary-row">
        <a href="#" class="promo-link">Promosyon Kodu Kullan</a>
        <div class="total-price">TOPLAM {{ cartTotal }} TL</div>
      </div>
      
      <button class="checkout-btn">
        DEVAM ET 
        <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="white" viewBox="0 0 24 24"><path d="M5 12h14M12 5l7 7-7 7" stroke="white" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/></svg>
      </button>
    </div>

  </div>
</template>

<style scoped>
.cart-container {
  max-width: 500px;
  margin: 0 auto;
  font-family: 'Inter', sans-serif;
  background: #f9f9f9;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  color: #000;
}

.cart-title {
  text-align: center;
  font-size: 18px;
  font-weight: 800;
  padding: 20px 0;
  background: white;
  margin: 0;
  color: #000;
}

.progress-wrapper {
  background: white;
  padding: 20px 20px 50px 20px; 
  margin-bottom: 10px;
}

.progress-info {
  text-align: center;
  font-size: 13px;
  color: #333;
  margin-bottom: 35px; 
}
.highlight { color: #310088; font-weight: 700; }

.progress-track-container { position: relative; height: 6px; margin: 0 10px; }
.progress-track { background: #eee; height: 6px; border-radius: 3px; width: 100%; position: relative; }
.progress-fill { background: #310088; height: 100%; border-radius: 3px; transition: width 0.3s; }

.marker { position: absolute; top: 50%; transform: translate(-50%, -50%); display: flex; flex-direction: column; align-items: center; text-align: center; }
.icon-circle { width: 24px; height: 24px; border-radius: 50%; background: white; border: 1px solid #ddd; display: flex; align-items: center; justify-content: center; color: #333; z-index: 2; }
.icon-circle.active { background: #310088; border-color: #310088; color: white; }
.marker-label { position: absolute; font-size: 10px; font-weight: 700; color: #000; white-space: nowrap; }
.marker-label.top { top: -25px; }
.marker-label.bottom { top: 25px; font-weight: 600; }

.cart-items { background: white; padding: 0 20px; }
.cart-item-card { display: flex; padding: 20px 0; border-bottom: 1px solid #f0f0f0; gap: 15px; }
.item-img { width: 70px; height: 70px; flex-shrink: 0; }
.item-img img { width: 100%; height: 100%; object-fit: contain; }
.item-content { flex: 1; }
.item-header { display: flex; justify-content: space-between; align-items: flex-start; margin-bottom: 5px; }
.item-name { font-size: 14px; font-weight: 800; margin: 0; color: #000; text-transform: uppercase; }
.item-price { font-size: 14px; font-weight: 800; color: #000; }
.item-variants p { margin: 0; font-size: 12px; color: #000; font-weight: 600; line-height: 1.4; }
.item-controls { display: flex; justify-content: flex-end; margin-top: 10px; }
.qty-wrapper { display: flex; align-items: center; border: 1px solid #eee; border-radius: 4px; background: white; height: 32px; }
.qty-btn { width: 32px; height: 100%; border: none; background: none; cursor: pointer; display: flex; align-items: center; justify-content: center; font-size: 16px; color: #000; }
.qty-btn.trash { color: #333; }
.qty-btn:hover { background-color: #f9f9f9; }
.qty-val { width: 30px; text-align: center; font-size: 14px; font-weight: 600; color: #000; }

.bestsellers-wrapper { background: white; margin-top: 10px; }
.bestsellers-toggle { padding: 15px 20px; font-size: 14px; font-weight: 800; display: flex; align-items: center; gap: 10px; cursor: pointer; color: #000; border-bottom: 1px solid #f0f0f0; }
.bestsellers-toggle svg { transition: transform 0.3s; }
.bestsellers-toggle svg.rotated { transform: rotate(180deg); }
.bestsellers-content { padding: 0 20px 20px 20px; background: #fdfdfd; }
.bs-item { display: flex; align-items: center; gap: 15px; padding: 10px 0; border-bottom: 1px solid #eee; }
.bs-img { width: 50px; height: 50px; object-fit: contain; background: white; border: 1px solid #eee; border-radius: 4px; }
.bs-info { flex: 1; }
.bs-name { font-size: 13px; font-weight: 700; color: #000; margin-bottom: 2px; }
.bs-size { font-size: 11px; color: #666; margin-bottom: 4px; }
.bs-price { font-size: 13px; color: #310088; font-weight: 700; }
.bs-add { width: 30px; height: 30px; border-radius: 50%; border: 1px solid #310088; color: #310088; background: white; font-size: 18px; display: flex; align-items: center; justify-content: center; cursor: pointer; }
.bs-add:hover { background: #310088; color: white; }

.cart-footer { margin-top: auto; background: white; padding: 20px; }
.summary-row { display: flex; justify-content: space-between; align-items: center; margin-bottom: 15px; }
.promo-link { font-size: 13px; color: #310088; text-decoration: underline; font-weight: 700; }
.total-price { font-size: 16px; font-weight: 900; color: #000; }
.checkout-btn { width: 100%; background-color: #310088; color: white; padding: 16px; border: none; border-radius: 6px; font-size: 16px; font-weight: 800; cursor: pointer; display: flex; align-items: center; justify-content: center; gap: 8px; text-transform: uppercase; }
</style>