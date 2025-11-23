<script setup lang="ts">
import { ref } from 'vue';

const showDropdown = ref(false);
</script>

<template>
  <div class="modal-demo-container">
    
    <div 
      class="account-wrapper"
      @mouseenter="showDropdown = true"
      @mouseleave="showDropdown = false"
    >
      <div class="account-btn">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></svg>
        <span class="label">HESAP</span>
        <svg class="chevron" :class="{ rotated: showDropdown }" width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M6 9l6 6 6-6"/></svg>
      </div>

      <div class="auth-dropdown" v-if="showDropdown">
        <a href="#" class="dropdown-item">Üye Girişi</a>
        <div class="divider"></div>
        <a href="#" class="dropdown-item">Üye Ol</a>
      </div>
    </div>

  </div>
</template>

<style scoped>
.modal-demo-container {
  display: flex;
  justify-content: center;
  padding-top: 50px;
  font-family: 'Inter', sans-serif;
  height: 300px;
}

.account-wrapper {
  position: relative;
  display: inline-flex;
  align-items: center;
  cursor: pointer;
  height: 40px;
}

.account-btn {
  display: flex;
  align-items: center;
  gap: 8px;
  color: #000;
  font-weight: 600;
  font-size: 14px;
}

.chevron {
  transition: transform 0.2s;
}
.chevron.rotated {
  transform: rotate(180deg);
}

.auth-dropdown {
  position: absolute;
  top: 100%;
  left: 50%;
  transform: translateX(-50%);
  background: white;
  border: 1px solid #e5e5e5;
  border-radius: 6px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
  min-width: 160px;
  z-index: 10;
  display: flex;
  flex-direction: column;
  overflow: visible;
  margin-top: 5px;
}

.auth-dropdown::before {
  content: '';
  position: absolute;
  top: -10px; 
  left: 0;
  width: 100%;
  height: 10px;
  background: transparent;
}

.dropdown-item {
  display: block;
  padding: 15px 20px;
  text-decoration: none;
  color: #333;
  font-size: 14px;
  font-weight: 500;
  text-align: center;
  transition: background 0.2s, color 0.2s;
}

.dropdown-item:hover {
  background-color: #f9f9f9;
  color: #310088;
}

.dropdown-item:first-child { border-top-left-radius: 6px; border-top-right-radius: 6px; }
.dropdown-item:last-child { border-bottom-left-radius: 6px; border-bottom-right-radius: 6px; }

.divider {
  height: 1px;
  background-color: #eee;
  width: 100%;
}
</style>