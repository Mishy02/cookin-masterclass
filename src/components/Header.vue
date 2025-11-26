<template>
  <header class="header">
    <h1>Cooking Masterclass</h1>
    <div class="wishlist">
      <span>❤️ {{ count }}</span>
    </div>
  </header>
</template>

<script>
export default {
  props: ['count']
}
</script>

<style scoped>
.header {
  background: #b358f1;
  color: white;
  padding: 1rem 2rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

h1 {
  font-size: 1.5rem;
}

.wishlist {
  background: rgba(255,255,255,0.2);
  padding: 0.5rem 1rem;
  border-radius: 20px;
  font-weight: bold;
}

@media (max-width: 768px) {
  .header {
    padding: 1rem;
  }
  
  h1 {
    font-size: 1.3rem;
  }
}
</style>