<template>
  <section :id="id" class="apartment-section">
    <div class="container">
      <h2 class="section-title slide-up">{{ title }}</h2>
      <p class="section-description slide-up" style="animation-delay: 0.2s">{{ description }}</p>
      
      <div class="gallery">
        <div 
          v-for="(image, index) in images" 
          :key="index" 
          class="gallery-item"
          :class="{'slide-up': true}"
          :style="{'animation-delay': `${0.3 + (index * 0.1)}s`}"
        >
          <img :src="image" :alt="`${title} image ${index + 1}`" class="gallery-image">
        </div>
      </div>
      
      <div class="amenities slide-up" style="animation-delay: 0.6s">
        <h3>Apartment Features:</h3>
        <ul>
          <li>Modern kitchen with appliances</li>
          <li>Spacious living area</li>
          <li>Private balcony</li>
          <li>High-speed internet</li>
          <li>24/7 security</li>
          <li>On-site maintenance</li>
        </ul>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'ApartmentSection',
  props: {
    id: String,
    title: String,
    description: String,
    images: Array
  }
}
</script>

<style scoped>
.apartment-section {
  padding: 4rem 1rem;
  background: white;
  scroll-margin-top: 100px;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
}

.section-title {
  text-align: center;
  font-size: 2rem;
  color: var(--secondary-color);
  margin-bottom: 1rem;
  position: relative;
}

.section-title::after {
  content: '';
  display: block;
  width: 80px;
  height: 4px;
  background: var(--primary-color);
  margin: 0.5rem auto;
}

.section-description {
  text-align: center;
  max-width: 800px;
  margin: 0 auto 2rem;
  color: var(--dark-color);
}

.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 1.5rem;
  margin: 2rem 0;
}

.gallery-item {
  overflow: hidden;
  border-radius: 8px;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
  transition: transform 0.3s ease;
}

.gallery-item:hover {
  transform: translateY(-10px);
}

.gallery-image {
  width: 100%;
  height: 250px;
  object-fit: cover;
  display: block;
  transition: transform 0.5s ease;
}

.gallery-item:hover .gallery-image {
  transform: scale(1.05);
}

.amenities {
  background: var(--light-color);
  padding: 1.5rem;
  border-radius: 8px;
  max-width: 800px;
  margin: 2rem auto 0;
}

.amenities h3 {
  color: var(--primary-color);
  margin-bottom: 1rem;
  text-align: center;
}

.amenities ul {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 0.5rem 2rem;
  list-style-position: inside;
}

.amenities li {
  margin-bottom: 0.5rem;
}

@media (max-width: 768px) {
  .gallery {
    grid-template-columns: 1fr;
  }
  
  .amenities ul {
    grid-template-columns: 1fr;
  }
}
</style>