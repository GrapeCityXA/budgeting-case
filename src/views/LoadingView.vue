<template>
  <div class="loading-page">
    <el-table v-loading="true" element-loading-text="正在加载..." style="width: 100%; height: 100%"></el-table>
  </div>
</template>

<script setup>
</script>

<style>
.loading-page {
  height: 100%;
  padding: 24px 28px;
  box-sizing: border-box;
}
</style>
