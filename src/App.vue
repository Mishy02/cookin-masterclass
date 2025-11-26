<template>
  <div id="app">
    <Header :count="wishlistCount" />
    <main class="catalogue">
      <div class="courses">
        <CourseCard 
          v-for="course in courses" 
          :key="course.id"
          :course="course"
          @save="addToWishlist"
        />
      </div>
    </main>
  </div>
</template>

<script>
import Header from './components/Header.vue'
import CourseCard from './components/CourseCard.vue'

export default {
  components: { Header, CourseCard },
  data() {
    return {
      wishlistCount: 0,
      courses: [
        {
          id: 1,
          title: "Italian Pasta Masterclass",
          chef: "Chef Marco",
          price: 89.99,
          level: "Intermediate",
          available: true
        },
        {
          id: 2,
          title: "French Pastry Fundamentals", 
          chef: "Chef Sophie",
          price: 129.99,
          level: "Beginner",
          available: false
        },
        {
          id: 3,
          title: "Japanese Sushi Art",
          chef: "Chef Kenji", 
          price: 149.99,
          level: "Advanced",
          available: true
        },
        {
          id: 4,
          title: "Modern Vegan Cooking",
          chef: "Chef Elena",
          price: 79.99,
          level: "Beginner",
          available: true
        }
      ]
    }
  },
  methods: {
    addToWishlist() {
      this.wishlistCount++
    }
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: system-ui, sans-serif;
  background: #000000;
}

.catalogue {
  padding: 2rem;
  max-width: 1200px;
  margin: 0 auto;
}

.courses {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 1.5rem;
  margin-top: 2rem;
}

@media (max-width: 768px) {
  .courses {
    grid-template-columns: 1fr;
  }
  
  .catalogue {
    padding: 1rem;
  }
}
</style>