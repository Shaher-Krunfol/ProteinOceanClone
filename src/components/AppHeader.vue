<script setup lang="ts">
import { ref } from 'vue';

const navItems = [
  { 
    text: 'LANSMAN', 
    type: 'promo', 
    style: 'color: #f27a1a', 
    badge: 'KISA SÜRELİ FIRSATLAR',
    badgeClass: 'badge-orange'
  },
  { 
    text: 'PAKETLER', 
    type: 'promo', 
    style: 'color: #d83232', 
    badge: '%35\'E VARAN İNDİRİM',
    badgeClass: 'badge-red'
  },
  { 
    text: 'PROTEİN', 
    type: 'category',
    dropdown: {
      bestsellers: [
        { name: 'WHEY PROTEIN', img: '/whey-protein.png', reviews: '20338' },
        { name: 'WHEY ISOLATE', img: '/whey-isolate.png', reviews: '1619' },
        { name: 'PROTEIN BAR', img: '/protein-bar.png', reviews: '2206' },
      ],
      columns: [
        { title: 'PROTEİNLER', items: ['Whey Protein', 'Whey İzole', 'Clear Whey', 'Bezelye Proteini', 'Kolajen Proteini', 'Süt Proteini', 'Soya Proteini'] },
        { title: 'PROTEİNLİ ÜRÜNLER', items: ['Mass Gainer', 'Protein Bar', 'Protein Meal (Öğün Tozu)', 'Protein Coffee', 'Collagen Coffee', 'Vegan Gainer'] },
      ]
    }
  },
  { 
    text: 'SPOR GIDALARI', 
    type: 'category',
    dropdown: {
      bestsellers: [
        { name: 'CREATINE', img: '/creatine.png', reviews: '17319' },
        { name: 'PRE-WORKOUT SUPREME', img: '/preworkout.png', reviews: '9634' },
        { name: 'CREAM OF RICE', img: '/cream-of-rice.png', reviews: '9892' },
      ],
      columns: [
        { title: 'AMİNO ASİTLER', items: ['Creatine', 'L-Carnitine', 'Creatine Creapure', 'BCAA', 'Glutamine', 'EAA', 'Arginine', 'Taurine', 'Leucine'] },
        { title: 'PRE-WORKOUT', items: ['Pre-Workout Supreme', 'HydroPrime', 'Thermo Burner', 'Heavy Duty Pre-Workout', 'Hydration', 'Citrulline', 'Supreme Pump (Stim Free)', 'Beta Alanine', 'Betaine'] },
        { title: 'KARBONHİDRATLAR', items: ['Pirinç Kreması', 'Mass Gainer', 'Maltodekstrin', 'Dekstroz', 'Vegan Gainer'] },
        { title: 'DİĞER', items: ['Ultra Focus', 'Gamer Hack', 'Intra Workout', 'Elektrolit Blend', 'Hydration', 'CLA', 'Protein Meal (Öğün Tozu)'] },
      ]
    }
  },
  { 
    text: 'VİTAMİN', 
    type: 'category',
    dropdown: {
      bestsellers: [
        { name: 'MULTIVITAMIN', img: '/multivitamin.png', reviews: '3325' },
        { name: 'OMEGA 3', img: '/omega3.png', reviews: '3506' },
      ],
      columns: [
        { title: 'ÖZEL FORMÜL ÜRÜNLER', items: ['Thermo Burner', 'LVR', 'KDNY', 'T-Prime', 'Hunger Buster', 'Beauty Formula', 'Relax', 'Focus Formula', 'Gamer Multivitamin', 'GDA', 'C-Blocker', 'Sleep Formula'] },
        { title: 'POPÜLER TAKVİYELER', items: ['ZMA', 'Thermo Burner', 'Omega 3', 'Multivitamin', 'C Vitamini Efervesan', 'Kafein', 'Kolajen + Hyaluronik Asit', 'Glikozamin Kondroitin', 'MSM'] },
        { title: 'VİTAMİNLER', items: ['C Vitamini', 'B Vitamini', 'D Vitamini', 'K Vitamini'] },
        { title: 'MİNERALLER', items: ['Magnezyum', 'Demir', 'Krom', 'Selenyum'] },
        { title: 'BİTKİSEL ÜRÜNLER', items: ['Green Detox', 'Milk Thistle', 'Tribulus Terrestris', 'Saw Palmetto', 'L-Theanine', 'Panax Ginseng', '5-HTP', 'L-Tyrosine', 'Rhodiola Rosea', 'Gingko Biloba', 'Beta Glukan'] },
        { title: 'DİĞER', items: ['CLA', 'Bromelain', 'Koenzim Q 10', 'Alpha GPC', 'Glutatyon', 'NMN', 'Hyaluronik Asit', 'Laktaz'] },
      ]
    }
  },
  { 
    text: 'SAĞLIK', 
    type: 'category',
    dropdown: {
      bestsellers: [
        { name: 'GREENS & SUPERFOODS', img: '/greens.png', reviews: '1306' },
        { name: 'GREEN DETOX+', img: '/detox.png', reviews: '1716' },
      ],
      columns: [
        { title: 'FONKSİYONEL GIDALAR', items: ['Collagen', 'Deep Sleep', 'Protein Coffee', 'Protein Meal (Öğün Tozu)', 'Prebiyotik', 'Collagen Coffee', 'Digestion', 'Tatlandırıcı', 'Mct Oil', 'Inulin'] },
        { title: 'BİTKİ TOZLARI', items: ['Greens & Superfoods', 'Green Detox', 'Red Detox', 'Brokoli Tozu', 'Maca Kökü Tozu', 'Spirulina Tozu', 'Ispanak Tozu', 'Maydanoz Tozu'] },
        { title: 'ZAYIFLAMA', items: ['L-Carnitine', 'Thermo Burner', 'L-Carnitine Shot', 'CLA', 'Hunger Buster', 'CLA+'] },
      ]
    }
  },
  { 
    text: 'GIDA', 
    type: 'category',
    dropdown: {
      bestsellers: [
        { name: 'CREAM OF RICE', img: '/cream-of-rice.png', reviews: '9892' },
        { name: 'PROTEIN BAR', img: '/protein-bar.png', reviews: '2206' },
      ],
      columns: [
        { title: 'GIDA ÜRÜNLERİ', items: ['Pirinç Kreması', 'Protein Bar', 'Fıstık Ezmeleri', 'Düşük Kalorili Soslar', 'Baharatlar', 'Tatlandırıcılar', 'Sprey Zeytinyağı'] },
      ]
    }
  },
  { 
    text: 'AKSESUAR', 
    type: 'category',
    dropdown: {
      bestsellers: [
        { name: 'TERMAL KORSE', img: '/termal-korse.png', reviews: '1057' },
        { name: 'WRIST WRAPS', img: '/wrist-wraps.png', reviews: '1974' },
      ],
      columns: [
        { title: 'AKSESUAR', items: ['Termal Korse', 'Wrist Wraps (Bilek Sargısı)', 'Lifting Straps', 'Tişörtler', 'Relentless Shaker', 'Pocket Shaker', 'Pillbox', 'Huni', 'Proteinocean Havlu', 'Relentless Gym Handbag'] },
      ]
    }
  },
];

