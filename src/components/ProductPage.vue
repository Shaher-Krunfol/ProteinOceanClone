<script setup lang="ts">
import { ref } from 'vue';

interface ProductFlavor {
  id: string;
  name: string;
  icon: string; 
}

interface ProductSize {
  id: string;
  label: string;
  price: number;
  perServing: number;
  discount?: string;
}

const flavors: ProductFlavor[] = [
  { 
    id: 'birthday', 
    name: 'Birthday Cake', 
    icon: '/ProductPics/icon-birthday.webp' 
  },
  { 
    id: 'cikolata', 
    name: 'Çikolata', 
    icon: '/ProductPics/icon-cikolata.webp' 
  },
];

const sizes: ProductSize[] = [
  { 
    id: '400g', 
    label: '400G (16 servis)', 
    price: 799, 
    perServing: 49.94 
  },
  { 
    id: '1.6kg', 
    label: '1.6KG (64 servis)', 
    price: 2299, 
    perServing: 35.92 
  },
  { 
    id: 'pack', 
    label: '1.6KG X 2 ADET (128 servis)', 
    price: 3999, 
    perServing: 31.24, 
    discount: '%8 İNDİRİM' 
  },
];

const selectedFlavor = ref<ProductFlavor>(flavors[0] as ProductFlavor);
const selectedSize = ref<ProductSize>(sizes[0] as ProductSize);
const quantity = ref(1);

const getProductImage = (sizeId: string) => {
  return `/ProductPics/${selectedFlavor.value.id}-${sizeId}.png`;
};

const selectFlavor = (flavor: ProductFlavor) => {
  selectedFlavor.value = flavor;
};

const selectSize = (size: ProductSize) => {
  selectedSize.value = size;
};

const increaseQty = () => quantity.value++;
const decreaseQty = () => { if (quantity.value > 1) quantity.value--; };
</script>

<template>
  <div class="product-page container">
    <div class="product-gallery">
      <div class="main-image-container">
        <img 
          :src="getProductImage(selectedSize.id)" 
          :alt="`${selectedFlavor.name} ${selectedSize.label}`" 
          class="main-image" 
        />
      </div>
      
      <div class="thumbnail-list">
        <div class="thumbnail active">
          <img :src="getProductImage(selectedSize.id)" alt="Thumbnail" />
        </div>
      </div>
    </div>

    <div class="product-details">
      <div class="header-section">
        <div class="title-row">
          <h1>WHEY PROTEIN</h1>
          <button class="wishlist-btn">
            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="none" stroke="currentColor" stroke-width="1.5" viewBox="0 0 24 24"><path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"/></svg>
          </button>
        </div>
        <h2 class="subtitle">EN ÇOK TERCİH EDİLEN PROTEİN TAKVİYESİ</h2>
        
        <div class="rating-row">
          <div class="stars">★★★★★</div>
          <span class="review-count">20338 Yorum</span>
        </div>

        <div class="tags">
          <span class="tag">VEJETARYEN</span>
          <span class="tag">GLUTENSİZ</span>
        </div>
      </div>

      <div class="selection-section">
        <h3>AROMA:</h3>
        <div class="flavor-grid">
          <div 
            v-for="flavor in flavors" 
            :key="flavor.id" 
            class="flavor-item"
            :class="{ selected: selectedFlavor.id === flavor.id }"
            @click="selectFlavor(flavor)"
          >
            <div class="img-wrapper">
              <img :src="flavor.icon" :alt="flavor.name" />
              
              <div class="checkmark" v-if="selectedFlavor.id === flavor.id">
                 <svg xmlns="http://www.w3.org/2000/svg" width="10" height="10" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"></polyline></svg>
              </div>
            </div>
            <span class="flavor-name">{{ flavor.name }}</span>
          </div>
        </div>
      </div>

      <div class="selection-section">
        <h3>BOYUT:</h3>
        <div class="size-grid">
          <div 
            v-for="size in sizes" 
            :key="size.id" 
            class="size-item"
            :class="{ selected: selectedSize.id === size.id }"
            @click="selectSize(size)"
          >
            <span class="discount-badge" v-if="size.discount">{{ size.discount }}</span>
            
            <div class="size-img-wrapper">
              <img :src="getProductImage(size.id)" :alt="size.label" />
            </div>
            <span class="size-label">{{ size.label }}</span>

            <div class="checkmark-circle" v-if="selectedSize.id === size.id">
              <svg xmlns="http://www.w3.org/2000/svg" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"></polyline></svg>
            </div>
          </div>
        </div>
      </div>

      <div class="action-section">
        <div class="price-row">
          <span class="main-price">{{ selectedSize.price }} TL</span>
          <span class="serving-price">{{ selectedSize.perServing }} TL / Servis</span>
        </div>

        <div class="cart-row">
          <div class="quantity-selector">
            <button @click="decreaseQty">-</button>
            <input type="text" readonly :value="quantity" />
            <button @click="increaseQty">+</button>
          </div>
          <button class="add-to-cart-btn">
            <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><circle cx="9" cy="21" r="1"/><circle cx="20" cy="21" r="1"/><path d="M1 1h4l2.68 13.39a2 2 0 0 0 2 1.61h9.72a2 2 0 0 0 2-1.61L23 6H6"/></svg>
            SEPETE EKLE
          </button>
        </div>

        <div class="shipping-info">
          <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" fill="none" stroke="#5a6cff" stroke-width="1.5" viewBox="0 0 24 24"><rect x="1" y="3" width="15" height="13"></rect><polygon points="16 8 20 8 23 11 23 16 16 16 16 8"></polygon><circle cx="5.5" cy="18.5" r="2.5"></circle><circle cx="18.5" cy="18.5" r="2.5"></circle></svg>
          <span>Şimdi sipariş verirsen, yarın kargoda.</span>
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
  display: flex;
  gap: 40px;
  font-family: 'Inter', sans-serif;
  color: #000;
}

