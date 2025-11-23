<script setup lang="ts">
import { ref } from 'vue';

// 1. State variables to hold user input
const email = ref('');
const password = ref('');

// 2. Function to handle login
const handleLogin = () => {
  console.log('Login attempted with:', {
    email: email.value,
    password: password.value
  });
  // Add actual login logic here later
};
</script>

<template>
  <div class="auth-container">
    <div class="auth-tabs">
      <div class="tab active">Giriş Yap</div>
      <div class="tab inactive">Üye Ol</div>
    </div>

    <div class="auth-content">
      <form @submit.prevent="handleLogin">
        <div class="form-group">
          <label>*E-Posta</label>
          <input 
            type="email" 
            class="form-input" 
            v-model="email"
            placeholder="E-posta adresinizi giriniz"
          />
        </div>

        <div class="form-group">
          <label>*Şifre</label>
          <input 
            type="password" 
            class="form-input" 
            v-model="password"
            placeholder="Şifrenizi giriniz"
          />
        </div>

        <div class="forgot-password">
          <a href="https://proteinocean.com/account/forgot-password">Şifremi Unuttum?</a>
        </div>

        <button class="submit-btn" type="submit">GİRİŞ YAP</button>
      </form>

      <div class="social-buttons">
        <a href="https://accounts.google.com/" target="_blank" class="social-btn google">
          <div class="icon-box">
            <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24"><path fill="#4285F4" d="M22.56 12.25c0-.78-.07-1.53-.2-2.25H12v4.26h5.92c-.26 1.37-1.04 2.53-2.21 3.31v2.77h3.57c2.08-1.92 3.28-4.74 3.28-8.09z"/><path fill="#34A853" d="M12 23c2.97 0 5.46-.98 7.28-2.66l-3.57-2.77c-.98.66-2.23 1.06-3.71 1.06-2.86 0-5.29-1.93-6.16-4.53H2.18v2.84C3.99 20.53 7.7 23 12 23z"/><path fill="#FBBC05" d="M5.84 14.09c-.22-.66-.35-1.36-.35-2.09s.13-1.43.35-2.09V7.07H2.18C1.43 8.55 1 10.22 1 12s.43 3.45 1.18 4.93l2.85-2.22.81-.62z"/><path fill="#EA4335" d="M12 5.38c1.62 0 3.06.56 4.21 1.64l3.15-3.15C17.45 2.09 14.97 1 12 1 7.7 1 3.99 3.47 2.18 7.07l3.66 2.84c.87-2.6 3.3-4.53 6.16-4.53z"/></svg>
          </div>
          <div class="btn-text">
            <strong>Google</strong><br><span>ile Giriş Yap</span>
          </div>
        </a>

        <a href="https://www.facebook.com/" target="_blank" class="social-btn facebook">
          <div class="icon-box">
             <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="white"><path d="M24 12.073c0-6.627-5.373-12-12-12s-12 5.373-12 12c0 5.99 4.388 10.954 10.125 11.854v-8.385H7.078v-3.47h3.047V9.43c0-3.007 1.792-4.669 4.533-4.669 1.312 0 2.686.235 2.686.235v2.953H15.83c-1.491 0-1.956.925-1.956 1.874v2.25h3.328l-.532 3.47h-2.796v8.385C19.612 23.027 24 18.062 24 12.073z"/></svg>
          </div>
          <div class="btn-text">
            <strong>Facebook</strong><br><span>ile Giriş Yap</span>
          </div>
        </a>

        <a href="https://appleid.apple.com/" target="_blank" class="social-btn apple">
          <div class="icon-box">
             <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="white"><path d="M17.05 20.28c-.98.95-2.05.88-3.08.4-.96-.42-2.05-.4-3.04.03-1.32.63-2.32.23-3.34-.79-4.55-5.19-3.49-12.94 2.11-12.96 1.48 0 2.44.79 3.17.79.76 0 2.08-.88 3.71-.76 1.29.05 2.59.58 3.39 1.46-3.04 1.66-2.49 5.87.35 7.17-.58 1.84-1.64 3.31-3.27 4.66zm-3.58-13.37c.78-.89 1.24-2.08 1.05-3.34-1.14.08-2.5.81-3.19 1.81-.63.85-1.07 2.08-.9 3.24 1.22.11 2.3-.63 3.04-1.71z"/></svg>
          </div>
          <div class="btn-text">
            <strong>Apple</strong><br><span>ile Giriş Yap</span>
          </div>
        </a>
      </div>
    </div>
  </div>
</template>

<style scoped>
.auth-container {
  width: 100%;
  max-width: 550px;
  margin: 40px auto;
  background: white;
  font-family: 'Inter', sans-serif;
}

/* Tabs */
.auth-tabs {
  display: flex;
  width: 100%;
  margin-bottom: 30px;
}

.tab {
  flex: 1;
  text-align: center;
  padding: 15px;
  font-size: 18px;
  font-weight: 600;
  cursor: pointer;
}

.tab.active {
  color: #310088;
  border-bottom: 2px solid #eee;
  background: white;
}

.tab.inactive {
  color: #333;
  background-color: #f5f5f5;
  border-bottom: 1px solid #eee;
}

/* Form */
.auth-content {
  padding: 0 20px;
}

.form-group {
  margin-bottom: 20px;
}

.form-group label {
  display: block;
  font-size: 14px;
  font-weight: 600;
  margin-bottom: 8px;
  color: #000;
}

.form-input {
  width: 100%;
  padding: 12px;
  border: 1px solid #eee;
  border-radius: 4px;
  background-color: #f9f9f9;
  font-size: 14px;
  outline: none;
  box-sizing: border-box; /* Ensures padding doesn't break layout */
  color: #000; /* Ensure text is black */
}

.form-input:focus {
  background-color: #fff;
  border-color: #ddd;
}

.forgot-password {
  text-align: right;
  margin-bottom: 20px;
}

.forgot-password a {
  color: #000;
  text-decoration: underline;
  font-size: 14px;
  font-weight: 600;
}

.submit-btn {
  width: 100%;
  background-color: #310088;
  color: white;
  padding: 15px;
  border: none;
  border-radius: 6px;
  font-size: 18px;
  font-weight: 700;
  cursor: pointer;
  margin-bottom: 25px;
}

/* Social Buttons */
.social-buttons {
  display: flex;
  gap: 10px;
  justify-content: space-between;
}

.social-btn {
  flex: 1;
  display: flex;
  align-items: center;
  border: 1px solid #ddd;
  border-radius: 4px;
  padding: 8px 12px;
  cursor: pointer;
  background: white;
  gap: 10px;
  text-decoration: none;
  color: #000;
}

.social-btn.google { border-color: #ddd; color: #333; }
.social-btn.facebook { background-color: #3b5998; border: none; color: white; }
.social-btn.apple { background-color: #000; border: none; color: white; }

.icon-box {
  display: flex;
  align-items: center;
  justify-content: center;
}

.btn-text {
  text-align: left;
  line-height: 1.1;
  font-size: 12px;
}

.btn-text strong {
  font-size: 14px;
}
</style>