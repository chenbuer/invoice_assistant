<script setup lang="ts">
import { computed, ref } from 'vue'

interface ImportedFile {
  id: string
  name: string
  size: number
  ext: string
  mime: string
  file: File
  previewUrl?: string
}

// 支持的发票/凭证文件类型
const ACCEPTED_EXTENSIONS = ['pdf', 'ofd', 'jpg', 'jpeg', 'png', 'webp', 'bmp']
const MAX_SIZE = 20 * 1024 * 1024 // 单个文件上限 20MB

const emit = defineEmits<{
  (e: 'change', files: File[]): void
}>()

const files = ref<ImportedFile[]>([])
const isDragging = ref(false)
const error = ref('')
const fileInput = ref<HTMLInputElement>()

const acceptedText = computed(() =>
  ACCEPTED_EXTENSIONS.map((ext) => ext.toUpperCase()).join(' / '),
)
const totalSize = computed(() =>
  files.value.reduce((sum, f) => sum + f.size, 0),
)

const accept = ACCEPTED_EXTENSIONS.map((ext) => `.${ext},`).join('')

function uid(): string {
  return `${Date.now().toString(36)}-${Math.random().toString(36).slice(2, 8)}`
}

function extOf(name: string): string {
  const i = name.lastIndexOf('.')
  return i === -1 ? '' : name.slice(i + 1).toLowerCase()
}

function formatSize(bytes: number): string {
  if (bytes === 0) return '0 B'
  const units = ['B', 'KB', 'MB', 'GB']
  const i = Math.floor(Math.log(bytes) / Math.log(1024))
  return `${(bytes / Math.pow(1024, i)).toFixed(i === 0 ? 0 : 1)} ${units[i]}`
}

function isImage(mime: string): boolean {
  return mime.startsWith('image/')
}

function pushFiles(list: FileList | File[]): void {
  const incoming = Array.from(list)
  const rejected: string[] = []
  const next: ImportedFile[] = []

  for (const file of incoming) {
    const ext = extOf(file.name)
    if (!ACCEPTED_EXTENSIONS.includes(ext)) {
      rejected.push(`“${file.name}” 格式不支持`)
      continue
    }
    if (file.size > MAX_SIZE) {
      rejected.push(`“${file.name}” 超过 20MB 上限`)
      continue
    }
    const dup = files.value.find(
      (f) => f.name === file.name && f.size === file.size,
    )
    if (dup) {
      rejected.push(`“${file.name}” 已添加`)
      continue
    }

    const item: ImportedFile = {
      id: uid(),
      name: file.name,
      size: file.size,
      ext,
      mime: file.type,
      file,
    }
    if (isImage(file.type)) {
      item.previewUrl = URL.createObjectURL(file)
    }
    next.push(item)
  }

  files.value = [...files.value, ...next]
  error.value = rejected.join('；')

  if (next.length > 0) {
    emit('change', next.map((f) => f.file))
  }
}

function openFilePicker(): void {
  fileInput.value?.click()
}

function onFileSelect(e: Event): void {
  const input = e.target as HTMLInputElement
  if (input.files && input.files.length > 0) {
    pushFiles(input.files)
  }
  input.value = ''
}

function onDrop(e: DragEvent): void {
  isDragging.value = false
  if (e.dataTransfer?.files && e.dataTransfer.files.length > 0) {
    pushFiles(e.dataTransfer.files)
  }
}

function onDragOver(e: DragEvent): void {
  e.preventDefault()
  if (e.dataTransfer) {
    e.dataTransfer.dropEffect = 'copy'
  }
  isDragging.value = true
}

function onDragLeave(e: DragEvent): void {
  // 仅当指针真正离开区域时取消高亮，避免经过子元素时闪烁
  const target = e.currentTarget as HTMLElement
  const related = e.relatedTarget as Node | null
  if (!related || !target.contains(related)) {
    isDragging.value = false
  }
}

function removeFile(id: string): void {
  const item = files.value.find((f) => f.id === id)
  if (item?.previewUrl) {
    URL.revokeObjectURL(item.previewUrl)
  }
  files.value = files.value.filter((f) => f.id !== id)
  error.value = ''
}

function clearAll(): void {
  files.value.forEach((f) => f.previewUrl && URL.revokeObjectURL(f.previewUrl))
  files.value = []
  error.value = ''
}
</script>