const cartCount = ref(1);
const showAccountDropdown = ref(false);
const activeMegaMenu = ref<string | null>(null);

const showMegaMenu = (categoryText: string | null) => {
  activeMegaMenu.value = categoryText;
};

const hideMegaMenu = () => {
  activeMegaMenu.value = null;
};
</script>

<template>
  <header class="site-header">
    <div class="container">
      
      <div class="header-top">
        <div class="logo">
          <span class="logo-main">protein</span>
          <span class="logo-sub">ocn</span>
        </div>

        <div class="search-container">
          <input type="text" placeholder="150+'den fazla üründen ara" class="search-input" />
          <button class="search-btn">ARA</button>
        </div>

        <div class="header-actions">
          <div 
            class="action-item account-trigger"
            @mouseenter="showAccountDropdown = true"
            @mouseleave="showAccountDropdown = false"
          >
            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></svg>
            <span>HESAP</span>
            <svg class="chevron" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M6 9l6 6 6-6"/></svg>

            <div class="account-dropdown" v-if="showAccountDropdown">
              <a href="#">Üye Girişi</a>
              <div class="divider"></div>
              <a href="#">Üye Ol</a>
            </div>
          </div>
          
          <div class="action-item">
            <div class="icon-wrapper">
              <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><circle cx="9" cy="21" r="1"/><circle cx="20" cy="21" r="1"/><path d="M1 1h4l2.68 13.39a2 2 0 0 0 2 1.61h9.72a2 2 0 0 0 2-1.61L23 6H6"/></svg>
              <span class="cart-badge" v-if="cartCount > 0">{{ cartCount }}</span>
            </div>
            <span>SEPET</span>
          </div>
        </div>
      </div>

      <div class="header-bottom">
        <nav>
          <ul class="nav-list">
            <li 
              v-for="item in navItems" 
              :key="item.text" 
              :class="['nav-item', item.type, { 'has-megamenu': item.dropdown }]"
              @mouseenter="showMegaMenu(item.dropdown ? item.text : null)"
              @mouseleave="hideMegaMenu"
            >
              <a href="#" :style="item.style">{{ item.text }}</a>
              
              <span v-if="item.type === 'promo'" :class="['promo-badge', item.badgeClass]">
                {{ item.badge }}
              </span>

              <svg v-if="item.type === 'category'" class="chevron" width="10" height="10" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><path d="M6 9l6 6 6-6"/></svg>

              <div class="megamenu" v-if="item.dropdown && activeMegaMenu === item.text">
                <div class="megamenu-content">
                  <div class="megamenu-bestsellers">
                    <h4>EN ÇOK SATANLAR</h4>
                    <div class="bestseller-item" v-for="product in item.dropdown.bestsellers" :key="product.name">
                      <img :src="product.img" :alt="product.name" class="product-img"/>
                      <div class="product-info">
                        <p class="product-name">{{ product.name }}</p>
                        <div class="product-rating">
                          ★★★★★
                          <span>{{ product.reviews }} Yorum</span>
                        </div>
                      </div>
                    </div>
                  </div>
                  <div class="megamenu-categories">
                    <div class="category-column" v-for="col in item.dropdown.columns" :key="col.title">
                      <h5>{{ col.title }}</h5>
                      <ul>
                        <li v-for="link in col.items" :key="link">
                          <a href="#">{{ link }}</a>
                        </li>
                      </ul>
                    </div>
                  </div>
                </div>
              </div>
            </li>
          </ul>
        </nav>
      </div>

    </div>
  </header>
