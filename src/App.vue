<script setup lang="ts">
import { ref, shallowRef } from 'vue';

import AppHeader from './components/AppHeader.vue';
import AppFooter from './components/AppFooter.vue';
import LoginForm from './components/LoginForm.vue';
import SignUpForm from './components/SignUpForm.vue';
import ProductPage from './components/ProductPage.vue';
import ShoppingCart from './components/ShoppingCart.vue';
import MainSlider from './components/MainSlider.vue';
import ProductSlider from './components/ProductSlider.vue';
import AuthModal from './components/AuthModal.vue';
import CampaignSection from './components/CampaignSection.vue';

const componentList = [
  { name: '1. Header', comp: AppHeader },
  { name: '2. Footer', comp: AppFooter },
  { name: '3. Login (Giriş)', comp: LoginForm },
  { name: '4. Sign Up (Kayıt)', comp: SignUpForm },
  { name: '5. Product Page', comp: ProductPage },
  { name: '6. Cart (Sepet)', comp: ShoppingCart },
  { name: '7. Slider (Carousel)', comp: MainSlider },
  { name: '8. Slider (Products)', comp: ProductSlider },
  { name: '9. Auth Modal', comp: AuthModal },
  { name: '10. Campaigns', comp: CampaignSection },
];

// We use shallowRef for performance when storing component instances
const currentComponent = shallowRef(AppHeader);
const activeName = ref('1. Header');

const selectComponent = (item: any) => {
  currentComponent.value = item.comp;
  activeName.value = item.name;
};
</script>

<template>
  <div class="layout-container">
    <aside class="sidebar">
      <h2>Component List</h2>
      <ul>
        <li 
          v-for="item in componentList" 
          :key="item.name"
          :class="{ active: activeName === item.name }"
          @click="selectComponent(item)"
        >
          {{ item.name }}
        </li>
      </ul>
    </aside>

    <main class="preview-area">
      <div class="preview-header">
        Previewing: <strong>{{ activeName }}</strong>
      </div>
      <div class="component-wrapper">
        <component :is="currentComponent" />
      </div>
    </main>
  </div>
</template>

<style scoped>
.layout-container {
  display: flex;
  height: 100vh;
  font-family: Arial, sans-serif;
}

/* Sidebar Styles */
.sidebar {
  width: 250px;
  background-color: #2c3e50;
  color: white;
  padding: 20px;
  overflow-y: auto;
  flex-shrink: 0;
}

.sidebar h2 {
  font-size: 1.2rem;
  margin-bottom: 20px;
  border-bottom: 1px solid #4a627a;
  padding-bottom: 10px;
}

.sidebar ul {
  list-style: none;
  padding: 0;
}

.sidebar li {
  padding: 10px;
  cursor: pointer;
  border-radius: 4px;
  margin-bottom: 5px;
  transition: background 0.2s;
}

.sidebar li:hover {
  background-color: #34495e;
}

.sidebar li.active {
  background-color: #42b983;
  font-weight: bold;
}

/* Preview Area Styles */
.preview-area {
  flex-grow: 1;
  display: flex;
  flex-direction: column;
  background-color: #f4f4f4;
  width: 100%; 
}

.preview-header {
  background-color: white;
  padding: 15px;
  border-bottom: 1px solid #ddd;
  box-shadow: 0 2px 4px rgba(0,0,0,0.05);
  color: black;
}

.component-wrapper {
  flex-grow: 1;
  overflow-y: auto;
  position: relative;
  padding: 0; 
  width: 100%;
}
</style>