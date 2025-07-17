<template>
  <section class="home-section" :class="{'fade-in': isVisible}">
    <div class="hero">
      <h2>Luxury Living in the Heart of Kigali</h2>
      <p>Experience comfort and elegance in our beautifully designed apartments</p>
      <a href="#one-bedroom" @click.prevent="scrollTo('one-bedroom')" class="btn">View Apartments</a>
    </div>
    <div class="location-info">
      <h3>Located at KK 38, Kigali, Rwanda</h3>
      <p>Prime location with easy access to city amenities and breathtaking views</p>
    </div>
  </section>
</template>

<script>
export default {
  name: 'HomeSection',
  data() {
    return {
      isVisible: false
    }
  },
  methods: {
    scrollTo(id) {
      this.$emit('scroll-to', id);
    }
  },
  mounted() {
    this.isVisible = true;
  }
}
</script>

<style scoped>
.home-section {
  min-height: 80vh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  text-align: center;
  padding: 0rem;
  background: linear-gradient(rgba(0, 0, 0, 0.5), rgba(0, 0, 0, 0.5)), 
              url('../assets/home.jpeg');
  background-size: cover;
  background-position: center;
  color: white;
}

.hero {
  margin-bottom: 3rem;
}

.hero h2 {
  font-size: 2.5rem;
  margin-bottom: 1rem;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
}

.hero p {
  font-size: 1.2rem;
  margin-bottom: 2rem;
}

.btn {
  display: inline-block;
  background: var(--primary-color);
  color: white;
  padding: 0.8rem 1.5rem;
  border-radius: 5px;
  font-weight: bold;
  transition: all 0.3s ease;
}

.btn:hover {
  background: #d1401a;
  transform: translateY(-3px);
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.3);
}

.location-info {
  background: rgba(53, 66, 74, 0.8);
  padding: 1.5rem;
  border-radius: 10px;
  max-width: 600px;
}

.location-info h3 {
  margin-bottom: 0.5rem;
  color: var(--accent-color);
}

@media (max-width: 768px) {
  .hero h2 {
    font-size: 2rem;
  }
  
  .hero p {
    font-size: 1rem;
  }
}
</style>