</template>

<style scoped>
.site-header {
  background: white;
  border-bottom: 1px solid #e5e5e5;
  font-family: 'Inter', 'Helvetica Neue', Arial, sans-serif;
  position: relative;
  z-index: 1000;
}

.container {
  max-width: 1300px;
  margin: 0 auto;
  padding: 15px 20px 0;
}

.header-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 15px;
  gap: 40px;
}

.logo {
  display: flex;
  flex-direction: column;
  line-height: 0.8;
  color: #2d2a6e;
  font-size: 32px;
  letter-spacing: -1px;
  font-weight: 900;
}
.logo-sub {
  font-size: 28px;
}

.search-container {
  flex-grow: 1;
  display: flex;
  max-width: 600px;
  background-color: #f4f4f4;
  border-radius: 4px;
  overflow: hidden;
}

.search-input {
  flex-grow: 1;
  border: none;
  background: transparent;
  padding: 12px 15px;
  font-size: 14px;
  color: #333;
  outline: none;
  font-weight: 600;
}

.search-btn {
  background-color: #8e8e93;
  color: white;
  border: none;
  padding: 0 25px;
  font-weight: bold;
  font-size: 14px;
  cursor: pointer;
}

.header-actions {
  display: flex;
  gap: 30px;
}

.action-item {
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
  font-size: 14px;
  font-weight: 600;
  color: #000;
  padding: 5px 0;
}

.account-trigger {
  position: relative;
  display: flex;
  align-items: center;
  padding-bottom: 5px; 
}

.account-dropdown {
  position: absolute;
  top: 100%;
  right: 0;
  background: white;
  border: 1px solid #e5e5e5;
  border-radius: 4px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
  padding: 0;
  min-width: 160px;
  z-index: 1002;
  display: flex;
  flex-direction: column;
  margin-top: 5px;
}

