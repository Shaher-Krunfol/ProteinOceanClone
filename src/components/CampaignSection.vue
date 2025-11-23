<script setup lang="ts">

</script>

<template>
  <section class="campaign-section">
    <div class="container">
      <a href="#" class="campaign-link">
        <img 
          src="/campaign.webp" 
          alt="Protein Ocean Milli Takımlar Sponsoru - High Protein Bar" 
          class="campaign-banner"
        />
      </a>
    </div>
  </section>
</template>

<style scoped>
.campaign-section {
  width: 100%;
  padding: 20px 0;
  background-color: white;
}

.container {
  max-width: 1400px; 
  margin: 0 auto;
  padding: 0 20px;
}

.campaign-link {
  display: block;
  width: 100%;
  border-radius: 12px;
  overflow: hidden; 
  box-shadow: 0 4px 12px rgba(0,0,0,0.08); 
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.campaign-link:hover {
  transform: translateY(-2px); 
  box-shadow: 0 8px 20px rgba(0,0,0,0.12);
}

.campaign-banner {
  width: 100%;
  height: auto;
  display: block; 
  object-fit: cover;
}

@media (max-width: 768px) {
  .campaign-section {
    padding: 10px 0;
  }
  
  .container {
    padding: 0 10px;
  }
}
</style>