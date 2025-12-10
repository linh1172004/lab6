<template>
  <div class="container py-5">
    <header class="text-center mb-5">
      <h1 class="display-4 fw-bold text-primary">BÀI LAB 6 - VUEJS</h1>
      <p class="lead">Conditional Rendering & List Rendering</p>
    </header>

    <div class="row">
      <div class="col-md-6">
        <Bai1 />
      </div>
      <div class="col-md-6">
        <Bai2 />
      </div>
    </div>

    <hr class="my-5 border-2 border-secondary" />

    <div class="row">
      <div class="col-12">
        <Bai3 />
      </div>
    </div>

    <hr class="my-5 border-2 border-secondary" />

    <div class="row">
      <div class="col-12">
        <Bai4 />
      </div>
    </div>
    
    <footer class="text-center mt-5 text-muted">
      <small>Hoàn thành bởi [Tên của bạn]</small>
    </footer>
  </div>
</template>

<script setup>
// Import các component bài tập đã làm
import Bai1 from './components/Bai1.vue';
import Bai2 from './components/Bai2.vue';
import Bai3 from './components/Bai3.vue';
import Bai4 from './components/Bai4.vue';
</script>

<style>
/* Thêm một chút màu nền nhẹ cho toàn trang nếu muốn */
body {
  background-color: #f8f9fa;
}
</style>