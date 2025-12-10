<template>
  <div class="card shadow-sm">
    <div class="card-header bg-success text-white">
      <h3 class="mb-0 h5">Bài 3: Kiến thức sức khỏe</h3>
    </div>
    <div class="card-body">
      <div class="row">
        <div class="col-md-4 mb-4" v-for="(item, index) in items" :key="index">
          <div class="card h-100 border-0 shadow-sm">
            <img :src="item.img" class="card-img-top rounded" style="height: 200px; object-fit: cover" alt="Image">
            <div class="card-body">
              <h5 class="card-title text-success">{{ item.title }}</h5>
              <p class="card-text text-muted small">{{ item.desc }}</p>
              <button class="btn btn-info text-white btn-sm">Xem chi tiết</button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';

const items = ref([
  { 
    title: '8 loại rau củ quả giàu canxi', 
    desc: 'Canxi là khoáng chất cần thiết cho xương khớp...', 
    img: 'https://images.unsplash.com/photo-1597362925123-77861d3fbac7?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80' // Ảnh rau củ
  },
  { 
    title: 'Các loại gia vị tốt cho sức khỏe', 
    desc: 'Một số loại gia vị cung cấp polyphenol chống oxy hóa...', 
    img: 'https://images.unsplash.com/photo-1596040033229-a9821ebd058d?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80' // Ảnh gia vị
  },
  { 
    title: '9 loại đậu bổ dưỡng nên dùng', 
    desc: 'Đậu nành, đậu phộng giàu chất xơ và protein...', 
    img: 'https://tse4.mm.bing.net/th/id/OIP.8NhhvLmiDGcpTieLtLpeXQHaEK?pid=Api&P=0&h=220' // Ảnh hạt đậu
  }
]);
</script>