<template>
  <article class="card">
    <img v-if="props.image" :src="props.image" :alt="props.title" width="110">
    <h3>{{ props.title }}</h3>
    <p>ราคา {{ props.price }} บาท</p>
    <p class="desc">{{ props.desc }}</p>
    <button @click="emit('add', props.title)">🛒 ตะกร้าสินค้า:</button>
    <button @click="emit('favorite', props.title)">❤️ ถูกใจ</button>
  </article>
</template>

<script setup>
const emit = defineEmits(['add', 'favorite']);
const props = defineProps({
  title: { type: String, required: true },  
  price: { type: Number, default: 0 },     
  image: { type: String, default: '' },
  desc: { type: String, default: 'ไม่มีรายละเอียด' }, 
});



</script>

<style scoped>
.card {
  border: 1px solid #E7E2D6;
  border-radius: 12px;
  padding: 14px;
  margin: 8px 0;
}
</style>