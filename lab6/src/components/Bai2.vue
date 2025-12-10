<template>
  <div class="card p-4 mb-4">
    <h3>Bài 2: Kiểm tra mùa</h3>
    <label class="fw-bold mb-2">Nhập tháng:</label>
    <input 
      v-model.number="month" 
      type="number" 
      class="form-control mb-2" 
      placeholder="Nhập tháng (1-12)"
      @input="validateMonth"
    />
    
    <div v-if="month">
      <p v-if="month <= 3" class="text-success fw-bold">🌸 Mùa Xuân</p>
      <p v-else-if="month <= 6" class="text-warning fw-bold">☀️ Mùa Hè</p>
      <p v-else-if="month <= 9" class="text-info fw-bold">🍂 Mùa Thu</p>
      <p v-else class="text-primary fw-bold">❄️ Mùa Đông</p>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, watch } from 'vue';

const month = ref(null);

const validateMonth = () => {
  if (month.value > 12) {
    month.value = 12;
  } else if (month.value < 1 && month.value !== '') {
    month.value = 1;
  }
};

onMounted(() => {
  const savedMonth = sessionStorage.getItem('bai2_month');
  if (savedMonth) {
    month.value = parseInt(savedMonth);
  }
});

watch(month, (newVal) => {
  sessionStorage.setItem('bai2_month', newVal);
});
</script>