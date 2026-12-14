<script setup lang="ts">
import { ref } from 'vue'
import FileDrop from './components/FileDrop.vue'

const importedFiles = ref<File[]>([])

function onFilesChange(files: File[]): void {
  // 供后续上传 / 解析使用
  importedFiles.value = files
  console.log('已导入文件：', files.map((f) => f.name))
}
</script>

<template>
  <main class="app">
    <h1 class="title">发票导入</h1>
    <p class="subtitle">拖入或选择发票文件，快速开始识别</p>

    <FileDrop @change="onFilesChange" />
  </main>
</template>

<style scoped>
.app {
  width: 100%;
  max-width: 640px;
  margin: 0 auto;
}

.title {
  margin: 0 0 4px;
  font-size: 24px;
}

.subtitle {
  margin: 0 0 20px;
  font-size: 14px;
  color: #6b7280;
}
</style>