/* Gallery */
.product-gallery { flex: 1; display: flex; flex-direction: column; align-items: center; }
.main-image-container { width: 100%; background-color: #f9f9f9; display: flex; justify-content: center; margin-bottom: 20px; border-radius: 8px; min-height: 500px; align-items: center; }
.main-image { max-width: 100%; height: auto; object-fit: contain; }
.thumbnail-list { display: flex; gap: 10px; }
.thumbnail { width: 60px; height: 60px; border: 1px solid #ddd; border-radius: 4px; padding: 5px; cursor: pointer; }
.thumbnail.active { border-color: #310088; }
.thumbnail img { width: 100%; height: 100%; object-fit: contain; }

/* Details */
.product-details { flex: 1; }
.header-section { margin-bottom: 30px; }
.title-row { display: flex; justify-content: space-between; align-items: flex-start; }
h1 { font-size: 28px; font-weight: 900; margin: 0 0 5px 0; color: #000; letter-spacing: -0.5px; }
.wishlist-btn { background: none; border: none; cursor: pointer; }
.subtitle { font-size: 14px; color: #666; font-weight: 400; margin: 0 0 15px 0; }
.rating-row { display: flex; align-items: center; gap: 10px; margin-bottom: 15px; }
.stars { color: #ffc107; font-size: 18px; letter-spacing: 2px; }
.review-count { font-size: 14px; font-weight: 700; color: #000; }
.tags { display: flex; gap: 10px; }
.tag { background-color: #f5f5f5; padding: 6px 12px; border-radius: 4px; font-size: 11px; font-weight: 700; color: #555; border: 1px solid #eee; }

/* Selection */
.selection-section { margin-bottom: 25px; }
.selection-section h3 { font-size: 14px; font-weight: 800; margin-bottom: 10px; }

/* Flavor Grid */
.flavor-grid { display: flex; gap: 10px; flex-wrap: wrap; }
.flavor-item { cursor: pointer; text-align: center; width: 80px; }
.img-wrapper { position: relative; border: 1px solid #e5e5e5; border-radius: 8px; padding: 5px; margin-bottom: 5px; height: 70px; display: flex; align-items: center; justify-content: center; transition: border-color 0.2s; }
.flavor-item img { width: 100%; height: 100%; object-fit: contain; }
.flavor-item.selected .img-wrapper { border: 2px solid #310088; }
.checkmark { position: absolute; top: -6px; right: -6px; background-color: #310088; width: 18px; height: 18px; border-radius: 50%; display: flex; align-items: center; justify-content: center; }
.flavor-name { font-size: 11px; color: #333; line-height: 1.2; display: block; font-weight: 500; }

/* Size Grid */
.size-grid { display: flex; gap: 15px; }
.size-item { flex: 1; border: 1px solid #e5e5e5; border-radius: 8px; padding: 15px; cursor: pointer; text-align: center; position: relative; display: flex; flex-direction: column; align-items: center; justify-content: space-between; height: 140px; }
.size-item.selected { border: 2px solid #310088; }
.size-img-wrapper { height: 70px; display: flex; align-items: center; justify-content: center; margin-bottom: 10px; }
.size-img-wrapper img { max-height: 100%; max-width: 100%; }
.size-label { font-size: 12px; font-weight: 700; color: #000; }
.checkmark-circle { position: absolute; top: -6px; right: -6px; background-color: #310088; width: 20px; height: 20px; border-radius: 50%; display: flex; align-items: center; justify-content: center; }
.discount-badge { position: absolute; top: -10px; left: 50%; transform: translateX(-50%); background-color: #e63946; color: white; font-size: 10px; font-weight: 800; padding: 2px 8px; border-radius: 4px; white-space: nowrap; }

/* Action */
.action-section { border-top: 1px solid #eee; padding-top: 20px; }
.price-row { display: flex; justify-content: space-between; align-items: flex-end; margin-bottom: 20px; }
.main-price { font-size: 28px; font-weight: 800; color: #000; }
.serving-price { font-size: 14px; color: #555; }
.cart-row { display: flex; gap: 15px; margin-bottom: 15px; }
.quantity-selector { display: flex; border: 1px solid #ffffff; border-radius: 4px; height: 50px; }
.quantity-selector button { width: 40px; background: none; border: none; font-size: 20px; cursor: pointer; color: #000;}
.quantity-selector input { width: 40px; text-align: center; border: none; font-size: 16px; font-weight: bold; }
.add-to-cart-btn { flex: 1; background-color: #310088; color: white; border: none; border-radius: 4px; font-size: 16px; font-weight: 700; cursor: pointer; display: flex; align-items: center; justify-content: center; gap: 10px; }
.shipping-info { display: flex; align-items: center; gap: 10px; background-color: #f0f2ff; padding: 12px; border-radius: 4px; color: #5a6cff; font-size: 13px; font-weight: 600; }
</style>