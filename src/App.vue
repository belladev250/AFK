<template>
  <div id="app">
    <header class="header">
      <div class="logo-container">
        <div class="logo">
          <span class="k">K</span>
          <span class="f">F</span>
          <span class="a">A</span>
          <div class="roof"></div>
        </div>
        <h1>Kigali Fantastic Apartments</h1>
      </div>
      <nav class="nav">
        <ul>
          <li><a href="#home" @click.prevent="scrollTo('home')">Home</a></li>
          <li><a href="#one-bedroom" @click.prevent="scrollTo('one-bedroom')">1-Bedroom</a></li>
          <li><a href="#two-bedroom" @click.prevent="scrollTo('two-bedroom')">2-Bedroom</a></li>
          <li><a href="#three-bedroom" @click.prevent="scrollTo('three-bedroom')">3-Bedroom</a></li>
          <li><a href="#contact" @click.prevent="scrollTo('contact')">Contact</a></li>
        </ul>
      </nav>
    </header>

    <main>
      <HomeSection id="home" />
      <ApartmentSection 
        id="one-bedroom" 
        title="One Bedroom Apartments" 
        :images="oneBedroomImages"
        description="Spacious and comfortable one bedroom apartments perfect for individuals or couples. Each unit features a modern kitchen, living area, and balcony with stunning views."
      />
      <ApartmentSection 
        id="two-bedroom" 
        title="Two Bedroom Apartments" 
        :images="twoBedroomImages"
        description="Ideal for small families or roommates, our two bedroom apartments offer ample space with two full bathrooms and a large living area."
      />
      <ApartmentSection 
        id="three-bedroom" 
        title="Three Bedroom Apartments" 
        :images="threeBedroomImages"
        description="Our luxurious three bedroom apartments provide premium living space with master suites, modern appliances, and spectacular city views."
      />
      <ContactSection id="contact" />
    </main>

    <footer class="footer">
      <p>© 2025 Kigali Fantastic Apartments | KK 38, Kigali, Rwanda</p>
    </footer>
  </div>
</template>

<script>
import HomeSection from './components/HomeSection.vue'
import ApartmentSection from './components/ApartmentSection.vue'
import ContactSection from './components/ContactSection.vue'

export default {
  name: 'App',
  components: {
    HomeSection,
    ApartmentSection,
    ContactSection
  },
  data() {
    return {
      oneBedroomImages: [
        'https://images.unsplash.com/photo-1560448204-e02f11c3d0e2?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=60',
        'https://images.unsplash.com/photo-1484154218962-a197022b5858?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=60',
        'https://images.unsplash.com/photo-1522708323590-d24dbb6b0267?ixlib=rb-1.2.1&auto=format&fit=crop&w=500&q=60'
      ],
      twoBedroomImages: [
      require('@/assets/1.jpeg'),
     require('@/assets/6.jpeg'),
         require('@/assets/3.jpeg'),
      ],
      threeBedroomImages: [
        require('@/assets/2.jpeg'),
         require('@/assets/4.jpeg'),
        require('@/assets/5.jpeg'),
      ]
    }
  },
  methods: {
    scrollTo(id) {
      const element = document.getElementById(id);
      if (element) {
        window.scrollTo({
          top: element.offsetTop - 80,
          behavior: 'smooth'
        });
      }
    }
  }
}
</script>

<style>
/* Global Styles */
:root {
  --primary-color: #e8491d;
  --secondary-color: #35424a;
  --light-color: #f4f4f4;
  --dark-color: #333;
  --accent-color: #ff9900;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Arial', sans-serif;
  line-height: 1.6;
  color: var(--dark-color);
}

a {
  text-decoration: none;
  color: var(--light-color);
}

/* Header Styles */
.header {
  background: var(--secondary-color);
  color: white;
  padding: 1rem 0;
  position: fixed;
  width: 100%;

  top: 0;
  z-index: 1000;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}

.logo-container {
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 1rem;
}

.logo {
  position: relative;
  width: 60px;
  height: 60px;
  margin-right: 15px;
  display: flex;
  justify-content: center;
  align-items: center;
  font-weight: bold;
  font-size: 1.8rem;
}

.logo .k {
  color: #e8491d;
  position: absolute;
  left: 5px;
  top: 15px;
}

.logo .f {
  color: #ffffff;
  position: absolute;
  left: 20px;
  top: 15px;
}

.logo .a {
  color: #ff9900;
  position: absolute;
  left: 35px;
  top: 15px;
}

.logo .roof {
  position: absolute;
  top: 0;
  width: 60px;
  height: 30px;
  background: transparent;
  border-top: 3px solid var(--accent-color);
  border-left: 3px solid transparent;
  border-right: 3px solid transparent;
}

.header h1 {
  font-size: 1.5rem;
}

.nav ul {
  display: flex;
  justify-content: center;
  list-style: none;
}

.nav li {
  margin: 0 15px;
}

.nav a {
  color: white;
  padding: 5px 10px;
  border-radius: 5px;
  transition: all 0.3s ease;
}

.nav a:hover {
  background: var(--primary-color);
}

/* Main Content Styles */
main {
  margin-top: 130px;
  padding-bottom: 50px;
}

/* Footer Styles */
.footer {
  background: var(--secondary-color);
  color: white;
  text-align: center;
  padding: 1rem 0;
  position: relative;
  bottom: 0;
  width: 100%;
}

/* Animation Classes */
.fade-in {
  animation: fadeIn 1s ease-in;
}

.slide-up {
  animation: slideUp 0.8s ease-out;
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

@keyframes slideUp {
  from { 
    opacity: 0;
    transform: translateY(50px);
  }
  to { 
    opacity: 1;
    transform: translateY(0);
  }
}

@media (max-width: 768px) {
  .logo-container {
    flex-direction: column;
    text-align: center;
  }
  
  .logo {
    margin-right: 0;
    margin-bottom: 10px;
  }
  
  .nav ul {
    flex-wrap: wrap;
  }
  
  .nav li {
    margin: 5px 10px;
  }
  
  main {
    margin-top: 180px;
  }
}
</style>