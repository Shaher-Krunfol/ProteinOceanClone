<script setup lang="ts">
const companyLinks = [
  'İletişim',
  'Hakkımızda',
  'Sıkça Sorulan Sorular',
  'KVKK',
  'Çalışma İlkelerimiz',
  'Satış Sözleşmesi',
  'Garanti ve İade Koşulları',
  'Gerçek Müşteri Yorumları',
  'Blog'
];

const categoryLinks = [
  'Protein',
  'Spor Gıdaları',
  'Sağlık',
  'Gıda',
  'Vitamin',
  'Aksesuar',
  'Tüm Ürünler',
  'Paketler',
  'Lansmana Özel Fırsatlar'
];

const productLinks = [
  'Whey Protein',
  'Cream of Rice',
  'Creatine',
  'BCAA+',
  'Pre-Workout',
  'Fitness Paketi',
  'Collagen',
  'Günlük Vitamin Paketi',
  'ZMA'
];
</script>

<template>
  <footer class="site-footer">
    <div class="container">
      
      <div class="footer-links">
        <div class="footer-column">
          <h3>Proteinocean</h3>
          <ul>
            <li v-for="link in companyLinks" :key="link">
              <a href="#">{{ link }}</a>
            </li>
          </ul>
        </div>

        <div class="footer-column">
          <h3>Kategoriler</h3>
          <ul>
            <li v-for="link in categoryLinks" :key="link">
              <a href="#">{{ link }}</a>
            </li>
          </ul>
        </div>

        <div class="footer-column">
          <h3>Popüler Ürünler</h3>
          <ul>
            <li v-for="link in productLinks" :key="link">
              <a href="#">{{ link }}</a>
            </li>
          </ul>
        </div>
      </div>

      <div class="footer-badges">
        <div class="badge-item sponsor">
          <img src="/badge-sponsor.png" alt="Milli Takımlar Tedarik Sponsoru" class="img-sponsor" />
          <div class="placeholder-box red" v-if="false">
             <span>MİLLİ TAKIMLAR SPONSORU</span>
          </div>
        </div>

        <div class="badge-item whatsapp">
          <a href="https://web.whatsapp.com/" class="whatsapp-btn">
             <div class="whatsapp-icon-bg">
               <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" fill="white" viewBox="0 0 24 24"><path d="M.057 24l1.687-6.163c-1.041-1.804-1.588-3.849-1.587-5.946.003-6.556 5.338-11.891 11.893-11.891 3.181.001 6.167 1.24 8.413 3.488 2.245 2.248 3.481 5.236 3.48 8.414-.003 6.557-5.338 11.892-11.893 11.892-1.99-.001-3.951-.5-5.688-1.448l-6.305 1.654zm6.597-3.807c1.676.995 3.276 1.591 5.392 1.592 5.448 0 9.886-4.434 9.889-9.885.002-5.462-4.415-9.89-9.881-9.892-5.452 0-9.887 4.434-9.889 9.884-.001 2.225.651 3.891 1.746 5.634l-.999 3.648 3.742-.981zm11.387-5.464c-.074-.124-.272-.198-.57-.347-.297-.149-1.758-.868-2.031-.967-.272-.099-.47-.149-.669.149-.198.297-.768.967-.941 1.165-.173.198-.347.223-.644.074-.297-.149-1.255-.462-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.297-.347.446-.521.151-.172.2-.296.3-.495.099-.198.05-.372-.025-.521-.075-.148-.669-1.611-.916-2.206-.242-.579-.487-.501-.669-.51l-.57-.01c-.198 0-.52.074-.792.372s-1.04 1.016-1.04 2.479 1.065 2.876 1.213 3.074c.149.198 2.095 3.2 5.076 4.487.709.306 1.263.489 1.694.626.712.226 1.36.194 1.872.118.571-.085 1.758-.719 2.006-1.413.248-.695.248-1.29.173-1.414z"/></svg>
             </div>
             <div class="whatsapp-text">
               <span class="ws-title">WHATSAPP</span>
               <span class="ws-sub">DESTEK HATTI</span>
             </div>
          </a>
        </div>

        <div class="badge-item social-area">
          <img src="/etbis-qr.png" alt="ETBIS" class="etbis-qr" />
          <div class="social-icons">
            <a href="https://www.facebook.com/proteinocean"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" fill="#999" viewBox="0 0 24 24"><path d="M9 8h-3v4h3v12h5v-12h3.642l.358-4h-4v-1.667c0-.955.192-1.333 1.115-1.333h2.885v-5h-3.808c-3.596 0-5.192 1.583-5.192 4.615v3.385z"/></svg></a>
            <a href="https://www.instagram.com/proteinocean"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" fill="#999" viewBox="0 0 24 24"><path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.85-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.85-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zm0 5.838c-3.403 0-6.162 2.759-6.162 6.162s2.759 6.163 6.162 6.163 6.162-2.759 6.162-6.163c0-3.403-2.759-6.162-6.162-6.162zm0 10.162c-2.209 0-4-1.79-4-4 0-2.209 1.791-4 4-4s4 1.791 4 4c0 2.21-1.791 4-4 4zm6.406-11.845c-.796 0-1.441.645-1.441 1.44s.645 1.44 1.441 1.44c.795 0 1.439-.645 1.439-1.44s-.644-1.44-1.439-1.44z"/></svg></a>
          </div>
        </div>
      </div>

      <div class="footer-bottom">
        <p>
          Copyright © - Tüm Hakları Saklıdır. ikas <strong>E-Ticaret</strong> Altyapısı ile Hazırlanmıştır.
        </p>
      </div>

    </div>
  </footer>
