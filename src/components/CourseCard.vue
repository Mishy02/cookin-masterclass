<template>
  <div class="card" :class="{ soldout: !course.available }">
    <div class="card-header">
      <h3>{{ course.title }}</h3>
      <span class="level" :class="course.level.toLowerCase()">
        {{ course.level }}
      </span>
    </div>
    
    <p class="chef">By {{ course.chef }}</p>
    
    <div class="card-footer">
      <span class="price">${{ course.price }}</span>
      <button 
        @click="$emit('save')"
        :disabled="!course.available"
        :class="{ soldout: !course.available }"
      >
        {{ course.available ? 'Save' : 'Sold Out' }}
      </button>
    </div>
  </div>
</template>

<script>
export default {
  props: ['course']
}
</script>

<style scoped>
.card {
  background: white;
  padding: 1.5rem;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
  transition: transform 0.2s;
}

.card:hover {
  transform: translateY(-4px);
}

.card.soldout {
  opacity: 0.6;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: start;
  margin-bottom: 0.5rem;
}

h3 {
  color: #2c3e50;
  margin-right: 1rem;
}

.level {
  padding: 0.25rem 0.75rem;
  border-radius: 20px;
  font-size: 0.8rem;
  font-weight: bold;
  white-space: nowrap;
}

.level.beginner {
  background: #d4edda;
  color: #5f7fcb;
}

.level.intermediate {
  background: #fff3cd;
  color: #858480;
}

.level.advanced {
  background: #f8d7da;
  color: #070c32;
}

.chef {
  color: #666;
  margin-bottom: 1rem;
}

.card-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.price {
  font-size: 1.5rem;
  font-weight: bold;
  color: #8d5497;
}

button {
  background: #300350;
  color: white;
  border: none;
  padding: 0.75rem 1.5rem;
  border-radius: 8px;
  font-weight: bold;
  cursor: pointer;
  transition: background 0.2s;
}

button:hover:not(:disabled) {
  background: #000000;
}

button.soldout {
  background: #bdc3c7;
  cursor: not-allowed;
}
</style>