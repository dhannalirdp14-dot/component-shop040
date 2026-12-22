<script setup>
import Panel from './components/Panel.vue';
import { ref } from 'vue';
import ProductCard from './components/ProductCard.vue';

const cart = ref([]);
function addToCart(name) {
  cart.value.push(name);
}

const favCount = ref(0);
function addFav() { favCount.value++;}
 
const products = ref([  
  { id: 1, title: 'น้ำพริกแม่น้ำชุมชน', price: 45, image: 'https://mpics.mgronline.com/pics/Images/566000008299304.JPEG' },
  { id: 2, title: 'ผ้าทอมือผู้สูงวัย', price: 250, image: 'https://anurakmag.com/wp-content/uploads/2024/08/%E0%B9%95-2-1024x683.jpg' },
  { id: 3, title: 'ขนมไทยกลุ่มแม่บ้าน', price: 60, image: 'https://amatachuanshop.com/wp-content/uploads/2021/05/IMG_5290-scaled.jpg' },
]);
</script>

<template>
<Panel>
  <ol>
    <li>กดเพิ่มลงตะกร้า</li>
    <li>แจ้งชื่อ-ที่อยู่</li>
    <li>รอรับสินค้า</li>
  </ol>
  <template #header>
    <span>🧁 ร้านค้าขนมผู้สูงวัย</span>
  </template>
  <p>เลือกสินค้าที่ต้องการ แล้วกดเพิ่มลงตะกร้าได้เลย</p>
  <template #footer>
    <span aria-live="polite">🛒 ตะกร้า: {{ cart.length }} ชิ้น</span>
    <br>
    <small>เปิดบริการทุกวัน 8:00–17:00 น.</small>
  </template>

</Panel> 

  <h1>รายการสินค้าชุมชน</h1>

<p>❤️ ถูกใจ: {{ favCount }}</p>
<p aria-live="polite">🛒 ตะกร้าสินค้า: {{ cart.length }} ชิ้น</p>  
  <ProductCard
    v-for="item in products"
    :key="item.id"
    :title="item.title"
    :price="item.price"
    :image="item.image" 
    @add="addToCart" 
    @favorite="addFav"/>
</template>