</template>

<style scoped>
.site-footer {
  background-color: #1a1a1a; 
  color: #b3b3b3;
  padding: 50px 0 20px;
  font-family: 'Inter', 'Helvetica Neue', Arial, sans-serif;
  font-size: 14px;
}

.container {
  max-width: 1300px;
  margin: 0 auto;
  padding: 0 20px;
}

.footer-links {
  display: flex;
  justify-content: space-between;
  margin-bottom: 50px;
  flex-wrap: wrap;
}

.footer-column {
  flex: 1;
  min-width: 200px;
  margin-bottom: 20px;
}

.footer-column h3 {
  color: #ffffff;
  font-size: 16px;
  font-weight: 700;
  margin-bottom: 20px;
}

.footer-column ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.footer-column li {
  margin-bottom: 10px;
}

.footer-column a {
  text-decoration: none;
  color: #b3b3b3;
  transition: color 0.2s;
  font-size: 13px;
}

.footer-column a:hover {
  color: #ffffff;
}

.footer-badges {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 40px;
  padding-top: 20px;
  flex-wrap: wrap;
  gap: 20px;
}

.badge-item {
  display: flex;
  align-items: center;
}

.img-sponsor {
  height: 60px;
  object-fit: contain;
  background: white; 
  padding: 5px;
  border-radius: 4px;
}

.whatsapp-btn {
  display: flex;
  align-items: center;
  background-color: #ffffff;
  border-radius: 4px;
  padding: 8px 15px;
  text-decoration: none;
  color: #000;
  gap: 10px;
  width: 180px;
}

.whatsapp-icon-bg {
  background-color: #25D366;
  border-radius: 50%;
  width: 32px;
  height: 32px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.whatsapp-text {
  display: flex;
  flex-direction: column;
  line-height: 1.1;
}

.ws-title {
  font-weight: 800;
  font-size: 13px;
}

.ws-sub {
  font-size: 10px;
  font-weight: 600;
}

.social-area {
  gap: 15px;
  align-items: center;
}

.etbis-qr {
  height: 50px;
  background: white;
  padding: 2px;
}

.social-icons {
  display: flex;
  gap: 10px;
}

.social-icons a:hover svg {
  fill: white;
}

.footer-bottom {
  border-top: 1px solid #333;
  padding-top: 20px;
  font-size: 12px;
  color: #777;
}

.footer-bottom strong {
  color: #fff;
}
</style>