<template>
  <div class="card p-4 mb-4 shadow-sm">
    <div class="card-header bg-primary text-white">
      <h3 class="h5 mb-0">Bài 1: Xếp loại học lực</h3>
    </div>
    <div class="card-body">
      <label class="fw-bold mb-2">Nhập điểm trung bình:</label>
      <input 
        v-model.number="score" 
        type="number" 
        class="form-control mb-3" 
        placeholder="Nhập điểm (0-10)" 
        @input="validateScore"
      />
      
      <div v-if="score !== null && score !== ''">
        <div v-if="score < 5" class="alert alert-secondary">Xếp loại: <strong class="text-danger">Yếu</strong></div>
        <div v-else-if="score < 6.5" class="alert alert-warning">Xếp loại: <strong>Trung bình</strong></div>
        <div v-else-if="score < 8" class="alert alert-info">Xếp loại: <strong>Khá</strong></div>
        <div v-else-if="score < 9" class="alert alert-success">Xếp loại: <strong>Giỏi</strong></div>
        <div v-else class="alert alert-success border-success">Xếp loại: <strong class="text-uppercase">Xuất sắc</strong></div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, watch } from 'vue';

const score = ref(null);

// Hàm chặn nhập sai số
const validateScore = () => {
  if (score.value > 10) {
    score.value = 10;
  } else if (score.value < 0) {
    score.value = 0;
  }
};

// Load dữ liệu từ Session khi trang vừa tải
onMounted(() => {
  const savedScore = sessionStorage.getItem('bai1_score');
  if (savedScore) {
    score.value = parseFloat(savedScore);
  }
});

// Theo dõi biến score, hễ thay đổi là lưu vào Session
watch(score, (newVal) => {
  sessionStorage.setItem('bai1_score', newVal);
});
</script>