.account-dropdown::before {
  content: '';
  position: absolute;
  top: -15px; 
  left: 0;
  width: 100%;
  height: 15px;
  background: transparent;
}

.account-dropdown a {
  display: block;
  padding: 12px 15px;
  text-decoration: none;
  color: #333;
  font-weight: 600;
  font-size: 14px;
  transition: background-color 0.2s;
}

.account-dropdown a:hover {
  background-color: #f9f9f9;
}

.divider {
  height: 1px;
  background-color: #eee;
  margin: 0;
}

.icon-wrapper {
  position: relative;
  display: flex;
}

.cart-badge {
  position: absolute;
  top: -8px;
  right: -8px;
  background-color: #ef4444;
  color: white;
  font-size: 10px;
  font-weight: bold;
  width: 18px;
  height: 18px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  border: 2px solid white;
}

.header-bottom {
  padding-bottom: 15px;
}

.nav-list {
  display: flex;
  list-style: none;
  padding: 0;
  margin: 0;
  gap: 25px;
  align-items: center;
}

.nav-item {
  position: static; 
  display: flex;
  align-items: center;
  gap: 5px;
  cursor: pointer;
  padding: 5px 0;
}

.nav-item a {
  text-decoration: none;
  color: #000;
  font-weight: 800;
  font-size: 14px;
  letter-spacing: 0.5px;
  white-space: nowrap;
}

.promo-badge {
  font-size: 10px;
  color: white;
  padding: 2px 6px;
  border-radius: 3px;
  font-weight: 700;
  letter-spacing: 0.5px;
}
.badge-orange { background-color: #f27a1a; }
.badge-red { background-color: #d83232; }

.chevron {
  color: #000;
  transition: transform 0.2s ease-in-out;
}
.nav-item.has-megamenu:hover .chevron {
  transform: rotate(180deg);
}

.megamenu {
  position: absolute;
  left: 0;
  top: 100%; 
  width: 100%;
  background: white;
  border-top: 1px solid #eee;
  border-bottom: 1px solid #eee;
  box-shadow: 0 10px 20px rgba(0,0,0,0.1);
  z-index: 999;
  display: flex;
  justify-content: center;
  cursor: default;
}

.megamenu::before {
  content: '';
  position: absolute;
  top: -30px; 
  left: 0;
  width: 100%;
  height: 30px; 
  background: transparent;
}

.megamenu-content {
  display: flex;
  width: 100%;
  max-width: 1300px;
  padding: 0;
  min-height: 400px;
}

.megamenu-bestsellers {
  width: 300px;
  background-color: #e8e8e8;
  padding: 25px;
  flex-shrink: 0;
}

.megamenu-bestsellers h4 {
  font-size: 14px;
  font-weight: 800;
  color: #000;
  margin-bottom: 25px;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.bestseller-item {
  display: flex;
  align-items: center;
  margin-bottom: 20px;
}

.bestseller-item .product-img {
  width: 50px;
  height: 60px;
  object-fit: contain;
  margin-right: 15px;
  background: white;
  padding: 2px;
  border-radius: 4px;
}

.bestseller-item .product-name {
  font-size: 12px;
  font-weight: 700;
  color: #000;
  margin: 0 0 5px 0;
  text-transform: uppercase;
}

.bestseller-item .product-rating {
  font-size: 10px;
  color: #ffc107;
  display: flex;
  align-items: center;
}
.bestseller-item .product-rating span {
  color: #333;
  margin-left: 5px;
  font-weight: 600;
}

/* Categories Area */
.megamenu-categories {
  flex-grow: 1;
  padding: 30px 40px;
  display: flex;
  align-items: flex-start;
  gap: 50px;
  background-color: white;
}

.category-column {
  min-width: 160px;
}

.category-column h5 {
  font-size: 14px;
  font-weight: 800;
  color: #000;
  margin-bottom: 15px;
  text-transform: uppercase;
}

.category-column ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.category-column li {
  margin-bottom: 8px;
}

.category-column a {
  font-size: 13px;
  color: #333;
  text-decoration: none;
  font-weight: 500;
  transition: color 0.2s;
}

.category-column a:hover {
  color: #d83232;
}
</style>