<template>
  <div class="file-drop">
    <!-- 拖放 / 选择区域 -->
    <div
      class="drop-zone"
      :class="{ 'is-dragging': isDragging, 'has-files': files.length > 0 }"
      role="button"
      tabindex="0"
      @click="openFilePicker"
      @keydown.enter="openFilePicker"
      @drop.prevent="onDrop"
      @dragover.prevent="onDragOver"
      @dragenter.prevent="isDragging = true"
      @dragleave.prevent="onDragLeave"
    >
      <input
        ref="fileInput"
        type="file"
        multiple
        :accept="accept"
        class="hidden-input"
        @change="onFileSelect"
      />

      <div class="drop-inner">
        <svg
          class="upload-icon"
          viewBox="0 0 24 24"
          width="44"
          height="44"
          fill="none"
          stroke="currentColor"
          stroke-width="1.6"
          stroke-linecap="round"
          stroke-linejoin="round"
          aria-hidden="true"
        >
          <path d="M12 16V4" />
          <path d="m7 9 5-5 5 5" />
          <path d="M20 16v3a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2v-3" />
        </svg>

        <p class="drop-title">拖拽文件到此处，或 <span class="link">点击选择</span></p>
        <p class="drop-sub">支持 {{ acceptedText }}，单个文件不超过 20MB</p>
      </div>
    </div>

    <!-- 错误提示 -->
    <p v-if="error" class="error" role="alert">{{ error }}</p>

    <!-- 已导入文件列表 -->
    <div v-if="files.length > 0" class="file-list">
      <div class="list-head">
        <span>已导入 {{ files.length }} 个文件</span>
        <span class="list-total">{{ formatSize(totalSize) }}</span>
        <button class="clear-btn" type="button" @click="clearAll">清空</button>
      </div>

      <ul class="list">
        <li v-for="f in files" :key="f.id" class="file-item">
          <template v-if="f.previewUrl">
            <img :src="f.previewUrl" :alt="f.name" class="thumb" />
          </template>
          <template v-else>
            <span class="file-badge" :class="`badge-${f.ext}`">{{ f.ext.toUpperCase() }}</span>
          </template>

          <div class="file-meta">
            <p class="file-name" :title="f.name">{{ f.name }}</p>
            <p class="file-size">{{ formatSize(f.size) }}</p>
          </div>

          <button
            class="remove-btn"
            type="button"
            :aria-label="`移除 ${f.name}`"
            title="移除"
            @click="removeFile(f.id)"
          >
            <svg viewBox="0 0 24 24" width="16" height="16" fill="none"
              stroke="currentColor" stroke-width="2" stroke-linecap="round">
              <path d="M6 6l12 12M18 6L6 18" />
            </svg>
          </button>
        </li>
      </ul>
    </div>
  </div>
</template>

<style scoped>
.file-drop {
  width: 100%;
  font-size: 14px;
}

.drop-zone {
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 220px;
  padding: 24px;
  border: 2px dashed var(--border, #d0d5dd);
  border-radius: 14px;
  background: var(--drop-bg, #fafbfc);
  cursor: pointer;
  text-align: center;
  transition: border-color 0.2s, background-color 0.2s, transform 0.1s;
}

.drop-zone:hover,
.drop-zone:focus-visible {
  border-color: var(--accent, #4f6ef7);
  outline: none;
}

.drop-zone.is-dragging {
  border-color: var(--accent, #4f6ef7);
  background: var(--drop-active-bg, #eef2ff);
  transform: scale(1.01);
}

.drop-inner {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8px;
}

.upload-icon {
  color: var(--accent, #4f6ef7);
  margin-bottom: 4px;
}

.drop-title {
  margin: 0;
  font-size: 16px;
  font-weight: 600;
  color: var(--text, #1f2937);
}

.link {
  color: var(--accent, #4f6ef7);
}

.drop-sub {
  margin: 0;
  font-size: 12.5px;
  color: var(--text-muted, #6b7280);
}

.hidden-input {
  display: none;
}

.error {
  margin: 12px 0 0;
  padding: 10px 12px;
  border-radius: 8px;
  background: #fef2f2;
  color: #b91c1c;
  font-size: 13px;
}

.file-list {
  margin-top: 16px;
}

.list-head {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 0 4px 8px;
  font-size: 13px;
  font-weight: 600;
  color: var(--text, #1f2937);
}

.list-total {
  color: var(--text-muted, #6b7280);
  font-weight: 400;
  font-size: 12px;
}

.clear-btn {
  margin-left: auto;
  padding: 4px 10px;
  font-size: 12px;
  color: var(--text-muted, #6b7280);
  background: transparent;
  border: 1px solid var(--border, #d0d5dd);
  border-radius: 6px;
  cursor: pointer;
}

.clear-btn:hover {
  color: #b91c1c;
  border-color: #b91c1c;
}

.list {
  margin: 0;
  padding: 0;
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.file-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 10px 12px;
  border: 1px solid var(--border, #e5e7eb);
  border-radius: 10px;
  background: var(--item-bg, #ffffff);
}

.thumb {
  width: 40px;
  height: 40px;
  object-fit: cover;
  border-radius: 6px;
  background: #f3f4f6;
  flex-shrink: 0;
}

.file-badge {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 40px;
  height: 40px;
  border-radius: 6px;
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 0.3px;
  color: #fff;
  flex-shrink: 0;
}

.badge-pdf { background: #e5484d; }
.badge-ofd { background: #7c3aed; }
.badge-jpg,
.badge-jpeg,
.badge-png,
.badge-webp,
.badge-bmp { background: #2f9e44; }

.file-meta {
  min-width: 0;
  flex: 1;
}

.file-name {
  margin: 0;
  font-size: 14px;
  color: var(--text, #1f2937);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.file-size {
  margin: 2px 0 0;
  font-size: 12px;
  color: var(--text-muted, #6b7280);
}

.remove-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 28px;
  height: 28px;
  border: none;
  border-radius: 6px;
  color: var(--text-muted, #6b7280);
  background: transparent;
  cursor: pointer;
  flex-shrink: 0;
}

.remove-btn:hover {
  color: #b91c1c;
  background: #fef2f2;
}
</style>
